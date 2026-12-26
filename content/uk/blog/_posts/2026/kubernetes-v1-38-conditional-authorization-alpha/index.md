---
layout: blog
title: 'Kubernetes v1.38: Представляємо умовну авторизацію (альфа)'
draft: true
slug: kubernetes-v1-38-conditional-authorization-alpha
author: >
   [Lucas Käldström](https://github.com/luxas) (Amazon Web Services)
translator: >
   [Андрій Головін](https://github.com/Andygol)
---

Користувачі Kubernetes давно висловлювали бажання розширити Kubernetes RBAC селекторами міток і полів ([kubernetes/kubernetes#44703](https://github.com/kubernetes/kubernetes/issues/44703)) і просили проєкт забезпечити цілісніший інтерфейс політики контролю доступу ([kubernetes/kubernetes#118985](https://github.com/kubernetes/kubernetes/issues/118985)).

З появою умовної авторизації, яка в Kubernetes v1.38 досягла альфа-зрілості ([KEP-5681](https://www.kubernetes.dev/resources/keps/5681)), [SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/) повідомляє про крок до обох згаданих цілей. Натхненні функцією Typed Partial Evaluation проєкту CNCF [Cedar Policy](https://github.com/cedar-policy/cedar/), було визначено, що застосування техніки [часткової оцінки](https://en.wikipedia.org/wiki/Partial_evaluation) до потоку запитів сервера API Kubernetes може усунути технічні обмеження, про які йшлося в наведених вище обговореннях.

Без умовної авторизації виразність політик [авторизації Kubernetes](/docs/reference/access-authn-authz/authorization/) обмежена [метаданими запиту](/docs/reference/access-authn-authz/authorization/#request-attributes-used-in-authorization), наприклад: `lucas може створювати Pods`.

За допомогою умовної авторизації у Kubernetes v1.38 адміністратор може формулювати політики контролю доступу, які обмежують також форму нових і старих обʼєктів API для запиту на запис, що пройшов початкову фазу авторизації, наприклад так:

- Дозволити `lucas` **створювати** Podʼи, але лише Podʼи, контейнери яких налаштовані на запуск від імені користувача, відмінного від `root`.
- Дозволити `alice` **оновлювати** Deploymentʼи, але лише змінювати мітки обʼєкта Deployment (без інших полів).
- Дозволити `alice` **створювати** ConfigMapʼи в Namespace `team-a`, але лише коли назва дорівнює `webapp-config`.
  - Цей сценарій протягом років запитували й обговорювали в [kubernetes/kubernetes#54080](https://github.com/kubernetes/kubernetes/issues/54080), [kubernetes/kubernetes#80295](https://github.com/kubernetes/kubernetes/issues/80295) і [kubernetes/kubernetes#132213](https://github.com/kubernetes/kubernetes/issues/132213).
- Дозволити `bob` **створювати** або **оновлювати** PersistentVolumeClaimʼи, але лише обʼєкти PersistentVolumeClaim, поле `storageClassName` яких має значення `basic-ssd`.
- Дозволити `bob` **створювати** ResourceClaimʼи в Namespace `prod`, але лише з `adminAccess: false`.
  - У цьому сенсі умовна авторизація є узагальненням функції [Dynamic Resource Allocation (DRA) AdminAccess](https://www.kubernetes.dev/resources/keps/5018/).
- Дозволити контролеру лише додавати або вилучати власний [finalizer](/docs/concepts/overview/working-with-objects/finalizers/).

У цьому дописі розглядається:

1. як реалізувати такі сценарії;
2. міркування, які вплинули на проєктування;
3. як сьогодні можна спробувати функцію;
4. подальший план розробки цієї функції в SIG Auth і, найголовніше,
5. як долучитися до роботи з відгуками, ідеями та новою формою API.

Коли часу мало, ось стислий огляд допису:

- [Авторизатори Kubernetes](/docs/reference/access-authn-authz/authorization/#authorization-modules) тепер можуть повернути умовне рішення [`ConditionsMap` або `Union`](/docs/reference/kubernetes-api/definitions/subject-access-review-v1-authorization/#ConditionsAwareDecisionType) («це залежить від умови обʼєкта») на додачу до наявних рішень `Allow`, `Deny` і `NoOpinion`.
  - Для отримання додаткової інформації призначено розділ [Рішення авторизації](/docs/reference/access-authn-authz/authorization/#determine-whether-a-request-is-allowed-or-denied) в документації з авторизації.
- Умовна авторизація дає адміністратору змогу описати єдину політику контролю доступу для фаз авторизації й [контролю допуску](/docs/reference/access-authn-authz/admission-controllers/) в одній політиці.
- У Kubernetes v1.38 умовну авторизацію можна використовувати лише через [webhook-авторизатор](/docs/reference/access-authn-authz/webhook/) і лише для запитів на запис.
- Далі SIG Auth планує створити новий вбудований обʼєктно-орієнтований API авторизації з кодовою назвою «RBAC++», як сервіс сервера API Kubernetes (подібно до наявного [RBAC Kubernetes](/docs/reference/access-authn-authz/rbac/)).
  - SIG Auth чекає на відгуки щодо того, як він має виглядати. Канал [#sig-auth-authorizers-dev](https://kubernetes.slack.com/archives/C05EZFX1Z2L) у [Slack Kubernetes](https://slack.k8s.io/) або [зустрічі SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth#meetings) слугують місцем для обговорення.
- Для ознайомлення з функцією у відеоформаті можна переглянути останню частину [цієї доповіді KubeCon Atlanta 2025](https://youtu.be/JBM0PRyDaPs), [цієї доповіді KubeCon Amsterdam 2026](https://youtu.be/7aRWwlU_ewE) або [цієї доповіді KubeCon Salt Lake City 2026](https://youtu.be/lIVHcjLrCs4).

## Передумови: чому не Kubernetes RBAC + ValidatingAdmissionPolicy? {#background-why-not-kubernetes-rbac-validatingadmissionpolicy}

Для читача, знайомого з [Kubernetes RBAC](/docs/reference/access-authn-authz/rbac/) і [ValidatingAdmissionPolicy](/docs/reference/access-authn-authz/validating-admission-policy/), виникає запитання: «Це можна виразити комбінацією Kubernetes RBAC і правил ValidatingAdmissionPolicy. Чим це відрізняється?»

Це частково правильно, але такий підхід є тимчасовим обхідним рішенням для частини запитів користувачів, а не вирішенням фундаментальної проблеми.

Запит **write** до сервера API Kubernetes проходить наведені нижче [фази](/docs/concepts/security/controlling-access/) на високому рівні, як показано на рис. 1:

1. **[Автентифікація](/docs/reference/access-authn-authz/authentication/)**: на цій фазі визначається, ким є користувач, за іменем користувача, набором груп і додатковими метаданими користувача.
1. **[Авторизація](/docs/reference/access-authn-authz/authorization/)**: на цій фазі перевіряється, чи може цей користувач виконати такий запит до API, на основі даних користувача й лише метаданих запиту (група API, ресурс, Namespace, назва, селектори).
   - Kubernetes RBAC працює лише на цій фазі.
1. **Декодування корисного навантаження**: для запитів **create**, **update** і **patch** корисне навантаження запиту декодується й нормалізується.
1. **[Мутаційний допуск](/docs/reference/access-authn-authz/admission-controllers/#admission-control-phases)**: втулки допуску можуть змінювати поля обʼєкта запиту відповідно до різних політик.
1. **[Перевіряючий допуск](/docs/reference/access-authn-authz/admission-controllers/#admission-control-phases)**: втулки допуску перевіряють, чи відповідають правилам адміністратора кластера новий обʼєкт (корисне навантаження запиту) і старий обʼєкт API, що зберігся.
   - ValidatingAdmissionPolicy (VAP) або [webhookи перевіряючого допуску](/docs/reference/access-authn-authz/extensible-admission-controllers/) працюють лише на цій фазі.
1. **Зберігання**: якщо авторизатор і всі втулки допуску прийняли запит, запит на запис застосовується й записується в etcd.

Примітка: запит на читання пропускає фази 3–5 і тому переходить від авторизації безпосередньо до зберігання, де замість запису запитується обʼєкт.

{{< mermaid >}}
flowchart TD
    client([Запит]) -- "+ RequestInfo" --> authn
    authn["Автентифікація"] -- "+ UserInfo" --> authz
    authz["Авторизація"]
    authz -- "читання (get, list, watch)<br>пропустити декодування і допуск" --> storage
    authz -- "запис<br>(create, update, patch, delete, deletecollection)" --> decode
    decode["Декодування тіла запиту (якщо є)"] -- "+ новий/старий обʼєкт" --> mutating
    mutating["Мутаційний допуск"] --> validating
    validating["Перевіряючий допуск"] --> storage
    storage["Зберігання<br><i>etcd</i>"] --> ok([200])
    authn --> e401([401])
    authz --> e403([403])
    decode --> e400([400])
    mutating --> e4xx([4xx])
    validating --> e4xx
    %% приховані звʼязки (без обведення) тримають коди помилок в одному ряду
    e401 --- e403 --- e400 --- e4xx
    linkStyle 13,14,15 stroke:none,stroke-width:0

    classDef k8s fill:#326ce5,stroke:#fff,stroke-width:2px,color:#fff;
    classDef err fill:#fff,stroke:#d32f2f,stroke-width:2px,color:#d32f2f;
    classDef ok fill:#fff,stroke:#2e7d32,stroke-width:2px,color:#2e7d32;
    classDef plain fill:#fff,stroke:#000,stroke-width:1px,color:#000;
    class authn,authz,decode,mutating,validating,storage k8s;
    class e401,e403,e400,e4xx err;
    class ok ok;
    class client plain;
{{< /mermaid >}}

Схема 1. Запити на читання й запис на етапах сервера API та інформація, яку додає кожен етап.

Оскільки авторизатор Kubernetes RBAC може лише дозволяти, а перевіряючий контроль допуску лише забороняти, адміністратор спочатку мав _надмірно надати права_ за допомогою обʼєктів API RBAC, а потім створити політику заборони за допомогою ValidatingAdmissionPolicy, щоб компенсувати надмірне надання й отримати належну точну поведінку. Такий підхід має певні обмеження:

1. **Складність для адміністратора**: адміністратору доводиться створювати й розуміти чотири окремі обʼєкти API, звʼязки між ними та дві різні парадигми (спочатку Kubernetes RBAC, потім політики допуску за допомогою CEL).
   - В ідеалі адміністратор мав би визначити бажану політику контролю доступу один раз, а система сама реалізувала б її під капотом.
2. **Неатомарність**: оскільки потрібні кілька обʼєктів API, бажану політику неможливо застосувати атомарно. Тому адміністратор має спочатку застосувати політику заборони VAP, а після успішного застосування — правило дозволу RBAC, а видалення виконувати у зворотному порядку. Це запобігає ситуації, коли застосовується лише надто широке правило дозволу RBAC.
   - В ідеалі створення, оновлення й видалення самої політики контролю доступу мають бути атомарними — або повністю застосовуватися, або не застосовуватися взагалі.
3. **Зручність користування**: якщо користувач намагається зрозуміти свої права, `kubectl auth can-i` відповідає `yes`, хоча насправді користувач може записувати лише певні обʼєкти.
   - В ідеалі користувач мав би мати змогу переглянути умови, які обмежують його здатність виконувати запити певного типу.
4. **Відсутність підтримки читання**: ValidatingAdmissionPolicy (і втулки допуску загалом) застосовуються лише до запитів на запис. Вебhook-авторизатори Kubernetes можуть обмежувати запити на читання з часу появи [KEP-4601](https://www.kubernetes.dev/resources/keps/4601/), але не через вбудований API й не у формі, схожій на VAP.
   - В ідеалі політики контролю доступу для запису й читання мають бути єдиними, тобто якомога схожими одна на одну. Умовна авторизація охоплює запис; інформацію про читання подано [нижче](#limitations-and-future-work).

З огляду на ці вимоги користувачів, нижче розглядається рішення.

## Рішення: рішення авторизації з умовами {#solution-authorization-decisions-with-conditions}

Рішення цієї проблеми полягає в тому, щоб:

1. розширити набір рішень, які авторизатор може повернути серверу API Kubernetes, можливістю виразити _це залежить від умови обʼєкта_;
1. надати авторизатору гарантію від сервера API Kubernetes, що будь-яке умовне рішення авторизатора буде примусово перевірене втулком допуску `AuthorizationConditionsEnforcer` сервера API Kubernetes і має обчислитися як `Allow`, перш ніж відповідний запит API зможе завершитися; і
1. розширити інтерфейс авторизатора новим методом для оцінки повернутих умов (`EvaluateConditions`).

На Схемі 2 показано, як це розділяє оцінку єдиного рішення авторизації на два етапи для запиту на запис.

{{< mermaid >}}
flowchart TD
    authorizer["Авторизатор<br><i>наприклад, webhook</i>"]
    client([Запит]) -- "+ RequestInfo" --> authn
    authn["Автентифікація"] -- "+ UserInfo" --> authz
    authz["Авторизація"] <-. "часткова оцінка SubjectAccessReview<br>=> Allow / Deny / NoOpinion / Conditions" .-> authorizer
    authorizer <-. "AuthorizationConditionsReview, якщо не оцінюється всередині:<br>оцінити ConditionsAwareDecision<br>за новим/старим обʼєктом" .-> enforcer
    authz -- "+ ConditionsAwareDecision" --> decode
    decode["Декодування тіла запиту"] -- "+ новий/старий обʼєкт" --> mutating
    mutating["Мутаційний допуск"] --> enforcer
    subgraph validating [Перевіряючий допуск]
        enforcer["AuthorizationConditionsEnforcer"]
    end
    enforcer --> storage
    storage["Зберігання<br><i>etcd</i>"] --> ok([200])
    authn --> e401([401])
    authz --> e403a([403])
    enforcer --> e403b([403])
    %% приховані звʼязки (без обведення) тримають коди помилок в одному ряду
    e401 --- e403a --- e403b
    linkStyle 12,13 stroke:none,stroke-width:0

    style validating fill:#e8eefb,stroke:#326ce5,stroke-width:2px,color:#326ce5
    classDef k8s fill:#326ce5,stroke:#fff,stroke-width:2px,color:#fff;
    classDef ext fill:#fff,stroke:#2e7d32,stroke-width:2px,color:#000;
    classDef err fill:#fff,stroke:#d32f2f,stroke-width:2px,color:#d32f2f;
    classDef ok fill:#fff,stroke:#2e7d32,stroke-width:2px,color:#2e7d32;
    classDef plain fill:#fff,stroke:#000,stroke-width:1px,color:#000;
    class authn,authz,decode,mutating,enforcer,storage k8s;
    class authorizer ext;
    class e401,e403a,e403b err;
    class ok ok;
    class client plain;
{{< /mermaid >}}

Схема 2. Умовна авторизація: авторизатор повертає результат SubjectAccessReview, який містить [`ConditionsAwareDecision`](/docs/reference/kubernetes-api/definitions/conditions-aware-decision-v1-authorization/) на момент авторизації; втулок перевіряючого допуску AuthorizationConditionsEnforcer оцінює його за обʼєктами запитів на запис.

Авторизатор може реалізувати це через часткову оцінку, позначаючи дані, невідомі на момент авторизації (нові й старі обʼєкти API), як _невідомі_ під час оцінювання на момент авторизації. Загалом вирази, повʼязані лише з відомими даними, обчислюються звично, а вирази, повʼязані з невідомими даними, залишаються без змін. Вивід часткової оцінки булевого виразу є `true`, `false` або іншим (_залишковим_) виразом. Часткова оцінка підтримується, наприклад, у [Cedar Policy](https://cedarpolicy.com/blog/tpe), [CEL](https://pkg.go.dev/cel.dev/cel-go@v0.33.4/cel#PartialVars) і [OPA](https://www.openpolicyagent.org/docs/filtering/partial-evaluation). Функція умовної авторизації не привʼязана до одного формату, а працює з будь-яким механізмом авторизації.

Чиста ефективність полягає в тому, що адміністратори можуть описувати політики контролю доступу так, ніби всі дані вже доступні, не розбираючись у внутрішньому порядку появи різних даних. Нижче наведено приклад єдиної й атомарної політики дозволу, вираженої в CEL (де тут використовуються змінні, подібні до ValidatingAdmissionPolicy):

```cel
# Це ілюстративний приклад того, як могла б виглядати
# політика контролю доступу в CEL, якщо використати змінні
# та структуру, подібні до ValidatingAdmissionPolicy
request.verb in ["create", "update", "patch"] &&
request.apiGroup == "apps" &&
request.resource == "deployments" &&
request.apiVersion == "v1" &&
"engineers" in request.user.groups &&
object != null &&
!(has(object.spec.template.spec.hostNetwork) && object.spec.template.spec.hostNetwork)
```

Ця політика означає, що _користувачі з групи «engineers» можуть_ **створювати**, **оновлювати** або **змінювати патчем** `deployments`, _але лише коли поле `hostNetwork` вимкнено_. Цю політику позначено як `example.com/engineers-write-deployments-but-no-hostnetwork`.

Що станеться, коли інженерка `alice` спробує створити Deployment? За таких частково визначених даних на момент авторизації:

```yaml
request:
  verb: create
  apiGroup: apps
  resource: deployments
  apiVersion: v1
  user:
    name: alice
    groups:
    - engineers
    - team-a
# на момент авторизації object невідомий
```

зразок політики контролю доступу у форматі CEL частково обчислиться до:

```cel
object != null && !(has(object.spec.template.spec.hostNetwork) && object.spec.template.spec.hostNetwork)
```

оскільки всі інші члени обчислилися як `true`.

Це спрощений вираз стає умовою, повернутою як умовне рішення серверу API Kubernetes. Сервер API Kubernetes потім знає, що якщо повернута умова обчислиться як true пізніше, коли змінна `object` стане відомою, запиту можна буде надати авторизацію.

Отже, сервер API зберігає умовне рішення в контексті запиту, продовжує ланцюжок запиту (декодування корисного навантаження й мутаційний допуск), а потім викликає втулок перевіряючого допуску `AuthorizationConditionsEnforcer`, щоб передати авторизатору його новий метод `EvaluateConditions`.

Для webhook-авторизатора це відповідає [API AuthorizationConditionsReview](/docs/reference/kubernetes-api/definitions/authorization-conditions-review-v1alpha1-authorization/#AuthorizationConditionsReview). Як оптимізація сервер API може підтримувати оцінку деяких відомих типів умов (наприклад, CEL із типом `authorizer.kubernetes.io/cel`), тобто в деяких випадках додатковий webhook не знадобиться.

Якщо умовне рішення разом із повним набором даних, доступних на момент перевіряючого допуску, обчислюється як `Allow`, запит переходить до зберігання; інакше запит відхиляється з кодом `403 Forbidden`.

### Запити, які не можуть отримати дозвіл, відхиляються рано {#requests-that-cannot-become-allowed-are-denied-early}

Нижче наведено запит API з такими атрибутами:

```yaml
request:
  verb: create
  apiGroup: apps
  resource: deployments
  apiVersion: v1
  user:
    name: bob
    groups:
    - notrelevant
```

Його часткова оцінка дасть:

```cel
true &&
true &&
true &&
true &&
false &&
object != null &&
!(has(object.spec.template.spec.hostNetwork) && object.spec.template.spec.hostNetwork)
```

що у звичайній семантиці CEL можна спростити до `false`.

Це означає, що навіть якщо політика контролю доступу була умовною щодо обʼєкта, у цьому випадку результат завжди є `false`, незалежно від `object`. У такому разі авторизатор має повернути рішення `NoOpinion` замість умовного, оскільки жодна політика дозволу не збіглася.

Подібним за духом є правило сервера API Kubernetes відхиляти під час фази авторизації запити, які є умовними, але не можуть отримати дозвіл. Таке буває, наприклад, якщо всі авторизатори повертають лише умовні заборони або `NoOpinion`. Це допомагає серверу API Kubernetes захистити власні ресурси й не витрачати CPU та RAM на декодування потенційно шкідливого й великого корисного навантаження запиту.

### Показ умов у (Self)SubjectAccessReview {#surfacing-the-conditions-in-selfsubjectaccessreview}

Раніше було зазначено, що в ідеалі користувач має мати змогу переглянути умови, які обмежують його права під час виконання запиту певного типу. Умовна авторизація тепер показує це через API [SubjectAccessReview](/docs/reference/kubernetes-api/definitions/subject-access-review-v1-authorization/) і [SelfSubjectAccessReview](/docs/reference/kubernetes-api/definitions/self-subject-access-review-v1-authorization/), які [дозволяють користувачам і адміністраторам перевіряти доступ до API](/docs/reference/access-authn-authz/authorization/#checking-api-access).

Показ цієї інформації в `kubectl auth can-i` ще не реалізовано, але заплановано для наступної фази впровадження. Натомість ця інформація видима в API, коли ввімкнено функціональну можливість `ConditionalAuthorization`.

Тим часом можна скористатися `kubectl create` так:

```sh
kubectl create -f can-alice-create-deployments.yaml -oyaml
```

Наприклад, із таким запитом SubjectAccessReview:

```yaml
# can-alice-create-deployments.yaml
# Описує: чи може користувач alice із групами [engineers, team-a]
# створювати обʼєкти apps/deployments версії v1?
apiVersion: authorization.k8s.io/v1
kind: SubjectAccessReview
spec:
  user: alice
  groups:
  - engineers
  - team-a
  resourceAttributes:
    verb: create
    group: apps
    resource: deployments
    version: v1
  # Клієнт SubjectAccessReview оголошує підтримку умовних рішень
  authorizationOptions:
    handledDecisionTypes: [Allow, Deny, NoOpinion, ConditionsMap, Union]

```

Якщо сервер API і kubectl працюють на Kubernetes v1.38 і налаштовані за допомогою наведеної вище прикладної політики, у результаті команди `kubectl create` має зʼявитися таке:

```yaml
apiVersion: authorization.k8s.io/v1
kind: SubjectAccessReview
# spec такий самий, як і на вході
status:
  conditionalDecision:
    type: ConditionsMap
    conditionsMap:
      allowConditions:
      - id: example.com/engineers-write-deployments-but-no-hostnetwork
        condition: 'object != null && !(has(object.spec.template.spec.hostNetwork) && object.spec.template.spec.hostNetwork)'
        type: authorizer.kubernetes.io/cel # Відомий тип умов для CEL
```

## Як спробувати {#try-it-out}

Наразі лише [webhook-авторизатор](/docs/reference/access-authn-authz/webhook/) у Kubernetes підтримує повернення умов. Детальнішу інформацію про функцію умовної авторизації та способи її застосування можна знайти в документації [webhook-авторизатора](/docs/reference/access-authn-authz/webhook/) або в [загальній документації з авторизації](/docs/reference/access-authn-authz/authorization/). Очікується, що з часом кількість авторизаторів із підтримкою умовної авторизації зросте.

Наразі це означає, що функцію можна спробувати, наприклад, у кластері [kind](https://kind.sigs.k8s.io/) або в будь-якому середовищі, де можна налаштовувати авторизатори (щоправда, у керованих пропозиціях Kubernetes хмарних провайдерів це зазвичай неможливо). Функціональну можливість `ConditionalAuthorization` у kube-apiserver слід увімкнути (альфа, типово вимкнено у v1.38); втулок допуску `AuthorizationConditionsEnforcer` тоді активується автоматично, якщо його не вимкнено окремо.

Рік тому під час створення прототипу цих ідей і написання [KEP](https://www.kubernetes.dev/resources/keps/5681) було реалізовано зразок умовного авторизатора [`kubernetes-cedar-authorizer`] для Kubernetes із використанням [Cedar Policy](https://github.com/cedar-policy/cedar/), проєкту Пісочниці CNCF. Cedar Policy — це мова й механізм авторизації — бібліотека, яку можна використовувати для спрощення реалізації контролю доступу в застосунках. Вона підтримує контроль доступу на основі атрибутів, ролей і звʼязків (ABAC, RBAC і ReBAC), розроблена для швидкого й безпечного виконання та надає розширені можливості [запитів до політик](https://cedarpolicy.com/blog/tpe) і [аналізу політик](https://cedarpolicy.com/blog/introducing-cedar-analysis), які допомагають перевірити, чи справді політики реалізують бажаний результат. (Застереження: автор допису є супровідником проєкту Cedar Policy.)

Під час роботи в [Upbound](https://www.upbound.io/) із січня 2024 року до серпня 2026 року було виконано більшу частину проєктування й реалізації KEP і репозиторію [`kubernetes-cedar-authorizer`] для умовної авторизації. Upbound заслуговує подяки за виділений час для участі в цих зусиллях upstream і за пожертвування проєкту [`kubernetes-cedar-authorizer`] CNCF як частини проєкту Cedar Policy.

У вересні 2026 року автор допису приєднався до AWS, де продовжить внесок у відкритий вихідний код у цій сфері. Тепер, коли Kubernetes підтримує умовну авторизацію, можна відновити роботу над інтеграцією `kubernetes-cedar-authorizer`, щоб перевести проєкт із поточного стану концептуального прототипу в готове до виробничого використання рішення, на яке може покладатися екосистема. Також очікується співпраця з Kyverno та іншими учасниками спільноти, які прагнуть [реалізувати умовну авторизацію](https://github.com/kyverno/kyverno/issues/15778).

Наразі з використанням Cedar і проєкту `kubernetes-cedar-authorizer` адміністратор може визначити згадану вище політику єдино й атомарно так:

```cedar
permit(
  principal is k8s::User,
  action in [k8s::Action::"create", k8s::Action::"update", k8s::Action::"patch"],
  resource is apps::deployments
) when {
  principal.groups.contains("engineers") &&
  resource has request.v1.spec.template.spec &&
  !(resource.request.v1.spec.template.spec has hostNetwork && resource.request.v1.spec.template.spec.hostNetwork)
};
```

Функцію можна спробувати вже сьогодні, скориставшись посібником зі швидкого запуску в README [`kubernetes-cedar-authorizer`] або створивши власний умовний авторизатор.

{{< alert color="caution" title="Обережно" >}}
Хоча ядро механізму авторизації Cedar стабільне й готове до виробничого використання, репозиторій [`kubernetes-cedar-authorizer`] на момент написання є **експериментальним** концептуальним втіленням умовної авторизації. Передбачено розвивати його в готове до виробничого використання рішення (з урахуванням відгуків користувачів) паралельно зі зрілістю самої функції умовної авторизації. [Ядро Cedar](https://github.com/cedar-policy/cedar/) або його мовні привʼязки можна використовувати у виробництві, але [`kubernetes-cedar-authorizer`] слід використовувати в виробництві лише після загальнодоступного випуску цього репозиторію.
{{< /alert >}}

### Дослідження із формальної перевірки {#explorations-using-formal-verification}

Важливо реалізувати механізм контролю доступу правильно. Будь-яка помилка може мати серйозні наслідки: повернення `Deny`, коли слід повернути `Allow`, призведе до проблеми доступності, а повернення `Allow`, коли слід повернути `Deny` — до проблеми безпеки. Які техніки доступні для підвищення впевненості в коректності? Стандартними методами є модульні й інтеграційні тестування, а також [перевірка на основі властивостей і формальна перевірка] можуть допомогти.

Щоб служити надійним будівельним блоком решті екосистеми хмарних технологій, [Cedar формально перевірено мовою доказів Lean].

Через складність реалізації й проєктування функції умовної авторизації в Kubernetes досліджується, чи можна застосувати уроки формальної перевірки Cedar для підвищення впевненості в коректності реалізації цієї функції Kubernetes. Робота ще на ранній стадії, тому зацікавлені учасники можуть долучитися до обговорення.

В ідеалі автор допису й інші розробники умовних авторизаторів могли б довести наскрізну коректність реалізації (за мінімально можливими припущеннями) для частини Kubernetes і для певного авторизатора, наприклад `kubernetes-cedar-authorizer` (який, у свою чергу, може спиратися на доведення коректності Cedar у Lean). Зусилля з формалізації вже виявилися цінними: [неочевидна помилка коректності вже виявлена](https://github.com/kubernetes/kubernetes/issues/144957) (її буде виправлено у Kubernetes v1.39 і можливо в пізнішому виправному випуску v1.38.x). Stefan Schimanski і автор допису [виступлять про ці теми на KubeCon Barcelona](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/program/schedule/?id=1355133). На конференції або у Slack можна докладніше обговорити ці роботи.

[`kubernetes-cedar-authorizer`]: https://github.com/cedar-policy/kubernetes-cedar-authorizer
[перевірка на основі властивостей і формальна перевірка]: https://dl.acm.org/doi/10.1145/3663529.3663854
[Cedar формально перевірено мовою доказів Lean]: https://lean-lang.org/use-cases/cedar/

## Обмеження й подальша робота {#limitations-and-future-work}

У Kubernetes v1.38 умовна авторизація має такі обмеження:

- Сервер API Kubernetes примусово перевіряє умови лише для запитів на запис.
  - Проте функцію авторизації з селекторами ([KEP-4601](https://www.kubernetes.dev/resources/keps/4601/)) і [автоматизоване міркування](https://dl.acm.org/doi/10.1145/3649835) можна поєднати, щоб створити реалізацію авторизатора, яка [єдино захищає запити на читання](https://github.com/luxas/research#usable-access-control-in-cloud-management-systems) на основі селекторів міток і/або полів, як запитано в [kubernetes/kubernetes#44703](https://github.com/kubernetes/kubernetes/issues/44703).
  - Практично це означає, що авторизатори вже можуть підтримувати політики виду: _alice може_ **створювати**, **переглядати список**, **watch**, **оновлювати** і **видаляти** Secrets _із міткою_ `owner=alice`.
  - Авторизація на основі селекторів міток і/або полів доступна для webhook-авторизаторів із Kubernetes v1.34, коли [KEP-4601](https://www.kubernetes.dev/resources/keps/4601/) став загальнодоступним. Але тепер, коли умовна авторизація охоплює шлях запису, досвід створення політик для читання й запису може обʼєднатися.
  - У майбутньому, якщо Kubernetes [додасть єдиний формат селекторів](https://github.com/kubernetes/kubernetes/issues/128154), умовні авторизатори могли б повернути його у формі, зрозумілій кожному клієнту, щоб він дізнавався про власні права й застосовував відповідний селектор. Докладніше це описано в [додатку B](https://www.kubernetes.dev/resources/keps/5681/#appendix-b-future-addition-sketch-conditional-reads) KEP.
- Сервер API Kubernetes не надає API `AuthorizationConditionsReview`, тому рішення умовної авторизації ще повністю не поширюються на [агреговані сервери API](/docs/concepts/extend-kubernetes/api-extension/apiserver-aggregation/).
- Доки `kubectl` не підтримуватиме відображення умов, `kubectl auth can-i` показуватиме `no` для запиту, який дозволений лише умовно.
- Лише запити connect із HTTP-діями `POST`, `PUT`, `PATCH` або `DELETE` класифікуються як чутливі до умов, хоча технічно можливо дозволити й `GET` для підключуваних ресурсів, як-от `nodes/proxy`.
  - Це дозволило б, наприклад, агенту вузла через проксі `kube-apiserver` отримувати доступ до точки доступу `/pods` API `kubelet` того самого вузла, на якому працює агент, але лише в режимі читання (зокрема без можливості `exec`).
  - Така політика узагальнює функцію [дробного авторизування API kubelet](https://www.kubernetes.dev/resources/keps/2862/), а водночас привʼязує агента вузла (зазвичай розгорнутого як DaemonSet) до конкретного вузла, на якому він запланований.
- Єдина підтримка метрик — нова мітка результату `conditional` на наявних метриках авторизації. Метрик для оцінки умов ще немає.

## Наступна зупинка: формування RBAC++ {#next-stop-help-shape-rbac}

Умовна авторизація має [альфа](/docs/reference/using-api/#api-versioning) зрілість і у Kubernetes v1.38 типово вимкнена. Щоб використовувати її, потрібно явно ввімкнути.

Дякуємо всім, хто долучався до розробки цієї функції, зокрема в такому алфавітному порядку:

- David Eads, Red Hat
- Evan Hearne, Red Hat
- Jordan Liggitt, Google
- Micah Hausler, AWS
- Mo Khan, Microsoft
- Standa Láznička, Microsoft
- Tim Bannister

Далі SIG Auth має намір запропонувати спільноті основний API Kubernetes, який реалізує умовну авторизацію під капотом не лише для webhook-авторизаторів. Цей проєкт має кодову назву «RBAC++». [Ця доповідь KubeCon Salt Lake City 2026](https://youtu.be/lIVHcjLrCs4) знайомить із умовною авторизацією, наступними кроками та способами долучитися.

**Двері відчинені для всіх**, щоб запропонувати форми API для цього проєкту. Учасники з пропозиціями чи ідеями можуть виступити на [двотижневій зустрічі SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/) і додати себе до [порядку денного зустрічі](https://docs.google.com/document/d/1BiW9kcQYDeMtaItFMz5qG1XdCd5jNeJcQMRdb3UORdI/edit?tab=t.0#heading=h.ucn6b5acqauf). Також можна надіслати повідомлення в канал [#sig-auth-authorizers-dev](https://kubernetes.slack.com/archives/C05EZFX1Z2L) у [Slack Kubernetes](https://slack.k8s.io/).

Зацікавлені розробники можуть долучитися до розробки прикладної реалізації умовного авторизатора [`kubernetes-cedar-authorizer`] із Cedar через канал [#cedar-general](https://cloud-native.slack.com/archives/C0AQXC9M4G1) у Slack CNCF і щотижневі зустрічі спільноти (запрошення надсилаються через список розсилки [cedar-policy-group@lists.cncf.io](https://lists.cncf.io/g/cedar-policy-general)).

Які думки викликає ця функція Kubernetes? Як її можна використовувати? Чого бракує? Яким має бути вигляд авторизації Kubernetes із дозволами на рівні обʼєктів? Відгуки слід надсилати до SIG Auth, дякуємо!
