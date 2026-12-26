---
title: kube-apiserver
content_type: tool-reference
weight: 30
auto_generated: false
description: >-

---

## {{% heading "synopsis" %}} {#synopsis}

API-сервер Kubernetes перевіряє та налаштовує дані для обʼєктів API, зокрема Podʼів, сервісів, контролерів реплікації та інших. API-сервер обробляє REST-операції й надає інтерфейс до спільного стану кластера, з яким взаємодіють усі інші компоненти.

```shell
kube-apiserver [flags]
```

## {{% heading "options" %}} {#options}

<table style="width: 100%; table-layout: fixed;">
   <colgroup>
      <col span="1" style="width: 10px;" />
      <col span="1" />
   </colgroup>
   <tbody>
      <tr>
         <td colspan="2">--admission-control strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Контроль допуску відбувається у два етапи. На першому виконуються лише мутаційні втулки допуску, а на другому — лише втулки допуску, що перевіряють дані. Імена в наведеному нижче списку можуть позначати перевіряючі або мутаційні втулки допуску чи обидва типи. Порядок, у якому втулки передаються цьому прапорцю, значення не має. Список втулків, розділений комами: AlwaysAdmit, AlwaysDeny, AlwaysPullImages, AuthorizationConditionsEnforcer,  CertificateApproval, CertificateSigning, CertificateSubjectRestriction, ClusterTrustBundleAttest, DefaultIngressClass, DefaultStorageClass, DefaultTolerationSeconds, DenyServiceExternalIPs, EventRateLimit, ExtendedResourceToleration, ImagePolicyWebhook, LimitPodHardAntiAffinityTopology, LimitRanger, MutatingAdmissionPolicy, MutatingAdmissionWebhook, NamespaceAutoProvision, NamespaceExists, NamespaceLifecycle, NodeDeclaredFeatureValidator, NodeRestriction, OwnerReferencesPermissionEnforcement, PersistentVolumeClaimResize, PodGroupProtection, PodNodeSelector, PodResizeValidator, PodSecurity, PodTolerationRestriction, PodTopologyLabels, Priority, ResourceQuota, RuntimeClass, ServiceAccount, StorageObjectInUseProtection, TaintNodesByCondition, ValidatingAdmissionPolicy, ValidatingAdmissionWebhook. (ЗАСТАРІЛО: Замість цього використовуйте --enable-admission-plugins або --disable-admission-plugins. Прапорець буде видалено в майбутньому випуску.)</p></td>
      </tr>
      <tr>
         <td colspan="2">--admission-control-config-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл з конфігурацією контролю допуску.</p></td>
      </tr>
      <tr>
         <td colspan="2">--advertise-address string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>IP-адреса, яку API-сервер оголошує учасникам кластера. Ця адреса має бути доступною для решти учасників кластера. Якщо її не вказано, буде використано --bind-address. Якщо --bind-address не вказано, буде використано типовий інтерфейс хоста.</p></td>
      </tr>
      <tr>
         <td colspan="2">--aggregator-reject-forwarding-redirect&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Агрегатор відхиляє перенаправлення відповіді редиректу назад клієнту.</p></td>
      </tr>
      <tr>
         <td colspan="2">--allow-metric-labels stringToString&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: []</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Зіставляє метрику-мітку зі списком дозволених значень цієї мітки. Формат ключа — &lt;MetricName&gt;,&lt;LabelName&gt;. Формат значення — &lt;allowed_value&gt;, &lt;allowed_value&gt;... наприклад, metric1,label1='v1,v2,v3', metric1,label2='v1,v2,v3' metric2,label1='v1,v2,v3'.</p></td>
      </tr>
      <tr>
         <td colspan="2">--allow-metric-labels-manifest string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файлу маніфесту, який містить зіставлення allow-list. Формат файлу такий самий, як і у прапорця --allow-metric-labels, напр.,<br/>allowListMapping:<br/>&quot;metric1,label1&quot;: &quot;value11,value12&quot;<br/>&quot;metric2,label2&quot;: &quot;&quot;<br/>Зауважте, що прапорець --allow-metric-labels замінить файл маніфесту.</p></td>
      </tr>
      <tr>
         <td colspan="2">--allow-privileged</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо true, дозволити привілейовані контейнери. [default=false]</p></td>
      </tr>
      <tr>
         <td colspan="2">--anonymous-auth&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Дозволяє анонімні запити до захищеного порту сервера API. Запити, які не були відхилені іншими методами автентифікації, вважаються анонімними. Анонімні запити мають імʼя користувача system:anonymous і назву групи system:unauthenticated.</p></td>
      </tr>
      <tr>
         <td colspan="2">--api-audiences strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Ідентифікатори API. Автентифікатор токенів службового облікового запису перевіряє, що токени, які використовуються з API, привʼязані принаймні до однієї з цих аудиторій. Якщо прапорець --service-account-issuer налаштовано, а цей прапорець не встановлено, типово у цьому полі буде вказано список з одного елемента, що містить URL-адресу емітента.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-batch-buffer-size int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10000</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Розмір буфера для зберігання подій перед пакетною передачею та записом. Використовується тільки у пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-batch-max-size int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальний розмір пакету. Використовується тільки в пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-batch-max-wait duration</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Час очікування перед примусовим записом пакету, який не досягнув максимального розміру. Використовується тільки в пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-batch-throttle-burst int</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна кількість запитів, надісланих одночасно, якщо ThrottleQPS не використовувався раніше. Використовується тільки в пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-batch-throttle-enable</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Чи ввімкнено пакетний тротлінг. Використовується тільки в пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-batch-throttle-qps float</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна середня кількість партій в секунду. Використовується тільки в пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-compress</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено, файли логів, що ротуються, буде стиснуто за допомогою gzip.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-format string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "json"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Формат збережених аудитів. &quot;legacy&quot; вказує на 1-рядковий текстовий формат для кожної події. &quot;json&quot; вказує на структурований формат json. Відомі формати: legacy, json.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-maxage int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 366</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна кількість днів для зберігання старих файлів логів аудиту на основі мітки часу, закодованої в їхньому імені.  Встановлення значення 0 означає, що старі файли логів аудиту не видаляються на основі віку.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-maxbackup int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 100</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна кількість старих файлів логів аудиту, які слід зберігати. Встановлення значення 0 означатиме відсутність обмежень на кількість файлів.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-maxsize int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 100</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальний розмір у мегабайтах файлу логу аудиту до того, як буде виконано його ротацію. Встановлення значення 0 вимикає ротацію (не рекомендовано).</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-mode string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "blocking"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Стратегія надсилання подій аудиту. Блокування вказує на те, що надсилання подій має блокувати відповіді сервера. Пакетне виконання змушує бекенд буферизувати і записувати події асинхронно. Відомі такі режими: batch, blocking, blocking-strict.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-path string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено, усі запити, що надходять до API-сервера, записуватимуться до цього файлу.  '-' означає типовий вивід.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-truncate-enabled</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Чи увімкнено усікання подій та пакетів.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-truncate-max-batch-size int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10485760</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальний розмір пакету, що надсилається до відповідного бекенду. Фактичний розмір серіалізованого файлу може бути на кілька сотень байт більшим. Якщо пакет перевищує цей ліміт, він розбивається на кілька пакетів меншого розміру.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-truncate-max-event-size int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 102400</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальний розмір події аудиту, що надсилається до відповідного бекенду. Якщо розмір події перевищує це число, перший запит і відповідь видаляються, а якщо це не зменшує розмір достатньо, подія відкидається.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-log-version string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "audit.k8s.io/v1"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Група та версія API, що використовується для серіалізації подій аудиту, записаних до логу.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-policy-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файлу, який визначає конфігурацію політики аудиту.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-batch-buffer-size int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10000</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Розмір буфера для зберігання подій перед пакетною передачею та записом. Використовується тільки у пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-batch-max-size int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 400</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальний розмір пакету. Використовується тільки у пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-batch-max-wait duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 30s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Час очікування перед примусовим записом пакету, який не досягнув максимального розміру. Використовується тільки у пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-batch-throttle-burst int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 15</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна кількість запитів, надісланих одночасно, якщо ThrottleQPS не використовувався раніше. Використовується тільки у пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-batch-throttle-enable&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Чи ввімкнено пакетний тротлінг. Використовується тільки у пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-batch-throttle-qps float&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна середня кількість пакетів за секунду. Використовується тільки у пакетному режимі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-config-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файлу у форматі kubeconfig, який визначає конфігурацію вебхука аудиту.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-initial-backoff duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Час очікування перед повторною спробою після першого невдалого запиту.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-mode string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "batch"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Стратегія надсилання подій аудиту. Блокування вказує на те, що надсилання подій має блокувати відповіді сервера. Режим batch змушує бекенд буферизувати і записувати події асинхронно. Відомі такі режими: batch, blocking, blocking-strict.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-truncate-enabled</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Чи увімкнено усікання подій та пакетів.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-truncate-max-batch-size int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10485760</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальний розмір пакету, що надсилається до відповідного бекенду. Фактичний розмір серіалізованого файлу може бути на кілька сотень байт більшим. Якщо пакет перевищує цей ліміт, він розбивається на кілька пакетів меншого розміру.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-truncate-max-event-size int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 102400</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальний розмір події аудиту, що надсилається до відповідного бекенду. Якщо розмір події перевищує це число, перший запит і відповідь видаляються, а якщо це не зменшує розмір достатньо, подія відкидається.</p></td>
      </tr>
      <tr>
         <td colspan="2">--audit-webhook-version string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "audit.k8s.io/v1"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Група та версія API, що використовується для серіалізації подій аудиту, записаних у webhook.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authentication-config string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл з конфігурацією автентифікації для налаштування автентифікатора JWT Token або анонімного автентифікатора. Цей прапорець є взаємовиключним з прапорцями --oidc-*, якщо у файлі налаштовано автентифікатор JWT Token. Цей прапорець є взаємовиключним з прапорцем --anonymous-auth, якщо у файлі налаштовано анонімний автентифікатор.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authentication-token-webhook-cache-ttl duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 2m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тривалість кешування відповідей від автентифікатора токенів вебхуків.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authentication-token-webhook-config-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл з конфігурацією вебхука для автентифікації токенів у форматі kubeconfig. Сервер API буде запитувати віддалений сервіс для визначення автентичності токенів на предʼявника.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authentication-token-webhook-version string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "v1beta1"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Версія API authentication.k8s.io TokenReview для надсилання та очікування від вебхука.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-config string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл з конфігурацією авторизації для налаштування ланцюжка авторизації. Цей прапорець є взаємовиключним з іншими прапорцями --authorization-mode та --authorization-webhook-*.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-mode strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Впорядкований список втулків для авторизації на захищеному порту. Стандартно має значення AlwaysAllow, якщо не вказано --authorization-config. Список втулків, розділених комами: AlwaysAllow,AlwaysDeny,ABAC,Webhook,RBAC,Node.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-policy-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл з політикою авторизації у форматі json, що використовується з --authorization-mode=ABAC, на захищеному порту.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-webhook-cache-authorized-ttl duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 5m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тривалість кешування 'authorized' відповідей від авторизатора вебхука.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-webhook-cache-unauthorized-ttl duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 30s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тривалість кешування 'unauthorized' відповідей від авторизатора вебхука.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-webhook-config-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл з конфігурацією webhook у форматі kubeconfig, що використовується з --authorization-mode=Webhook. Сервер API запитує віддалений сервіс для визначення доступу на захищеному порту сервера API.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-webhook-version string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "v1beta1"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Версія API authorization.k8s.io SubjectAccessReview, яку потрібно надсилати до вебхука та очікувати від нього.</p></td>
      </tr>
      <tr>
         <td colspan="2">--bind-address string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 0.0.0.0</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>IP-адреса, на якій буде прослуховуватися порт --secure-port. Відповідний інтерфейс(и) має бути доступним для решти кластера, а також для CLI/веб-клієнтів. Якщо цей параметр не вказано або вказано невизначену адресу (0.0.0.0 або ::), будуть використані всі інтерфейси та сімейства IP-адрес.</p></td>
      </tr>
      <tr>
         <td colspan="2">--cert-dir string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "/var/run/kubernetes"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тека, в якій знаходяться TLS-сертифікати. Якщо вказано --tls-cert-file та --tls-private-key-file, цей прапорець буде проігноровано.</p></td>
      </tr>
      <tr>
         <td colspan="2">--client-ca-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено, будь-який запит, що надає клієнтський сертифікат, підписаний одним із центрів сертифікації у клієнтському файлі, буде автентифіковано за допомогою ідентифікатора, що відповідає CommonName клієнтського сертифіката.</p></td>
      </tr>
      <tr>
         <td colspan="2">--contention-profiling</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Дозволяє профілювання блоків, якщо профілювання увімкнено</p></td>
      </tr>
      <tr>
         <td colspan="2">--coordinated-leadership-lease-duration duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default: 15s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тривалість оренди, що використовується для скоординованих виборів лідера.</p></td>
      </tr>
      <tr>
         <td colspan="2">--coordinated-leadership-renew-deadline duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default: 10s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Термін для продовження оренди виборів лідера.</p></td>
      </tr>
      <tr>
         <td colspan="2">--coordinated-leadership-retry-period duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default: 2s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тривалість для повторної спроби продовження оренди виборів лідера.</p></td>
      </tr>
      <tr>
         <td colspan="2">--cors-allowed-origins strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список дозволених джерел для CORS, через кому. Допустимим джерелом може бути регулярний вираз для підтримки співставлення субдоменів. Якщо цей список порожній, CORS не буде ввімкнено. Будь ласка, переконайтеся, що кожен вираз співпадає з повним імʼям хоста шляхом привʼязки до початку за допомогою '^' або включення префікса '//', а також шляхом привʼязки до кінця за допомогою '$' або включення суфікса-розділювача портів ':'. Прикладами допустимих виразів є '//example.com(:|$)' і '^https://example.com(:|$)'</p></td>
      </tr>
      <tr>
         <td colspan="2">--debug-socket-path string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Використовуйте незахищений (без authn/authz) unix-доменний сокет для профілювання за вказаним шляхом</p></td>
      </tr>
      <tr>
         <td colspan="2">--default-not-ready-toleration-seconds int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 300</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Вказує толерантність у секундах для notReady:NoExecute, яка типово додається до кожного Podʼа, який ще не має такої толерантності.</p></td>
      </tr>
      <tr>
         <td colspan="2">--default-unreachable-toleration-seconds int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 300</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Показує tolerationSeconds толерантності для unreachable:NoExecute, яка типово додається до кожного Podʼа, який ще не має такої толерантності.</p></td>
      </tr>
      <tr>
         <td colspan="2">--delete-collection-workers int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Кількість обробників, створених для виклику DeleteCollection. Вони використовуються для прискорення очищення простору імен.</p></td>
      </tr>
      <tr>
         <td colspan="2">--disable-admission-plugins strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Втулки допуску, які слід вимкнути, хоча вони є у списку типово ввімкнених втулків (NamespaceLifecycle, LimitRanger, ServiceAccount, TaintNodesByCondition, PodSecurity, Priority, DefaultTolerationSeconds, DefaultStorageClass, StorageObjectInUseProtection, PodGroupProtection, PersistentVolumeClaimResize, RuntimeClass, CertificateApproval, CertificateSigning, ClusterTrustBundleAttest, CertificateSubjectRestriction, DefaultIngressClass, PodTopologyLabels, NodeDeclaredFeatureValidator, PodResizeValidator, MutatingAdmissionPolicy, MutatingAdmissionWebhook, ValidatingAdmissionPolicy, AuthorizationConditionsEnforcer, ValidatingAdmissionWebhook, ResourceQuota). Список втулків допуску розділених комою: AlwaysAdmit, AlwaysDeny, AlwaysPullImages, AuthorizationConditionsEnforcer, CertificateApproval, CertificateSigning, CertificateSubjectRestriction, ClusterTrustBundleAttest, DefaultIngressClass, DefaultStorageClass, DefaultTolerationSeconds, DenyServiceExternalIPs, EventRateLimit, ExtendedResourceToleration, ImagePolicyWebhook, LimitPodHardAntiAffinityTopology, LimitRanger, MutatingAdmissionPolicy, MutatingAdmissionWebhook, NamespaceAutoProvision, NamespaceExists, NamespaceLifecycle, NodeDeclaredFeatureValidator, NodeRestriction, OwnerReferencesPermissionEnforcement, PersistentVolumeClaimResize, PodGroupProtection, PodNodeSelector, PodResizeValidator, PodSecurity, PodTolerationRestriction, PodTopologyLabels, Priority, ResourceQuota, RuntimeClass, ServiceAccount, StorageObjectInUseProtection, TaintNodesByCondition, ValidatingAdmissionPolicy, ValidatingAdmissionWebhook. Порядок розташування втулків у цьому прапорці не має значення.</p></td>
      </tr>
      <tr>
         <td colspan="2">--disable-http2-serving</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, HTTP2-сервіс буде вимкнено [default=false].</p></td>
      </tr>
      <tr>
         <td colspan="2">--disable-pod-subresources strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список субресурсів Podʼів, розділений комами, які потрібно вимкнути на API-сервері. Допустимі значення: attach, dynamic, ephemeralcontainers, eviction, exec, log, portforward, proxy, resize. Основні субресурси життєвого циклу (binding, status) вимкнути не можна.</p></td>
      </tr>
      <tr>
         <td colspan="2">--disabled-metrics strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Цей прапорець забезпечує аварійний вихід для метрик, що поводяться не належним чином. Щоб вимкнути метрику, ви маєте вказати її повну назву. Застереження: вимкнення метрик має вищий пріоритет, ніж показ прихованих метрик.</p></td>
      </tr>
      <tr>
         <td colspan="2">--egress-selector-config-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл із конфігурацією селектора вихідного трафіку API-сервера.</p></td>
      </tr>
      <tr>
         <td colspan="2">--emulated-version strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>У версіях різні компоненти емулюють свої можливості (API, функції, ...) інших компонентів.<br/>
         Якщо встановлено, компонент буде емулювати поведінку цієї версії замість базової двійкової версії.<br/>
         Формат версії може бути лише major.minor, наприклад: '--emulated-version=wardle=1.2,kube=1.31'.<br/>
         Можливі варіанти:<br/>
          kube=1.35..1.38 (Стандартно: 1.38)<br/>
         Якщо компонент не вказано, типово використовується &quot;kube&quot;</p></td>
      </tr>
      <tr>
         <td colspan="2">--emulation-forward-compatible</td>
      </tr>
      <tr>
         <td></td><td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено значення true, для будь-яких бета+ API, типово ввімкнених або за допомогою --runtime-config у версії емуляції, їхні майбутні версії з вищим пріоритетом/стабільністю будуть автоматично ввімкнені, навіть якщо вони були випущені після версії емуляції. Можна встановити значення true, лише якщо версія емуляції нижча за бінарну версію.</p></td>
      </tr>
      <tr>
         <td colspan="2">--enable-admission-plugins strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Втулки допуску, які слід увімкнути на додачу до типово ввімкнених (NamespaceLifecycle, LimitRanger, ServiceAccount, TaintNodesByCondition, PodSecurity, Priority, DefaultTolerationSeconds, DefaultStorageClass, StorageObjectInUseProtection, PodGroupProtection, PersistentVolumeClaimResize, RuntimeClass, CertificateApproval, CertificateSigning, ClusterTrustBundleAttest, CertificateSubjectRestriction, DefaultIngressClass, PodTopologyLabels, NodeDeclaredFeatureValidator, PodResizeValidator, MutatingAdmissionPolicy, MutatingAdmissionWebhook, ValidatingAdmissionPolicy, AuthorizationConditionsEnforcer, ValidatingAdmissionWebhook, ResourceQuota). Розділений комами список втулків допуску: AlwaysAdmit, AlwaysDeny, AlwaysPullImages, AuthorizationConditionsEnforcer, CertificateApproval, CertificateSigning, CertificateSubjectRestriction, ClusterTrustBundleAttest, DefaultIngressClass, DefaultStorageClass, DefaultTolerationSeconds, DenyServiceExternalIPs, EventRateLimit, ExtendedResourceToleration, ImagePolicyWebhook, LimitPodHardAntiAffinityTopology, LimitRanger, MutatingAdmissionPolicy, MutatingAdmissionWebhook, NamespaceAutoProvision, NamespaceExists, NamespaceLifecycle, NodeDeclaredFeatureValidator, NodeRestriction, OwnerReferencesPermissionEnforcement, PersistentVolumeClaimResize, PodGroupProtection, PodNodeSelector, PodResizeValidator, PodSecurity, PodTolerationRestriction, PodTopologyLabels, Priority, ResourceQuota, RuntimeClass, ServiceAccount, StorageObjectInUseProtection, TaintNodesByCondition, ValidatingAdmissionPolicy, ValidatingAdmissionWebhook. Порядок розташування втулків у цьому прапорці не має значення.</p></td>
      </tr>
      <tr>
         <td colspan="2">--enable-aggregator-routing</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Вмикає маршрутизацію запитів агрегатора на IP точок доступу, а не на IP кластера.</p></td>
      </tr>
      <tr>
         <td colspan="2">--enable-bootstrap-token-auth</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Увімкніть, щоб дозволити використовувати секрети типу 'bootstrap.kubernetes.io/token' у просторі імен 'kube-system' для автентифікації за допомогою TLS-завантаження.</p></td>
      </tr>
      <tr>
         <td colspan="2">--enable-endpoint-load-metrics</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, вмикає звітування про метрики завантаження точки доступу Open Request Cost Aggregation (ORCA) у HTTP-заголовках відповіді для запитів із заголовком 'endpoint-load-metrics-request'. Для цього потрібно ввімкнути функціональну можливість RequestCostAggregation.</p></td>
      </tr>
      <tr>
         <td colspan="2">--enable-garbage-collector&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Вмикає загальний збирач сміття. МАЄ бути синхронізовано з відповідним прапорцем kube-controller-manager.</p></td>
      </tr>
      <tr>
         <td colspan="2">--enable-logs-handler</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, встановлює обробник /logs для журналів API-сервера.</p></td>
      </tr>
      <tr>
         <td colspan="2">--enable-priority-and-fairness&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо true, замініть обробник max-in-flight на покращений обробник, який ставить в чергу та розподіляє відправлення з пріоритетом та справедливістю</p></td>
      </tr>
      <tr>
         <td colspan="2">--encryption-provider-config string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл, що містить конфігурацію для провайдерів шифрування, які будуть використовуватися для зберігання секретів у etcd</p></td>
      </tr>
      <tr>
         <td colspan="2">--encryption-provider-config-automatic-reload</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Визначає, чи потрібно автоматично перезавантажувати файл, заданий за допомогою --encryption-provider-config, якщо зміниться його вміст на диску. Значення true вимикає можливість однозначно ідентифікувати окремі втулки KMS за допомогою точок доступу healthz API-сервера.</p></td>
      </tr>
      <tr>
         <td colspan="2">--endpoint-reconciler-type string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "lease"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тип узгоджувача точок доступу: master-count, lease або none. Значення master-count застаріле й буде вилучене в наступному випуску.</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-cafile string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл центру сертифікації SSL, який використовується для захисту звʼязку etcd.</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-certfile string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл SSL-сертифікату, який використовується для захисту звʼязку etcd.</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-compaction-interval duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 5m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Інтервал між запитами на ущільнення. Якщо значення 0, API-сервер не надсилає запити на ущільнення.</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-count-metric-poll-period duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Частота опитування etcd для кількості ресурсів за типом. 0 вимикає збір метрик.</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-db-metric-poll-interval duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 30s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Інтервал запитів на опитування etcd та оновлення метрики. 0 вимикає збір метрики</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-healthcheck-timeout duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 2s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тайм-аут для перевірки стану etcd.</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-keyfile string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл ключа SSL, який використовується для захисту комунікації etcd.</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-prefix string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "/registry"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Префікс для додавання до всіх шляхів до ресурсів у etcd.</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-readycheck-timeout duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 2s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тайм-аут для перевірки готовності etcd</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-servers strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список etcd серверів для зʼєднання (scheme://ip: port), через кому.</p></td>
      </tr>
      <tr>
         <td colspan="2">--etcd-servers-overrides strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Окремі перевизначення серверів etcd для кожного ресурсу, через кому. Формат перевизначення: група/ресурс#сервери, де сервери — це URL-адреси, розділені крапкою з комою. Зауважте, що це стосується лише ресурсів, скомпільованих у цей двійковий файл сервера? напр. &quot;/pods#http://etcd4:2379;http://etcd5:2379,/events#http://etcd6:2379&quot;</p></td>
      </tr>
      <tr>
         <td colspan="2">--event-ttl duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1h0m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Кількість часу для збереження подій.</p></td>
      </tr>
      <tr>
         <td colspan="2">--external-hostname string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Імʼя хоста, яке використовуватиметься під час генерації зовнішніх URL-адрес для цього API-сервера (наприклад, Swagger API Docs або OpenID Discovery).</p></td>
      </tr>
      <tr>
         <td colspan="2">--feature-gates colonSeparatedMultimapStringString</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список пар, розділених комами, component:key=value, що визначають стан функціональних можливостей альфа- та експериментального рівнів у різних компонентах.<br/>
         Якщо компонент не вказано, типово використовується &quot;kube&quot;. Цей прапорець можна викликати багаторазово. Наприклад: --feature-gates 'wardle:featureA=true,wardle:featureB=false' --feature-gates 'kube:featureC=true'. Можливі варіанти:<br/>
         kube:APIResponseCompression=true|false (BETA - default=true)<br/>
         kube:APIServerIdentity=true|false (BETA - default=true)<br/>
         kube:APIServerWebhookAuthenticationToken=true|false (ALPHA - default=false)<br/>
         kube:APIServingWithRoutine=true|false (ALPHA - default=false)<br/>
         kube:AllAlpha=true|false (ALPHA - default=false)<br/>
         kube:AllBeta=true|false (BETA - default=false)<br/>
         kube:AllocatorPoolBufferCap=true|false (BETA - default=true)<br/>
         kube:AllowParsingUserUIDFromCertAuth=true|false (BETA - default=true)<br/>
         kube:AllowUnsafeMalformedObjectDeletion=true|false (BETA - default=true)<br/>
         kube:AtomicFIFO=true|false (BETA - default=true)<br/>
         kube:AtomicWriteVolumeUserFields=true|false (BETA - default=true)<br/>
         kube:CBORServingAndStorage=true|false (ALPHA - default=false)<br/>
         kube:CPUManagerPolicyAlphaOptions=true|false (ALPHA - default=false)<br/>
         kube:CPUManagerPolicyBetaOptions=true|false (BETA - default=true)<br/>
         kube:CRDObservedGenerationTracking=true|false (BETA - default=true)<br/>
         kube:CRIListStreaming=true|false (BETA - default=true)<br/>
         kube:CSIControllerGetNodeInfo=true|false (ALPHA - default=false)<br/>
         kube:CSIGlobalMountReconstruction=true|false (ALPHA - default=false)<br/>
         kube:CSIVolumeHealth=true|false (ALPHA - default=false)<br/>
         kube:CertificateSigningRequestMLDSA=true|false (BETA - default=false), or CertificateSigningRequestMLDSA=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         kube:CgroupNamespacesSupport=true|false (ALPHA - default=false)<br/>
         kube:CgroupOptions=true|false (ALPHA - default=false)<br/>
         kube:ClearingNominatedNodeNameAfterBinding=true|false (BETA - default=true)<br/>
         kube:ClientsAllowCARotation=true|false (BETA - default=true)<br/>
         kube:ClientsAllowCBOR=true|false (ALPHA - default=false)<br/>
         kube:ClientsAllowConnectionPool=true|false (BETA - default=true)<br/>
         kube:ClientsAllowConnectionPoolFailureAvoidance=true|false (BETA - default=true)<br/>
         kube:ClientsAllowTLSCacheGC=true|false (BETA - default=true)<br/>
         kube:ClientsPreferCBOR=true|false (ALPHA - default=false)<br/>
         kube:CloudControllerManagerWatchBasedRoutesReconciliation=true|false (BETA - default=false)<br/>
         kube:CloudControllerManagerWebhook=true|false (ALPHA - default=false)<br/>
         kube:CloudNodeAdditionalLabelsReconciliation=true|false (ALPHA - default=false)<br/>
         kube:ComponentFlagz=true|false (BETA - default=true)<br/>
         kube:ComponentStatusz=true|false (BETA - default=true)<br/>
         kube:CompositePodGroup=true|false (BETA - default=false)<br/>
         kube:ConcurrentWatchObjectDecode=true|false (BETA - default=true)<br/>
         kube:ConditionalAuthorization=true|false (ALPHA - default=false)<br/>
         kube:ConsistentGetFromCache=true|false (BETA - default=true)<br/>
         kube:ConsistentListFromCacheSkipTimeoutFallback=true|false (ALPHA - default=false)<br/>
         kube:ConstrainedImpersonation=true|false (BETA - default=true)<br/>
         kube:ContainerCheckpoint=true|false (BETA - default=true)<br/>
         kube:ContainerRestartRules=true|false (BETA - default=true)<br/>
         kube:ContainerScopedProbes=true|false (ALPHA - default=false)<br/>
         kube:ContainerStopSignals=true|false (BETA - default=true)<br/>
         kube:ContextualLogging=true|false (BETA - default=true)<br/>
         kube:ControllerManagerReleaseLeaderElectionLockOnExit=true|false (ALPHA - default=false)<br/>
         kube:CoordinatedLeaderElection=true|false (BETA - default=false)<br/>
         kube:CrossNamespaceVolumeDataSource=true|false (ALPHA - default=false)<br/>
         kube:DRADerivedAttributes=true|false (ALPHA - default=false)<br/>
         kube:DRADeviceCompatibilityGroups=true|false (ALPHA - default=false)<br/>
         kube:DRAExtendedResourceCapacity=true|false (ALPHA - default=false)<br/>
         kube:DRAListTypeAttributes=true|false (BETA - default=true)<br/>
         kube:DRANodeAllocatableResources=true|false (BETA - default=false), or DRANodeAllocatableResources=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         kube:DRAOptionalNodeOperations=true|false (BETA - default=true)<br/>
         kube:DRAPartitionableDevicesType=true|false (ALPHA - default=false)<br/>
         kube:DRAPreemption=true|false (ALPHA - default=false)<br/>
         kube:DRAResourceClaimGranularStatusAuthorization=true|false (BETA - default=true)<br/>
         kube:DRAResourcePoolStatus=true|false (ALPHA - default=false)<br/>
         kube:DRASchedulerFilterTimeout=true|false (BETA - default=true)<br/>
         kube:DRASharedConsumableCapacity=true|false (ALPHA - default=false)<br/>
         kube:DRAWorkloadResourceClaims=true|false (BETA - default=false)<br/>
         kube:DeclarativeValidationBeta=true|false (BETA - default=true)<br/>
         kube:DefaultPodSysctls=true|false (BETA - default=true)<br/>
         kube:DeploymentReplicaSetTerminatingReplicas=true|false (BETA - default=true)<br/>
         kube:DetectCacheInconsistency=true|false (BETA - default=true)<br/>
         kube:DynamicContainers=true|false (ALPHA - default=false)<br/>
         kube:DynamicNodeLocalEphemeralVolumes=true|false (ALPHA - default=false)<br/>
         kube:EmptyDirVolumeMode=true|false (BETA - default=true)<br/>
         kube:EnvFiles=true|false (BETA - default=true)<br/>
         kube:EtcdRangeStream=true|false (BETA - default=true)<br/>
         kube:EventedPLEG=true|false (ALPHA - default=false)<br/>
         kube:EvictionRequestAPI=true|false (ALPHA - default=false)<br/>
         kube:ExcludeAdmissionWebhookVirtualResources=true|false (BETA - default=true)<br/>
         kube:GRPCContainerProbeTLS=true|false (BETA - default=true)<br/>
         kube:GenericWorkload=true|false (BETA - default=false)<br/>
         kube:GracefulNodeShutdown=true|false (BETA - default=true)<br/>
         kube:GracefulNodeShutdownBasedOnPodPriority=true|false (BETA - default=true)<br/>
         kube:H2CContainerProbe=true|false (BETA - default=true)<br/>
         kube:HPAOptimizedSelectorStore=true|false (BETA - default=true)<br/>
         kube:HPAScaleToZero=true|false (BETA - default=true)<br/>
         kube:HugepageAwareEviction=true|false (BETA - default=true)<br/>
         kube:ImageVolumeWithDigest=true|false (ALPHA - default=false)<br/>
         kube:InOrderInformersBatchProcess=true|false (BETA - default=true)<br/>
         kube:InPlaceNodeResourceResize=true|false (ALPHA - default=false)<br/>
         kube:InPlacePodVerticalScalingExclusiveCPUs=true|false (ALPHA - default=false)<br/>
         kube:InPlacePodVerticalScalingExclusiveMemory=true|false (ALPHA - default=false)<br/>
         kube:InPlacePodVerticalScalingMemoryBackedVolumes=true|false (BETA - default=true)<br/>
         kube:InPlacePodVerticalScalingSchedulerPreemption=true|false (BETA - default=true)<br/>
         kube:InterPodAffinityHostnameFastPath=true|false (ALPHA - default=false)<br/>
         kube:KubeAPIServerWorkloadsTrust=true|false (ALPHA - default=false)<br/>
         kube:KubeProxyNFTablesLocalhostNodePorts=true|false (BETA - default=true)<br/>
         kube:KubeServingCertificatesSigner=true|false (ALPHA - default=false)<br/>
         kube:KubeletAllocatedPodsEndpoint=true|false (ALPHA - default=false)<br/>
         kube:KubeletCrashLoopBackOffMax=true|false (BETA - default=true)<br/>
         kube:KubeletEnsureSecretPulledImages=true|false (BETA - default=true)<br/>
         kube:KubeletInUserNamespace=true|false (BETA - default=true)<br/>
         kube:KubeletSeparateDiskGC=true|false (BETA - default=true)<br/>
         kube:KubeletServiceAccountTokenForCredentialProviders=true|false (BETA - default=true)<br/>
         kube:LeaderElectionRecovery=true|false (ALPHA - default=false)<br/>
         kube:ListFromCacheSnapshot=true|false (BETA - default=true)<br/>
         kube:LocalStorageCapacityIsolationFSQuotaMonitoring=true|false (BETA - default=false)<br/>
         kube:LoggingAlphaOptions=true|false (ALPHA - default=false)<br/>
         kube:LoggingBetaOptions=true|false (BETA - default=true)<br/>
         kube:ManagedFieldsOptOut=true|false (ALPHA - default=false)<br/>
         kube:ManagedFieldsOptOutClient=true|false (ALPHA - default=false)<br/>
         kube:ManifestBasedAdmissionControlConfig=true|false (BETA - default=true)<br/>
         kube:MatchLabelKeysInPodTopologySpread=true|false (BETA - default=true)<br/>
         kube:MatchLabelKeysInPodTopologySpreadSelectorMerge=true|false (BETA - default=true)<br/>
         kube:MaxUnavailableStatefulSet=true|false (BETA - default=true)<br/>
         kube:MemoryQoS=true|false (BETA - default=true)<br/>
         kube:MutablePVNodeAffinity=true|false (ALPHA - default=false)<br/>
         kube:MutablePodResourcesForSuspendedJobs=true|false (BETA - default=true)<br/>
         kube:MutableSchedulingDirectivesForSuspendedJobs=true|false (BETA - default=true)<br/>
         kube:NFTablesNetlink=true|false (BETA - default=true)<br/>
         kube:NativeHistograms=true|false (BETA - default=true)<br/>
         kube:NetworkIsolatedPods=true|false (ALPHA - default=false)<br/>
         kube:NodeControllerLeaseCircuitBreaker=true|false (BETA - default=true)<br/>
         kube:NodeLifecycleConditions=true|false (ALPHA - default=false)<br/>
         kube:NodeMemoryReservationPolicy=true|false (ALPHA - default=false)<br/>
         kube:NominatedNodeNameForExpectation=true|false (BETA - default=true)<br/>
         kube:OpenAPIEnums=true|false (BETA - default=true)<br/>
         kube:OpenAPIV2LazyBuild=true|false (BETA - default=true)<br/>
         kube:OpportunisticBatching=true|false (BETA - default=true)<br/>
         kube:PerPodPIDLimit=true|false (ALPHA - default=false)<br/>
         kube:PersistentVolumeClaimUnusedSinceTime=true|false (BETA - default=true)<br/>
         kube:PodAndContainerStatsFromCRI=true|false (BETA - default=false)<br/>
         kube:PodCertificateMLDSA=true|false (BETA - default=false), or PodCertificateMLDSA=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         kube:PodDeletionCost=true|false (BETA - default=true)<br/>
         kube:PodFailurePolicyName=true|false (ALPHA - default=false)<br/>
         kube:PodLevelResourceManagers=true|false (BETA - default=false)<br/>
         kube:PodLevelResourcesFixInitContainerLimits=true|false (BETA - default=true)<br/>
         kube:PodLogsQuerySplitStreams=true|false (ALPHA - default=false)<br/>
         kube:PodTopologyLabelsAdmission=true|false (BETA - default=true)<br/>
         kube:PodsAPI=true|false (BETA - default=true)<br/>
         kube:QOSReserved=true|false (ALPHA - default=false)<br/>
         kube:ReduceDefaultCrashLoopBackOffDecay=true|false (ALPHA - default=false)<br/>
         kube:ReloadKubeletClientCAFile=true|false (BETA - default=true)<br/>
         kube:ReloadKubeletServerCertificateFile=true|false (BETA - default=true)<br/>
         kube:RemoteRequestHeaderUID=true|false (BETA - default=true)<br/>
         kube:RequestCostAggregation=true|false (ALPHA - default=false)<br/>
         kube:ResourceHealthStatus=true|false (BETA - default=true)<br/>
         kube:ResourceHealthStatusMessage=true|false (BETA - default=true)<br/>
         kube:RestartAllContainersOnContainerExits=true|false (BETA - default=true)<br/>
         kube:RotateKubeletServerCertificate=true|false (BETA - default=true)<br/>
         kube:RuntimeClassInImageCriApi=true|false (ALPHA - default=false)<br/>
         kube:SchedulerAsyncAPICalls=true|false (BETA - default=false)<br/>
         kube:SchedulerAsyncPreemption=true|false (BETA - default=true)<br/>
         kube:SchedulerPopFromBackoffQ=true|false (BETA - default=true)<br/>
         kube:SchedulerPreQueueingHints=true|false (BETA - default=true)<br/>
         kube:SecurityProfileOCI=true|false (ALPHA - default=false)<br/>
         kube:ServiceAccountNodeAudienceRestriction=true|false (BETA - default=true)<br/>
         kube:ServiceAccountTokenMLDSA=true|false (BETA - default=false), or ServiceAccountTokenMLDSA=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         kube:ShardedListAndWatch=true|false (BETA - default=true)<br/>
         kube:SizeBasedListCostEstimate=true|false (BETA - default=true)<br/>
         kube:StaleControllerConsistencyDaemonSet=true|false (BETA - default=true)<br/>
         kube:StaleControllerConsistencyHPA=true|false (BETA - default=true)<br/>
         kube:StaleControllerConsistencyJob=true|false (BETA - default=true)<br/>
         kube:StaleControllerConsistencyReplicaSet=true|false (BETA - default=true)<br/>
         kube:StaleControllerConsistencyStatefulSet=true|false (BETA - default=true)<br/>
         kube:StatefulSetRecreateStrategy=true|false (BETA - default=true)<br/>
         kube:StatefulSetSemanticRevisionComparison=true|false (BETA - default=true)<br/>
         kube:StorageCapacityScoring=true|false (BETA - default=true)<br/>
         kube:StorageVersionAPI=true|false (ALPHA - default=false)<br/>
         kube:StorageVersionHash=true|false (BETA - default=true)<br/>
         kube:StructuredAuthenticationConfigurationEgressSelector=true|false (BETA - default=true)<br/>
         kube:StructuredAuthenticationConfigurationJWKSMetrics=true|false (BETA - default=true)<br/>
         kube:TaintTolerationComparisonOperators=true|false (ALPHA - default=false)<br/>
         kube:TokenRequestServiceAccountUIDValidation=true|false (BETA - default=true)<br/>
         kube:TopologyAwareWorkloadScheduling=true|false (BETA - default=false)<br/>
         kube:TopologyManagerPolicyAlphaOptions=true|false (ALPHA - default=false)<br/>
         kube:TopologyManagerPolicyBetaOptions=true|false (BETA - default=true)<br/>
         kube:UnauthenticatedHTTP2DOSMitigation=true|false (BETA - default=true)<br/>
         kube:UnknownVersionInteroperabilityProxy=true|false (BETA - default=true)<br/>
         kube:UnlockWhileProcessingFIFO=true|false (BETA - default=true)<br/>
         kube:UserNamespacesHostNetworkSupport=true|false (ALPHA - default=false)<br/>
         kube:VolumeBindMountOptions=true|false (ALPHA - default=false)<br/>
         kube:VolumeLimitScaling=true|false (BETA - default=true)<br/>
         kube:WatchCacheStallResume=true|false (BETA - default=true)<br/>
         kube:WatchFromStorageWithoutPrevKV=true|false (BETA - default=true)<br/>
         kube:WatchListClientConcurrentDecoding=true|false (BETA - default=true)<br/>
         kube:WatchListCompression=true|false (BETA - default=true)<br/>
         kube:WebhookRoundTripLoadBalancing=true|false (BETA - default=true)<br/>
         kube:WindowsCPUAndMemoryAffinity=true|false (BETA - default=true)<br/>
         kube:WindowsGracefulNodeShutdown=true|false (BETA - default=true)<br/>
         kube:WorkloadControlledSwap=true|false (ALPHA - default=false)<br/>
         kube:WorkloadWithDeployment=true|false (ALPHA - default=false)<br/>
         kube:WorkloadWithJob=true|false (BETA - default=false)</p></td>
      </tr>
      <tr>
         <td colspan="2">--goaway-chance float</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Щоб запобігти застряганню HTTP/2-клієнтів на одному API-сервері, випадково закриває зʼєднання (GOAWAY). Інші запити клієнта не будуть зачеплені, і клієнт відновить зʼєднання, ймовірно, потрапивши на інший API-сервер після повторного проходження через балансувальник навантаження. Цей аргумент задає частку запитів, для яких надсилається GOAWAY. Кластери з одним API-сервером або ті, що не використовують балансувальник навантаження, НЕ повинні вмикати цей параметр. Мінімальне значення — 0 (вимкнено), максимальне — 0.02 (1/50 запитів); 0.001 (1/1000) є рекомендованим початковим значенням.</p></td>
      </tr>
      <tr>
         <td colspan="2">-h, --help</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Довідка kube-apiserver</p></td>
      </tr>
      <tr>
         <td colspan="2">--http2-max-streams-per-connection int</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Обмеження, яке сервер надає клієнтам на максимальну кількість потоків у зʼєднанні HTTP/2. Нуль означає використання типового значення golang.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kubelet-certificate-authority string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файлу сертифіката центру сертифікації.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kubelet-client-certificate string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файлу клієнтського сертифіката для TLS.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kubelet-client-key string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файлу клієнтського ключа для TLS.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kubelet-preferred-address-types strings&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "Hostname,InternalDNS,InternalIP,ExternalDNS,ExternalIP"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список бажаних типів NodeAddressTypes для зʼєднань kubelet.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kubelet-timeout duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 5s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Таймаут для операцій kubelet.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kubernetes-service-node-port int</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення відмінне від нуля, служба Kubernetes, яку створює та підтримує API-сервер, матиме тип NodePort і використовуватиме його як значення порту. Якщо значення дорівнює нулю, ця служба матиме тип ClusterIP.</p></td>
      </tr>
      <tr>
         <td colspan="2">--lease-reuse-duration-seconds int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 60</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Час у секундах, протягом якого кожна оренда використовується повторно. Менше значення допоможе уникнути повторного використання однієї і тієї ж оренди великою кількістю обʼєктів. Зауважте, що занадто мале значення може спричинити проблеми з продуктивністю на рівні сховища.</p></td>
      </tr>
      <tr>
         <td colspan="2">--livez-grace-period duration</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Цей параметр задає максимальний час, за який API-сервер має завершити послідовність запуску й стати активним. Від моменту запуску API-сервера й до завершення цього часу /livez вважатиме, що незавершені хуки запуску успішно завершаться, і повертатиме значення true.</p></td>
      </tr>
      <tr>
         <td colspan="2">--log-flush-frequency duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 5s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна кількість секунд між очищеннями логів</p></td>
      </tr>
      <tr>
         <td colspan="2">--log-text-info-buffer-size quantity</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>[Alpha] У текстовому форматі з розділеними потоками виводу інформаційні повідомлення можуть буферизуватися на деякий час для підвищення продуктивності. Стандартне значення, рівне нулю байт, вимикає буферизацію. Розмір можна вказати як кількість байт (512), кратну 1000 (1K), кратну 1024 (2Ki) або степінь (3M, 4G, 5Mi, 6Gi). Увімкніть функцію LoggingAlphaOptions, щоб скористатися цією можливістю.</p></td>
      </tr>
      <tr>
         <td colspan="2">--log-text-split-stream</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>[Alpha] У текстовому форматі записувати повідомлення про помилки до stderr та інформаційні повідомлення до stdout. Стандартно до stdout записується один потік. Увімкніть функцію LoggingAlphaOptions, щоб скористатися цією можливістю.</p></td>
      </tr>
      <tr>
         <td colspan="2">--logging-format string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "text"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Задає формат логу. Дозволені формати: &quot;text&quot;.</p></td>
      </tr>
      <tr>
         <td colspan="2">--max-connection-bytes-per-sec int</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо ненульове, обмежити кожне зʼєднання користувача до цієї кількості байт/сек. Наразі застосовується лише до довготривалих запитів.</p></td>
      </tr>
      <tr>
         <td colspan="2">--max-mutating-requests-inflight int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 200</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Цей та --max-requests-inflight підсумовуються для визначення загального ліміту паралелізму сервера (який має бути додатнім), якщо --enable-priority-and-fairness має значення true. В іншому випадку цей прапорець обмежує максимальну кількість запитів, що змінюються у процесі виконання, або нульове значення повністю вимикає обмеження.</p></td>
      </tr>
      <tr>
         <td colspan="2">--max-requests-inflight int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 400</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Це значення та --max-mutating-requests-inflight підсумовуються для визначення загального ліміту паралелізму сервера (який має бути додатнім), якщо --enable-priority-and-fairness має значення true. В іншому випадку цей прапорець обмежує максимальну кількість запитів, що не змінюються у процесі виконання, або нульове значення повністю вимикає ліміт.</p></td>
      </tr>
      <tr>
         <td colspan="2">--min-compatibility-version strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Мінімальна версія компонентів панелі управління, з якою повинен бути сумісний сервер. <br/>Повинна бути меншою або дорівнювати емульованій версії. Формат версії може бути тільки major.minor, наприклад: '--min-compatibility-version=wardle=1.2,kube=1.31'.<br/>Варіанти: kube=1.35..1.38 (Стандартно: 1.37)<br/>Якщо компонент не вказано, типово використовується &quot;kube&quot;.</p></td>
      </tr>
      <tr>
         <td colspan="2">--min-request-timeout int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1800</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Необовʼязкове поле, що вказує мінімальну кількість секунд, протягом яких обробник повинен тримати запит відкритим, перш ніж завершити його виконання. Наразі виконується лише обробником запитів watch, який обирає випадкове значення вище цього числа як таймаут зʼєднання, щоб розподілити навантаження.</p></td>
      </tr>
      <tr>
         <td colspan="2">--oidc-ca-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено, сертифікат сервера OpenID буде перевірено одним з центрів сертифікації в oidc-ca-файлі, інакше буде використано кореневий центр сертифікації хоста.</p></td>
      </tr>
      <tr>
         <td colspan="2">--oidc-client-id string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Ідентифікатор клієнта для клієнта OpenID Connect повинен бути встановлений, якщо встановлено oidc-issuer-url.</p></td>
      </tr>
      <tr>
         <td colspan="2">--oidc-groups-claim string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо вказано, імʼя власного запиту OpenID Connect для вказівки груп користувачів. Очікується, що значенням параметра буде рядок або масив рядків. Цей прапорець є експериментальним, будь ласка, зверніться до документації з автентифікації для отримання більш детальної інформації.</p></td>
      </tr>
      <tr>
         <td colspan="2">--oidc-groups-prefix string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо вказано, до всіх груп буде додано цей префікс, щоб запобігти конфліктам з іншими стратегіями автентифікації.</p></td>
      </tr>
      <tr>
         <td colspan="2">--oidc-issuer-url string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>URL-адреса емітента OpenID, приймається тільки схема HTTPS. Якщо встановлено, він буде використаний для перевірки OIDC JSON Web Token (JWT).</p></td>
      </tr>
      <tr>
         <td colspan="2">--oidc-required-claim &lt;comma-separated 'key=value' pairs&gt;</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Пара key=value, яка описує необхідний реквізит в ідентифікаторі. Якщо встановлено, перевіряється, що реквізит присутній в ідентифікаторі з відповідним значенням. Повторіть цей прапорець, щоб вказати декілька реквізитів.</p></td>
      </tr>
      <tr>
         <td colspan="2">--oidc-signing-algs strings&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "RS256"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список дозволених алгоритмів асиметричного підпису JOSE через кому. JWT з підтримуваними значеннями заголовка 'alg': RS256, RS384, RS512, ES256, ES384, ES512, PS256, PS384, PS512. Значення визначені в RFC 7518 https://tools.ietf.org/html/rfc7518#section-3.1.</p></td>
      </tr>
      <tr>
         <td colspan="2">--oidc-username-claim string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "sub"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Запит OpenID для використання в якості імені користувача. Зауважте, що не гарантується унікальність та незмінність запитів, відмінних від типового ('sub'). Цей прапорець є експериментальним, будь ласка, зверніться до документації з автентифікації для отримання більш детальної інформації.</p></td>
      </tr>
      <tr>
         <td colspan="2">--oidc-username-prefix string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо вказано, всі імена користувачів будуть доповнені цим значенням. Якщо не вказано, до імен користувачів, відмінних від "email", буде додано префікс URL-адреси емітента, щоб уникнути зіткнень. Щоб пропустити будь-яку префіксацію, вкажіть значення '-'.</p></td>
      </tr>
      <tr>
         <td colspan="2">--peer-advertise-ip string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено й увімкнено функціональну можливість UnknownVersionInteroperabilityProxy, цю IP-адресу використовуватимуть однорангові сервери kube-apiserver для проксіювання запитів до цього kube-apiserver, коли одноранговий сервер не може обробити запит через невідповідність версій між серверами kube-apiserver. Цей прапорець використовують лише в кластерах із кількома серверами kube-apiserver для забезпечення високої доступності.</p></td>
      </tr>
      <tr>
         <td colspan="2">--peer-advertise-port string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено цей прапорець і ввімкнено функціональну можливість UnknownVersionInteroperabilityProxy, цей порт використовуватимуть однорангові сервери kube-apiserver для проксіювання запитів до цього kube-apiserver, коли одноранговий сервер не може обробити запит через невідповідність версій між серверами kube-apiserver. Цей прапорець використовують лише в кластерах із кількома серверами kube-apiserver для забезпечення високої доступності.</p></td>
      </tr>
      <tr>
         <td colspan="2">--peer-ca-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено й увімкнено функціональну можливість UnknownVersionInteroperabilityProxy, цей файл використовуватиметься для перевірки сертифікатів TLS однорангових серверів kube-apiserver. Цей прапорець використовують лише в кластерах із кількома серверами kube-apiserver для забезпечення високої доступності.</p></td>
      </tr>
      <tr>
         <td colspan="2">--permit-address-sharing</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо це значення дорівнює true, SO_REUSEADDR буде використано при привʼязці порту. Це дозволяє паралельно привʼязуватись до підстановочних IP-адрес, таких як 0.0.0.0, і до конкретних IP-адрес, а також дозволяє уникнути очікування ядром звільнення сокетів у стані TIME_WAIT. [default=false]</p></td>
      </tr>
      <tr>
         <td colspan="2">--permit-port-sharing</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, SO_REUSEPORT буде використано при привʼязці порту, що дозволяє більш ніж одному екземпляру привʼязуватися до однієї адреси та порту. [default=false]</p></td>
      </tr>
      <tr>
         <td colspan="2">--profiling&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Увімкніть профілювання через веб-інтерфейс host:port/debug/pprof/</p></td>
      </tr>
      <tr>
         <td colspan="2">--proxy-client-cert-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Клієнтський сертифікат, що використовується для підтвердження особи агрегатора або kube-apiserver, коли необхідно здійснити виклик під час запиту. Це включає проксирування запитів до користувацького API-сервера та виклики до втулків допуску webhook. Очікується, що цей сертифікат містить підпис від CA, вказаного у прапорі --requestheader-client-ca-file. Цей CA публікується в configmap 'extension-apiserver-authentication' у просторі імен kube-system. Компоненти, що отримують виклики від kube-aggregator, повинні використовувати цей CA для виконання своєї частини взаємної TLS перевірки.</p></td>
      </tr>
      <tr>
         <td colspan="2">--proxy-client-key-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Приватний ключ для клієнтського сертифіката, що використовується для підтвердження особи агрегатора або kube-apiserver, коли необхідно здійснити виклик під час запиту. Це включає проксирування запитів до користувацького API-сервера та виклики до втулків допуску webhook.</p></td>
      </tr>
      <tr>
         <td colspan="2">--request-timeout duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Необовʼязкове поле, що вказує на тривалість, протягом якої обробник повинен тримати запит відкритим, перш ніж завершити його виконання. Це типовий таймаут для запитів, але його можна перевизначити за допомогою прапорців, таких як --min-request-timeout для певних типів запитів.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-allowed-names strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список загальних імен клієнтських сертифікатів, щоб дозволити вказувати імена користувачів у заголовках, визначених параметром --requestheader-username-headers. Якщо він порожній, можна використовувати будь-який сертифікат клієнта, підтверджений центрами сертифікації у файлі --requestheader-client-ca-file.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-client-ca-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Пакет кореневих сертифікатів для перевірки клієнтських сертифікатів на вхідних запитах перед тим, як довіряти імена користувачів у заголовках, визначених параметром --requestheader-username-headers. ПОПЕРЕДЖЕННЯ: зазвичай не залежить від авторизації, яку вже виконано для вхідних запитів.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-extra-headers-prefix strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список префіксів заголовків запитів для перевірки. Запропоновано X-Remote-Extra-.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-group-headers strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список заголовків запитів для перевірки на наявність груп. Пропонується X-Remote-Group.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-uid-headers strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список заголовків запитів для перевірки на наявність UID. Пропонується X-Remote-Uid. Потребує увімкнення функції RemoteRequestHeaderUID.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-username-headers strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список заголовків запитів для перевірки на наявність імен користувачів. X-Remote-User є поширеним.</p></td>
      </tr>
      <tr>
         <td colspan="2">--runtime-config &lt;comma-separated 'key=value' pairs&gt;</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Набір пар key=value, які вмикають або вимикають вбудовані API. Підтримувані параметри:<br/>
         v1=true|false для основної групи API<br/>
         &lt;group&gt;/&lt;version&gt;=true|false для певної групи API та версії (наприклад, apps/v1=true) <br/>
         api/all=true|false контролює всі версії API<br/>
         api/ga=true|false контролює всі версії API у формі v[0-9]+<br/>
         api/beta=true| false контролює всі версії API форми v[0-9]+beta[0-9]+<br/>
         api/alpha=true|false контролює всі версії API форми v[0-9]+alpha[0 -9]+<br/>
         api/legacy застаріло та буде видалено в наступній версії</p></td>
      </tr>
      <tr>
         <td colspan="2">--runtime-config-emulation-forward-compatible</td>
      </tr>
      <tr>
         <td></td><td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, API, ідентифіковані групою/версією, які ввімкнено в прапорці --runtime-config, будуть встановлені, навіть якщо він буде введено після версії емуляції. Якщо значення false, сервер не запуститься, якщо будь-які API, ідентифіковані групою/версією, які ввімкнено в прапорці --runtime-config, будуть введені після версії емуляції. Можна встановити значення true, лише якщо версія емуляції нижча за двійкову версію.</p></td>
      </tr>
      <tr>
         <td colspan="2">--secure-port int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 6443</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Порт, на якому буде обслуговуватися HTTPS з автентифікацією та авторизацією. Його не можна вимкнути за допомогою 0.</p></td>
      </tr>
      <tr>
         <td colspan="2">--service-account-extend-token-expiration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Вмикає прогнозоване продовження терміну дії облікового запису під час генерації токенів, що допомагає безпечному переходу від застарілих токенів до привʼязаних токенів облікових записів. Якщо цей прапорець увімкнено, термін дії токенів, що вводяться, буде подовжено до 1 року, щоб запобігти несподіваним збоям під час переходу, ігноруючи значення параметра service-account-max-token-expiration.</p></td>
      </tr>
      <tr>
         <td colspan="2">--service-account-issuer strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Ідентифікатор емітента токенів службового облікового запису. Емітент зазначатиме цей ідентифікатор у полі &quot;iss&quot; токенів, які він видає. Це значення може бути рядком або URI. Якщо параметр не містить дійсного URI відповідно до специфікації OpenID Discovery 1.0, функціональна можливість ServiceAccountIssuerDiscovery залишатиметься вимкненою, навіть якщо для неї встановлено значення true. Наполегливо рекомендується, щоб це значення відповідало специфікації OpenID: https://openid.net/specs/openid-connect-discovery-1_0.html. На практиці це означає, що service-account-issuer має бути HTTPS URL-адресою. Також наполегливо рекомендується, щоб за цією URL-адресою були доступні документи виявлення OpenID за адресою {service-account-issuer}/.well-known/openid-configuration. Якщо прапорець указано кілька разів, перше значення використовуватиметься для генерації токенів, а всі значення визначатимуть прийнятні емітенти.</p></td>
      </tr>
      <tr>
         <td colspan="2">--service-account-jwks-uri string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Перевизначає URI для набору веб-ключів JSON (JSON Web Key Set) у документі виявлення, що надсилається за адресою /.well-known/openid-configuration. Цей прапорець корисний, якщо документ виявлення та набір ключів надаються сторонам, що довіряють, за URL-адресою, відмінною від зовнішньої URL-адреси сервера API (автоматично визначеною або перевизначеною за допомогою external-hostname).</p></td>
      </tr>
      <tr>
         <td colspan="2">--service-account-key-file strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл із приватними або відкритими ключами RSA чи ECDSA формату X.509, закодованими в PEM, для перевірки токенів службових облікових записів. У файлі може бути кілька ключів, а прапорець можна вказувати кілька разів із різними файлами. Якщо цей прапорець не вказано, використовується --tls-private-key-file. Його потрібно вказати, якщо задано --service-account-signing-key-file.</p></td>
      </tr>
      <tr>
         <td colspan="2">--service-account-lookup&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо true, підтвердити наявність токенів ServiceAccount в etcd як частину автентифікації.</p></td>
      </tr>
      <tr>
         <td colspan="2">--service-account-max-token-expiration duration</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальний термін дії токена, створеного емітентом токенів службового облікового запису. Якщо запитується дійсний TokenRequest з тривалістю дії, що перевищує це значення, буде випущено токен з тривалістю дії, що дорівнює цьому значенню.</p></td>
      </tr>
      <tr>
         <td colspan="2">--service-account-signing-endpoint string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до сокета, який прослуховує зовнішній підписувач JWT. Цей прапорець є взаємовиключним з --service-account-signing-key-file та --service-account-key-file. Потребує ввімкнення функціональної можливості ExternalServiceAccountTokenSigner.</p></td>
      </tr>
      <tr>
         <td colspan="2">--service-account-signing-key-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файлу, який містить поточний приватний ключ емітента токенів службового облікового запису. Цим приватним ключем емітент підписуватиме видані токени ідентифікаторів.</p></td>
      </tr>
      <tr>
         <td colspan="2">--service-cluster-ip-range string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Діапазон IP-адрес у нотації CIDR, з якого призначаються IP-адреси сервісів кластера. Він не повинен перетинатися з діапазонами IP-адрес, призначеними вузлам або Podʼам. Максимальний допустимий діапазон — два двостекові CIDR.</p></td>
      </tr>
      <tr>
         <td colspan="2">--service-node-port-range &lt;a string in the form 'N1-N2'&gt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 30000-32767</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Діапазон портів для резервування для сервісів з видимістю NodePort.  Він не повинен перетинатися з ефемерним діапазоном портів на вузлах.  Приклад: '30000-32767'. Включно з обох кінців діапазону.</p></td>
      </tr>
      <tr>
         <td colspan="2">--show-hidden-metrics-for-version string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Попередня версія, для якої ви хочете показати приховані метрики. Значення має лише попередня мінорна версія, інші значення не будуть дозволені. Формат: &lt;major&gt;.&lt;minor&gt;, наприклад: '1.16'. Мета цього формату - переконатися, що ви маєте можливість помітити, що наступний реліз приховує додаткові метрики, замість того, щоб дивуватися, коли вони будуть назавжди вилучені в наступному релізі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--shutdown-delay-duration duration</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Час затримки завершення роботи. Протягом цього часу сервер продовжує обслуговувати запити у звичайному режимі. Точки доступу /healthz і /livez повертатимуть успішне завершення, але /readyz одразу ж поверне помилку. Належне завершення роботи почнється після закінчення цієї затримки. Це може бути використано для того, щоб дозволити балансувальнику навантаження припинити надсилання трафіку на цей сервер.</p></td>
      </tr>
      <tr>
         <td colspan="2">--shutdown-send-retry-after</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, HTTP-сервер продовжуватиме прослуховування доти, доки всі недовготривалі запити у процесі виконання не будуть вичерпані, під час цього вікна всі вхідні запити будуть відхилені з кодом статусу 429 та заголовком відповіді "Retry-After", крім того, встановлюється заголовок відповіді "Connection: close" для того, щоб розірвати TCP-зʼєднання, коли воно не виконується.</p></td>
      </tr>
      <tr>
         <td colspan="2">--shutdown-watch-termination-grace-period duration</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Цей параметр задає максимальну тривалість пільгового періоду, протягом якого API-сервер чекатиме завершення активних запитів watch під час періоду коректного вимкнення сервера.</p></td>
      </tr>
      <tr>
         <td colspan="2">--storage-backend string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Бекенд сховища для збереження даних. Параметри: 'etcd3' (типово).</p></td>
      </tr>
      <tr>
         <td colspan="2">--storage-compression-config string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл із StorageCompressionConfiguration, який визначає, які ресурси стискати перед збереженням у etcd.</p></td>
      </tr>
      <tr>
         <td colspan="2">--storage-initialization-timeout duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальний час очікування ініціалізації сховища, перш ніж API-сервер буде оголошено готовим. Стандартно — 1m.</p></td>
      </tr>
      <tr>
         <td colspan="2">--storage-media-type string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "application/vnd.kubernetes.protobuf"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тип носія для зберігання обʼєктів у сховищі. Деякі ресурси або бекенди сховища можуть підтримувати лише певний тип носія і ігноруватимуть цей параметр. Підтримувані медіа-типи: [application/json, application/yaml, application/vnd.kubernetes.protobuf].</p></td>
      </tr>
      <tr>
         <td colspan="2">--strict-transport-security-directives strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список директив для HSTS через кому. Якщо цей список порожній, то директиви HSTS не будуть додані. Приклад: 'max-age=31536000,includeSubDomains,preload'</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-cert-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл, що містить типовий сертифікат x509 для HTTPS. (Сертифікат центру сертифікації, якщо такий є, додається після сертифіката сервера). Якщо HTTPS-сервіс увімкнено, а --tls-cert-file і --tls-private-key-file не вказано, для публічної адреси буде згенеровано самопідписаний сертифікат і ключ, які буде збережено в теці, вказаній в --cert-dir.</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-cipher-suites strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Розділений комами список наборів шифрів для сервера. Якщо не вказано, буде використано типовий набір шифрів Go.<br/>Значення, яким надається перевага: TLS_AES_128_GCM_SHA256, TLS_AES_256_GCM_SHA384, TLS_CHACHA20_POLY1305_SHA256, TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384, TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305, TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA, TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256, TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA, TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384, TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305, TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256.<br/>Небезпечні значення: TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDHE_ECDSA_WITH_RC4_128_SHA, TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256, TLS_ECDHE_RSA_WITH_RC4_128_SHA, TLS_RSA_WITH_3DES_EDE_CBC_SHA, TLS_RSA_WITH_AES_128_CBC_SHA, TLS_RSA_WITH_AES_128_CBC_SHA256, TLS_RSA_WITH_AES_128_GCM_SHA256, TLS_RSA_WITH_AES_256_CBC_SHA, TLS_RSA_WITH_AES_256_GCM_SHA384, TLS_RSA_WITH_RC4_128_SHA.</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-curve-preferences int32Slice&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default: []</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список числових значень Go crypto/tls CurveID, розділених комами, як дозволені механізми обміну ключами для сервера. Підтримувані значення залежать від версії Go, що використовується. Див. https://pkg.go.dev/crypto/tls#CurveID для значень, підтримуваних для кожної версії Go. Порядок списку ігнорується, а механізми обміну ключами обираються Go з цього списку за внутрішнім порядком переваг. Якщо не вказано, будуть використані типові криві Go.</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-min-version string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Мінімальна підтримувана версія TLS. Можливі значення: VersionTLS10, VersionTLS11, VersionTLS12, VersionTLS13</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-private-key-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл, що містить типовий приватний ключ x509, який відповідає --tls-cert-file.</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-sni-cert-key string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Пара шляхів до файлів сертифіката X.509 і приватного ключа, до яких за бажанням додається список шаблонів доменів у вигляді повних доменних імен, можливо, з префіксальними підстановними сегментами. У шаблонах доменів також можна вказувати IP-адреси, але лише якщо API-сервер має доступ до IP-адреси, яку запитує клієнт. Якщо шаблони доменів не задано, використовуються імена із сертифікатів. Збіги без підстановних знаків мають перевагу над збігами з підстановними знаками, а явні шаблони доменів мають перевагу над отриманими іменами. Для кількох пар ключа й сертифіката використовуйте --tls-sni-cert-key кілька разів. Приклади: &quot;example.crt,example.key&quot; або &quot;foo.crt,foo.key:*.foo.com,foo.com&quot;.</p></td>
      </tr>
      <tr>
         <td colspan="2">--token-auth-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено, файл, який буде використано для захисту захищеного порту сервера API за допомогою автентифікації за допомогою токенів.</p></td>
      </tr>
      <tr>
         <td colspan="2">--tracing-config-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл із конфігурацією трасування API-сервера.</p></td>
      </tr>
      <tr>
         <td colspan="2">-v, --v int</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>число рівня деталізації логу</p></td>
      </tr>
      <tr>
         <td colspan="2">--version version[=true]</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>--version, --version=raw виводить інформацію про версію та виходить; --version=vX.Y.Z... встановлює вказану версію</p></td>
      </tr>
      <tr>
         <td colspan="2">--vmodule pattern=N,...</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>список параметрів pattern=N, розділених комами, для файлового фільтрування логу (працює лише для текстового формату логу).</p></td>
      </tr>
      <tr>
         <td colspan="2">--watch-cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Увімкнути кешування watch на API-сервері.</p></td>
      </tr>
      <tr>
         <td colspan="2">--watch-cache-max-events int</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна кількість подій для кожного ресурсу, які кеш watch зберігає в історії. Спочатку історія коротка й за потреби збільшується до цього ліміту. Якщо значення дорівнює нулю, ліміт визначається вікном історії подій.</p></td>
      </tr>
      <tr>
         <td colspan="2">--watch-cache-sizes strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Налаштування розміру кешу watch для деяких ресурсів (pods, nodes тощо), розділені комами. Формат окремого налаштування: resource[.group]#size, де resource — назва ресурсу у множині малими літерами (без версії), group не вказується для ресурсів apiVersion v1 (застарілого основного API), а для інших вказується, size — число. Цей параметр застосовується лише до ресурсів, вбудованих в API-сервер, а не до ресурсів, визначених CRD або агрегованих із зовнішніх серверів; його враховують лише за ввімкненого watch-cache. Єдине значення розміру, яке має сенс задавати, — це нуль, який вимикає кешування watch для відповідного ресурсу. Усі ненульові значення еквівалентні й означають, що кешування watch для цього ресурсу не вимикається.</p></td>
      </tr>
   </tbody>
</table>
