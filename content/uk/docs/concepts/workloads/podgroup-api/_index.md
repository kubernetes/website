---
title: "PodGroup API"
weight: 90
no_list: true
---

<!-- overview -->
{{< feature-state feature_gate_name="GenericWorkload" >}}

PodGroup — це обʼєкт часу виконання, який представляє групу Podʼів, запланованих разом як єдине ціле. У той час як [Workload API](/docs/concepts/workloads/workload-api/) визначає шаблони політик планування, PodGroups є їхніми аналогами часу виконання, які містять як саму політику, так і статус планування для конкретного екземпляра цієї групи.

<!-- body -->

## Що таке PodGroup? {#what-is-a-podgroup}

Ресурс API PodGroup є частиною {{< glossary_tooltip text="групи API" term_id="api-group" >}} `scheduling.k8s.io/v1beta1`, і ваш кластер повинен мати цю групу API увімкненою, а також функціональну можливість [`GenericWorkload`](/docs/reference/command-line-tools-reference/feature-gates/#GenericWorkload), перш ніж ви зможете використовувати цей API.

PodGroup — це самостійна одиниця планування. Він визначає групу Podʼів, які мають бути заплановані разом, містить політику планування, що регулює розміщення, і фіксує статус часу виконання цього рішення про планування.

## Структура API {#api-structure}

PodGroup складається з розділів `spec`, який визначає бажану поведінку планування, та `status`, який відображає поточний стан планування.

### Політика планування {#scheduling-policy}

Кожен PodGroup містить [політику планування](/docs/concepts/workloads/workload-api/policies/) (`basic` або `gang`) у `spec.schedulingPolicy`. Коли контролер робочого навантаження створює PodGroup, ця політика копіюється з PodGroupTemplate обʼєкта Workload під час створення. Для автономних PodGroups ви встановлюєте політику безпосередньо.

```yaml
spec:
  schedulingPolicy:
    gang:
      minCount: 4
```

### Посилання на Workload {#workload-reference}

Необовʼязкове поле `spec.workloadRef` повʼязує PodGroup із PodGroupTemplate у Workload, з якого його було створено. Це корисно для спостереження та інструментів.

```yaml
spec:
  workloadRef:
    workloadName: training-policy
    templateName: worker
```

### Пріоритет і режим порушення {#priority-and-disruption-mode}

Кожен PodGroup також може визначати власні `spec.priority`, `spec.preemptionPolicy` та `spec.disruptionMode`. Пріоритет і політика витіснення встановлюються за допомогою поля `spec.priorityClassName`, яке вказує на ресурс `PriorityClass`. Див. [Порушення та пріоритет групи Podʼів](/docs/concepts/workloads/workload-api/disruption-and-priority/) для детального опису цих полів.

Коли контролер робочого навантаження створює PodGroup, ці поля копіюються з PodGroupTemplate обʼєкта Workload під час створення. Для автономних PodGroups ви встановлюєте поля безпосередньо.

```yaml
spec:
  disruptionMode:
    all: {}
  priorityClassName: high-priority
```

### Запит пристроїв DRA для PodGroup {#requesting-dra-devices-for-a-podgroup}

{{< feature-state feature_gate_name="DRAWorkloadResourceClaims" >}}

{{< glossary_tooltip text="Пристрої" term_id="device" >}}, доступні через {{< glossary_tooltip text="Динамічне виділення ресурсів (DRA)" term_id="dra" >}}, можуть бути запитані PodGroup через поле `spec.resourceClaims`:

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: training-group
  namespace: some-ns
spec:
  ...
  resourceClaims:
  - name: pg-claim
    resourceClaimName: my-pg-claim
  - name: pg-claim-template
    resourceClaimTemplateName: my-pg-template
```

{{< glossary_tooltip text="ResourceClaims" term_id="resourceclaim" >}}, повʼязані з PodGroups, можуть бути спільно використані всіма Podʼами, що належать до групи. Замість того, щоб мати посилання на кожен окремий Pod у `status.reservedFor` ResourceClaim, достатньо посилання на PodGroup, і будь-яка кількість Podʼів у тому самому PodGroup може спільно використовувати ResourceClaim. ResourceClaims також можуть бути створені з {{< glossary_tooltip text="ResourceClaimTemplates" term_id="resourceclaimtemplate" >}} для кожного PodGroup, що дозволяє пристроям, виділеним для кожного створеного ResourceClaim, бути спільно використаними Podʼами в кожному PodGroup.

За докладною інформацією та більш повним прикладом звертайтесь до [документації DRA](/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#workload-resource-claims).

### Статус {#status}

Планувальник оновлює `status.conditions`, щоб повідомити, чи група була успішно запланована. Основним станом є `PodGroupInitiallyScheduled`, який є `True`, коли всі необхідні Podʼи були розміщені, і `False`, коли планування не вдається. Коли Pod не може бути запланований через те, що планування його PodGroup загалом не вдалося, стан `PodScheduled` для Podʼа вказує на батьківську PodGroup, замість того щоб повторювати деталі невдачі групи; перевірте стани PodGroup для отримання детальної причини.

{{< note >}}
Стан `PodGroupInitiallyScheduled` відображає лише початкове рішення планувальника. Планувальник не оновлює його, якщо Podʼи пізніше зазнають збою або будуть виселені. Детальніше див. у розділі [Обмеження](/docs/concepts/workloads/podgroup-api/lifecycle/#limitations).
{{< /note >}}

Див. розділ [стани PodGroup](/docs/concepts/scheduling-eviction/podgroup-scheduling/#podgroup-conditions) для повного списку станів та причин.

## Створення PodGroup {#creating-a-podgroup}

Ресурс API PodGroup є частиною {{< glossary_tooltip text="групи API" term_id="api-group" >}} `scheduling.k8s.io/v1beta1` (і ваш кластер повинен мати цю групу API увімкненою, а також функціональну можливість [`GenericWorkload`](/docs/reference/command-line-tools-reference/feature-gates/#GenericWorkload), перш ніж ви зможете використовувати цей API).

Наступний маніфест створює PodGroup з політикою планування gang, яка вимагає, щоб щонайменше 4 Podʼи були придатними для планування одночасно:

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: training-worker-0
  namespace: default
spec:
  schedulingPolicy:
    gang:
      minCount: 4
```

Ви можете переглянути PodGroups у вашому кластері:

```shell
kubectl get podgroups
```

Щоб побачити повний статус, включаючи стани планування:

```shell
kubectl describe podgroup training-worker-0
```

## Як це все поєднується {#how-it-fits-together}

Взаємозвʼязок між контролерами, Workloads, PodGroups та Podʼами побудовано за такою схемою:

1. Контролер робочого навантаження створює Workload, який визначає PodGroupTemplates з політиками планування.
2. Для кожного екземпляра часу виконання контролер створює PodGroup з одного з PodGroupTemplates обʼєкта Workload.
3. Контролер створює Podʼи, які посилаються на PodGroup через поле `spec.schedulingGroup.podGroupName`.

Контролер [Job](/docs/concepts/workloads/controllers/job/) є єдиним вбудованим контролером робочого навантаження, який наразі дотримується цієї схеми. Власні контролери можуть реалізувати той самий процес для своїх власних типів робочих навантажень.

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: Workload
metadata:
  name: training-policy
spec:
  podGroupTemplates:
  - name: worker
    schedulingPolicy:
      gang:
        minCount: 4
---
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: training-worker-0
spec:
  workloadRef:
    workloadName: training-policy
    templateName: worker
  schedulingPolicy:
    gang:
      minCount: 4
---
apiVersion: v1
kind: Pod
metadata:
  name: worker-0
spec:
  schedulingGroup:
    podGroupName: training-worker-0
  containers:
  - name: ml-worker
    image: training:v1
```

Workload виступає як довговічне визначення політики, тоді як PodGroups обробляють тимчасовий стан часу виконання для кожного екземпляра. Це розділення означає, що оновлення статусу окремих PodGroups не конкурують за спільний обʼєкт Workload.

## Батьківська група {#parent-group}

{{< feature-state feature_gate_name="CompositePodGroup" >}}

Коли функціональну можливість [`CompositePodGroup`](/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup) увімкнено, `PodGroup` може діяти як кінцевий вузол у багаторівневій ієрархії груп, що складається з `PodGroups` та `CompositePodGroups`. `PodGroup` може вказати свою батьківську групу за допомогою поля `spec.parentCompositePodGroupName`. Організація робочого навантаження в ієрархію груп може використовуватися для вираження багаторівневих вимог групового планування, багаторівневих обмежень топології та спільної долі під час порушення для частин робочого навантаження.

Для отримання додаткових відомостей про ієрархічні структури груп та багаторівневе групове планування див. огляд [CompositePodGroup API](/docs/concepts/workloads/compositepodgroup-api/).

{{< note >}}
`PodGroup`, який вказує `spec.parentCompositePodGroupName`, також повинен вказувати `spec.workloadRef`, повʼязуючи `PodGroup` з його шаблоном у `Workload`. Автономним обʼєктам `PodGroup` (створеним без `spec.workloadRef`) не дозволяється вказувати батьківський `CompositePodGroup`.
{{< /note >}}

## {{% heading "whatsnext" %}} {#what-s-next}

* Дізнайтеся про [життєвий цикл PodGroup](/docs/concepts/workloads/podgroup-api/lifecycle/) детально.
* Прочитайте про [Workload API](/docs/concepts/workloads/workload-api/), який надає PodGroupTemplates.
* Дізнайтеся, як Podʼи посилаються на свій PodGroup через поле [групи планування](/docs/concepts/workloads/pods/scheduling-group/).
* Зрозумійте алгоритм [групового планування](/docs/concepts/scheduling-eviction/gang-scheduling/).
