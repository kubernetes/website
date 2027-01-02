---
title: Порушення та пріоритет групи Podʼів
content_type: concept
weight: 10
---

<!-- overview -->
{{< feature-state feature_gate_name="GenericWorkload" >}}

PodGroup може оголосити режим порушення. Цей режим визначає, як планувальник може порушити роботу запущеного PodGroup, наприклад, щоб розмістити PodGroup із вищим пріоритетом. PodGroup також має пріоритет і політику витіснення, які мають збігатися з відповідними значеннями окремих Podʼів у групі та використовуються для впорядкування черги планування й подій [витіснення з урахуванням робочого навантаження](/docs/concepts/scheduling-eviction/workload-aware-preemption/).

<!-- body -->

## Типи режимів порушення {#disruption-mode-types}

{{< note >}}
У v1.36 поля `priority` або `disruptionMode` обʼєкта PodGroup враховуються лише під час [витіснення з урахуванням робочого навантаження](/docs/concepts/scheduling-eviction/workload-aware-preemption/). Під час фази планування Podʼів планувальник не враховує поля `priority` або `disruptionMode` обʼєкта PodGroup. Це обмеження більше не діє у v1.37.
{{< /note >}}

API підтримує два режими порушення: `single` та `all`. Стандартний режим — `single`.

### Single

Режим `single` вказує планувальнику розглядати всі Podʼи в групі як окремі сутності, що дає змогу порушувати роботу окремого Podʼа з PodGroup незалежно від інших.

### All

Режим `all` задає семантику «все або нічого» для порушення. Він вказує планувальнику, що роботу всіх Podʼів із PodGroup потрібно порушувати разом.

{{< note >}}
Режим порушення `all` підтримується лише з політикою планування `gang`; `kube-apiserver` відхиляє будь-який `PodGroup`, `CompositePodGroup` або шаблон групи з політикою планування `basic`, якщо для нього вказано режим порушення `all`.
{{< /note >}}

## CompositePodGroup

{{< feature-state feature_gate_name="CompositePodGroup" >}}

`CompositePodGroup` також може оголосити `disruptionMode` у своїй специфікації. Це поле визначає, як планувальник порушує роботу дочірніх груп у складі складеної групи під час подій витіснення.

API підтримує два режими порушення для `CompositePodGroup`:

- **`single`**: дає змогу незалежно порушувати роботу окремих дочірніх груп у складі `CompositePodGroup` під час витіснення.
- **`all`**: задає семантику порушення «все або нічого» для всієї ієрархії `CompositePodGroup`. Якщо потрібно витіснити будь-який Pod в ієрархії нижче цього `CompositePodGroup`, потрібно витіснити всі Podʼи з усієї ієрархії.

Якщо режим не вказано, стандартним є `single`.

{{< note >}}
Група з режимом порушення `all` може мати лише дочірні групи, у яких також встановлено режим `all`. Якщо обʼєкт `Workload` не відповідає цій умові, `kube-apiserver` відхиляє його під час створення. Так само `kube-scheduler` не переходить до планування ієрархій `CompositePodGroup`, які не відповідають цьому обмеженню.
{{< /note >}}

## Пріоритет групи Podʼів {#pod-group-priority}

PodGroup використовує ту саму концепцію [PriorityClass](/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass), що й окремі Podʼи. Створивши один або кілька обʼєктів `PriorityClass`, можна створити PodGroup і вказати в його специфікації назву одного з цих класів. Контролер допуску пріоритету використовує поле `priorityClassName` і заповнює ціле значення пріоритету. Якщо клас пріоритету не знайдено, PodGroup відхиляється. Якщо для PodGroup не встановлено `priorityClassName`, Kubernetes шукає клас за замовчуванням — `PriorityClass` зі значенням `globalDefault: true`. Якщо такого `PriorityClass` немає, пріоритет PodGroup без `priorityClassName` дорівнює нулю.

Пріоритет PodGroup є визначальним для всіх Podʼів у групі під час подій [витіснення з урахуванням робочого навантаження](/docs/concepts/scheduling-eviction/workload-aware-preemption/). Це значення також використовується для впорядкування PodGroup у черзі планування. Усі Podʼи в PodGroup мають мати такий самий `priority`, як і PodGroup; інакше планувальник не планує PodGroup і встановлює для `PodGroupInitiallyScheduled` значення `False` із причиною `PodGroupError`.

PodGroup також має поле `preemptionPolicy`.

- Якщо `spec.preemptionPolicy` не вказано в PodGroup, контролер допуску пріоритету визначає його за посиланням на `PriorityClass`, за `PriorityClass` зі значенням `globalDefault`, якщо `priorityClassName` не встановлено, або як `PreemptLowerPriority`, якщо `PriorityClass` зі значенням `globalDefault` немає.
- Якщо в PodGroup явно встановлено `spec.preemptionPolicy` зі значенням, відмінним від визначеної політики, контролер допуску пріоритету відхиляє PodGroup.
- Якщо в самому `PriorityClass` не вказано `preemptionPolicy`, контролер допуску пріоритету залишає `spec.preemptionPolicy` невстановленим, а `kube-scheduler` використовує `PreemptLowerPriority` як резервне значення (якщо Podʼи не вказують `Never`).

Це поле визначає політику витіснення для групи та вказує, чи може PodGroup витісняти Podʼи й PodGroup із нижчим пріоритетом, щоб звільнити для себе місце:

- `PreemptLowerPriority` дозволяє витісняти обʼєкти з нижчим пріоритетом.
- `Never` вимикає витіснення з урахуванням робочого навантаження для PodGroup.

Усі Podʼи в PodGroup мають мати такий самий `preemptionPolicy`, як і PodGroup; інакше планувальник не планує PodGroup і встановлює для `PodGroupInitiallyScheduled` значення `False` із причиною `PodGroupError`.

Під час створення `Workload` усі `PodGroupTemplates` і `CompositePodGroupTemplates` у ньому мають мати однакові значення `priorityClassName`, `priority` і `preemptionPolicy`. `kube-apiserver` відхиляє нові обʼєкти `Workload`, шаблони яких містять різні значення.

{{< note >}}
У v1.37 поле `preemptionPolicy` в PodGroup, CompositePodGroup і шаблонах Workload було за функціональною можливістю alpha-рівня [`PodGroupPreemptionPolicy`](/docs/reference/command-line-tools-reference/feature-gates-removed/#PodGroupPreemptionPolicy). У v1.38 цю функціональну можливість видалили та обʼєднали з [`GenericWorkload`](/docs/reference/command-line-tools-reference/feature-gates/#GenericWorkload) (а для CompositePodGroup — із [`CompositePodGroup`](/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup)). Для наявних PodGroup, створених у v1.37 без `preemptionPolicy`, планувальник як резервний варіант вимагає, щоб усі Podʼи в групі мали однаковий `preemptionPolicy`, і використовує це значення як політику витіснення групи.
{{< /note >}}

Нижче наведено приклад конфігурації PodGroup, у якій використовується `PriorityClass` `high-priority`, що відповідає цілому значенню пріоритету 1000000. Контролер допуску пріоритету перевіряє специфікацію та визначає пріоритет PodGroup як 1000000.

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  namespace: ns-1
  name: job-1
spec:
  priorityClassName: high-priority
```

### Пріоритет CompositePodGroup {#compositepodgroup-priority}

{{< feature-state feature_gate_name="CompositePodGroup" >}}

API `CompositePodGroup` також має поля `priorityClassName` і `priority`; контролер допуску пріоритету визначає їх так само, як і для `PodGroup`.

Пріоритет кореневого `CompositePodGroup` є визначальним для всіх дочірніх груп і Podʼів у його ієрархії під час подій [витіснення з урахуванням робочого навантаження](/docs/concepts/scheduling-eviction/workload-aware-preemption/). Усі Podʼи та групи в межах однієї ієрархії груп мають мати точно однаковий пріоритет.

Значення пріоритету також використовується для впорядкування кореневих `CompositePodGroup` в активній черзі планування.

### Політика витіснення в CompositePodGroup {#preemptionpolicy-in-compositepodgroup}

{{< feature-state feature_gate_name="CompositePodGroup" >}}

API `CompositePodGroup` також має поле `preemptionPolicy`; його визначають точно так само, як і для API `PodGroup`.

Значення `preemptionPolicy` кореневого `CompositePodGroup` визначає, чи можна за потреби викликати [витіснення з урахуванням робочого навантаження](/docs/concepts/scheduling-eviction/workload-aware-preemption/), щоб розмістити його Podʼи під час планування:

- Політика `PreemptLowerPriority` дозволяє витісняти обʼєкти з нижчим пріоритетом.
- Політика `Never` вимикає витіснення з урахуванням робочого навантаження для цього кореневого `CompositePodGroup`.

Усі Podʼи та групи в межах однієї ієрархії груп мають мати точно однакову політику витіснення.

{{< note >}}
У v1.37 поле `preemptionPolicy` у `CompositePodGroup` було за функціональною можливістю alpha-рівня [`PodGroupPreemptionPolicy`](/docs/reference/command-line-tools-reference/feature-gates-removed/#PodGroupPreemptionPolicy). У v1.38 цю функціональну можливість видалили та обʼєднали з [`CompositePodGroup`](/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup). Для наявних кореневих `CompositePodGroup`, створених у v1.37 без `preemptionPolicy`, планувальник як резервний варіант вимагає, щоб усі Podʼи (і дочірні групи, для яких встановлено `preemptionPolicy`) в ієрархії мали однакову політику витіснення, та використовує це значення для всієї ієрархії.
{{< /note >}}

## {{% heading "whatsnext" %}} {#what-s-next}

- Дізнайтеся про алгоритм [витіснення з урахуванням робочого навантаження](/docs/concepts/scheduling-eviction/workload-aware-preemption/).
- Дізнайтеся про [Workload API](/docs/concepts/workloads/workload-api/).
- Дізнайтеся про [будівельні блоки планування та бібліотеку workloadbuilder](/docs/concepts/workloads/workload-api/workloadbuilder/), зокрема про будівельний блок режиму порушення.
