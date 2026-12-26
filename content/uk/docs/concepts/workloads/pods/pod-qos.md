---
title: Класи якості обслуговування (Quality of Service) Podʼів
content_type: concept
weight: 85
---

<!-- overview -->

На цій сторінці описано _класи якості обслуговування (Quality of Service, QoS)_ в Kubernetes і пояснено, як Kubernetes призначає кожному Podʼу клас QoS відповідно до обмежень ресурсів, указаних на рівні Podʼа або для контейнерів у цьому Podʼі. Kubernetes використовує цю класифікацію, щоб визначати, які Podʼи слід виселяти, коли на вузлі бракує доступних ресурсів.

<!-- body -->

## Класи якості обслуговування {#quality-of-service-classes}

Kubernetes класифікує Podʼи, які ви запускаєте, і призначає кожному Podʼу певний _клас якості обслуговування (QoS)_. Ця класифікація впливає на те, як Kubernetes обробляє різні Podʼи. Класифікація ґрунтується на [запитах і обмеженнях ресурсів](/docs/concepts/configuration/manage-resources-containers/), указаних на рівні Podʼа (`spec.resources`) або для {{< glossary_tooltip text="контейнерів" term_id="container" >}} у цьому Podʼі, а також на співвідношенні запитів до обмежень. Це називається класом {{< glossary_tooltip text="якості обслуговування" term_id="qos-class" >}} (QoS). Kubernetes використовує класи QoS, щоб визначати, які Pod виселяти з вузла, що зазнає [тиску на вузол](/docs/concepts/scheduling-eviction/node-pressure-eviction/). Можливі класи QoS: `Guaranteed`, `Burstable` і `BestEffort`. Коли на вузлі закінчуються ресурси, Kubernetes спочатку виселяє Pod класу `BestEffort`, потім `Burstable` і насамкінець `Guaranteed`. Якщо виселення спричинене тиском на ресурси, кандидатами на виселення є лише Podʼи, які перевищують запити ресурсів.

### Guaranteed

Podʼи класу `Guaranteed` мають найсуворіші обмеження ресурсів і найменшу ймовірність бути виселеними. Їх не буде завершено, доки вони не перевищать свої обмеження або доки на вузлі не залишиться Podʼів із нижчим пріоритетом, які можна витіснити. Такі Podʼи не можуть отримувати ресурси понад указані обмеження. Вони також можуть використовувати ексклюзивні CPU за допомогою політики керування CPU [`static`](/docs/tasks/administer-cluster/cpu-management-policies/#static-policy-configuration).

#### Критерії {#criteria}

Щоб Pod отримав клас QoS `Guaranteed`:

* Кожен контейнер у Podʼі повинен мати запит і обмеження памʼяті, причому обидва значення мають бути більшими за нуль.
* Для кожного контейнера у Podʼі обмеження памʼяті має дорівнювати запиту памʼяті.
* Кожен контейнер у Podʼі повинен мати запит і обмеження CPU, причому обидва значення мають бути більшими за нуль.
* Для кожного контейнера у Podʼі обмеження CPU має дорівнювати запиту CPU.

Якщо ж Pod натомість указує CPU або памʼять у [ресурсах на рівні Podʼа](/docs/concepts/configuration/manage-resources-containers/#pod-level-resource-specification) (`spec.resources`):

{{< feature-state feature_gate_name="PodLevelResources" >}}

* Pod повинен мати запит та обмеження памʼяті на рівні Podʼа, обидва більші за нуль, і їхні значення мають бути рівними.
* Pod повинен мати запит та обмеження CPU на рівні Podʼа, обидва більші за нуль, і їхні значення мають бути рівними.

Якщо `spec.resources` не вказує ні CPU, ні памʼять, Kubernetes визначає клас QoS Podʼа за його контейнерами.

### Burstable

Podʼи класу `Burstable` мають певні мінімальні гарантії ресурсів на основі запитів, але для них не обовʼязково вказувати конкретні обмеження. Якщо обмеження не вказано, типовим значенням стає місткість вузла, що дає змогу Podʼу гнучко збільшувати використання ресурсів, коли вони доступні. Якщо Pod виселяють через тиск на ресурси вузла, такі Podʼи виселяються лише після всіх Podʼів класу `BestEffort`. Оскільки Pod класу `Burstable` може містити контейнер без обмежень або запитів ресурсів, він може намагатися використовувати будь-який обсяг ресурсів вузла.

#### Критерії {#criteria-1}

Pod отримує клас QoS `Burstable`, якщо:

* Pod не відповідає критеріям класу QoS `Guaranteed`.
* Принаймні один контейнер у Podʼі має запит або обмеження памʼяті чи CPU, або Pod має запит або обмеження памʼяті чи CPU на рівні Podʼа.

### BestEffort

Podʼи класу `BestEffort` можуть використовувати ресурси вузла, які не призначено спеціально Podʼам інших класів QoS. Наприклад, якщо на вузлі є 16 ядер CPU, доступних для kubelet, і 4 ядра CPU призначено Podʼу класу `Guaranteed`, Pod класу `BestEffort` може намагатися використовувати будь-яку кількість із решти 12 ядер CPU.

Якщо на вузлі виникає тиск на ресурси, kubelet надає перевагу виселенню Podʼів класу `BestEffort`.

#### Критерії {#criteria-2}

Pod має клас QoS `BestEffort`, якщо він не відповідає критеріям ані `Guaranteed`, ані `Burstable`. Іншими словами, Pod належить до `BestEffort`, лише якщо жоден його контейнер не має запиту або обмеження памʼяті чи CPU, а сам Pod не має запитів або обмежень памʼяті чи CPU на рівні Podʼа. Контейнери в Podʼі можуть запитувати інші ресурси (не CPU чи памʼять) і все одно класифікуватися як `BestEffort`.

## Memory QoS з cgroup v2 {#memory-qos-with-cgroup-v2}

{{< feature-state feature_gate_name="MemoryQoS" >}}

[Memory QoS](/docs/reference/command-line-tools-reference/feature-gates/#memoryqos) використовує контролер памʼяті cgroup v2 для керування обмеженням швидкості виділення памʼяті та її захистом у Kubernetes. Memory QoS використовує клас QoS Podʼа, щоб визначати, які налаштування cgroup застосовувати, але не змінює класифікацію Podʼа.

Типова конфігурація `kubelet` не вмикає обмеження швидкості виділення памʼяті або її захист. Щоб увімкнути одну з цих можливостей, [налаштуйте](/docs/reference/config-api/kubelet-config.v1beta1/) `memoryThrottlingFactor` або `memoryReservationPolicy` відповідно.

### Обмеження швидкості виділення памʼяті {#memory-throttling}

Обмеження швидкості виділення памʼяті контролюється полем конфігурації `kubelet` `memoryThrottlingFactor`. Його типове значення — `nil`, тобто `kubelet` не встановлює `memory.high`. Щоб увімкнути таке обмеження, задайте для `memoryThrottlingFactor` значення більше за 0 і менше або рівне 1.

Для Podʼів класу `Burstable` kubelet використовує `memory.high`, щоб обмежувати виділення памʼяті до того, як робоче навантаження досягне жорсткого обмеження (`memory.max`). Поріг обмеження для контейнера обчислюється так:

```cel
memory.high = requests + memoryThrottlingFactor * (limits - requests)
```

Наприклад, якщо `memoryThrottlingFactor` дорівнює `0.9`, для контейнера із запитом `256 MiB` та обмеженням `1 GiB` значення `memory.high` становитиме приблизно `947 MiB`. Якщо контейнер класу `Burstable` не має обмеження памʼяті, kubelet використовує доступну для розподілу памʼять вузла замість обмеження.

Для контейнерів класу `BestEffort`, які не мають запиту чи обмеження памʼяті, kubelet обчислює `memory.high`, використовуючи нульовий запит і доступну для розподілу памʼять вузла замість обмеження. Для контейнерів класу `Guaranteed` значення `memory.high` не встановлюється, оскільки їхні запити дорівнюють обмеженням.

### Налаштування резервування памʼяті {#configuring-memory-reservation}

Резервування памʼяті контролюється полем конфігурації kubelet `memoryReservationPolicy`. kubelet застосовує цю політику до кожного Podʼа на вузлі; окремі Podʼи не можуть самостійно вмикати чи вимикати її.

* `None` (типове значення): kubelet не встановлює `memory.min` або `memory.low` для контейнерів і Podʼа. Ядро не блокує памʼять жорстко.
* `TieredReservation`: kubelet встановлює багаторівневий захист памʼяті відповідно до класу QoS Podʼа:
  * Pod класу **Guaranteed**: для `memory.min` задається значення запитів памʼяті. За жодних обставин ядро не звільняє цю памʼять.
  * Pod класу **Burstable**: для `memory.low` задається значення запитів памʼяті. Ядро надає перевагу збереженню цієї памʼяті, але за надзвичайного тиску може її звільнити.
  * Pod класу **BestEffort**: захист памʼяті не встановлюється.
* `Soft`: kubelet задає `memory.low` відповідно до запитів памʼяті для Podʼів і контейнерів класів **Guaranteed** та **Burstable**. Ядро надає перевагу збереженню цієї памʼяті, але за надзвичайного тиску може її звільнити. Для цієї політики потрібна функціональна можливість `NodeMemoryReservationPolicy`.
* `Hard`: kubelet задає `memory.min` відповідно до запитів памʼяті для Podʼів і контейнерів класів **Guaranteed** та **Burstable**. Ядро не звільняє цю памʼять. Для цієї політики потрібна функціональна можливість `NodeMemoryReservationPolicy`.

{{< caution >}}
Політика `Hard` задає `memory.min` відповідно до запитів памʼяті для контейнерів класів Guaranteed і Burstable, тому коли загальний обсяг запитаної памʼяті наближається до місткості вузла, залишається мало незахищеної памʼяті. За нестачі памʼяті ядро може запустити OOM kill на всьому вузлі, що завершить контейнери в інших Podʼах. Залишайте запас між загальним обсягом запитаної памʼяті та місткістю вузла й відстежуйте `container_oom_events_total`.
{{< /caution >}}

{{< feature-state feature_gate_name="NodeMemoryReservationPolicy" >}}

Щоб увімкнути функціональну можливість `NodeMemoryReservationPolicy`, потрібно також увімкнути функціональну можливість `MemoryQoS`.

Наприклад, така конфігурація kubelet вмикає обмеження швидкості виділення памʼяті з коефіцієнтом `0.9` і багаторівневий захист памʼяті:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
memoryThrottlingFactor: 0.9
memoryReservationPolicy: TieredReservation
```

Кожне поле можна налаштовувати незалежно. Не вказуйте `memoryThrottlingFactor`, щоб kubelet не встановлював `memory.high`, або задайте `memoryReservationPolicy: None`, щоб вимкнути захист памʼяті.

Щоб використовувати політику `Soft` або `Hard`, увімкніть функціональну можливість `NodeMemoryReservationPolicy`. Наприклад:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
featureGates:
  MemoryQoS: true
  NodeMemoryReservationPolicy: true
memoryReservationPolicy: Hard
```

Оскільки захист памʼяті cgroup v2 є ієрархічним, kubelet також налаштовує батьківські cgroup. Для `TieredReservation` kubelet задає для кореневої cgroup kubepods значення `memory.min`, що дорівнює сумі запитів памʼяті Podʼів класів Guaranteed і Burstable. Для кореневої cgroup kubepods і cgroup класу QoS Burstable kubelet задає значення `memory.low`, що дорівнює сумі запитів памʼяті Podʼів класу Burstable. Для `Soft` або `Hard` kubelet задає в цих батьківських cgroup лише `memory.low` або `memory.min` відповідно: суму запитів памʼяті Guaranteed і Burstable на кореневому рівні kubepods та суму запитів памʼяті Burstable у cgroup класу QoS Burstable. Без такого захисту батьківських cgroup захист на рівні Podʼа і контейнера був би неефективним.

{{< caution >}}
З `memoryReservationPolicy: TieredReservation` для Podʼів класу Guaranteed `memory.min` дорівнює `memory.max`. За `memoryReservationPolicy: Hard` це також стосується будь-якого контейнера в Podʼах класу Burstable, якщо його запит памʼяті дорівнює обмеженню. Для робочого навантаження, що використовує великий кеш сторінок, ядро може не встигнути звільнити достатньо кешу сторінок до досягнення cgroup значення `memory.max`, що може призвести до OOM kill. Встановлюйте обмеження памʼяті із достатнім запасом для кешу сторінок.
{{< /caution >}}

### Памʼять BestEffort і memory_recursiveprot {#memory-recursiveprot}

У системах, де використовується `memory_recursiveprot` (типове значення systemd від версії v247), ядро спільно використовує незатребуваний захист кореневої cgroup kubepods з усіма її дочірніми cgroup, зокрема `BestEffort`. kubelet визначає розмір цього захисту за сумою запитів Guaranteed і Burstable: це `memory.min` для `Hard` і `TieredReservation` та `memory.low` для `Soft`.

За політик `Hard` і `Soft` клас `BestEffort` може отримати захист, яким не скористалися Podʼи класів Guaranteed і Burstable. Для `TieredReservation` Podʼи класу Burstable не займають `memory.min` кореневої cgroup, тому все це значення `memory.min` залишається незатребуваним. З `Hard` або `TieredReservation` ядро не звільняє памʼять `BestEffort`, захищену незатребуваним `memory.min` кореневої cgroup kubepods; за `Soft` воно звільняє цю памʼять після звільнення незахищеної памʼяті. Політика `None` дає змогу уникнути цього ефекту.

### Зміна політики резервування памʼяті {#changing-the-memory-reservation-policy}

Після зміни `memoryReservationPolicy` перезапустіть kubelet. Якщо ви вмикаєте захист або перемикаєтеся між `TieredReservation`, `Soft` і `Hard`, повторно створіть відповідні Podʼи, оскільки kubelet не переписує ці значення в наявних cgroup. Якщо Pod не створити повторно або не змінити його розмір на місці, він збереже попередні значення, і його частка захисту кореневої cgroup kubepods залишиться незатребуваною. Наприклад, після переходу на `TieredReservation` або `Hard` Podʼи класу Guaranteed, створені з `None` або `Soft`, збережуть `memory.min=0`. У системах із `memory_recursiveprot` ядро може спільно використовувати цей незатребуваний захист із `BestEffort`; див. [Памʼять BestEffort і memory_recursiveprot](#memory-recursiveprot). Podʼи класу Guaranteed, створені за `Soft`, після переходу на `TieredReservation` збережуть `memory.low`, і це застаріле значення `memory.low` конкуруватиме з Podʼами класу Burstable за `memory.low` кореневої cgroup kubepods.

### Вимкнення або відкат Memory QoS {#disabling-or-rolling-back-memory-qos}

Щоб вимкнути Memory QoS, задайте для функціональної можливості `MemoryQoS` значення `false`, для функціональної можливості `NodeMemoryReservationPolicy` також задайте `false`, якщо її було ввімкнено, переконайтеся, що `memoryReservationPolicy` не задано або задано як `None`, і перезапустіть kubelet. Під час запуску kubelet скидає `memory.min` і `memory.low` у кореневій cgroup kubepods, а також у cgroup класів QoS Burstable і BestEffort до нуля. Значення `memory.min` і `memory.low` на рівні Podʼа та контейнера можуть залишитися, але вони не діють, оскільки захист відповідних батьківських cgroup дорівнює нулю.

Коли Memory QoS вимкнено, kubelet задає для `memory.high` значення `max` щоразу, коли середовище виконання контейнерів застосовує конфігурацію ресурсів до нового контейнера, контейнера після перезапуску або контейнера, розмір якого змінюється на місці. Уже запущений контейнер, який не перезапускають і не змінюють на місці, може зберегти попереднє значення `memory.high` до наступного перезапуску або зміни розміру на місці.

Щоб вимкнути лише функціональну можливість `NodeMemoryReservationPolicy`, задайте для `memoryReservationPolicy` значення `TieredReservation` або `None`, вимкніть цю функціональну можливість і перезапустіть kubelet.

### Повернення до попередньої версії kubelet {#downgrading-the-kubelet}

Перш ніж повернутися до версії, яка не підтримує `Soft` або `Hard`, задайте для `memoryReservationPolicy` значення `TieredReservation` або `None` і вилучіть `NodeMemoryReservationPolicy` з конфігурації kubelet та всіх прапорців `--feature-gates`, навіть якщо для нього задано значення `false`.

Якщо на вузлі використовувалася політика `Hard`, перезапустіть поточний kubelet з оновленою конфігурацією та переконайтеся, що значення `memory.min` у cgroup класу QoS Burstable дорівнює нулю, перш ніж повертатися до попередньої версії. Версії, які не підтримують `Hard`, не очищають це значення.

### Системні вимоги {#system-requirements}

Для Memory QoS потрібен Linux із cgroup v2. Рекомендовано ядро версії 5.9 або новішої, оскільки обмеження `memory.high` у старіших ядрах може спричинити відому [помилку livelock](https://lore.kernel.org/all/20200710012662.GA29679@chep.ntu.edu.tw/). Якщо функціональну можливість `MemoryQoS` увімкнено на старішому ядрі, kubelet під час запуску записує попередження в журнал.

## Деяка поведінка не залежить від класу QoS {#class-independent-behavior}

Певна поведінка не залежить від класу QoS, призначеного Kubernetes. Наприклад:

* Якщо будь-який контейнер перевищує обмеження ресурсу, kubelet завершить і перезапустить його, не впливаючи на інші контейнери в цьому Podʼі.

* Якщо контейнер перевищує запит ресурсу, а вузол, на якому він працює, зазнає тиску на ресурси, Pod, до якого він належить, стає кандидатом на [виселення](/docs/concepts/scheduling-eviction/node-pressure-eviction/). У такому разі всі контейнери в Podʼі буде завершено. Kubernetes може створити новий Pod, зазвичай на іншому вузлі.

* Запит ресурсів Podʼа дорівнює сумі запитів ресурсів його контейнерів, а обмеження ресурсів Podʼа дорівнює сумі обмежень ресурсів його контейнерів.

* Під час вибору Podʼа для [витіснення](/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption) kube-scheduler не враховує клас QoS. Витіснення може відбуватися, коли в кластері недостатньо ресурсів для запуску всіх визначених вами Podʼів.

* Клас QoS визначається під час створення Podʼа і залишається незмінним протягом усього його життєвого циклу. Якщо пізніше ви спробуєте виконати [зміну розміру на місці](/docs/concepts/workloads/pods/pod-lifecycle/#pod-resize), яка призведе до зміни класу QoS, допуск відхилить цю зміну.

## {{% heading "whatsnext" %}} {#what-s-next}

* Дізнайтеся про [керування ресурсами для Podʼів та контейнерів](/docs/concepts/configuration/manage-resources-containers/).
* Дізнайтеся про [виселення внаслідок тиску на вузол](/docs/concepts/scheduling-eviction/node-pressure-eviction/).
* Дізнайтеся про [пріоритет Podʼів та витіснення](/docs/concepts/scheduling-eviction/pod-priority-preemption/).
* Дізнайтеся про [порушення роботи Podʼів](/docs/concepts/workloads/pods/disruptions/).
* Дізнайтеся, як [призначати ресурси памʼяті контейнерам та Podʼам](/docs/tasks/configure-pod-container/assign-memory-resource/).
* Дізнайтеся, як [призначати ресурси CPU контейнерам та Podʼам](/docs/tasks/configure-pod-container/assign-cpu-resource/).
* Дізнайтеся, як [налаштовувати якість обслуговування для Podʼів](/docs/tasks/configure-pod-container/quality-service-pod/).
