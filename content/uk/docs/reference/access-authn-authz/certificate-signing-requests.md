---
title: Сертифікати та запити на їх підписання
api_metadata:
- apiVersion: "certificates.k8s.io/v1"
  kind: "CertificateSigningRequest"
  override_link_text: "CSR v1"
- apiVersion: "certificates.k8s.io/v1"
  kind: "PodCertificateRequest"
- apiVersion: "certificates.k8s.io/v1"
  kind: "ClusterTrustBundle"
content_type: concept
weight: 60
---

<!-- overview -->

API сертифікатів і наборів довіри Kubernetes дають змогу автоматизувати надання облікових даних [X.509](https://www.itu.int/rec/T-REC-X.509), надаючи клієнтам Kubernetes API програмний інтерфейс для запиту й отримання X.509 {{< glossary_tooltip term_id="certificate" text="сертифікатів" >}} від центру сертифікації (CA).

Також є підтримка розподілу [наборів довіри](#cluster-trust-bundles).

<!-- body -->

## Запити на підписання сертифікатів {#certificate-signing-requests}

{{< feature-state for_k8s_version="v1.19" state="stable" >}}

Ресурс [CertificateSigningRequest](/docs/reference/kubernetes-api/authentication-resources/certificate-signing-request-v1/) (CSR) використовують, щоб запросити підписання сертифіката зазначеним підписувачем; перед підписанням запит можна схвалити або відхилити.

### Процес підписання запиту {#request-signing-process}

Ресурс типу CertificateSigningRequest дає змогу клієнту запросити видачу сертифіката X.509 на основі запиту на підписання. Обʼєкт CertificateSigningRequest містить PEM-кодований запит PKCS#10 у полі `spec.request`. Підписувача (одержувача запиту) вказують у полі `spec.signerName`. Починаючи з версії API `certificates.k8s.io/v1`, ключ `spec.signerName` є обовʼязковим. У Kubernetes v1.22 та пізніших версіях клієнти можуть за бажанням встановити поле `spec.expirationSeconds`, щоб запросити певний термін дії виданого сертифіката. Мінімальне допустиме значення для цього поля — `600`, тобто десять хвилин.

Після створення CertificateSigningRequest його потрібно схвалити, перш ніж підписувач зможе його підписати. Залежно від вибраного підписувача запит може автоматично схвалити {{< glossary_tooltip text="контролер" term_id="controller" >}}. Інакше CertificateSigningRequest потрібно схвалити вручну через REST API (або client-go) чи командою `kubectl certificate approve`. Так само запит можна відхилити, щоб повідомити налаштованому підписувачу, що він не повинен його підписувати.

Для схвалених запитів наступним кроком є підписання сертифіката. Відповідний контролер підписування спочатку перевіряє умови підписання, а потім створює сертифікат. Після цього він оновлює обʼєкт CertificateSigningRequest, зберігаючи сертифікат у полі `status.certificate`. Це поле може бути порожнім або містити сертифікат X.509 у форматі PEM; воно залишається порожнім, доки підписувач не запише в нього сертифікат.

Після заповнення поля `status.certificate` запит вважається завершеним, і клієнти можуть отримати PEM-дані підписаного сертифіката з ресурсу CertificateSigningRequest. Підписувачі також можуть відхилити запит на підписання, якщо умови схвалення не виконано.

Щоб у кластері не накопичувалися застарілі ресурси CertificateSigningRequest, періодично запускається збирач сміття. Він видаляє запити, стан яких не змінювався протягом певного часу:

* Схвалені запити: автоматично видаляються після 1 години
* Відхилені запити: автоматично видаляються після 1 години
* Невдалі запити: автоматично видаляються після 1 години
* Запити в очікуванні: автоматично видаляються після 24 годин
* Усі запити: автоматично видаляються після завершення терміну дії виданого сертифіката

### Авторизація підписання сертифікатів {#authorization}

Щоб створювати запити на підписання сертифіката й отримувати будь-який CSR:

* Дієслова: `create`, `get`, `list`, `watch`, група: `certificates.k8s.io`, ресурс: `certificatesigningrequests`

Наприклад:

{{% code_sample file="access/certificate-signing-request/clusterrole-create.yaml" %}}

Щоб схвалювати запити на підписання сертифіката:

* Дієслова: `get`, `list`, `watch`, група: `certificates.k8s.io`, ресурс: `certificatesigningrequests`
* Дієслова: `update`, група: `certificates.k8s.io`, ресурс: `certificatesigningrequests/approval`
* Дієслова: `approve`, група: `certificates.k8s.io`, ресурс: `signers`, resourceName: `<signerNameDomain>/<signerNamePath>` або `<signerNameDomain>/*`

Наприклад:

{{% code_sample file="access/certificate-signing-request/clusterrole-approve.yaml" %}}

Щоб підписувати запити на підписання сертифіката:

* Дієслова: `get`, `list`, `watch`, група: `certificates.k8s.io`, ресурс: `certificatesigningrequests`
* Дієслова: `update`, група: `certificates.k8s.io`, ресурс: `certificatesigningrequests/status`
* Дієслова: `sign`, група: `certificates.k8s.io`, ресурс: `signers`, resourceName: `<signerNameDomain>/<signerNamePath>` або `<signerNameDomain>/*`

{{% code_sample file="access/certificate-signing-request/clusterrole-sign.yaml" %}}

## Підписувачі {#signers}

Підписувач — це абстракція сутності або сутностей, які можуть підписувати або вже підписали сертифікат.

Будь-який підписувач, який доступний за межами конкретного кластера, повинен надавати інформацію про те, як працює підписувач, щоб споживачі могли зрозуміти, що це означає для CertificateSigningRequests та (якщо це увімкнено) [ClusterTrustBundles](#cluster-trust-bundles). Це охоплює:

1. **Розподіл довіри**: як розподіляються якорі довіри (CA-сертифікати або набори сертифікатів).
2. **Дозволені субʼєкти**: будь-які обмеження та поведінка, коли запитано недопустимий субʼєкт.
3. **Дозволені розширення X.509**: зокрема IP-, DNS-, Email- і URI subjectAltName, а також поведінка, коли запитано недопустиме розширення.
4. **Дозволене та розширене використання ключів**: будь-які обмеження та поведінка, коли CSR містить використання ключа, не дозволене підписувачем.
5. **Термін дії сертифіката**: чи його визначає підписувач, чи може налаштувати адміністратор, чи задає поле `spec.expirationSeconds` CSR тощо, а також поведінка, коли термін дії, визначений підписувачем, відрізняється від значення поля `spec.expirationSeconds` CSR.
6. **Дозвіл / заборона біта CA**: а також поведінка, якщо CSR запитує сертифікат CA, але підписувач не дозволяє встановити біт CA.

Зазвичай поле `status.certificate` обʼєкта CertificateSigningRequest містить один PEM-кодований сертифікат X.509, як тільки CSR схвалено, і сертифікат видається. Деякі підписувачі зберігають кілька сертифікатів у полі `status.certificate`. У цьому випадку документація для підписувача повинна вказувати значення додаткових сертифікатів; наприклад, це може бути сертифікат плюс проміжні сертифікати, які представляються під час рукостискання TLS.

Якщо ви хочете зробити _якір довіри_ (кореневий сертифікат) доступним, це слід зробити окремо від CertificateSigningRequest та його поля `status.certificate`. Наприклад, ви можете використовувати ClusterTrustBundle.

Формат запиту на підписання PKCS#10 не має стандартного механізму для задання терміну дії сертифіката. Термін дії задається полем `spec.expirationSeconds` обʼєкта CSR. Якщо `spec.expirationSeconds` не задано, вбудовані підписувачі використовують типове значення параметра конфігурації `ClusterSigningDuration` (прапорець командного рядка `--cluster-signing-duration` для kube-controller-manager), яке становить 1 рік. Якщо `spec.expirationSeconds` задано, використовується менше зі значень `spec.expirationSeconds` і `ClusterSigningDuration`.

{{< note >}}
Поле `spec.expirationSeconds` було додано в Kubernetes v1.22. У попередніх версіях Kubernetes це поле не враховується. API-сервери Kubernetes до v1.22 будуть мовчки видаляти це поле при створенні обʼєкта.
{{< /note >}}

### Підписувачі Kubernetes {#kubernetes-signers}

Kubernetes надає вбудовані підписувачі для підпису сертифікатів, кожен з яких має широко відоме імʼя підписувача `signerName`:

1. `kubernetes.io/kube-apiserver-client`: підписує сертифікати, які API-сервер вважатиме клієнтськими. `kube-controller-manager` ніколи не схвалює такі запити автоматично (див. {{< glossary_tooltip term_id="kube-controller-manager" >}}).
   1. Розподіл довіри: підписані сертифікати мають вважатись клієнтськими сертифікатами для доступу до API-сервера. Набір ЦС не поширюється жодним іншим способом.
   2. Дозволені субʼєкти: обмежень немає, але ті, хто схвалює запити або підписує сертифікати, можуть їх відхилити. Субʼєкти на кшталт користувачів і груп з правами адміністратора кластера відрізняються в різних дистрибутивах та інсталяціях, тому перед схваленням і підписанням їх потрібно додатково перевіряти. Втулок допуску `CertificateSubjectRestriction` типово увімкнений, щоб обмежити `system:masters`, але в кластері часто є й інші субʼєкти з правами адміністратора кластера.
   3. Дозволені розширення x509: враховують subjectAltNames та використання ключів, відкидаючи інші розширення.
   4. Використання дозволених ключів: мають включати `["client auth"]`. Не мають містити використання ключів поза `["digital signature", "key encipherment", "client auth"]`.
   5. Термін дії сертифіката: у реалізації цього підписувача в kube-controller-manager він дорівнює меншому зі значень `--cluster-signing-duration` та `spec.expirationSeconds` обʼєкта CSR, якщо це поле задано.
   6. Біт ЦС дозволено / заборонено: не дозволяється.

2. `kubernetes.io/kube-apiserver-client-kubelet`: підписує сертифікати клієнтів, які API-сервер вважатиме клієнтськими. `kube-controller-manager` може схвалювати такі запити автоматично (див. {{< glossary_tooltip term_id="kube-controller-manager" >}}).
   1. Розподіл довіри: підписані сертифікати мають вважатись клієнтськими сертифікатами для доступу до API-сервера. Набір ЦС не поширюється жодним іншим способом.
   2. Дозволені субʼєкти: організації мають дорівнювати `["system:nodes"]`, а загальне імʼя — "`system:node:${NODE_NAME}`".
   3. Дозволені розширення X.509: враховують розширення використання ключів, забороняють subjectAltName та відкидають інші розширення.
   4. Дозволені використання ключів: `["key encipherment", "digital signature", "client auth"]` або `["digital signature", "client auth"]`.
   5. Термін дії сертифіката: у реалізації цього підписувача в kube-controller-manager він дорівнює меншому зі значень `--cluster-signing-duration` та `spec.expirationSeconds` обʼєкта CSR, якщо це поле задано.
   6. Біт ЦС дозволено / заборонено: не дозволяється.

3. `kubernetes.io/kubelet-serving`: підписує сертифікати сервера kubelet, які API-сервер вважатиме дійсними для підключення до kubelet, але не надає інших гарантій. `kube-controller-manager` ніколи не схвалює такі запити автоматично (див. {{< glossary_tooltip term_id="kube-controller-manager" >}}).
   1. Розподіл довіри: підписані сертифікати мають вважатись API сервером дійсними для обробки зʼєднань з kubelet. Набір ЦС не поширюється жодним іншим способом.
   2. Дозволені субʼєкти: організації мають дорівнювати `["system:nodes"]`, а загальне імʼя — "`system:node:${NODE_NAME}`".
   3. Дозволені розширення X.509: враховують розширення використання ключів і subjectAltName (DNSName/IPAddress), забороняють EmailAddress та URI subjectAltName, відкидають інші розширення. Має бути принаймні один DNS- або IP subjectAltName.
   4. Дозволені використання ключів: `["key encipherment", "digital signature", "server auth"]` або `["digital signature", "server auth"]`.
   5. Термін дії сертифіката: у реалізації цього підписувача в kube-controller-manager він дорівнює меншому зі значень `--cluster-signing-duration` та `spec.expirationSeconds` обʼєкта CSR, якщо це поле задано.
   6. Біт ЦС дозволено / заборонено: не дозволяється.

4. `kubernetes.io/legacy-unknown`: не має гарантій довіри взагалі. Деякі сторонні дистрибутиви Kubernetes можуть використовувати сертифікати клієнтів, підписані ним. Стабільний API CertificateSigningRequest (версії `certificates.k8s.io/v1` та пізніше) не дозволяють встановлювати `signerName` на `kubernetes.io/legacy-unknown`. Ніколи автоматично не затверджується {{< glossary_tooltip term_id="kube-controller-manager" >}}.
   1. Розподіл довіри: Немає. Для цього підписувача не існує стандартної довіри або розподілу в кластері Kubernetes.
   2. Дозволені субʼєкти: будь-які
   3. Дозволені розширення x509: враховуються subjectAltNames та використання ключів, відкидаються інші розширення.
   4. Дозволені використання ключів: будь-які
   5. Термін дії сертифіката: у реалізації цього підписувача в kube-controller-manager він дорівнює меншому зі значень `--cluster-signing-duration` та `spec.expirationSeconds` обʼєкта CSR, якщо це поле задано.
   6. Біт ЦС дозволено / заборонено: не дозволяється.

5. `kubernetes.io/kube-apiserver-serving`: підписує сертифікати, які можуть використовуватися для перевірки сертифікатів kube-apiserver. Підписання та затвердження обробляються поза kube-controller-manager.
    {{< feature-state feature_gate_name="ClusterTrustBundle" >}}
    1. Розподіл довіри: підписані сертифікати використовуються kube-apiserver для серверної TLS автентифікації. Пакет CA розповсюджується за допомогою обʼєкта ClusterTrustBundle, який можна ідентифікувати за імʼям підписувача `kubernetes.io/kube-apiserver-serving`.
    2. Дозволені субʼєкти — "Subject" сам по собі застарів для серверної TLS автентифікації відповідно до RFC2818. Однак він все ще повинен дотримуватися тих самих правил для DNS/IP {{< glossary_tooltip text="SANs" term_id="san" >}} з розділу "Дозволені розширення x509" нижче.
    3. Дозволені розширення x509 — враховуються subjectAltName та розширення використання ключів. Повинен бути присутній принаймні один DNS або IP subjectAltName. SAN DNS/IP сертифікатів повинні вирішуватися/вказувати на імʼя хоста/IP kube-apiserver.
    4. Дозволені використання ключів — ["key encipherment", "digital signature", "server auth"] або ["digital signature", "server auth"].
    5. Термін дії сертифіката — рекомендований максимум становить 30 днів.
    6. Біт ЦС дозволено/заборонено — не рекомендується проєктом Kubernetes.

{{< note >}}
Поле `spec.expirationSeconds` було додано в Kubernetes v1.22. Раніші версії Kubernetes не враховували це поле. API-сервери Kubernetes до v1.22 будуть мовчки видаляти це поле під час створення обʼєкта.
{{< /note >}}

kube-controller-manager імплементує [підписування панеллю управління](#signer-control-plane) для кожного з вбудованих підписувачів, за винятком `kubernetes.io/kube-apiserver-serving`. Помилки для всіх цих підписувачів повідомляються лише в журналах kube-controller-manager. Підписання сертифікатів у домені довіри підписувача `kubernetes.io/kube-apiserver-serving` повністю контролюється адміністраторами кластера.

Будь-яка довіра поза описаними випадками є суто випадковою. Наприклад, деякі дистрибутиви можуть довіряти клієнтським сертифікатам, підписаним `kubernetes.io/legacy-unknown`, але це не є стандартом. Жоден із цих варіантів використання не повʼязаний із полем `.data[ca.crt]` у Secretʼах токенів ServiceAccount. Цей набір CA гарантовано можна використовувати лише для перевірки зʼєднання з API-сервером за допомогою типового Service (`kubernetes.default.svc`).

#### Підписувачі PodCertificate {#podcertificate-signers}

Описані в цьому розділі підписувачі PodCertificate — це вбудовані підписувачі, які підписують сертифікати для Podʼів, що запитують том `podCertificate`.

1. `kubernetes.io/service-serving`: підписує сертифікати сервера для повних доменних імен (FQDN) Podʼів і Service
    1. {{< feature-state feature_gate_name="KubeServingCertificatesSigner" >}}
    1. Розповсюдження довіри: використовує ClusterTrustBundle, визначений назвою підписувача.
    1. Субʼєкт: відсутній
    1. Розширення X.509: використовує DNS SAN, визначені анотаціями проєктованого тому `podCertificate.userAnnotations` Podʼа
        - `"kubernetes.io/add-pod-fqdn": "true"`
            - додає FQDN Podʼа до DNS SAN сертифіката
            - потребує, щоб було задано `spec.subdomain` Podʼа
        - `"kubernetes.io/service-names": "<comma-delimeted-service-names>"`
            - додає FQDN усіх Service до DNS SAN сертифіката
            - Pod має відповідати селекторам міток усіх Service
    1. Використання ключів: ["digital signature"] або ["digital signature", "key encipherment"] для ключів RSA
    1. Розширене використання ключів: ["server auth"]
    1. Термін дії сертифіката: максимум 1 день.

### Власні підписувачі {#custom-signers}

Ви можете створювати власних підписувачів зі схожими іменами з префіксами, але з власним доменом. Наприклад, якщо ви представляєте проєкт із відкритим кодом, який використовує домен `open-fictional.example`, ви можете використовувати `issuer.open-fictional.example/service-mesh` як імʼя підписувача.

Власний підписувач використовує API Kubernetes для випуску сертифікатів. Дивіться [підписувачі на основі API](#signer-api) для деталей.

## Підписування {#signing}

### Підписування панеллю управління {#signer-control-plane}

Панель управління Kubernetes реалізує кожного з [підписувачів Kubernetes](/docs/reference/access-authn-authz/certificate-signing-requests/#kubernetes-signers) як частину `kube-controller-manager`.

Приклад створення CertificateSigningRequest, його затвердження та підписання панеллю управління Kubernetes див. у розділі [Отримання сертифіката для клієнта API Kubernetes за допомогою CertificateSigningRequest](/docs/tasks/tls/certificate-issue-client-csr/).

{{< note >}}
До Kubernetes v1.18, `kube-controller-manager` підписував будь-які CSRs, які були позначені як схвалені.
{{< /note >}}

## Схвалення або відхилення {#approval-rejection}

Перед тим, як [підписувач](#signers) видасть сертифікат на основі запиту на підписання сертифіката (CertificateSigningRequest), підписувач зазвичай перевіряє, що видача для цього CSR була _схвалена_.

### Автоматичне схвалення панелі управління {#approval-rejection-control-plane}

`kube-controller-manager` поставляється з вбудованим схвалювачем для сертифікатів з іменем підписувача `kubernetes.io/kube-apiserver-client-kubelet`, який делегує різні дозволи на CSRs для облікових даних вузлів до авторизації. `kube-controller-manager` надсилає ресурси SubjectAccessReview до API-сервера для перевірки авторизації на схвалення сертифіката.

### Схвалення або відхилення за допомогою `kubectl` {#approval-rejection-kubectl}

Адміністратор Kubernetes (з відповідними дозволами) може вручну схвалювати (або відхиляти) запити на підписання сертифікатів (CertificateSigningRequests) за допомогою команд `kubectl certificate approve` та `kubectl certificate deny`.

Щоб схвалити CSR за допомогою kubectl:

```shell
kubectl certificate approve <certificate-signing-request-name>
```

Аналогічно, щоб відхилити CSR:

```shell
kubectl certificate deny <certificate-signing-request-name>
```

### Схвалення або відхилення за допомогою API Kubernetes {#approval-rejection-api-client}

Користувачі REST API можуть схвалювати CSRs, надсилаючи запит UPDATE до субресурсу `approval` CSR, який потрібно схвалити. Наприклад, ви можете написати {{< glossary_tooltip term_id="operator-pattern" text="оператор" >}}, який слідкує за певним видом CSR, а потім надсилає UPDATE для їх схвалення.

Коли ви робите запит на схвалення або відхилення, встановіть або умову статусу `Approved`, або `Denied` залежно від визначеного стану:

Для схвалених CSR:

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
...
status:
  conditions:
  - lastUpdateTime: "2020-02-08T11:37:35Z"
    lastTransitionTime: "2020-02-08T11:37:35Z"
    message: Approved by my custom approver controller
    reason: ApprovedByMyPolicy # Ви можете вказати тут будь-який рядок
    type: Approved
```

Для відхилених CSR:

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
...
status:
  conditions:
  - lastUpdateTime: "2020-02-08T11:37:35Z"
    lastTransitionTime: "2020-02-08T11:37:35Z"
    message: Denied by my custom approver controller
    reason: DeniedByMyPolicy # Ви можете вказати тут будь-який рядок
    type: Denied
```

Зазвичай встановлюється в поле `status.conditions.reason` код причини, зручний для машинного зчитування, використовуючи TitleCase; це є умовністю, але ви можете встановити тут будь-яке значення. Якщо ви хочете додати примітку для читання людьми, використовуйте поле `status.conditions.message`.

## Підписувачі на основі API {#signer-api}

Користувачі REST API можуть підписувати CSR, надсилаючи запит **update** до субресурсу `status` CSR, який потрібно підписати.

У рамках цього запиту поле `status.certificate` має містити підписаний сертифікат. Це поле містить один або декілька PEM-кодованих сертифікатів.

Усі PEM-блоки повинні мати мітку "CERTIFICATE", не містити заголовків, а закодовані дані мають бути BER-кодованою структурою сертифіката ASN.1, як описано в [розділі 4 RFC5280](https://tools.ietf.org/html/rfc5280#section-4.1).

Приклад вмісту сертифіката:

```none
-----BEGIN CERTIFICATE-----
MIIDgjCCAmqgAwIBAgIUC1N1EJ4Qnsd322BhDPRwmg3b/oAwDQYJKoZIhvcNAQEL
BQAwXDELMAkGA1UEBhMCeHgxCjAIBgNVBAgMAXgxCjAIBgNVBAcMAXgxCjAIBgNV
BAoMAXgxCjAIBgNVBAsMAXgxCzAJBgNVBAMMAmNhMRAwDgYJKoZIhvcNAQkBFgF4
MB4XDTIwMDcwNjIyMDcwMFoXDTI1MDcwNTIyMDcwMFowNzEVMBMGA1UEChMMc3lz
dGVtOm5vZGVzMR4wHAYDVQQDExVzeXN0ZW06bm9kZToxMjcuMC4wLjEwggEiMA0G
CSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDne5X2eQ1JcLZkKvhzCR4Hxl9+ZmU3
+e1zfOywLdoQxrPi+o4hVsUH3q0y52BMa7u1yehHDRSaq9u62cmi5ekgXhXHzGmm
kmW5n0itRECv3SFsSm2DSghRKf0mm6iTYHWDHzUXKdm9lPPWoSOxoR5oqOsm3JEh
Q7Et13wrvTJqBMJo1GTwQuF+HYOku0NF/DLqbZIcpI08yQKyrBgYz2uO51/oNp8a
sTCsV4OUfyHhx2BBLUo4g4SptHFySTBwlpRWBnSjZPOhmN74JcpTLB4J5f4iEeA7
2QytZfADckG4wVkhH3C2EJUmRtFIBVirwDn39GXkSGlnvnMgF3uLZ6zNAgMBAAGj
YTBfMA4GA1UdDwEB/wQEAwIFoDATBgNVHSUEDDAKBggrBgEFBQcDAjAMBgNVHRMB
Af8EAjAAMB0GA1UdDgQWBBTREl2hW54lkQBDeVCcd2f2VSlB1DALBgNVHREEBDAC
ggAwDQYJKoZIhvcNAQELBQADggEBABpZjuIKTq8pCaX8dMEGPWtAykgLsTcD2jYr
L0/TCrqmuaaliUa42jQTt2OVsVP/L8ofFunj/KjpQU0bvKJPLMRKtmxbhXuQCQi1
qCRkp8o93mHvEz3mTUN+D1cfQ2fpsBENLnpS0F4G/JyY2Vrh19/X8+mImMEK5eOy
o0BMby7byUj98WmcUvNCiXbC6F45QTmkwEhMqWns0JZQY+/XeDhEcg+lJvz9Eyo2
aGgPsye1o3DpyXnyfJWAWMhOz7cikS5X2adesbgI86PhEHBXPIJ1v13ZdfCExmdd
M1fLPhLyR54fGaY+7/X8P9AZzPefAkwizeXwe9ii6/a08vWoiE4=
-----END CERTIFICATE-----
```

Вміст, що не є PEM, може зʼявлятися до або після PEM-блоків CERTIFICATE і не перевіряється, щоб дозволити пояснювальний текст, як описано в [розділі 5.2 RFC7468](https://www.rfc-editor.org/rfc/rfc7468#section-5.2).

Після кодування в JSON або YAML це поле кодується у формат base64. Після того, як CertificateSigningRequest було затверджено та підписано, він містить підписаний сертифікат у полі `status.certificate`. CertificateSigningRequest, що містить приклад сертифіката вище, виглядатиме так:

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
...
status:
  certificate: "LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JS..."
```

## PodCertificateRequests {#pod-certificate-requests}

{{< feature-state feature_gate_name="PodCertificateRequest" >}}

PodCertificateRequests — це обʼєкти API, призначені для надання сертифікатів робочим навантаженням, що працюють як Podʼи у кластері. Зазвичай користувач не взаємодіє з PodCertificateRequests безпосередньо, а використовує [джерело проєктованого тому podCertificate](/docs/concepts/storage/projected-volumes#podcertificate), яке є функцією `kubelet` для безпечного надання ключів і автоматичного оновлення сертифікатів. Застосунку в Podʼі достатньо знати, як читати сертифікати з файлової системи.

PodCertificateRequests подібні до CertificateSigningRequests, але мають простіший формат, оскільки призначені для вужчого кола випадків використання.

PodCertificateRequest має такі поля специфікації:

* `signerName`: Імʼя підписувача, до якого адресовано цей запит.
* `podName` та `podUID`: Pod, для якого Kubelet запитує сертифікат.
* `serviceAccountName` та `serviceAccountUID`: ServiceAccount, що відповідає Pod.
* `nodeName` та `nodeUID`: Node, що відповідає Pod.
* `maxExpirationSeconds`: Максимальний термін дії, який автор робочого навантаження готовий прийняти для цього сертифіката. Типово становить 24 години, якщо не вказано.
* `stubPKCS10Request`: Мінімальний [PKCS#10](https://www.rfc-editor.org/rfc/rfc2986) CSR. Підписувачі повинні витягти публічний ключ з цього CSR. Зазвичай, жодних інших дій з цим полем з боку підписувача не потрібно, підпис CSR перевіряється сервером API. Запити від Kubelet включатимуть лише інформацію про публічний ключ у CSR.
* `unverifiedUserAnnotations`: Мапа, яка дає змогу користувачеві передавати додаткову інформацію реалізації підписувача. Її дослівно копіюють із поля `userAnnotations` [джерела проєктованого тому podCertificate](/docs/concepts/storage/projected-volumes#podcertificate). Записи проходять ту саму перевірку, що й анотації метаданих обʼєктів; крім того, усі ключі мають мати префікс домену. Значення не обмежуються, окрім загального обмеження розміру всього поля. Окрім цих базових перевірок, сервер API не виконує додаткової валідації. Реалізації підписувачів мають обережно використовувати ці дані. Підписувачі не повинні довіряти їм без попередньої належної перевірки. Підписувачі мають документувати ключі та значення, які вони підтримують, і відхиляти запити з нерозпізнаними ключами.

Вузли автоматично отримують дозвіл створювати PodCertificateRequests і читати повʼязані з ними запити (визначені полем `spec.nodeName`). Якщо ввімкнено втулок допуску `NodeRestriction`, він гарантує, що вузол може створювати лише PodCertificateRequests, які відповідають реальному Podʼу, що зараз працює на цьому вузлі.

Після створення `spec` PodCertificateRequest є незмінним.

На відміну від CSR, PodCertificateRequests не проходять етап схвалення. Після створення PodCertificateRequest контролер підписувача сам вирішує, видати запит чи відхилити його. Якщо під час спроби видати сертифікат сталася помилка, яку не можна виправити, контролер також може позначити запит як невдалий.

Щоб виконати будь-яку з цих дій, контролер підписувач повинен мати відповідні дозволи на тип PodCertificateRequest, а також на імʼя підписувача:

* Дієслова: **update**, група: `certificates.k8s.io`, ресурс:
  `podcertificaterequests/status`
* Дієслова: **sign**, група: `certificates.k8s.io`, ресурс: `signers`, resourceName: `<signerNameDomain>/<signerNamePath>` або `<signerNameDomain>/*`

Контролер підписувач може вільно враховувати іншу інформацію, крім тієї, що міститься в запиті, але він може покладатися на інформацію в запиті як на точну. Наприклад, контролер підписувач може завантажити Pod і прочитати анотації, встановлені на ньому, або виконати SubjectAccessReview на ServiceAccount.

Щоб видати сертифікат у відповідь на запит, контролер підписувач:

* Додає умову `Issued` до `status.conditions`.
* Поміщає виданий сертифікат у `status.certificateChain`
* Поміщає поля `NotBefore` і `NotAfter` сертифіката в поля `status.notBefore` і `status.notAfter` — ці поля денормалізовані в API Kubernetes для полегшення налагодження
* Пропонує час для початку спроби оновлення сертифіката за допомогою `status.beginRefreshAt`.

Щоб відхилити запит, контролер підписувач додає умову "Denied" до `status.conditions[]`.

Щоб позначити запит як невдалий, контролер підписувач додає умову "Failed" до `status.conditions[]`.

Усі ці умови є взаємовиключними і повинні мати статус "True". Не дозволяються інші типи умов на PodCertificateRequests. Крім того, після встановлення будь-якої з цих умов поле `status` стає незмінним.

Як і всі умови, поле `status.conditions[].reason` призначене для того щоб містити код, зручний для машинного зчитування, що описує умову в TitleCase. Поле `status.conditions[].message` призначене для вільного пояснення для людського сприйняття.

Щоб завершені PodCertificateRequests не накопичувалися в кластері, контролер `kube-controller-manager` видаляє всі PodCertificateRequests старше 15 хвилин. Усі процеси видачі сертифікатів мають завершуватися в межах цих 15 хвилин.

## Пакети довіри кластера {#cluster-trust-bundles}

{{< feature-state feature_gate_name="ClusterTrustBundle" >}}

ClusterTrustBundles — це обʼєкти рівня кластера для поширення якорів довіри X.509 (кореневих сертифікатів) серед робочих навантажень кластера. Вони добре поєднуються з концепцією [підписувача](#signers) у запитах CertificateSigningRequest.

ClusterTrustBundles можна використовувати у двох режимах: [звʼязаний з підписувачем](#ctb-signer-linked) та [незвʼязаний з підписувачем](#ctb-signer-unlinked).

### Загальні властивості та валідація {#ctb-common}

Усі обʼєкти ClusterTrustBundle мають сувору валідацію вмісту їхнього поля `trustBundle`. Це поле повинно містити один або більше сертифікатів X.509, серіалізованих у DER, кожен з яких обгорнутий у блок PEM `CERTIFICATE`. Сертифікати повинні аналізуватися як дійсні сертифікати X.509.

Езотеричні функції PEM, такі як дані між блоками та заголовки всередині блоків, або відхиляються під час валідації обʼєкта, або можуть ігноруватися споживачами обʼєкта. Крім того, споживачі можуть перевпорядковувати сертифікати в пакеті за своїм власним довільним, але стабільним порядком.

Обʼєкти ClusterTrustBundle слід вважати загальнодоступними в межах кластера. Якщо ваш кластер використовує авторизацію [RBAC](/docs/reference/access-authn-authz/rbac/), усі ServiceAccounts типово мають  дозволи **get**, **list** та **watch** для всіх обʼєктів ClusterTrustBundle. Якщо ви використовуєте власний механізм авторизації та ввімкнули ClusterTrustBundles у своєму кластері, вам слід налаштувати еквівалентне правило для того, щоб ці обʼєкти були загальнодоступними в межах кластера, щоб вони працювали належним чином.

Якщо ви не маєте типового дозволу для отримання переліку пакетів довіри кластера у вашому кластері, ви можете діяти від імені службового облікового запису, до якого у вас є доступ, щоб побачити доступні ClusterTrustBundles:

```bash
kubectl get clustertrustbundles --as='system:serviceaccount:mynamespace:default'
```

### ClusterTrustBundles, звʼязані з підписувачем {#ctb-signer-linked}

ClusterTrustBundles, звʼязані з підписувачем, асоціюються з _імʼям підписувача_, як тут:

```yaml
apiVersion: certificates.k8s.io/v1
kind: ClusterTrustBundle
metadata:
  name: example.com:mysigner:foo
spec:
  signerName: example.com/mysigner
  trustBundle: "<... PEM data ...>"
```

Передбачається, що ClusterTrustBundles обслуговуватиме спеціалізований на відповідному підписувачі контролер у кластері, тому вони мають кілька функцій безпеки:

* Щоб створити або оновити ClusterTrustBundle, звʼязаний із підписувачем, потрібно мати дозвіл **attest** щодо підписувача (спеціальне дієслово авторизації `attest`, група API `certificates.k8s.io`; шлях ресурсу `signers`). Авторизацію можна налаштувати для конкретного імені ресурсу `<signerNameDomain>/<signerNamePath>` або за шаблоном, наприклад `<signerNameDomain>/*`.
* ClusterTrustBundles, звʼязані з підписувачем, **повинні** бути названі з префіксом, отриманим з їхнього поля `spec.signerName`. Слеші (`/`) замінюються на двокрапки (`:`), а в кінці додається двокрапка. За цим слідує довільне імʼя. Наприклад, підписувач `example.com/mysigner` може бути звʼязаний з ClusterTrustBundle `example.com:mysigner:<arbitrary-name>`.

ClusterTrustBundles, звʼязані з підписувачем, зазвичай використовуються у робочих навантаженнях за допомогою комбінації [селектора полів](/docs/concepts/overview/working-with-objects/field-selectors/) за іменем підписувача та окремого [селектора міток](/docs/concepts/overview/working-with-objects/labels/#label-selectors).

### ClusterTrustBundles, незвʼязані з підписувачем {#ctb-signer-unlinked}

ClusterTrustBundles, незвʼязані з підписувачем, мають порожнє поле `spec.signerName`, як це:

```yaml
apiVersion: certificates.k8s.io/v1
kind: ClusterTrustBundle
metadata:
  name: foo
spec:
  # signerName не вказано, тому поле порожнє
  trustBundle: "<... PEM data ...>"
```

Вони призначені головним чином для випадків використання конфігурації кластера. Кожен ClusterTrustBundle, незвʼязаний з підписувачем, є незалежним обʼєктом, на відміну від звичайної групової поведінки ClusterTrustBundles, звʼязаних з підписувачем.

ClusterTrustBundles, незвʼязані з підписувачем, не мають вимоги щодо дієслова `attest`. Натомість, ви контролюєте доступ до них безпосередньо за допомогою звичайних механізмів, таких як контроль доступу на основі ролей.

Щоб відрізнити їх від ClusterTrustBundles, звʼязаних з підписувачем, назви ClusterTrustBundles, незвʼязаних з підписувачем, **не повинні** містити двокрапку (`:`).

### Доступ до ClusterTrustBundles з Podʼів {#ctb-projection}

{{< feature-state feature_gate_name="ClusterTrustBundleProjection" >}}

Вміст ClusterTrustBundles можна проєктувати у файлову систему контейнера, як ConfigMaps і Secrets. Докладніше дивіться в описі [джерела проєктованого тому clusterTrustBundle](/docs/concepts/storage/projected-volumes#clustertrustbundle).

## {{% heading "whatsnext" %}} {#what-s-next}

* Прочитайте [Керування TLS-сертифікатами у кластері](/docs/tasks/tls/managing-tls-in-a-cluster/)
* Прочитайте [Випуск сертифіката для клієнта Kubernetes API за допомогою CertificateSigningRequest](/docs/tasks/tls/certificate-issue-client-csr/)
* Перегляньте вихідний код вбудованого [підписувача](https://github.com/kubernetes/kubernetes/blob/32ec6c212ec9415f604ffc1f4c1f29b782968ff1/pkg/controller/certificates/signer/cfssl_signer.go) kube-controller-manager
* Перегляньте вихідний код вбудованого [схвалювача](https://github.com/kubernetes/kubernetes/blob/32ec6c212ec9415f604ffc1f4c1f29b782968ff1/pkg/controller/certificates/approver/sarapprove.go) kube-controller-manager
* Для деталей щодо X.509, звертайтеся до [RFC 5280](https://tools.ietf.org/html/rfc5280#section-3.1) розділ 3.1
* Для інформації щодо синтаксису запитів на підписання сертифікатів PKCS#10, звертайтеся до [RFC 2986](https://tools.ietf.org/html/rfc2986)
* Прочитайте про API ClusterTrustBundle:
  * {{< page-api-reference kind="ClusterTrustBundle" >}}
