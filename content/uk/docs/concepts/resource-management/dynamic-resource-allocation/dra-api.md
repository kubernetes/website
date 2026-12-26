---
title: Обʼєкти API DRA
content_type: concept
weight: 10
api_metadata:
- apiVersion: "resource.k8s.io/v1"
  kind: "ResourceClaim"
- apiVersion: "resource.k8s.io/v1"
  kind: "ResourceClaimTemplate"
- apiVersion: "resource.k8s.io/v1"
  kind: "DeviceClass"
- apiVersion: "resource.k8s.io/v1"
  kind: "ResourceSlice"
---

<!-- overview -->

На цій сторінці описано види API Kubernetes, які динамічний розподіл ресурсів (DRA) використовує для категоризації, запиту та розподілу пристроїв.

<!-- body -->

## Термінологія DRA {#terminology}

DRA використовує наведені нижче види API Kubernetes для забезпечення основних функцій розподілу. Усі ці види API входять до {{< glossary_tooltip text="групи API" term_id="api-group" >}} `resource.k8s.io/v1`.

DeviceClass
: Визначає категорію пристроїв, які можна запитувати, і спосіб вибору конкретних атрибутів пристроїв у запитах. Параметрам DeviceClass можуть відповідати нуль або більше пристроїв у ResourceSlice. Щоб запросити пристрої з DeviceClass, ResourceClaim вибирають конкретні атрибути пристроїв.

ResourceClaim
: Описує запит на доступ до підключених ресурсів, таких як пристрої, у кластері. ResourceClaim надають Podʼам доступ до конкретного ресурсу. Оператори робочих навантажень можуть створювати ResourceClaim самостійно, або Kubernetes може генерувати їх на основі ResourceClaimTemplate.

ResourceClaimTemplate
: Визначає шаблон, який Kubernetes використовує для створення окремих ResourceClaim для кожного Podʼа робочого навантаження. ResourceClaimTemplate надають Podʼам доступ до окремих подібних ресурсів. Кожен ResourceClaim, який Kubernetes генерує із шаблону, привʼязаний до конкретного Podʼа. Коли Pod завершує роботу, Kubernetes видаляє відповідний ResourceClaim.

ResourceSlice
: Представляє один або кілька ресурсів, підключених до вузлів, наприклад пристроїв. Драйвери створюють ResourceSlice у кластері та керують ними. Коли ResourceClaim створено й використано в Podʼі, Kubernetes використовує ResourceSlice для пошуку вузлів, які мають доступ до запитаних ресурсів. Kubernetes розподіляє ресурси для ResourceClaim і призначає Pod на вузол, який має доступ до цих ресурсів.

### DeviceClass {#deviceclass}

DeviceClass дає адміністраторам кластера або драйверам пристроїв змогу визначати категорії пристроїв у кластері. DeviceClass повідомляють операторам, які пристрої та як саме вони можуть запитувати. Ви можете використовувати [Common Expression Language (CEL)](https://cel.dev) для вибору пристроїв за певними атрибутами. ResourceClaim, який посилається на DeviceClass, може запитувати конкретні конфігурації в межах цього DeviceClass.

Інформацію про створення DeviceClass дивіться в розділі [Налаштування DRA у кластері](/docs/tasks/configure-pod-container/assign-resources/set-up-dra-cluster).

### ResourceClaim і ResourceClaimTemplate {#resourceclaims-templates}

ResourceClaim визначає ресурси, потрібні робочому навантаженню. Кожен ResourceClaim містить _запити_, які посилаються на DeviceClass і вибирають пристрої з нього. ResourceClaim також можуть використовувати _селектори_ для фільтрування пристроїв за певними вимогами та _обмеження_ для звуження переліку пристроїв, які можуть задовольнити запит. Оператори робочих навантажень можуть створювати ResourceClaim самостійно, або Kubernetes може генерувати їх на основі ResourceClaimTemplate. ResourceClaimTemplate визначає шаблон, який Kubernetes може використовувати для автоматичного створення ResourceClaim для Podʼів.

#### Випадки використання ResourceClaim і ResourceClaimTemplate {#when-to-use-rc-rct}

Вибір способу залежить від ваших вимог:

* **ResourceClaim**: ви хочете, щоб кілька Podʼів спільно використовували доступ до певних пристроїв. Ви самостійно керуєте життєвим циклом створених вами ResourceClaim.
* **ResourceClaimTemplate**: ви хочете, щоб Podʼи мали незалежний доступ до окремих пристроїв з подібною конфігурацією. Kubernetes генерує ResourceClaim зі специфікації в ResourceClaimTemplate. Час життя кожного згенерованого ResourceClaim привʼязаний до часу життя відповідного Podʼа.
* [**ResourceClaimTemplate для PodGroup**](#workload-resource-claims): ви хочете, щоб {{< glossary_tooltip text="PodGroup" term_id="podgroup" >}} мали незалежний доступ до окремих пристроїв з подібною конфігурацією, які можуть спільно використовувати їхні Podʼи. Kubernetes генерує один ResourceClaim для PodGroup зі специфікації в ResourceClaimTemplate. Час життя кожного згенерованого ResourceClaim привʼязаний до часу життя відповідної PodGroup. Для цього потрібно увімкнути функціональну можливість [`DRAWorkloadResourceClaims`](/docs/reference/command-line-tools-reference/feature-gates/#DRAWorkloadResourceClaims).

Визначаючи робоче навантаження, ви можете використовувати {{< glossary_tooltip term_id="cel" text="Common Expression Language (CEL)" >}} для фільтрування за певними атрибутами або місткістю пристроїв. Доступні параметри фільтрування залежать від пристрою та драйверів.

Якщо ви безпосередньо посилаєтеся на певний ResourceClaim у Podʼі, цей ResourceClaim має вже існувати в тому самому просторі імен, що й Pod. Якщо ResourceClaim не існує в цьому просторі імен, Pod не буде заплановано. Така поведінка подібна до вимоги, щоб PersistentVolumeClaim існував у тому самому просторі імен, що й Pod, який на нього посилається.

Ви можете посилатися в Podʼі на автоматично згенерований ResourceClaim, але це не рекомендовано, оскільки автоматично згенеровані ResourceClaim привʼязані до часу життя Podʼа або PodGroup, які спричинили їх створення.

Щоб дізнатися, як запитувати ресурси одним із цих способів, дивіться [Розподіл пристроїв для робочих навантажень за допомогою DRA](/docs/tasks/configure-pod-container/assign-resources/allocate-devices-dra/).

#### Пріоритетний список {#prioritized-list}

{{< feature-state feature_gate_name="DRAPrioritizedList" >}}

Ви можете надати пріоритетний список підзапитів для запитів у ResourceClaim або ResourceClaimTemplate. Планувальник вибере перший підзапит, для якого можна розподілити ресурси. Це дає користувачам змогу вказати альтернативні пристрої, які робоче навантаження може використовувати, якщо основний варіант недоступний.

У наведеному нижче прикладі ResourceClaimTemplate запитує пристрій чорного кольору великого розміру. Якщо пристрій із такими атрибутами недоступний, Pod неможливо запланувати. Завдяки функції пріоритетного списку можна вказати другий альтернативний варіант, який запитує два пристрої білого кольору малого розміру. Великий чорний пристрій буде розподілено, якщо він доступний. Якщо його немає, але доступні два малі білі пристрої, Pod усе одно зможе запуститися.

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: prioritized-list-claim-template
spec:
  spec:
    devices:
      requests:
      - name: req-0
        firstAvailable:
        - name: large-black
          deviceClassName: resource.example.com
          selectors:
          - cel:
              expression: |-
                device.attributes["resource-driver.example.com"].color == "black" &&
                device.attributes["resource-driver.example.com"].size == "large"
        - name: small-white
          deviceClassName: resource.example.com
          selectors:
          - cel:
              expression: |-
                device.attributes["resource-driver.example.com"].color == "white" &&
                device.attributes["resource-driver.example.com"].size == "small"
          count: 2
```

Якщо Pod може бути розміщений на кількох вузлах кластера, планувальник використовує індекс вибраних підзапитів з усіх пріоритетних списків як один із чинників оцінювання кожного вузла. Тому вузли, які можуть розподілити пристрої, запитані в підзапиті з вищим пріоритетом, з більшою ймовірністю будуть вибрані, ніж вузли, які можуть розподілити пристрої лише для підзапитів із нижчим пріоритетом.

Рішення ухвалюється окремо для кожного Podʼа, тому, якщо Pod входить до ReplicaSet або подібної групи, не можна покладатися на те, що для всіх учасників групи буде вибрано однаковий підзапит. Ваше робоче навантаження має це враховувати.

#### ResourceClaim для робочого навантаження {#workload-resource-claims}

{{< feature-state feature_gate_name="DRAWorkloadResourceClaims" >}}

Коли ви організовуєте Podʼи за допомогою [Workload API](/docs/concepts/workloads/workload-api/), ви можете резервувати ResourceClaim для цілих {{< glossary_tooltip text="PodGroup" term_id="podgroup" >}} замість окремих Podʼів і генерувати ResourceClaim за ResourceClaimTemplate для PodGroup замість одного Podʼа. Це дає змогу Podʼам у PodGroup спільно використовувати доступ до пристроїв, розподілених для згенерованого ResourceClaim.

Ця функція розвʼязує дві проблеми:

- Список `status.reservedFor` API ResourceClaim може містити лише 256 елементів. Оскільки kube-scheduler записує до цього списку лише окремі Podʼи, ResourceClaim можуть спільно використовувати лише 256 Podʼів. Можливість записувати PodGroup у `status.reservedFor` дає змогу значно більшій кількості Podʼів спільно використовувати ResourceClaim.
- Podʼи можуть спільно використовувати ResourceClaim, лише коли відома його точна назва. Для складних робочих навантажень, які реплікують _групи_ Podʼів, ResourceClaim, спільні для Podʼів у кожній групі, потрібно явно створювати й видаляти під час збільшення або зменшення кількості груп. Завдяки створенню ResourceClaim для кожної PodGroup один ResourceClaimTemplate може бути основою для ResourceClaim, які автоматично реплікуються та можуть спільно використовуватися Podʼами у PodGroup.

API PodGroup визначає поле `spec.resourceClaims` з такою самою структурою та подібним значенням, як і поле `spec.resourceClaims` в API Pod:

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

Як і запити, створені Podʼами, запити для PodGroup, у яких визначено `resourceClaimName`, посилаються на ResourceClaim за назвою. Запити, у яких визначено `resourceClaimTemplateName`, посилаються на ResourceClaimTemplate, з якого створюється один ResourceClaim для всієї PodGroup, що може спільно використовуватися її Podʼами.

Якщо Pod визначає запит із `name`, `resourceClaimName` і `resourceClaimTemplateName`, які всі збігаються з одним із записів `spec.resourceClaims` його PodGroup, kube-scheduler резервує ResourceClaim для PodGroup замість Podʼа. Якщо запит Podʼа не збігається з жодним із запитів його PodGroup, kube-scheduler резервує ResourceClaim для Podʼа. В обох випадках резервування записується в `status.reservedFor` обʼєкта ResourceClaim. Резервування для PodGroup і відповідний розподіл ресурсів зберігаються в ResourceClaim до видалення PodGroup, навіть якщо в групі більше немає Podʼів.

Якщо запит Podʼа, що збігається із запитом PodGroup, визначає `resourceClaimTemplateName`, для PodGroup генерується один ResourceClaim. Інші Podʼи у групі, які визначають такий самий запит, спільно використовуватимуть цей згенерований ResourceClaim, замість того щоб спричиняти створення нового ResourceClaim для кожного Podʼа. Незалежно від того, чи збігається запит із `resourceClaimTemplateName` із запитом PodGroup, назва згенерованого ResourceClaim записується в `status.resourceClaimStatuses` Podʼа.

Відповідний запит PodGroup на ResourceClaimTemplate спричиняє створення ResourceClaim, лише якщо увімкнено функціональну можливість [`DRAWorkloadResourceClaims`](/docs/reference/command-line-tools-reference/feature-gates/#DRAWorkloadResourceClaims). Коли функціональну можливість вимкнено, ResourceClaim взагалі не створюється замість створення окремих ResourceClaim для Podʼів. Це запобігає створенню зайвих ResourceClaim для окремих Podʼів під час оновлення кластера або розгортання чи відкату функціональної можливості між `kube-apiserver` і `kube-controller-manager`.

ResourceClaim, згенеровані з ResourceClaimTemplate для PodGroup, мають такий самий життєвий цикл, як PodGroup. ResourceClaim спочатку створюється, коли існують і PodGroup, і її ResourceClaimTemplate. ResourceClaim видаляється після видалення PodGroup, коли ResourceClaim більше не зарезервований.

Розгляньмо такий приклад:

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
---
apiVersion: v1
kind: Pod
metadata:
  name: training-group-pod-1
  namespace: some-ns
spec:
  ...
  schedulingGroup:
    podGroupName: training-group
  resourceClaims:
  - name: pod-claim
    resourceClaimName: my-pod-claim
  - name: pod-claim-template
    resourceClaimTemplateName: my-pod-template
  - name: pg-claim
    resourceClaimName: my-pg-claim
  - name: pg-claim-template
    resourceClaimTemplateName: my-pg-template
```

У цьому прикладі PodGroup `training-group` має один Pod з назвою `training-group-pod-1`. Запити Podʼа `pod-claim` і `pod-claim-template` не збігаються з жодним запитом PodGroup, тому PodGroup не впливає на них: ResourceClaim `my-pod-claim` резервується для Podʼа, а з ResourceClaimTemplate `my-pod-template` генерується ResourceClaim, який також резервується для Podʼа. Запити `pg-claim` і `pg-claim-template` збігаються із запитами PodGroup. ResourceClaim `my-pg-claim` резервується для PodGroup, а з ResourceClaimTemplate `my-pg-template` генерується ResourceClaim, який також резервується для PodGroup.

Повʼязування ResourceClaim з ресурсами Workload API контролюється [функціональною можливістю `DRAWorkloadResourceClaims`](/docs/reference/command-line-tools-reference/feature-gates/#DRAWorkloadResourceClaims) у `kube-apiserver`, `kube-controller-manager`, `kube-scheduler` і `kubelet`.

### ResourceSlice {#resourceslice}

Кожен ResourceSlice представляє один або кілька {{< glossary_tooltip term_id="device" text="пристроїв" >}} у пулі. Пулом керує драйвер пристроїв, який створює ResourceSlice та керує ними. Ресурси в пулі можуть бути представлені одним ResourceSlice або розподілені між кількома ResourceSlice.

ResourceSlice надають корисну інформацію користувачам пристроїв і планувальнику та є критично важливими для динамічного розподілу ресурсів. Кожен ResourceSlice має містити такі відомості:

* **Пул ресурсів**: група з одного або кількох ресурсів, якими керує драйвер. Пул може охоплювати кілька ResourceSlice. Зміни ресурсів у пулі мають поширюватися на всі ResourceSlice цього пулу. За це поширення відповідає драйвер пристроїв, який керує пулом.
* **Пристрої**: пристрої в керованому пулі. ResourceSlice може містити всі пристрої в пулі або їхню частину. ResourceSlice визначає відомості про пристрої, такі як атрибути, версії та місткість. Користувачі пристроїв можуть вибирати пристрої для розподілу, фільтруючи їх за цими відомостями в ResourceClaim або DeviceClass.
* **Вузли**: вузли, які мають доступ до ресурсів. Драйвери можуть вибирати, які вузли матимуть доступ до ресурсів: усі вузли кластера, один вузол із зазначеною назвою або вузли з певними мітками.

Драйвери використовують {{< glossary_tooltip text="контролер" term_id="controller" >}} для узгодження ResourceSlice в кластері з інформацією, яку драйвер має опублікувати. Цей контролер перезаписує будь-які ручні зміни, зокрема створення або зміну ResourceSlice користувачами кластера.

Розгляньмо такий приклад ResourceSlice:

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceSlice
metadata:
  name: cat-slice
spec:
  driver: "resource-driver.example.com"
  pool:
    generation: 1
    name: "black-cat-pool"
    resourceSliceCount: 1
  # Поле allNodes визначає, чи може будь-який вузол кластера отримати доступ до пристрою.
  allNodes: true
  devices:
  - name: "large-black-cat"
    attributes:
      color:
        string: "black"
      size:
        string: "large"
      cat:
        bool: true
```

Цим ResourceSlice у пулі `black-cat-pool` керує драйвер `resource-driver.example.com`. Поле `allNodes: true` вказує, що будь-який вузол кластера має доступ до пристроїв. У ResourceSlice є один пристрій з назвою `large-black-cat` і такими атрибутами:

* `color`: `black`
* `size`: `large`
* `cat`: `true`

DeviceClass може вибрати цей ResourceSlice за цими атрибутами, а ResourceClaim може відфільтрувати конкретні пристрої в цьому DeviceClass.

#### Іменування та визначення пріоритету {#resourceslice-naming-and-prioritization}

Порядок, у якому планувальник Kubernetes оцінює пристрої для розподілу, визначається лексикографічним сортуванням назв ResourceSlice та пулів ресурсів. Планувальник використовує стратегію першого придатного варіанта: він вибирає перший доступний пристрій, який задовольняє вимоги запиту.

Це дає змогу впливати на пріоритет розподілу ресурсів за допомогою назв, наданих пулам і ResourceSlice. Зверніть увагу, що пули без [умов привʼязування](/docs/concepts/resource-management/dynamic-resource-allocation/how-dra-works/#device-binding-conditions) завжди оцінюються перед пулами з умовами привʼязування, незалежно від їхніх назв.

Для драйверів, створених з використанням пакета Go `k8s.io/dynamic-resources/kubeletplugin` або контролера ResourceSlice із цього модуля, ці компоненти автоматично керують іменуванням ResourceSlice, щоб забезпечити їх оцінювання в порядку, визначеному драйвером.

## Адміністративний доступ {#admin-access}

{{< feature-state feature_gate_name="DRAAdminAccess" >}}

Ви можете позначити запит у ResourceClaim або ResourceClaimTemplate як такий, що має привілейовані можливості для обслуговування та усунення несправностей. Запит з адміністративним доступом надає доступ до пристроїв, які вже використовуються, і може надавати додаткові дозволи під час надання пристрою контейнеру:

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: large-black-cat-claim-template
spec:
  spec:
    devices:
      requests:
      - name: req-0
        exactly:
          deviceClassName: resource.example.com
          allocationMode: All
          adminAccess: true
```

Адміністративний доступ є привілейованим режимом, і його не слід надавати звичайним користувачам у багатокористувацьких кластерах. Поле `adminAccess` можуть використовувати лише користувачі, уповноважені створювати обʼєкти ResourceClaim або ResourceClaimTemplate у просторах імен із міткою `resource.kubernetes.io/admin-access: "true"` (з урахуванням регістру). Це гарантує, що користувачі без адміністративних прав не зможуть зловживати цією функцією.

Адміністративний доступ контролюється [функціональною можливістю `DRAAdminAccess`](/docs/reference/command-line-tools-reference/feature-gates/#DRAAdminAccess) у `kube-apiserver`, `kube-scheduler` і `kubelet`.

## Атрибути типу список {#list-type-attributes}

{{< feature-state feature_gate_name="DRAListTypeAttributes" >}}

Ця функція покращує API ResourceSlice, даючи драйверам DRA змогу задавати для атрибутів пристроїв значення у вигляді списків, а не лише скалярні значення. Це корисно для моделювання складніших внутрішніх топологій вузла, наприклад коли CPU має суміжність із кількома кореневими комплексами PCIe.

Для авторів ResourceClaim (кінцевих користувачів) це означає, що `matchAttribute` і `distinctAttribute` краще працюють у таких випадках.

- `matchAttribute` — два атрибути повинні мати *непорожній перетин списків*, а не бути ідентичними (скалярні значення розглядаються як списки з одного елемента). Це означає, що якщо один драйвер публікує одне значення, наприклад кореневого комплексу PCIe, а інший публікує список, обмеження виконується, якщо це значення є десь у списку.
- `distinctAttribute` — значення атрибутів мають бути *попарно неперетинними* (жодні два пристрої не мають спільного значення).

Щоб допомогти авторам ResourceClaim використовувати атрибути, які можуть бути списками, у виразах CEL, ця функція також додає функцію CEL `includes()`.

```
# Scalar attribute (backward compatible)
# assume: device.attributes["dra.example.com"].model = "model-a"
device.attributes["dra.example.com"].model.includes("model-a")  # true
device.attributes["dra.example.com"].model.includes("model-b")  # false

# List-type attribute (requires DRAListTypeAttributes)
# assume: device.attributes["dra.example.com"].supported-models= ["model-a", "model-b"]
device.attributes["dra.example.com"].supported-models.includes("model-a")  # true
device.attributes["dra.example.com"].supported-models.includes("model-c")  # false
```

### Подробиці для авторів драйверів DRA {#details-for-dra-driver-authors}

Типово кожен `DeviceAttribute` містить рівно одне скалярне значення: булеве значення, ціле число, рядок або рядок семантичної версії. Функціональна можливість `DRAListTypeAttributes` розширює `DeviceAttribute` чотирма полями типу список, даючи пристрою змогу оголошувати кілька значень одного атрибута:

- **`bools`** — список булевих значень
- **`ints`** — список 64-бітних цілих чисел
- **`strings`** — список рядків (кожен завдовжки не більше 64 символів)
- **`versions`** — список рядків семантичних версій відповідно до специфікації semver.org 2.0.0 (кожен завдовжки не більше 64 символів)

Загальна кількість окремих значень атрибутів для одного пристрою (скалярні поля та всі елементи списків разом) обмежена **48**. Якщо будь-який пристрій у ResourceSlice використовує цю функцію або інші розширені функції, наприклад taint, ResourceSlice може містити не більше **64** пристроїв.

Ось приклад пристрою, який оголошує кілька підтримуваних моделей за допомогою рядкового атрибута типу список:

```yaml
kind: ResourceSlice
apiVersion: resource.k8s.io/v1
metadata:
  name: example-resourceslice
spec:
  nodeName: worker-1
  pool:
    name: pool
    generation: 1
    resourceSliceCount: 1
  driver: dra.example.com
  devices:
  - name: gpu-0
    attributes:
      dra.example.com/supported-models:
        strings:
        - model-a
        - model-b
```

Атрибути типу список контролюються [функціональною можливістю `DRAListTypeAttributes`](/docs/reference/command-line-tools-reference/feature-gates/#DRAListTypeAttributes) у `kube-apiserver` і `kube-scheduler`.

## Похідні атрибути {#derived-attributes}

{{< feature-state feature_gate_name="DRADerivedAttributes" >}}

Обмеження `matchAttribute` і `distinctAttribute` зазвичай вимагають, щоб пристрої публікували атрибути з абсолютно однаковою назвою. Якщо драйвер GPU публікує `pcie_locality`, а драйвер NIC публікує `pcie_root` (або вбудовує ту саму інформацію в рядок, наприклад `numa0-pcie1`), планувальник не може розпізнати, що вони означають одне й те саме. Тому пристрої від цих двох драйверів неможливо розмістити разом без попереднього узгодження спільної назви атрибута.

`derivedAttributes` дає змогу усунути цю невідповідність безпосередньо в запиті, не чекаючи стандартизації спільних назв атрибутів драйверами. Додайте один або кілька записів `derivedAttributes` до запиту в `.spec.devices.requests[].exactly` або `.spec.devices.requests[].firstAvailable[]`. Кожен запис визначає вираз CEL, який планувальник обчислює для кожного пристрою-кандидата для цього запиту. Результат стає віртуальним атрибутом, на який можна посилатися з обмеження `matchAttribute` або `distinctAttribute` так само, як на атрибут пристрою, наданий драйвером.

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata:
  name: gpu-nic-numa-alignment
spec:
  devices:
    requests:
    - name: gpu
      exactly:
        deviceClassName: gpu.example.com
        count: 1
        derivedAttributes:
        - name: derived/numa
          expression: device.attributes["gpu.example.com"].numa
    - name: nic
      exactly:
        deviceClassName: nic.example.com
        count: 1
        derivedAttributes:
        - name: derived/numa
          expression: device.attributes["nic.example.com"].numaNode
    constraints:
    - requests: ["gpu", "nic"]
      matchAttribute: derived/numa
```

У цьому прикладі драйвери `gpu` і `nic` публікують інформацію про топологію під різними назвами атрибутів (`numa` і `numaNode`). Кожен запит обчислює спільне значення `derived/numa` з атрибутів власного пристрою, а обмеження `matchAttribute` узгоджує два запити за цим віртуальним атрибутом, хоча драйвери не узгоджували спільної назви атрибута.

Важливі відомості про `derivedAttributes`:

- **Іменування**: `name` має складатися з піддомену DNS, за яким ідуть `/` та ідентифікатор C, у тому самому форматі, що й назви атрибутів, наданих драйвером (наприклад, `example.com/numaNode` або `derived/numaNode`). Якщо назва збігається з уже опублікованим драйвером атрибутом, значення похідного атрибута затінює значення, надане драйвером, під час зіставлення обмежень. Використовуйте префікс домену, який жоден драйвер не використовуватиме, наприклад `derived/`, якщо хочете уникнути ненавмисного затінення. Для кожного запиту можна визначити до 32 похідних атрибутів.
- **Обовʼязкове використання в обмеженні**: на кожен похідний атрибут має посилатися принаймні одне обмеження `matchAttribute` або `distinctAttribute`, яке застосовується до запиту (або підзапиту), що визначає цей атрибут. Інакше ResourceClaim не пройде перевірку.
- **Область і порядок обчислення**: `expression` обчислюється один раз для кожного пристрою-кандидата після того, як власні селектори CEL запиту (`.selectors[].cel`) вже відфільтрували цей пристрій. Тому на похідні атрибути не можна посилатися з виразів селекторів, і вони недоступні через `device.attributes` у середовищі CEL.
- **Тип результату**: результатом `expression` має бути скалярне значення (`string`, `int`, `bool` або семантична версія) чи список значень одного з цих скалярних типів, якщо також увімкнено функціональну можливість `DRAListTypeAttributes`.
- **Обмеження вартості**: кожен вираз має максимальну довжину та обмеження на оцінену вартість його обчислення в CEL. Крім того, сукупна оцінена вартість усіх виразів `derivedAttributes` у ResourceClaim також обмежена, щоб обмежити загальні накладні витрати однієї спроби планування. ResourceClaim відхиляється, якщо будь-яке з цих обмежень перевищено.
- **Помилки під час виконання переривають планування**: якщо обчислення виразу для пристрою-кандидата завершується помилкою, наприклад через посилання на атрибут, якого цей пристрій не має, планувальник перериває розподіл і Pod не вдається запланувати, замість того щоб непомітно пропустити цей пристрій. Пишіть вирази з урахуванням можливих помилок, наприклад перевіряючи наявність атрибута перед його читанням.

Похідні атрибути контролюються [функціональною можливістю `DRADerivedAttributes`](/docs/reference/command-line-tools-reference/feature-gates/#DRADerivedAttributes) у `kube-apiserver` і `kube-scheduler`.

Список стандартних атрибутів пристроїв, які можуть публікувати драйвери DRA, дивіться в довіднику [Стандартні атрибути пристроїв](/docs/reference/node/dra-standard-device-attributes/).

## Розподіл розширених ресурсів за допомогою DRA {#extended-resource}

{{< feature-state feature_gate_name="DRAExtendedResource" >}}

Ви можете вказати назву розширеного ресурсу для DeviceClass. Тоді планувальник вибиратиме пристрої, які відповідають класу, для запитів цього розширеного ресурсу. Це дає користувачам змогу й надалі використовувати запити розширених ресурсів у Podʼі для запиту або розширених ресурсів, наданих втулком пристроїв, або пристроїв DRA. На одному вузлі кластера той самий розширений ресурс може надаватися або втулком пристроїв, або DRA. У межах одного кластера той самий розширений ресурс може надаватися втулком пристроїв на одних вузлах і DRA на інших.

У наведеному нижче прикладі для DeviceClass задано `extendedResourceName` зі значенням `example.com/gpu`. Якщо Pod запитує розширений ресурс `example.com/gpu: 2`, його можна запланувати на вузол із двома або більше пристроями, які відповідають DeviceClass.

```yaml
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata:
  name: gpu.example.com
spec:
  selectors:
  - cel:
      expression: device.driver == 'gpu.example.com' && device.attributes['gpu.example.com'].type
        == 'gpu'
  extendedResourceName: example.com/gpu
```

Крім того, користувачі можуть використовувати спеціальний розширений ресурс для розподілу пристроїв без явного створення ResourceClaim, зазначивши префікс назви розширеного ресурсу `deviceclass.resource.kubernetes.io/` та назву DeviceClass. Це працює для будь-якого DeviceClass, навіть якщо в ньому не вказано назву розширеного ресурсу. Отриманий ResourceClaim міститиме запит `ExactCount` для зазначеної кількості пристроїв цього DeviceClass.

Розподіл розширених ресурсів за допомогою DRA контролюється [функціональною можливістю `DRAExtendedResource`](/docs/reference/command-line-tools-reference/feature-gates/#DRAExtendedResource) у `kube-apiserver`, `kube-scheduler`, `kube-controller-manager` і `kubelet`.

Покроковий приклад запиту розширених ресурсів дивіться в розділі [Призначення розширених ресурсів контейнеру](/docs/tasks/configure-pod-container/extended-resource/).

### Запити місткості для розширених ресурсів {#extended-resource-capacity}

{{< feature-state feature_gate_name="DRAExtendedResourceCapacity" >}}

Пристрій, який підтримує [споживану місткість](/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#consumable-capacity), може спільно використовуватися кількома Podʼами, причому кожен розподіл споживає частину місткості пристрою. Коли планувальник задовольняє запит розширеного ресурсу за допомогою DRA, створені ним запити пристроїв не запитують жодної місткості. Тоді кожен розподіл пристрою, який можна спільно використовувати, споживає типову кількість кожного ресурсу місткості: `requestPolicy.default`, визначене драйвером для цієї місткості, або всю місткість, якщо драйвер не визначає типового значення.

Натомість ви можете задати `extendedResourceRequest` у DeviceClass, щоб вибрати, скільки місткості споживає кожен розподіл. Планувальник без змін копіює `extendedResourceRequest.capacity` до кожного запиту пристрою, який він створює для розширеного ресурсу цього DeviceClass. Місткість має таке саме значення, як `spec.devices.requests[].exactly.capacity` у ResourceClaim: вона застосовується до кожного розподілу пристрою. Кількість у Podʼі означає кількість розподілів, тому Pod, який запитує `example.com/gpu-share: 2`, отримує два розподіли, кожен з яких споживає налаштовану місткість, а не один розподіл із подвоєною місткістю.

У наведеному нижче прикладі кожна одиниця розширеного ресурсу `example.com/gpu-share` споживає 10 `shares` пристрою, який можна спільно використовувати:

```yaml
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata:
  name: gpu-share.example.com
spec:
  selectors:
  - cel:
      expression: device.driver == 'gpu.example.com' && device.allowMultipleAllocations == true
  extendedResourceName: example.com/gpu-share
  extendedResourceRequest:
    capacity:
      requests:
        shares: "10"
```

Для Podʼа з одним контейнером, який запитує `example.com/gpu-share: 1`, планувальник створює ResourceClaim із таким запитом пристрою:

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
...
spec:
  devices:
    requests:
    - name: container-0-request-0
      exactly:
        deviceClassName: gpu-share.example.com
        allocationMode: ExactCount
        count: 1
        capacity:
          requests:
            shares: "10"
```

Пристрої, які вибирає DeviceClass, повинні мати ресурси місткості, на які посилається `extendedResourceRequest`. Інакше планувальник не зможе задовольнити запити розширених ресурсів, так само як і тоді, коли селектори DeviceClass не відповідають жодному пристрою. Місткість також застосовується, коли Pod запитує DeviceClass із префіксом `deviceclass.resource.kubernetes.io/`. На вузлах, де розширений ресурс надає втулок пристроїв, планувальник використовує втулок пристроїв, а місткість не застосовується.

Запити місткості для розширених ресурсів контролюються [функціональною можливістю `DRAExtendedResourceCapacity`](/docs/reference/command-line-tools-reference/feature-gates/#DRAExtendedResourceCapacity) у `kube-apiserver` і `kube-scheduler`. Ця функціональна можливість залежить від [функціональної можливості `DRAConsumableCapacity`](/docs/reference/command-line-tools-reference/feature-gates/#DRAConsumableCapacity).

Коли функцію вимкнено в `kube-apiserver`, API-сервер відкидає `extendedResourceRequest` із DeviceClass, який ви створюєте або оновлюєте, якщо поле ще не було задано. DeviceClass, у яких це поле вже є, зберігають його.

Коли функціональну можливість вимкнено в `kube-scheduler`, планувальник не розподіляє пристрої без місткості, яку запитує DeviceClass. Для Podʼа, який запитує розширений ресурс DeviceClass із `extendedResourceRequest`, планувальник відхиляє кожен вузол, на якому DRA мав би надати цей розширений ресурс, і повідомляє, що DeviceClass потребує функціональної можливості `DRAExtendedResourceCapacity`. Вузли, на яких розширений ресурс надає втулок пристроїв, залишаються доступними для Podʼа.
