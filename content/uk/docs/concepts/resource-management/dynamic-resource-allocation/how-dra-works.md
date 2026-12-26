---
title: Як працює DRA
content_type: concept
weight: 20
---

<!-- overview -->

Ця сторінка описує, як Kubernetes виділяє пристрої робочим навантаженням за допомогою динамічного виділення ресурсів (DRA) і як попередньо заплановані Podʼи взаємодіють з цим процесом.

<!-- body -->

## Як працює виділення ресурсів з DRA {#how-it-works}

Наступні розділи описують робочий процес для різних [типів користувачів DRA](/docs/concepts/resource-management/dynamic-resource-allocation/#dra-user-types) та для системи Kubernetes під час динамічного виділення ресурсів.

### Робочий процес для користувачів {#user-workflow}

1. **Створення драйвера**: власники пристроїв або сторонні організації створюють драйвери, які можуть створювати та керувати ResourceSlices у кластері. Ці драйвери за бажанням також створюють DeviceClasses, які визначають категорію пристроїв та як їх запитувати.
1. **Конфігурація кластера**: адміністратори кластера створюють кластери, підключають пристрої до вузлів і встановлюють драйвери пристроїв DRA. Адміністратори кластера за бажанням створюють DeviceClasses, які визначають категорії пристроїв та як їх запитувати.
1. **Заявки на ресурси**: оператори навантаження створюють ResourceClaimTemplates або ResourceClaims, які запитують конкретні конфігурації пристроїв у межах DeviceClass. На тому ж етапі оператори навантаження модифікують свої маніфести Kubernetes, щоб запитувати ці ResourceClaimTemplates або ResourceClaims.

### Робочий процес для Kubernetes {#kubernetes-workflow}

1. **Створення ResourceSlice**: драйвери в кластері створюють ResourceSlices, які представляють один або кілька пристроїв у керованому пулі подібних пристроїв.
1. **Створення навантаження**: панель управління кластера перевіряє нові навантаження на наявність посилань на ResourceClaimTemplates або на конкретні ResourceClaims.

   * Якщо навантаження використовує ResourceClaimTemplate, контролер з імʼям `resourceclaim-controller` генерує ResourceClaims для навантаження.
   * Якщо навантаження використовує конкретний ResourceClaim, Kubernetes перевіряє, чи існує цей ResourceClaim у кластері. Якщо ResourceClaim не існує, Podʼи не будуть розгорнуті.

1. **Фільтрація ResourceSlice**: для кожного Podʼа Kubernetes перевіряє ResourceSlices у кластері, щоб знайти пристрій, який задовольняє всі наступні критерії:

   * Вузли, які можуть отримати доступ до ресурсів, мають право запускати Pod.
   * ResourceSlice має невиділені ресурси, які відповідають вимогам ResourceClaim Podʼа.

1. **Виділення ресурсів**: після знаходження відповідного ResourceSlice для ResourceClaim Podʼа планувальник Kubernetes оновлює ResourceClaim деталями виділення ресурсів. Планувальник використовує стратегію першого придатного варіанту та оцінює пули й ResourceSlices у лексикографічному порядку за їхніми іменами. Драйвери можуть визначати пріоритет конкретних розділів або пулів, відповідним чином називаючи їх. Докладніше див. [Іменування та пріоритизацію](/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#resourceslice-naming-and-prioritization).
1. **Планування Podʼа**: коли виділення ресурсів завершено, планувальник розміщує Pod на вузлі, який може отримати доступ до виділеного ресурсу. Драйвер пристрою та `kubelet` на цьому вузлі координуються через gRPC, щоб налаштувати пристрій і доступ Podʼа до пристрою, якщо драйвер не оголосив [необовʼязкові операції з вузлами](/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#optional-node-operations) для пристроїв, які не потребують локальної підготовки або очищення на вузлі.

## Попередньо заплановані Podʼи {#pre-scheduled-pods}

Коли ви, або інший клієнт API, створюєте Pod із вже встановленим `spec.nodeName`, планувальник пропускається. Якщо будь-який ResourceClaim, потрібний для цього Podʼа, ще не існує, не виділений або не зарезервований для Podʼа, то kubelet не зможе запустити Pod і періодично перевірятиме це, оскільки ці вимоги можуть бути задоволені пізніше.

Така ситуація також може виникнути, коли підтримка динамічного виділення ресурсів не була увімкнена в планувальнику на момент планування Podʼа (різниця версій, конфігурація, функціональна можливість тощо). kube-controller-manager виявляє це і намагається зробити Pod придатним до запуску, резервуючи потрібні ResourceClaim. Однак це працює лише тоді, коли їх виділив планувальник для іншого Podʼа.

Краще уникати оминання планувальника, оскільки Pod, який призначений для вузла, блокує нормальні ресурси (памʼять, CPU), які потім не можуть бути використані для інших Podʼів, поки Pod застряг. Щоб запустити Pod на певному вузлі, при цьому проходячи через звичайний потік планування, створіть Pod із селектором вузла, який точно відповідає бажаному вузлу:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-with-cats
spec:
  nodeSelector:
    kubernetes.io/hostname: name-of-the-intended-node
  ...
```

Можливо, ви також зможете змінити вхідний Pod під час допуску, щоб скасувати поле `.spec.nodeName` і використовувати селектор вузла замість цього.

## Умови привʼязки пристрою {#device-binding-conditions}

{{< feature-state feature_gate_name="DRADeviceBindingConditions" >}}

_Умови привʼязки пристрою_ дозволяють {{< glossary_tooltip text="планувальнику" term_id="kube-scheduler" >}} Kubernetes затримувати привʼязку Podʼа до тих пір, поки зовнішні {{< glossary_tooltip text="ресурси" term_id="infrastructure-resource" >}}, такі як GPU, підключені через комутаційну фабрику, або перепрограмовувані FPGA, не будуть підтверджені як готові.

Ця поведінка очікування реалізована в [фазі PreBind](/docs/concepts/scheduling-eviction/scheduling-framework/#pre-bind) фреймворку планування. Під час цієї фази планувальник перевіряє, чи всі необхідні умови пристрою є виконаними, перш ніж продовжити з привʼязкою.

Це покращує надійність планування, уникаючи передчасної привʼязки, і дозволяє координацію з зовнішніми контролерами пристроїв.

Щоб використовувати цю функцію, драйвери пристроїв (зазвичай керовані власниками драйверів) повинні опублікувати наступні поля в розділі `Device` `ResourceSlice`. Адміністратори кластерів повинні увімкнути функціональні можливості `DRADeviceBindingConditions` і `DRAResourceClaimDeviceStatus`, щоб планувальник міг враховувати ці поля.

`bindingConditions`
: Список _типів станів_, які мають набувати значення True у полі `.status.devices[].conditions` асоційованого ResourceClaim, перш ніж Pod можна привʼязати. Такі стани зазвичай представляють сигнали готовності, наприклад DeviceAttached або DeviceInitialized.

`bindingFailureConditions`
: Список типів станів, які, якщо набувають значення True у полі `status.devices[].conditions` асоційованого ResourceClaim, вказують на стан збою. Якщо будь-який із цих станів має значення True, планувальник скасує привʼязку та повторно запланує Pod.

`bindsToNode`
: якщо встановлено в `true`, планувальник записує вибране імʼя вузла в полі `status.allocation.nodeSelector` ResourceClaim. Це не впливає на `spec.nodeSelector` Podʼа. Натомість він встановлює селектор вузла всередині ResourceClaim, який зовнішні контролери можуть використовувати для виконання специфічних для вузла операцій, таких як підключення або підготовка пристроїв.

Усі типи станів, перелічені в `bindingConditions` та `bindingFailureConditions`, оцінюються з поля `status.devices[].conditions` ResourceClaim. Зовнішні контролери відповідають за оновлення цих станів за стандартною семантикою стану Kubernetes (`type`, `status`, `reason`, `message`, `lastTransitionTime`).

Планувальник очікує до **600 секунд** (типово), доки всі `bindingConditions` не набудуть значення `True`. Якщо час очікування вичерпано або будь-яка з `bindingFailureConditions` має значення `True`, планувальник очищає виділення та повторно планує Pod. Адміністратор кластера може налаштувати тривалість очікування, редагуючи файл конфігурації kube-scheduler.

Приклад налаштування цього тайм-ауту в `KubeSchedulerConfiguration` наведено нижче:

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: default-scheduler
  pluginConfig:
  - name: DynamicResources
    args:
      apiVersion: kubescheduler.config.k8s.io/v1
      kind: DynamicResourcesArgs
      bindingTimeout: 60s
```

### Приклад {#device-binding-conditions-example}

Нижче наведено приклад ResourceSlice, який ви можете побачити в кластері, де використовується драйвер DRA, і цей драйвер підтримує умови привʼязки:

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceSlice
metadata:
  name: gpu-slice-1
spec:
  driver: dra.example.com
  nodeSelector:
    nodeSelectorTerms:
    - matchExpressions:
      - key: accelerator-type
        operator: In
        values:
        - "high-performance"
  pool:
    name: gpu-pool
    generation: 1
    resourceSliceCount: 1
  devices:
    - name: gpu-1
      attributes:
        vendor:
          string: "example"
        model:
          string: "example-gpu"
      bindsToNode: true
      bindingConditions:
        - dra.example.com/is-prepared
      bindingFailureConditions:
        - dra.example.com/preparing-failed
```

Цей приклад ResourceSlice має такі властивості:

- ResourceSlice націлений на вузли з міткою `accelerator-type=high-performance`, щоб планувальник використовував лише певний набір допустимих вузлів.
- Планувальник вибирає один вузол з обраної групи (наприклад, `node-3`) і встановлює поле `status.allocation.nodeSelector` в ResourceClaim на це імʼя вузла.
- Умова привʼязки `dra.example.com/is-prepared` вказує на те, що пристрій `gpu-1` повинен бути підготовлений (стан `is-prepared` має статус `True`) перед привʼязкою.
- Якщо підготовка пристрою `gpu-1` не вдалася (стан `preparing-failed` має статус `True`), планувальник скасовує привʼязку.
- Планувальник очікує до 600 секунд (типово), доки пристрій не стане готовим.
- Зовнішні контролери можуть використовувати селектор вузла в ResourceClaim для виконання операцій, специфічних для вузла, на вибраному вузлі.

Умови привʼязки пристроїв контролюються функціональною можливістю [`DRADeviceBindingConditions`](/docs/reference/command-line-tools-reference/feature-gates/#DRADeviceBindingConditions) у `kube-apiserver` та `kube-scheduler`.

## Ресурси вузла, доступні для виділення {#node-allocatable-resources}

{{< feature-state feature_gate_name="DRANodeAllocatableResources" >}}

Пристрої, якими керує DRA, можуть мати базове споживання, що складається з ресурсів вузла, доступних для виділення, таких як `cpu`, `memory`, `hugepages-<size>` або `ephemeral-storage`. Ця функція інтегрує ці запити на основі DRA у стандартний облік планувальника поряд зі звичайними запитами в `spec` Podʼа на ці ресурси.

Драйвери DRA визначають, як пристрої споживають ресурси вузла, доступні для виділення, за допомогою двох різних моделей:

*   **Пряме зіставлення ресурсів (`mapping`)**: пристрій DRA безпосередньо надає стандартний ресурс вузла (такий як власний пул ядер CPU або блок памʼяті). Виділення за заявкою безпосередньо відповідає стандартній ємності CPU або памʼяті на вузлі.
*   **Допоміжні накладні витрати пристрою (`overhead`)**: пристрій DRA (такий як GPU або прискорювач) потребує ресурсів хоста (таких як оперативна памʼять хоста) як вторинних накладних витрат для роботи, коли його виділено для Podʼа або контейнера.

### Рекомендації для авторів Podʼів {#considerations-for-pod-authors}

При створенні PodSpec з використанням заявок для цих типів пристроїв слід враховувати кілька моментів:

*   Коли використовуються ресурси на рівні Podʼа, планувальник суворо перевіряє їх як для запитів, так і для лімітів контейнерів:
    *  Сума всіх запитів контейнерів і ресурсів заявок DRA не повинна перевищувати запити на рівні Podʼа; в іншому випадку Pod не зможе бути запланований.
    *  Ліміт кожного окремого контейнера плюс його виділення DRA не повинні перевищувати ліміти на рівні Podʼа; в іншому випадку Pod не зможе бути запланований.
*   Загальна потреба контейнера в ресурсах є сумою його ресурсів на рівні контейнера та будь-яких ресурсів вузла, доступних для виділення, з повʼязаних з ним заявок на ресурси.
*   **Відсутні ліміти:** Для `cpu`, `memory` та `ephemeral-storage` виділення DRA додаються до лімітів cgroup або виселення лише тоді, коли ліміт встановлено в `spec` Podʼа або контейнера; інакше ресурс на рівні ліміту залишатиметься необмеженим. Для `hugepages-<size>` виділення DRA застосовуються, навіть якщо в `spec` контейнера немає ліміту великих сторінок (якщо не встановлено ліміт великих сторінок на рівні Podʼа).
*   **Обмеження спільного використання заявок:** Заявки, що використовують пряме зіставлення ресурсів (`mapping`), не можуть спільно використовуватися кількома Podʼами (зокрема членами одного PodGroup). Заявки для пристроїв з `overhead` можуть підтримувати спільне використання пристроїв, а накладні витрати відстежуються окремо для кожного Podʼа або контейнера.
*   Podʼи із заявками DRA підтримують зміну розміру на місці для стандартних запитів у `spec`. Планувальник забезпечує, щоб змінені стандартні запити разом зі статичними виділеннями DRA все ще вміщувалися на вузлі.
*   **ResourceQuota, HPA та `kubectl describe node`:** `ResourceQuota` враховує ресурси вузла, доступні для виділення, через DRA (застосовуючи жорсткі ліміти під час оновлення `pods/status` на фазі PreBind), HorizontalPodAutoscaler (HPA) включає їх у розрахунки використання запитів Podʼа, а `kubectl describe node` показує їх у рядках окремого Podʼа та загальних підсумках ресурсів вузла.

### Деталі для авторів драйверів DRA {#details-for-dra-driver-authors}

Драйвери DRA оголошують це базове споживання ресурсів вузла, доступних для виділення, за допомогою поля `nodeAllocatableResources` для пристроїв у ResourceSlice. Це визначає перетворення запитуваного пристрою DRA або ємності у стандартні ресурси, які відстежуються у полі `status.allocatable` вузла (зверніть увагу, що розширені ресурси для цього поля не підтримуються). Це корисно як для драйверів, які безпосередньо надають нативні ресурси (наприклад, драйвер DRA для CPU або памʼяті), так і для пристроїв, які потребують допоміжних залежностей від вузла (наприклад, прискорювач, якому потрібна памʼять хоста).

Поле `nodeAllocatableResources` підтримує два різні випадки використання:

* **Зіставлення**: використовується, коли пристрій DRA безпосередньо представляє стандартний ресурс (наприклад, драйвер DRA для CPU або памʼяті). Планувальник обчислює точну кількість, масштабуючи ємність за допомогою `capacityMultiplier` (з `capacityKey`) або масштабуючи кількість пристроїв за допомогою `deviceMultiplier`.
*   **Накладні витрати**: використовується, коли пристрій потребує допоміжних залежностей від вузла (наприклад, памʼять хоста, яку споживає GPU). Це може бути визначено як фіксована вартість `perPod` або змінна вартість `perContainer`, яка масштабується лінійно з кількістю контейнерів, що посилаються на пристрій.

#### Приклад: драйвер CPU DRA (Зіставлення) {#example-cpu-dra-driver-mapping}

Ось приклад, де драйвер CPU DRA надає сокет CPU як пул із 128 CPU, використовуючи [споживану місткість DRA](/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#consumable-capacity). `capacityKey` повʼязує споживану місткість `cpu` безпосередньо зі стандартним ресурсом вузла `cpu`, доступним для виділення:

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceSlice
metadata:
  name: my-node-cpus
spec:
  driver: cpu.example.com
  nodeName: my-node
  pool:
    name: socket-cpus
    generation: 1
    resourceSliceCount: 1
  devices:
  - name: socket0cpus
    allowMultipleAllocations: true
    capacity:
      cpu:
        value: "128"
    nodeAllocatableResources:
      cpu:
        mapping:
          capacityKey: "cpu"
          capacityMultiplier: "1"
  - name: socket1cpus
    allowMultipleAllocations: true
    capacity:
      cpu:
        value: "128"
    nodeAllocatableResources:
      cpu:
        mapping:
          capacityKey: "cpu"
          capacityMultiplier: "1"
```

#### Приклад: прискорювач з допоміжними ресурсами (Накладні витрати) {#example-accelerator-with-auxiliary-resources-overhead}

Ось приклад ResourceSlice, де прискорювач потребує додаткових 8Gi памʼяті на кожен Pod для функціонування:

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceSlice
metadata:
  name: my-node-xpus
spec:
  driver: xpu.example.com
  nodeName: my-node
  pool:
    name: xpu-pool
    generation: 1
    resourceSliceCount: 1
  devices:
  - name: xpu-model-x-001
    attributes:
      example.com/model:
        string: "model-x"
    nodeAllocatableResources:
      memory:
        overhead:
          perPod: "8Gi"
```

Перш ніж привʼязати Pod до вузла, `kube-scheduler` агрегує точні кількості ресурсів вузла, доступних для виділення та виділених через DRA, і записує їх у поле `status.extraNodeAllocatableResources` Podʼа: один запис для Podʼа має порожній `containerName`, а записи окремих контейнерів мають ключі за `containerName`. Це забезпечує чітку й стабільну передачу від планувальника до kubelet та інших компонентів панелі управління.

Ключовим є те, що kubelet нативно використовує цей API для узгодження системних меж:
* **cgroups**: cgroups для Podʼів та контейнерів включають розподіл ресурсів на основі DRA, що запобігає штучному обмеженню продуктивності робочих навантажень ядром.
* **Оцінки OOM**: kubelet враховує запити памʼяті DRA контейнера в ефективному запиті памʼяті контейнера.
* **Виселення та витіснення**: kubelet враховує виділення DRA під час ранжування виселень, виселення через ліміти `ephemeral-storage` та витіснення.

{{< note >}}
У v1.38 поле `status.extraNodeAllocatableResources` замінює альфа-поле `status.nodeAllocatableResourceClaimStatuses`. kubelet з увімкненою функціональною можливістю `DRANodeAllocatableResources` оголошує вузлову функцію `DRAExtraNodeAllocatableResources`. Якщо у v1.37 ви використовували альфа-функціональну можливість, після оновлення перестворіть Podʼи, які використовують пристрої з `nodeAllocatableResources`.
{{< /note >}}

Ресурси вузла, доступні для виділення, є бета-функцією. У v1.38 її типово вимкнено за типового `--min-compatibility-version` зі значенням `1.37` і типово увімкнено, коли `--min-compatibility-version` встановлено на `1.38` або новішу версію. Увімкнути її явно можна за допомогою [функціональної можливості `DRANodeAllocatableResources`](/docs/reference/command-line-tools-reference/feature-gates/#DRANodeAllocatableResources) в `kube-apiserver`, `kube-scheduler`, `kubelet` та `kube-controller-manager`.
