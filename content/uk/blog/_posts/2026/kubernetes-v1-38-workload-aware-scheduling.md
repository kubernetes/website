---
layout: blog
title: "Kubernetes v1.38: Ядро планування з урахуванням робочих навантажень переходить до бета-версії"
date: 2026-12-17T10:30:00-08:00
slug: kubernetes-v1-38-workload-aware-scheduling
author: >
  Antoni Zawodny (Google),
  Dominik Marciński (Google),
  Heba Elayoty (Microsoft),
  Maciej Wyrzuc (Google),
  Matt Matejczyk (Google)
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

Для навчання моделей ШІ/машинного навчання, пакетної обробки та інших розподілених робочих навантажень планувальник має розглядати групу Podʼів як одне ціле: або розмістити всі Podʼи, або жодного; тримати їх поряд у мережі; витісняти всю групу, а не окремі Podʼи. Починаючи з Kubernetes v1.35, ініціатива планування з урахуванням робочих навантажень (WAS) крок за кроком додає ці можливості до `kube-scheduler`.

У Kubernetes v1.38 планування з урахуванням топології та API CompositePodGroup переходять до бета-версії. Вони приєднуються до групового планування й витіснення з урахуванням робочих навантажень, що перейшли до бета-версії у v1.37. Уперше все ядро WAS має бета-статус. Для контролерів робочих навантажень також зʼявляється спільна мова: будівельні блоки, які вбудовуються у власні API, переходять до бета-версії разом із ядром. Тож групове планування або обмеження топології виглядають однаково для Job, Deployment чи будь-якого іншого робочого навантаження з відповідним контролером. Інтеграцію з Job переведено до бета-версії, а інтеграція з Deployment уперше зʼявляється в альфа-версії.

У цьому випуску йдеться не стільки про нові концепції, скільки про надійність наявних. `kube-apiserver` і `kube-scheduler` тепер застосовують однакові правила узгодженості на кожному рівні робочого навантаження, помилки планування повідомляються в обʼєктах, які ви перевіряли б насамперед, під час витіснення перевага надається менш витратним цілям, а планування з урахуванням топології швидко працює у великих кластерах, бо більше не оцінює кожне можливе розміщення.

## Планування з урахуванням робочих навантажень у v1.38: коротко {#was-core}

| Сфера | KEP | Статус у v1.38 | Функціональна можливість | Зміни від v1.37 |
| --- | --- | --- | --- | --- |
| [Групове планування, API Workload і PodGroup](#gang-scheduling) | [KEP-4671](https://www.kubernetes.dev/resources/keps/4671/) | Бета | `GenericWorkload` | Залишається в бета-версії |
| [Витіснення з урахуванням робочого навантаження](#workload-aware-preemption) | [KEP-5710](https://www.kubernetes.dev/resources/keps/5710/) | Бета | `GenericWorkload` | Залишається в бета-версії; поле `preemptionPolicy` PodGroup переходить до бета-версії |
| [Планування з урахуванням топології](#topology-aware-scheduling) | [KEP-5732](https://www.kubernetes.dev/resources/keps/5732/) | Бета | `TopologyAwareWorkloadScheduling` | Переходить з альфа-версії |
| [API CompositePodGroup](#compositepodgroup-api) | [KEP-6012](https://www.kubernetes.dev/resources/keps/6012/) | Бета | `CompositePodGroup` | Переходить з альфа-версії; тепер обслуговується у `v1beta1` |
| [API інтеграції контролерів](#controller-integration-apis) | [KEP-6089](https://www.kubernetes.dev/resources/keps/6089/) | Бета | Власного перемикача немає | Переходить з альфа-версії; будівельні блоки перенесено до `scheduling.k8s.io/v1` |
| [Інтеграція контролера Job](#job-integration) | [KEP-5547](https://www.kubernetes.dev/resources/keps/5547/) | Бета | `WorkloadWithJob` | Переходить з альфа-версії |
| [Інтеграція контролера Deployment](#deployment-integration) | [KEP-6276](https://www.kubernetes.dev/resources/keps/6276/) | Альфа | `WorkloadWithDeployment` | Нова у v1.38 |

Усі ці функціональні можливості типово вимкнені; група API `scheduling.k8s.io/v1beta1` також типово вимкнена. У розділі [Початок роботи](#getting-started) наведено інструкції, що саме потрібно ввімкнути.

Спершу планували, що у цьому випуску API Workload і PodGroup, групове планування та витіснення з урахуванням робочого навантаження перейдуть до загальної доступності (GA). Оскільки роботу над витісненням ще не завершено, вони залишаться в бета-версії ще на один випуск, а перехід до GA тепер заплановано на v1.39.

Якщо ви випробовували будь-яку з цих функцій у v1.37, наприкінці кожного розділу нижче наведено зміни, які варто перевірити перед оновленням.

## Групове планування й API Workload та PodGroup {#gang-scheduling}

API Workload і PodGroup, а також групове планування залишаються в бета-версії у v1.38. Основна робота цього випуску стосувалася точки розширення, на якій базується групове планування, і зрозумілого пояснення причин, через які групу не вдається запланувати.

### `PlacementFeasible` тепер є налаштовуваною точкою розширення {#placementfeasible-is-now-a-configurable-extension-point}

Під час [циклу планування PodGroup](/docs/concepts/scheduling-eviction/podgroup-scheduling/) `kube-scheduler` оцінює Pod групи один за одним на основі одного знімка кластера. Після кожного Podʼа втулки `PlacementFeasible` перевіряють, чи виконує PodGroup свої вимоги або ще може їх виконати, щоб планувальник міг завчасно припинити роботу, якщо це неможливо. Втулок `GangScheduling` використовує цю перевірку, щоб забезпечити `minCount`. Для CompositePodGroup така сама перевірка виконується після оцінювання кожної дочірньої групи — завдяки цьому `GangScheduling` забезпечує `minGroupCount`.

Починаючи з v1.38, `placementFeasible` можна налаштувати у [`KubeSchedulerConfiguration`](/docs/reference/scheduling/config/#extension-points), як і будь-яку іншу точку розширення. Це дає стороннім втулкам змогу додавати власні правила придатності PodGroup. Оскільки ця точка розширення замінила функціональність, для якої групове планування раніше використовувало `Permit`, втулок `GangScheduling` більше не реалізує `Permit` — він працює лише через `PreEnqueue` і `PlacementFeasible`.

### Зрозуміліші причини, через які групу не можна запланувати {#clearer-reasons-when-a-group-cannot-be-scheduled}

Якщо планування всієї PodGroup не вдається, її Podʼи більше не повторюють подробиці помилки групи. Стан `PodScheduled` Podʼа лише посилається на групу (`parent pod group "training-workers" is unschedulable`), а подробиці один раз записуються в стан `PodGroupInitiallyScheduled` PodGroup. Якщо група не може досягти `minCount`, стан тепер повідомляє, наскільки це вдалося: скільки Podʼів заплановано, скільки виявилися непридатними до планування і скільки ще не оцінено.

Нова причина `PodGroupError` відокремлює проблеми конфігурації від нестачі ресурсів. Якщо в Podʼів групи не однаковий `schedulerName` або вони не відповідають `priority` чи `preemptionPolicy` групи, планувальник повідомляє про `PodGroupError` у PodGroup, а не намагається її запланувати.

### Примітка для авторів контролерів {#a-note-for-controller-authors}

`kube-scheduler` ідентифікує PodGroup за простором імен і назвою. Якщо контролер замінює PodGroup новою з тією самою назвою, але іншою політикою планування, Podʼи можуть бути розміщені відповідно до неправильної політики. Для кожного екземпляра PodGroup під час виконання використовуйте нову назву, наприклад сформовану на основі UID обʼєкта-власника.

### Метрики {#gang-scheduling-metrics}

Метрики планування PodGroup і черги тепер розрізняють PodGroup і CompositePodGroup:

* `scheduler_podgroup_schedule_attempts_total`, `scheduler_podgroup_scheduling_attempt_duration_seconds` і `scheduler_podgroup_scheduling_algorithm_duration_seconds` отримали нову мітку `entity` (`podgroup` або `compositepodgroup`). `scheduler_podgroup_scheduling_algorithm_duration_seconds` також отримала мітку `profile`.
* Мітку `type` метрик `scheduler_queued_entities` і `scheduler_queue_incoming_entities_total` перейменовано на `entity` (`pod`, `podgroup` або `compositepodgroup`).

**Інші покращення:**

* Після того як `PodGroupInitiallyScheduled` отримує значення `True`, вона залишається `True`: виправлено стан гонитви, через який її можна було знову змінити на `False`.
* Оптимізовано чергу планування для PodGroup, які ще очікують створення своїх Podʼів.
* Якщо PodGroup видалено й створено знову з тією самою назвою, поки спостереження планувальника перервано, планувальник тепер вважає її новим обʼєктом, а не оновленням старого.

**Оновлення з v1.37:**

* Якщо у визначеному користувачем `KubeSchedulerConfiguration` у розділі `plugins.permit.enabled` вказано `GangScheduling`, видаліть цей запис перед оновленням; інакше `kube-scheduler` не запуститься.
* Оновіть інформаційні панелі й сповіщення, які фільтрують `scheduler_queued_entities` або `scheduler_queue_incoming_entities_total` за міткою `type`; тепер мітка називається `entity`.

## Витіснення з урахуванням робочого навантаження {#workload-aware-preemption}

Витіснення з урахуванням робочого навантаження дає `kube-scheduler` змогу одночасно виселяти Podʼи і групи з нижчим пріоритетом на багатьох вузлах, щоб звільнити місце для цілої PodGroup, дотримуючись `disruptionMode` груп, які витісняються. У v1.38 ця функція залишається в бета-версії та керується функціональною можливістю `GenericWorkload`; також вона значно краще вибирає цілі витіснення.

### Ранжування вузлів з урахуванням цілей витіснення {#victim-aware-node-ranking}

Щоб звільнити місце для PodGroup, планувальник моделює вилучення всіх можливих цілей, один раз запускає алгоритм планування PodGroup, а потім повертає до роботи якомога більше цілей. Раніше під час цього модельованого проходу всі вузли виглядали однаково порожніми. Тому Podʼи групи, що витісняла інші, могли розосереджуватися на вузлах із дорогими для витіснення Podʼами, хоча були доступні вільні вузли або вузли, які вже звільнялися для тієї самої групи.

У v1.38 втулок `DefaultPreemption` ранжує вузли-кандидати за вартістю витіснення перед фільтрацією й оцінюванням кожного Podʼа групи. Коли Pod групи тимчасово розміщується на вузлі, усі потенційні цілі на ньому стають *приреченими на витіснення*. Це спрощення прискорює ранжування, але наприкінці приречену ціль іще можна повернути до роботи. Ранжування працює так:

1. Найвище ранжуються вузли, де не потрібно додатково нікого виселяти. Це вузли без потенційних цілей і вузли, чиї цілі вже було приречено попередніми Podʼами тієї самої групи (наприклад, решта вузлів багатовузлової групи-цілі з режимом переривання `all`).
2. Інші вузли впорядковуються за вартістю витіснення: спершу менше порушень PodDisruptionBudget, потім цілі з нижчим пріоритетом, далі — менша кількість цілей кожного рівня пріоритету, а насамкінець — менш важливі типи цілей (окремі Pod перед PodGroup із режимом `all`, PodGroup перед CompositePodGroup, менші групи перед більшими).
3. Втулки оцінювання лише розрізняють придатні вузли з однаковим найкращим рангом.
4. Ранг перераховується для кожного Podʼа групи, тож наступні Podʼи враховують цілі, приречені попередніми.

У результаті планувальник спершу розміщує Podʼи, що витісняють, на вільних вузлах і вузлах із групами-цілями, для яких витіснення вже заплановано, мінімізуючи непотрібні виселення в решті кластера. Щоб відстежувати приречені цілі, `DefaultPreemption` тепер також реалізує точку розширення `Reserve`, яка типово вмикається разом із функціональною можливістю `GenericWorkload`.

### Політика витіснення на рівні групи переходить до бета-версії {#group-level-preemption-policy-joins-the-beta}

У v1.37 поля `preemptionPolicy` зʼявилися в PodGroup, CompositePodGroup і шаблонах Workload за окремою альфа-функціональною можливістю `PodGroupPreemptionPolicy`. У v1.38 цю можливість вилучено, а поле входить до бета-версії API, керованої `GenericWorkload` (а для CompositePodGroup — також `CompositePodGroup`).

Поле працює так само, як `preemptionPolicy` у Podʼі: під час створення PodGroup або CompositePodGroup, якщо поле не вказане, контролер допуску пріоритету заповнює його з PriorityClass групи або глобального типового класу. Воно є визначальним для всієї групи. PodGroup із `preemptionPolicy: Never` ніколи не ініціює витіснення з урахуванням робочого навантаження, а політика кожного Pod групи має збігатися з політикою групи:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority-nonpreempting
value: 1000000
preemptionPolicy: Never
---
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: analytics-workers
spec:
  priorityClassName: high-priority-nonpreempting
  # Значення preemptionPolicy: Never береться з PriorityClass.
  schedulingPolicy:
    gang:
      minCount: 8
```

Із цим повʼязані два правила узгодженості:

* `kube-apiserver` відхиляє нові Workload, шаблони яких не мають однакового `preemptionPolicy`, як і раніше відхилялися значення `priorityClassName` і `priority`, що не збігаються.
* `kube-scheduler` не планує PodGroup, якщо політики її Podʼів не відповідають `preemptionPolicy` групи, і повідомляє про невідповідність із причиною `PodGroupError`.

Створені у v1.37 PodGroup без `preemptionPolicy` продовжують працювати: планувальник використовує попередню поведінку, вимагаючи спільної `preemptionPolicy` для всіх Podʼів групи й застосовуючи її до групи.

### Метрики {#metrics}

Метрики витіснення з урахуванням робочого навантаження тепер розрізняють PodGroup і CompositePodGroup, які ініціюють витіснення, а також повідомляють тип виселених цілей:

* `scheduler_workload_preemption_attempts_total` і `scheduler_workload_preemption_victims` отримали нову мітку `preemptor` (`podgroup` або `compositepodgroup`).
* `scheduler_preemption_evaluation_duration_seconds` тепер указує `compositepodgroup` для ініціаторів CompositePodGroup.
* `scheduler_preemption_workload_disruptions` отримала нову мітку `victim`. Переривання означає або виселення цілої групи в режимі `all` (значення `victim` — `podgroup` або `compositepodgroup`, тип її найвищої групи `all`), або виселення окремого Pod (`victim="pod"`).
* `scheduler_framework_extension_point_duration_seconds` звітує про час ранжування вузлів під час витіснення з `extension_point="RankNodes"`.

**Інші покращення:**

* Для режиму переривання `all` тепер потрібна політика планування `gang`: `kube-apiserver` відхиляє нові PodGroup, CompositePodGroup і шаблони Workload, які поєднують `all` із політикою `basic`. Наявні обʼєкти й надалі можна оновлювати.
* Podʼи із групи, що має режим переривання `single`, виселяються окремо. Тому під час вибору цілей планувальник тепер ранжує їх як окремі Podʼи з таким самим пріоритетом. Раніше такі Podʼи без потреби вважалися важливішими за окремі Podʼи того самого пріоритету, через що першими виселяли окремі Podʼи.
* Виправлено обробку номінацій PodGroup: застарілі `nominatedNodeName` невдалих або нерозміщених PodGroup Podʼів очищуються, як і номінації Podʼів із нижчим пріоритетом на вузлах, призначених PodGroup, що виконує витіснення.
* Під час запуску `kube-scheduler` повідомляє про помилку для кожного ввімкненого втулка `PostFilter`, який не ввімкнено також у `PodGroupPostFilter`, оскільки такі втулки ніколи не запускаються для Podʼів із PodGroup.

**Оновлення з v1.37:**

* Вилучіть `PodGroupPreemptionPolicy` з прапорців `--feature-gates`; компоненти Kubernetes відмовляються запускатися з невідповідною функціональною можливістю.
* Нові Workload мають використовувати однакову `preemptionPolicy` у всіх шаблонах; відхиляється також комбінація заданих і незаданих значень.
* Нові PodGroup, CompositePodGroup і шаблони Workload більше не можуть поєднувати режим переривання `all` із політикою планування `basic`.
* Якщо власна `KubeSchedulerConfiguration` вимикає `DefaultPreemption` у точці розширення `Reserve`, витіснення з урахуванням робочого навантаження повертається до вибору вузлів без ранжування.
* Оновіть інформаційні панелі з урахуванням змін метрик витіснення.

## Планування з урахуванням топології {#topology-aware-scheduling}

Планування з урахуванням топології (TAS) тримає Podʼи групи в одному домені топології, наприклад стійці або зоні. Це важливо для розподіленого навчання й інших робочих навантажень, чутливих до мережевої затримки між Podʼами. Щоб запросити таке розміщення, задайте обмеження топології в PodGroup або в її шаблоні Workload:

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: training-workers
spec:
  schedulingPolicy:
    gang:
      minCount: 8
  schedulingConstraints:
    topology:
    - key: topology.example.com/rack
```

Для такої групи `kube-scheduler` формує кандидатні розміщення — по одному для кожного значення мітки стійки, перевіряє, чи вміщується група в кожне з них, і вибирає найкращий припустимий варіант. У v1.38 TAS переходить до бета-версії за функціональною можливістю `TopologyAwareWorkloadScheduling`. Бета-версія зосереджена на передбачуваній продуктивності у великих кластерах і якісній взаємодії з іншими компонентами ядра WAS.

### Обмежене оцінювання розміщень {#bounded-placement-evaluation}

Перевірка розміщення потребує моделювання всієї групи на вузлах цього розміщення, тому у великих кластерах із детальними ключами топології перевірка кожного варіанта стає дорогою. Подібно до того, як `percentageOfNodesToScore` обмежує оцінювання вузлів для окремих Podʼів, нове налаштування `percentageOfPlacementsToScore` обмежує кількість придатних розміщень, які шукає планувальник, перш ніж припинити пошук і оцінити знайдені. Наприклад, якщо згенеровано 500 розміщень, а значення дорівнює 30, планувальник зупиниться, знайшовши 150 придатних варіантів. Налаштувати значення можна глобально або окремо для профілю планування:

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
percentageOfPlacementsToScore: 30
profiles:
- schedulerName: default-scheduler
```

Якщо параметр не задано або він дорівнює `0`, планувальник адаптує відсоток до розміру задачі. Значення лінійно зменшується від 100%, коли загальна кількість вузлів у згенерованих розміщеннях мала, до 10% за 5000 вузлів і продовжує спадати, але не нижче 5%. Планувальник завжди намагається знайти щонайменше одне придатне розміщення.

### Витіснення й номіновані вузли {#preemption-and-nominated-nodes}

TAS взаємодіє з витісненням з урахуванням робочого навантаження: якщо в жодному домені топології немає достатньо вільних ресурсів, планувальник може витіснити робочі навантаження нижчого пріоритету, щоб звільнити місце для групи в одному домені. Після витіснення Podʼа групи номінуються на вузли, ресурси яких звільняються. Під час вибору розміщення ці номінації враховуються: спочатку оцінюється розміщення з номінованими вузлами, щоб група не потрапила до іншого домену, ніж той, де щойно виселили цілі. Це працює і в ієрархіях CompositePodGroup.

### Композиційне створення розміщень {#composable-placement-generation}

Тепер можна налаштувати кілька втулків `PlacementGenerate`. Планувальник запускає їх незалежно й перетинає результати, тож можна поєднувати розміщення на основі топології з розміщеннями, створеними іншим втулком, наприклад стороннім.

**Інші покращення:**

* Вузли з порожнім значенням мітки топології більше не вважаються доменом топології.
* Метрики розміщення (`scheduler_generated_placements_total`, `scheduler_placement_evaluations_total` і `scheduler_placement_evaluation_duration_seconds`) тепер розрізняють PodGroup і CompositePodGroup.
* Як і у v1.37, для кожної групи можна вказати лише одне обмеження топології.

**Оновлення з v1.37:**

* Якщо ввімкнено `TopologyAwareWorkloadScheduling`, планувальник тепер типово оцінює адаптивну підмножину розміщень. Щоб і надалі оцінювати всі розміщення, як у v1.37, задайте `percentageOfPlacementsToScore: 100`.

## API CompositePodGroup {#compositepodgroup-api}

API CompositePodGroup, представлений у v1.37, дає змогу описувати багаторівневі вимоги до планування за допомогою деревоподібної ієрархії з CompositePodGroup (що обʼєднують інші групи) та PodGroup (що обʼєднують Podʼи). `kube-scheduler` розглядає таке дерево як одну одиницю планування й намагається виконати вимоги на кожному його рівні.

У v1.38 API CompositePodGroup переходить до бета-версії та обслуговується у `scheduling.k8s.io/v1beta1` з функціональною можливістю `CompositePodGroup`. У бета-версії покращено еластичність, продуктивність, спостережуваність і перевірку цієї функції.

### Стан на кожному рівні ієрархії {#status-at-every-level-of-the-hierarchy}

У v1.38 `kube-scheduler` заповнює `status.conditions` у кожній CompositePodGroup ієрархії. Після кожної спроби планування планувальник задає стан `CompositePodGroupInitiallyScheduled` із відповідною причиною, вказуючи, чи було початково заплановано групу. Після того як стан отримує значення `True`, він не повертається до `False`, якщо Pod або дочірні групи пізніше виселяються чи не проходять наступні цикли планування.

Помилки планування також поширюються вниз по дереву груп. Якщо батьківську CompositePodGroup не можна запланувати, дочірні групи, які самостійно помістилися б (або планування яких пропущено після того, як стало неможливо виконати політику батьківської групи), теж не привʼязуються. Планувальник позначає такі дочірні групи як `Unschedulable` із повідомленням, що називає групу-предка, планування якої не вдалося.

### Еластичні ієрархії зі змінним `minGroupCount` {#elastic-hierarchies-with-a-mutable-mingroupcount}

Поле `minGroupCount` у політиці планування `gang` для CompositePodGroup і CompositePodGroupTemplate тепер можна змінювати, як і `minCount` в API PodGroup. Контролер робочого навантаження може зменшити його, щоб умістити меншу частину багаторівневого робочого навантаження, або збільшити в міру його зростання.

Зміни застосовуються в майбутніх циклах планування й не впливають на вже заплановані Podʼи. Коли `minGroupCount` зменшується, планувальник знову ставить очікувану ієрархію в чергу для повторної спроби планування.

### Суворіша перевірка й захист від видалення {#stricter-validation-and-deletion-protection}

* `kube-apiserver` відхиляє Workload, шаблони яких порушують правила звʼязку батьківських і дочірніх груп: дочірні шаблони `CompositePodGroupTemplate` із політикою `gang` мають також використовувати політику `gang`, а дочірні шаблони шаблону з режимом переривання `all` мають використовувати режим `all`.
* `kube-scheduler` розширює перевірку ієрархії під час виконання: усі групи мають посилатися на той самий Workload; усі Pod мають спільний `schedulerName`; усі групи й Podʼи мають спільні `priority` і `preemptionPolicy`. Політики й режими переривання мають відповідати тим самим правилам батьківських і дочірніх обʼєктів, що й шаблони в API Workload. Про порушення повідомляють у статусах груп із причинами `CompositePodGroupError` і `PodGroupError`.
* Максимальну глибину ієрархії збільшено з 4 до 5 рівнів. Тепер над кінцевими PodGroup може бути до чотирьох рівнів CompositePodGroup.
* Фіналізатор `scheduling.k8s.io/compositepodgroup-protection`, що автоматично додається під час допуску й вилучається `kube-controller-manager`, не дає видалити CompositePodGroup, доки на неї посилаються дочірні групи. Це гарантує очищення ієрархії знизу догори.

### Проєктування ієрархій для ефективного планування {#designing-hierarchies-that-schedule-well}

Пошук придатного розміщення багаторівневого робочого навантаження — NP-складна задача, тому `kube-scheduler` оцінює дочірні групи жадібно, за один прохід і без повернення до попередніх кроків. Якщо дочірні групи з різними вимогами до ресурсів і планування конкурують за ті самі вузли, порядок оцінювання може визначати, чи вдасться знайти розміщення. Наприклад, гнучкіша група, розміщена першою, може використати ресурси, потрібні групі з суворішими вимогами.

Тепер документація містить [рекомендації з проєктування робочих навантажень](/docs/concepts/scheduling-eviction/podgroup-scheduling/#workload-design-recommendations), які збільшують шанси успішного розміщення робочого навантаження в кластері з обмеженими ресурсами.

**Оновлення з v1.37:**

* Переведіть маніфести й клієнти CompositePodGroup із `scheduling.k8s.io/v1alpha3` на `scheduling.k8s.io/v1beta1`. Після міграції більше не потрібно вмикати версію API `scheduling.k8s.io/v1alpha3`.
* Ієрархії, що порушують описані вище правила перевірки під час виконання, більше не плануються. `kube-scheduler` повідомляє про причину `CompositePodGroupError` у відповідних CompositePodGroup і `PodGroupError` у кінцевих PodGroup.

## API інтеграції контролерів {#controller-integration-apis}

Більшість користувачів не створюють обʼєкти Workload і PodGroup вручну. Вони очікують, що це робитимуть контролери робочих навантажень, наприклад Job, JobSet або оператор навчання. У Kubernetes v1.37 зʼявилися API інтеграції контролерів. Вони надають авторам контролерів два інструменти:

* повторно використовувані будівельні блоки для політики планування, обмежень планування, режиму переривання та спільних ResourceClaim. Контролер вбудовує ці структури у власний API, щоб користувачі однаково налаштовували планування з урахуванням робочих навантажень у різних контролерах;
* бібліотеку Go `workloadbuilder`, що перевіряє конфігурацію планування та компілює її в обʼєкти Workload, PodGroup і CompositePodGroup.

У v1.38 API інтеграції контролерів переходять до бета-версії. Наприклад, у цьому Job використовуються будівельні блоки в полі `spec.scheduling`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: training
spec:
  parallelism: 8
  completions: 8
  scheduling:
    schedulingPolicy:
      gang:
        minCount: 8
    schedulingConstraints:
      topology:
      - key: topology.example.com/rack
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: worker
        image: registry.example/training:latest
```

Контролер Job компілює `spec.scheduling` у Workload і PodGroup, а `kube-scheduler` розміщує всі 8 Podʼів в одній стійці або не розміщує жодного.

### Будівельні блоки переходять до `scheduling.k8s.io/v1` {#building-blocks-move-to-scheduling-k8s-io-v1}

Контролери вбудовують будівельні блоки безпосередньо у стабільні API `v1`, наприклад у `spec.scheduling` Job `batch/v1` або Deployment `apps/v1`. Перенесення вбудованих типів через тимчасовий пакет `v1beta1` порушило б клієнтський код, тому будівельні блоки безпосередньо перенесено до `k8s.io/api/scheduling/v1`. Нижче показано, як API Job їх обʼєднує:

```go
import schedulingv1 "k8s.io/api/scheduling/v1"

// JobSchedulingConfiguration — тип поля spec.scheduling ресурсу Job.
type JobSchedulingConfiguration struct {
    SchedulingPolicy      *schedulingv1.WorkloadPodGroupSchedulingPolicy
    SchedulingConstraints *schedulingv1.WorkloadPodGroupSchedulingConstraints
    DisruptionMode        *schedulingv1.WorkloadPodGroupDisruptionMode
    ResourceClaims        []schedulingv1.WorkloadPodGroupResourceClaim
}
```

Типи в `k8s.io/api/scheduling/v1alpha3` залишаються псевдонімами типів Go для типів `v1`. Наявні контролери й надалі компілюються, поки їхні супроводжувачі оновлюють імпорти. Блоки обмежень кінцевої групи (`WorkloadPodGroupSchedulingConstraints`) і складеної групи (`WorkloadCompositePodGroupSchedulingConstraints`) тепер використовують спільний тип `WorkloadTopologyConstraint`. CompositePodGroup поки не підтримує ResourceClaim, тому відповідного будівельного блока для складених груп немає. Будівельні блоки не є окремими ресурсами API й не мають власної функціональної можливості. Користувачі взаємодіють із ними лише через контролери, у які вони вбудовані.

### Строгіша й корисніша бібліотека `workloadbuilder` {#a-stricter-more-helpful-workloadbuilder}

У v1.38 до бібліотеки `workloadbuilder` додано кілька покращень:

* Вона компілює обʼєкти Workload, PodGroup і CompositePodGroup у `scheduling.k8s.io/v1beta1`.
* Перевіряє ті самі правила ієрархії, які `kube-apiserver` застосовує до обʼєктів Workload. Вони охоплюють обмеження глибини й розміру, дочірні групи `gang` у батьківських `gang`, дочірні `all` у батьківських `all` та спільний `priorityClassName` у всьому дереві. Помилки перевірки вказують шляхи полів API контролера, щоб він міг завчасно відхилити неприпустимі дані.
* Підтримує перевірку під час оновлення через `ValidationInput.OldRoot`. Контролери передають стару конфігурацію, щоб декларативна перевірка забезпечувала незмінність, а кожен контролер сам визначав поля, які мають залишатися незмінними.
* Копіює `preemptionPolicy` кожного шаблону до створених ним обʼєктів PodGroup і CompositePodGroup.
* Надає `GenerateWorkloadName` і `GeneratePodGroupName`. Ці допоміжні функції формують детерміновані назви на основі UID власника. Тому повторно створений власник не конфліктує із залишковими обʼєктами, а сусідні власники отримують окремі PodGroup.

Якщо під час оновлення вхідні дані планування не змінюються, пропускайте `Validate`. Цей шаблон перевірки зі збереженням наявних значень гарантує, що суворіші перевірки майбутніх випусків не порушать роботу вже збережених обʼєктів.

Якщо функціональна можливість вимкнена, `kube-apiserver` мовчки відкидає скомпільовані поля, залежні від неї. Наприклад, якщо вимкнено `TopologyAwareWorkloadScheduling`, `kube-apiserver` відкидає `schedulingConstraints` без повідомлення про помилку. Тому успішна відповідь на запит створення не гарантує, що API-сервер зберіг усі поля.

### Делегування створення груп між контролерами {#delegating-group-creation-across-controllers}

Деякі контролери створюють проміжні обʼєкти, які контролери нижчого рівня перетворюють на Podʼи. Наприклад, Kubeflow TrainJob створює JobSet, а той — Job. Контролер TrainJob може скомпілювати Workload для всього навчального запуску, але не може створити PodGroup для кожного Job, оскільки сам не створює ці Job.

У таких ланцюжках батьківський контролер передає метадані планування дочірньому обʼєкту через стандартні анотації:

* `scheduling.k8s.io/workload-name` (нова у v1.38) містить назву Workload із шаблоном, щоб контролер на будь-якому рівні міг безпосередньо його отримати.
* `scheduling.k8s.io/group-template-name` містить назву PodGroupTemplate або CompositePodGroupTemplate, з якого потрібно створити групи.
* `scheduling.k8s.io/parent-compositepodgroup` містить назву батьківської CompositePodGroup, до якої приєднуються нові групи.

Батьківський контролер має разом задати `scheduling.k8s.io/workload-name` і `scheduling.k8s.io/group-template-name` як непорожні незмінні значення й не задавати вбудоване `spec.scheduling`. Контролер нижчого рівня читає ці анотації, отримує Workload і передає його до `NewBuilderFromExistingWorkload`. Потім він викликає `NewPodGroup` або `NewCompositePodGroup`, щоб створити робочі групи, не компілюючи Workload повторно. Вбудовані контролери Job, Deployment і ReplicaSet враховують анотації Workload і шаблонів; контролер Job також враховує анотацію батьківської групи.

### Інтеграція Job переходить до бета-версії {#job-integration}

На основі цих будівельних блоків і `workloadbuilder` [інтеграція контролера Job](/docs/concepts/workloads/controllers/job/#integrate-with-workload-apis) у v1.38 переходить до бета-версії з функціональною можливістю `WorkloadWithJob`. Основні зміни з v1.37:

* Job із власником (наприклад, створені CronJob), у яких не задано `spec.scheduling`, більше не отримують обʼєкти Workload і PodGroup із базовою конфігурацією. Job із заданим `spec.scheduling` завжди отримує Workload і PodGroup. Job без цього поля отримує типові параметри `basic`, лише якщо не має власника-контролера.
* Коли Job призупиняється, контролер видаляє належний йому PodGroup, але зберігає Workload. Після відновлення Job контролер створює новий PodGroup із цього Workload.
* Якщо обʼєкти планування, на які є посилання, відсутні або неприпустимі, контролер задає новий стан `SchedulingBlocked` і призупиняє створення Podʼа замість того, щоб завершити Job помилкою.
* Контролер Job враховує всі три анотації делегування (`workload-name`, `group-template-name` і `parent-compositepodgroup`), щоб контролери вищого рівня могли доручити йому створення PodGroup.

### Інтеграція Deployment зʼявляється в альфа-версії {#deployment-integration}

У v1.38 [контролери Deployment і ReplicaSet](/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management) отримують альфа-інтеграцію з функціональною можливістю `WorkloadWithDeployment`. Deployment може оголосити `spec.scheduling`, використовуючи ті самі будівельні блоки, що й Job. Контролер Deployment компілює `spec.scheduling` в один Workload і передає анотації делегування кожному ReplicaSet. Потім контролер ReplicaSet створює один PodGroup для кожного активного ReplicaSet перед створенням Podʼа. Для групового планування Deployment потрібна стратегія `Recreate`. Якщо в Deployment не задано `spec.scheduling`, контролери не створюють обʼєктів Workload або PodGroup.

### Використання в екосистемі {#ecosystem-adoption}

Кілька сторонніх контролерів робочих навантажень уже використовують будівельні блоки й `workloadbuilder`:

* [JobSet](https://github.com/kubernetes-sigs/jobset), [LeaderWorkerSet](https://github.com/kubernetes-sigs/lws) і [Kubeflow Trainer](https://github.com/kubeflow/trainer) обʼєднали початкові інтеграції на основі `workloadbuilder`.
* Для [Spark Operator](https://github.com/kubeflow/spark-operator) триває проєктування й реалізація.

**Оновлення з v1.37:**

* Автори контролерів: імпортуйте будівельні блоки з `k8s.io/api/scheduling/v1`. Псевдоніми `v1alpha3` і далі підтримують наявний код, але новий код має використовувати `v1`.
* Автори контролерів: поле топології будівельних блоків (`WorkloadPodGroupSchedulingConstraints` і `WorkloadCompositePodGroupSchedulingConstraints`) тепер має тип `WorkloadTopologyConstraint`. Код, що заповнює його значенням `v1alpha3.TopologyConstraint`, більше не скомпілюється. Самі API PodGroup і CompositePodGroup і надалі використовують `TopologyConstraint`.
* Автори контролерів: оновіть виклики `BuildWorkload`, `NewPodGroup` і `NewCompositePodGroup`, щоб вони очікували обʼєкти `scheduling.k8s.io/v1beta1`.
* Автори контролерів: якщо вхідні дані планування не змінюються під час оновлення, пропускайте `Validate`. Якщо змінюються, передавайте `ValidationInput.OldRoot`, щоб декларативна перевірка забезпечувала незмінність. Також врахуйте, що `Validate` відхиляє неприпустимі дерева, наприклад дочірні `basic` у батьківському `gang` або різні значення `priorityClassName`.
* Автори контролерів: перегляньте `AllowedPolicies` і `AllowedDisruptionModes`. Порожній список дозволених значень тепер відхиляє все, зокрема неявні типові `basic` і `single`.
* Користувачі `WorkloadWithJob`: Job із власником (наприклад, дочірні Job CronJob) без `spec.scheduling` більше не отримують обʼєкти Workload або PodGroup. Під час призупинення Job контролер тепер видаляє її PodGroup до відновлення.

## Що далі? {#whats-next}

Після того як усе ядро перейшло до бета-версії, [робоча група з планування з урахуванням робочих навантажень](https://www.kubernetes.dev/community/community-groups/wg/workload-aware-scheduling/) зосередиться на зрілості й поширенні функції:

* **GA для основи**: API Workload і PodGroup, групове планування, витіснення з урахуванням робочого навантаження та API інтеграції контролерів мають перейти до GA у v1.39. Планування з урахуванням топології й API CompositePodGroup перейдуть пізніше, у міру готовності.
* **Інтеграція з екосистемою**: допомогти контролерам, як-от [JobSet](https://github.com/kubernetes-sigs/jobset) і [LeaderWorkerSet](https://github.com/kubernetes-sigs/lws), завершити інтеграцію на основі API інтеграції контролерів, а також узгодити системи черг, як-от [Kueue](https://kueue.sigs.k8s.io/), із плануванням з урахуванням робочих навантажень. Тоді жодній із цих систем не доведеться самостійно реалізовувати групове планування й розміщення з урахуванням топології.
* **Ваш відгук**: бета-версія — найкращий час повідомити, що не працює для ваших робочих навантажень, поки API ще можна змінювати.

Пріоритети й порядок цієї роботи можуть змінитися.

## Початок роботи {#getting-started}

Функції планування з цього допису типово вимкнені. Щоб випробувати їх у тестовому кластері:

1. Увімкніть групу {{< glossary_tooltip text="API" term_id="api-group" >}} `scheduling.k8s.io/v1beta1` на `kube-apiserver`, задавши `--runtime-config=scheduling.k8s.io/v1beta1=true`.
2. Увімкніть потрібні функціональні можливості:
   * [`GenericWorkload`](/docs/reference/command-line-tools-reference/feature-gates/#GenericWorkload) на `kube-apiserver`, `kube-controller-manager` і `kube-scheduler` вмикає API Workload і PodGroup, групове планування та витіснення з урахуванням робочих навантажень.
   * [`TopologyAwareWorkloadScheduling`](/docs/reference/command-line-tools-reference/feature-gates/#TopologyAwareWorkloadScheduling) на `kube-apiserver` і `kube-scheduler` вмикає планування з урахуванням топології. Для нього потрібен `GenericWorkload`.
   * [`CompositePodGroup`](/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup) на `kube-apiserver`, `kube-controller-manager` і `kube-scheduler` вмикає API CompositePodGroup. На кожному компоненті, де її ввімкнено, потрібні також `GenericWorkload` і `TopologyAwareWorkloadScheduling`.
   * [`WorkloadWithJob`](/docs/reference/command-line-tools-reference/feature-gates/#WorkloadWithJob) на `kube-apiserver` і `kube-controller-manager` дає Job змогу запитувати ці функції через `spec.scheduling`. Потрібен `GenericWorkload`.
   * [`WorkloadWithDeployment`](/docs/reference/command-line-tools-reference/feature-gates/#WorkloadWithDeployment) (альфа-версія) на `kube-apiserver` і `kube-controller-manager` дає Deployment змогу запитувати ці функції через `spec.scheduling`. Потрібен `GenericWorkload`.

Наприклад, щоб увімкнути все:

```shell
# kube-apiserver
--runtime-config=scheduling.k8s.io/v1beta1=true
--feature-gates=GenericWorkload=true,TopologyAwareWorkloadScheduling=true,CompositePodGroup=true,WorkloadWithJob=true,WorkloadWithDeployment=true

# kube-controller-manager
--feature-gates=GenericWorkload=true,TopologyAwareWorkloadScheduling=true,CompositePodGroup=true,WorkloadWithJob=true,WorkloadWithDeployment=true

# kube-scheduler
--feature-gates=GenericWorkload=true,TopologyAwareWorkloadScheduling=true,CompositePodGroup=true
```

Якщо ви супроводжуєте контролер робочого навантаження, будівельні блоки містяться в пакунку `k8s.io/api/scheduling/v1`, а бібліотека `workloadbuilder` із прикладами використання — у [`k8s.io/component-helpers`](https://github.com/kubernetes/component-helpers/tree/master/scheduling/schedulingv1/workloadbuilder). Власні функціональні можливості їм не потрібні, але обʼєкти, які компілює бібліотека, доступні лише після ввімкнення групи API й перемикачів, указаних вище.

Спробуйте планування з урахуванням робочих навантажень у тестових кластерах і поділіться досвідом, щоб допомогти сформувати майбутнє планування в Kubernetes. Надіслати відгук можна:

* у [Slack (#wg-workload-aware-scheduling)](https://kubernetes.slack.com/archives/C0AHLJ0EAEL);
* на зустрічах [WG Workload-Aware Scheduling](https://www.kubernetes.dev/community/community-groups/wg/workload-aware-scheduling/) або [SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/#meetings);
* створивши [задачу](https://github.com/kubernetes/kubernetes/issues) у репозиторії Kubernetes.

## Дізнатися більше {#learn-more}

Щоб дізнатися, як використовувати ці функції, прочитайте документацію:

* [API Workload](/docs/concepts/workloads/workload-api/), [API PodGroup](/docs/concepts/workloads/podgroup-api/) і [API CompositePodGroup](/docs/concepts/workloads/compositepodgroup-api/)
* [Планування PodGroup](/docs/concepts/scheduling-eviction/podgroup-scheduling/) і [групове планування](/docs/concepts/scheduling-eviction/gang-scheduling/)
* [Витіснення з урахуванням робочого навантаження](/docs/concepts/scheduling-eviction/workload-aware-preemption/)
* [Планування робочих навантажень з урахуванням топології](/docs/concepts/workloads/workload-api/topology-aware-scheduling/)
* [API будівельних блоків планування й бібліотека `workloadbuilder`](/docs/concepts/workloads/workload-api/workloadbuilder/)
* [Інтеграція Job з API Workload](/docs/concepts/workloads/controllers/job/#integrate-with-workload-apis)
* [Автоматичне керування PodGroup для Deployment](/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management)

Щоб докладніше ознайомитися з архітектурою та проєктуванням цих функцій, прочитайте KEP:

* [KEP-4671: підтримка групового планування в Kubernetes](https://www.kubernetes.dev/resources/keps/4671/)
* [KEP-5710: витіснення з урахуванням робочих навантажень](https://www.kubernetes.dev/resources/keps/5710/)
* [KEP-5732: планування робочих навантажень з урахуванням топології](https://www.kubernetes.dev/resources/keps/5732/)
* [KEP-6012: API CompositePodGroup](https://www.kubernetes.dev/resources/keps/6012/)
* [KEP-6089: WAS: API інтеграції контролерів](https://www.kubernetes.dev/resources/keps/6089/)
* [KEP-5547: WAS: інтеграція API Workload із контролером Job](https://www.kubernetes.dev/resources/keps/5547/)
* [KEP-6276: WAS: інтеграція API Workload із контролером Deployment](https://www.kubernetes.dev/resources/keps/6276/)
