---
title: "Workload API"
weight: 80
simple_list: true
---

<!-- overview -->
{{< feature-state feature_gate_name="GenericWorkload" >}}

Ресурс API `Workload` визначає вимоги до планування та структуру застосунку, що складається з кількох Podʼів. Контролери робочого навантаження, як-от [Job](/docs/concepts/workloads/controllers/job/), керують станом виконання застосунку, а `Workload` визначає, як слід планувати групи Podʼів. Якщо відповідні функціональні можливості ввімкнено, контролери Job і ReplicaSet створюють обʼєкти [PodGroup](/docs/concepts/workloads/podgroup-api/) з `podGroupTemplates` ресурсу `Workload` під час виконання.

<!-- body -->

## Що таке Workload? {#what-is-a-workload}

Ресурс API `Workload` є частиною {{< glossary_tooltip text="групи API" term_id="api-group" >}} `scheduling.k8s.io/v1beta1`. Щоб використовувати цей API, у кластері має бути ввімкнена ця група API та функціональна можливість [`GenericWorkload`](/docs/reference/command-line-tools-reference/feature-gates/).

`Workload` — це статичний довготривалий шаблон політики. Він визначає політики планування для груп Podʼів, але сам не відстежує стан виконання. Стан планування під час виконання підтримується обʼєктами [PodGroup](/docs/concepts/workloads/podgroup-api/), які контролери створюють із `PodGroupTemplates` ресурсу `Workload`.

## Структура API {#api-structure}

`Workload` складається зі списку шаблонів груп (`podGroupTemplates` або, якщо ввімкнено функціональну можливість `CompositePodGroup`, `compositePodGroupTemplates`) та необовʼязкового посилання на контролер. Після створення не можна додавати чи видаляти шаблони, а більшість полів специфікації `Workload` незмінні; змінювати можна лише `minCount` у політиці планування `gang` шаблону `PodGroupTemplate` та `minGroupCount` у політиці планування `gang` шаблону `CompositePodGroupTemplate`.

### PodGroupTemplates

Список `spec.podGroupTemplates` визначає окремі компоненти робочого навантаження. Наприклад, завдання машинного навчання може мати шаблони `driver` і `worker`.

Кожен елемент `podGroupTemplates` повинен мати:

1. Унікальне поле `name`, яке використовуватиметься для посилання на шаблон у `spec.workloadRef.templateName` обʼєкта `PodGroup`.
2. [Політику планування](/docs/concepts/workloads/workload-api/policies/) (`basic` або `gang`).

Кожен елемент також може мати поля [пріоритету та режиму порушення](/docs/concepts/workloads/workload-api/disruption-and-priority/).

{{< note >}}
У v1.36 поля [пріоритету та режиму порушення](/docs/concepts/workloads/workload-api/disruption-and-priority/) вмикалися функціональною можливістю [`WorkloadAwarePreemption`](/docs/reference/command-line-tools-reference/feature-gates/#WorkloadAwarePreemption). У v1.37 цю функціональну можливість обʼєднали з [`GenericWorkload`](/docs/reference/command-line-tools-reference/feature-gates/#GenericWorkload).
{{< /note >}}

Максимальна кількість шаблонів `PodGroupTemplate` в одному `Workload` — 8.

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: Workload
metadata:
  name: training-job-workload
  namespace: some-ns
spec:
  controllerRef:
    apiGroup: batch
    kind: Job
    name: training-job
  podGroupTemplates:
  - name: workers
    schedulingPolicy:
      gang:
        # Група придатна до планування, лише якщо одночасно можуть працювати 4 Podʼи
        minCount: 4
    priorityClassName: high-priority
    disruptionMode:
      all: {}
```

Коли контролер робочого навантаження створює `PodGroup` на основі одного з цих шаблонів, він копіює `schedulingPolicy` до специфікації `PodGroup`. Зміни в `Workload` впливають лише на новостворені `PodGroups`, а не на вже наявні.

### Посилання на обʼєкт, що керує Workload {#referencing-a-workload-controlling-object}

Поле `controllerRef` повʼязує `Workload` із конкретним обʼєктом вищого рівня, що визначає застосунок, наприклад [Job](/docs/concepts/workloads/controllers/job/) або власним CRD. Це корисно для спостережуваності та інструментів. Ці дані не використовуються для планування чи керування `Workload`.

### CompositePodGroupTemplates

{{< feature-state feature_gate_name="CompositePodGroup" >}}

Коли увімкнено функціональну можливість [`CompositePodGroup`](/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup) та {{< glossary_tooltip text="групу API" term_id="api-group" >}} `scheduling.k8s.io/v1beta1`, у `Workload` можна використовувати `CompositePodGroupTemplates` для визначення багаторівневих ієрархічних вимог до планування. Ці вимоги можуть передбачати вкладені топологічні обмеження на різних рівнях інфраструктури кластера (багаторівневе топологічно орієнтоване планування), планування дочірніх груп за принципом «усе або нічого» (багаторівневе групове планування) або політики порушення на рівні груп.

`CompositePodGroupTemplates` визначаються за допомогою поля `spec.compositePodGroupTemplates` API `Workload`. Під час виконання контролери робочого навантаження створюють на основі цих шаблонів обʼєкти [CompositePodGroup](/docs/concepts/workloads/compositepodgroup-api/) і [PodGroup](/docs/concepts/workloads/podgroup-api/), щоб підтримувати стан планування ієрархії. Обʼєкти `PodGroup` керують групами Podʼів на кінцевих рівнях, а обʼєкти `CompositePodGroup` представляють проміжні групи, які застосовують політики планування до дочірніх груп.

{{< note >}}
У специфікації `Workload` поля `spec.compositePodGroupTemplates` і `spec.podGroupTemplates` утворюють обʼєднання: `Workload` має визначати або `spec.podGroupTemplates` (для плаських робочих навантажень), або `spec.compositePodGroupTemplates` (для ієрархічних робочих навантажень), але не обох полів одночасно.
{{< /note >}}

#### Структура та обмеження {#structure-and-constraints}

Поле `spec.compositePodGroupTemplates` визначає шаблони проміжних груп у дереві ієрархії шаблонів. Кожен елемент є шаблоном для `CompositePodGroup` і може містити:

- **Дочірні шаблони**: вкладені `CompositePodGroupTemplates` для проміжних груп або `PodGroupTemplates` для кінцевих груп, що містять Podʼи.
- **Політику планування**: визначає, як плануються дочірні групи в цій складеній групі:
  - `basic`: дочірні групи допускаються до планування та плануються незалежно одна від одної.
  - `gang`: забезпечує багаторівневе планування дочірніх груп за принципом «усе або нічого». Потрібне поле `minGroupCount`, яке визначає мінімальну кількість дочірніх груп, що мають бути одночасно придатними до планування, щоб складена група була здійсненною.
- **Обмеження планування**: необовʼязкові [топологічні обмеження](/docs/concepts/workloads/workload-api/topology-aware-scheduling/) для багаторівневого топологічно орієнтованого планування.
- **Пріоритет, політика витіснення та режим порушення**: необовʼязкові поля `priorityClassName`, `disruptionMode` (`single` або `all`) і `preemptionPolicy` для [витіснення з урахуванням робочого навантаження](/docs/concepts/workloads/workload-api/disruption-and-priority/).

Для стабільності кластера та ефективної роботи панелі управління ієрархія шаблонів груп має такі обмеження:

- **Максимальна глибина вкладеності**: ієрархія шаблонів груп підтримує не більше 5 рівнів.
- **Обмеження списків**: кожен список `compositePodGroupTemplates` і `podGroupTemplates` обмежений максимумом у 8 елементів.

{{< note >}}
Наразі не можна додавати нові чи видаляти наявні `CompositePodGroupTemplates` або `PodGroupTemplates`. Можна змінювати лише значення `minGroupCount` у політиці планування `gang` у `CompositePodGroupTemplates` та значення `minCount` у політиці планування `gang`, визначеній у кінцевих `PodGroupTemplates`.
{{< /note >}}

#### Приклад {#example}

У наведеному прикладі визначено ієрархічний `Workload` із шаблоном `CompositePodGroup`, який забезпечує групове планування для двох дочірніх шаблонів `PodGroup` (`minGroupCount: 2`); кожен із них задає власну політику групового планування:

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: Workload
metadata:
  name: gang-of-gangs-workload
  namespace: default
spec:
  compositePodGroupTemplates:
  - name: root
    schedulingPolicy:
      gang:
        # Вимагає, щоб обидві дочірні групи PodGroup були придатні до спільного планування
        minGroupCount: 2
    podGroupTemplates:
    - name: workers-a
      schedulingPolicy:
        gang:
          # Вимагає, щоб 4 Podʼи в цій групі були придатні до планування
          minCount: 4
    - name: workers-b
      schedulingPolicy:
        gang:
          # Вимагає, щоб 4 Podʼи в цій групі були придатні до планування
          minCount: 4
```

## Групове планування з Job {#gang-scheduling-with-jobs}

{{< feature-state feature_gate_name="WorkloadWithJob" >}}

Коли ввімкнено функціональну можливість [`WorkloadWithJob`](/docs/reference/command-line-tools-reference/feature-gates/#WorkloadWithJob), контролер [Job](/docs/concepts/workloads/controllers/job/) перетворює конфігурацію `.spec.scheduling` у Job на обʼєкти `Workload` і `PodGroup` перед створенням будь-яких Podʼів. Щоб увімкнути групове планування, задайте `.spec.scheduling.schedulingPolicy.gang` у Job; якщо `gang.minCount` не вказано, його значенням за замовчуванням буде `.spec.parallelism` Job, тож усі Podʼи мають бути придатними до планування одночасно, перш ніж будь-який із них буде привʼязаний до вузла.

Коли `.spec.scheduling` не вказано для автономного Job (тобто Job не має `ownerReference` контролера), типово використовується політика `basic`, яка зберігає звичайне планування Pod за Podʼом. Для автономного Job, а також для будь-якого Job, у якому задано `.spec.scheduling`, контролер Job створює `Workload` і `PodGroup` автоматично, тому створювати їх самостійно не потрібно. Якщо Job належить іншому контролеру, наприклад CronJob, і `.spec.scheduling` не вказано, контролер Job не створює обʼєктів планування. Інші контролери робочих навантажень (наприклад, JobSet) можуть самостійно керувати своїми обʼєктами `Workload` і `PodGroup`.

Повний перелік полів планування та приклади наведено в розділі [Інтеграція з Workload API](/docs/concepts/workloads/controllers/job/#integrate-with-workload-apis).

## Групове планування з Deployment {#gang-scheduling-with-deployments}

{{< feature-state feature_gate_name="WorkloadWithDeployment" >}}

Якщо ввімкнено функціональну можливість [`WorkloadWithDeployment`](/docs/reference/command-line-tools-reference/feature-gates/#WorkloadWithDeployment), [Deployment](/docs/concepts/workloads/controllers/deployment/) може задавати вимоги до планування у полі `.spec.scheduling`. Контролер Deployment створює один `Workload`, а контролер ReplicaSet створює один `PodGroup` для кожної активної ревізії ReplicaSet перед створенням Podʼів.

Щоб увімкнути групове планування, задайте `.spec.scheduling.schedulingPolicy.gang` і використовуйте стратегію розгортання `Recreate`. Якщо кількість реплік більша за нуль, значення `gang.minCount` типово дорівнює `.spec.replicas` Deployment.

Якщо `.spec.scheduling` не вказано, контролери не створюють обʼєктів `Workload` чи `PodGroup`, і поведінка планування Deployment не змінюється.

Поля планування, приклади й обмеження наведено в розділі [Автоматичне керування PodGroup](/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management).

## {{% heading "whatsnext" %}} {#what-s-next}

* Дізнайтеся про [політики планування PodGroup](/docs/concepts/workloads/workload-api/policies/).
* Перегляньте, як PodGroup створюються з Workload, в огляді [PodGroup API](/docs/concepts/workloads/podgroup-api/).
* Дізнайтеся, як Podʼи посилаються на свій PodGroup через поле [групи планування](/docs/concepts/workloads/pods/scheduling-group/).
* Дізнайтеся про [топологічно орієнтоване планування робочих навантажень](/docs/concepts/workloads/workload-api/topology-aware-scheduling/).
* Ознайомтеся з алгоритмом [групового планування](/docs/concepts/scheduling-eviction/gang-scheduling/).
