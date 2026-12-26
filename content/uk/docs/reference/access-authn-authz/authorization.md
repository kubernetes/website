---
title: Авторизація
content_type: concept
weight: 30
description: >
  Деталі механізмів авторизації Kubernetes і підтримувані режими авторизації.
---

<!-- overview -->

Авторизація в Kubernetes відбувається після [автентифікації](/docs/reference/access-authn-authz/authentication/). Зазвичай клієнт, що робить запит, має бути автентифікований (увійти в систему), перш ніж його запит може бути дозволений; однак, Kubernetes також дозволяє анонімні запити за деяких обставин.

Для огляду того, як авторизація вписується в ширший контекст контролю доступу до API, читайте [Контроль доступу до API Kubernetes](/docs/concepts/security/controlling-access/).

<!-- body -->

## Вердикти авторизації {#determine-whether-a-request-is-allowed-or-denied}

Авторизація запитів до API в Kubernetes відбувається всередині API-сервера. API-сервер оцінює всі атрибути запиту щодо всіх політик, потенційно також звертаючись до зовнішніх сервісів, і потім дозволяє або відхиляє запит.

Усі частини запиту до API повинні бути дозволені деяким механізмом авторизації, щоб він міг продовжити виконання. Іншими словами: типово доступ заборонений.

{{% note %}}
Контроль доступу і політики, що залежать від конкретних полів конкретних видів обʼєктів, обробляються {{< glossary_tooltip text="контролерами допуску" term_id="admission-controller" >}}.

Контроль допуску в Kubernetes відбувається після завершення авторизації (і, отже, тільки коли рішення про авторизацію було дозволити запит).
{{% /note %}}

Коли налаштовано кілька [модулів авторизації](#authorization-modules), кожен перевіряється по черзі. Якщо будь-який авторизатор _схвалює_ або _відхиляє_ запит, це рішення негайно повертається і жоден інший авторизатор не перевіряється. Якщо всі модулі _не мають думки_ щодо запиту, то запит відхиляється. Загальний вердикт "відхилено" означає, що API-сервер відхиляє запит і відповідає зі статусом HTTP 403 (Forbidden).

### Умовна авторизація {#conditional-authorization}

{{< feature-state feature_gate_name="ConditionalAuthorization" >}}

Умовна авторизація дає змогу застосовувати точніші політики контролю доступу, які охоплюють етапи авторизації та допуску. Наприклад, авторизатор може дозволити користувачеві Alice створювати PersistentVolumeClaims, але лише коли `spec.storageClassName` дорівнює `dev`.

Починаючи з Kubernetes v1.38 авторизатори можуть повернути відповідь про _умовне_ рішення на додачу до стандартних вердиктів _allow_, _deny_ або _no opinion_. Умовна відповідь означає, що остаточне рішення про авторизацію залежить від вмісту запиту до API або збереженого обʼєкта, а не лише від метаданих, таких як назва ресурсу або простір імен.

Коли авторизатор повертає умовну відповідь:

1. Під час **етапу авторизації** авторизатор частково оцінює свої політики на основі доступних метаданих і повертає набір умов, які мають бути виконані, щоб запит було дозволено.
2. Під час **етапу допуску** контролер допуску `AuthorizationConditionsEnforcer` розвʼязує умови, створені авторизатором на етапі авторизації, викликаючи цього авторизатора з обʼєктом запиту та отримуючи остаточний allow або deny. Для відомого типу умов `authorizer.kubernetes.io/cel` API-сервер може обчислити умову всередині процесу замість нового виклику вебхука.

Умовна авторизація підтримується для запитів, які перехоплює контролер допуску:

- дієслів `create`, `update`, `patch`, `delete`, `deletecollection`;
- запитів connect (наприклад, `pods/exec`, `pods/portforward`).

Для запитів читання (`get`, `list`, `watch`) та інших операцій авторизатори повинні повернути лише безумовні рішення Allow, Deny або NoOpinion.

Докладніше про створення й обчислення умов див. у розділі [Як працює умовна авторизація](#how-conditional-authorization-works).

## Атрибути запиту, що використовуються для авторизації {#request-attributes-used-in-authorization}

Kubernetes розглядає тільки наступні атрибути запиту до API:

 * **user** — Рядок `user`, наданий під час автентифікації.
 * **group** — Список імен груп, до яких належить автентифікований користувач.
 * **extra** — Map довільних рядкових ключів з рядковими значеннями, надана шаром автентифікації.
 * **API** — Вказує, чи є запит запитом на ресурс API.
 * **Request path** — Шлях до різних нересурсних точок доступу, таких як `/api` або `/healthz`.
 * **API request verb** — Дієслова API, такі як `get`, `list`, `create`, `update`, `patch`, `watch`, `delete` і `deletecollection`, використовуються для запитів до ресурсів. Щоб визначити дієслово запиту для точки доступу API ресурсу, дивіться [дієслова запитів та авторизація](/docs/reference/access-authn-authz/authorization/#determine-the-request-verb).
 * **HTTP request verb** — Методи HTTP в нижньому регістрі, такі як `get`, `post`, `put` і `delete`, використовуються для нересурсних запитів.
 * **Resource** — Ідентифікатор або імʼя ресурсу, до якого здійснюється доступ (тільки для запитів до ресурсів). Для запитів до ресурсів, що використовують дієслова `get`, `update`, `patch` і `delete`, ви повинні надати імʼя ресурсу.
 * **Subresource** — Субресурс, до якого здійснюється доступ (тільки для запитів до ресурсів). Це може бути стандартний субресурс (наприклад, `status` або `scale`) або синтетичний субресурс, який використовується для детальної авторизації.
 * **Namespace** — Простір імен обʼєкта, до якого здійснюється доступ (тільки для запитів до ресурсів у просторі імен).
 * **API group** — {{< glossary_tooltip text="Група API" term_id="api-group" >}}, до якої здійснюється доступ (тільки для запитів до ресурсів). Порожній рядок позначає _основну_ [групу API](/docs/reference/using-api/#api-groups).

### Дієслова запиту та авторизація {#determine-the-request-verb}

#### Нересурсні запити {#request-verb-non-resource}

Запити до точок доступу, відмінних від `/api/v1/...` або `/apis/<group>/<version>/...`, вважаються _нересурсними запитами_ та використовують метод HTTP запиту в нижньому регістрі як дієслово. Наприклад, виконання запиту `GET` за допомогою HTTP до точок доступу, таких як `/api` або `/healthz`, буде використовувати **get** як дієслово.

#### Ресурсні запити {#request-verb-resource}

Щоб визначити дієслово запиту для точки доступу API ресурсу, Kubernetes зіставляє використаний HTTP-метод із дієсловом і враховує, чи діє запит на окремий ресурс чи на колекцію ресурсів:

HTTP-метод    | дієслово запиту
--------------|---------------
`POST`        | **create**
`GET`, `HEAD` | **get** (для окремих ресурсів), **list** (для колекцій, включаючи повний вміст обʼєктів), **watch** (для спостереження за окремим ресурсом або колекцією ресурсів)
`PUT`         | **update**
`PATCH`       | **patch**
`DELETE`      | **delete** (для окремих ресурсів), **deletecollection** (для колекцій)

{{< caution >}}
Дієслова **get**, **list** та **watch** можуть повертати повні деталі ресурсу. В плані доступу до повернених даних вони є еквівалентними. Наприклад, **list** для `secrets` розкриє атрибути **data** будь-яких повернених ресурсів.
{{< /caution >}}

Іноді Kubernetes перевіряє авторизацію для додаткових дозволів, використовуючи спеціалізовані дієслова. Наприклад:

* Особливі випадки [автентифікації](/docs/reference/access-authn-authz/authentication/)
  * Дієслово **impersonate** для `users`, `groups` і `serviceaccounts` в основній групі API, та `userextras` у групі API `authentication.k8s.io`.
* [Авторизація CertificateSigningRequests](/docs/reference/access-authn-authz/certificate-signing-requests/#authorization)
  * Дієслово **approve** для CertificateSigningRequests, та **update** для змін наявних схвалень
* [RBAC](/docs/reference/access-authn-authz/rbac/#privilege-escalation-prevention-and-bootstrapping)
  * Дієслова **bind** та **escalate** для ресурсів `roles` та `clusterroles` у групі API `rbac.authorization.k8s.io`.
* [Динамічне виділення ресурсів (DRA)](/docs/concepts/resource-management/dynamic-resource-allocation/)
  * Синтетичні субресурси, такі як `resourceclaims/binding` та `resourceclaims/driver` у групі API `resource.k8s.io`.
  * Дієслова, що враховують вузол, такі як `associated-node:update`, `associated-node:patch`, `arbitrary-node:update` та `arbitrary-node:patch`, для оновлень `resourceclaims/status` драйверами DRA.
* [Примусове видалення пошкоджених ресурсів](/docs/reference/using-api/api-concepts/#force-deletion)
  * Дієслово **unsafe-delete-ignore-read-errors** для ресурсу, яке перевіряється додатково до дієслова **delete**.

## Контекст авторизації {#authorization-context}

Kubernetes очікує атрибути, які є загальними для запитів до REST API. Це означає, що авторизація в Kubernetes працює з наявними системами контролю доступу на рівні організації або хмарного провайдера, які можуть обробляти інші API, крім API Kubernetes.

## Режими авторизації {#authorization-modules}

API-сервер Kubernetes може авторизувати запит, використовуючи один з декількох режимів авторизації:

`AlwaysAllow`
: Цей режим дозволяє всі запити, що несе [ризики для безпеки](#warning-always-allow). Використовуйте цей режим авторизації тільки якщо вам не потрібна авторизація для ваших запитів до API (наприклад, для тестування).

`AlwaysDeny`
: Цей режим блокує всі запити. Використовуйте цей режим авторизації тільки для тестування.

`ABAC` ([контроль доступу на основі атрибутів](/docs/reference/access-authn-authz/abac/))
: Режим ABAC в Kubernetes визначає парадигму управління доступом, згідно з якою права доступу надаються користувачам за допомогою політик, які обʼєднують атрибути разом. Політики можуть використовувати будь-який тип атрибутів (атрибути користувача, атрибути ресурсу, обʼєкта, середовища тощо).

`RBAC` ([контроль доступу на основі ролей](/docs/reference/access-authn-authz/rbac/))
: Kubernetes RBAC — це метод регулювання доступу до компʼютерних або мережевих ресурсів на основі ролей окремих користувачів в організації. У цьому контексті доступ — це можливість окремого користувача виконувати певне завдання, наприклад, переглядати, створювати або змінювати файл.
  В цьому режимі Kubernetes використовує групу API `rbac.authorization.k8s.io` для прийняття рішень щодо авторизації, що дозволяє вам динамічно налаштовувати політики дозволів через API Kubernetes.

`Node`
: Спеціальний режим авторизації, який надає дозволи для kubeletʼів на основі Podʼів, запланованих для запуску на них. Щоб дізнатися більше про режим авторизації Node, див. [Авторизація вузлів](/docs/reference/access-authn-authz/node/).

`Webhook`
: [Режим вебхука](/docs/reference/access-authn-authz/webhook/) Kubernetes для авторизації робить синхронний HTTP-виклик, блокуючи запит до тих пір, поки віддалений HTTP-сервіс не відповість на нього. Ви можете написати власне програмне забезпечення для обробки виклику або використовувати рішення з екосистеми. Авторизатори вебхука можуть повернути [умовні відповіді](#conditional-authorization), коли ввімкнено функціональну можливість `ConditionalAuthorization`.

<a id="warning-always-allow" />

{{< warning >}}
Увімкнення режиму `AlwaysAllow` обходить авторизацію; не використовуйте це в кластері, де ви не довіряєте **всім** потенційним клієнтам API, включаючи робочі навантаження, які ви запускаєте.

Механізми авторизації зазвичай повертають результат _deny_ або _no opinion_; для більш детальної інформації дивіться [вердикти авторизації](#determine-whether-a-request-is-allowed-or-denied). Активування режиму `AlwaysAllow` означає, що якщо всі інші авторизатори повертають "немає думки", запит дозволяється. Наприклад, `--authorization-mode=AlwaysAllow,RBAC` має такий самий ефект, як і `--authorization-mode=AlwaysAllow`, тому що RBAC Kubernetes не надає негативних (відмовних) правил доступу.

Ви не повинні використовувати режим `AlwaysAllow` у кластері Kubernetes, де API-сервер доступний з публічного інтернету.
{{< /warning >}}

### Група system:masters {#the-system-masters-group}

Група `system:masters` є вбудованою групою Kubernetes, яка надає необмежений доступ до API-сервера. Будь-який користувач, призначений до цієї групи, має повні привілеї адміністратора кластера, обходячи будь-які обмеження авторизації, що накладаються механізмами RBAC або Webhook. [Не додавайте користувачів](/docs/concepts/security/rbac-good-practices/#least-privilege) до цієї групи. Якщо вам потрібно надати користувачеві права cluster-admin, ви можете створити [ClusterRoleBinding](/docs/reference/access-authn-authz/rbac/#user-facing-roles) до вбудованої ClusterRole `cluster-admin`.

### Конфігурація режиму авторизації {#choice-of-authz-config}

Ви можете налаштувати ланцюжок авторизаторів API-сервера Kubernetes, використовуючи або лише [конфігураційний файл](#using-configuration-file-for-authorization), або [аргументи командного рядка](#using-flags-for-your-authorization-module).

Ви повинні вибрати один з двох підходів до конфігурації: одночасно задавати шлях `--authorization-config` і налаштовувати вебхук авторизації за допомогою аргументів командного рядка `--authorization-mode` та `--authorization-webhook-*` не дозволяється. Якщо ви спробуєте це зробити, API-сервер повідомить про помилку під час запуску та одразу завершить роботу.

<!-- keep legacy hyperlinks working -->
<a id="configuring-the-api-server-using-an-authorization-config-file" />

### Налаштування API-сервера за допомогою конфігураційного файлу авторизації {#using-configuration-file-for-authorization}

{{< feature-state feature_gate_name="StructuredAuthorizationConfiguration" >}}

Kubernetes дозволяє налаштовувати ланцюжки авторизації, які можуть включати декілька вебхуків. Елементи авторизації в цьому ланцюжку можуть мати чітко визначені параметри, які перевіряють запити в певному порядку, пропонуючи вам тонке налаштування, наприклад, явну відмову (Deny) у разі збоїв.

Підхід з використанням конфігураційного файлу навіть дозволяє вам вказувати [правила CEL](/docs/reference/using-api/cel/) для попередньої фільтрації запитів перед їх відправленням до вебхуків, допомагаючи вам уникнути непотрібних викликів. API-сервер також автоматично перезавантажує ланцюжок авторизаторів при зміні конфігураційного файлу.

Ви вказуєте шлях до конфігурації авторизації за допомогою аргументу командного рядка `--authorization-config`.

Якщо ви хочете використовувати аргументи командного рядка замість конфігураційного файлу, це також є дійсним і підтримуваним підходом. Деякі можливості авторизації (наприклад: кілька вебхуків, політика обробки збоїв вебхука та правила попередньої фільтрації) доступні тільки при використанні конфігураційного файлу авторизації.

#### Приклад конфігурації {#authz-config-example}

{{< highlight yaml "linenos=false,hl_lines=2-4" >}}
---
#
# НЕ ВИКОРИСТОВУЙТЕ КОНФІГУРАЦІЮ ТАК, ЯК ВОНА Є. ЦЕ ПРИКЛАД.
#
apiVersion: apiserver.config.k8s.io/v1
kind: AuthorizationConfiguration
authorizers:
  - type: Webhook
    # Назва, що використовується для опису авторизатора
    # Це явно використовується в механізмі моніторингу для метрик
    # Примітка:
    #   - Перевірка цього поля схожа на перевірку міток K8s на сьогодні.
    # Обовʼязково, немає типового значення
    name: webhook
    webhook:
      # Тривалість кешування відповідей 'authorized' від вебхука
      # авторизатора.
      # Те саме, що і встановлення прапорця `--authorization-webhook-cache-authorized-ttl`
      # Типово: 5m0s
      authorizedTTL: 30s
      # Якщо встановлено в false, відповіді 'authorized' від вебхука не кешуються
      # і вказаний authorizedTTL ігнорується/не має ефекту.
      # Те саме, що і встановлення прапорця `--authorization-webhook-cache-authorized-ttl` в `0`.
      # Примітка: Встановлення authorizedTTL в `0` призводить до використання його типового значення.
      # Типово: true
      cacheAuthorizedRequests: true
      # Тривалість кешування відповідей 'unauthorized' від вебхука
      # авторизатора.
      # Те саме, що і встановлення прапорця `--authorization-webhook-cache-unauthorized-ttl`
      # Типово: 30s
      unauthorizedTTL: 30s
      # Якщо встановлено в false, відповіді 'unauthorized' від вебхука не кешуються
      # і вказаний unauthorizedTTL ігнорується/не має ефекту.
      # Те саме, що і встановлення прапорця `--authorization-webhook-cache-unauthorized-ttl` в `0`.
      # Примітка: Встановлення unauthorizedTTL в `0` призводить до використання його типового значення.
      # Типово: true
      cacheUnauthorizedRequests: true
      # Тайм-аут для запиту вебхука
      # Максимально допустимий: 30s.
      # Обовʼязково, немає типового значення.
      timeout: 3s
      # Версія API SubjectAccessReview з authorization.k8s.io, яка
      # надсилається до вебхука та очікується від нього.
      # Те саме, що і встановлення прапорця `--authorization-webhook-version`
      # Обовʼязково, немає типового значення
      # Допустимі значення: v1beta1, v1
      subjectAccessReviewVersion: v1
      # MatchConditionSubjectAccessReviewVersion визначає версію SubjectAccessReview,
      # за якою обчислюються вирази CEL
      # Допустимі значення: v1
      # Обовʼязково, немає типового значення
      matchConditionSubjectAccessReviewVersion: v1
      # Керує рішенням авторизації, коли запит вебхука не вдалося
      # виконати, або отримано некоректну відповідь, або сталися помилки під час обчислення
      # matchConditions.
      # Допустимі значення:
      #   - NoOpinion: продовжити до наступних авторизаторів, щоб перевірити, чи
      #     дозволяє один з них запит
      #   - Deny: відхилити запит без звернення до наступних авторизаторів
      # Обовʼязково, немає типового значення.
      failurePolicy: Deny
      # conditionsReview додає підтримку умовної авторизації цього вебхука.
      # Коли цей блок установлено, авторизатор вебхука може повернути умовні
      # відповіді (ConditionsMap / Union), які обчислюються через API AuthorizationConditionsReview.
      # Необовʼязково; якщо блок пропущено, цей вебхук підтримує лише безумовні
      # рішення (Allow / Deny / NoOpinion).
      conditionsReview:
        # kubeConfigContextName — назва контексту у kubeconfig-файлі вебхука,
        # який використовують для запитів AuthorizationConditionsReview.
        # Допустимо лише для connectionInfo.type = KubeConfigFile.
        # Необовʼязково; якщо не встановлено, використовується типовий контекст
        # kubeconfig, і API-сервер надсилає як SubjectAccessReview, так і
        # AuthorizationConditionsReview на ту саму точку доступу, яка має
        # розрізняти їх за TypeMeta.
        kubeConfigContextName: authorization-conditions
        # Версія API authorization.k8s.io AuthorizationConditionsReview,
        # яку надсилають і очікують від вебхука під час обчислення умов.
        # Допустиме значення: v1alpha1
        # Обовʼязково (без типового значення), коли встановлено conditionsReview.
        version: v1alpha1
      connectionInfo:
        # Керує тим, як вебхук повинен спілкуватися з сервером.
        # Допустимі значення:
        # - KubeConfigFile: використовувати файл, вказаний у kubeConfigFile, для пошуку
        #   сервера.
        # - InClusterConfig: використовувати внутрішньокластерну конфігурацію для виклику
        #   API SubjectAccessReview, що обслуговується kube-apiserver. Цей режим не
        #   дозволяється для kube-apiserver.
        type: KubeConfigFile
        # Шлях до KubeConfigFile з інформацією про підключення
        # Обовʼязково, якщо connectionInfo.Type є KubeConfigFile
        kubeConfigFile: /kube-system-authz-webhook.yaml
        # matchConditions — це список умов, які повинні бути виконані для того, щоб запит було надіслано до цього
        # вебхука. Порожній список matchConditions відповідає всім запитам.
        # Дозволено не більше 64 умов відповідності.
        #
        # Точна логіка зіставлення така (по порядку):
        #   1. Якщо принаймні одна matchCondition обчислюється як FALSE, тоді вебхук пропускається.
        #   2. Якщо ВСІ matchConditions обчислюються як TRUE, тоді вебхук викликається.
        #   3. Якщо принаймні одна matchCondition обчислюється з помилкою (але жодна не є FALSE):
        #      - Якщо failurePolicy=Deny, тоді вебхук відхиляє запит
        #      - Якщо failurePolicy=NoOpinion, тоді помилка ігнорується, а вебхук пропускається
      matchConditions:
      # expression — це вираз, який буде обчислено CEL. Має повертати булеве значення.
      # Вирази CEL мають доступ до вмісту SubjectAccessReview у версії v1.
      # Якщо версія, вказана в subjectAccessReviewVersion, для змінної request є v1beta1,
      # вміст буде конвертовано у версію v1 перед обчисленням виразу CEL.
      #
      # Документація CEL: https://kubernetes.io/docs/reference/using-api/cel/
      #
      # надсилати до вебхука лише запити до ресурсів
      - expression: has(request.resourceAttributes)
      # перехоплювати лише запити до kube-system
      - expression: request.resourceAttributes.namespace == 'kube-system'
      # не перехоплювати запити від службових облікових записів kube-system
      - expression: "!('system:serviceaccounts:kube-system' in request.groups)"
  - type: Node
    name: node
  - type: RBAC
    name: rbac
  - type: Webhook
    name: in-cluster-authorizer
    webhook:
      authorizedTTL: 5m
      unauthorizedTTL: 30s
      timeout: 3s
      subjectAccessReviewVersion: v1
      failurePolicy: NoOpinion
      connectionInfo:
        type: InClusterConfig
{{< /highlight >}}

Під час налаштування ланцюжка авторизаторів за допомогою файлу конфігурації переконайтеся, що всі вузли панелі управління мають однаковий вміст файлу. Зверніть увагу на конфігурацію API-сервера при оновленні / зниженні версії вашого кластера. Наприклад, якщо ви оновлюєтеся з Kubernetes {{< skew currentVersionAddMinor -1 >}} до Kubernetes {{< skew currentVersion >}}, вам потрібно переконатися, що файл конфігурації має формат, який розуміє Kubernetes {{< skew currentVersion >}}, перш ніж ви оновите кластер. Якщо ви знижуєте версію до {{< skew currentVersionAddMinor -1 >}}, вам потрібно відповідно налаштувати конфігурацію.

#### Конфігурація авторизації та перезавантаження {#authorization-configuration-and-reloads}

Kubernetes перезавантажує файл конфігурації авторизації, коли API-сервер виявляє зміну у файлі, а також за 60-секундним графіком, якщо події змін не спостерігаються.

{{< note >}}
Ви повинні забезпечити, щоб всі типи авторизаторів, крім вебхука, залишалися незмінними у файлі під час перезавантаження.

Перезавантаження **не повинно** додавати або видаляти авторизатори Node або RBAC (їх можна перевпорядкувати, але не можна додавати або видаляти).
{{< /note >}}

### Конфігурація режиму авторизації через командний рядок {#using-flags-for-your-authorization-module}

Ви можете використовувати наступні режими:

* `--authorization-mode=ABAC` (режим контролю доступу на основі атрибутів)
* `--authorization-mode=RBAC` (режим контролю доступу на основі ролей)
* `--authorization-mode=Node` (авторизатор вузлів)
* `--authorization-mode=Webhook` (режим авторизації вебхуком)
* `--authorization-mode=AlwaysAllow` (завжди дозволяє запити; несе [ризики безпеки](#warning-always-allow))
* `--authorization-mode=AlwaysDeny` (завжди відхиляє запити)

Ви можете вибрати більше одного режиму авторизації; наприклад:
`--authorization-mode=Node,RBAC,Webhook`

Kubernetes перевіряє модулі авторизації в порядку, в якому ви вказуєте їх у командному рядку API-сервера, тому раніше зазначений модуль має вищий пріоритет для дозволу або відмови в запиті.

Ви не можете поєднувати аргумент командного рядка `--authorization-mode` з аргументом командного рядка `--authorization-config`, який використовується для [налаштування авторизації за допомогою локального файлу](#using-configuration-file-for-authorization).

Для отримання додаткової інформації про аргументи командного рядка для API-сервера читайте [довідник `kube-apiserver`](/docs/reference/command-line-tools-reference/kube-apiserver/).

## Як працює умовна авторизація {#how-conditional-authorization-works}

{{< feature-state feature_gate_name="ConditionalAuthorization" >}}

Коли ввімкнено функціональну можливість `ConditionalAuthorization`, етапи авторизації та допуску працюють разом для застосування точних політик:

1. **Етап авторизації**. Авторизатор частково оцінює свої політики на основі доступних метаданих, таких як користувач, дієслово, ресурс і простір імен. Якщо політику неможливо повністю оцінити без вмісту запиту, авторизатор повертає умови.

2. **Обробка запиту**. Якщо рішення авторизації було умовним allow (запит можна дозволити за виконання умов), API-сервер продовжує стандартну обробку запиту, зокрема зміни контролерами допуску.

3. **Етап допуску**. Контролер допуску `AuthorizationConditionsEnforcer` (який гарантовано увімкнено під час використання умовної авторизації) обчислює всі повернуті умови для повністю зміненого запиту й збережених обʼєктів. Якщо умови дозволяють запит, він продовжується; інакше запит відхиляється.

### Вбудоване обчислення CEL {#built-in-cel-evaluation}

Умови з вбудованим типом `authorizer.kubernetes.io/cel` Kubernetes API-сервер може обробити власним обчислювачем CEL, уникаючи зворотного виклику до вебхука, підвищуючи продуктивність і зберігаючи ті самі гарантії безпеки. API-сервер також може надсилати до вебхука запит `AuthorizationConditionsReview` для обчислення цього відомого типу умови.

Для власних типів умов можна використовувати власний вебхук. Налаштуйте `AuthorizationConfiguration.conditionsReview`, як показано в [прикладі вище](#authz-config-example). Власні типи умов (наприклад, `type: example.com/custom-policy`) завжди потребують зворотного виклику, оскільки їх може обчислити лише вебхук.

Через це авторизатор вебхука має вміти обчислювати всі створені ним умови — зокрема умови `authorizer.kubernetes.io/cel` — через API `AuthorizationConditionsReview`.

У прикладах нижче умови використовують вирази CEL (Common Expression Language), наприклад `object.spec.storageClassName == 'dev'`, із типом `type: authorizer.kubernetes.io/cel` (поле type можна пропустити для виразів CEL).

### Обчислення умови {#condition-evaluation}

#### Що таке умова? {#condition-what-is-it}

У контексті умовної авторизації умова — це відкладена перевірка, визначена авторизатором. Контролер допуску використовує її для визначення, чи авторизовано користувача виконати дію з огляду на визначений контекст у момент допуску.

#### Що таке мапа умов? {#conditions-map-what-is-it}

Мапа умов (`conditionsMap`) — це мапа унікальних умов із ефектом `Allow`, `Deny` або `NoOpinion`.

#### Як обчислюють умови? {#conditions-how-are-evaluated}

Ефект умови визначається списком, до якого вона належить у `conditionsMap` (`allowConditions`, `denyConditions` або `noOpinionConditions`):

- **Deny** (умова в `denyConditions`). Якщо умова обчислюється як `true`, запит негайно відхиляють, а оцінювання інших авторизаторів припиняється.
- **NoOpinion** (умова в `noOpinionConditions`). Якщо умова обчислюється як `true`, у цього авторизатора немає рішення, але інші авторизатори в ланцюжку можуть дозволити або відхилити запит.
- **Allow** (умова в `allowConditions`). Якщо умова обчислюється як `true`, вона сприяє дозволу запиту, якщо цьому не суперечать умови Deny або NoOpinion.

У межах однієї `conditionsMap` групи ефектів розглядаються в порядку пріоритету: `Deny`, потім `NoOpinion`, а потім `Allow`, як показано на схемі нижче.

#### Обʼєднання рішень різних авторизаторів {#combining-decisions}

Кілька авторизаторів можуть повертати умови для одного запиту. Спочатку умови кожного авторизатора зводяться до одного вердикту, як описано вище. Потім ці вердикти обʼєднуються в порядку авторизаторів у ланцюжку; перший остаточний вердикт визначає результат:

- `Deny` відхиляє запит, інші авторизатори не викликаються.
- `Allow` дозволяє запит, інші авторизатори не викликаються.
- `ConditionsMap` обчислюється на етапі допуску. Результат цього обчислення вважається рішенням відповідного авторизатора в ланцюжку.
- `NoOpinion` пропускається, і оцінювання переходить до наступного авторизатора.

Якщо всі авторизатори повертають `NoOpinion`, ланцюжок загалом не має рішення, і запит відхиляється.

Коли обʼєднаний авторизатор повідомляє цей результат, він використовує рішення типу `Union`. Приклад наведено в розділі [Перевірка доступу до API](#checking-api-access).

```mermaid
%%{init: {"themeCSS":".node.authz_success{--authz-fill:var(--bs-success-bg-subtle);--authz-stroke:var(--bs-success-border-subtle);--authz-text:var(--bs-success-text-emphasis);}.node.authz_deny_check{--authz-fill:var(--bs-danger-bg-subtle);--authz-stroke:var(--bs-danger-border-subtle);--authz-text:var(--bs-danger-text-emphasis);}.node.authz_error_check{--authz-fill:var(--bs-warning-bg-subtle);--authz-stroke:var(--bs-warning-border-subtle);--authz-text:var(--bs-warning-text-emphasis);}.node.authz_no_opinion_check{--authz-fill:color-mix(in srgb,#8e246d 25%,var(--bs-body-bg));--authz-stroke:color-mix(in srgb,#8e246d 60%,var(--bs-body-bg));--authz-text:var(--bs-body-color);}.node.authz_no_opinion_error{--authz-fill:color-mix(in srgb,#58264e 25%,var(--bs-body-bg));--authz-stroke:color-mix(in srgb,#58264e 60%,var(--bs-body-bg));--authz-text:var(--bs-body-color);}.node.authz_denied{--authz-fill:var(--bs-danger-bg-subtle);--authz-stroke:var(--bs-danger-border-subtle);--authz-text:var(--bs-danger-text-emphasis);}.node.authz_no_opinion{--authz-fill:color-mix(in srgb,#912671 25%,var(--bs-body-bg));--authz-stroke:color-mix(in srgb,#912671 60%,var(--bs-body-bg));--authz-text:var(--bs-body-color);}.node.authz_allowed{--authz-fill:var(--bs-success-bg-subtle);--authz-stroke:var(--bs-success-border-subtle);--authz-text:var(--bs-success-text-emphasis);}.node[class*='authz_']{color:var(--authz-text)!important;}.node[class*='authz_'] rect,.node[class*='authz_'] polygon,.node[class*='authz_'] circle{fill:var(--authz-fill)!important;stroke:var(--authz-stroke)!important;}.node[class*='authz_'] .label,.node[class*='authz_'] .nodeLabel,.node[class*='authz_'] text{color:var(--authz-text)!important;fill:var(--authz-text)!important;}"} }%%
graph LR
    Start([Оцінювання умов]) --> Q1{Будь-яка умова<br>effect=Deny<br>обчислюється<br>як true?}

    Q1 -- Так ------> DENY((ВІДХИЛИТИ))
    Q1 -- Ні --> Q2{Будь-яка умова<br>effect=Deny<br>обчислюється<br>з помилкою?}

    Q2 -- "Так (з помилкою)" --> DENY
    Q2 -- Ні --> Q3{Будь-яка умова<br>effect=NoOpinion<br>обчислюється<br>з помилкою?}

    Q3 -- Так --> NO_OPINION((НЕМАЄ РІШЕННЯ))
    Q3 -- Ні --> Q4{Будь-яка умова<br>effect=NoOpinion<br>обчислюється<br>з помилкою?}

    Q4 -- "Так (з помилкою)" --> NO_OPINION
    Q4 -- Ні --> Q5{Будь-яка умова<br>effect=Allow<br>обчислюється<br>як true?}

    Q5 -- Так --> ALLOW((ДОЗВОЛИТИ))
    Q5 -- Ні --> NO_OPINION

    %% Styling
    style Start fill:#dcf0d1,stroke:#333
    style Q1 fill:#fce4e4,stroke:#333
    style Q2 fill:#f9b19e,stroke:#333
    style Q3 fill:#8e246d,stroke:#333,color:#fff
    style Q4 fill:#58264e,stroke:#333,color:#fff
    style Q5 fill:#dcf0d1,stroke:#333

    style DENY fill:#a63228,stroke:#333,color:#fff
    style NO_OPINION fill:#912671,stroke:#333,color:#fff
    style ALLOW fill:#2e5a3d,stroke:#333,color:#fff
```

#### Розуміння ефекту NoOpinion {#understanding-noopinion-effect}

Ефект NoOpinion корисний для винесення спільних попередніх умов із кількох умов Allow. Замість того, щоб повторювати ту саму попередню умову в кожній умові Allow, її можна вказати один раз як умову NoOpinion.

Наприклад, припустімо, потрібно дозволити певні операції лише тоді, коли простір імен має конкретну мітку. Без NoOpinion цю перевірку довелося б повторювати:

```yaml
conditionsMap:
  allowConditions:
  - id: allow-create-pods
    condition: "namespace.metadata.labels['team'] == 'platform' && object.spec.containers.size() <= 5"
    type: authorizer.kubernetes.io/cel
  - id: allow-create-deployments
    condition: "namespace.metadata.labels['team'] == 'platform' && object.spec.replicas <= 10"
    type: authorizer.kubernetes.io/cel
```

З NoOpinion спільну попередню умову можна винести окремо:

```yaml
conditionsMap:
  noOpinionConditions:
  - id: team-precondition
    condition: "namespace.metadata.labels['team'] != 'platform'"
    type: authorizer.kubernetes.io/cel
  allowConditions:
  - id: allow-create-pods
    condition: "object.spec.containers.size() <= 5"
    type: authorizer.kubernetes.io/cel
  - id: allow-create-deployments
    condition: "object.spec.replicas <= 10"
    type: authorizer.kubernetes.io/cel
```

Коли `namespace.metadata.labels['team'] != 'platform'`, умова NoOpinion обчислюється як `true`, тож цей авторизатор не має рішення (фактично це має пріоритет над усіма умовами Allow). Коли мітка має значення `platform`, умова NoOpinion обчислюється як `false` і ігнорується, а умови Allow обчислюються звичайним чином.

Такий підхід зрозуміліший і простіший у супроводі, особливо коли багато умов Allow мають спільну попередню умову.

#### Обробка помилок обчислення {#handling-evaluation-errors}

Авторизатор повідомляє `evaluationError`, якщо йому не вдалося обчислити умову. Типові причини: некоректний вираз, тайм-аут зовнішнього запиту або відсутні дані. На відміну від `reason` (див. приклад нижче), це поле змінює те, як API-сервер обробляє рішення:

| Рішення | Установлено `evaluationError` | Результат |
|---------|------------------------------|-----------|
| `Allow` | так | Запит продовжується. Помилка не показується клієнту. |
| `Deny` | так | Запит завершується з `500 Internal Server Error`, а не `403 Forbidden`. Причина відхилення (`reason`) клієнту не показується. |
| `NoOpinion` | так | Оцінювання продовжується для решти авторизаторів. Якщо один із них дозволяє або відхиляє запит, помилку відкинуто. Якщо жоден не приймає рішення, запит завершується з `500 Internal Server Error`. |

Авторизатор, який має повернути звичайний `403`, повинен повернути `Deny` із непорожнім `reason` і без `evaluationError`. Установлюйте `evaluationError` лише тоді, коли помилка справді свідчить про неповноту даних, про яку має знати оператор.

Ті самі правила застосовуються до умов, які API-сервер обчислює всередині процесу. У `ConditionsMap` умову з помилкою обробляють консервативно, ніби вона обчислилася як `true` для власного ефекту:

- помилка в записі `denyConditions` призводить до рішення `Deny`;
- помилка в записі `noOpinionConditions` призводить до рішення `NoOpinion`;
- помилка в записі `allowConditions` призводить до рішення `NoOpinion`, ніколи до `Allow`.

Оскільки групи ефектів розглядаються в порядку пріоритету, група з результатом `true` визначає результат, а решта умов не обчислюється. Тому про помилки в таких умовах, як у тій самій групі, так і в групі з нижчим пріоритетом, ніколи не повідомляють.

Вебхук, який повідомляє про невдале обчислення, повертає:

```yaml
apiVersion: authorization.k8s.io/v1alpha1
kind: AuthorizationConditionsReview
response:
  # Потрібно скопіювати з request.admissionRequest.uid.
  uid: 705ab4f5-6393-11e8-b7cc-42010a800002
  decision:
    type: NoOpinion
    noOpinion:
      reason: 'не вдалося обчислити умову "example.com/owner-match"'
      evaluationError: "не вдалося отримати доступ до зовнішньої бази політик: тайм-аут зʼєднання"
```

#### Повернення лише можливих рішень {#returning-only-possible-decisions}

Авторизатор має повертати лише рішення, можливі для умов, які йому доручили обчислити. Для `ConditionsMap` це означає:

- `NoOpinion` завжди дозволено;
- `Allow` дозволено лише тоді, коли мапа містить `allowConditions`;
- `Deny` дозволено лише тоді, коли мапа містить `denyConditions`.

API-сервер може уточнити рішення перед його надсиланням, наприклад, вилучивши умови, які вже обчислив як `false`. Тому авторизатор має визначати можливі результати за рішенням у `request.decision`, а не за рішенням, яке він сформував спочатку.

Якщо авторизатор повертає результат, який був неможливим, API-сервер відкидає його та завершує запит із найбільш суворим результатом, дозволеним умовами: `Deny`, якщо було можливе відхилення, інакше `NoOpinion`. Оскільки це також реєструється як помилка обчислення, таке захисне рішення `Deny` повертає `500 Internal Server Error`.

## Підвищення привілеїв через створення або редагування робочих навантажень {#privilege-escalation-via-pod-creation}

Користувачі, які можуть створювати/редагувати Podʼи в просторі імен, або безпосередньо, або через обʼєкт, що дозволяє опосередковане [управління робочими навантаженнями](/docs/concepts/architecture/controller/), можуть мати можливість підвищити свої привілеї в цьому просторі імен. Потенційні шляхи до підвищення привілеїв включають [розширення API](/docs/concepts/extend-kubernetes/#api-extensions) Kubernetes та повʼязані з ними {{< glossary_tooltip term_id="controller" text="контролери" >}}.

{{< caution >}}
Як адміністратор кластера, будьте обережні, надаючи доступ до створення або редагування робочих навантажень. Деякі деталі того, як вони можуть бути використані не за призначенням, задокументовані в [шляхах підвищення привілеїв](/docs/reference/access-authn-authz/authorization/#escalation-paths).
{{< /caution >}}

### Шляхи підвищення привілеїв {#escalation-paths}

Існують різні способи, за якими зловмисник або ненадійний користувач може отримати додаткові привілеї в межах простору імен, якщо ви дозволяєте їм запускати довільні Podʼи в цьому просторі імен:

- Монтування довільних Secretʼів в цьому просторі імен
  - Може бути використано для доступу до конфіденційної інформації, призначеної для інших робочих навантажень
  - Може бути використано для отримання токена службового облікового запису більш привілейованого ServiceAccount
- Використання довільних ServiceAccountʼів в цьому просторі імен
  - Може виконувати дії API Kubernetes як інше робоче навантаження (імперсонація)
  - Може виконувати будь-які привілейовані дії, які має цей ServiceAccount
- Монтування або використання ConfigMapʼів, призначених для інших робочих навантажень в цьому просторі імен
  - Може бути використано для отримання інформації, призначеної для інших робочих навантажень, такої як імена хостів баз даних.
- Монтування томів, призначених для інших робочих навантажень в цьому просторі імен
  - Може бути використано для отримання інформації, призначеної для інших робочих навантажень, та її зміни.

{{< caution >}}
Як системному адміністратору, вам слід бути обережними при розгортанні CustomResourceDefinition, що дозволяють користувачам вносити зміни у вищезазначених областях. Це може відкрити шляхи до підвищення привілеїв. Розгляньте наслідки такого роду змін, ухвалюючи рішення щодо засобів контролю авторизації.
{{< /caution >}}

## Перевірка доступу до API {#checking-api-access}

`kubectl` надає підкоманду `auth can-i` для швидкого запиту до рівня авторизації API. Команда використовує API `SelfSubjectAccessReview`, щоб визначити, чи може поточний користувач виконати вказану дію, і працює незалежно від режиму авторизації, який використовується.

```bash
kubectl auth can-i create deployments --namespace dev
```

Вивід подібний до цього:

```
yes
```

```shell
kubectl auth can-i create deployments --namespace prod
```

Вивід подібний до цього:

```
no
```

Адміністратори можуть поєднувати це з [імперсонацією користувача](/docs/reference/access-authn-authz/authentication/#user-impersonation), щоб визначити, які дії можуть виконувати інші користувачі.

```bash
kubectl auth can-i list secrets --namespace dev --as dave
```

Вивід подібний до цього:

```
no
```

Так само, щоб перевірити, чи може ServiceAccount з іменем `dev-sa` в Namespace `dev` отримати перелік Podʼів у Namespace `target`:

```bash
kubectl auth can-i list pods \
    --namespace target \
    --as system:serviceaccount:dev:dev-sa
```

Вивід подібний до цього:

```
yes
```

SelfSubjectAccessReview є частиною групи API `authorization.k8s.io`, яка надає доступ до авторизації API-сервера зовнішнім службам. Інші ресурси у цій групі включають:

SubjectAccessReview
: Перегляд доступу для будь-якого користувача, не лише поточного. Корисно для делегування рішень про авторизацію API-серверу. Наприклад, kubelet та API-сервери розширень використовують це для визначення доступу користувача до своїх власних API.

LocalSubjectAccessReview
: Подібно до SubjectAccessReview, але обмежено конкретним простором імен.

SelfSubjectRulesReview
: Перегляд, який повертає набір дій, які користувач може виконати в межах простору імен. Корисно для користувачів для швидкого узагальнення їх власного доступу, або для інтерфейсів користувача для приховування/відображення дій.

AuthorizationConditionsReview
: {{< feature-state feature_gate_name="ConditionalAuthorization" >}}
  Дозволяє обчислювати умови авторизації, повернуті умовними авторизаторами. API-сервер використовує його під час допуску, також його можуть викликати агреговані API-сервери.

Ці API можна опитати, створивши звичайні ресурси Kubernetes, де поле відповіді `status` поверненого обʼєкта є результатом запиту. Наприклад:

```bash
kubectl create -f - -o yaml << EOF
apiVersion: authorization.k8s.io/v1
kind: SelfSubjectAccessReview
spec:
  resourceAttributes:
    group: apps
    resource: deployments
    verb: create
    namespace: dev
EOF
```

Створений SelfSubjectAccessReview схожий на:

{{< highlight yaml "linenos=false,hl_lines=11-13" >}}
apiVersion: authorization.k8s.io/v1
kind: SelfSubjectAccessReview
metadata:
  creationTimestamp: null
spec:
  resourceAttributes:
    group: apps
    resource: deployments
    namespace: dev
    verb: create
status:
  allowed: true
  denied: false
{{< /highlight >}}

Коли ввімкнено функціональну можливість `ConditionalAuthorization`, можна запитати умовну авторизацію, задавши для `spec.authorizationOptions.handledDecisionTypes` типи умовних рішень у `SelfSubjectAccessReview`. Якщо авторизатор повертає умовну відповідь, статус містить поле `conditionalDecision` замість простого `allowed: true` або `denied: true`. Наприклад:

{{< highlight yaml "linenos=false,hl_lines=6-12 17-26" >}}
apiVersion: authorization.k8s.io/v1
kind: SelfSubjectAccessReview
metadata:
  creationTimestamp: null
spec:
  authorizationOptions:
    handledDecisionTypes:
    - Allow
    - Deny
    - NoOpinion
    - ConditionsMap
    - Union
  resourceAttributes:
    group: ""
    resource: persistentvolumeclaims
    verb: create
status:
  allowed: false
  conditionalDecision:
    type: ConditionsMap
    conditionsMap:
      allowConditions:
      - id: storage-class-restriction
        condition: object.spec.storageClassName == "dev"
        type: authorizer.kubernetes.io/cel
        description: "Користувач може створювати PersistentVolumeClaims лише зі значенням storageClassName 'dev'"
{{< /highlight >}}

Поле `conditionalDecision` повертається лише тоді, коли `handledDecisionTypes` містить умовні типи; інакше перевірка завершується безпечно з безумовним результатом, навіть якщо авторизатор повернув би умови. Це поле працює так само, як у [запитах на умовну авторизацію вебхука](/docs/reference/access-authn-authz/webhook/#conditional-authorization-requests), де описано повний набір правил.

`conditionalDecision` представляє впорядкований список наборів умов від різних авторизаторів. Кожен набір містить одну або кілька умов, які потрібно обчислити для фактичного обʼєкта запиту на етапі допуску.

Коли в ланцюжку налаштовано кілька авторизаторів за допомогою [AuthorizationConfiguration](#using-configuration-file-for-authorization), і принаймні один із них повертає умовне рішення, відповідь використовує `type: Union`, щоб показати дерево рішень усіх авторизаторів:

{{< highlight yaml "linenos=false,hl_lines=20-41" >}}
apiVersion: authorization.k8s.io/v1
kind: SubjectAccessReview
metadata:
  creationTimestamp: null
spec:
  resourceAttributes:
    group: ""
    resource: configmaps
    verb: create
    namespace: default
  authorizationOptions:
    handledDecisionTypes:
    - Allow
    - Deny
    - NoOpinion
    - ConditionsMap
    - Union
status:
  allowed: false
  conditionalDecision:
    type: Union
    union:
    - authorizerName: privileged-check.authorizer.kubernetes.io
      decision:
        type: NoOpinion
        noOpinion:
          reason: "не привілейований користувач"
    - authorizerName: allow.authorizer.kubernetes.io
      decision:
        type: ConditionsMap
        conditionsMap:
          allowConditions:
          - id: allow-safe-prefix
            condition: object.metadata.name.startsWith('safe-')
            type: authorizer.kubernetes.io/cel
            description: "дозволяти лише ConfigMap із префіксом safe-"
    - authorizerName: rbac.authorizer.kubernetes.io
      decision:
        type: NoOpinion
        noOpinion:
          reason: "немає відповідних правил RBAC"
{{< /highlight >}}

Масив `union` містить рішення кожного авторизатора в порядку їх налаштування в ланцюжку. Докладніше про обʼєднання цих рішень в остаточний вердикт див. у розділі [Обʼєднання рішень різних авторизаторів](#combining-decisions).

## {{% heading "whatsnext" %}} {#what-s-next}

* Щоб дізнатися більше про автентифікацію, перегляньте [Автентифікацію](/docs/reference/access-authn-authz/authentication/).
* Для отримання огляду, перегляньте [Керування доступом до API Kubernetes](/docs/concepts/security/controlling-access/).
* Щоб дізнатися більше про контроль допуску, перегляньте [Використання контролерів допуску](/docs/reference/access-authn-authz/admission-controllers/).
* Дізнайтеся більше про [Загальну мову виразів (CEL) у Kubernetes](/docs/reference/using-api/cel/).
