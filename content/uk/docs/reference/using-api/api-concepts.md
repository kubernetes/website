---
title: Концепції API Kubernetes
content_type: concept
weight: 20
---

<!-- overview -->
API Kubernetes — це програмний інтерфейс на основі ресурсів (RESTful), який надається через HTTP. Він підтримує отримання, створення, оновлення та видалення основних ресурсів за допомогою стандартних HTTP-дієслів (POST, PUT, PATCH, DELETE, GET).

Для деяких ресурсів API включає додаткові субресурси, що дозволяють детальніше налаштовувати авторизацію (наприклад, окремі представлення для деталей Pod та отримання логів), і може приймати та надавати ці ресурси в різних представленнях для зручності або ефективності.

Kubernetes підтримує ефективні сповіщення про зміни ресурсів за допомогою _спостережень_ (_watches_):
{{< glossary_definition prepend="в API Kubernetes watch — це" term_id="watch" length="short" >}}
Kubernetes також забезпечує узгоджені операції отримання списків, щоб клієнти API могли ефективно кешувати, відстежувати та синхронізувати стан ресурсів.

Ви можете переглянути [довідник API](/docs/reference/kubernetes-api/) онлайн або прочитати далі, щоб дізнатися про API загалом.

<!-- body -->
## Терміни API Kubernetes {#standard-api-terminology}

Kubernetes зазвичай використовує загальноприйняту термінологію RESTful для опису концепцій API:

* *Тип ресурсу* — це назва, що використовується в URL (`pods`, `namespaces`, `services`)
* Усі типи ресурсів мають конкретне представлення (їхню схему обʼєкта), яке називається *kind* (вид)
* Список екземплярів типу ресурсу називається *колекцією*
* Окремий екземпляр типу ресурсу називається *ресурсом* і зазвичай також представляє *обʼєкт*
* Для деяких типів ресурсів API включає один або більше *субресурсів*, які представлені як URI-шляхи під ресурсом

Більшість типів ресурсів API Kubernetes є {{< glossary_tooltip text="обʼєктами" term_id="object" >}} — вони представляють конкретний екземпляр концепції у кластері, як-от Pod або простір імен. Невелика кількість типів ресурсів API є *віртуальними*, оскільки вони часто представляють операції над обʼєктами, а не самі обʼєкти, такі як перевірка дозволів (використання POST із JSON-кодованим тілом `SubjectAccessReview` для ресурсу `subjectaccessreviews`), або субресурс `eviction` у Podʼі (використовується для запуску [виселення, ініційованого API](/docs/concepts/scheduling-eviction/api-eviction/)).

### Імена обʼєктів {#object-names}

Усі обʼєкти, які ви можете створити через API, мають унікальне {{< glossary_tooltip text="імʼя" term_id="name" >}} (`name`), що дозволяє ідемпотентне створення та отримання, за винятком віртуальних типів ресурсів, які можуть не мати унікальних імен, якщо вони не можуть бути отримані або не залежать від ідемпотентності.

У межах {{< glossary_tooltip text="Namespace" term_id="namespace" >}} (простору імен) унікальна ідентичність обʼєкта визначається кортежем з його **групи API**, **ресурсу**, **простору імен** та **імені**.

* **Між групами:** Ви можете мати два обʼєкти з однаковим іменем, якщо вони належать до різних груп API (наприклад, `apps` та `example.com`).
* **Між версіями:** Різні версії API (наприклад, `v1` та `v1beta1`) однієї групи та ресурсу представляють ті самі базові дані. Створення обʼєкта з однаковим іменем в іншій версії тієї ж групи призводить до конфлікту імен, оскільки вони мають однакову ідентичність у сховищі.

Деякі обʼєкти не належать до простору імен (наприклад: Nodes), тому їхні імена повинні бути унікальними в межах усього кластера.

### Дієслова API {#api-verbs}

Майже всі типи ресурсів обʼєктів підтримують стандартні HTTP-дієслова — GET, POST, PUT, PATCH та DELETE. Kubernetes також використовує власні дієслова, які часто пишуться малими літерами, щоб відрізняти їх від HTTP-дієслів.

Kubernetes використовує термін **list** для опису дії повернення [колекції](#collections) ресурсів, щоб відрізняти її від отримання одного ресурсу, яке зазвичай називається **get**. Якщо ви надішлете HTTP-запит GET із параметром запиту `?watch`, Kubernetes називає це **watch**, а не **get** (див. [Ефективне виявлення змін](#efficient-detection-of-changes) для деталей).

Запити PUT Kubernetes внутрішньо класифікує як **create** або **update** залежно від стану наявного обʼєкта. **update** відрізняється від **patch**; HTTP-дієслово для **patch** — PATCH.

## URI ресурсів {#resource-uris}

Усі типи ресурсів або належать кластеру (`/apis/GROUP/VERSION/*`), або простору імен (`/apis/GROUP/VERSION/namespaces/NAMESPACE/*`). Тип ресурсу, що належить простору імен, буде видалений при видаленні простору імен, і доступ до цього типу ресурсу контролюється перевірками авторизації в межах простору імен.

Примітка: основні ресурси використовують `/api` замість `/apis` і пропускають сегмент шляху GROUP.

Приклади:

* `/api/v1/namespaces`
* `/api/v1/pods`
* `/api/v1/namespaces/my-namespace/pods`
* `/apis/apps/v1/deployments`
* `/apis/apps/v1/namespaces/my-namespace/deployments`
* `/apis/apps/v1/namespaces/my-namespace/deployments/my-deployment`

Ви також можете отримати доступ до колекцій ресурсів (наприклад, до переліку усіх Nodes). Для отримання колекцій та ресурсів використовуються такі шляхи:

* Ресурси кластерного рівня:

  * `GET /apis/GROUP/VERSION/RESOURCETYPE` — повертає колекцію ресурсів вказаного типу ресурсу
  * `GET /apis/GROUP/VERSION/RESOURCETYPE/NAME` — повертає ресурс з імʼям NAME вказаного типу ресурсу

* Ресурси рівня простору імен:

  * `GET /apis/GROUP/VERSION/RESOURCETYPE` — повертає колекцію всіх
    екземплярів вказаного типу ресурсу в усіх просторах імен
  * `GET /apis/GROUP/VERSION/namespaces/NAMESPACE/RESOURCETYPE` — повертає
    колекцію всіх екземплярів вказаного типу ресурсу в просторі імен NAMESPACE
  * `GET /apis/GROUP/VERSION/namespaces/NAMESPACE/RESOURCETYPE/NAME` —
    повертає екземпляр вказаного типу ресурсу з імʼям NAME в просторі імен NAMESPACE

Оскільки простір імен є типом ресурсу кластерного рівня, ви можете отримати перелік («колекцію») всіх просторів імен за допомогою `GET /api/v1/namespaces` та деталі про конкретний простір імен за допомогою `GET /api/v1/namespaces/NAME`.

* Субресурс кластерного рівня: `GET /apis/GROUP/VERSION/RESOURCETYPE/NAME/SUBRESOURCE`
* Субресурс рівня простору імен: `GET /apis/GROUP/VERSION/namespaces/NAMESPACE/RESOURCETYPE/NAME/SUBRESOURCE`

Підтримувані дієслова для кожного субресурсу будуть відрізнятися залежно від обʼєкта — див. [довідник API](/docs/reference/kubernetes-api/) для отримання додаткової інформації. Немає можливості отримати доступ до субресурсів через декілька ресурсів — зазвичай, якщо це стає необхідним, використовується новий віртуальний тип ресурсу.

## HTTP медіатипи {#alternate-representations-of-resources}

Через HTTP Kubernetes підтримує кодування даних JSON, YAML, CBOR та Protobuf.

Типово Kubernetes повертає обʼєкти у [серіалізації JSON](#json-encoding), використовуючи медіатип `application/json`. Хоча JSON є типовим форматом, клієнти можуть запитувати відповідь у форматі YAML або використовувати ефективніше двійкове [представлення Protobuf](#protobuf-encoding) для кращої продуктивності у великих масштабах.

API Kubernetes реалізує стандартне узгодження типів вмісту HTTP: передача заголовка `Accept` у виклику `GET` вказує серверу спробувати повернути відповідь у бажаному для вас медіатипі. Якщо ви хочете надіслати обʼєкт у форматі Protobuf на сервер для запиту `PUT` або `POST`, вам необхідно відповідно встановити заголовок запиту `Content-Type`.

Якщо ви запитуєте доступний медіатип, API-сервер повертає відповідь з відповідним заголовком `Content-Type`; якщо жоден із запитаних медіатипів не підтримується, API-сервер повертає повідомлення про помилку `406 Not acceptable`. Усі вбудовані типи ресурсів підтримують медіатип `application/json`.

#### Кодування колекцій частинами {#chunked-encoding-of-collections}

Для кодування JSON та Protobuf Kubernetes реалізує власні кодувальники, які записують дані елемент за елементом. Ця функція не змінює вихідні дані, але дозволяє API-серверу уникати завантаження всієї відповіді LIST в памʼять. Слід уникати використання інших типів кодування (включно з форматованим представленням JSON) для великих колекцій ресурсів (>100MB), оскільки це може негативно вплинути на продуктивність.

### Кодування ресурсів у форматі JSON {#json-encoding}

API Kubernetes типово використовує [JSON](https://www.json.org/json-en.html) для кодування тіла HTTP-повідомлень.

Наприклад:

1. Отримати список усіх Podʼів у кластері без вказування бажаного формату

   ```
   GET /api/v1/pods
   ```

   ```
   200 OK
   Content-Type: application/json

   … JSON encoded collection of Pods (PodList object)
   ```

1. Створити Pod, надіславши JSON на сервер та запросивши відповідь у форматі JSON.

   ```
   POST /api/v1/namespaces/test/pods
   Content-Type: application/json
   Accept: application/json
   … JSON encoded Pod object
   ```

   ```
   200 OK
   Content-Type: application/json

   {
     "kind": "Pod",
     "apiVersion": "v1",
     …
   }
   ```

Ви також можете запитувати в цьому кодуванні [таблиці](#table-fetches) та [лише метадані](#metadata-only-fetches).

### Кодування ресурсів у форматі YAML {#yaml-encoding}

Kubernetes також підтримує медіатип [`application/yaml`](https://www.rfc-editor.org/rfc/rfc9512.html) як для запитів, так і для відповідей. [`YAML`](https://yaml.org/) можна використовувати для визначення маніфестів Kubernetes та взаємодії з API.

Наприклад:

1. Отримати список усіх Podʼів у кластері у форматі YAML

   ```
   GET /api/v1/pods
   Accept: application/yaml
   ```

   ```
   200 OK
   Content-Type: application/yaml

   … YAML encoded collection of Pods (PodList object)
   ```

1. Створити Pod, надіславши дані у форматі YAML на сервер і запросивши відповідь у форматі YAML:

   ```
   POST /api/v1/namespaces/test/pods
   Content-Type: application/yaml
   Accept: application/yaml
   … YAML encoded Pod object
   ```

   ```
   200 OK
   Content-Type: application/yaml

   apiVersion: v1
   kind: Pod
   metadata:
     name: my-pod
     …
   ```

Ви також можете запитувати в цьому кодуванні [таблиці](#table-fetches) та [лише метадані](#metadata-only-fetches).

### Кодування Kubernetes Protobuf {#protobuf-encoding}

Kubernetes використовує обгортку-конверт для кодування відповідей у форматі [Protobuf](https://protobuf.dev/). Ця обгортка починається з 4-байтового магічного числа, щоб допомогти ідентифікувати вміст на диску або в etcd як Protobuf (на відміну від JSON). За 4-байтовим магічним числом слідує закодоване у форматі Protobuf повідомлення-обгортка, яке описує кодування та тип основного обʼєкта. Усередині повідомлення-обгортки Protobuf дані внутрішнього обʼєкта записуються за допомогою поля `raw` повідомлення Unknown (дивіться [IDL](#protobuf-encoding-idl) для докладної інформації).

Наприклад:

1. Отримати список усіх Podʼів у кластері у форматі Protobuf.

   ```
   GET /api/v1/pods
   Accept: application/vnd.kubernetes.protobuf
   ```

   ```
   200 OK
   Content-Type: application/vnd.kubernetes.protobuf

   … binary encoded collection of Pods (PodList object)
   ```

1. Створити Pod, надіславши дані, закодовані у форматі Protobuf, на сервер, але запросити відповідь
   у форматі JSON.

   ```
   POST /api/v1/namespaces/test/pods
   Content-Type: application/vnd.kubernetes.protobuf
   Accept: application/json
   … binary encoded Pod object
   ```

   ```
   200 OK
   Content-Type: application/json

   {
     "kind": "Pod",
     "apiVersion": "v1",
     ...
   }
   ```

Ви можете використовувати обидві техніки разом і застосовувати кодування Protobuf Kubernetes для взаємодії з будь-яким API, яке його підтримує, як для читання, так і для запису. Лише деякі типи ресурсів API є [сумісними](#protobuf-encoding-compatibility) з Protobuf.

<a id="protobuf-encoding-idl" />

Формат обгортки:

```
Префікс — чотирибайтове магічне число:
  Bytes 0-3: "k8s\x00" [0x6b, 0x38, 0x73, 0x00]

Закодоване повідомлення Protobuf з таким IDL:
  message Unknown {
    // typeMeta повинне містити рядкові значення для "kind" та "apiVersion", як вони встановлені в обʼєкті JSON
    optional TypeMeta typeMeta = 1;

    // raw містить повний серіалізований обʼєкт у форматі protobuf. Дивіться визначення protobuf у клієнтських бібліотеках для конкретного kind.
    optional bytes raw = 2;

    // contentEncoding — це кодування, яке використовується для даних raw. Якщо не вказано, кодування відсутнє.
    optional string contentEncoding = 3;

    // contentType — це метод серіалізації, який використовується для серіалізації 'raw'. Якщо не вказано, використовується application/vnd.kubernetes.protobuf, і зазвичай
    // цей параметр пропускається.
    optional string contentType = 4;
  }

  message TypeMeta {
    // apiVersion — це група/версія для цього типу
    optional string apiVersion = 1;
    // kind — це назва схеми обʼєкта. Для цього обʼєкта має існувати визначення protobuf.
    optional string kind = 2;
  }
```

{{< note >}}
Клієнти, які отримують відповідь у форматі `application/vnd.kubernetes.protobuf`, що не відповідає очікуваному префіксу, повинні відхилити відповідь, оскільки майбутні версії можуть змінити формат серіалізації несумісним чином і зроблять це шляхом зміни префікса.
{{< /note >}}

Ви також можете запитувати в цьому кодуванні [таблиці](#table-fetches) та [лише метадані](#metadata-only-fetches).

#### Сумісність із Kubernetes Protobuf {#protobuf-encoding-compatibility}

Не всі типи ресурсів API підтримують кодування Kubernetes Protobuf; зокрема, Protobuf недоступний для ресурсів, які визначені як {{< glossary_tooltip term_id="CustomResourceDefinition" text="CustomResourceDefinitions" >}} або надаються через {{< glossary_tooltip text="рівень агрегації" term_id="aggregation-layer" >}}.

Як клієнт, якщо вам може знадобитися працювати з типами розширень, слід вказати кілька типів вмісту в заголовку запиту `Accept` для підтримки резервного переходу на JSON. Наприклад:

```
Accept: application/vnd.kubernetes.protobuf, application/json
```

### Кодування ресурсів у форматі CBOR {#cbor-encoding}

{{< feature-state feature_gate_name="CBORServingAndStorage" >}}

З увімкненою функціональною можливістю [`CBORServingAndStorage`](/docs/reference/command-line-tools-reference/feature-gates/#CBORServingAndStorage) тіла запитів і відповідей для всіх вбудованих типів ресурсів і всіх ресурсів, визначених за допомогою {{< glossary_tooltip term_id="CustomResourceDefinition" text="CustomResourceDefinition" >}}, можуть бути закодовані у двійковий формат даних [CBOR](https://www.rfc-editor.org/rfc/rfc8949). CBOR також підтримується на {{< glossary_tooltip text="рівні агрегації" term_id="aggregation-layer" >}}, якщо його увімкнено в окремих агрегованих API-серверах.

Клієнти повинні вказувати медіатип IANA `application/cbor` в заголовку HTTP-запиту `Content-Type`, коли тіло запиту містить один CBOR-[закодований елемент даних](https://www.rfc-editor.org/rfc/rfc8949.html#section-1.2-4.2), і в заголовку HTTP-запиту `Accept`, коли вони готові прийняти CBOR-кодований елемент даних у відповіді. API-сервери використовуватимуть `application/cbor` в заголовку HTTP-відповіді `Content-Type`, коли тіло відповіді містить CBOR-кодований обʼєкт.

Якщо API-сервер кодує свою відповідь на [запит watch](#efficient-detection-of-changes) за допомогою CBOR, тіло відповіді буде [послідовністю CBOR (CBOR Sequence)](https://www.rfc-editor.org/rfc/rfc8742), а в заголовку HTTP-відповіді `Content-Type` буде використано медіатип IANA `application/cbor-seq`. Кожен елемент послідовності (якщо такі є) є окремою CBOR-кодованою подією спостереження.

На додаток до наявного медіатипу `application/apply-patch+yaml` для YAML-кодованих [конфігурацій server-side apply](#patch-and-apply), API-сервери, у яких увімкнено CBOR, прийматимуть медіатип `application/apply-patch+cbor` для CBOR-кодованих конфігурацій server-side apply. Для `application/json-patch+json` або `application/merge-patch+json`, або `application/strategic-merge-patch+json` немає підтримуваного еквівалента в CBOR.

Ви також можете запитувати в цьому кодуванні [таблиці](#table-fetches) та [лише метадані](#metadata-only-fetches).

## Ефективне виявлення змін {#efficient-detection-of-changes}

API Kubernetes дозволяє клієнтам зробити початковий запит на обʼєкт або колекцію, а потім відстежувати зміни з моменту цього початкового запиту: це **watch**. Клієнти можуть надіслати **list** або **get**, а потім зробити наступний запит **watch**.

Для реалізації цього відстеження змін кожен обʼєкт Kubernetes має поле `resourceVersion`, яке представляє версію цього ресурсу, що зберігається в базовому шарі постійного зберігання. При отриманні колекції ресурсів (як рівня простору імен, так і кластерного рівня) відповідь від API-сервера містить значення `resourceVersion`. Клієнт може використовувати це значення `resourceVersion` для ініціювання **watch** до API-сервера.

Коли ви надсилаєте запит **watch**, API-сервер відповідає потоком змін. Ці зміни перераховують результати операцій (таких як **create**, **delete** та **update**), що відбулися після `resourceVersion`, значення якого було вказане як параметр запиту **watch**. Загальний механізм **watch** дозволяє клієнту отримати поточний стан, а потім підписатися на подальші зміни, не пропускаючи жодної події.

Якщо **watch** клієнта відʼєднується, цей клієнт може розпочати новий **watch** з останнього повернутого `resourceVersion`; клієнт також може виконати новий запит **get** / **list** і почати знову. Див. [Семантика версій ресурсів](#resource-versions) для отримання детальнішої інформації.

Наприклад:

1. Отримати список усіх Podʼів у вказаному просторі імен.

   ```http
   GET /api/v1/namespaces/test/pods
   ---
   200 OK
   Content-Type: application/json

   {
     "kind": "PodList",
     "apiVersion": "v1",
     "metadata": {"resourceVersion":"10245"},
     "items": [...]
   }
   ```

2. Починаючи з версії ресурсу 10245, отримувати сповіщення про будь-які операції API
   (такі як **create**, **delete**, **patch** або **update**), що впливають на Podʼи у
   просторі імен _test_. Кожне сповіщення про зміну — це документ JSON. Тіло HTTP-відповіді
   (надається як `application/json`) складається із серії документів JSON.

   ```http
   GET /api/v1/namespaces/test/pods?watch=1&resourceVersion=10245
   ---
   200 OK
   Transfer-Encoding: chunked
   Content-Type: application/json

   {
     "type": "ADDED",
     "object": {"kind": "Pod", "apiVersion": "v1", "metadata": {"resourceVersion": "10596", ...}, ...}
   }
   {
     "type": "MODIFIED",
     "object": {"kind": "Pod", "apiVersion": "v1", "metadata": {"resourceVersion": "11020", ...}, ...}
   }
   ...
   ```

Сервер Kubernetes зберігає історичний запис змін лише протягом обмеженого часу. Кластери, що використовують etcd 3, типово зберігають зміни за останні 5 хвилин. Коли запитувані операції **watch** не вдаються через недоступність історичної версії цього ресурсу, клієнти повинні обробляти цей випадок, розпізнаючи код статусу `410 Gone`, очищаючи свій локальний кеш, виконуючи нову операцію **get** або **list** і починаючи **watch** з `resourceVersion`, яке було повернуто.

Для підписки на колекції клієнтські бібліотеки Kubernetes зазвичай пропонують певну форму стандартного інструменту для логіки «спочатку **list**, потім **watch**». (У клієнтській бібліотеці Go це називається `Reflector` і знаходиться в пакеті `k8s.io/client-go/tools/cache`.)

### Закладки спостереження {#watch-bookmarks}

Щоб зменшити вплив короткого вікна історії, API Kubernetes надає подію спостереження під назвою `BOOKMARK` (закладка). Це особливий вид події, що позначає, що всі зміни до вказаної клієнтом `resourceVersion` вже були надіслані. Документ, що представляє подію `BOOKMARK`, має тип, який запитується запитом, але містить лише поле `.metadata.resourceVersion`. Наприклад:

```http
GET /api/v1/namespaces/test/pods?watch=1&resourceVersion=10245&allowWatchBookmarks=true
---
200 OK
Transfer-Encoding: chunked
Content-Type: application/json

{
  "type": "ADDED",
  "object": {"kind": "Pod", "apiVersion": "v1", "metadata": {"resourceVersion": "10596", ...}, ...}
}
...
{
  "type": "BOOKMARK",
  "object": {"kind": "Pod", "apiVersion": "v1", "metadata": {"resourceVersion": "12746"} }
}
```

Як клієнт, ви можете запитувати події `BOOKMARK`, встановлюючи параметр запиту `allowWatchBookmarks=true` у запиті **watch**, але не слід припускати, що закладки повертатимуться з певним інтервалом, і клієнти не можуть очікувати, що API-сервер надішле будь-яку подію `BOOKMARK`, навіть якщо її було запитано.

## Потокові списки {#streaming-lists}

{{< feature-state feature_gate_name="WatchList" >}}

У великих кластерах отримання колекції деяких типів ресурсів може призвести до значного збільшення використання ресурсів (переважно RAM) панелі управління. Щоб зменшити вплив і спростити використання шаблону **list** + **watch**, Kubernetes дає змогу запитувати початковий стан (який раніше запитувався за допомогою запиту **list**) як частину запиту **watch**. У Kubernetes v1.38 ця функціональна можливість має стабільний статус.

На боці клієнта початковий стан можна запросити, вказавши `sendInitialEvents=true` як параметр рядка запиту в запиті **watch**. Якщо його встановлено, API-сервер починає потік спостереження із синтетичних початкових подій (типу `ADDED`) для побудови всього стану всіх наявних обʼєктів, після чого йде [подія `BOOKMARK`](/docs/reference/using-api/api-concepts/#watch-bookmarks) (якщо її запитано через параметр `allowWatchBookmarks=true`). Подія закладки містить версію ресурсу, до якої виконано синхронізацію. Після надсилання події закладки API-сервер продовжує роботу як для будь-якого іншого запиту **watch**.

Коли ви встановлюєте `sendInitialEvents=true` у рядку запиту, Kubernetes також вимагає, щоб ви встановили для `resourceVersionMatch` значення `NotOlderThan`. Якщо ви вказали `resourceVersion` у рядку запиту без значення або не вказали його взагалі, це інтерпретується як запит на _узгоджене читання_ (_consistent read_); подія закладки надсилається, коли стан синхронізовано щонайменше до моменту узгодженого читання з часу, коли запит почав оброблятися. Якщо ви вказуєте `resourceVersion` (у рядку запиту), подія закладки надсилається, коли стан синхронізовано щонайменше до вказаної версії ресурсу.

### Приклад {#example-streaming-lists}

Приклад: ви хочете спостерігати за колекцією Podʼів. Для цієї колекції поточна версія ресурсу становить 10245, і є два Podʼи: `foo` та `bar`. Надсилання наступного запиту (який явно запитує _узгоджене читання_, встановлюючи порожню версію ресурсу за допомогою `resourceVersion=`) може призвести до такої послідовності подій:

```http
GET /api/v1/namespaces/test/pods?watch=1&sendInitialEvents=true&allowWatchBookmarks=true&resourceVersion=&resourceVersionMatch=NotOlderThan
---
200 OK
Transfer-Encoding: chunked
Content-Type: application/json

{
  "type": "ADDED",
  "object": {"kind": "Pod", "apiVersion": "v1", "metadata": {"resourceVersion": "8467", "name": "foo"}, ...}
}
{
  "type": "ADDED",
  "object": {"kind": "Pod", "apiVersion": "v1", "metadata": {"resourceVersion": "5726", "name": "bar"}, ...}
}
{
  "type": "BOOKMARK",
  "object": {"kind": "Pod", "apiVersion": "v1", "metadata": {"resourceVersion": "10245"} }
}
...
<followed by regular watch stream starting from resourceVersion="10245">
```

## Фрагментовані list і watch {#sharded-list-and-watch}

{{< feature-state feature_gate_name="ShardedListAndWatch" >}}

У великих кластерах контролери, які спостерігають за типами ресурсів з високою кардинальністю (наприклад, Pod або Endpoints), можуть споживати значну частину пропускної здатності мережі та CPU, отримуючи та десеріалізуючи повний потік подій, навіть якщо їм потрібна лише підмножина обʼєктів. Фрагментовані **list** і **watch** дозволяють горизонтально масштабованим контролерам розподіляти навантаження так, щоб кожна репліка отримувала лише ті події, за які вона відповідає.

Kubernetes {{< skew currentVersion >}} впроваджує бета-функціональну можливість, яка дозволяє клієнтам запитувати з API-сервера **відфільтрований фрагмент** обʼєктів, використовуючи розбиття на основі хешування полів метаданих. Щоб використовувати цю функцію, увімкніть на API-сервері функціональну можливість [`ShardedListAndWatch`](/docs/reference/command-line-tools-reference/feature-gates/#ShardedListAndWatch). Коли її увімкнено, API-сервер фільтрує як відповіді на list, так і потоки подій watch на боці сервера, доставляючи лише ті обʼєкти та події, хешоване значення метаданих яких потрапляє в запитаний діапазон.

### Поле shardSelector {#the-shardselector-field}

Поле `ShardSelector` у [`ListOptions`](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#listoptions-v1-meta) приймає вираз на основі CEL з використанням функції `shardRange()`:

```
shardRange(<field-path>, '<hex-start>', '<hex-end>')
```

Де:

- **`<field-path>`** — це поле метаданих, яке потрібно хешувати, у синтаксисі в стилі CEL з коренем в обʼєкті.
  Наразі підтримуються такі шляхи:
  - `object.metadata.uid`
  - `object.metadata.namespace`
- **`<hex-start>`** — включна нижня межа діапазону хешу у вигляді 16-значного шістнадцяткового рядка в нижньому регістрі з префіксом `0x`
  (наприклад, `'0x0000000000000000'`).
- **`<hex-end>`** — виключна верхня межа у вигляді шістнадцяткового рядка з префіксом `0x`. Максимальне
  значення — `'0x10000000000000000'` (2^64).

API-сервер обчислює детермінований 64-бітний хеш [FNV-1a](https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function) вказаного значення поля і повертає лише ті обʼєкти, хеш яких потрапляє в діапазон `[start, end)`. Функція хешування дає однаковий результат для одного й того самого вхідного значення на всіх екземплярах API-сервера, тому фрагментовані запити безпечно використовувати з кількома репліками API-сервера.

Ви можете комбінувати кілька діапазонів за допомогою `||` (логічне АБО), щоб охопити несуміжні частини простору хешів. Усі діапазони в одному виразі повинні використовувати той самий шлях до поля.

### Використання фрагментованих list і watch у контролерах {#sharded-list-and-watch-controllers}

Контролери зазвичай використовують [інформери](/docs/reference/using-api/api-concepts/#efficient-detection-of-changes) для отримання списку ресурсів і спостереження за ними. Щоб розподілити навантаження між репліками, кожна репліка вставляє поле `ShardSelector` у `ListOptions`, які використовуються її інформерами.

Стандартний спосіб зробити це — використовувати `sharding.NewShardRangeSelector` і `WithShardSelector` під час створення спільної фабрики інформерів:

```go
import (
    "k8s.io/apimachinery/pkg/sharding"
    "k8s.io/client-go/informers"
)

// shardIndex у [0, totalShards) визначається ідентичністю репліки
// (наприклад, порядковим номером StatefulSet або призначенням на основі lease).
// Кожна репліка отримує діапазон простору хешів, який не перетинається з іншими.
selector, err := sharding.NewShardRangeSelector("object.metadata.uid", shardIndex, totalShards)
if err != nil {
    // обробити помилку
}

factory := informers.NewSharedInformerFactoryWithOptions(client, resyncPeriod,
    informers.WithShardSelector(selector),
)
```

З цією конфігурацією кожен інформер, створений фабрикою, отримує список і спостерігає лише за тими обʼєктами, хешований UID яких потрапляє в призначений діапазон. Кожна репліка отримує неперетинну підмножину повної колекції, що зменшує мережевий трафік і використання памʼяті на кожну репліку.

Для розгортання з 2 репліками селектори будуть такими:

```go
// Репліка 0: нижня половина простору хешів
"shardRange(object.metadata.uid, '0x0000000000000000', '0x8000000000000000')"

// Репліка 1: верхня половина простору хешів
"shardRange(object.metadata.uid, '0x8000000000000000', '0x10000000000000000')"
```

Одна репліка також може обробляти несуміжні діапазони, використовуючи `||`:

```go
"shardRange(object.metadata.uid, '0x0000000000000000', '0x4000000000000000') || " +
    "shardRange(object.metadata.uid, '0x8000000000000000', '0xc000000000000000')"
```

### Інформація про фрагменти у відповідях {#shard-information-in-responses}

Коли API-сервер враховує `ShardSelector`, відповідь на list містить поле `shardInfo` у `metadata` списку. Воно повертає селектор, щоб клієнти могли перевірити, який фрагмент вони отримали. Для потоків watch селектор фрагментів застосовується так само: API-сервер надсилає події лише для обʼєктів, хеш яких потрапляє в запитаний діапазон.

```json
{
  "kind": "PodList",
  "apiVersion": "v1",
  "metadata": {
    "resourceVersion": "10245",
    "shardInfo": {
      "selector": "shardRange(object.metadata.uid, '0x0000000000000000', '0x8000000000000000')"
    }
  },
  "items": [...]
}
```

{{< note >}}
Відповідь на list, що містить `shardInfo`, представляє відфільтровану підмножину повної колекції. Клієнти не повинні розглядати фрагментовані відповіді на list як повне представлення типу ресурсу.
{{< /note >}}

### Виявлення підтримки сервером {#detecting-server-support}

Якщо API-сервер не підтримує фрагментовані list і watch (через те, що функціональну можливість не увімкнено, або сервер має старішу версію), поле `ShardSelector` ігнорується, і сервер повертає повний, нефільтрований набір результатів. Клієнти можуть виявити це, перевіривши наявність `shardInfo` у метаданих відповіді на list. Якщо `shardInfo` відсутнє, сервер не врахував селектор фрагментів, і клієнт отримав повну, нефільтровану колекцію. У цьому випадку клієнт повинен бути готовий обробляти повний набір результатів, наприклад, застосовуючи фільтрацію на боці клієнта, щоб відкинути обʼєкти поза призначеним йому діапазоном. Інформери, налаштовані за допомогою `WithShardSelector`, застосовують цю фільтрацію на боці клієнта автоматично.

## Стиснення відповідей {#response-compression}

{{< feature-state feature_gate_name="APIResponseCompression" >}}

`APIResponseCompression` — це опція, яка дозволяє API-серверу стискати відповіді на запити **get** та **list**, зменшуючи використання пропускної здатності мережі та покращуючи продуктивність великих кластерів. Її типово увімкнено з Kubernetes 1.16, і її можна вимкнути, додавши `APIResponseCompression=false` у прапорець `--feature-gates` на API-сервері.

Стиснення відповідей API може значно зменшити розмір відповіді, особливо для великих ресурсів або [колекцій](/docs/reference/using-api/api-concepts/#collections). Наприклад, запит **list** для Podʼів може повернути сотні кілобайт або навіть мегабайти даних, залежно від кількості Podʼів та їхніх атрибутів. Стиснення відповіді дозволяє заощадити пропускну здатність мережі та зменшити затримку.

Щоб перевірити, чи працює `APIResponseCompression`, ви можете надіслати запит **get** або **list** до API-сервера із заголовком `Accept-Encoding` і перевірити розмір відповіді та заголовки. Наприклад:

```http
GET /api/v1/pods
Accept-Encoding: gzip
---
200 OK
Content-Type: application/json
content-encoding: gzip
...
```

Заголовок `content-encoding` вказує, що відповідь стиснута за допомогою `gzip`.

## Отримання великих наборів результатів частинами {#retrieving-large-results-sets-in-chunks}

{{< feature-state feature_gate_name="APIListChunking" >}}

У великих кластерах отримання колекції деяких типів ресурсів може призвести до дуже великих відповідей, що може вплинути на сервер і клієнта. Наприклад, у кластері можуть бути десятки тисяч Podʼів, кожен з яких відповідає приблизно 2 КіБ закодованого JSON. Отримання всіх Podʼів в усіх просторах імен може призвести до дуже великої відповіді (10-20 МБ) і спожити багато ресурсів сервера.

API-сервер Kubernetes підтримує можливість розбиття одного великого запиту колекції на багато менших частин, зберігаючи при цьому узгодженість загального запиту. Кожна частина може бути повернута послідовно, що зменшує загальний розмір запиту і дозволяє клієнтам, орієнтованим на користувачів, показувати результати поступово для покращення швидкості реагування.

Ви можете запросити, щоб API-сервер обробляв **list**, надаючи одну колекцію сторінками (які Kubernetes називає _chunks_ — частинами). Щоб отримати одну колекцію частинами, у запитах до колекцій підтримуються два параметри запиту `limit` та `continue`, а поле відповіді `continue` повертається з усіх операцій **list** у полі `metadata` колекції. Клієнт повинен вказати максимальну кількість результатів, яку він бажає отримати в кожній частині, за допомогою `limit`, і сервер поверне в результаті не більше `limit` ресурсів та включить значення `continue`, якщо в колекції є ще ресурси.

Як клієнт API, ви можете передати це значення `continue` API-серверу в наступному запиті, щоб вказати серверу повернути наступну сторінку (_частину_) результатів. Продовжуючи доти, доки сервер не поверне порожнє значення `continue`, ви можете отримати всю колекцію.

Як і у випадку з операцією **watch**, термін дії токена `continue` спливає через короткий проміжок часу (типово 5 хвилин), і повертається `410 Gone`, якщо більше результатів не може бути повернуто. У цьому випадку клієнту потрібно буде почати спочатку або пропустити параметр `limit`.

Наприклад, якщо в кластері є 1253 Podʼи і ви хочете отримувати частини по 500 Podʼів за раз, запитуйте ці частини таким чином:

1. Отримати список усіх Podʼів у кластері, отримуючи до 500 Podʼів за раз.

   ```http
   GET /api/v1/pods?limit=500
   ---
   200 OK
   Content-Type: application/json

   {
     "kind": "PodList",
     "apiVersion": "v1",
     "metadata": {
       "resourceVersion":"10245",
       "continue": "ENCODED_CONTINUE_TOKEN",
       "remainingItemCount": 753,
       ...
     },
     "items": [...] // повертає Podʼи 1-500
   }
   ```

1. Продовжити попередній виклик, отримуючи наступний набір з 500 Podʼів.

   ```http
   GET /api/v1/pods?limit=500&continue=ENCODED_CONTINUE_TOKEN
   ---
   200 OK
   Content-Type: application/json

   {
     "kind": "PodList",
     "apiVersion": "v1",
     "metadata": {
       "resourceVersion":"10245",
       "continue": "ENCODED_CONTINUE_TOKEN_2",
       "remainingItemCount": 253,
       ...
     },
     "items": [...] // повертає Podʼи 501-1000
   }
   ```

1. Продовжити попередній виклик, отримуючи останні 253 Podʼи.

   ```http
   GET /api/v1/pods?limit=500&continue=ENCODED_CONTINUE_TOKEN_2
   ---
   200 OK
   Content-Type: application/json

   {
     "kind": "PodList",
     "apiVersion": "v1",
     "metadata": {
       "resourceVersion":"10245",
       "continue": "", // токен continue порожній, тому що ми досягли кінця списку
       ...
     },
     "items": [...] // повертає Podʼи 1001-1253
   }
   ```

Зверніть увагу, що `resourceVersion` колекції залишається незмінним у кожному запиті, що вказує на те, що сервер показує вам узгоджений знімок Podʼів. Podʼи, що створюються, оновлюються або видаляються після версії `10245`, не будуть показані, якщо ви не зробите окремий запит **list** без токена `continue`. Це дозволяє вам розбивати великі запити на менші частини, а потім виконувати операцію **watch** для повного набору, не пропускаючи жодного оновлення.

`remainingItemCount` — це кількість наступних елементів у колекції, які не включені в цю відповідь. Якщо запит **list** містив {{< glossary_tooltip text="селектори" term_id="selector">}} міток або полів, тоді кількість решти елементів невідома, і API-сервер не включає поле `remainingItemCount` у свою відповідь. Якщо **list** завершено (або тому, що отримання частинами не використовується, або тому, що це остання частина), то елементів більше не залишилося, і API-сервер не включає поле `remainingItemCount` у свою відповідь. Призначення `remainingItemCount` — оцінка розміру колекції.

## Колекції {#collections}

У термінології Kubernetes відповідь, яку ви отримуєте від **list**, є _колекцією_. Однак Kubernetes визначає конкретні види (kind) для колекцій різних типів ресурсів. Колекції мають вид, названий за видом ресурсу, з доданим `List`.

Коли ви надсилаєте запит до API для певного типу, всі елементи, повернуті цим запитом, мають цей тип. Наприклад, коли ви виконуєте **list** для Services, відповідь-колекція має `kind`, встановлений у [`ServiceList`](/docs/reference/kubernetes-api/service-resources/service-v1/#ServiceList); кожен елемент у цій колекції представляє один Service. Наприклад:

```http
GET /api/v1/services
```

```yaml
{
  "kind": "ServiceList",
  "apiVersion": "v1",
  "metadata": {
    "resourceVersion": "2947301"
  },
  "items": [
    {
      "metadata": {
        "name": "kubernetes",
        "namespace": "default",
...
      "metadata": {
        "name": "kube-dns",
        "namespace": "kube-system",
...
```

В API Kubernetes визначено десятки типів колекцій (таких як `PodList`, `ServiceList` та `NodeList`). Більше інформації про кожен тип колекції можна отримати з документації [API Kubernetes](/docs/reference/kubernetes-api/).

Деякі інструменти, такі як `kubectl`, представляють механізм колекцій Kubernetes трохи інакше, ніж сам API Kubernetes. Оскільки вивід `kubectl` може включати відповіді кількох операцій **list** на рівні API, `kubectl` представляє список елементів, використовуючи `kind: List`. Наприклад:

```shell
kubectl get services -A -o yaml
```
```yaml
apiVersion: v1
kind: List
metadata:
  resourceVersion: ""
  selfLink: ""
items:
- apiVersion: v1
  kind: Service
  metadata:
    creationTimestamp: "2021-06-03T14:54:12Z"
    labels:
      component: apiserver
      provider: kubernetes
    name: kubernetes
    namespace: default
...
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      prometheus.io/port: "9153"
      prometheus.io/scrape: "true"
    creationTimestamp: "2021-06-03T14:54:14Z"
    labels:
      k8s-app: kube-dns
      kubernetes.io/cluster-service: "true"
      kubernetes.io/name: CoreDNS
    name: kube-dns
    namespace: kube-system
```

{{< note >}}
Памʼятайте, що API Kubernetes не має `kind` з назвою `List`.

`kind: List` — це внутрішня деталь реалізації на боці клієнта для обробки колекцій, які можуть містити обʼєкти різних видів. Уникайте залежності від `kind: List` в автоматизації або іншому коді.
{{< /note >}}

## Отримання ресурсів у вигляді таблиць {#table-fetches}

Коли ви запускаєте `kubectl get`, типовим форматом виводу є просте табличне представлення одного або кількох екземплярів певного типу ресурсу. У минулому клієнти повинні були відтворювати табличний і описовий вивід, реалізований у `kubectl`, щоб виконувати прості переліки обʼєктів. Серед обмежень цього підходу — нетривіальна логіка при роботі з певними обʼєктами. Крім того, типи, що надаються через агрегацію API або сторонні ресурси, невідомі під час компіляції. Це означає, що для типів, які не розпізнаються клієнтом, мали бути загальні реалізації.

Щоб уникнути можливих обмежень, описаних вище, клієнти можуть запитувати табличне представлення обʼєктів (Table), делегуючи серверу конкретні деталі виводу. API Kubernetes реалізує стандартне узгодження типів вмісту HTTP: передача заголовка `Accept`, що містить значення `application/json;as=Table;g=meta.k8s.io;v=v1`, з викликом `GET` попросить сервер повернути обʼєкти з типом вмісту Table.

Наприклад, отримати список усіх Podʼів у кластері у форматі Table.

```http
GET /api/v1/pods
Accept: application/json;as=Table;g=meta.k8s.io;v=v1
---
200 OK
Content-Type: application/json

{
    "kind": "Table",
    "apiVersion": "meta.k8s.io/v1",
    ...
    "columnDefinitions": [
        ...
    ]
}
```

Для типів ресурсів API, які не мають власного визначення Table, відомого панелі управління, API-сервер повертає типову відповідь Table, яка складається з полів `name` та `creationTimestamp` ресурсу.

```http
GET /apis/crd.example.com/v1alpha1/namespaces/default/resources
---
200 OK
Content-Type: application/json
...

{
    "kind": "Table",
    "apiVersion": "meta.k8s.io/v1",
    ...
    "columnDefinitions": [
        {
            "name": "Name",
            "type": "string",
            ...
        },
        {
            "name": "Created At",
            "type": "date",
            ...
        }
    ]
}
```

Не всі типи ресурсів API підтримують відповідь Table; наприклад, {{< glossary_tooltip term_id="CustomResourceDefinition" text="CustomResourceDefinitions" >}} можуть не визначати відповідність полів таблиці, а APIService, що [розширює основний API Kubernetes](/docs/concepts/extend-kubernetes/api-extension/apiserver-aggregation/), може взагалі не надавати відповіді Table. Якщо ви створюєте клієнта, що використовує інформацію Table і повинен працювати з усіма типами ресурсів, включно з розширеннями, вам слід робити запити, які вказують кілька типів вмісту в заголовку `Accept`. Наприклад:

```
Accept: application/json;as=Table;g=meta.k8s.io;v=v1, application/json
```

Якщо клієнт вказує, що приймає тільки `...;as=Table;g=meta.k8s.io;v=v1`, сервери, які не підтримують табличні відповіді, повернуть код помилки 406.

Якщо в цьому випадку бажано повернутися до повних обʼєктів, клієнти можуть додати `,application/json` (або будь-яке інше підтримуване кодування) до свого заголовка Accept і обробляти у відповіді як таблиці, так і повні обʼєкти:

```http
Accept: application/json;as=Table;g=meta.k8s.io;v=v1,application/json`
```

Для отримання додаткової інформації про узгодження типу вмісту див. [MDN Content Negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation).

## Отримання лише метаданих {#metadata-only-fetches}

Щоб отримати часткові метадані обʼєкта, ви можете запросити відповіді лише з метаданими в заголовку `Accept`. API Kubernetes реалізує варіант узгодження типу вмісту HTTP. Як клієнт, ви можете надати заголовок `Accept` з бажаним медіатипом, а також параметрами, які вказують, що ви хочете отримати лише метадані. Наприклад: `Accept: application/json;as=PartialObjectMetadata;g=meta.k8s.io;v=v1` для JSON для конкретного обʼєкта та `Accept: application/json;as=PartialObjectMetadataList;g=meta.k8s.io;v=v1` для списку.

{{< note >}}
`as=PartialObjectMetadata` слід використовувати в запитах до конкретних ресурсів, а `as=PartialObjectMetadataList` — для запитів **list**.
{{< /note >}}

Наприклад, щоб отримати список усіх Podʼів у кластері, в усіх просторах імен, але повернути лише метадані для кожного Podʼа:

```http
GET /api/v1/pods
Accept: application/json;as=PartialObjectMetadataList;g=meta.k8s.io;v=v1
---
200 OK
Content-Type: application/json

{
    "kind": "PartialObjectMetadataList",
    "apiVersion": "meta.k8s.io/v1",
    "metadata": {
        "resourceVersion": "...",
    },
    "items": [
        {
            "apiVersion": "meta.k8s.io/v1",
            "kind": "PartialObjectMetadata",
            "metadata": {
                "name": "pod-1",
                ...
            }
        },
        {
            "apiVersion": "meta.k8s.io/v1",
            "kind": "PartialObjectMetadata",
            "metadata": {
                "name": "pod-2",
                ...
            }
        }
    ]
}
```

На запит колекції API-сервер повертає PartialObjectMetadataList. На запит окремого обʼєкта API-сервер повертає представлення PartialObjectMetadata цього обʼєкта. В обох випадках повернуті обʼєкти містять лише поле `metadata`. Поля `spec` та `status` пропускаються.

Ця функція корисна для клієнтів, яким потрібно лише перевірити наявність обʼєкта або лише прочитати його метадані. Вона може значно зменшити розмір відповіді від API-сервера.

Ви можете запросити отримання лише метаданих для всіх доступних медіатипів (JSON, YAML, CBOR і Kubernetes Protobuf). Для Protobuf заголовок `Accept` буде таким:
`application/vnd.kubernetes.protobuf;as=PartialObjectMetadata;g=meta.k8s.io;v=v1`.

API-сервер Kubernetes підтримує часткове отримання майже для всіх своїх вбудованих API. Однак ви можете використовувати Kubernetes для доступу до інших API-серверів через {{< glossary_tooltip text="рівень агрегації" term_id="aggregation-layer" >}}, і ці API можуть не підтримувати часткове отримання.

Якщо клієнт використовує заголовок `Accept`, щоб запросити **лише** відповідь `...;as=PartialObjectMetadata;g=meta.k8s.io;v=v1`, і звертається до API, який не підтримує часткові відповіді, Kubernetes відповідає помилкою HTTP 406.

Якщо в цьому випадку бажано повернутися до повних обʼєктів, клієнти можуть додати `,application/json` (або будь-яке інше підтримуване кодування) до свого заголовка Accept і обробляти у відповіді або PartialObjectMetadata, або повні обʼєкти. Варто вказати, що перевага надається частковій відповіді, використовуючи параметр `q` (_quality_ — якість). Наприклад:

```http
Accept: application/json;as=PartialObjectMetadata;g=meta.k8s.io;v=v1, application/json;q=0.9
```

Для отримання додаткової інформації про узгодження типу вмісту див. [MDN Content Negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation).

## Видалення ресурсів {#resource-deletion}

Коли ви виконуєте **delete** для ресурсу, цей процес проходить у два етапи.

1. _завершення_ (finalization)
1. вилучення (removal)

```yaml
{
  "kind": "ConfigMap",
  "apiVersion": "v1",
  "metadata": {
    "finalizers": ["url.io/neat-finalization", "other-url.io/my-finalizer"],
    "deletionTimestamp": nil,
  }
}
```

Коли клієнт вперше надсилає **delete**, щоб запросити вилучення ресурсу, `.metadata.deletionTimestamp` встановлюється на поточний час. Після встановлення `.metadata.deletionTimestamp` зовнішні контролери, які працюють із завершувачами (finalizers), можуть почати виконувати свою роботу з очищення в будь-який час, у будь-якому порядку.

Порядок між завершувачами **не** встановлюється примусово, оскільки це створило б значний ризик застрягання `.metadata.finalizers`.

Поле `.metadata.finalizers` є спільним: будь-який учасник із відповідним дозволом може змінювати його порядок.
Якби список завершувачів оброблявся по порядку, це могло б призвести до ситуації, коли компонент, відповідальний за перший завершувач у списку, чекає на якийсь сигнал (значення поля, зовнішню систему або інше), що створюється компонентом, відповідальним за завершувач, розташований далі у списку, що призводить до взаємного блокування.

Без примусового впорядкування завершувачі можуть вільно впорядковуватися між собою і не є вразливими до змін порядку у списку.

Після вилучення останнього завершувача ресурс фактично видаляється з etcd.

### Примусове видалення {#force-deletion}

{{< feature-state feature_gate_name="AllowUnsafeMalformedObjectDeletion" >}}

{{< caution >}}
Це може порушити роботу робочого навантаження, повʼязаного з ресурсом, який видаляється примусово, якщо воно покладається на звичайний процес видалення, тому можливі наслідки, що порушують роботу кластера.
{{< /caution >}}

Увімкнувши опцію видалення `ignoreStoreReadErrorWithClusterBreakingPotential`, користувач може виконати небезпечну операцію примусового **delete** для ресурсу, який неможливо розшифрувати або який пошкоджено. Ця опція доступна, коли увімкнено функціональну можливість [`AllowUnsafeMalformedObjectDeletion`](/docs/reference/command-line-tools-reference/feature-gates/#AllowUnsafeMalformedObjectDeletion), що є типовим, починаючи з Kubernetes v1.37. Оператор кластера може вимкнути цю поведінку, встановивши параметр командного рядка `--feature-gates=AllowUnsafeMalformedObjectDeletion=false`.

{{< note >}}
Користувач, який виконує операцію примусового **delete**, повинен мати привілеї на виконання обох дієслів **delete** і **unsafe-delete-ignore-read-errors** для цього ресурсу.
{{< /note >}}

Ресурс вважається пошкодженим, якщо його неможливо успішно отримати зі сховища через:

- помилку перетворення (наприклад, помилку розшифрування), або
- невдале декодування обʼєкта.

API-сервер спочатку намагається виконати звичайне видалення, і якщо воно завершується помилкою _пошкодженого ресурсу_ (corrupt resource), він запускає примусове видалення. Операція примусового **delete** є небезпечною, оскільки вона ігнорує обмеження завершувачів і пропускає перевірку передумов.

Типове значення для цієї опції — `false`, що забезпечує зворотну сумісність. Для запиту **delete** з параметром `ignoreStoreReadErrorWithClusterBreakingPotential`, встановленим у `true`, поля `dryRun`, `gracePeriodSeconds`, `orphanDependents`, `preconditions` і `propagationPolicy` слід залишити не встановленими.

{{< note >}}
Якщо користувач надсилає запит **delete** з `ignoreStoreReadErrorWithClusterBreakingPotential`, встановленим у `true`, для ресурсу, який в іншому разі можна прочитати, API-сервер перериває запит з помилкою.
{{< /note >}}

## API для одного ресурсу {#single-resource-api}

Дієслова API Kubernetes **get**, **create**, **update**, **patch**, **delete** та **proxy** підтримують лише окремі ресурси. Ці дієслова з підтримкою окремих ресурсів не підтримують надсилання кількох ресурсів разом в упорядкованому або неупорядкованому списку чи транзакції.

Коли клієнти (включно з kubectl) виконують дії з набором ресурсів, клієнт робить серію API-запитів до окремих ресурсів, а потім, за потреби, агрегує відповіді.

На відміну від цього, дієслова API Kubernetes **list** і **watch** дозволяють отримувати кілька ресурсів, а **deletecollection** дозволяє видаляти кілька ресурсів.

## Валідація полів {#field-validation}

Kubernetes завжди перевіряє тип полів. Наприклад, якщо поле в API визначене як число, ви не можете встановити для нього текстове значення. Якщо поле визначене як масив рядків, ви можете надати лише масив. Деякі поля можна пропустити, інші поля є обовʼязковими. Пропуск обовʼязкового поля в запиті API є помилкою.

Якщо ви зробите запит з додатковим полем, яке не розпізнається панеллю управління кластера, тоді поведінка API-сервера складніша.

Типово API-сервер відкидає поля, які він не розпізнає, з отриманих вхідних даних (наприклад, з тіла JSON запиту `PUT`).

Є дві ситуації, коли API-сервер відкидає поля, які ви надали в HTTP-запиті.

Ці ситуації такі:

1. Поле не розпізнається, оскільки воно не входить до схеми OpenAPI ресурсу. (Винятком є {{< glossary_tooltip term_id="CustomResourceDefinition" text="CRD" >}},
   які явно обирають не обрізати невідомі поля через `x-kubernetes-preserve-unknown-fields`).
1. Поле дублюється в обʼєкті.

### Валідація нерозпізнаних або дубльованих полів {#setting-the-field-validation-level}

{{< feature-state feature_gate_name="ServerSideFieldValidation" >}}

Починаючи з версії 1.25, нерозпізнані або дубльовані поля в обʼєкті виявляються через валідацію на сервері, коли ви використовуєте HTTP-дієслова, які можуть надсилати дані (`POST`, `PUT` та `PATCH`). Можливі рівні валідації: `Ignore`, `Warn` (типово) та `Strict`.

`Ignore`
: API-сервер успішно обробляє запит так, ніби помилкові поля не були встановлені, відкидаючи всі невідомі та дубльовані поля і жодним чином не повідомляючи про це.

`Warn`
: (Типово) API-сервер успішно обробляє запит і надсилає клієнту попередження. Попередження надсилається за допомогою заголовка відповіді `Warning:`, додаючи один елемент попередження для кожного невідомого або дубльованого поля. Для отримання додаткової інформації про попередження та API Kubernetes дивіться статтю блогу [Warning: Helpful Warnings Ahead](/blog/2020/09/03/warnings/).

`Strict`
: API-сервер відхиляє запит з помилкою 400 Bad Request, коли виявляє будь-які невідомі або дубльовані поля. Повідомлення відповіді від API-сервера вказує всі невідомі або дубльовані поля, які виявив API-сервер.

Рівень валідації полів встановлюється параметром запиту `fieldValidation`.

{{< note >}}
Якщо ви надсилаєте запит, у якому вказано нерозпізнане поле і який також є недійсним з іншої причини (наприклад, запит надає рядкове значення там, де API очікує ціле число для відомого поля), тоді API-сервер відповідає помилкою 400 Bad Request, але не надає жодної інформації про невідомі або дубльовані поля (лише про ту фатальну помилку, яку він виявив першою).

У цьому випадку ви завжди отримаєте відповідь з помилкою, незалежно від того, який рівень валідації полів ви запросили.
{{< /note >}}

Інструменти, які надсилають запити на сервер (такі як `kubectl`), можуть встановлювати власні типові значення, які відрізняються від рівня валідації `Warn`, що типово використовується API-сервером.

Інструмент `kubectl` використовує прапорець `--validate` для встановлення рівня валідації полів. Він приймає значення `ignore`, `warn` та `strict`, а також значення `true` (еквівалентно `strict`) і `false` (еквівалентно `ignore`). Типове налаштування валідації для kubectl — `--validate=true`, що означає сувору валідацію полів на боці сервера.

Коли kubectl не може підключитися до API-сервера з валідацією полів (API-сервери до Kubernetes 1.27), він повертається до використання валідації на боці клієнта. Валідацію на боці клієнта буде повністю вилучено в майбутній версії kubectl.

{{< note >}}

До Kubernetes 1.25 `kubectl --validate` використовувався як булевий прапорець для увімкнення або вимкнення валідації на боці клієнта.

{{< /note >}}

Починаючи з v1.33, Kubernetes (включно з v{{< skew currentVersion>}}) пропонує спосіб визначення валідації полів за допомогою _декларативних теґів_. Це корисно для тих, хто бере участь у розробці самого Kubernetes, а також актуально, якщо ви пишете власний API з використанням бібліотек Kubernetes. Щоб дізнатися більше, див. [Декларативна валідація API](/docs/reference/using-api/declarative-validation/).

## Пробний запуск (dry-run) {#dry-run}

{{< feature-state feature_gate_name="DryRun" >}}

Коли ви використовуєте HTTP-дієслова, які можуть змінювати ресурси (`POST`, `PUT`, `PATCH` і `DELETE`), ви можете надіслати свій запит у режимі _пробного запуску_ (_dry run_). Режим пробного запуску допомагає оцінити запит на типових етапах обробки запиту (ланцюжок допуску, валідація, конфлікти злиття) аж до збереження обʼєктів у сховищі. Тіло відповіді на запит максимально наближене до відповіді на звичайний запит (без пробного запуску). Kubernetes гарантує, що запити пробного запуску не будуть збережені в сховищі і не матимуть жодних інших побічних ефектів.

### Виконання запиту пробного запуску {#make-a-dry-run-request}

Пробний запуск активується встановленням параметра запиту `dryRun`. Цей параметр є рядком, працює як перелік (enum), і єдині прийнятні значення:

[значення не встановлено]
: Дозволити побічні ефекти. Ви запитуєте це за допомогою рядка запиту на кшталт `?dryRun` або `?dryRun&pretty=true`. Відповіддю є остаточний обʼєкт, який було б збережено, або помилка, якщо запит не може бути виконаний.

`All`
: Кожен етап виконується як зазвичай, за винятком кінцевого етапу збереження, де побічним ефектам запобігають.

Коли ви встановлюєте `?dryRun=All`, усі відповідні {{< glossary_tooltip text="контролери допуску" term_id="admission-controller" >}} виконуються, контролери допуску з валідацією перевіряють запит після мутації, для `PATCH` виконується злиття, полям встановлюються типові значення, і проводиться валідація схеми. Зміни не зберігаються в базовому сховищі, але остаточний обʼєкт, який було б збережено, все одно повертається користувачеві разом зі звичайним кодом статусу.

Якщо звичайна версія запиту (без пробного запуску) викликала б контролер допуску, який має побічні ефекти, запит буде відхилено, щоб не ризикувати небажаними побічними ефектами. Усі вбудовані втулки контролю допуску підтримують пробний запуск. Крім того, вебхуки допуску можуть оголосити у своєму [обʼєкті конфігурації](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#validatingwebhook-v1-admissionregistration-k8s-io), що вони не мають побічних ефектів, встановивши поле `sideEffects` у `None`.

{{< note >}}
Якщо вебхук дійсно має побічні ефекти, то поле `sideEffects` слід встановити у "NoneOnDryRun". Ця зміна доречна за умови, що вебхук також модифіковано, щоб він розумів поле `DryRun` в AdmissionReview і запобігав побічним ефектам для будь-якого запиту, позначеного як пробний запуск.
{{< /note >}}

Ось приклад запиту пробного запуску, який використовує `?dryRun=All`:

```http
POST /api/v1/namespaces/test/pods?dryRun=All
Content-Type: application/json
Accept: application/json
```

Відповідь виглядатиме так само, як для звичайного запиту (без пробного запуску), але значення деяких згенерованих полів можуть відрізнятися.

### Згенеровані значення {#generated-values}

Деякі значення обʼєкта зазвичай генеруються перед його збереженням. Важливо не покладатися на значення цих полів, встановлені запитом пробного запуску, оскільки ці значення в режимі пробного запуску, ймовірно, відрізнятимуться від значень під час виконання реального запиту. Деякі з цих полів:

* `name`: якщо встановлено `generateName`, `name` матиме унікальне випадкове імʼя
* `creationTimestamp` / `deletionTimestamp`: фіксує час створення/видалення
* `UID`: [унікально ідентифікує](/docs/concepts/overview/working-with-objects/names/#uids)
  обʼєкт і генерується випадково (недетерміновано)
* `resourceVersion`: відстежує збережену версію обʼєкта
* Будь-яке поле, встановлене мутувальним контролером допуску
* Для ресурсу `Service`: порти або IP-адреси, які kube-apiserver призначає обʼєктам Service

### Авторизація пробного запуску {#dry-run-authorization}

Авторизація для запитів пробного запуску та звичайних запитів ідентична. Отже, щоб виконати запит пробного запуску, ви повинні мати дозвіл на виконання звичайного запиту.

Наприклад, щоб виконати пробний запуск **patch** для Deployment, ви повинні мати дозвіл на виконання цього **patch**. Ось приклад правила для Kubernetes {{< glossary_tooltip text="RBAC" term_id="rbac">}}, що дозволяє застосовувати patch до Deployment:

```yaml
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["patch"]
```

Дивіться [Огляд авторизації](/docs/reference/access-authn-authz/authorization/).

## Оновлення наявних ресурсів {#patch-and-apply}

Kubernetes надає декілька способів оновлення наявних обʼєктів. Ви можете прочитати розділ [вибір механізму оновлення](#update-mechanism-choose), щоб дізнатися, який підхід найкраще підходить для вашого випадку.

Ви можете перезаписати (**update**) наявний ресурс, наприклад ConfigMap, використовуючи HTTP PUT. Для запиту PUT відповідальність за вказання `resourceVersion` (взятого з обʼєкта, що оновлюється) лежить на клієнті. Kubernetes використовує інформацію `resourceVersion`, щоб API-сервер міг виявляти втрачені оновлення і відхиляти запити від клієнта, дані якого застаріли відносно кластера. Якщо ресурс змінився (`resourceVersion`, надана клієнтом, застаріла), API-сервер повертає відповідь з помилкою `409 Conflict`.

Замість надсилання запиту PUT клієнт може надіслати API-серверу інструкцію застосувати **patch** до наявного ресурсу. **patch** зазвичай доречний, якщо зміна, яку клієнт хоче внести, не залежить від наявних даних. Клієнтам, яким потрібне ефективне виявлення втрачених оновлень, слід розглянути можливість зробити свій запит умовним щодо наявного `resourceVersion` (як HTTP PUT, так і HTTP PATCH), а потім обробляти будь-які повторні спроби, які можуть знадобитися у разі конфлікту.

API Kubernetes підтримує чотири різні операції PATCH, які визначаються відповідним заголовком HTTP `Content-Type`:

`application/apply-patch+yaml`
: YAML для Server Side Apply (специфічне для Kubernetes розширення на основі YAML).
  Усі документи JSON є дійсним YAML, тому ви також можете надсилати JSON, використовуючи цей
  медіатип. Дивіться [серіалізацію Server Side Apply](/docs/reference/using-api/server-side-apply/#serialization)
  для отримання додаткової інформації.
  Для Kubernetes це операція **create**, якщо обʼєкт не існує,
  або операція **patch**, якщо обʼєкт вже існує.

`application/json-patch+json`
: JSON Patch, як визначено в [RFC6902](https://tools.ietf.org/html/rfc6902).
  JSON Patch — це послідовність операцій, які виконуються над ресурсом;
  наприклад, `{"op": "add", "path": "/a/b/c", "value": [ "foo", "bar" ]}`.
  Для Kubernetes це операція **patch**.

  **patch** з використанням `application/json-patch+json` може містити умови для
  перевірки узгодженості, що дозволяє операції завершитися невдачею, якщо ці умови
  не виконуються (наприклад, щоб уникнути втраченого оновлення).

`application/merge-patch+json`
: JSON Merge Patch, як визначено в [RFC7386](https://tools.ietf.org/html/rfc7386).
  JSON Merge Patch фактично є частковим представленням ресурсу.
  Надісланий JSON поєднується з поточним ресурсом для створення нового,
  після чого новий ресурс зберігається.
  Для Kubernetes це операція **patch**.

`application/strategic-merge-patch+json`
: Strategic Merge Patch (специфічне для Kubernetes розширення на основі JSON).
  Strategic Merge Patch — це власна реалізація JSON Merge Patch.
  Ви можете використовувати Strategic Merge Patch лише з вбудованими API або з агрегованими
  API-серверами, які мають спеціальну підтримку для нього. Ви не можете використовувати
  `application/strategic-merge-patch+json` з будь-яким API,
  визначеним за допомогою {{< glossary_tooltip term_id="CustomResourceDefinition" text="CustomResourceDefinition" >}}.

  {{< note >}}
  Механізм Kubernetes _server side apply_ замінив Strategic Merge
  Patch.
  {{< /note >}}

Функція [Server Side Apply](/docs/reference/using-api/server-side-apply/) Kubernetes дозволяє панелі управління відстежувати керовані поля для новостворених обʼєктів. Server Side Apply надає чіткий шаблон для управління конфліктами полів, пропонує операції **apply** та **update** на боці сервера і замінює функціональність `kubectl apply` на боці клієнта.

Для Server-Side Apply Kubernetes обробляє запит як **create**, якщо обʼєкт ще не існує, і як **patch** в іншому разі. Для інших запитів, які використовують PATCH на рівні HTTP, логічною операцією Kubernetes завжди є **patch**.

Дивіться [Server Side Apply](/docs/reference/using-api/server-side-apply/) для отримання додаткової інформації.

### Вибір механізму оновлення {#update-mechanism-choose}

#### HTTP PUT для заміни наявного ресурсу {#update-mechanism-update}

Операція **update** (HTTP `PUT`) проста в реалізації та гнучка, але має недоліки:

* Потрібно обробляти конфлікти, коли `resourceVersion` обʼєкта змінюється між моментом його читання вашим клієнтом і спробою записати його назад. Kubernetes завжди виявляє конфлікт, але вам як авторові клієнта потрібно реалізувати повторні спроби.
* Ви можете випадково відкинути поля, якщо декодуєте обʼєкт локально (наприклад, використовуючи client-go, ви можете отримати поля, які ваш клієнт не вміє обробляти, а потім відкинути їх під час оновлення).
* Якщо за обʼєкт відбувається велика конкуренція (навіть за поле або набір полів, які ви не намагаєтеся редагувати), у вас можуть виникнути проблеми з надсиланням оновлення. Проблема гостріша для великих обʼєктів та для обʼєктів з багатьма полями.

#### HTTP PATCH з використанням JSON Patch {#update-mechanism-json-patch}

Оновлення через **patch** корисне, оскільки:

* Оскільки ви надсилаєте лише різницю, вам потрібно надсилати менше даних у запиті `PATCH`.
* Ви можете робити зміни, які ґрунтуються на наявних значеннях, наприклад, копіювати значення певного поля в анотацію.
* На відміну від **update** (HTTP `PUT`), ваші зміни можуть відбутися відразу, навіть якщо часто змінюються неповʼязані поля: зазвичай вам не потрібно повторювати спроби.
  * Вам все ще може знадобитися вказати `resourceVersion` (щоб відповідати наявному обʼєкту), якщо ви хочете бути особливо обережними, щоб уникнути втрачених оновлень
  * Все ж є доброю практикою додати певну логіку повторних спроб на випадок помилок.
* Ви можете використовувати тестові умови, щоб ретельно сформулювати конкретні умови оновлення. Наприклад, ви можете збільшити лічильник без його читання, якщо наявне значення відповідає вашим очікуванням. Ви можете зробити це без ризику втратити оновлення, навіть якщо обʼєкт змінився іншим чином з моменту вашого останнього запису до нього. (Якщо тестова умова не виконається, ви можете повернутися до читання поточного значення, а потім записати змінене число).

Проте:

* Вам потрібно більше локальної (клієнтської) логіки для створення patch; дуже допомагає, якщо у вас є бібліотечна реалізація JSON Patch або навіть для створення JSON Patch спеціально для Kubernetes.
* Як автору клієнтського програмного забезпечення, вам потрібно бути обережним при створенні patch (тіла HTTP-запиту), щоб не відкинути поля (порядок операцій має значення).

#### HTTP PATCH з використанням Server-Side Apply {#update-mechanism-server-side-apply}

Server-Side Apply має деякі очевидні переваги:

* Один цикл запит-відповідь: рідко потрібно спочатку робити запит `GET`.
  * і ви все одно можете виявляти конфлікти для неочікуваних змін
  * у вас є можливість примусово перезаписати конфлікт, якщо це доречно
* Клієнтські реалізації легко створювати.
* Ви отримуєте атомарну операцію створення або оновлення без додаткових зусиль (аналогічно `UPSERT` у деяких діалектах SQL).

Проте:

* Server-Side Apply зовсім не працює для змін полів, які залежать від поточного значення обʼєкта.
* Ви можете застосовувати оновлення лише до обʼєктів. Деякі ресурси в HTTP API Kubernetes не є обʼєктами (вони не мають поля `.metadata`), а Server-Side Apply стосується лише обʼєктів Kubernetes.

## Версії ресурсів {#resource-versions}

Версії ресурсів — це рядки, які ідентифікують внутрішню версію обʼєкта на сервері. Клієнти можуть використовувати версії ресурсів, щоб визначати, коли обʼєкти змінилися, або щоб виражати вимоги до узгодженості даних під час отримання ресурсів, отримання їхнього списку та спостереження за ними. Версії ресурсів повинні передаватися назад на сервер без змін.

Рядки версій ресурсів можна впорядкувати як монотонно зростаючі цілі числа в межах одного типу ресурсів для всіх типів, що обслуговуються kube-apiserver. Сюди входять вбудовані типи API та типи, що базуються на визначеннях власних ресурсів. Обидві версії ресурсів повинні належати обʼєктам однієї групи API та одного типу ресурсів. Наприклад, можна порівняти версії ресурсів двох Deployment з групи API apps, але не можна порівняти версії ресурсів Pod і Deployment. За умови, що два обʼєкти отримано з одного типу ресурсів API, їх можна порівнювати, навіть якщо вони знаходяться в різних просторах імен.

Якщо ви використовуєте ресурси API, що обслуговуються API-сервером розширення, клієнт повинен перевірити, чи розбирається рядок версії ресурсу як десяткове число (докладніше про це в наступних кількох абзацах). Якщо будь-який із двох рядків версії ресурсу не розбирається як десяткове число, ці два рядки можна перевірити на рівність, але **не можна** покладатися на порівняння для впорядкування.

Починаючи з Kubernetes 1.35, можливість впорядкування версій ресурсів для всіх типів Kubernetes включено до вимог [Certified Kubernetes](https://www.cncf.io/training/certification/software-conformance/). Базові обʼєкти API та власні ресурси **повинні** впорядковуватися як монотонно зростаюче ціле число в будь-якій реалізації APIServer 1.35+, щоб пройти тести на відповідність.

Щоб порівняти два рядки версій ресурсів:

Переконайтеся, що вони відповідають таким вимогам:
* Обидві версії ресурсів повинні належати до одного типу ресурсів, як описано вище
* Обидві повинні починатися з цифри 1-9 і містити лише цифри 0-9
* Версії ресурсів порівнюються як десяткові цілі числа довільної розрядності

Щоб порівняти їх, не покладаючись на фіксовану розрядність, можна порівнювати їх як рядки. Не слід припускати, що розрядність має якесь фіксоване значення.

Натомість можна використовувати лексикографічне порівняння, як показано тут:
* Якщо вони мають різну довжину, більшою є довша (наприклад, "123" > "23")
* Якщо вони мають однакову довжину, більшою є лексикографічно більша (наприклад, "234" > "123")

Деякі приклади порівнянь версій ресурсів, які повинні працювати:
* "2345678901234567890123456789012345678901" > "345678901234567890123456789012345678901"
* "345678901234567890123456789012345678901" == "345678901234567890123456789012345678901"
* "345678901234567890123456789012345678900" < "345678901234567890123456789012345678901"

Для виконання цього порівняння в [client-go](https://pkg.go.dev/k8s.io/apimachinery/pkg/util/resourceversion#CompareResourceVersion) доступний допоміжний метод.

### Поля `resourceVersion` в метаданих {#resourceversion-in-metadata}

Клієнти знаходять версії ресурсів у ресурсах, включно з ресурсами з потоку відповіді для **watch** або при використанні **list** для переліку ресурсів.

[v1.meta/ObjectMeta](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#objectmeta-v1-meta) —
`metadata.resourceVersion` екземпляра ресурсу ідентифікує версію ресурсу, на якій екземпляр було востаннє змінено.

[v1.meta/ListMeta](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#listmeta-v1-meta) —
`metadata.resourceVersion` колекції ресурсів (відповіді на **list**) ідентифікує версію ресурсу, на якій було сформовано колекцію.

### Параметри `resourceVersion` у рядках запитів {#the-resourceversion-parameter}

Операції **get**, **list** та **watch** підтримують параметр `resourceVersion`. Починаючи з версії v1.19, API-сервери Kubernetes також підтримують параметр `resourceVersionMatch` у запитах _list_.

API-сервер інтерпретує параметр `resourceVersion` по-різному залежно від операції, яку ви запитуєте, та від значення `resourceVersion`. Якщо ви встановлюєте `resourceVersionMatch`, то це також впливає на спосіб зіставлення.

### Семантика для **get** та **list** {#semantics-for-get-and-list}

Для **get** та **list** семантика `resourceVersion` така:

**get:**

| resourceVersion не встановлено | resourceVersion="0" | resourceVersion="{значення, відмінне від 0}" |
|--------------------------------|---------------------|----------------------------------------------|
| Найновіша                      | Будь-яка            | Не старша ніж                                |

**list:**

Починаючи з версії v1.19, API-сервери Kubernetes підтримують параметр `resourceVersionMatch` у запитах _list_. Якщо ви встановлюєте як `resourceVersion`, так і `resourceVersionMatch`, то параметр `resourceVersionMatch` визначає, як API-сервер інтерпретує `resourceVersion`.

Вам завжди слід встановлювати параметр `resourceVersionMatch`, коли ви встановлюєте `resourceVersion` у запиті **list**. Однак будьте готові обробляти випадок, коли API-сервер, що відповідає, не знає про `resourceVersionMatch` і ігнорує його.

Якщо у вас немає суворих вимог до узгодженості, бажано використовувати `resourceVersionMatch=NotOlderThan` та відому `resourceVersion`, оскільки це може забезпечити кращу продуктивність і масштабованість вашого кластера, ніж залишати `resourceVersion` і `resourceVersionMatch` невстановленими, що вимагає кворумного читання для обслуговування.

Встановлення параметра `resourceVersionMatch` без встановлення `resourceVersion` є недійсним.

Ця таблиця пояснює поведінку запитів **list** з різними комбінаціями `resourceVersion` та `resourceVersionMatch`:

{{< table caption="Параметри resourceVersionMatch та розбиття на сторінки для list" >}}

| Параметр resourceVersionMatch       | Параметри розбиття на сторінки        | resourceVersion не встановлено | resourceVersion="0" | resourceVersion="{значення, відмінне від 0}" |
|-------------------------------------|---------------------------------------|--------------------------------|---------------------|----------------------------------------------|
| _не встановлено_                    | _limit не встановлено_                | Найновіша                      | Будь-яка            | Не старша ніж                                |
| _не встановлено_                    | limit=\<n\>, _continue не встановлено_| Найновіша                      | Будь-яка            | Точна                                        |
| _не встановлено_                    | limit=\<n\>, continue=\<token\>       | Продовження                    | Продовження         | Недійсно, HTTP `400 Bad Request`             |
| `resourceVersionMatch=Exact`        | _limit не встановлено_                | Недійсно                       | Недійсно            | Точна                                        |
| `resourceVersionMatch=Exact`        | limit=\<n\>, _continue не встановлено_| Недійсно                       | Недійсно            | Точна                                        |
| `resourceVersionMatch=NotOlderThan` | _limit не встановлено_                | Недійсно                       | Будь-яка            | Не старша ніж                                |
| `resourceVersionMatch=NotOlderThan` | limit=\<n\>, _continue не встановлено_| Недійсно                       | Будь-яка            | Не старша ніж                                |

{{< /table >}}

{{< note >}}
Якщо API-сервер вашого кластера не враховує параметр `resourceVersionMatch`, поведінка буде такою самою, як якщо б ви його не встановили.
{{< /note >}}

Значення семантики **get** та **list** таке:

Будь-яка
: Повернути дані на будь-якій версії ресурсу. Перевага надається найновішій доступній версії ресурсу, але сувора узгодженість не потрібна; можуть бути надані дані на будь-якій версії ресурсу. Запит може повернути дані на значно старішій версії ресурсу, ніж та, яку клієнт спостерігав раніше, особливо в конфігураціях високої доступності, через розділення мережі або застарілі кеші. Клієнти, які не можуть цього допустити, не повинні використовувати цю семантику.
  Завжди обслуговується з _кешу спостереження_, що покращує продуктивність і зменшує навантаження на etcd.

Найновіша
: Повернути дані на найновішій версії ресурсу. Повернуті дані мають бути узгодженими (еквівалентними тим, що надаються з etcd за допомогою кворумного читання).
  Для etcd v3.4.31+, v3.5.13+ або новішої версії Kubernetes {{< skew currentVersion >}} обслуговує «найновіші» **list**-запити з _кешу спостереження_ — внутрішнього сховища в памʼяті API-сервера, яке кешує та віддзеркалює стан даних, збережених у etcd. Kubernetes запитує сповіщення про прогрес watch, щоб підтримувати узгодженість кешу зі сховищем etcd. Підтримка узгоджених **list**-запитів із кешу спостереження мала альфа-статус у версіях v1.28–v1.30, перейшла до бета-статусу та була типово ввімкнена в v1.31, а в v1.34 набула стабільного статусу. Коли функціональну можливість [`ConsistentGetFromCache`](/docs/reference/command-line-tools-reference/feature-gates/#ConsistentGetFromCache) типово ввімкнено (бета-статус у v1.38), Kubernetes {{< skew currentVersion >}} також обслуговує «найновіші» **get**-запити (якщо `resourceVersion` не встановлено) з _кешу спостереження_, крім випадків, коли для ресурсу налаштовано перетворювач значень сховища (наприклад, шифрування під час зберігання), кеш спостереження не готовий або сплив час очікування актуальності кешу; у таких випадках API-сервер повертається до etcd.

Не старша ніж
: Повернути дані, які є щонайменше такими ж новими, як надана `resourceVersion`. Перевага надається найновішим
  доступним даним, але можуть бути надані будь-які дані, не старші за надану `resourceVersion`.
  Для запитів **list** до серверів, які враховують параметр `resourceVersionMatch`, це
  гарантує, що `.metadata.resourceVersion` колекції не старша за запитану
  `resourceVersion`, але не дає жодних гарантій щодо `.metadata.resourceVersion` будь-яких
  елементів у цій колекції.
  Завжди обслуговується з _кешу спостереження_, що покращує продуктивність і зменшує навантаження на etcd.

Точна
: Повернути дані на точно наданій версії ресурсу. Якщо надана `resourceVersion`
  недоступна, сервер відповідає HTTP `410 Gone`. Для запитів **list** до серверів, які враховують
  параметр `resourceVersionMatch`, це гарантує, що `.metadata.resourceVersion` колекції
  збігається з `resourceVersion`, яку ви запросили в рядку запиту. Ця гарантія
  не поширюється на `.metadata.resourceVersion` будь-яких елементів у цій колекції.
  Коли функціональна можливість `ListFromCacheSnapshot` типово увімкнена,
  API-сервер намагатиметься надати відповідь зі знімка, якщо доступний знімок з `resourceVersion`, старішою за запитану.
  Це покращує продуктивність і зменшує навантаження на etcd. API-сервер запускається без знімків,
  створює новий знімок на кожну подію спостереження і зберігає їх, доки не виявить ущільнення (compaction) etcd або доки кеш не заповниться подіями, старшими за 75 секунд.
  Якщо надана `resourceVersion` недоступна, сервер звернеться до etcd.

Продовження
: Повернути наступну сторінку даних для запиту списку з розбиттям на сторінки, забезпечуючи узгодженість з точною `resourceVersion`, встановленою початковим запитом у послідовності.
  Відповідь на запити **list** з limit містить _токен continue_, який кодує `resourceVersion` і останню спостережувану позицію, з якої слід продовжити список.
  Якщо `resourceVersion` у наданому _токені continue_ недоступна, сервер відповідає HTTP `410 Gone`.
  Коли функціональна можливість `ListFromCacheSnapshot` типово увімкнена,
  API-сервер намагатиметься надати відповідь зі знімка, якщо доступний знімок з `resourceVersion`, старішою за запитану.
  Це покращує продуктивність і зменшує навантаження на etcd. API-сервер запускається без знімків,
  створює новий знімок на кожну подію спостереження і зберігає їх, доки не виявить ущільнення (compaction) etcd або доки кеш не заповниться подіями, старшими за 75 секунд.
  Якщо `resourceVersion` у наданому _токені continue_ недоступна, сервер звернеться до etcd.

{{< note >}}
Коли ви виконуєте **list** для ресурсів і отримуєте відповідь-колекцію, відповідь містить [метадані списку](/docs/reference/generated/kubernetes-api/v{{<skew currentVersion >}}/#listmeta-v1-meta) колекції, а також [метадані обʼєктів](/docs/reference/generated/kubernetes-api/v{{<skew currentVersion >}}/#objectmeta-v1-meta) для кожного елемента в цій колекції. Для окремих обʼєктів у відповіді-колекції `.metadata.resourceVersion` відстежує, коли цей обʼєкт було востаннє оновлено, а не те, наскільки актуальним є обʼєкт на момент надання.
{{< /note >}}

Коли використовується `resourceVersionMatch=NotOlderThan` і встановлено limit, клієнти повинні обробляти відповіді HTTP `410 Gone`. Наприклад, клієнт може повторити спробу з новішою `resourceVersion` або повернутися до `resourceVersion=""`.

Коли використовується `resourceVersionMatch=Exact` і `limit` не встановлено, клієнти повинні перевіряти, що `.metadata.resourceVersion` колекції збігається із запитаною `resourceVersion`, і обробляти випадок, коли це не так. Наприклад, клієнт може повернутися до запиту зі встановленим `limit`.

### Семантика для **watch** {#semantics-for-watch}

Для **watch** семантика версії ресурсу така:

**watch:**

{{< table caption="resourceVersion для watch" >}}

| resourceVersion не встановлено           | resourceVersion="0"                 | resourceVersion="{значення, відмінне від 0}" |
|------------------------------------------|-------------------------------------|----------------------------------------------|
| Отримати стан і почати з найновішої      | Отримати стан і почати з будь-якої  | Почати з точної                              |

{{< /table >}}

Значення цієї семантики **watch** таке:

Отримати стан і почати з будь-якої
: Почати **watch** з будь-якої версії ресурсу; перевага надається найновішій доступній версії ресурсу, але це не обовʼязково. Дозволено будь-яку початкову версію ресурсу. **watch** може початися з набагато старішої версії ресурсу, ніж та, яку клієнт спостерігав раніше, особливо в конфігураціях високої доступності, через розділення мережі або застарілі кеші. Клієнти, які не можуть допустити такого видимого відмотування назад, не повинні починати **watch** з цією семантикою. Для встановлення початкового стану **watch** починається із синтетичних подій "Added" для всіх екземплярів ресурсів, які існують на початковій версії ресурсу. Усі подальші події спостереження стосуються всіх змін, що сталися після версії ресурсу, з якої почався **watch**.

  {{< caution >}}
  **watches**, ініціалізовані таким чином, можуть повертати довільно застарілі
  дані. Будь ласка, ознайомтеся з цією семантикою перед використанням і надавайте перевагу іншим семантикам,
  де це можливо.
  {{< /caution >}}

Отримати стан і почати з найновішої
: Почати **watch** з найновішої версії ресурсу, яка повинна бути узгодженою (докладніше: обслуговується з etcd за допомогою кворумного читання). Для встановлення початкового стану **watch** починається із синтетичних подій "Added" для всіх екземплярів ресурсів, які існують на початковій версії ресурсу. Усі подальші події спостереження стосуються всіх змін, що сталися після версії ресурсу, з якої почався **watch**.

Почати з точної
: Почати **watch** з точної версії ресурсу. Події спостереження стосуються всіх змін після наданої версії ресурсу. На відміну від «Отримати стан і почати з найновішої» та «Отримати стан і почати з будь-якої», **watch** не починається із синтетичних подій "Added" для наданої версії ресурсу. Вважається, що клієнт вже має початковий стан на початковій версії ресурсу, оскільки клієнт надав цю версію ресурсу.

### Відповіді "410 Gone" {#410-gone-responses}

Сервери не зобовʼязані надавати всі старіші версії ресурсів і можуть повернути код статусу HTTP `410 (Gone)`, якщо клієнт запитує `resourceVersion`, старішу, ніж та, що зберігається на сервері. Клієнти повинні бути готові обробляти відповіді `410 (Gone)`. Дивіться розділ [Ефективне виявлення змін](#efficient-detection-of-changes) для отримання додаткової інформації про те, як обробляти відповіді `410 (Gone)` під час спостереження за ресурсами.

Якщо ви запитуєте `resourceVersion` за межами допустимого діапазону, то, залежно від того, чи обслуговується запит з кешу чи ні, API-сервер може відповісти HTTP-відповіддю `410 Gone`.

### Недоступні версії ресурсів {#unavailable-resource-versions}

Сервери не зобовʼязані обслуговувати нерозпізнані версії ресурсів. Якщо ви запитуєте **list** або **get** для версії ресурсу, яку API-сервер не розпізнає, то API-сервер може або:

* трохи почекати, поки версія ресурсу стане доступною, а потім завершити запит за тайм-аутом з
  `504 (Gateway Timeout)`, якщо надана версія ресурсу не стане доступною
  протягом розумного часу;
* відповісти із заголовком відповіді `Retry-After`, який вказує, скільки секунд клієнт
  повинен зачекати перед повторною спробою запиту.

Якщо ви запитуєте версію ресурсу, яку API-сервер не розпізнає, kube-apiserver додатково позначає свої відповіді з помилками повідомленням `Too large resource version`.

Якщо ви робите запит **watch** для нерозпізнаної версії ресурсу, API-сервер може чекати невизначено довго (до тайм-ауту запиту), поки версія ресурсу стане доступною.

### Ініціалізація кешу спостереження {#watch-cache-initialization}

Щоб запобігти перевантаженню панелі управління та голодуванню API Priority and Fairness (APF) під час ініціалізації або повторної ініціалізації кешу спостереження, API-сервер Kubernetes застосовує два захисні механізми:

* **Захист готовності під час запуску**: Під час запуску API-сервер затримує повідомлення про готовність (`/readyz`), доки кожен зареєстрований кеш спостереження не завершить свою початкову синхронізацію з etcd. Це запобігає передчасному спрямуванню клієнтського трафіку балансувальниками навантаження на API-сервер, усуваючи масові одночасні читання під час запуску (thundering herd), які інакше оминали б неготовий кеш і потрапляли б безпосередньо в etcd.
* **Відхилення запитів під час ініціалізації кешу**: Якщо запити надходять, поки кеш спостереження для типу ресурсу не ініціалізовано — наприклад, під час завантаження сервера (до готовності) або після повторної синхронізації чи відʼєднання кешу під час роботи, — API-сервер не дає дорогим запитам перевантажити etcd або зависнути на невизначений час:
  * **Запити `WATCH`** та **запити `LIST` без розбиття на сторінки або з фільтрацією** (будь-який запит списку без `limit` для розбиття на сторінки або із селектором міток чи полів) негайно відхиляються з кодом статусу HTTP `429 Too Many Requests` та динамічним заголовком `Retry-After`. Це запобігає зависанню goroutine, голодуванню місць APF та вичерпанню памʼяті etcd.
  * **Безпечні читання з розбиттям на сторінки**: Лише **запити `GET`** та **запити `LIST` з розбиттям на сторінки і без фільтрації** (`limit` > 0 без селектора міток чи полів) делегуються безпосередньо до etcd як безпечний запасний варіант.

Клієнти (включно з власними контролерами та операторами) мають бути розроблені так, щоб коректно обробляти відповіді HTTP `429 Too Many Requests`, поважаючи заголовки `Retry-After` та реалізуючи експоненційну затримку повторних спроб.

### Узгоджені читання та відновлення після конфліктів запису з кешу спостереження {#consistent-get-from-cache}

{{< feature-state feature_gate_name="ConsistentGetFromCache" >}}

Коли ввімкнено `ConsistentGetFromCache` (бета-статус і типово ввімкнено в Kubernetes v1.38), `kube-apiserver` спрямовує до _кешу спостереження_ як узгоджені **get**-запити (`resourceVersion` не встановлено), так і читання для оптимістичного керування конкурентністю під час операцій `UPDATE`, `PATCH` і `DELETE`:

- **Узгоджені `GET`-запити**: коли клієнт виконує **get** без установленого `resourceVersion`, `kube-apiserver` перевіряє актуальність кешу спостереження за допомогою сповіщень etcd про прогрес watch (`v3.4.31+`, `v3.5.13+` або новішої версії) і повертає вже декодований обʼєкт із кешу спостереження замість кворумного запиту `Range` до etcd.
- **Повторні спроби запису й видалення після конфлікту**: коли в etcd виникає конфлікт під час оптимістичного запису або видалення, `kube-apiserver` очікує, поки кеш спостереження досягне ревізії, повернутої невдалою транзакцією etcd, і отримує оновлений обʼєкт із кешу замість повторного читання та декодування необроблених байтів безпосередньо з etcd. Обслуговування повторних спроб після конфлікту з кешу усуває зайві виділення памʼяті для десеріалізації кожного конфлікту та регулює повторні спроби відповідно до надходження даних у кеш спостереження під час високої конкуренції за запис.

API-сервер оминає кеш спостереження та звертається до etcd для узгоджених **get**-запитів і повторних спроб після конфлікту в таких випадках:

- Для ресурсу налаштовано перетворювач значень сховища, наприклад [шифрування під час зберігання](/docs/tasks/administer-cluster/encrypt-data/).
- Кеш спостереження для ресурсу ще не ініціалізовано.
- Кластер etcd не підтримує сповіщення про прогрес watch.
- Очікування, поки кеш спостереження досягне потрібної ревізії, перевищує трисекундний тайм-аут.

{{< alert color="info" title="Примітка" >}}
Спрямування узгоджених **get**-запитів і повторних спроб запису після конфлікту до кешу спостереження робить його критичним для цих операцій. Це може дещо збільшити затримку окремих запитів у хвості розподілу, коли кеш відстає від etcd, зате зменшує виділення памʼяті та допомагає уникнути перевантаження etcd. Оператори можуть відстежувати очікування актуальності кешу та переходи до запасного варіанта за метриками `apiserver_watch_cache_read_wait_seconds`, `apiserver_watch_cache_consistent_read_total` і `apiserver_request_duration_seconds`, а також вимкнути цю поведінку за допомогою `--feature-gates=ConsistentGetFromCache=false` у `kube-apiserver`.
{{< /alert >}}
