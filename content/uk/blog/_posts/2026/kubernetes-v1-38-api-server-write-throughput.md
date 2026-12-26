---
layout: blog
title: "Kubernetes v1.38: Масштабування пропускної здатності запису сервера API за рахунок скорочення обсягів виділення ресурсів"
date: 2026-12-29T10:30:00-08:00
math: true
slug: kubernetes-v1-38-api-server-write-throughput
author: >
  [Marek Siarkowicz](https://github.com/serathius) (Google),
  [Jeffrey Ying](https://github.com/Jefftree) (Google)
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

Коли великий кластер Kubernetes сповільнюється, зазвичай звинувачують [`etcd`][]. Однак уже багато років це не так, оскільки Kubernetes [перестав надсилати `etcd` запити на багатогігабайтне читання без розбиття на сторінки]. Усунення цього обмеження виявило зовсім інше вузьке місце. Якщо продуктивності дисків достатньо, `etcd` може обслуговувати дуже великі кластери, тоді як `kube-apiserver` впирається у жорстке обмеження збирача сміття Go. Щоб оновити обʼєкт Kubernetes, потрібно декодувати, перетворити, обʼєднати й закодувати весь обʼєкт, виділивши до 150 разів більше байтів, ніж початковий розмір. У результаті навіть невелике оновлення статусу Podʼа може змусити `kube-apiserver` виділити мегабайти даних. У великих кластерах це легко доводить збирач сміття Go до межі конкуренції за ресурси та перевантажує панель управління під час сплесків трафіку.

У версії Kubernetes v1.38 розпочинається загальноспільнотна ініціатива, що охоплює SIG API Machinery та SIG Scalability, спрямована на вимірювання та скорочення обсягів ресурсів, що виділяються на кожному шляху обробки запитів. Після попереднього випуску учасники зменшили загальну кількість байтів, виділених на запит, на 30%; виділення для **update** і **patch** зменшилися на 40%, а для **watch** — на 73%. Пропускна здатність запису зросла прямо пропорційно, без змін у `etcd`: здорова межа запису обʼєктів Podʼів збільшилася у 2,7 раза — з 1800 QPS до 4800 QPS, а навантаження CPU на сервері API за 1000 QPS зменшилося на 54%. Покращення шляху запису також дали змогу досягти наступних етапів масштабування розміру ресурсів: у v1.38 Kubernetes може проводити тести масштабу на 5000 вузлах із загальним обсягом ресурсів Pod 4,5 ГБ — утричі більше за 1,5 ГБ у v1.37.

## Поширення невеликих змін через API цілого обʼєкта {#propagating-tiny-changes-through-a-whole-object-api}

Більшість операцій у працюючому кластері Kubernetes — це поширення невеликих поступових змін, наприклад встановлення планувальником `spec.nodeName` або оновлення kubelet стану контейнера. Оскільки Kubernetes побудовано на узгодженні бажаного й спостережуваного станів, майже завжди поширюється весь обʼєкт. Навіть невеликий патч статусу Podʼа змушує `kube-apiserver` декодувати, обʼєднувати, перевіряти й повторно кодувати весь обʼєкт як на шляху запису до сховища, так і під час розсилання подій watch.

Це не було проблемою, коли більшість програм були простими вебсерверами, але обʼєкти збільшувалися разом із розмаїттям робочих навантажень і функцій Kubernetes. Маніфест простого Podʼа з одним контейнером займає лише кілька сотень байтів, але в реальному виробничому середовищі Pod зазвичай має десятки кілобайт ([kubernetes/kubernetes#138415]). Sidecar-контейнери, томи, правила планування, динамічне виділення ресурсів (DRA), відстеження стану й метадані Server-Side Apply природно збільшують розмір збережених даних, а init-контейнери, проби та стани готовності множать кількість патчів, потрібних лише для запуску Podʼа.

У результаті головним вузьким місцем великих кластерів Kubernetes стала швидкість поширення змін через API Kubernetes. У Kubernetes v1.38 зроблено перші важливі кроки до розвʼязання цієї проблеми.

## Чому виділення памʼяті обмежують пропускну здатність запису {#why-memory-allocations-cap-write-throughput}

### Межа алокацій збирача сміття Go {#the-go-gc-allocation-ceiling}

Невеликий патч статусу Podʼа виділяє памʼять на кожному етапі конвеєра обробки запиту. `kube-apiserver` декодує вхідні дані, аналізує й обʼєднує їх, перевіряє результат, серіалізує весь обʼєкт у Protobuf для `etcd`, декодує отриману подію watch назад у кеш watch і серіалізує її для спостерігачів. Незалежно від кількості ядер середовище виконання Go має жорстку межу тривалих алокацій — близько 6–8 ГБ/с. За такої швидкості конкуренція за атомарні операції Compare-And-Swap (CAS) під час фази очищення збирача сміття споживає більшість ресурсів CPU. Збільшення `GOGC` дає лише тимчасовий запас, ціною значно більших куп, а додавання реплік `kube-apiserver` лише відкладає досягнення межі: кожна репліка все одно має спостерігати за `etcd`, декодувати кожен запис у власний кеш watch і зберігати в памʼяті повну копію кешу. Щоб збільшити QPS запису, потрібно скоротити кількість байтів, виділених для кожного запису.

### Стійке погіршення під час сплесків і конфліктів {#sticky-degradation-under-bursts-and-conflicts}

Велика кількість алокацій на запит пояснює межу пропускної здатності у сталому режимі, але поза штатним шляхом існує окрема загроза надійності. Досягнення межі алокацій сповільнює всі операції, що виконуються в середовищі Go, та активує резервні механізми `kube-apiserver`, що спрацьовують за часом або через конфлікти. Під час сплеску трафіку чи тимчасового сповільнення `kube-apiserver` переходить до шляхів відновлення, які виділяють значно більше памʼяті, ніж звичайна робота. Пропускна здатність на самій межі падає вдвічі, а сервер застрягає у тривалому погіршенні, доки зовнішній трафік клієнтів не зменшиться у 2–3 рази.

Три резервні шляхи посилюють навантаження на вже перевантажений API-сервер:

1. Прямі обхідні механізми list `etcd`: коли кеш спостереження відстає від `etcd` більше ніж на 3 секунди або не має історичного знімка розбиття на сторінки, **list** обходить кеш і десеріалізує кожен обʼєкт за кожним запитом клієнта, а не один раз під час запису.
2. Оптимістичні повторні спроби у разі конфліктів конкуруючих операцій: коли затримка кешу спостереження призводить до читання застарілих даних, конфлікти `GuaranteedUpdate` неодноразово завантажують і декодують необроблені обʼєкти, виконуючи удвічі, втричі або навіть удесятеро більше роботи та виділень памʼяті, ніж при чистому записі.
3. Примусове припинення роботи спостережувачів: коли повільні або заблоковані канали спостереження вичерпують свій бюджет розсилки, `kube-apiserver` відкидає потоки, змушуючи клієнтів та вбудовані інформатори виконувати ресурсомісткі повторні спроби спостереження або знов повністю отримувати списки.

Коли кластери масштабуються, піковий QPS стає менш важливим, ніж передбачувана поведінка. Перевантажена панель управління має поступово деградувати, не посилюючи власне навантаження.

## Робота спільноти над збільшенням пропускної здатності запису {#community-work-on-improving-write-throughput}

Щоб усунути вузьке місце API-сервера, знадобилися два взаємодоповнювальні напрями:

1. Безпосередньо зменшити кількість алокацій у штатному режимі.
2. Усунути дорогі резервні шляхи API-сервера, щоб продуктивність залишалася стабільною під час нерівномірного трафіку.

Більшість цієї роботи виконано в межах незалежних ініціатив SIG API Machinery і SIG Scalability, а також [KEP-6404].

## Безпосереднє скорочення алокацій {#direct-improvements-to-allocations}

### Скорочення алокацій watch {#watch-allocation-reductions}

Потокова передача початкового стану колекції через _watch lists_ нарешті перевершила необроблену продуктивність **list**, завдяки чому [KEP-3157] у v1.38 перейшов до GA. Щоб досягти цієї межі, безпечно прибрали захисні виклики `DeepCopy` під час доставки подій watch, додали ітератори кешу watch із потоковим передаванням, використали індексовані пошуки для початкових відфільтрованих подій і вимкнули `WithPrevKV` для watch сховища, щоб усунути зайве декодування попереднього обʼєкта під час **delete**.

Учасники: [Jeffrey Ying], [Jordan Liggitt], [Łukasz Szaszkiewicz], [Marek Siarkowicz], [Ryan Brewster], [Stefan Schimanski], [Wojciech Tyczyński], [ying.s].

### Оптимізація Server-Side Apply {#server-side-apply-optimization}

Відстеження керування полями для _server-side apply_ раніше становило понад половину алокацій на шляху запису. Відмова від перетворень актуальних обʼєктів заощадила майже 20% алокацій **update**, а перетворення лише змінених за допомогою патчів полів верхнього рівня в _strategic merge patch_ скоротило алокації **patch** майже на 30%. У v1.38 рядки `managedFields` спільно використовуються обʼєктами в памʼяті за допомогою інтернування рядків Go, а [KEP-5958] додав функцію, яка дає змогу клієнтам та інформерам панелі управління відмовитися від їх отримання з `kube-apiserver`. Саме інтернування рядків скоротило алокації памʼяті Protobuf **watch** ще на 30%, а запити зі зміною даних — до 15%.

Учасники: [Jeffrey Ying], [Jordan Liggitt], [Yongrui Lin].

### Декларативна перевірка й допуск CEL {#declarative-validation-and-cel-admission}

Перевірка й допуск виконуються для кожного запиту зі зміною даних. Перехід на декларативну перевірку з перетвореннями структур без копіювання за допомогою unsafe скоротив кількість байтів для **update** і **patch** на 10%; вилучення алокацій для пакування скалярних значень зменшило `allocs/op` у **update** на 10%, а вилучення непотрібних викликів `resource.Quantity.DeepCopy` прибрало надлишкові копії значень. Для допуску на основі CEL виправлення `ObjectVal` у CEL скоротило кількість виділених ValidatingAdmissionPolicy байтів на 20%.

Учасники: [Cici Huang], [Jeffrey Ying], [Joe Betz], [Patrick Ohly], [Triston Swadell].

## Вимірювання кожного байта за допомогою нових тестових засобів {#measuring-every-byte-with-new-benchmark-harnesses}

Неможливо систематично скорочувати алокації за участі сотень розробників без швидкого й детермінованого зворотного звʼязку. У v1.38 учасники створили два взаємодоповнювальні тестові засоби, які відстежують алокації від окремих точок доступу до повного насичення кластера.

### Відстеження алокацій на запит у `BenchmarkRequestCost` {#per-request-allocation-tracking-in-benchmarkrequestcost}

Новий інтеграційний тест [`BenchmarkRequestCost`] запускає вбудований `kube-apiserver` із `etcd`, прогріває кеші reflection та інформерів, чергує дані запитів, щоб `GuaranteedUpdate` не скорочував роботу, і детерміновано завершує потоки watch за кількістю кадрів. Він записує точні значення `B/op`, `allocs/op`, байтів у мережі, алокацій під час налаштування сервера й утримуваної купи для 132 сценаріїв JSON і Protobuf (а також кодувань CBOR і Table). Тест охоплює дієслова API Kubernetes **get**, **list**, **watch**, **create**, **update**, **patch**, **delete** і **deletecollection**, індексовані селектори та політики допуску CEL, а результати безпосередньо передаються до [PerfDash].

### Загальне скорочення алокацій для кожного дієслова {#end-to-end-per-verb-allocation-reductions}

Останній набір тестів `BenchmarkRequestCost` показує широке скорочення:

| Дієслово API | Формат | `v1.37` B/op | `v1.38` B/op | Зміна `B/op` |
| :--- | :--- | ---: | ---: | ---: |
| **watch** | `protobuf` | 2,217.2 KiB | 593.8 KiB | -73.2% |
| **watch** | `json` | 2,337.0 KiB | 1,317.0 KiB | -43.6% |
| **deletecollection** | `protobuf` | 240.65 MiB | 130.00 MiB | -46.0% |
| **delete** | `protobuf` | 307.7 KiB | 180.6 KiB | -41.3% |
| **patch** | `protobuf` | 1,234.5 KiB | 758.2 KiB | -38.6% |
| **patch** | `json` | 1,278.4 KiB | 799.0 KiB | -37.5% |
| **update** | `protobuf` | 958.5 KiB | 601.1 KiB | -37.3% |
| **update** | `json` | 1,022.5 KiB | 644.8 KiB | -36.9% |
| **create** | `protobuf` | 704.3 KiB | 586.9 KiB | -16.7% |
| **get** | `protobuf` | 129.8 KiB | 78.1 KiB | -39.8% |
| **list** | `protobuf` | 538.3 KiB | 502.9 KiB | -6.6% |

### Тест пропускної здатності запису {#write-throughput-benchmark}

Щоб перевірити, як заощадження на кожен запит перетворюються на стійкий QPS кластера, набір [`write-throughput`] для ClusterLoader2 у `kubernetes/perf-tests` заповнює кластер 10 000 реалістичними Podʼами розміром 10 КБ, підʼєднує безперервні спостерігачі на рівні всього кластера й генерує налаштовуване навантаження **patch**, одночасно збираючи дані про швидкість алокацій Go, CPU для допоміжної роботи під час позначення GC, затримку `etcd`, відставання кешу watch, завершення або зависання спостерігачів.

### Вартість ресурсів за 1000 записів/с (Pod 30 КБ, 10 спостерігачів у кластері) {#resource-cost-at-1-000-writes-s-30-kb-pods-10-cluster-wide-watchers}

| Випуск | Досягнуто записів/с | Швидкість алокації памʼяті | Алокація на запис (відносно Pod 30 КБ) | CPU API-сервера | Затримка patch P50 / P99 | Пропускна здатність watch |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `v1.36` | 991/s | 4.66 GB/s | 4,550 KiB (152×) | 15.6 cores | 33 ms / 98 ms | 289 MB/s |
| `v1.37` | 995/s | 2.88 GB/s (-38%) | 2,776 KiB (93×) | 10.6 cores (-32%) | 23 ms / 92 ms | 290 MB/s |
| `v1.38` | 1,020/s | 1.69 GB/s (-64%) | 1,627 KiB (54×) | 7.1 cores (-54%) | 14 ms / 51 ms | 298 MB/s |

## Усунення погіршень {#eliminating-degradations}

Усі покращення продуктивності були б марними, якби `kube-apiserver` не міг надійно підтримувати QPS. Навіть короткий сплеск трафіку міг перевищити поріг GC і спричинити резервне погіршення, що вдвічі знижувало продуктивність. Для плавної деградації API-сервера й підтримки QPS важливі два напрями:

### Обробка повторних спроб після конфліктів із кешу {#serving-conflict-retries-from-cache}

Коли запис `TXN` конфліктує, `kube-apiserver` тепер очікує, поки кеш watch досягне потрібної ревізії, і читає вже декодований обʼєкт із незмінного знімка B-дерева. Завдяки цьому не потрібно декодувати весь обʼєкт кілька разів для одного читання. Загальна затримка операцій TXN збільшується, але натомість значно зростає стійка пропускна здатність: механізм захисту `kube-apiserver` від перевантаження може належно обмежувати конфліктні запити. До цієї зміни `kube-apiserver` потребував повільного поступового збільшення QPS і був вразливим до коротких сплесків. Частка конфліктних запитів між тестами коливалася від 5% до 100%, зменшуючи стійкий QPS удвічі. Після зміни тести показують передбачуваний рівень конфліктів — 15%, навіть за подальшого збільшення QPS.

Учасники: [Marek Siarkowicz], [Wojciech Tyczyński].

### Обробка шквалу повторних підключень від застряглих спостерігачів {#handling-stalled-watchers-reconnection-storm}

Раніше `kube-apiserver` розсилав події watch через обмежені канали для кожного спостерігача зі спільним часовим бюджетом. Якщо сплеск трафіку, коротка пауза GC або повільний споживач заповнювали канал спостерігача, диспетчер ненадовго зупиняв справні спостерігачі, а потім примусово закривав потік із відставанням. Відʼєднані клієнти негайно підключалися знову, без затримки, і повторно відтворювали ширший проміжок історії без спільного кешування серіалізації, провокуючи сплеск повторних підключень і повторного отримання списків. У наших тестах це створювало постійну швидкість завершення спостерігачів і фонові алокації.

У v1.38 `kube-apiserver` переймає модель синхронізованих і несинхронізованих спостерігачів `etcd` для кешу watch через функціональну можливість `WatchCacheStallResume` ([KEP-6268]). Коли буфер спостерігача заповнюється, `kube-apiserver` позначає його як несинхронізований, не затримуючи справних спостерігачів, а у фоновому режимі наздоганяє відставання за історією кешу watch, спільно використовуючи серіалізовані події для спостерігачів на тому самому знімку. Після синхронізації спостерігач повертається до потоку подій через те саме зʼєднання. Спостерігачі отримують `410 Gone`, лише якщо позиція відновлення виходить за межі історичного вікна. Після цієї зміни кількість завершень спостерігачів скоротилася у 100 разів.

Учасники: [Marek Siarkowicz], [Nami Nasserazad], [Ryan Brewster], [Wojciech Tyczyński].

## Як скорочення алокацій збільшує пропускну здатність запису {#how-lower-allocations-translate-into-higher-write-throughput}

Оскільки `kube-apiserver` насичується на межі очищення GC середовища Go — приблизно 8 ГБ/с, максимальний здоровий QPS запису обернено пропорційний кількості байтів, виділених на один запис (`Max QPS` ≈ `Alloc Ceiling` / `Alloc per Write`). Учасники перевірили це співвідношення за допомогою тесту [`write-throughput`] з відкритим кодом на віртуальній машині GCE `c4d-standard-96` із `GOGC=100`, 10 000 збереженими Podʼами розміром 30 КБ, 10 безперервними спостерігачами Podʼів у Protobuf для всього кластера та тривалими патчами статусу Podʼів.

### Межа здорової пропускної здатності запису під час насичення GC {#healthy-write-throughput-ceiling-at-gc-saturation}

| Випуск | Межа здорового QPS | Досягнуто записів/с | Швидкість алокації памʼяті на межі | Алокацій на запис | CPU API-сервера | Затримка patch P50 / P99 | Пропускна здатність watch |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `v1.36` | 1,800 QPS | 1,787/s | 8.23 GB/s | 4,472 KiB | 27.1 cores | 35 ms / 98 ms | 523 MB/s |
| `v1.37` | 3,000 QPS (+67%) | 2,983/s | 8.41 GB/s | 2,724 KiB | 33.4 cores | 29 ms / 97 ms | 874 MB/s |
| `v1.38` | 4,800 QPS (+60%) | 4,753/s | 7.77 GB/s | 1,586 KiB | 32.3 cores | 16 ms / 49 ms | 1,390 MB/s |

Усі випуски досягають межі приблизно біля одного рівня — близько 8 ГБ/с алокацій GC у Go. Скорочення алокацій на запис (із 4,550 KiB у v1.36 до 2,776 KiB у v1.37 та 1,627 KiB у середині циклу v1.38) майже пропорційно збільшило здорову пропускну здатність із 1800 QPS до 3000 QPS і 4800 QPS відповідно. При цьому потік подій watch сягнув 1,39 ГБ/с, а затримка **patch** P99 залишилася меншою за 50 мс.

### Досягнення етапу 4,5 ГБ ресурсів Podʼа у тестах масштабу {#reaching-the-4-5-gb-pod-resource-size-milestone-in-scale-tests}

Збільшення пропускної здатності запису й скорочення виділення та звільнення памʼяті для кожного обʼєкта безпосередньо допомогли досягти наступних етапів плану SIG Scalability щодо розміру ресурсів ([kubernetes/kubernetes#134375]). У v1.37 реалістичні специфікації Podʼа розміром 10 КБ дали змогу провести тести масштабу на 5000 вузлах із загальним обсягом ресурсів Podʼа 1,5 ГБ; подальше зростання обмежували алокації на шляху запису й тиск GC під час змін Podʼів. Завдяки скороченню алокацій у v1.38 SIG Scalability спершу перейшла в тестах на 5000 вузлах до реалістичних Podʼів розміром 20 КБ (3 ГБ), а потім — до Podʼів розміром 30 КБ, безперервно тестуючи загальний обсяг ресурсів Podʼа у 4,5 ГБ (утричі більше, ніж у v1.37) і дотримуючись усіх SLO затримки API та стану watch.

За 4,5 ГБ стану Podʼа пропускна здатність запису `kube-apiserver` більше не є обмежувальним чинником. Перехід до Podʼа розміром 30 КБ змістив наступні межі масштабування на оптимізацію [`clusterloader2`], збільшення резерву сховища `etcd` (квоту тестового серверного сховища піднято з 20 GiB до 32 GiB), затримку **list** для всього кластера під час стиснення gzip і тиск алокацій `kube-scheduler` через складні правила спорідненості Podʼів.

## Початок роботи й подальші плани {#how-to-get-started-and-what-comes-next}

Після переходу до бета-версії в Kubernetes v1.38 функціональну можливість `ConsistentGetFromCache` (разом із `WatchCacheStallResume`) типово ввімкнено в `kube-apiserver`. Після оновлення оператори кластерів автоматично отримують менший тиск на памʼять, нижче використання CPU та вищу межу пропускної здатності запису.

Запас для подальшого покращення залишається значним, оскільки `kube-apiserver` досі декодує й кодує цілі обʼєкти для невеликих оновлень окремих змін. Майбутня робота SIG API Machinery і SIG Scalability ([можливі майбутні розширення KEP-6404]) зосереджена на відмові від декодування й повторного кодування за \\(O(\text{розмір обʼєкта})\\), коли змінюються лише невеликі піддерева, як-от `status` або `spec.nodeName`, а також на усуненні `managedFields`.

Якщо ви хочете долучитися або запустити `BenchmarkRequestCost` для власних змін API-сервера, приєднуйтеся до каналів [`#sig-api-machinery`] і [`#sig-scalability`] у [Kubernetes Slack].

## Подяки {#acknowledgements}

Щиро дякуємо всім учасникам SIG API Machinery, SIG Scalability і SIG etcd, які спроєктували, реалізували, перевірили й переглянули роботу в цій сфері:

* **Cici Huang** ([@cici37]) — *Google*
* **David Eads** ([@deads2k]) — *Red Hat*
* **Franciszek Balcerak** ([@supahero1]) — *Google*
* **Jeffrey Ying** ([@Jefftree]) — *Google*
* **Joe Betz** ([@jpbetz]) — *Google*
* **Jordan Liggitt** ([@liggitt]) — *Google*
* **Łukasz Szaszkiewicz** ([@p0lyn0mial]) — *Red Hat*
* **Marek Siarkowicz** ([@serathius]) — *Google*
* **Mauricio Poppe** ([@mauriciopoppe]) — *Google*
* **Nami Nasserazad** ([@nami-ant]) — *Anthropic*
* **Patrick Ohly** ([@pohly]) — *Intel*
* **Ryan Brewster** ([@rpb-ant]) — *Anthropic*
* **Stefan Schimanski** ([@sttts])
* **Triston Swadell** ([@TristonianJones]) — *Google*
* **Wojciech Tyczyński** ([@wojtek-t]) — *Google*
* **ying.s** ([@shadowofs])
* **Yongrui Lin** ([@yongruilin]) — *Google*

[KEP-3157]: https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/3157-watch-list
[KEP-5958]: https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/5958-client-opt-out-managedfields
[KEP-6268]: https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/6268-watch-cache-stall-resume
[KEP-6404]: https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/6404-apiserver-write-throughput
[можливі майбутні розширення KEP-6404]: https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/6404-apiserver-write-throughput#potential-future-extensions
[`etcd`]: /docs/concepts/architecture/#etcd
[перестав надсилати `etcd` запити на багатогігабайтне читання без розбиття на сторінки]: /uk/blog/2025/09/09/kubernetes-v1-34-snapshottable-api-server-cache/
[kubernetes/kubernetes#134375]: https://github.com/kubernetes/kubernetes/issues/134375
[kubernetes/kubernetes#137109]: https://github.com/kubernetes/kubernetes/issues/137109
[kubernetes/kubernetes#138415]: https://github.com/kubernetes/kubernetes/issues/138415
[kubernetes/kubernetes#141652]: https://github.com/kubernetes/kubernetes/issues/141652
[kubernetes/kubernetes#142228]: https://github.com/kubernetes/kubernetes/issues/142228
[`v1.37`]: https://github.com/kubernetes/kubernetes/releases/tag/v1.37.0
[539fda3eec6]: https://github.com/kubernetes/kubernetes/commit/539fda3eec6
[`BenchmarkRequestCost`]: https://github.com/kubernetes/kubernetes/tree/master/test/integration/apiserver/flowcontrol/cost
[PerfDash]: https://perf-dash.k8s.io/#/?jobname=apiserver-request-cost-benchmark&metriccategoryname=GenericMeasurements&metricname=BenchmarkRequestCostV3
[`write-throughput`]: https://github.com/kubernetes/perf-tests/tree/master/clusterloader2/testing/write-throughput
[`clusterloader2`]: https://github.com/kubernetes/perf-tests/tree/master/clusterloader2
[`#sig-api-machinery`]: https://kubernetes.slack.com/messages/sig-api-machinery
[`#sig-scalability`]: https://kubernetes.slack.com/messages/sig-scalability
[Kubernetes Slack]: https://slack.k8s.io/

[Cici Huang]: https://github.com/cici37
[@cici37]: https://github.com/cici37
[@deads2k]: https://github.com/deads2k
[Franciszek Balcerak]: https://github.com/supahero1
[@supahero1]: https://github.com/supahero1
[Jeffrey Ying]: https://github.com/Jefftree
[@Jefftree]: https://github.com/Jefftree
[Joe Betz]: https://github.com/jpbetz
[@jpbetz]: https://github.com/jpbetz
[Jordan Liggitt]: https://github.com/liggitt
[@liggitt]: https://github.com/liggitt
[Łukasz Szaszkiewicz]: https://github.com/p0lyn0mial
[@p0lyn0mial]: https://github.com/p0lyn0mial
[Marek Siarkowicz]: https://github.com/serathius
[@serathius]: https://github.com/serathius
[Mauricio Poppe]: https://github.com/mauriciopoppe
[@mauriciopoppe]: https://github.com/mauriciopoppe
[Nami Nasserazad]: https://github.com/nami-ant
[@nami-ant]: https://github.com/nami-ant
[Patrick Ohly]: https://github.com/pohly
[@pohly]: https://github.com/pohly
[Ryan Brewster]: https://github.com/rpb-ant
[@rpb-ant]: https://github.com/rpb-ant
[Stefan Schimanski]: https://github.com/sttts
[@sttts]: https://github.com/sttts
[Triston Swadell]: https://github.com/TristonianJones
[@TristonianJones]: https://github.com/TristonianJones
[Wojciech Tyczyński]: https://github.com/wojtek-t
[@wojtek-t]: https://github.com/wojtek-t
[ying.s]: https://github.com/shadowofs
[@shadowofs]: https://github.com/shadowofs
[Yongrui Lin]: https://github.com/yongruilin
[@yongruilin]: https://github.com/yongruilin
