---
title: Зміна розміру ресурсів CPU та памʼяті, призначених контейнерам
content_type: task
weight: 30
min-kubernetes-server-version: 1.33
---

<!-- overview -->

Ця сторінка пояснює, як змінити запити та обмеження ресурсів CPU та памʼяті контейнера _без перестворення Podʼа_.

Зазвичай зміна вимог до ресурсів Podʼа потребує видалення наявного Podʼа та створення заміни, якою часто керує [контролер робочого навантаження](/docs/concepts/workloads/controllers/). Зміна розміру Podʼа на місці дає змогу змінювати виділення CPU або памʼяті контейнерів запущеного Podʼа й потенційно уникати перерв у роботі застосунку. Процес зміни розміру ресурсів Podʼів описано в розділі [Зміна розміру ресурсів CPU та памʼяті, призначених Podʼам](/docs/tasks/configure-pod-container/resize-pod-resources/).

**Ключові концепції:**

* **Бажані ресурси:** Поле `spec.containers[*].resources` контейнера представляє _бажані_ ресурси для контейнера та є змінюваним для CPU і памʼяті.
* **Поточні ресурси:** Поле `status.containerStatuses[*].resources` показує ресурси, _налаштовані на поточний момент_, для запущеного контейнера. Для контейнерів, які ще не запустилися або були перезапущені, воно показує ресурси, виділені для наступного запуску.
* **Запуск зміни розміру:** Ви можете запитати зміну розміру, оновивши бажані значення `requests` і `limits` у специфікації Podʼа. Зазвичай це робиться через `kubectl patch`, `kubectl apply` або `kubectl edit` із націлюванням на субресурс `resize` Podʼа. Коли бажані ресурси не збігаються з виділеними, kubelet намагається змінити розмір контейнера.
* **Виділені ресурси (розширено):** Поле `status.containerStatuses[*].allocatedResources` відстежує значення ресурсів, підтверджені kubelet і переважно призначені для внутрішньої логіки планування. Для більшості завдань моніторингу й перевірки слід спиратися на `status.containerStatuses[*].resources`.

Якщо на вузлі є Podʼи з очікуваною або незавершеною зміною розміру (див. [Статус зміни розміру Podʼа](#pod-resize-status) нижче), {{< glossary_tooltip text="планувальник" term_id="kube-scheduler" >}} використовуватиме **максимальні** запити на бажані ресурси контейнера, виділені запити та поточні запити зі статусу під час прийняття рішення про планування.

## {{% heading "prerequisites" %}} {#before-you-begin}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

Зміна розміру Podʼа на місці доступна загалом і типово ввімкнена; для неї не потрібне додаткове налаштування.

Щоб увімкнути автоматичне витіснення планувальником відкладених запитів на зміну розміру, [функціональну можливість InPlacePodVerticalScalingSchedulerPreemption](/docs/reference/command-line-tools-reference/feature-gates/#InPlacePodVerticalScalingSchedulerPreemption) також має бути ввімкнено для панелі управління та вузлів.

Щоб динамічно змінювати розмір томів `emptyDir` на основі памʼяті (`medium: Memory`), функціональна можливість [`InPlacePodVerticalScalingMemoryBackedVolumes`](/docs/reference/command-line-tools-reference/feature-gates/#InPlacePodVerticalScalingMemoryBackedVolumes) також має бути увімкнена для вашої панелі управління та вузлів, а вузли повинні працювати з cgroup v2.

Версія клієнта `kubectl` має бути принаймні v1.32 для використання прапорця `--subresource=resize`.

## Статус зміни розміру Podʼа {#pod-resize-status}

kubelet і `kube-scheduler` оновлюють стани Podʼа, щоб показати стан запиту на зміну розміру:

* `type: PodResizePending`: kubelet не може негайно задовольнити запит. Поле `message` пояснює причину.
  * `reason: Infeasible`: запитувану зміну неможливо виконати на поточному вузлі, наприклад через несумісність зміни CPU або памʼяті на місці з іншою функцією, такою як Swap, або зі статичною політикою менеджера CPU.
  * `reason: Deferred`: запитувану зміну наразі неможливо виконати, але згодом вона може стати можливою, наприклад після видалення іншого Podʼа. kubelet повторює спробу.
* `type: PodResizeInProgress`: kubelet прийняв зміну розміру та виділив ресурси, але зміни ще застосовуються. Зазвичай це короткий етап, але його тривалість залежить від типу ресурсу й поведінки середовища виконання. Помилки під час застосування повідомляються в полі `message` разом із `reason: Error`.
* `type: SchedulerEvaluationCompleted` (`reason: DeferredPodResize`): коли ввімкнено функціональну можливість `InPlacePodVerticalScalingSchedulerPreemption`, `kube-scheduler` встановлює цей стан у `True` після завершення перевірки можливості виконання відкладеної зміни розміру та, якщо потрібно, витіснення Podʼів. Замість переходу в `False` kubelet вилучає цей стан, коли приймає зміну розміру (у стані `PodResizeInProgress`), скасовує її або повторно перевіряє й зʼясовує, що ресурсів вузла все ще недостатньо.

Якщо загальні запити CPU або памʼяті Podʼа перевищують виділену для вузла місткість або вузол не працює під Linux, API-сервер відхиляє запит на зміну розміру під час допуску (див. [PodResizeValidator](/docs/reference/access-authn-authz/admission-controllers/#podresizevalidator)). У цьому випадку помилку не повідомляють через стани Podʼа.

На вузлах Linux запит на зміну розміру, який не перевищує виділену для вузла місткість, але перевищує поточну вільну місткість, приймається. Потім kubelet додає стан `PodResizePending` із `reason: Deferred`, як описано вище, і періодично повторює спробу.

### Як повторюються та витісняються відкладені зміни розміру {#how-deferred-resizes-are-retried-and-preempted}

Якщо запитана зміна розміру має стан _Deferred_, kubelet періодично повторюватиме спробу, наприклад після видалення або зменшення іншого Podʼа.

{{< note >}}
{{< feature-state feature_gate_name="InPlacePodVerticalScalingSchedulerPreemption" >}}

Коли функціональну можливість `InPlacePodVerticalScalingSchedulerPreemption` увімкнено, `kube-scheduler` відстежує Podʼи зі станом зміни розміру `Deferred`, для яких ще не встановлено `SchedulerEvaluationCompleted`. Якщо вузлу бракує місткості для задоволення запиту Podʼа з вищим пріоритетом, планувальник може витісняти Podʼи з нижчим пріоритетом на цьому вузлі, щоб звільнити потрібну місткість CPU або памʼяті. Під час витіснення або якщо його вимкнено на вузлі або воно не може звільнити достатньо ресурсів, планувальник видає попереджувальні події `FailedScheduling`. Після завершення виселення й появи достатньої місткості `kube-scheduler` встановлює `SchedulerEvaluationCompleted` (`reason: DeferredPodResize`). kubelet може прийняти зміну розміру, щойно на вузлі зʼявиться достатньо місткості, не чекаючи на цей стан. Якщо інше робоче навантаження споживе звільнений простір до прийняття зміни, kubelet вилучає `SchedulerEvaluationCompleted`, щоб `kube-scheduler` повторно перевірив Pod. Докладніше див. [Витіснення для зміни розміру Podʼа на місці](/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption-for-in-place-pod-resize).
{{< /note >}}

Якщо є кілька відкладених змін розміру, вони повторно намагаються відповідно до наступного пріоритету:

* Podʼи з вищим пріоритетом (на основі PriorityClass) повторно отримають спробу змінити розмір раніше за інших.
* Коли ввімкнено функціональну можливість `InPlacePodVerticalScalingSchedulerPreemption`, якщо два Podʼи мають однаковий пріоритет, Podʼи з `preemptionPolicy: PreemptLowerPriority` (типове значення) повторюють спробу раніше, ніж Podʼи з `preemptionPolicy: PreemptNever`.
* Якщо два Podʼи мають однаковий пріоритет (і ту саму політику витіснення, якщо застосовно), зміна розміру Guaranteed Podʼів повторюється раніше за зміни розміру Burstable Podʼів.
* Якщо решта умов однакова, пріоритет отримають Podʼи, які довше перебувають у стані Deferred.

Зміна розміру з вищим пріоритетом, позначена як така, що очікує на виконання, не блокуватиме спроби зміни розміру, що залишаються в очікуванні; всі інші очікуючі зміни розміру все ще будуть повторно спробовані, навіть якщо зміна розміру з вищим пріоритетом знову буде відкладена.

### Використання полів `observedGeneration`{#leveraging-observedgeneration-fields}

{{< feature-state feature_gate_name="PodObservedGenerationTracking" >}}

* Поле верхнього рівня `status.observedGeneration` показує `metadata.generation`, що відповідає останній специфікації pod, яку визнала kubelet. Ви можете використовувати це, щоб визначити найостанніший запит на зміну розміру, який обробив kubelet.
* У стані `PodResizeInProgress` поле `conditions[].observedGeneration` вказує на `metadata.generation` podSpec, коли була ініційована поточна зміна розміру.
* У стані `PodResizePending` поле `conditions[].observedGeneration` вказує на `metadata.generation` podSpec, коли востаннє намагалися виділити ресурси для відкладеної зміни розміру.

## Політики зміни розміру контейнерів {#container-resize-policies}

Ви можете визначити, чи потрібно перезапускати контейнер під час зміни розміру, за допомогою поля `resizePolicy` у специфікації контейнера. Це дає змогу детально налаштувати поведінку залежно від типу ресурсу (CPU або памʼять).

```yaml
    resizePolicy:
    - resourceName: cpu
      restartPolicy: NotRequired
    - resourceName: memory
      restartPolicy: RestartContainer
```

* `NotRequired`: (типово) застосовувати зміну ресурсів без перезапуску контейнера.
* `RestartContainer`: перезапускати контейнер під час зміни ресурсів. Це часто необхідно для зміни памʼяті, оскільки багато застосунків та середовищ виконання не можуть динамічно змінювати виділену памʼять.

Якщо `resizePolicy[*].restartPolicy` не вказано для ресурсу, типовим значенням буде `NotRequired`.

{{< note >}}
Якщо загальний параметр Podʼа `restartPolicy` має значення `Never`, тоді параметр `resizePolicy` кожного контейнера має бути `NotRequired` для всіх ресурсів. Ви не зможете налаштовувати зміну ресурсів, що вимагають перезапуску в таких Podʼах
{{< /note >}}

**Приклад сценарію:**

Уявіть контейнер, для якого `restartPolicy` має значення `NotRequired` для CPU та `RestartContainer` для памʼяті.

* Якщо змінити лише ресурс CPU, розмір контейнера зміниться на місці.
* Якщо змінити лише ресурс памʼяті, контейнер перезапуститься.
* Якщо одночасно змінити _обидва_ ресурси CPU та памʼять, контейнер перезапуститься через політику для памʼяті.

## Зміна розміру томів emptyDir на основі памʼяті {#resizing-memory-backed-emptydir-volumes}

{{< feature-state feature_gate_name="InPlacePodVerticalScalingMemoryBackedVolumes" >}}

Коли ввімкнено функціональну можливість `InPlacePodVerticalScalingMemoryBackedVolumes`, субресурс `/resize` Podʼа підтримує динамічне додавання, зміну або видалення `sizeLimit` наявних томів `emptyDir` на основі памʼяті (`medium: Memory`) у запущених Podʼах без перезапуску контейнерів або перестворення Podʼа. Параметри `resizePolicy` контейнера не застосовуються до зміни розміру томів; оновлення лише `sizeLimit` ніколи не перезапускає контейнери.

Щоб встановити або оновити `sizeLimit` тому `emptyDir` на основі памʼяті, застосуйте патч до `spec.volumes[].emptyDir.sizeLimit`, націлившись на субресурс `resize` Podʼа:

```shell
kubectl patch pod <pod-name> --subresource resize --patch \
  '{"spec":{"volumes":[{"name":"cache-volume", "emptyDir":{"sizeLimit":"200Mi"}}]}}'
```

Щоб видалити наявний `sizeLimit`, унаслідок чого місткість тому визначатиметься лімітом памʼяті Podʼа (або виділеною вузлом памʼяттю, якщо ліміти Podʼа не встановлено), задайте для `sizeLimit` значення `null`:

```shell
kubectl patch pod <pod-name> --subresource resize --patch \
  '{"spec":{"volumes":[{"name":"cache-volume", "emptyDir":{"sizeLimit":null}}]}}'
```

Ключова поведінка під час зміни розміру томів `emptyDir` на основі памʼяті:

* **Ефективна місткість:** Місткість тому обмежується найменшим із значень `sizeLimit` (якщо встановлено), ліміту памʼяті Podʼа (якщо встановлено) та виділеної вузлом памʼяті. Якщо `sizeLimit` не встановлено або перевищує ліміт памʼяті Podʼа, місткість тому автоматично змінюється під час зміни лімітів памʼяті контейнера або Podʼа. Подробиці обліку памʼяті див. у розділі [Міркування щодо томів `emptyDir` на основі памʼяті](/docs/concepts/configuration/manage-resources-containers/#memory-backed-emptydir).
* **Зменшення `sizeLimit`:** Якщо зменшити `sizeLimit` нижче за обсяг даних, які вже зберігаються в томі, наявне монтування й файли залишаються недоторканими без перезапуску контейнерів. kubelet залишає зміну розміру в стані виконання з `reason: Error` у стані `PodResizeInProgress`, видає подію `ResizeError` і продовжує повторювати спробу, доки обсяг даних у томі не зменшиться нижче запитаного ліміту або не буде задано новий `sizeLimit`.

Ви можете відстежувати прогрес зміни розміру за допомогою станів `PodResizePending` і `PodResizeInProgress` та подій Podʼа, а також перевірити активну місткість тому всередині запущеного контейнера (наприклад, за допомогою `kubectl exec <pod-name> -- df -h /cache`).

## Обмеження {#limitations}

Для Kubernetes {{< skew currentVersion >}} зміна розміру ресурсів Podʼа на місці має такі обмеження:

* **Типи ресурсів:** Можна змінювати лише ресурси CPU та памʼяті. Якщо ввімкнено функціональну можливість `WorkloadControlledSwap`, можна також змінювати [ліміти swap](/docs/concepts/cluster-administration/swap-memory-management/#resize-swap-limits).
* **Зменшення памʼяті:** Якщо політика перезапуску для зміни памʼяті має значення `NotRequired` або не вказана, kubelet намагатиметься запобігти виникненню OOM під час зменшення лімітів памʼяті в найбільш можливому обсязі, але не дає жодних гарантій. Перед зменшенням лімітів памʼяті контейнера kubelet пропускає зміну, якщо поточне використання памʼяті перевищує запитуваний ліміт, а стан залишиться `In Progress`. Такий підхід не гарантує успіху через можливість раптового стрибка використання памʼяті одразу після перевірки.
* **Клас QoS:** Оригінальний [клас Quality of Service (QoS)](/docs/concepts/workloads/pods/pod-qos/) Podʼа (Guaranteed, Burstable або BestEffort) визначається під час створення і **не може** бути змінений під час зміни розміру. Зміна значень розміру ресурсів все ще має дотримуватись правил оригінальних класів QoS:
  * _Guaranteed_: Запити мають продовжувати дорівнювати лімітам і для CPU, і для памʼяті після зміни розміру.
  * _Burstable_: Запити та ліміти не можуть одночасно дорівнювати один одному і для CPU, і для памʼяті (оскільки це змінить клас на Guaranteed).
  * _BestEffort_: Вимоги до ресурсів (`requests` чи `limits`) не можуть бути додані (оскільки це призведе до зміни до Burstable або Guaranteed).
* **Типи контейнерів:** {{< glossary_tooltip text="Ефемерні контейнери" term_id="ephemeral-container" >}} не можна змінювати в розмірі. [Контейнери sidecar](/docs/concepts/workloads/pods/sidecar-containers/) можна змінювати в розмірі. {{< glossary_tooltip text="контейнери init" term_id="init-container" >}}, які не перезапускаються, можна змінювати в розмірі, доки вони працюють; для них не можна встановити `resizePolicy: RestartContainer`.
* **Вилучення ресурсів:** Після встановлення запити та ліміти ресурсів не можуть бути вилучені; їх можна тільки змінити іншими значеннями.
* **Операційна система:** Podʼи Windows не підтримують зміну розміру ресурсів на місці.
* **Статична політика менеджера CPU:** Podʼи, для яких керування здійснюється [статичною політикою менеджера CPU](/docs/tasks/administer-cluster/cpu-management-policies/), типово не можуть змінювати CPU на місці. Коли ввімкнено [функціональну можливість `InPlacePodVerticalScalingExclusiveCPUs`](/docs/reference/command-line-tools-reference/feature-gates/#InPlacePodVerticalScalingExclusiveCPUs), kubelet може змінювати на місці ексклюзивно виділені CPU Podʼів із Guaranteed. Докладніше див. [Зміна розміру ресурсів CPU Podʼів із ексклюзивними CPU](/docs/tasks/configure-pod-container/resize-exclusive-cpus/).
* **Статична політика менеджера памʼяті:** Podʼи, для яких керування здійснюється [статичною політикою менеджера памʼяті](/docs/tasks/administer-cluster/memory-manager/), не можуть змінювати памʼять на місці.
* **Swap:** Podʼи, які використовують [swap-памʼять](/docs/concepts/architecture/nodes/#swap-memory), не можуть змінювати запити памʼяті, якщо для памʼяті не встановлено `resizePolicy: RestartContainer`. Якщо ввімкнено функціональну можливість `WorkloadControlledSwap`, більшість таких змін дозволено; див. [зміна лімітів swap на місці](/docs/concepts/cluster-administration/swap-memory-management/#resize-swap-limits).
* **Зміна розміру томів на основі памʼяті:** Зміна розміру томів `emptyDir` на основі памʼяті (`medium: Memory`) на місці потребує вузлів із cgroup v2. На вузлах із cgroup v1 запити на зміну розміру томів відхиляються з `PodResizePending` (`reason: Infeasible`). Через `/resize` можна лише додавати, змінювати або видаляти `sizeLimit` наявних томів `medium: Memory` типу `emptyDir`; додавання, видалення, перейменування або впорядкування записів томів у `spec.volumes`, зміна статичних Podʼів та зміна томів `emptyDir` на основі диска або постійних томів через `/resize` не підтримуються.

Ці обмеження можуть бути послаблені в наступних версіях Kubernetes.

## Створення простору імен {#create-a-namespace}

Створіть простір імен, щоб ресурси, які ви створюєте в цій вправі, були ізольовані від решти кластера.

```shell
kubectl create namespace qos-example
```

## Приклад 1: Зміна розміру CPU без перезапуску {#example-1-resizing-cpu-without-restart}

Спочатку створіть Pod, призначений для зміни розміру CPU на місці та для перезапуску під час зміни памʼяті.

{{% code_sample file="pods/resource/pod-resize.yaml" %}}

Створіть Pod:

```shell
kubectl create -f pod-resize.yaml -n qos-example
```

Цей Pod запускається з класом Guaranteed QoS. Перевірте його початковий стан:

```shell
# Зачекайте трохи, доки Pod запуститься
kubectl get pod resize-demo --output=yaml -n qos-example
```

Погляньте на `spec.containers[0].resources` та `status.containerStatuses[0].resources`. Вони мають відповідати маніфесту (700m CPU, 200Mi памʼяті). Зверніть увагу на `status.containerStatuses[0].restartCount` (має бути 0).

Тепер збільште запит та ліміт CPU до `800m`. Використовуйте `kubectl patch` з аргументом командного рядка `--subresource resize`.

```shell
kubectl patch pod resize-demo -n qos-example --subresource resize --patch \
  '{"spec":{"containers":[{"name":"pause", "resources":{"requests":{"cpu":"800m"}, "limits":{"cpu":"800m"}}}]}}'

# Альтернативні методи:
# kubectl -n qos-example edit pod resize-demo --subresource resize
# kubectl -n qos-example apply -f <updated-manifest> --subresource resize --server-side
```

{{< note >}}
Для використання аргументу командного рядка `--subresource resize` у вас має бути версія клієнта `kubectl` не менша ніж v1.32.0.
Старіші версії повідомлять про помилку `invalid subresource`.
{{< /note >}}

Перевірте стан Podʼа після застосування латки:

```shell
kubectl get pod resize-demo --output=yaml --namespace=qos-example
```

Ви маєте побачити:

* `spec.containers[0].resources` тепер показує `cpu: 800m`.
* `status.containerStatuses[0].resources` також показує `cpu: 800m`, що означає, що зміна розміру на вузлі відбулась.
* `status.containerStatuses[0].restartCount` залишається `0`, оскільки CPU `resizePolicy` було `NotRequired`.

## Приклад 2: Зміна розміру памʼяті з перезапуском {#example-2-resizing-memory-with-restart}

Тепер збільште памʼять у _тому самому_ Podʼі до `300Mi`. Оскільки для памʼяті поле `resizePolicy` має значення `RestartContainer`, контейнер має перезапуститися.

```shell
kubectl patch pod resize-demo -n qos-example --subresource resize --patch \
  '{"spec":{"containers":[{"name":"pause", "resources":{"requests":{"memory":"300Mi"}, "limits":{"memory":"300Mi"}}}]}}'
```

Перевірте стан Podʼа невдовзі після застосування латки:

```shell
kubectl get pod resize-demo --output=yaml --namespace=qos-example
```

Ви маєте побачити:

* `spec.containers[0].resources` показує `memory: 300Mi`.
* `status.containerStatuses[0].resources` також показує `memory: 300Mi`.
* `status.containerStatuses[0].restartCount` збільшився до `1` (або більше, якщо раніше вже відбувалися перезапуски), що вказує на перезапуск контейнера для застосування зміни памʼяті.

## Розвʼязання проблем: Запит на зміну розміру відхилено API-сервером {#troubleshooting-infeasible-resize-request}

Далі спробуйте запитати нереалістичну кількість CPU, наприклад 1000 повних ядер (`"1000"` замість `"1000m"` для міліядер), що, ймовірно, перевищує виділену для вузла місткість.

```shell
# Спроба застосувати патч із запитом на явно більшу кількість CPU
kubectl patch pod resize-demo -n qos-example --subresource resize --patch \
  '{"spec":{"containers":[{"name":"pause", "resources":{"requests":{"cpu":"1000"}, "limits":{"cpu":"1000"}}}]}}'
```

Якщо запит перевищує виділену для вузла місткість, ви побачите приблизно такий вивід:

```shell
Error from server (Forbidden): pods "resize-demo" is forbidden: node didn't have enough allocatable resources: cpu, requested: 1000000, allocatable: 20000
```

API-сервер відхилив запит на зміну розміру. Специфікація Podʼа не зміниться, і стан `PodResizePending` не буде додано.

## Розвʼязання проблем: Відкладений запит на зміну розміру {#troubleshooting-pending-resize-request}

Далі запитайте таку кількість CPU, яка не перевищує виділену для вузла місткість, але збільшує загальні запити CPU усіх Podʼів вузла понад доступну місткість.

Перевірте виділену для вузла місткість CPU та поточні запити CPU:

```shell
kubectl describe node
```

Ви побачите приблизно такий вивід:

```shell
Allocatable:
  cpu:                20
...
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests    Limits
  --------           --------    ------
  cpu                1900m (9%)  800m (4%)
```

Точні значення залежать від місткості вашого вузла та Podʼів, які на ньому працюють.

У цьому прикладі інші Podʼи запитують `1100m` CPU (`1900m` загалом мінус `800m` для `resize-demo`). Запитайте `19800m` CPU, що збільшить загальні запити CPU до `20900m` і перевищить виділену для вузла місткість.

```shell
kubectl patch pod resize-demo -n qos-example --subresource resize --patch \
  '{"spec":{"containers":[{"name":"pause", "resources":{"requests":{"cpu":"19800m"}, "limits":{"cpu":"19800m"}}}]}}'
```

Невдовзі після застосування патча перевірте стан Podʼа:

```shell
kubectl get pod resize-demo --output=yaml --namespace=qos-example
```

Ви побачите зміни, які вказують на очікування зміни розміру:

* Поле `spec.containers[0].resources` показує _бажаний_ стан (`cpu: 19800m`).
* До Podʼа додано стан з `type: PodResizePending` та `reason: Deferred`.
* Поле `message` пояснить причину (`Node didn't have enough resource: cpu, requested: 19800, used: 1100, capacity: 20000`).
* Найважливіше, `status.containerStatuses[0].resources` усе ще показує попередні значення (`cpu: 800m`, `memory: 300Mi`), оскільки kubelet ще не застосував відкладену зміну розміру.
* Поле `status.containerStatuses[0].restartCount` не зміниться під час цієї відкладеної спроби.

API-сервер приймає запит, але kubelet відкладує зміну розміру.

kubelet періодично повторює спробу зміни розміру й застосовує її, коли звільняється достатньо CPU. Крім того, ви можете повторно застосувати до Podʼа патч із прийнятними значеннями ресурсів.

## Очищення {#clean-up}

Видаліть свій простір імен. Це видалить усі Podʼи, які ви створили для цього завдання:

```shell
kubectl delete namespace qos-example
```

## {{% heading "whatsnext" %}} {#what-s-next}

### Для розробників застосунків {#for-app-developers}

* [Призначення ресурсів памʼяті для контейнерів та Podʼів](/docs/tasks/configure-pod-container/assign-memory-resource/)

* [Призначення ресурсів CPU для контейнерів та Podʼів](/docs/tasks/configure-pod-container/assign-cpu-resource/)

* [Призначення ресурсів CPU та памʼяті на рівні Podʼів](/docs/tasks/configure-pod-container/assign-pod-level-resources/)

### Для адміністраторів кластерів {#for-cluster-administrators}

* [Зміна розміру ресурсів CPU Podʼів із ексклюзивними CPU](/docs/tasks/configure-pod-container/resize-exclusive-cpus/)
* [Налаштування стандартних запитів та лімітів памʼяті для простору імен](/docs/tasks/administer-cluster/manage-resources/memory-default-namespace/)

* [Налаштування стандартних запитів та лімітів CPU для простору імен](/docs/tasks/administer-cluster/manage-resources/cpu-default-namespace/)

* [Налаштування мінімальних та максимальних лімітів памʼяті для простору імен](/docs/tasks/administer-cluster/manage-resources/memory-constraint-namespace/)

* [Налаштування мінімальних та максимальних лімітів CPU для простору імен](/docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace/)

* [Налаштування квот памʼяті та CPU для простору імен](/docs/tasks/administer-cluster/manage-resources/quota-memory-cpu-namespace/)
