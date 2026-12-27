---
title: Життєвий цикл CompositePodGroup
content_type: concept
weight: 10
---

<!-- overview -->
{{< feature-state feature_gate_name="CompositePodGroup" >}}

[CompositePodGroup](/docs/concepts/workloads/compositepodgroup-api/) представляє некінцевий вузол у багаторівневій ієрархії `PodGroup`. На відміну від ресурсів `PodGroup`, ресурси `CompositePodGroup` не містять Podʼів безпосередньо. Натомість вони підтримують ієрархію нащадків `CompositePodGroup` і `PodGroup` та містять політики планування, які застосовуються до дочірніх груп.

<!-- body -->

## Володіння та збір сміття {#ownership-and-garbage-collection}

Обʼєкт `CompositePodGroup` разом зі своїми ресурсами-нащадками `CompositePodGroup` та `PodGroup` належить контролеру робочого навантаження, який його створив, через `ownerReferences` Kubernetes. Коли обʼєкт-власник робочого навантаження видаляється, каскадний збір сміття автоматично видаляє повʼязану ієрархію груп.

Назви `CompositePodGroup` мають бути унікальними в межах простору імен і відповідати формату [DNS-піддоменів](/docs/concepts/overview/working-with-objects/names#dns-subdomain-names).

## Порядок створення {#creation-ordering}

Щоб забезпечити правильне розвʼязання ієрархії та планування, контролери робочого навантаження створюють ресурси згори донизу:

1. **`Workload`**: визначає статичні шаблони (`CompositePodGroupTemplates` і `PodGroupTemplates`).
2. **Кореневий `CompositePodGroup`**: створюється з `spec.workloadRef`, що вказує на кореневий шаблон у `Workload`.
3. **Обʼєкти-нащадки `CompositePodGroup` та `PodGroup`**: створюються згори донизу. Кожна дочірня група вказує батьківську групу за допомогою `spec.parentCompositePodGroupName`, а свій шаблон — за допомогою `spec.workloadRef`.
4. **Podʼи**: створюються з `spec.schedulingGroup.podGroupName`, що вказує на їхню кінцеву PodGroup.

Якщо група посилається на неіснуючий батьківський `CompositePodGroup` або Pod посилається на ще не створений `PodGroup`, планувальник відкладає планування, доки не буде створено всі батьківські ресурси ієрархії.

## Захист від видалення {#deletion-protection}

`CompositePodGroup` не можна повністю видалити, доки існують його дочірні групи. Спеціальний завершувач блокує видалення, доки не буде видалено всі групи, що посилаються на цей `CompositePodGroup`.

## Обмеження та правила перевірки {#limitations-and-validation-rules}

### Перевірка API та обмеження {#api-validation-and-limits}

`kube-apiserver` застосовує такі обмеження під час створення або оновлення:

- **Обмеження кількості елементів списку**: списки `compositePodGroupTemplates` і `podGroupTemplates` на будь-якому рівні `Workload` можуть містити не більше 8 елементів кожен.
- **Обовʼязкове посилання на Workload**: кожен `CompositePodGroup`, а також будь-який `PodGroup`, у якого задано `spec.parentCompositePodGroupName`, повинен мати `spec.workloadRef`.
- **Незмінні посилання на ієрархію**: після створення в групах не можна змінювати `spec.parentCompositePodGroupName` і `spec.workloadRef`, а в Pod — `spec.schedulingGroup`.
- **Змінний мінімум груп**: поле `spec.schedulingPolicy.gang.minGroupCount` у `CompositePodGroup` можна змінювати після створення.
- **Сумісність режиму обробки порушень з політикою планування**: `CompositePodGroup`, `PodGroup` або шаблон групи з політикою планування `basic` не може мати режим обробки порушень `all`.

Крім того, під час створення шаблонів у `Workload` `kube-apiserver` перевіряє узгодженість пріоритетів і політик витіснення, обмеження конфігурації батьківських і дочірніх груп та максимальну глибину вкладеності у 5 рівнів (до 4 рівнів `CompositePodGroupTemplate` і рівень кінцевого `PodGroupTemplate`).

### Перевірка ієрархії під час виконання {#runtime-hierarchy-validation}

Перш ніж планувати ієрархію `CompositePodGroup`, `kube-scheduler` перевіряє наведені нижче правила для всіх обʼєктів під час виконання в цій ієрархії:

- **Узгоджена назва планувальника**: усі Podʼи в усій ієрархії `CompositePodGroup` мають використовувати однакове значення `spec.schedulerName`.
- **Узгоджений пріоритет**: усі Podʼи і групи в усій ієрархії `CompositePodGroup` мають указувати однакове значення `spec.priority`.
- **Обмеження конфігурації батьківських і дочірніх груп**: дочірні групи `CompositePodGroup` із політикою планування `gang` також мають використовувати політику `gang`. Так само дочірні групи `CompositePodGroup` із режимом обробки порушень `all` також мають використовувати режим `all`.
- **Узгоджені посилання на Workload**: усі групи в ієрархії мають посилатися на той самий обʼєкт `Workload` у полі `spec.workloadRef.workloadName`.
- **Узгоджена політика витіснення**: усі Podʼи і групи в усій ієрархії `CompositePodGroup` мають указувати однакове значення `spec.preemptionPolicy`.
- **Максимальна глибина вкладеності**: ієрархії груп під час виконання підтримують не більше 5 рівнів (до 4 рівнів `CompositePodGroup` і рівень кінцевого `PodGroup`).

Якщо `kube-scheduler` виявляє порушення будь-якого з цих правил перевірки під час виконання, він не планує ієрархію. Для обʼєктів `CompositePodGroup` він установлює умову [`CompositePodGroupInitiallyScheduled`](/docs/concepts/scheduling-eviction/podgroup-scheduling/#compositepodgroup-conditions) зі значенням `False` і причиною `CompositePodGroupError`, а для обʼєктів `PodGroup` в ієрархії — умову [`PodGroupInitiallyScheduled`](/docs/concepts/scheduling-eviction/podgroup-scheduling/#podgroup-conditions) зі значенням `False` і причиною `PodGroupError`.

## {{% heading "whatsnext" %}} {#what-s-next}

- Прочитайте огляд [CompositePodGroup API](/docs/concepts/workloads/compositepodgroup-api/).
- Дізнайтеся про [Workload API](/docs/concepts/workloads/workload-api/) та визначення шаблонів.
- Дізнайтеся про структуру кінцевих груп у [PodGroup API](/docs/concepts/workloads/podgroup-api/).
- Прочитайте про [політики планування PodGroup](/docs/concepts/workloads/workload-api/policies/).
- Дізнайтеся про [витіснення з урахуванням робочого навантаження](/docs/concepts/scheduling-eviction/workload-aware-preemption/).
