---
title: CompositePodGroup API
weight: 100
no_list: true
---

<!-- overview -->
{{< feature-state feature_gate_name="CompositePodGroup" >}}

`CompositePodGroup` — це обʼєкт часу виконання, який представляє некінцевий вузол у багаторівневій ієрархії робочого навантаження. [Workload API](/docs/concepts/workloads/workload-api/) визначає статичні шаблони політик планування, а обʼєкти `CompositePodGroup` і `PodGroup` є відповідними обʼєктами часу виконання, які містять політики та посилання на ієрархію для конкретного екземпляра робочого навантаження.

<!-- body -->

## Що таке CompositePodGroup? {#what-is-a-compositepodgroup}

Ресурс API `CompositePodGroup` є частиною {{< glossary_tooltip text="групи API" term_id="api-group" >}} `scheduling.k8s.io/v1beta1`. Ваш кластер повинен мати цю групу API увімкненою, а також функціональну можливість [`CompositePodGroup`](/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup), перш ніж ви зможете використовувати цей API.

`CompositePodGroup` представляє групу дочірніх груп, якими можуть бути обʼєкти `CompositePodGroup` або `PodGroup`. Він містить політики планування, режими обробки порушень, налаштування пріоритету та необовʼязкові топологічні обмеження, які спільно застосовуються до його дочірніх груп.

## Структура API {#api-structure}

`CompositePodGroup` складається з `spec`, який визначає бажану поведінку планування для дочірніх груп, і субресурсу `status`.

### Політика планування {#scheduling-policy}

Кожен `CompositePodGroup` має [політику планування](/docs/concepts/workloads/workload-api/policies/) (`basic` або `gang`) у `spec.schedulingPolicy`. Коли контролер робочого навантаження створює `CompositePodGroup`, під час створення він копіює цю політику з `CompositePodGroupTemplate` обʼєкта `Workload`.

Для політики `gang` у `CompositePodGroup` поле `minGroupCount` визначає мінімальну кількість дочірніх груп, які мають бути придатними до планування одночасно:

```yaml
spec:
  schedulingPolicy:
    gang:
      minGroupCount: 2
```

Хоча тип політики (`basic` або `gang`) після створення змінити не можна, значення `minGroupCount` можна змінювати для підтримки масштабування робочого навантаження. Зміни `minGroupCount` застосовуються лише до майбутніх циклів планування та не впливають на вже заплановані Podʼи.

### Посилання на батьківську групу {#parent-group-reference}

Некореневі ресурси `CompositePodGroup` вказують батьківську групу за допомогою `spec.parentCompositePodGroupName`. У кореневих обʼєктів `CompositePodGroup` це поле не задане.

```yaml
spec:
  parentCompositePodGroupName: root-group-0
```

### Посилання на робоче навантаження {#workload-reference}

Обовʼязкове поле `spec.workloadRef` повʼязує `CompositePodGroup` із `CompositePodGroupTemplate` в обʼєкті `Workload`, на основі якого його створено.

```yaml
spec:
  workloadRef:
    workloadName: hierarchical-workload
    templateName: replica-group
```

### Статус {#status}

Планувальник оновлює `status.conditions` у кожному `CompositePodGroup`, щоб повідомити, чи задоволено вимоги планування для піддерева цього `CompositePodGroup`. Основна умова статусу, `CompositePodGroupInitiallyScheduled`, має значення `True`, коли розміщено всі обовʼязкові дочірні групи, і `False`, якщо планування не вдалося.

{{< note >}}
Умова `CompositePodGroupInitiallyScheduled` відображає лише початкове рішення щодо планування. Планувальник не оновлює її, якщо Podʼи або дочірні групи згодом стають несправними, видаляються або виселяються.
{{< /note >}}

Повний перелік умов і причин наведено в розділі про [умови CompositePodGroup](/docs/concepts/scheduling-eviction/podgroup-scheduling/#compositepodgroup-conditions).

## Створення CompositePodGroup {#creating-a-compositepodgroup}

Контролери робочого навантаження автоматично створюють обʼєкти `CompositePodGroup` із шаблонів `Workload` під час виконання.

У наведеному маніфесті створюється кореневий `CompositePodGroup` із політикою планування `gang`, яка вимагає, щоб щонайменше 2 дочірні групи можна було планувати одночасно:

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: CompositePodGroup
metadata:
  name: root-group-0
  namespace: default
spec:
  workloadRef:
    workloadName: hierarchical-workload
    templateName: root
  schedulingPolicy:
    gang:
      minGroupCount: 2
```

Ви можете переглянути ресурси `CompositePodGroup` у вашому кластері:

```shell
kubectl get compositepodgroups
```

Щоб переглянути деталі конкретної складеної групи:

```shell
kubectl describe compositepodgroup root-group-0
```

## Як це все поєднується {#how-it-fits-together}

Звʼязок між контролерами, обʼєктами Workload, CompositePodGroup, PodGroup і Podʼами має такий вигляд:

1. Контролер робочого навантаження створює `Workload`, що визначає дерево `CompositePodGroupTemplates` і кінцевих `PodGroupTemplates`.
2. Для кожного екземпляра часу виконання контролер створює кореневий `CompositePodGroup`, дочірні обʼєкти `CompositePodGroup` і кінцеві обʼєкти `PodGroup` у напрямку згори вниз.
3. Контролер створює Podʼи, які посилаються на свою кінцеву PodGroup через `spec.schedulingGroup.podGroupName`.

У наведеному прикладі показано повну ієрархію маніфестів для дворівневого робочого навантаження:

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: Workload
metadata:
  name: hierarchical-workload
  namespace: default
spec:
  compositePodGroupTemplates:
  - name: root
    schedulingPolicy:
      gang:
        minGroupCount: 2
    podGroupTemplates:
    - name: workers-a
      schedulingPolicy:
        gang:
          minCount: 4
    - name: workers-b
      schedulingPolicy:
        gang:
          minCount: 4
---
apiVersion: scheduling.k8s.io/v1beta1
kind: CompositePodGroup
metadata:
  name: root-group-0
  namespace: default
spec:
  workloadRef:
    workloadName: hierarchical-workload
    templateName: root
  schedulingPolicy:
    gang:
      minGroupCount: 2
---
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: workers-a-0
  namespace: default
spec:
  parentCompositePodGroupName: root-group-0
  workloadRef:
    workloadName: hierarchical-workload
    templateName: workers-a
  schedulingPolicy:
    gang:
      minCount: 4
---
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: workers-b-0
  namespace: default
spec:
  parentCompositePodGroupName: root-group-0
  workloadRef:
    workloadName: hierarchical-workload
    templateName: workers-b
  schedulingPolicy:
    gang:
      minCount: 4
---
apiVersion: v1
kind: Pod
metadata:
  name: worker-a-0
  namespace: default
spec:
  schedulingGroup:
    podGroupName: workers-a-0
  containers:
  - name: worker
    image: registry.k8s.io/pause:3.9
```

`Workload` є довготривалим шаблоном політик, тоді як ресурси `CompositePodGroup` і `PodGroup` керують станом планування під час виконання для кожного екземпляра.

## {{% heading "whatsnext" %}} {#what-s-next}

* Прочитайте про [життєвий цикл CompositePodGroup](/docs/concepts/workloads/compositepodgroup-api/lifecycle/).
* Дізнайтеся про [Workload API](/docs/concepts/workloads/workload-api/) та визначення шаблонів.
* Дізнайтеся, як влаштовані кінцеві групи, з документації про [API PodGroup](/docs/concepts/workloads/podgroup-api/).
* Прочитайте про [політики планування PodGroup](/docs/concepts/workloads/workload-api/policies/).
* Дізнайтеся про [ієрархічне планування](/docs/concepts/scheduling-eviction/podgroup-scheduling/#hierarchical-scheduling-with-compositepodgroups) і [рекомендації щодо проєктування робочих навантажень](/docs/concepts/scheduling-eviction/podgroup-scheduling/#workload-design-recommendations) для ієрархій `CompositePodGroup`.
* Дізнайтеся про [витіснення з урахуванням робочого навантаження](/docs/concepts/scheduling-eviction/workload-aware-preemption/).
