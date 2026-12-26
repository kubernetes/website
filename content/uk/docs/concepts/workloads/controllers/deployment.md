---
title: Deployments
api_metadata:
- apiVersion: "apps/v1"
  kind: "Deployment"
feature:
  title: Автоматизоване розгортання та відкочування
  description: >
    Kubernetes поступово впроваджує зміни до вашого застосунку або його конфігурації, одночасно відстежуючи його стан, щоб переконатися, що він не припиняє роботу всіх робочих екземплярів застосунку одночасно. Якщо щось піде не так, Kubernetes відкотить зміни за вас. Скористайтесь перевагами зростаючої екосистеми рішень для розгортання.
description: >-
  Deployment керує набором Podʼів для запуску робочого навантаження застосунку, зазвичай такого, що не зберігає стан.
content_type: concept
weight: 10
hide_summary: true # Listed separately in section index
---

<!-- overview -->

_Deployment_ забезпечує декларативні оновлення для {{< glossary_tooltip text="Podʼів" term_id="pod" >}} та {{< glossary_tooltip term_id="replica-set" text="ReplicaSets" >}}.

Ви описуєте _бажаний стан_ у Deployment, і {{< glossary_tooltip text="контролер" term_id="controller" >}} Deployment змінює фактичний стан на бажаний з контрольованою швидкістю. Ви можете визначити Deployments для створення нових ReplicaSets або для видалення наявних Deployments і перейняття всіх їхніх ресурсів новими Deployments.

{{< note >}}
Не керуйте ReplicaSets, що належать Deployment. Розгляньте можливість створення тікета в основному репозиторії Kubernetes, якщо ваш випадок використання не врахований нижче.
{{< /note >}}

<!-- body -->

## Сценарії використання {#use-case}

Типові сценарії використання Deployments:

* [Створення Deployment для розгортання ReplicaSet](#creating-a-deployment). ReplicaSet створює Podʼи у фоновому режимі. Перевірте стан розгортання, щоб дізнатися, чи воно успішне.
* [Оголошення нового стану Podʼів](#updating-a-deployment) шляхом оновлення PodTemplateSpec в Deployment. Створюється новий ReplicaSet, і Deployment поступово нарощує кількість його елементів, водночас зменшуючи старий ReplicaSet, забезпечуючи контрольовану заміну Podʼів. Кожен новий ReplicaSet оновлює ревізію Deployment.
* [Відкочування до попередньої ревізії Deployment](#rolling-back-a-deployment), якщо поточний стан Deployment нестабільний. Кожне відкочування оновлює ревізію Deployment.
* [Масштабування Deployment для обробки більшого навантаження](#scaling-a-deployment).
* [Призупинення розгортання Deployment](#pausing-and-resuming-a-deployment), щоб застосувати кілька виправлень до його PodTemplateSpec, а потім відновити його для початку нового розгортання.
* [Використання стану Deployment](#deployment-status) як індикатора того, що розгортання застрягло.
* [Очищення старих ReplicaSets](#clean-up-policy), які вам більше не потрібні.

## Створення Deployment {#creating-a-deployment}

Розглянемо приклад Deployment. Він створює ReplicaSet для запуску трьох Podʼів `nginx`:

{{% code_sample file="controllers/nginx-deployment.yaml" %}}

У цьому прикладі:

* Створюється Deployment з назвою `nginx-deployment`, назва вказується в полі `.metadata.name`. Ця назва буде основою для ReplicaSets та Podʼів, які буде створено потім. Докладніше див. у розділі [Написання специфікації Deployment](#writing-a-deployment-spec).
* Deployment створює ReplicaSet, який створює три реплікованих Podʼи, кількість зазначено у полі `.spec.replicas`.
* Поле `.spec.selector` визначає, як створений ReplicaSet відшукує Podʼи для керування. У цьому випадку вибирається мітка, визначена в шаблоні Podʼа (`app: nginx`). Однак можливі складніші правила вибору, якщо сам шаблон Podʼа задовольняє це правило.

  {{< note >}}
  Поле `.spec.selector.matchLabels` є мапою пар {key,value}. Одна пара {key,value} у мапі `matchLabels` еквівалентна елементу `matchExpressions`, де поле `key` — "key", `operator` — "In", а масив `values` містить лише "value". Всі умови, як від `matchLabels`, так і від `matchExpressions`, повинні бути виконані для отримання збігу.
  {{< /note >}}

* Поле `.spec.template` має такі вкладені поля:
  * Podʼи позначаються міткою `app: nginx` з поля `.metadata.labels`.
  * Специфікація шаблону Podʼа, або поле `.spec`, вказує на те, що Podʼи запускають один контейнер, `nginx`, який використовує образ `nginx` з [Docker Hub](https://hub.docker.com/) версії 1.14.2.
  * Створюється один контейнер із назвою `nginx`, вказаною в полі `.spec.containers[0].name`.

Перш ніж почати, переконайтеся, що ваш кластер Kubernetes працює. Дотримуйтесь наведених нижче кроків для створення наведеного вище Deployment:

1. Створіть Deployment, виконавши таку команду:

   ```shell
   kubectl apply -f https://k8s.io/examples/controllers/nginx-deployment.yaml
   ```

2. Виконайте `kubectl get deployments` для перевірки створення Deployment.

   Якщо Deployment все ще створюється, ви побачите вивід, подібний до цього:

   ```none
   NAME               READY   UP-TO-DATE   AVAILABLE   AGE
   nginx-deployment   0/3     0            0           1s
   ```

   Коли ви переглядаєте Deployments у вашому кластері, показуються такі поля:
   * `NAME` — містить назви Deployments у просторі імен.
   * `READY` — показує, скільки реплік застосунку доступно користувачам. Значення відповідає шаблону готово/бажано.
   * `UP-TO-DATE` — показує кількість реплік, які були оновлені для досягнення бажаного стану.
   * `AVAILABLE` — показує, скільки реплік застосунку доступно користувачам.
   * `AGE` — показує час впродовж якого застосунок працює.

   Зверніть увагу, що бажана кількість реплік дорівнює 3 відповідно до поля `.spec.replicas`.

3. Для перевірки стану розгортання Deployment виконайте `kubectl rollout status deployment/nginx-deployment`.

   Вивід буде подібний до цього:

   ```none
   Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
   deployment "nginx-deployment" successfully rolled out
   ```

4. Запустіть `kubectl get deployments` знов через кілька секунд. Вивід буде подібний до цього:

   ```none
   NAME               READY   UP-TO-DATE   AVAILABLE   AGE
   nginx-deployment   3/3     3            3           18s
   ```

   Зверніть увагу, що Deployment створив усі три репліки, і всі репліки актуальні (вони містять останній шаблон Podʼа) та доступні.

5. Для перевірки ReplicaSet (`rs`), створеного Deployment, виконайте `kubectl get rs`. Вивід буде подібний до цього:

   ```none
   NAME                          DESIRED   CURRENT   READY   AGE
   nginx-deployment-75675f5897   3         3         3       18s
   ```

   Вивід ReplicaSet має такі поля:

   * `NAME` — перелік назв ReplicaSets в просторі імен.
   * `DESIRED` — показує бажану кількість _реплік_ застосунку, яку ви вказали під час створення Deployment. Це _бажаний стан_.
   * `CURRENT` — показує, скільки реплік працює зараз.
   * `READY` — показує, скільки реплік застосунку доступно користувачам.
   * `AGE` — показує час впродовж якого застосунок працює.

   Зверніть увагу, що назва ReplicaSet завжди складається як `[DEPLOYMENT-NAME]-[HASH]`. Ця назва буде основою для назв Podʼів, які буде створено потім.

   Рядок `HASH` є відповідником мітки `pod-template-hash` в ReplicaSet.

6. Для ознайомлення з мітками, автоматично створеними для кожного Podʼа, виконайте `kubectl get pods --show-labels`.
   Вивід буде схожим на це:

   ```none
   NAME                                READY     STATUS    RESTARTS   AGE       LABELS
   nginx-deployment-75675f5897-7ci7o   1/1       Running   0          18s       app=nginx,pod-template-hash=75675f5897
   nginx-deployment-75675f5897-kzszj   1/1       Running   0          18s       app=nginx,pod-template-hash=75675f5897
   nginx-deployment-75675f5897-qqcnn   1/1       Running   0          18s       app=nginx,pod-template-hash=75675f5897
   ```

   Створений ReplicaSet гарантує наявність трьох Podʼів `nginx`.

{{< note >}}
Ви маєте зазначити відповідний селектор та мітки шаблону Podʼа в Deployment (у цьому випадку `app: nginx`).

Не допускайте перетину міток або селекторів з іншими контролерами (включаючи інші Deployments та StatefulSets). Kubernetes не завадить вам це зробити, і якщо кілька контролерів мають селектори, що перетинаються, ці контролери можуть конфліктувати та поводитись непередбачувано.
{{< /note >}}

### Мітка pod-template-hash {#pod-template-hash-label}

{{< caution >}}
Не змінюйте цю мітку.
{{< /caution >}}

Мітка `pod-template-hash` додається контролером Deployment до кожного ReplicaSet, який створює або переймає Deployment.

Ця мітка гарантує, що дочірні ReplicaSets Deployment не перетинаються. Вона генерується шляхом хешування `PodTemplate` ReplicaSet, і отриманий хеш використовується як значення мітки, яке додається до селектора ReplicaSet, міток шаблону Podʼа, а також до всіх наявних Podʼів, які можуть бути у ReplicaSet.

## Оновлення Deployment {#updating-a-deployment}

{{< note >}}
Розгортання Deployment запускається тоді й лише тоді, коли змінюється шаблон Podʼа Deployment (тобто `.spec.template`), наприклад, якщо оновлено мітки чи образи контейнерів шаблону. Інші оновлення, такі як масштабування Deployment, не запускають розгортання.
{{< /note >}}

Дотримуйтеся поданих нижче кроків для оновлення вашого Deployment:

1. Оновіть Podʼи nginx, щоб використовувати образ `nginx:1.16.1` замість `nginx:1.14.2`.

   ```shell
   kubectl set image deployment.v1.apps/nginx-deployment nginx=nginx:1.16.1
   ```

   або використовуйте таку команду:

   ```shell
   kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1
   ```

   де `deployment/nginx-deployment` вказує на Deployment, `nginx` — на контейнер, який буде оновлено, і `nginx:1.16.1` — на новий образ та його теґ.

   Вивід буде подібний до цього:

   ```none
   deployment.apps/nginx-deployment image updated
   ```

   Або ви можете відредагувати (`edit`) Deployment і змінити `.spec.template.spec.containers[0].image` з `nginx:1.14.2` на `nginx:1.16.1`:

   ```shell
   kubectl edit deployment/nginx-deployment
   ```

   Вивід буде подібний до цього:

   ```none
   deployment.apps/nginx-deployment edited
   ```

2. Щоб перевірити статус розгортання, виконайте:

   ```shell
   kubectl rollout status deployment/nginx-deployment
   ```

   Вивід буде подібний до цього:

   ```none
   Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
   ```

   або

   ```none
   deployment "nginx-deployment" successfully rolled out
   ```

Отримайте більше деталей про ваш оновлений Deployment:

* Після успішного розгортання можна переглянути Deployment за допомогою `kubectl get deployments`. Вивід буде подібний до цього:

  ```none
  NAME               READY   UP-TO-DATE   AVAILABLE   AGE
  nginx-deployment   3/3     3            3           36s
  ```

* Виконайте `kubectl get rs`, щоб перевірити, що Deployment оновив Podʼи, створивши новий ReplicaSet і масштабувавши його до 3 реплік, а також зменшивши розмір старого ReplicaSet до 0 реплік.

  ```shell
  kubectl get rs
  ```

  Вивід буде подібний до цього:

  ```none
  NAME                          DESIRED   CURRENT   READY   AGE
  nginx-deployment-1564180365   3         3         3       6s
  nginx-deployment-2035384211   0         0         0       36s
  ```

* Виклик `get pods` повинен тепер показати лише нові Podʼи:

  ```shell
  kubectl get pods
  ```

  Вивід буде подібний до цього:

  ```none
  NAME                                READY     STATUS    RESTARTS   AGE
  nginx-deployment-1564180365-khku8   1/1       Running   0          14s
  nginx-deployment-1564180365-nacti   1/1       Running   0          14s
  nginx-deployment-1564180365-z9gth   1/1       Running   0          14s
  ```

  Наступного разу, коли вам потрібно буде оновити ці Podʼи, вам достатньо буде знову оновити шаблон Podʼа в Deployment.

  Deployment гарантує, що під час оновлення недоступною буде лише певна кількість Podʼів. Типово він гарантує, що працюватимуть принаймні 75% бажаної кількості Podʼів (максимум 25% недоступних).

  Deployment також гарантує, що понад бажану кількість Podʼів буде створено лише певну кількість. Типово він гарантує, що працюватимуть щонайбільше 125% бажаної кількості Podʼів (максимальне перевищення 25%).

  Наприклад, якщо ви ретельно досліджуєте Deployment вище, ви побачите, що спочатку було створено новий Pod, потім видалено старий Pod і створено ще один новий. Старі Podʼи не прибираються допоки не зʼявиться достатня кількість нових, і не створюються нові Podʼи допоки не буде прибрано достатню кількість старих. Deployment гарантує, що доступні принаймні 3 Podʼи, а загалом доступно щонайбільше 4 Podʼи. У випадку розгортання з 4 репліками кількість Podʼів буде між 3 і 5.

* Отримайте деталі вашого Deployment:

  ```shell
  kubectl describe deployments
  ```

  Вивід буде подібний до цього:

  ```none
  Name:                   nginx-deployment
  Namespace:              default
  CreationTimestamp:      Thu, 30 Nov 2017 10:56:25 +0000
  Labels:                 app=nginx
  Annotations:            deployment.kubernetes.io/revision=2
  Selector:               app=nginx
  Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
  StrategyType:           RollingUpdate
  MinReadySeconds:        0
  RollingUpdateStrategy:  25% max unavailable, 25% max surge
  Pod Template:
    Labels:  app=nginx
     Containers:
      nginx:
        Image:        nginx:1.16.1
        Port:         80/TCP
        Environment:  <none>
        Mounts:       <none>
      Volumes:        <none>
    Conditions:
      Type           Status  Reason
      ----           ------  ------
      Available      True    MinimumReplicasAvailable
      Progressing    True    NewReplicaSetAvailable
    OldReplicaSets:  <none>
    NewReplicaSet:   nginx-deployment-1564180365 (3/3 replicas created)
    Events:
      Type    Reason             Age   From                   Message
      ----    ------             ----  ----                   -------
      Normal  ScalingReplicaSet  2m    deployment-controller  Scaled up replica set nginx-deployment-2035384211 to 3
      Normal  ScalingReplicaSet  24s   deployment-controller  Scaled up replica set nginx-deployment-1564180365 to 1
      Normal  ScalingReplicaSet  22s   deployment-controller  Scaled down replica set nginx-deployment-2035384211 to 2
      Normal  ScalingReplicaSet  22s   deployment-controller  Scaled up replica set nginx-deployment-1564180365 to 2
      Normal  ScalingReplicaSet  19s   deployment-controller  Scaled down replica set nginx-deployment-2035384211 to 1
      Normal  ScalingReplicaSet  19s   deployment-controller  Scaled up replica set nginx-deployment-1564180365 to 3
      Normal  ScalingReplicaSet  14s   deployment-controller  Scaled down replica set nginx-deployment-2035384211 to 0
  ```

  Тут ви бачите, що під час створення Deployment спочатку було створено ReplicaSet (nginx-deployment-2035384211) та масштабовано його до 3 реплік безпосередньо. Коли ви оновили Deployment, було створено новий ReplicaSet (nginx-deployment-1564180365) та масштабовано його до 1, потім Deployment дочекався, коли він запуститься. Потім було зменшено розмір старого ReplicaSet до 2 і масштабовано новий ReplicaSet до 2, таким чином, щоб принаймні 3 Podʼи були доступні, і не більше 4 Podʼів в будь-який момент. Потім було продовжено масштабування нового та старого ReplicaSet, з однаковою стратегією поетапного оновлення. Зрештою у вас буде 3 доступні репліки в новому ReplicaSet, а старий ReplicaSet буде зменшено до 0.

{{< note >}}
Kubernetes не враховує Podʼи, які завершують роботу, коли розраховує кількість `availableReplicas`, яка повинна бути між `replicas - maxUnavailable` та `replicas + maxSurge`. Внаслідок цього ви можете помітити, що під час розгортання є більше Podʼів, ніж очікувалося, і що загальні ресурси, які використовує Deployment, перевищують `replicas + maxSurge` до того моменту, поки не мине `terminationGracePeriodSeconds` для Podʼів, що завершують роботу.
{{< /note >}}

### Rollover (або кілька одночасних оновлень) {#rollover-aka-multiple-updates-in-flight}

Кожного разу, коли контролер Deployment виявляє новий Deployment, створюється ReplicaSet для запуску необхідних Podʼів. Якщо Deployment оновлюється, поточний ReplicaSet, який контролює Podʼи, мітки яких відповідають `.spec.selector`, але шаблон яких не відповідає `.spec.template`, зменшується. Врешті-решт новий ReplicaSet масштабується до `.spec.replicas`, а всі старі ReplicaSets масштабуються до 0.

Якщо ви оновите Deployment під час наявного процесу розгортання, Deployment створить новий ReplicaSet відповідно до оновлення, почне масштабувати його і перекине (roll over) ReplicaSet, який масштабував раніше: він додасть його до свого списку старих ReplicaSets і почне зменшувати його масштаб.

Наприклад, припустимо, ви створюєте Deployment для створення 5 реплік `nginx:1.14.2`, але потім оновлюєте Deployment для створення 5 реплік `nginx:1.16.1`, коли вже створено тільки 3 репліки `nginx:1.14.2`. У цьому випадку Deployment негайно починає знищувати 3 Podʼи `nginx:1.14.2`, які вже створено, і починає створювати Podʼи `nginx:1.16.1`. Deployment не чекає, доки буде створено 5 реплік `nginx:1.14.2`, перш ніж змінити напрямок.

### Оновлення селектора міток {#label-selector-updates}

Зазвичай не рекомендується вносити оновлення до селектора міток, і рекомендується планувати ваші селектори наперед.

Селектор міток Deployment є **незмінним** після створення; його не можна оновити за допомогою `kubectl patch`, `kubectl edit`, `kubectl apply` або інструментів, таких як `helm upgrade`.

Якщо вам потрібно змінити селектор, вам доведеться видалити Deployment і створити його заново. Стандартно видалення Deployment також видаляє його запущені Podʼи, що призводить до простою; використовуйте `--cascade=orphan`, якщо вам потрібно, щоб ці Podʼи продовжували працювати під час повторного створення Deployment (див. наслідки нижче). Будьте дуже обережні та переконайтеся, що ви розумієте такі наслідки:

* **Додавання:** Коли ви створюєте новий Deployment з більш вузьким селектором, новий Deployment **повинен** також мати відповідний шаблон Podʼа. Якщо у вас є наявний маніфест і ви редагуєте його, щоб звузити селектор, вам потрібно відредагувати метадані шаблону Podʼа всередині цього Deployment, додавши нові мітки для відповідності, інакше API-сервер поверне помилку валідації. Це зміна _без перетину_: новий Deployment не "побачить" старі Podʼи (які не мають нової мітки), тому старий ReplicaSet стане **сирітським** і буде створено абсолютно новий ReplicaSet.
* **Оновлення значень:** Зміна наявного значення в ключі селектора (наприклад, з `v1` на `v2`) призводить до тієї ж поведінки, що й додавання (сирітство та повторне створення).
* **Видалення:** Видалення наявного ключа з селектора Deployment не вимагає жодних змін у мітках шаблону Podʼа. Це зміна _з перетином_: новий, ширший селектор відповідатиме старим Podʼам. Наявні ReplicaSets не стають сирітськими, і новий ReplicaSet не створюється, але зверніть увагу, що видалена мітка все ще існує в будь-яких наявних Podʼах та ReplicaSets. Ви можете прибрати її, запустивши розгортання Deployment.

## Відкочування Deployment {#rolling-back-a-deployment}

Іноді вам може знадобитися відкотити Deployment, наприклад, коли Deployment нестабільний, зокрема зациклений на збоях (crash looping). Типово вся історія розгортань Deployment зберігається в системі, щоб ви могли відкотити його в будь-який час (ви можете змінити це, змінивши обмеження історії ревізій).

{{< note >}}
Ревізія Deployment створюється, коли запускається розгортання Deployment. Це означає, що нова ревізія створюється тільки тоді, коли змінюється шаблон Podʼа Deployment (`.spec.template`), наприклад, якщо ви оновлюєте мітки або образи контейнера в шаблоні. Інші оновлення, такі як масштабування Deployment, не створюють ревізію Deployment, щоб ви могли одночасно використовувати ручне або автоматичне масштабування. Це означає, що під час відкочування до попередньої ревізії повертається лише частина шаблону Podʼа Deployment.
{{< /note >}}

* Припустимо, ви припустилися помилки під час оновлення Deployment, вказавши назву образу як `nginx:1.161` замість `nginx:1.16.1`:

  ```shell
  kubectl set image deployment/nginx-deployment nginx=nginx:1.161
  ```

  Вивід буде подібний до цього:

  ```none
  deployment.apps/nginx-deployment image updated
  ```

* Розгортання застрягає. Ви можете перевірити це, перевіривши стан розгортання:

  ```shell
  kubectl rollout status deployment/nginx-deployment
  ```

  Вивід буде подібний до цього:

  ```none
  Waiting for rollout to finish: 1 out of 3 new replicas have been updated...
  ```

* Натисніть Ctrl-C, щоб зупинити спостереження за станом розгортання. Докладніше про розгортання, що застрягли, [читайте тут](#deployment-status).

* Ви бачите, що кількість старих реплік (додаючи кількість реплік від `nginx-deployment-1564180365` та `nginx-deployment-2035384211`) — 3, а кількість нових реплік (від `nginx-deployment-3066724191`) — 1.

  ```shell
  kubectl get rs
  ```

  Вивід буде подібний до цього:

  ```none
  NAME                          DESIRED   CURRENT   READY   AGE
  nginx-deployment-1564180365   3         3         3       25s
  nginx-deployment-2035384211   0         0         0       36s
  nginx-deployment-3066724191   1         1         0       6s
  ```

* При перегляді створених Podʼів ви бачите, що 1 Pod, створений новим ReplicaSet, застряг у циклі завантаження образу.

  ```shell
  kubectl get pods
  ```

  Вивід буде подібний до цього:

  ```none
  NAME                                READY     STATUS             RESTARTS   AGE
  nginx-deployment-1564180365-70iae   1/1       Running            0          25s
  nginx-deployment-1564180365-jbqqo   1/1       Running            0          25s
  nginx-deployment-1564180365-hysrc   1/1       Running            0          25s
  nginx-deployment-3066724191-08mng   0/1       ImagePullBackOff   0          6s
  ```

  {{< note >}}
  Контролер Deployment автоматично зупиняє невдале розгортання та припиняє масштабування нового ReplicaSet. Це залежить від параметрів rollingUpdate (`maxUnavailable`), які ви вказали. Стандартно Kubernetes встановлює значення 25%.
  {{< /note >}}

* Отримайте опис Deployment:

  ```shell
  kubectl describe deployment
  ```

  Вивід буде подібний до цього:

  ```none
  Name:           nginx-deployment
  Namespace:      default
  CreationTimestamp:  Tue, 15 Mar 2016 14:48:04 -0700
  Labels:         app=nginx
  Selector:       app=nginx
  Replicas:       3 desired | 1 updated | 4 total | 3 available | 1 unavailable
  StrategyType:       RollingUpdate
  MinReadySeconds:    0
  RollingUpdateStrategy:  25% max unavailable, 25% max surge
  Pod Template:
    Labels:  app=nginx
    Containers:
     nginx:
      Image:        nginx:1.161
      Port:         80/TCP
      Host Port:    0/TCP
      Environment:  <none>
      Mounts:       <none>
    Volumes:        <none>
  Conditions:
    Type           Status  Reason
    ----           ------  ------
    Available      True    MinimumReplicasAvailable
    Progressing    True    ReplicaSetUpdated
  OldReplicaSets:     nginx-deployment-1564180365 (3/3 replicas created)
  NewReplicaSet:      nginx-deployment-3066724191 (1/1 replicas created)
  Events:
    FirstSeen LastSeen    Count   From                    SubObjectPath   Type        Reason              Message
    --------- --------    -----   ----                    -------------   --------    ------              -------
    1m        1m          1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled up replica set nginx-deployment-2035384211 to 3
    22s       22s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled up replica set nginx-deployment-1564180365 to 1
    22s       22s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled down replica set nginx-deployment-2035384211 to 2
    22s       22s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled up replica set nginx-deployment-1564180365 to 2
    21s       21s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled down replica set nginx-deployment-2035384211 to 1
    21s       21s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled up replica set nginx-deployment-1564180365 to 3
    13s       13s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled down replica set nginx-deployment-2035384211 to 0
    13s       13s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled up replica set nginx-deployment-3066724191 to 1
  ```

  Для виправлення цього вам потрібно відкотитися до попередньої ревізії Deployment, яка є стабільною.

### Перевірка історії розгортання Deployment {#checking-rollout-history-of-a-deployment}

Виконайте наведені нижче кроки, щоб перевірити історію розгортань:

1. По-перше, перевірте ревізії цього Deployment:

   ```shell
   kubectl rollout history deployment/nginx-deployment
   ```

   Вивід буде подібний до цього:

   ```none
   deployments "nginx-deployment"
   REVISION    CHANGE-CAUSE
   1           <none>
   2           <none>
   3           <none>
   ```

   `CHANGE-CAUSE` копіюється з анотації Deployment `kubernetes.io/change-cause` до його ревізій під час створення. Ви можете вказати повідомлення `CHANGE-CAUSE`:

   * Анотуючи Deployment командою `kubectl annotate deployment/nginx-deployment kubernetes.io/change-cause="image updated to 1.16.1"`
   * Ручним редагуванням маніфесту ресурсу.
   * Використовуючи інструменти, які автоматично встановлюють анотації.

  {{< note >}}
  У старих версіях Kubernetes можна було використовувати прапорець `--record` з командами kubectl для автоматичного заповнення поля `CHANGE-CAUSE`. Цей прапорець є застарілим і буде видалений у майбутніх версіях.
  {{< /note >}}

2. Щоб переглянути деталі кожної ревізії, виконайте:

   ```shell
   kubectl rollout history deployment/nginx-deployment --revision=2
   ```

   Вивід буде подібний до цього:

   ```none
   deployments "nginx-deployment" revision 2
     Labels:       app=nginx
             pod-template-hash=1159050644
     Containers:
      nginx:
       Image:      nginx:1.16.1
       Port:       80/TCP
        QoS Tier:
           cpu:      BestEffort
           memory:   BestEffort
       Environment Variables:      <none>
     No volumes.
   ```

### Відкочування до попередньої ревізії {#rolling-back-to-a-previous-revision}

Виконайте наведені нижче кроки, щоб відкотити Deployment з поточної версії на попередню версію, яка є версією 2.

1. Тепер ви вирішили скасувати поточне розгортання та повернутися до попередньої ревізії:

   ```shell
   kubectl rollout undo deployment/nginx-deployment
   ```

   Вивід буде подібний до цього:

   ```none
   deployment.apps/nginx-deployment rolled back
   ```

   Замість цього ви можете виконати відкочування до певної ревізії, вказавши її параметром `--to-revision`:

   ```shell
   kubectl rollout undo deployment/nginx-deployment --to-revision=2
   ```

   Вивід буде подібний до цього:

   ```none
   deployment.apps/nginx-deployment rolled back
   ```

   Для отримання додаткових відомостей про команди, повʼязані з розгортаннями, читайте [`kubectl rollout`](/docs/reference/generated/kubectl/kubectl-commands#rollout).

   Deployment тепер повернуто до попередньої стабільної ревізії. Як ви можете бачити, контролер Deployment генерує подію `DeploymentRollback` щодо відкочування до ревізії 2.

2. Перевірте, чи відкочування було успішним і Deployment працює як очікується, виконавши:

   ```shell
   kubectl get deployment nginx-deployment
   ```

   Вивід буде подібний до цього:

   ```none
   NAME               READY   UP-TO-DATE   AVAILABLE   AGE
   nginx-deployment   3/3     3            3           30m
   ```

3. Отримайте опис Deployment:

   ```shell
   kubectl describe deployment nginx-deployment
   ```

   Вивід буде подібний до цього:

   ```none
   Name:                   nginx-deployment
   Namespace:              default
   CreationTimestamp:      Sun, 02 Sep 2018 18:17:55 -0500
   Labels:                 app=nginx
   Annotations:            deployment.kubernetes.io/revision=4
   Selector:               app=nginx
   Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
   StrategyType:           RollingUpdate
   MinReadySeconds:        0
   RollingUpdateStrategy:  25% max unavailable, 25% max surge
   Pod Template:
     Labels:  app=nginx
     Containers:
      nginx:
       Image:        nginx:1.16.1
       Port:         80/TCP
       Host Port:    0/TCP
       Environment:  <none>
       Mounts:       <none>
     Volumes:        <none>
   Conditions:
     Type           Status  Reason
     ----           ------  ------
     Available      True    MinimumReplicasAvailable
     Progressing    True    NewReplicaSetAvailable
   OldReplicaSets:  <none>
   NewReplicaSet:   nginx-deployment-c4747d96c (3/3 replicas created)
   Events:
     Type    Reason              Age   From                   Message
     ----    ------              ----  ----                   -------
     Normal  ScalingReplicaSet   12m   deployment-controller  Scaled up replica set nginx-deployment-75675f5897 to 3
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled up replica set nginx-deployment-c4747d96c to 1
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled down replica set nginx-deployment-75675f5897 to 2
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled up replica set nginx-deployment-c4747d96c to 2
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled down replica set nginx-deployment-75675f5897 to 1
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled up replica set nginx-deployment-c4747d96c to 3
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled down replica set nginx-deployment-75675f5897 to 0
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled up replica set nginx-deployment-595696685f to 1
     Normal  DeploymentRollback  15s   deployment-controller  Rolled back deployment "nginx-deployment" to revision 2
     Normal  ScalingReplicaSet   15s   deployment-controller  Scaled down replica set nginx-deployment-595696685f to 0
   ```

## Масштабування Deployment {#scaling-a-deployment}

Ви можете масштабувати Deployment за допомогою такої команди:

```shell
kubectl scale deployment/nginx-deployment --replicas=10
```

Вивід буде подібний до цього:

```none
deployment.apps/nginx-deployment scaled
```

Припускаючи, що [горизонтальне автомасштабування Podʼів](/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) увімкнено у вашому кластері, ви можете налаштувати автомасштабувальник для вашого Deployment і вибрати мінімальну та максимальну кількість Podʼів, які ви хочете запускати, на основі використання CPU вашими наявними Podʼами.

```shell
kubectl autoscale deployment/nginx-deployment --min=10 --max=15 --cpu-percent=80%
```

Вивід буде подібний до цього:

```none
deployment.apps/nginx-deployment scaled
```

{{< alert color="info" title="Примітка" >}}
Коли увімкнено функціональну можливість [`WorkloadWithDeployment`](/docs/reference/command-line-tools-reference/feature-gates/), а Deployment використовує [групове планування (gang scheduling)](#automatic-podgroup-management), розмір групи визначається значенням `schedulingPolicy.gang.minCount` або `.spec.replicas`, якщо `minCount` не задано.

Розмір групи можна змінити двома способами:

* Задати, оновити або прибрати `.spec.scheduling.schedulingPolicy.gang.minCount`.
* Змінити `.spec.replicas`, коли `minCount` не задано.

Контролер Deployment оновлює шаблон Workload, а контролер ReplicaSet узгоджує мінімальну кількість Podʼів у PodGroup перед керуванням Podʼами. Для додатної кількості реплік оновлення застосовуються до наступних циклів планування без перестворення PodGroup чи виселення запущених Podʼів. Додаткові Podʼи залишаються в стані Pending, якщо вимоги планування неможливо задовольнити.

Для додатної кількості реплік `gang.minCount` не може перевищувати `.spec.replicas`. Отже, явно заданий `minCount` є мінімумом для ручного та горизонтального автоматичного масштабування Podʼів. Якщо не задавати `minCount`, розмір групи змінюватиметься відповідно до кількості реплік.

Масштабування до нуля дозволено навіть за явно заданого `minCount`. Workload зберігає явно задане значення або 1, якщо його не задано, а PodGroup видаляється. У разі масштабування вище нуля PodGroup створюється знову перед створенням Podʼів. Додатна кількість реплік, менша за явно заданий `minCount`, відхиляється.
{{< /alert >}}

### Пропорційне масштабування {#proportional-scaling}

Deployments RollingUpdate підтримують виконання кількох версій застосунку одночасно. Коли ви або автомасштабувальник масштабуєте Deployment RollingUpdate, який перебуває посеред розгортання (у процесі або призупиненого), контролер Deployment балансує додаткові репліки в наявних активних ReplicaSets (ReplicaSets з Podʼами), щоб помʼякшити ризик. Це називається _пропорційним масштабуванням_.

Наприклад, ви використовуєте Deployment з 10 репліками, [maxSurge](#max-surge)=3 та [maxUnavailable](#max-unavailable)=2.

* Переконайтеся, що у вашому Deployment працює 10 реплік.

  ```shell
  kubectl get deploy
  ```

  Вивід буде подібний до цього:

  ```none
  NAME                 DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
  nginx-deployment     10        10        10           10          50s
  ```

* Ви оновлюєте образ, який, як виявляється, неможливо знайти в межах кластера.

  ```shell
  kubectl set image deployment/nginx-deployment nginx=nginx:sometag
  ```

  Вивід буде подібний до цього:

  ```none
  deployment.apps/nginx-deployment image updated
  ```

* Оновлення образу розпочинає нове розгортання з ReplicaSet nginx-deployment-1989198191, але воно блокується через вимогу `maxUnavailable`, згадану вище. Перевірте стан розгортання:

  ```shell
  kubectl get rs
  ```

  Вивід буде подібний до цього:

  ```none
  NAME                          DESIRED   CURRENT   READY     AGE
  nginx-deployment-1989198191   5         5         0         9s
  nginx-deployment-618515232    8         8         8         1m
  ```

* Потім надходить новий запит на масштабування для Deployment. Автомасштабувальник збільшує репліки Deployment до 15. Контролер Deployment повинен вирішити, куди додати цих нових 5 реплік. Якби ви не використовували пропорційне масштабування, всі 5 реплік були б додані в новий ReplicaSet. З пропорційним масштабуванням ви розподіляєте додаткові репліки між всіма ReplicaSets. Більші частки йдуть в ReplicaSets з найбільшою кількістю реплік, а менші частки йдуть в ReplicaSets з меншою кількістю реплік. Залишки додаються до ReplicaSet з найбільшою кількістю реплік. ReplicaSets з нульовою кількістю реплік не масштабуються.

У нашому прикладі вище 3 репліки додаються до старого ReplicaSet, а 2 репліки — до нового ReplicaSet. Процес розгортання повинен зрештою перемістити всі репліки в новий ReplicaSet, за умови, що нові репліки стають справними. Для підтвердження цього виконайте:

```shell
kubectl get deploy
```

Вивід буде подібний до цього:

```none
NAME                 DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment     15        18        7            8           7m
```

Статус розгортання підтверджує, як репліки були додані до кожного ReplicaSet.

```shell
kubectl get rs
```

Вивід буде подібний до цього:

```none
NAME                          DESIRED   CURRENT   READY     AGE
nginx-deployment-1989198191   7         7         0         7m
nginx-deployment-618515232    11        11        11        7m
```

## Призупинення та відновлення розгортання Deployment {#pausing-and-resuming-a-deployment}

Під час оновлення Deployment або планування оновлення ви можете призупинити розгортання для цього Deployment перед тим, як запустити одне чи кілька оновлень. Коли ви готові застосувати зміни, ви відновлюєте розгортання для Deployment. Цей підхід дозволяє вам застосовувати кілька виправлень між призупиненням та відновленням без зайвих розгортань.

* Наприклад, для створеного Deployment:

  Отримайте деталі Deployment:

  ```shell
  kubectl get deploy
  ```

  Вивід буде подібний до цього:

  ```none
  NAME      DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
  nginx     3         3         3            3           1m
  ```

  Отримайте стан розгортання:

  ```shell
  kubectl get rs
  ```

  Вивід буде подібний до цього:

  ```none
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   3         3         3         1m
  ```

* Призупиніть розгортання за допомогою такої команди:

  ```shell
  kubectl rollout pause deployment/nginx-deployment
  ```

  Вивід буде подібний до цього:

  ```none
  deployment.apps/nginx-deployment paused
  ```

* Потім оновіть образ в Deployment:

  ```shell
  kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1
  ```

  Вивід буде подібний до цього:

  ```none
  deployment.apps/nginx-deployment image updated
  ```

* Зверніть увагу, що нове розгортання не розпочалося:

  ```shell
  kubectl rollout history deployment/nginx-deployment
  ```

  Вивід буде подібний до цього:

  ```none
  deployments "nginx"
  REVISION  CHANGE-CAUSE
  1   <none>
  ```

* Отримайте стан розгортання, щоб перевірити, що наявний ReplicaSet не змінився:

  ```shell
  kubectl get rs
  ```

  Вивід буде подібний до цього:

  ```none
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   3         3         3         2m
  ```

* Ви можете робити стільки оновлень, скільки вам потрібно, наприклад, оновіть ресурси, які будуть використовуватися:

  ```shell
  kubectl set resources deployment/nginx-deployment -c=nginx --limits=cpu=200m,memory=512Mi
  ```

  Вивід буде подібний до цього:

  ```none
  deployment.apps/nginx-deployment resource requirements updated
  ```

  Початковий стан Deployment до призупинення його розгортання продовжить працювати, але нові оновлення до Deployment не матимуть жодного впливу, поки розгортання Deployment призупинено.

* У кінці відновіть розгортання Deployment і спостерігайте, як новий ReplicaSet зʼявляється з усіма новими оновленнями:

  ```shell
  kubectl rollout resume deployment/nginx-deployment
  ```

  Вивід буде подібний до цього:

  ```none
  deployment.apps/nginx-deployment resumed
  ```

* {{< glossary_tooltip text="Спостерігайте" term_id="watch" >}} за статусом розгортання, доки воно не завершиться.

  ```shell
  kubectl get rs --watch
  ```

  Вивід буде подібний до цього:

  ```none
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   2         2         2         2m
  nginx-3926361531   2         2         0         6s
  nginx-3926361531   2         2         1         18s
  nginx-2142116321   1         2         2         2m
  nginx-2142116321   1         2         2         2m
  nginx-3926361531   3         2         1         18s
  nginx-3926361531   3         2         1         18s
  nginx-2142116321   1         1         1         2m
  nginx-3926361531   3         3         1         18s
  nginx-3926361531   3         3         2         19s
  nginx-2142116321   0         1         1         2m
  nginx-2142116321   0         1         1         2m
  nginx-2142116321   0         0         0         2m
  nginx-3926361531   3         3         3         20s
  ```

* Отримайте статус останнього розгортання:

  ```shell
  kubectl get rs
  ```

  Вивід буде подібний до цього:

  ```none
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   0         0         0         2m
  nginx-3926361531   3         3         3         28s
  ```

{{< note >}}
Ви не можете відкотити призупинене розгортання Deployment, доки ви його не відновите.
{{< /note >}}

## Статус Deployment {#deployment-status}

Deployment переходить через різні стани протягом свого життєвого циклу. Він може бути [в процесі](#progressing-deployment), коли виконується розгортання нового ReplicaSet, може бути [завершеним](#complete-deployment) або [не зможе просуватися](#failed-deployment).

### Deployment в процесі {#progressing-deployment}

Kubernetes позначає Deployment як _в процесі_ (progressing), коли виконується одне з таких завдань:

* Deployment створює новий ReplicaSet.
* Deployment масштабує вгору свій новий ReplicaSet.
* Deployment масштабує вниз свої старі ReplicaSets.
* Нові Podʼи стають готовими або доступними (готові принаймні [MinReadySeconds](#min-ready-seconds)).

Коли розгортання стає "в процесі" (progressing), контролер Deployment додає стан з такими атрибутами до `.status.conditions` Deployment:

* `type: Progressing`
* `status: "True"`
* `reason: NewReplicaSetCreated` | `reason: FoundNewReplicaSet` | `reason: ReplicaSetUpdated`

Ви можете відстежувати хід розгортання за допомогою `kubectl rollout status`.

### Завершений Deployment {#complete-deployment}

Kubernetes позначає Deployment як _завершений_ (complete), коли він має такі характеристики:

* Всі репліки, повʼязані з Deployment, були оновлені до останньої версії, яку ви вказали. Це означає, що всі запитані вами оновлення були завершені.
* Всі репліки, повʼязані з Deployment, доступні.
* Не працюють жодні старі репліки для Deployment.

Коли розгортання стає "завершеним" (complete), контролер Deployment встановлює стан з такими атрибутами в `.status.conditions` Deployment:

* `type: Progressing`
* `status: "True"`
* `reason: NewReplicaSetAvailable`

Цей стан `Progressing` буде зберігати значення статусу `"True"` до тих пір, поки не буде запущено нове розгортання. Стан залишається незмінним навіть тоді, коли змінюється доступність реплік (що натомість впливає на стан `Available`).

Ви можете перевірити, чи завершено Deployment, використовуючи `kubectl rollout status`. Якщо розгортання завершилося успішно, `kubectl rollout status` повертає код виходу нуль (успіх).

```shell
kubectl rollout status deployment/nginx-deployment
```

Вивід буде подібний до цього:

```none
Waiting for rollout to finish: 2 of 3 updated replicas are available...
deployment "nginx-deployment" successfully rolled out
```

і код виходу з `kubectl rollout` дорівнює 0 (успіх):

```shell
echo $?
```

```none
0
```

### Невдалий Deployment {#failed-deployment}

Ваш Deployment може застрягти під час спроби розгорнути свій найновіший ReplicaSet і ніколи не завершитися. Це може статися через такі чинники:

* Недостатні квоти
* Збій проб readiness
* Помилки завантаження образів
* Недостатні дозволи
* Діапазони обмежень (limit ranges)
* Неправильна конфігурація середовища виконання застосунку

Один із способів виявлення цього стану — це вказати параметр крайнього терміну у специфікації вашого Deployment: ([`.spec.progressDeadlineSeconds`](#progress-deadline-seconds)). `.spec.progressDeadlineSeconds` вказує кількість секунд, протягом яких контролер Deployment чекатиме, перш ніж вказати (в статусі Deployment), що прогрес розгортання зупинився.

Ця команда `kubectl` встановлює специфікацію з `progressDeadlineSeconds`, щоб змусити контролер повідомляти про відсутність прогресу розгортання для Deployment після 10 хвилин:

```shell
kubectl patch deployment/nginx-deployment -p '{"spec":{"progressDeadlineSeconds":600}}'
```

Вивід буде подібний до цього:

```none
deployment.apps/nginx-deployment patched
```

Після того як крайній термін закінчився, контролер Deployment додає DeploymentCondition з такими атрибутами до `.status.conditions` Deployment:

* `type: Progressing`
* `status: "False"`
* `reason: ProgressDeadlineExceeded`

Цей стан також може стати невдалим на ранніх етапах, і тоді він встановлюється в значення статусу `"False"` з причинами, такими як `ReplicaSetCreateError`. Крім того, після завершення розгортання крайній термін більше не враховується.

Дивіться [Домовленості API Kubernetes](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#typical-status-properties) для отримання додаткової інформації щодо станів у статусі.

{{< note >}}
Kubernetes не вживає ніяких заходів щодо Deployment, що застряг, окрім повідомлення про стан у статусі з `reason: ProgressDeadlineExceeded`. Оркестратори вищого рівня можуть використовувати це і відповідним чином діяти, наприклад, відкотити Deployment до його попередньої версії.
{{< /note >}}

{{< note >}}
Якщо ви призупините розгортання Deployment, Kubernetes не перевірятиме прогрес відносно вказаного вами крайнього терміну. Ви можете безпечно призупинити розгортання Deployment в середині процесу розгортання та відновити його, не активуючи стан перевищення крайнього терміну.
{{< /note >}}

Ви можете зіткнутися з тимчасовими помилками у Deployment, або через низький таймаут, який ви встановили, або через будь-який інший вид помилок, який можна розглядати як тимчасовий. Наприклад, припустімо, що у вас недостатні квоти. Якщо ви опишете Deployment, ви помітите такий розділ:

```shell
kubectl describe deployment nginx-deployment
```

Вивід буде подібний до цього:

```none
<...>
Conditions:
  Type            Status  Reason
  ----            ------  ------
  Available       True    MinimumReplicasAvailable
  Progressing     True    ReplicaSetUpdated
  ReplicaFailure  True    FailedCreate
<...>
```

Якщо ви виконаєте `kubectl get deployment nginx-deployment -o yaml`, статус Deployment схожий на це:

```none
status:
  availableReplicas: 2
  conditions:
  - lastTransitionTime: 2016-10-04T12:25:39Z
    lastUpdateTime: 2016-10-04T12:25:39Z
    message: Replica set "nginx-deployment-4262182780" is progressing.
    reason: ReplicaSetUpdated
    status: "True"
    type: Progressing
  - lastTransitionTime: 2016-10-04T12:25:42Z
    lastUpdateTime: 2016-10-04T12:25:42Z
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  - lastTransitionTime: 2016-10-04T12:25:39Z
    lastUpdateTime: 2016-10-04T12:25:39Z
    message: 'Error creating: pods "nginx-deployment-4262182780-" is forbidden: exceeded quota:
      object-counts, requested: pods=1, used: pods=3, limited: pods=2'
    reason: FailedCreate
    status: "True"
    type: ReplicaFailure
  observedGeneration: 3
  replicas: 2
  unavailableReplicas: 2
```

Зрештою, коли крайній термін прогресу Deployment буде перевищений, Kubernetes оновить статус і причину стану Progressing:

```none
Conditions:
  Type            Status  Reason
  ----            ------  ------
  Available       True    MinimumReplicasAvailable
  Progressing     False   ProgressDeadlineExceeded
  ReplicaFailure  True    FailedCreate
```

Ви можете вирішити проблему недостатньої квоти, зменшивши масштаб вашого Deployment, зменшивши масштаб інших контролерів, які ви можете виконувати, або збільшивши квоту у вашому просторі імен. Якщо ви задовольните умови квоти і контролер Deployment завершить розгортання, ви побачите, що статус Deployment оновлюється успішним станом (`status: "True"` та `reason: NewReplicaSetAvailable`).

```none
Conditions:
  Type          Status  Reason
  ----          ------  ------
  Available     True    MinimumReplicasAvailable
  Progressing   True    NewReplicaSetAvailable
```

`type: Available` з `status: "True"` означає, що у вас є мінімальна доступність Deployment. Мінімальна доступність визначається параметрами, вказаними в стратегії розгортання. `type: Progressing` з `status: "True"` означає, що ваш Deployment або перебуває посеред розгортання і прогресує, або він успішно завершив свій прогрес, і доступна мінімально необхідна нова кількість реплік (див. причину стану для конкретики — у нашому випадку `reason: NewReplicaSetAvailable` означає, що Deployment завершено).

Ви можете перевірити, чи Deployment не зміг просуватися, за допомогою `kubectl rollout status`. `kubectl rollout status` повертає код виходу, відмінний від нуля, якщо Deployment перевищив крайній термін виконання.

```shell
kubectl rollout status deployment/nginx-deployment
```

Вивід буде подібний до цього:

```none
Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
error: deployment "nginx" exceeded its progress deadline
```

і код виходу з `kubectl rollout` дорівнює 1 (позначає помилку):

```shell
echo $?
```

```none
1
```

### Операції з невдалим Deployment {#operating-on-a-failed-deployment}

Всі дії, які застосовуються до завершеного Deployment, також застосовуються до невдалого Deployment. Ви можете масштабувати його вгору/вниз, відкотити на попередню ревізію або навіть призупинити, якщо вам потрібно застосувати кілька змін у шаблоні Podʼа Deployment.

## Політика очищення {#clean-up-policy}

Ви можете встановити поле `.spec.revisionHistoryLimit` у Deployment, щоб вказати, скільки старих ReplicaSets для цього Deployment ви хочете зберегти. Решту прибере збір сміття у фоновому режимі. Типове значення становить 10.

{{< note >}}
Якщо явно встановити це поле на 0, буде виконано очищення всієї історії вашого Deployment, і цей Deployment не зможе виконати відкочування.
{{< /note >}}

Очищення починається лише **після** того, як Deployment досягне [завершеного стану](/docs/concepts/workloads/controllers/deployment/#complete-deployment). Якщо ви встановите `.spec.revisionHistoryLimit` у 0, будь-яке розгортання все одно спричинить створення нового ReplicaSet до того, як Kubernetes видалить старий.

Навіть з ненульовим обмеженням історії ревізій ви можете мати більше ReplicaSets, ніж ви налаштували. Наприклад, якщо Podʼи зациклені на збоях і з часом запускається кілька подій поетапного оновлення, ви можете мати більше ReplicaSets, ніж встановлено `.spec.revisionHistoryLimit`, оскільки Deployment ніколи не досягає завершеного стану.

## Канаркові розгортання (canary deployments) {#canary-deployments}

Якщо ви хочете впроваджувати релізи для підмножини користувачів чи серверів, використовуючи Deployment, ви можете створити кілька Deployments, по одному для кожного релізу, дотримуючись канаркового шаблону, описаного в розділі [керування ресурсами](/docs/concepts/workloads/management/#canary-deployments).

Щоб дізнатися, що це передбачає, пройдіть навчальний посібник [Розгортання релізу за допомогою канаркового розгортання](/docs/tutorials/stateless-application/canary-deployment/).

## Автоматичне керування PodGroup {#automatic-podgroup-management}

{{< feature-state feature_gate_name="WorkloadWithDeployment" >}}

Коли увімкнено функціональну можливість [`WorkloadWithDeployment`](/docs/reference/command-line-tools-reference/feature-gates/), контролер Deployment перетворює конфігурацію `.spec.scheduling` Deployment на [Workload](/docs/concepts/workloads/workload-api/). Контролер ReplicaSet створює [PodGroup](/docs/concepts/workloads/podgroup-api/) для кожної активної ревізії ReplicaSet перед створенням її Podʼів. Це забезпечує підтримку явно заданих вимог до планування, як-от [групове планування (gang scheduling)](/docs/concepts/scheduling-eviction/gang-scheduling/), спільне розміщення за топологією та поведінка в разі переривань.

Ця можливість потребує увімкнення функціональних можливостей `WorkloadWithDeployment` і `GenericWorkload` та {{< glossary_tooltip text="групи API" term_id="api-group" >}} `scheduling.k8s.io/v1beta1`. Спільне розміщення за топологією додатково потребує функціональної можливості `TopologyAwareWorkloadScheduling`, а спільні заявки на ресурси — функціональної можливості `DRAWorkloadResourceClaims`.

Якщо `.spec.scheduling` не задано, контролери не створюють обʼєкти Workload або PodGroup, а Deployment використовує стандартне планування кожного Podʼа окремо.

### Конфігурація планування {#scheduling-configuration}

Поле `.spec.scheduling` приймає такі поля:

* `schedulingPolicy`: якщо вказано, має бути задано рівно одне з полів `basic` або `gang`. Якщо в налаштованому `.spec.scheduling` політику не вказано, типово застосовується `basic`. Для групового планування поле `minCount` визначає мінімальну кількість Podʼів, які мають бути придатними до спільного планування. Для додатної кількості реплік незаданий `gang.minCount` типово дорівнює `.spec.replicas` Deployment. Див. [політики планування PodGroup](/docs/concepts/workloads/workload-api/policies/).
* `schedulingConstraints`: обмеження спільного розміщення Podʼів Deployment за [топологією](/docs/concepts/workloads/workload-api/topology-aware-scheduling/).
* `disruptionMode`: визначає, чи перериває витіснення планувальником Podʼи окремо (`single`) або групою (`all`). Див. [переривання та пріоритет](/docs/concepts/workloads/workload-api/disruption-and-priority/).
* `resourceClaims`: динамічні заявки на ресурси, спільні для Podʼів кожної PodGroup.

Усі поля `.spec.scheduling` незмінні після створення Deployment, окрім `schedulingPolicy.gang.minCount`, яке можна задати, оновити або прибрати, щоб змінити розмір групи. Поле `.spec.scheduling` не можна додати або видалити після створення.

### Приклад групового планування {#example-gang-scheduling}

Наведений Deployment запитує групове планування для своїх трьох Podʼів, розміщених в одній зоні та перериваних разом:

{{% code_sample file="controllers/deployment-gang-scheduling.yaml" %}}

У випуску Alpha Deployment із груповим плануванням потребує стратегії розгортання Recreate. API-сервер відхиляє стратегію RollingUpdate для Deployment, що використовує групове планування.

Під час обробки цього Deployment контролери Deployment і ReplicaSet:

1. Створюють обʼєкт [Workload](/docs/concepts/workloads/workload-api/) у тому самому просторі імен, що містить `podGroupTemplate`, сформований з `.spec.scheduling` (тут це [політика gang](/docs/concepts/workloads/workload-api/policies/) з `minCount: 3`).
1. Створюють ReplicaSet для ревізії Deployment.
1. Створюють обʼєкт PodGroup з цього шаблону. PodGroup є одиницею планування під час виконання та містить вбудовану копію політики.
1. Створюють Podʼи, вказуючи в `.spec.schedulingGroup.podGroupName` назву PodGroup, щоб привʼязати кожен Pod до його групи планування.

Workload належить Deployment і зберігається між розгортаннями. Кожен PodGroup належить своєму ReplicaSet і посилається на Workload через `spec.workloadRef`. Кожна ревізія ReplicaSet має незалежний контекст планування. Видалення Deployment призводить до видалення його Workload, ReplicaSet, PodGroup і Podʼів збирачем сміття.

### Приклад стандартного планування {#example-default-scheduling}

Deployment без `.spec.scheduling` використовує стандартне планування кожного Podʼа окремо: Deployment створює ReplicaSet, який визначає всі очікувані Podʼи, ReplicaSet створює Podʼи, а планувальник розглядає лише один новий Pod за раз, вирішуючи, де його запустити. Обʼєкти Workload або PodGroup не створюються.

Наведений Deployment використовує цю типову поведінку:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-server
spec:
  replicas: 3
  # .spec.scheduling не задано → обʼєкти Workload і PodGroup не створюються.
  selector:
    matchLabels:
      app.kubernetes.io/name: web-server
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web-server
    spec:
      containers:
      - name: server
        image: server-image:v1
```

Якщо натомість встановити `.spec.scheduling: {}`, типово застосовується базова політика планування. У цьому випадку контролери створюють обʼєкти Workload і PodGroup, але не вимагають мінімальної кількості Podʼів у групі.

### Обмеження випуску Alpha {#workload-integration-limitations}

* Кожному активному ReplicaSet відповідає рівно один PodGroup. Значення `gang.minCount`, менше за `.spec.replicas`, не розділяє репліки на кілька незалежно планованих PodGroup.
* Групове планування потребує стратегії розгортання Recreate. RollingUpdate разом із груповим плануванням відхиляється.
* Змінним є лише `schedulingPolicy.gang.minCount`. Усі інші поля `.spec.scheduling` незмінні після створення.
* Планування, кероване контролерами, не підтримує зовнішньо керовані обʼєкти Workload або PodGroup. Одночасне встановлення `.spec.scheduling` та `.spec.template.spec.schedulingGroup` відхиляється.
* Привʼязка до топології залишається незмінною протягом життєвого циклу PodGroup. Podʼи на заміну можуть залишатися в стані Pending, якщо у вибраному домені топології бракує потужності, навіть якщо вона доступна в іншому домені.
* `disruptionMode` впливає лише на витіснення планувальником, а не на добровільне виселення через API виселення. PodDisruptionBudget застосовуються незалежно під час добровільного виселення і не блокують розгортання Recreate або масштабування контролером.
* Спільні заявки на ресурси потребують функціональної можливості `DRAWorkloadResourceClaims`. Коли її вимкнено, `.spec.scheduling.resourceClaims` зберігається в Deployment, але API-сервер вилучає його з PodGroup.
* Вимкнення `WorkloadWithDeployment`, коли Deployment з увімкненим плануванням мають запущені Podʼи, може призвести до співіснування Podʼів із посиланнями на групу планування та без них. Після повторного увімкнення цієї можливості для відновлення може знадобитися перестворення неузгоджених Podʼів або їхнього ReplicaSet.

## Написання специфікації Deployment {#writing-a-deployment-spec}

Як і з усіма іншими конфігураціями Kubernetes, у Deployment потрібні поля `.apiVersion`, `.kind` і `.metadata`. Для загальної інформації щодо роботи з файлами конфігурацій дивіться документи [розгортання застосунків](/docs/tasks/run-application/run-stateless-application-deployment/), налаштування контейнерів та [використання kubectl для керування ресурсами](/docs/concepts/overview/working-with-objects/object-management/).

Коли панель управління створює нові Podʼи для Deployment, `.metadata.name` Deployment є частиною основи для назв цих Podʼів. Назва Deployment повинна бути дійсним значенням [DNS-піддомену](/docs/concepts/overview/working-with-objects/names#dns-subdomain-names), але це може призводити до неочікуваних результатів для імен хостів Podʼів. Для найкращої сумісності назва повинна відповідати суворішим правилам [DNS-мітки](/docs/concepts/overview/working-with-objects/names#dns-label-names).

Deployment також потребує розділу [`.spec`](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#spec-and-status).

### Шаблон Podʼа {#pod-template}

`.spec.template` та `.spec.selector` — єдині обовʼязкові поля `.spec`.

`.spec.template` — це [шаблон Podʼа](/docs/concepts/workloads/pods/#pod-templates). Він має точно таку саму схему, як і {{< glossary_tooltip text="Pod" term_id="pod" >}}, за винятком того, що він вкладений і не має `apiVersion` або `kind`.

Крім обовʼязкових полів для Podʼа, шаблон Podʼа в Deployment повинен вказувати відповідні мітки та відповідну політику перезапуску. Щодо міток, переконайтеся, що вони не перекриваються з іншими контролерами. Дивіться [селектор](#selector).

Дозволяється лише [`.spec.template.spec.restartPolicy`](/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy) зі значенням `Always`, яке є стандартним, якщо нічого не вказано.

### Репліки {#replicas}

`.spec.replicas` — це необовʼязкове поле, яке вказує кількість бажаних Podʼів. Стандартно встановлено значення 1.

Якщо ви вручну масштабуєте Deployment, наприклад, через `kubectl scale deployment deployment --replicas=X`, а потім ви оновлюєте цей Deployment на основі маніфесту (наприклад: виконуючи `kubectl apply -f deployment.yaml`), то застосування цього маніфесту перезаписує ручне масштабування, виконане раніше.

Якщо [HorizontalPodAutoscaler](/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) (або будь-який аналогічний API для горизонтального масштабування) відповідає за масштабування Deployment, не встановлюйте значення в `.spec.replicas`.

Замість цього дозвольте {{< glossary_tooltip text="панелі управління" term_id="control-plane" >}} Kubernetes автоматично керувати полем `.spec.replicas`.

### Селектор {#selector}

`.spec.selector` — обовʼязкове поле, яке вказує [селектор міток](/docs/concepts/overview/working-with-objects/labels/) для Podʼів, на які спрямований цей Deployment.

`.spec.selector` повинен відповідати `.spec.template.metadata.labels`, інакше його відхилить API.

В API-версії `apps/v1` `.spec.selector` та `.metadata.labels` не набувають стандартно значення `.spec.template.metadata.labels`, якщо їх не задано. Тому їх слід задавати явно. Також слід зазначити, що `.spec.selector` неможливо змінити після створення Deployment в `apps/v1`.

Deployment може примусово завершити Podʼи, мітки яких відповідають селектору, якщо їх шаблон відмінний від `.spec.template` або якщо загальна кількість таких Podʼів перевищує `.spec.replicas`. Він запускає нові Podʼи з `.spec.template`, якщо кількість Podʼів менше, ніж бажана кількість.

{{< note >}}
Вам не слід створювати інші Podʼи, мітки яких відповідають цьому селектору, або безпосередньо, створюючи інший Deployment, або створюючи інший контролер, такий як ReplicaSet або ReplicationController. Якщо ви це зробите, перший Deployment вважатиме, що він створив ці інші Podʼи. Kubernetes не забороняє вам робити це.
{{< /note >}}

Якщо у вас є кілька контролерів із селекторами, що перетинаються, контролери будуть конфліктувати між собою і не поводитимуться коректно.

### Стратегія {#strategy}

`.spec.strategy` визначає стратегію, якою замінюються старі Podʼи новими. `.spec.strategy.type` може бути "Recreate" або "RollingUpdate". Типовим значенням є "RollingUpdate".

#### Перестворення Deployment {#recreate-deployment}

Всі поточні Podʼи примусово зупиняються та вилучаються, перш ніж створюються нові, коли `.spec.strategy.type==Recreate`.

{{< note >}}
Це гарантує завершення Podʼів перед створенням лише для оновлень. Якщо ви оновлюєте Deployment, всі Podʼи старої ревізії будуть негайно завершені. Успішне видалення очікується перед створенням будь-якого Podʼа нової ревізії. Якщо ви вручну видаляєте Pod, життєвим циклом керує ReplicaSet, і заміну буде створено негайно (навіть якщо старий Pod все ще перебуває в стані Terminating). Якщо вам потрібна гарантія "at most" для ваших Podʼів, вам слід розглянути використання [StatefulSet](/docs/concepts/workloads/controllers/statefulset/).
{{< /note >}}

#### Поетапне оновлення Deployment (rolling update) {#rolling-update-deployment}

Deployment оновлює Podʼи в режимі поетапного оновлення (поступово зменшуючи масштаб старих ReplicaSets і збільшуючи масштаб нового), коли `.spec.strategy.type==RollingUpdate`. Ви можете вказати `maxUnavailable` та `maxSurge`, щоб контролювати процес поетапного оновлення.

##### Максимум недоступних {#max-unavailable}

`.spec.strategy.rollingUpdate.maxUnavailable` — це необовʼязкове поле, яке вказує максимальну кількість Podʼів, які можуть бути недоступні під час процесу оновлення. Значення може бути абсолютним числом (наприклад, 5) або відсотком від бажаної кількості Podʼів (наприклад, 10%). Абсолютне число обчислюється з відсотків округленням униз. Значення не може бути 0, якщо `.spec.strategy.rollingUpdate.maxSurge` дорівнює 0. Стандартне значення — 25%.

Наприклад, якщо це значення встановлено на 30%, старий ReplicaSet може бути зменшений до 70% від бажаної кількості Podʼів негайно, коли починається поетапне оновлення. Як тільки нові Podʼи готові, старий ReplicaSet може бути ще більше масштабований вниз, а після цього може бути збільшено масштаб нового ReplicaSet, забезпечуючи, що загальна кількість Podʼів, доступних у будь-який час під час оновлення, становить принаймні 70% від бажаної кількості Podʼів.

##### Максимальне перевищення {#max-surge}

`.spec.strategy.rollingUpdate.maxSurge` — це необовʼязкове поле, яке вказує максимальну кількість Podʼів, які можуть бути створені понад бажану кількість Podʼів. Значення може бути абсолютним числом (наприклад, 5) або відсотком від бажаної кількості Podʼів (наприклад, 10%). Значення не може бути 0, якщо `maxUnavailable` дорівнює 0. Абсолютне число обчислюється з відсотків округленням угору. Стандартне значення — 25%.

Наприклад, якщо це значення встановлено на 30%, новий ReplicaSet може бути масштабований негайно, коли починається поетапне оновлення, таким чином, щоб загальна кількість старих і нових Podʼів не перевищувала 130% від бажаної кількості Podʼів. Щойно старі Podʼи буде завершено, новий ReplicaSet може бути масштабований ще більше, забезпечуючи, що загальна кількість Podʼів, які працюють в будь-який час під час оновлення, становить найбільше 130% від бажаної кількості Podʼів.

Ось кілька прикладів поетапного оновлення Deployment за допомогою `maxUnavailable` та `maxSurge`:

{{< tabs name="tab_with_md" >}}
{{% tab name="Max Unavailable" %}}

 ```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
 ```

{{% /tab %}}
{{% tab name="Max Surge" %}}

 ```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
 ```

{{% /tab %}}
{{% tab name="Гібрид" %}}

 ```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
 ```

{{% /tab %}}
{{< /tabs >}}

### Progress Deadline Seconds {#progress-deadline-seconds}

`.spec.progressDeadlineSeconds` — це необовʼязкове поле, яке вказує кількість секунд, протягом яких ви хочете чекати на просування вашого Deployment, перш ніж система повідомить, що Deployment [не зміг просуватися](#failed-deployment), — це відображається як стан з `type: Progressing`, `status: "False"` та `reason: ProgressDeadlineExceeded` в статусі ресурсу. Контролер Deployment буде продовжувати повторювати спроби Deployment. Стандартно це значення становить 600.

Якщо вказано це поле, воно повинно бути більше, ніж значення `.spec.minReadySeconds`.

### Min Ready Seconds {#min-ready-seconds}

`.spec.minReadySeconds` — це необовʼязкове поле, яке вказує мінімальну кількість секунд, протягом яких новостворений Pod повинен бути готовим без збоїв будь-якого з його контейнерів, щоб вважатися доступним. Стандартно це значення становить 0 (Pod буде вважатися доступним, як тільки він буде готовий). Щоб дізнатися більше про те, коли Pod вважається готовим, див. [Проби контейнерів](/docs/concepts/workloads/pods/pod-lifecycle/#container-probes).

### Podʼи, що завершують роботу {#terminating-pods}

{{< feature-state feature_gate_name="DeploymentReplicaSetTerminatingReplicas" >}}

Ви можете бачити Podʼи, що завершують роботу, лише якщо функціональну можливість [`DeploymentReplicaSetTerminatingReplicas`](/docs/reference/command-line-tools-reference/feature-gates/#DeploymentReplicaSetTerminatingReplicas) увімкнено на [API-сервері](/docs/reference/command-line-tools-reference/kube-apiserver/) та в [kube-controller-manager](/docs/reference/command-line-tools-reference/kube-controller-manager/)

Podʼи, що завершують роботу через видалення або зменшення масштабу, можуть завершуватися тривалий час і впродовж цього періоду споживати додаткові ресурси. Як наслідок, загальна кількість усіх Podʼів може тимчасово перевищити `.spec.replicas`. Podʼи, що завершують роботу, можна відстежувати за допомогою поля `.status.terminatingReplicas` в Deployment.

### Обмеження історії ревізій {#revision-history-limit}

Історія ревізій Deployment зберігається в ReplicaSets, якими він керує.

`.spec.revisionHistoryLimit` — це необовʼязкове поле, яке вказує кількість старих ReplicaSets, які слід зберігати для можливості відкочування. Ці старі ReplicaSets витрачають ресурси в `etcd` та захаращують вивід `kubectl get rs`. Конфігурація кожної ревізії Deployment зберігається в його ReplicaSets; отже, після видалення старого ReplicaSet ви втрачаєте можливість відкотитися до цієї ревізії Deployment. Стандартно буде збережено 10 старих ReplicaSets, але ідеальне значення залежить від частоти та стабільності нових Deployment.

Зокрема, встановлення цього поля рівним нулю означає, що всі старі ReplicaSets з 0 репліками буде очищено. У цьому випадку нове розгортання Deployment не може бути скасовано, оскільки його історія ревізій очищена.

### Пауза {#paused}

`.spec.paused` — це необовʼязкове булеве поле для призупинення та відновлення Deployment. Єдина відмінність між призупиненим Deployment і тим, який не призупинений, полягає в тому, що будь-які зміни в PodTemplateSpec призупиненого Deployment не викличуть нових розгортань, поки він призупинений. Deployment типово не призупинений під час створення.

## {{% heading "whatsnext" %}} {#what-s-next}

* Дізнайтеся більше про [Podʼи](/docs/concepts/workloads/pods).
* [Запустіть stateless-застосунок за допомогою Deployment](/docs/tasks/run-application/run-stateless-application-deployment/).
* Прочитайте {{< api-reference page="apps/deployment-v1" >}}, щоб зрозуміти API Deployment.
* Прочитайте про [PodDisruptionBudget](/docs/concepts/workloads/pods/disruptions/) та як ви можете використовувати його для керування доступністю застосунку під час порушень.
* Використовуйте kubectl для [створення Deployment](/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/).
