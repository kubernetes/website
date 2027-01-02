---
title: Сертифікати та запити на їх підписування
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

API для сертифікатів та наборів довіри Kubernetes дозволяють автоматизувати створення облікових даних [X.509](https://www.itu.int/rec/T-REC-X.509), надаючи програмний інтерфейс для клієнтів API Kubernetes для запиту та отримання X.509 {{< glossary_tooltip term_id="certificate" text="сертифікатів" >}} від центру сертифікації (CA).

Також є підтримка розподілу [наборів довіри](#cluster-trust-bundles).

<!-- body -->

## Запити на підписання сертифікатів {#certificate-signing-requests}

{{< feature-state for_k8s_version="v1.19" state="stable" >}}

Ресурс [CertificateSigningRequest](/docs/reference/kubernetes-api/authentication-resources/certificate-signing-request-v1/) (CSR) використовується для запиту підписання сертифіката від вказаного підписувача, після чого запит може бути схвалений або відхилений перед остаточним підписанням.

### Процес підписання запиту {#request-signing-process}

Ресурс типу CertificateSigningRequest дозволяє клієнту запросити видачу сертифіката X.509 на основі запиту на підписання. Обʼєкт CertificateSigningRequest містить PEM-кодований запит на підпис у форматі PKCS#10 у полі `spec.request`. CertificateSigningRequest вказує підписувача (одержувача, до якого робиться запит) за допомогою поля `spec.signerName`. Зверніть увагу, що після версії API `certificates.k8s.io/v1` ключ `spec.signerName` є обовʼязковим. У Kubernetes v1.22 та пізніших версіях клієнти можуть за бажанням встановити поле `spec.expirationSeconds`, щоб запросити певний термін дії виданого сертифіката. Мінімальне допустиме значення для цього поля — `600`, тобто десять хвилин.

Після створення CertificateSigningRequest його необхідно схвалити перед підписанням. Залежно від обраного підписувача, CertificateSigningRequest може бути автоматично схвалений {{< glossary_tooltip text="контролером" term_id="controller" >}}. В іншому випадку CertificateSigningRequest слід схвалити вручну через API REST (або client-go) або за допомогою команди `kubectl certificate approve`. Аналогічно CertificateSigningRequest також може бути відхилений, що повідомляє налаштованому підписувачу, що він не повинен підписати запит.

Для схвалених сертифікатів наступним кроком є підписання. Відповідний контролер підпису перевіряє, чи виконуються умови підписання, а потім створює сертифікат. Після цього контролер підпису оновлює CertificateSigningRequest, зберігаючи новий сертифікат у полі `status.certificate` наявного обʼєкта CertificateSigningRequest. Поле `status.certificate` CertificateSigningRequest може бути порожнім або містити сертифікат X.509, кодований у форматі PEM. Поле `status.certificate` CertificateSigningRequest залишається порожнім, доки підписувач не зробить це.

Після заповнення поля `status.certificate` запит вважається завершеним, і клієнти тепер можуть отримати PEM-дані підписаного сертифіката з ресурсу CertificateSigningRequest. Підписувачі також можуть відхилити підпис сертифіката, якщо умови схвалення не виконані.

Для зменшення кількості застарілих ресурсів CertificateSigningRequest в кластері періодично запускається контролер збору сміття. Він видаляє CertificateSigningRequests, які не змінювали стан протягом певного періоду:

* Схвалені запити: автоматично видаляються після 1 години
* Відхилені запити: автоматично видаляються після 1 години
* Невдалі запити: автоматично видаляються після 1 години
* Запити в очікуванні: автоматично видаляються після 24 годин
* Усі запити: автоматично видаляються після завершення терміну дії виданого сертифіката

### Авторизація підпису сертифікатів {#authorization}

Для можливості створення запиту на підпис сертифіката та отримання будь-якого запиту на підпис сертифіката:

* Дієслова: `create`, `get`, `list`, `watch`, група: `certificates.k8s.io`, ресурс: `certificatesigningrequests`

Наприклад:

{{% code_sample file="access/certificate-signing-request/clusterrole-create.yaml" %}}

Для можливості схвалення запиту на підпис сертифіката:

* Дієслова: `get`, `list`, `watch`, група: `certificates.k8s.io`, ресурс: `certificatesigningrequests`
* Дієслова: `update`, група: `certificates.k8s.io`, ресурс: `certificatesigningrequests/approval`
* Дієслова: `approve`, група: `certificates.k8s.io`, ресурс: `signers`, resourceName: `<signerNameDomain>/<signerNamePath>` або `<signerNameDomain>/*`

Наприклад:

{{% code_sample file="access/certificate-signing-request/clusterrole-approve.yaml" %}}

Для можливості підписання запиту на підпис сертифіката:

* Дієслова: `get`, `list`, `watch`, група: `certificates.k8s.io`, ресурс: `certificatesigningrequests`
* Дієслова: `update`, група: `certificates.k8s.io`, ресурс: `certificatesigningrequests/status`
* Дієслова: `sign`, група: `certificates.k8s.io`, ресурс: `signers`, resourceName: `<signerNameDomain>/<signerNamePath>` або `<signerNameDomain>/*`

{{% code_sample file="access/certificate-signing-request/clusterrole-sign.yaml" %}}

## Підписувачі {#signers}

Підписувачі абстрактно представляють сутність або сутності, які можуть підписувати або вже підписали сертифікат.

Будь-який підписувач, який доступний за межами конкретного кластера, повинен надавати інформацію про те, як працює підписувач, щоб споживачі могли зрозуміти, що це означає для CertificateSigningRequests та (якщо це увімкнено) [ClusterTrustBundles](#cluster-trust-bundles). Це охоплює:

1. **Розподіл довіри**: як розподіляються якорі довіри (CA-сертифікати або набори сертифікатів).
1. **Дозволені субʼєкти**: будь-які обмеження та поведінка, коли запитано недопустимий субʼєкт.
1. **Дозволені розширення x509**: включаючи IP subjectAltNames, DNS subjectAltNames, Email subjectAltNames, URI subjectAltNames тощо, та поведінка, коли запитано недопустиме розширення.
1. **Дозволені використання ключів / розширені використання ключів**: будь-які обмеження та поведінка, коли використання, відмінне від використання, визначеного підписувачем, вказане в CSR.
1. **Термін дії / термін життя сертифіката**: чи він фіксується підписувачем, настроюваний адміністратором, визначений полем `spec.expirationSeconds` CSR тощо, та поведінка, коли термін дії, визначений підписувачем, відрізняється від поля `spec.expirationSeconds` CSR.
1. **Біт CA дозволено / заборонено**: та поведінка, якщо CSR містить запит на сертифікат CA, коли підписувач цього не дозволяє.

Зазвичай поле `status.certificate` обʼєкта CertificateSigningRequest містить один PEM-кодований сертифікат X.509, як тільки CSR схвалено, і сертифікат видається. Деякі підписувачі зберігають кілька сертифікатів у полі `status.certificate`. У цьому випадку документація для підписувача повинна вказувати значення додаткових сертифікатів; наприклад, це може бути сертифікат плюс проміжні сертифікати, які представляються під час рукостискання TLS.

Якщо ви хочете зробити _якір довіри_ (кореневий сертифікат) доступним, це слід зробити окремо від CertificateSigningRequest та його поля `status.certificate`. Наприклад, ви можете використовувати ClusterTrustBundle.

Формат підпису PKCS#10 не має стандартного механізму для вказання терміну дії або терміну життя сертифіката. Термін дії або термін життя має бути встановлено через поле `spec.expirationSeconds` обʼєкта CSR. Вбудовані підписувачі використовують параметр конфігурації `ClusterSigningDuration`, який типово становить 1 рік, (прапорець командного рядка `--cluster-signing-duration` kube-controller-manager) як типове значення, коли не вказано `spec.expirationSeconds`. Коли вказано `spec.expirationSeconds`, використовується мінімум з `spec.expirationSeconds` та `ClusterSigningDuration`.

{{< note >}}
Поле `spec.expirationSeconds` було додано в Kubernetes v1.22. У попередніх версіях Kubernetes це поле не враховується. API-сервери Kubernetes до v1.22 будуть мовчки видаляти це поле під час створення обʼєкта.
{{< /note >}}

### Підписувачі Kubernetes {#kubernetes-signers}

Kubernetes надає вбудовані підписувачі для підпису сертифікатів, кожен з яких має загальновідоме значення `signerName`:

1. `kubernetes.io/kube-apiserver-client`: підписує сертифікати, які мають вважатись сертифікатами клієнтів API-сервером. Ніколи автоматично не затверджуються {{< glossary_tooltip term_id="kube-controller-manager" >}}.
   1. Розподіл довіри: підписані сертифікати мають вважатись клієнтськими сертифікатами для доступу до API-сервера. Набір CA не поширюється жодним іншим способом.
   1. Дозволені субʼєкти: немає обмежень для субʼєктів, однак затверджувачі та підписувачі можуть відхилити запити на затвердження та підпис. Певні субʼєкти, такі як користувачі та групи рівня адміністратора кластера, відрізняються між дистрибутивами та інсталяціями, що вимагає додаткових перевірок перед затвердженням та підписуванням. Втулок допуску `CertificateSubjectRestriction` є типово увімкненим для обмеження `system:masters`, але часто це не єдиний субʼєкт рівня адміністратора кластера.
   1. Дозволені розширення x509: враховують subjectAltNames та використання ключів, відкидаючи інші розширення.
   1. Дозволені використання ключів: мають включати `["client auth"]`. Не мають містити використання ключів поза `["digital signature", "key encipherment", "client auth"]`.
   1. Термін дії / термін життя сертифіката: для реалізації підписувача kube-controller-manager, встановлюється у мінімальне значення з `--cluster-signing-duration` або, якщо вказано, поля `spec.expirationSeconds` обʼєкта CSR.
   1. Біт CA дозволено / заборонено: не дозволяється.

1. `kubernetes.io/kube-apiserver-client-kubelet`: підписує сертифікати, які мають вважатись сертифікатами клієнтів API-сервером. Можуть бути автоматично затверджені {{< glossary_tooltip term_id="kube-controller-manager" >}}.
   1. Розподіл довіри: підписані сертифікати мають вважатись клієнтськими сертифікатами для доступу до API-сервера. Набір CA не поширюється жодним іншим способом.
   1. Дозволені субʼєкти: організації є саме `["system:nodes"]`, загальні імена —  "`system:node:${NODE_NAME}`".
   1. Дозволені розширення x509: враховують розширення з використанням ключів, забороняють розширення subjectAltNames та відкидають інші розширення.
   1. Дозволені використання ключів: `["key encipherment", "digital signature", "client auth"]` або `["digital signature", "client auth"]`.
   1. Термін дії / термін життя сертифіката: для реалізації підписувача kube-controller-manager, встановлюється у мінімальне значення з `--cluster-signing-duration` або, якщо вказано, поля `spec.expirationSeconds` обʼєкта CSR.
   1. Біт CA дозволено / заборонено: не дозволяється.

1. `kubernetes.io/kubelet-serving`: підписує сертифікати, які API-сервер вважає дійсними серверними сертифікатами kubelet, але не мають жодних гарантій. Ніколи автоматично не затверджуються {{< glossary_tooltip term_id="kube-controller-manager" >}}.
   1. Розподіл довіри: підписані сертифікати мають вважатись API сервером дійсними для обробки зʼєднань з kubelet. Набір CA не поширюється жодним іншим способом.
   1. Дозволені субʼєкти: організації є саме `["system:nodes"]`, загальні імена  — "`system:node:${NODE_NAME}`".
   1. Дозволені розширення x509: враховують розширення використання ключів та subjectAltName (DNSName/IPAddress), забороняють розширення EmailAddress та URI subjectAltName, відкидають інші розширення. Принаймні один субʼєкт DNS чи IP повинен бути у subjectAltNames.
   1. Дозволені використання ключів: `["key encipherment", "digital signature", "server auth"]` або `["digital signature", "server auth"]`.
   1. Термін дії / термін життя сертифіката: для реалізації підписувача kube-controller-manager, встановлюється у мінімальне значення з `--cluster-signing-duration` або, якщо вказано, поля `spec.expirationSeconds` обʼєкта CSR.
   1. Біт CA дозволено / заборонено: не дозволяється.

1. `kubernetes.io/legacy-unknown`: не має гарантій довіри взагалі. Деякі сторонні дистрибутиви Kubernetes можуть використовувати сертифікати клієнтів, підписані ним. Стабільний API CertificateSigningRequest (версії `certificates.k8s.io/v1` та пізніше) не дозволяють встановлювати `signerName` на `kubernetes.io/legacy-unknown`. Ніколи автоматично не затверджується {{< glossary_tooltip term_id="kube-controller-manager" >}}.
   1. Розподіл довіри: Немає. Для цього підписувача не існує стандартної довіри або розподілу в кластері Kubernetes.
   1. Дозволені субʼєкти: будь-які
   1. Дозволені розширення x509: враховуються subjectAltNames та використання ключів, відкидаються інші розширення.
   1. Дозволені використання ключів: будь-які
   1. Термін дії / термін життя сертифіката: для реалізації підписувача kube-controller-manager, встановлюється у мінімальне значення з `--cluster-signing-duration` або, якщо вказано, поля `spec.expirationSeconds` обʼєкта CSR.
   1. Біт CA дозволено / заборонено: не дозволяється.

1. `kubernetes.io/kube-apiserver-serving`: підписує сертифікати, які можуть використовуватися для перевірки сертифікатів kube-apiserver. Підписання та затвердження обробляються поза kube-controller-manager.
    - {{< feature-state feature_gate_name="ClusterTrustBundle" >}}
    1. Розподіл довіри: підписані сертифікати використовуються kube-apiserver для серверної TLS автентифікації. Пакет CA розповсюджується за допомогою обʼєкта ClusterTrustBundle, який можна ідентифікувати за імʼям підписувача `kubernetes.io/kube-apiserver-serving`.
    1. Дозволені субʼєкти — "Subject" сам по собі застарів для серверної TLS автентифікації відповідно до RFC2818. Однак він все ще повинен дотримуватися тих самих правил для DNS/IP {{< glossary_tooltip text="SANs" term_id="san" >}} з розділу "Дозволені розширення x509" нижче.
    1. Дозволені розширення x509 — враховуються subjectAltName та розширення використання ключів. Повинен бути присутній принаймні один DNS або IP subjectAltName. SAN DNS/IP сертифікатів повинні вирішуватися/вказувати на імʼя хоста/IP kube-apiserver.
    1. Дозволені використання ключів — ["key encipherment", "digital signature", "server auth"] або ["digital signature", "server auth"].
    1. Термін дії/термін життя сертифіката — рекомендований максимальний термін дії становить 30 днів.
    1. Біт CA дозволено/заборонено — не рекомендується проєктом Kubernetes.

{{< note >}}
Поле `spec.expirationSeconds` було додано в Kubernetes v1.22. Раніші версії Kubernetes не враховували це поле. API-сервери Kubernetes до v1.22 будуть мовчки видаляти це поле під час створення обʼєкта.
{{< /note >}}

kube-controller-manager реалізує [підписування панеллю управління](#signer-control-plane) для кожного з вбудованих підписувачів, за винятком `kubernetes.io/kube-apiserver-serving`. Помилки для всіх цих підписувачів повідомляються лише в журналах kube-controller-manager. Підписання сертифікатів у домені довіри підписувача `kubernetes.io/kube-apiserver-serving` повністю контролюється адміністраторами кластера.

Будь-яка довіра за межами описаних випадків є суто випадковою. Наприклад, деякі дистрибутиви можуть приймати `kubernetes.io/legacy-unknown` як клієнтські сертифікати для kube-apiserver, але це не є стандартом. Жодне з цих використань не повʼязане з токенами секретів ServiceAccount `.data[ca.crt]`. Цей пакет CA гарантовано лише для верифікації зʼєднання з API-сервером за допомогою типового Service (`kubernetes.default.svc`).

#### Підписувачі PodCertificate {#podcertificate-signers}

Описані в цьому розділі підписувачі PodCertificate — це вбудовані підписувачі, які підписують сертифікати для Podʼів, що запитують том `podCertificate`.

1. `kubernetes.io/service-serving`: підписує сертифікати сервера для повних доменних імен (FQDN) Podʼів і Service
    1. {{< feature-state feature_gate_name="KubeServingCertificatesSigner" >}}
    1. Розподіл довіри: використовує ClusterTrustBundle, визначений імʼям підписувача.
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

Ви можете ввести власних підписувачів, які матимуть схожі імена з префіксами, але такі, що вказують на ваш власний домен. Наприклад, якщо ви є представником проєкту з відкритими сирцями, який використовує доменне імʼя `open-fictional.example`, тоді ви можете використовувати `issuer.open-fictional.example/service-mesh` як імʼя підписувача.

Власний підписувач використовує API Kubernetes для випуску сертифікатів. Дивіться [підписувачі на основі API](#signer-api) для деталей.

## Підписування {#signing}

### Підписування панеллю управління {#signer-control-plane}

Панель управління Kubernetes реалізує кожного з [підписувачів Kubernetes](/docs/reference/access-authn-authz/certificate-signing-requests/#kubernetes-signers) як частину kube-controller-manager.

Приклад створення CertificateSigningRequest, його затвердження та підписання панеллю управління Kubernetes див. у розділі [Випуск сертифіката для клієнта Kubernetes API за допомогою CertificateSigningRequest](/docs/tasks/tls/certificate-issue-client-csr/).

{{< note >}}
До Kubernetes v1.18 kube-controller-manager підписував будь-які CSRs, які були позначені як схвалені.
{{< /note >}}

## Схвалення або відхилення {#approval-rejection}

Перед тим, як [підписувач](#signers) видасть сертифікат на основі запиту на підписання сертифіката (CertificateSigningRequest), підписувач зазвичай перевіряє, що видача для цього CSR була _схвалена_.

### Автоматичне схвалення панеллю управління {#approval-rejection-control-plane}

kube-controller-manager постачається з вбудованим схвалювачем для сертифікатів з іменем підписувача `kubernetes.io/kube-apiserver-client-kubelet`, який делегує різні дозволи на CSRs для облікових даних вузлів до авторизації. kube-controller-manager надсилає (POST) ресурси SubjectAccessReview до API-сервера для перевірки авторизації на схвалення сертифіката.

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

Коли ви робите запит на схвалення або відхилення, встановіть стан `Approved` або `Denied` залежно від ухваленого рішення:

Для CSR зі станом `Approved`:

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

Для CSR зі станом `Denied`:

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

Зазвичай у поле `status.conditions.reason` записують код причини, зручний для машинного зчитування, у стилі TitleCase; це є умовністю, але ви можете встановити тут будь-яке значення. Якщо ви хочете додати примітку для читання людьми, використовуйте поле `status.conditions.message`.

## Підписувачі на основі API {#signer-api}

Користувачі REST API можуть підписувати CSR, надсилаючи запит **update** до субресурсу `status` CSR, який потрібно підписати.

У рамках цього запиту поле `status.certificate` має містити підписаний сертифікат. Це поле містить один або кілька PEM-кодованих сертифікатів.

Усі PEM-блоки повинні мати мітку "CERTIFICATE", не містити заголовків, а закодовані дані мають бути BER-кодованою структурою сертифіката ASN.1, як описано в [розділі 4 RFC5280](https://tools.ietf.org/html/rfc5280#section-4.1).

Приклад вмісту сертифіката:

```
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

У JSON або YAML це поле кодується в base64. Після того, як CertificateSigningRequest було затверджено та підписано, він містить підписаний сертифікат у полі `status.certificate`. CertificateSigningRequest, що містить приклад сертифіката вище, виглядатиме так:

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
...
status:
  certificate: "LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JS..."
```

## PodCertificateRequests {#pod-certificate-requests}

{{< feature-state feature_gate_name="PodCertificateRequest" >}}

PodCertificateRequests є API обʼєктами, які призначені для надання сертифікатів для робочих навантажень, що працюють як Podʼи в кластері. Користувач зазвичай не взаємодіє з PodCertificateRequests безпосередньо, а використовує [проєкційні томи podCertificate](
/docs/concepts/storage/projected-volumes#podcertificate), які є можливістю `kubelet`, що обробляє безпечне надання ключів і автоматичне оновлення сертифікатів. Застосунок усередині Podʼа повинен лише знати, як читати сертифікати з файлової системи.

PodCertificateRequests подібні до CertificateSigningRequests, але мають простіший формат завдяки вужчому сценарію використання.

PodCertificateRequest має такі поля специфікації:

* `signerName`: Імʼя підписувача, до якого адресовано цей запит.
* `podName` та `podUID`: Pod, для якого kubelet запитує сертифікат.
* `serviceAccountName` та `serviceAccountUID`: ServiceAccount, що відповідає Pod.
* `nodeName` та `nodeUID`: Node, що відповідає Pod.
* `maxExpirationSeconds`: Максимальний термін дії, який автор робочого навантаження готовий прийняти для цього сертифіката. Типово становить 24 години, якщо не вказано.
* `stubPKCS10Request`: Мінімальний [PKCS#10](https://www.rfc-editor.org/rfc/rfc2986) CSR. Підписувачі повинні витягти публічний ключ з цього CSR. Зазвичай, жодних інших дій з цим полем з боку підписувача не потрібно, підпис CSR перевіряється API-сервером. Запити від kubelet включатимуть лише інформацію про публічний ключ у CSR.
* `unverifiedUserAnnotations`: Map, що дозволяє користувачеві передавати додаткову інформацію реалізації підписувача. Вона дослівно копіюється з поля `userAnnotations` [проєкційного тому podCertificate](/docs/concepts/storage/projected-volumes#podcertificate). Записи підлягають тій самій перевірці, що й анотації метаданих обʼєктів, з додаванням того, що всі ключі повинні мати префікс домену. На значення не накладається жодних обмежень, окрім загального обмеження розміру всього поля. Окрім цих основних перевірок, API-сервер не проводить жодних додаткових перевірок. Реалізації підписувача повинні бути дуже обережними під час використання цих даних. Підписувачі не повинні за своєю суттю довіряти цим даним без попереднього виконання відповідних кроків перевірки. Підписувачі повинні документувати ключі та значення, які вони підтримують. Підписувачі повинні відхиляти запити, що містять ключі, які вони не розпізнають.

Вузли автоматично отримують дозволи на створення PodCertificateRequests і читання PodCertificateRequests, повʼязаних з ними (як визначено полем `spec.nodeName`). Втулок допуску `NodeRestriction`, якщо він увімкнений, забезпечує, щоб вузли могли створювати лише PodCertificateRequests, які відповідають реальному Podʼу, що в даний час працює на вузлі.

Після створення `spec` PodCertificateRequest є незмінним.

На відміну від CSR, PodCertificateRequests не мають фази затвердження. Як тільки PodCertificateRequest створено, контролер підписування безпосередньо вирішує, чи видати або відхилити запит. Він також має можливість позначити запит як невдалий, якщо під час спроби видати запит виникла постійна помилка.

Щоб виконати будь-яку з цих дій, контролер підписування повинен мати відповідні дозволи на тип PodCertificateRequest, а також на імʼя підписувача:

* Дієслова: **update**, група: `certificates.k8s.io`, ресурс:
  `podcertificaterequests/status`
* Дієслова: **sign**, група: `certificates.k8s.io`, ресурс: `signers`, resourceName: `<signerNameDomain>/<signerNamePath>` або `<signerNameDomain>/*`

Контролер підписувач може вільно враховувати іншу інформацію, крім тієї, що міститься в запиті, але він може покладатися на інформацію в запиті як на точну. Наприклад, контролер підписування може завантажити Pod і прочитати анотації, встановлені на ньому, або виконати SubjectAccessReview на ServiceAccount.

Щоб видати сертифікат у відповідь на запит, контролер підписування:

* Додає стан `Issued` до `status.conditions`.
* Поміщає виданий сертифікат у `status.certificateChain`
* Поміщає поля `NotBefore` і `NotAfter` сертифіката в `status.notBefore` і `status.notAfter` поля &mdash; ці поля є денормалізованими в API Kubernetes для полегшення налагодження
* Пропонує час для початку спроби оновлення сертифіката за допомогою `status.beginRefreshAt`.

Щоб відхилити запит, контролер підписування додає стан "Denied" до `status.conditions[]`.

Щоб позначити запит як невдалий, контролер підписування додає стан "Failed" до `status.conditions[]`.

Усі ці стани є взаємовиключними і повинні мати статус "True". Інші типи станів для PodCertificateRequests не дозволені. Крім того, після встановлення будь-якого з цих станів поле `status` стає незмінним.

Як і для всіх станів, поле `status.conditions[].reason` призначене для того щоб містити код, зручний для машинного зчитування, що описує стан, у стилі TitleCase. Поле `status.conditions[].message` призначене для вільного пояснення для людського сприйняття.

Щоб завершені PodCertificateRequests не накопичувалися в кластері, контролер `kube-controller-manager` видаляє всі PodCertificateRequests старше 15 хвилин. Усі потоки видачі сертифікатів повинні завершитися протягом цього 15-хвилинного обмеження.

## Набори довіри кластера {#cluster-trust-bundles}

{{< feature-state feature_gate_name="ClusterTrustBundle" >}}

ClusterTrustBundles — це обʼєкт масштабу кластера для розподілу якорів довіри X.509 (кореневих сертифікатів) до робочих навантажень у кластері. Вони розроблені для гарної роботи з концепцією [підписувача](#signers) із запитів на підписання сертифікатів (CertificateSigningRequests).

ClusterTrustBundles можна використовувати у двох режимах: [звʼязаний з підписувачем](#ctb-signer-linked) та [незвʼязаний з підписувачем](#ctb-signer-unlinked).

### Загальні властивості та валідація {#ctb-common}

Усі обʼєкти ClusterTrustBundle мають сувору валідацію вмісту їхнього поля `trustBundle`. Це поле повинно містити один або більше сертифікатів X.509, серіалізованих у DER, кожен з яких обгорнутий у блок PEM `CERTIFICATE`. Сертифікати повинні аналізуватися як дійсні сертифікати X.509.

Езотеричні можливості PEM, такі як дані між блоками та заголовки всередині блоків, або відхиляються під час валідації обʼєкта, або можуть ігноруватися споживачами обʼєкта. Крім того, споживачі можуть перевпорядковувати сертифікати в пакеті за своїм власним довільним, але стабільним порядком.

Обʼєкти ClusterTrustBundle слід вважати загальнодоступними в межах кластера. Якщо ваш кластер використовує авторизацію [RBAC](/docs/reference/access-authn-authz/rbac/), усі ServiceAccounts типово мають дозволи **get**, **list** та **watch** для всіх обʼєктів ClusterTrustBundle. Якщо ви використовуєте власний механізм авторизації та ввімкнули ClusterTrustBundles у своєму кластері, вам слід налаштувати еквівалентне правило для того, щоб ці обʼєкти були загальнодоступними в межах кластера, щоб вони працювали належним чином.

Якщо ви не маєте типового дозволу для отримання переліку наборів довіри кластера у вашому кластері, ви можете імперсонувати службовий обліковий запис, до якого у вас є доступ, щоб побачити доступні ClusterTrustBundles:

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

Ці ClusterTrustBundles призначені для підтримки контролером, специфічним для підписувача, у кластері, тому вони мають кілька механізмів безпеки:

* Щоб створити або оновити ClusterTrustBundle, звʼязаний з підписувачем, ви повинні мати дозвіл **attest** для підписувача (спеціальне дієслово авторизації `attest`, група API `certificates.k8s.io`; шлях ресурсу `signers`). Ви можете налаштувати авторизацію для конкретного імені ресурсу `<signerNameDomain>/<signerNamePath>` або використати шаблон, наприклад `<signerNameDomain>/*`.
* ClusterTrustBundles, звʼязані з підписувачем, **повинні** бути названі з префіксом, отриманим з їхнього поля `spec.signerName`. Слеші (`/`) замінюються на двокрапки (`:`), а в кінці додається двокрапка. За цим слідує довільне імʼя. Наприклад, підписувач `example.com/mysigner` може бути звʼязаний з ClusterTrustBundle `example.com:mysigner:<arbitrary-name>`.

ClusterTrustBundles, звʼязані з підписувачем, зазвичай використовуються у робочих навантаженнях за допомогою комбінації [селектора полів](/docs/concepts/overview/working-with-objects/field-selectors/) за іменем підписувача та окремого [селектора міток](/docs/concepts/overview/working-with-objects/labels/#label-selectors).

### ClusterTrustBundles, незвʼязані з підписувачем {#ctb-signer-unlinked}

ClusterTrustBundles, незвʼязані з підписувачем, мають порожнє поле `spec.signerName`, ось так:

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

ClusterTrustBundles, незвʼязані з підписувачем, не мають вимоги щодо дієслова `attest`. Натомість, ви контролюєте доступ до них безпосередньо за допомогою звичайних механізмів, таких як керування доступом на основі ролей.

Щоб відрізнити їх від ClusterTrustBundles, звʼязаних з підписувачем, назви ClusterTrustBundles, незвʼязаних з підписувачем, **не повинні** містити двокрапку (`:`).

### Доступ до ClusterTrustBundles з Podʼів {#ctb-projection}

{{< feature-state feature_gate_name="ClusterTrustBundleProjection" >}}

Вміст ClusterTrustBundles може бути впроваджений у файлову систему контейнера, подібно до ConfigMaps та Secrets. Дивіться [проєкційні томи clusterTrustBundle](/docs/concepts/storage/projected-volumes#clustertrustbundle) для отримання додаткової інформації.

## {{% heading "whatsnext" %}} {#what-s-next}

* Прочитайте [Керування TLS-сертифікатами у кластері](/docs/tasks/tls/managing-tls-in-a-cluster/)
* Прочитайте [Випуск сертифіката для клієнта Kubernetes API за допомогою CertificateSigningRequest](/docs/tasks/tls/certificate-issue-client-csr/)
* Перегляньте вихідний код вбудованого [підписувача](https://github.com/kubernetes/kubernetes/blob/32ec6c212ec9415f604ffc1f4c1f29b782968ff1/pkg/controller/certificates/signer/cfssl_signer.go) kube-controller-manager
* Перегляньте вихідний код вбудованого [схвалювача](https://github.com/kubernetes/kubernetes/blob/32ec6c212ec9415f604ffc1f4c1f29b782968ff1/pkg/controller/certificates/approver/sarapprove.go) kube-controller-manager
* Докладніше про X.509 дивіться в розділі 3.1 [RFC 5280](https://tools.ietf.org/html/rfc5280#section-3.1)
* Для інформації щодо синтаксису запитів на підписання сертифікатів PKCS#10, звертайтеся до [RFC 2986](https://tools.ietf.org/html/rfc2986)
* Прочитайте про API ClusterTrustBundle:
  * {{< page-api-reference kind="ClusterTrustBundle" >}}
