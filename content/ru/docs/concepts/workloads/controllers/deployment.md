---
title: Deployment
api_metadata:
- apiVersion: "apps/v1"
  kind: "Deployment"
feature:
  title: Автоматическое развёртывание и откат изменений
  description: >
    Kubernetes постепенно обновляет приложение или его конфигурацию и следит за состоянием
    приложения, чтобы не останавливать все экземпляры одновременно. Если обновление
    пойдёт не так, Kubernetes позволяет откатить изменения. Для развёртывания доступно
    всё больше инструментов.
description: >-
  Deployment управляет набором подов, в которых выполняется приложение, обычно не хранящее состояние.
content_type: concept
weight: 10
hide_summary: true # Listed separately in section index
---

<!-- overview -->

_Deployment_ позволяет декларативно обновлять [поды](/docs/concepts/workloads/pods/) и
[объекты ReplicaSet](/docs/concepts/workloads/controllers/replicaset/).

Вы описываете _желаемое состояние_ в Deployment, а его
{{< glossary_tooltip text="контроллер" term_id="controller" >}} приводит фактическое состояние
к желаемому с контролируемой скоростью. Вы можете создавать объекты Deployment для запуска
новых ReplicaSet или удалять существующие объекты Deployment и передавать управление всеми
их ресурсами новым.

{{< note >}}
Не управляйте напрямую объектами ReplicaSet, которые принадлежат Deployment.
Если ваш сценарий не описан ниже, вы можете создать задачу в основном репозитории Kubernetes.
{{< /note >}}

<!-- body -->

## Сценарии использования {#use-case}

Типичные сценарии использования Deployment:

* [Создайте Deployment для развёртывания ReplicaSet](#creating-a-deployment). ReplicaSet создаст
  поды в фоновом режиме. По статусу развёртывания можно узнать, завершилось ли оно успешно.
* [Задайте новое состояние подов](#updating-a-deployment), обновив PodTemplateSpec объекта
  Deployment. Deployment создаст новый ReplicaSet и будет постепенно увеличивать число его
  реплик, одновременно уменьшая число реплик старого ReplicaSet. Так поды заменяются
  с контролируемой скоростью. Каждый новый ReplicaSet обновляет ревизию Deployment.
* [Выполните откат к предыдущей ревизии Deployment](#rolling-back-a-deployment), если текущая
  ревизия работает нестабильно. Каждый откат обновляет ревизию Deployment.
* [Увеличьте число реплик Deployment](#scaling-a-deployment), чтобы справиться с ростом нагрузки.
* [Приостановите развёртывание](#pausing-and-resuming-a-deployment), чтобы внести несколько
  изменений в PodTemplateSpec. Затем возобновите его, чтобы начать новое развёртывание.
* [Проверьте статус Deployment](#deployment-status), чтобы выяснить, не остановилось ли развёртывание.
* [Удалите старые объекты ReplicaSet](#clean-up-policy), которые больше не нужны.

## Создание Deployment {#creating-a-deployment}

В этом примере Deployment создаёт ReplicaSet, который запускает три пода с `nginx`.

{{% code_sample file="controllers/nginx-deployment.yaml" %}}

В примере:

* Поле `.metadata.name` задаёт имя Deployment, `nginx-deployment`. На основе этого имени
  Kubernetes формирует имена создаваемых объектов ReplicaSet и подов. Подробнее см. в разделе
  [Описание спецификации Deployment](#writing-a-deployment-spec).
* Deployment создаёт ReplicaSet, который запускает три реплики пода, как указано в поле
  `.spec.replicas`.
* Поле `.spec.selector` определяет, как ReplicaSet находит поды, которыми должен управлять.
  В этом примере селектор выбирает поды по метке из шаблона пода (`app: nginx`).
  Можно задать и более сложное правило, если шаблон пода ему соответствует.

  {{< note >}}
  Поле `.spec.selector.matchLabels` содержит пары «ключ — значение». Одна пара соответствует
  элементу `matchExpressions`, у которого `key` содержит ключ, `operator` имеет значение
  `In`, а массив `values` содержит только заданное значение. Для совпадения должны выполняться
  все условия из `matchLabels` и `matchExpressions`.
  {{< /note >}}

* Поле `.spec.template` содержит следующие вложенные поля.
  * Поле `.metadata.labels` задаёт для подов метку `app: nginx`.
  * Поле `.spec` задаёт спецификацию шаблона пода. В каждом поде работает один контейнер
    с образом `nginx` версии 1.14.2 из [Docker Hub](https://hub.docker.com/).
  * Поле `.spec.containers[0].name` задаёт имя контейнера `nginx`.

Убедитесь, что кластер Kubernetes запущен, затем создайте Deployment.

1. Выполните команду:

   ```shell
   kubectl apply -f https://k8s.io/examples/controllers/nginx-deployment.yaml
   ```

2. Выполните `kubectl get deployments`, чтобы проверить, создан ли Deployment.

   Пока Deployment создаётся, вывод выглядит примерно так:
   ```
   NAME               READY   UP-TO-DATE   AVAILABLE   AGE
   nginx-deployment   0/3     0            0           1s
   ```
   Команда выводит следующие столбцы.
   * `NAME` — имена объектов Deployment в пространстве имён.
   * `READY` — количество готовых реплик в формате «готовые/желаемые».
   * `UP-TO-DATE` — количество реплик, обновлённых до желаемого состояния.
   * `AVAILABLE` — количество реплик, доступных пользователям.
   * `AGE` — время с момента создания Deployment.

   В поле `.spec.replicas` задано три реплики.

3. Выполните `kubectl rollout status deployment/nginx-deployment`, чтобы проверить ход развёртывания.

   Пример вывода:
   ```
   Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
   deployment "nginx-deployment" successfully rolled out
   ```

4. Через несколько секунд снова выполните `kubectl get deployments`.

   Пример вывода:
   ```
   NAME               READY   UP-TO-DATE   AVAILABLE   AGE
   nginx-deployment   3/3     3            3           18s
   ```
   Deployment создал все три реплики. Все они используют последнюю версию шаблона пода и доступны.

5. Чтобы увидеть ReplicaSet (`rs`), созданный Deployment, выполните `kubectl get rs`.

   Пример вывода:
   ```
   NAME                          DESIRED   CURRENT   READY   AGE
   nginx-deployment-75675f5897   3         3         3       18s
   ```
   Команда выводит следующие столбцы.

   * `NAME` — имена объектов ReplicaSet в пространстве имён.
   * `DESIRED` — желаемое количество _реплик_, которое вы указываете при создании Deployment.
     Это _желаемое состояние_.
   * `CURRENT` — текущее количество реплик.
   * `READY` — количество готовых реплик.
   * `AGE` — время с момента создания ReplicaSet.

   Имя ReplicaSet имеет формат `[DEPLOYMENT-NAME]-[HASH]`. На его основе Kubernetes
   формирует имена подов.

   Значение `HASH` совпадает со значением метки `pod-template-hash` у ReplicaSet.

6. Чтобы увидеть автоматически сгенерированные метки каждого пода, выполните
   `kubectl get pods --show-labels`.

   Пример вывода:
   ```
   NAME                                READY     STATUS    RESTARTS   AGE       LABELS
   nginx-deployment-75675f5897-7ci7o   1/1       Running   0          18s       app=nginx,pod-template-hash=75675f5897
   nginx-deployment-75675f5897-kzszj   1/1       Running   0          18s       app=nginx,pod-template-hash=75675f5897
   nginx-deployment-75675f5897-qqcnn   1/1       Running   0          18s       app=nginx,pod-template-hash=75675f5897
   ```
   Созданный ReplicaSet поддерживает три пода `nginx`.

{{< note >}}
Задайте в Deployment подходящий селектор и соответствующие ему метки в шаблоне пода
(в этом примере `app: nginx`).

Подбирайте метки и селекторы так, чтобы они не пересекались с селекторами других контроллеров,
включая контроллеры Deployment и StatefulSet. Kubernetes допускает такие пересечения,
из-за которых контроллеры могут конфликтовать и вести себя непредсказуемо.
{{< /note >}}

### Метка pod-template-hash {#pod-template-hash-label}

{{< caution >}}
Не изменяйте эту метку.
{{< /caution >}}

Контроллер Deployment добавляет метку `pod-template-hash` каждому ReplicaSet, который
создаёт или берёт под управление.

Метка позволяет дочерним объектам ReplicaSet одного Deployment выбирать разные поды.
Контроллер вычисляет хеш шаблона `PodTemplate` объекта ReplicaSet и использует его
как значение метки в селекторе ReplicaSet, в шаблоне пода и в существующих подах этого ReplicaSet.

## Обновление Deployment {#updating-a-deployment}

{{< note >}}
Deployment запускает развёртывание только при изменении шаблона пода (`.spec.template`),
например при обновлении меток или образов контейнеров. Изменение числа реплик само по себе
развёртывание не запускает.
{{< /note >}}

Чтобы обновить Deployment, выполните следующие шаги.

1. Обновите поды nginx, чтобы использовать образ `nginx:1.16.1` вместо `nginx:1.14.2`.

   ```shell
   kubectl set image deployment.v1.apps/nginx-deployment nginx=nginx:1.16.1
   ```

   Можно также выполнить следующую команду:

   ```shell
   kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1
   ```
   Здесь `deployment/nginx-deployment` указывает на Deployment, `nginx` — имя обновляемого
   контейнера, а `nginx:1.16.1` — новый образ с тегом.

   Пример вывода:

   ```
   deployment.apps/nginx-deployment image updated
   ```

   Можно также отредактировать Deployment и заменить `nginx:1.14.2` на `nginx:1.16.1` в поле
   `.spec.template.spec.containers[0].image`:

   ```shell
   kubectl edit deployment/nginx-deployment
   ```

   Пример вывода:

   ```
   deployment.apps/nginx-deployment edited
   ```

2. Чтобы проверить ход развёртывания, выполните команду:

   ```shell
   kubectl rollout status deployment/nginx-deployment
   ```

   Пример вывода:

   ```
   Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
   ```

   или

   ```
   deployment "nginx-deployment" successfully rolled out
   ```

Чтобы подробнее изучить результат обновления, воспользуйтесь следующими командами.

* После успешного развёртывания выполните `kubectl get deployments`, чтобы просмотреть Deployment.

  Пример вывода:

  ```
  NAME               READY   UP-TO-DATE   AVAILABLE   AGE
  nginx-deployment   3/3     3            3           36s
  ```

* Выполните `kubectl get rs`. Deployment создал новый ReplicaSet, увеличил число его реплик
  до трёх, а число реплик старого ReplicaSet уменьшил до нуля.

  ```shell
  kubectl get rs
  ```

  Пример вывода:
  ```
  NAME                          DESIRED   CURRENT   READY   AGE
  nginx-deployment-1564180365   3         3         3       6s
  nginx-deployment-2035384211   0         0         0       36s
  ```

* Команда `kubectl get pods` теперь должна показывать только новые поды:

  ```shell
  kubectl get pods
  ```

  Пример вывода:
  ```
  NAME                                READY     STATUS    RESTARTS   AGE
  nginx-deployment-1564180365-khku8   1/1       Running   0          14s
  nginx-deployment-1564180365-nacti   1/1       Running   0          14s
  nginx-deployment-1564180365-z9gth   1/1       Running   0          14s
  ```

  Для следующего обновления подов достаточно снова изменить шаблон пода в Deployment.

  Deployment ограничивает количество подов, недоступных во время обновления. По умолчанию
  доступны не менее 75% от желаемого количества подов, а доля недоступных подов составляет
  не более 25%.

  Deployment также ограничивает количество подов сверх желаемого. По умолчанию он запускает
  не более 125% от желаемого количества подов, то есть допускает превышение до 25%.

  В примере Deployment сначала создаёт новый под, затем удаляет старый и создаёт ещё один
  новый. Он удаляет старые поды по мере того, как становится доступно достаточно новых,
  и создаёт новые по мере удаления старых. При этом доступны не менее трёх подов,
  а общее число подов не превышает четырёх. При четырёх репликах количество подов
  находилось бы в пределах от трёх до пяти.

* Чтобы получить подробные сведения о Deployment, выполните команду:
  ```shell
  kubectl describe deployments
  ```
  Пример вывода:
  ```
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
  При создании Deployment контроллер создал ReplicaSet `nginx-deployment-2035384211` и сразу
  увеличил число его реплик до трёх. При обновлении он создал ReplicaSet
  `nginx-deployment-1564180365`, запустил в нём одну реплику и дождался её готовности. Затем
  он уменьшил число реплик старого ReplicaSet до двух и увеличил число реплик нового
  до двух, чтобы в любой момент было доступно не менее трёх подов, а число созданных
  подов не превышало четырёх. Контроллер продолжил изменять число реплик по той же
  стратегии последовательного обновления. В итоге в новом ReplicaSet доступны три реплики,
  а в старом число реплик равно нулю.

{{< note >}}
При подсчёте числа доступных реплик (`availableReplicas`), которое должно оставаться
в диапазоне от `replicas - maxUnavailable` до `replicas + maxSurge`, Kubernetes не учитывает
завершающиеся поды. Поэтому во время развёртывания подов может быть больше, чем ожидалось,
а Deployment может потреблять больше ресурсов, чем предусмотрено для `replicas + maxSurge`
подов, пока не истечёт период ожидания `terminationGracePeriodSeconds` завершающихся подов.
{{< /note >}}

### Обновление во время развёртывания {#rollover-aka-multiple-updates-in-flight}

Когда контроллер обнаруживает новый Deployment, он создаёт ReplicaSet для запуска нужных
подов. При обновлении Deployment контроллер уменьшает число реплик существующего ReplicaSet,
который управляет подами, чьи метки соответствуют `.spec.selector`, а шаблон отличается
от `.spec.template`. В итоге он доводит число реплик нового ReplicaSet до `.spec.replicas`,
а число реплик всех старых объектов ReplicaSet — до нуля.

Если обновить Deployment во время развёртывания, контроллер создаст ReplicaSet для нового
шаблона и начнёт увеличивать число его реплик. ReplicaSet, число реплик которого до этого
увеличивалось, попадёт в список старых, и контроллер начнёт уменьшать число его реплик.

Допустим, вы создали Deployment с пятью репликами `nginx:1.14.2`, но обновили его до пяти
реплик `nginx:1.16.1`, когда из старого образа успели запуститься только три пода.
Deployment сразу начинает удалять три пода `nginx:1.14.2` и создавать поды `nginx:1.16.1`.
Он не ждёт, пока будут созданы все пять подов со старым образом.

### Изменение селектора меток {#label-selector-updates}

Планируйте селекторы заранее. После создания Deployment его селектор меток **неизменяем**.
Его нельзя обновить командами `kubectl patch`, `kubectl edit`, `kubectl apply`
или с помощью инструментов вроде `helm upgrade`.

Чтобы изменить селектор, удалите Deployment и создайте его заново. По умолчанию Kubernetes
удаляет и его поды, что приводит к простою. Если поды должны работать, пока вы пересоздаёте
Deployment, используйте `--cascade=orphan`. Учтите следующие последствия.

* **Добавление ключей.** Если вы пересоздаёте Deployment с более узким селектором,
  шаблон его пода **должен** соответствовать этому селектору. Если вы сужаете селектор
  в существующем манифесте, добавьте соответствующие метки в метаданные шаблона пода,
  иначе сервер API вернёт ошибку валидации. Более узкий селектор не подходит старым подам,
  у которых отсутствует новая метка. Старый ReplicaSet останется без владельца, а для
  нового Deployment будет создан новый ReplicaSet.
* **Изменение значения.** Замена значения существующего ключа, например с `v1` на `v2`,
  даёт тот же результат, что и добавление ключа. Старый ReplicaSet остаётся без владельца
  и создаётся новый.
* **Удаление ключей.** Если убрать ключ из селектора, менять метки шаблона пода необязательно.
  Более широкий селектор подходит старым подам. Существующие объекты ReplicaSet сохраняют
  владельца, и новый ReplicaSet не создаётся. Удалённая из селектора метка остаётся
  у существующих подов и объектов ReplicaSet. Чтобы убрать её, запустите новое развёртывание.

## Откат Deployment {#rolling-back-a-deployment}

Откат может понадобиться, если Deployment работает нестабильно, например если его
контейнеры постоянно аварийно завершаются и перезапускаются. По умолчанию Kubernetes
сохраняет историю развёртываний, чтобы вы могли выполнить откат в любой момент. Настроить
объём истории можно через [лимит истории ревизий](#revision-history-limit).

{{< note >}}
Deployment создаёт ревизию при запуске развёртывания. Это происходит только при изменении
шаблона пода (`.spec.template`), например его меток или образов контейнеров. Другие изменения,
в том числе масштабирование Deployment, не создают ревизию. Это позволяет одновременно
масштабировать Deployment вручную или автоматически. При откате к предыдущей ревизии
восстанавливается только шаблон пода.
{{< /note >}}

* Допустим, при обновлении Deployment вы указали тег `nginx:1.161` вместо `nginx:1.16.1`:

  ```shell
  kubectl set image deployment/nginx-deployment nginx=nginx:1.161
  ```

  Пример вывода:
  ```
  deployment.apps/nginx-deployment image updated
  ```

* Развёртывание останавливается. Проверьте его статус:

  ```shell
  kubectl rollout status deployment/nginx-deployment
  ```

  Пример вывода:
  ```
  Waiting for rollout to finish: 1 out of 3 new replicas have been updated...
  ```

* Нажмите Ctrl+C, чтобы остановить наблюдение за статусом. Подробнее о развёртываниях,
  которые перестали продвигаться, см. в разделе [Статус Deployment](#deployment-status).

* В старых объектах ReplicaSet `nginx-deployment-1564180365` и `nginx-deployment-2035384211`
  суммарно три реплики. Новый ReplicaSet, `nginx-deployment-3066724191`, содержит одну реплику.

  ```shell
  kubectl get rs
  ```

  Пример вывода:
  ```
  NAME                          DESIRED   CURRENT   READY   AGE
  nginx-deployment-1564180365   3         3         3       25s
  nginx-deployment-2035384211   0         0         0       36s
  nginx-deployment-3066724191   1         1         0       6s
  ```

* Просмотр подов показывает, что под нового ReplicaSet безуспешно пытается загрузить образ.

  ```shell
  kubectl get pods
  ```

  Пример вывода:
  ```
  NAME                                READY     STATUS             RESTARTS   AGE
  nginx-deployment-1564180365-70iae   1/1       Running            0          25s
  nginx-deployment-1564180365-jbqqo   1/1       Running            0          25s
  nginx-deployment-1564180365-hysrc   1/1       Running            0          25s
  nginx-deployment-3066724191-08mng   0/1       ImagePullBackOff   0          6s
  ```

  {{< note >}}
  Контроллер Deployment автоматически перестаёт увеличивать число реплик нового ReplicaSet.
  Момент остановки зависит от параметров `rollingUpdate`, в частности от `maxUnavailable`.
  По умолчанию Kubernetes задаёт для него значение 25%.
  {{< /note >}}

* Посмотрите подробное описание Deployment:
  ```shell
  kubectl describe deployment
  ```

  Пример вывода:
  ```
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

  Чтобы устранить проблему, выполните откат к предыдущей стабильной ревизии Deployment.

### Просмотр истории развёртывания {#checking-rollout-history-of-a-deployment}

Чтобы просмотреть историю развёртывания, выполните следующие шаги.

1. Посмотрите список ревизий Deployment:
   ```shell
   kubectl rollout history deployment/nginx-deployment
   ```

   Пример вывода:
   ```
   deployments "nginx-deployment"
   REVISION    CHANGE-CAUSE
   1           <none>
   2           <none>
   3           <none>
   ```

   При создании ревизии значение `CHANGE-CAUSE` копируется из аннотации Deployment
   `kubernetes.io/change-cause`. Задать его можно несколькими способами.

   * Добавить аннотацию командой `kubectl annotate deployment/nginx-deployment kubernetes.io/change-cause="image updated to 1.16.1"`.
   * Отредактировать манифест ресурса вручную.
   * Воспользоваться инструментом, который автоматически задаёт аннотацию.

   {{< note >}}
   В старых версиях Kubernetes для автоматического заполнения поля `CHANGE-CAUSE`
   можно было использовать флаг `--record` команд `kubectl`. Этот флаг устарел и будет
   удалён в одном из следующих выпусков.
   {{< /note >}}

2. Чтобы посмотреть подробности отдельной ревизии, выполните команду:
   ```shell
   kubectl rollout history deployment/nginx-deployment --revision=2
   ```

   Пример вывода:
   ```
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

### Откат к предыдущей ревизии {#rolling-back-to-a-previous-revision}

В этом примере откат возвращает Deployment к предыдущей ревизии, то есть к ревизии 2.

1. Отмените текущее развёртывание и вернитесь к предыдущей ревизии:
   ```shell
   kubectl rollout undo deployment/nginx-deployment
   ```

   Пример вывода:
   ```
   deployment.apps/nginx-deployment rolled back
   ```

   Чтобы вернуться к определённой ревизии, укажите её с помощью `--to-revision`:

   ```shell
   kubectl rollout undo deployment/nginx-deployment --to-revision=2
   ```

   Пример вывода:
   ```
   deployment.apps/nginx-deployment rolled back
   ```

   Подробнее о связанных командах см. в справке
   [`kubectl rollout`](/docs/reference/kubectl/generated/kubectl_rollout/).

   Deployment вернулся к предыдущей стабильной ревизии. Контроллер Deployment
   сгенерировал событие `DeploymentRollback` об откате к ревизии 2.

2. Проверьте, завершился ли откат и работает ли Deployment как ожидается:
   ```shell
   kubectl get deployment nginx-deployment
   ```

   Пример вывода:
   ```
   NAME               READY   UP-TO-DATE   AVAILABLE   AGE
   nginx-deployment   3/3     3            3           30m
   ```

3. Посмотрите подробное описание Deployment:
   ```shell
   kubectl describe deployment nginx-deployment
   ```

   Пример вывода:
   ```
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

## Масштабирование Deployment {#scaling-a-deployment}

Чтобы изменить число реплик Deployment, выполните следующую команду:

```shell
kubectl scale deployment/nginx-deployment --replicas=10
```

Пример вывода:
```
deployment.apps/nginx-deployment scaled
```

Если в кластере включено [горизонтальное автомасштабирование подов](/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/),
настройте автомасштабировщик Deployment. Он будет изменять число подов в указанном
вами диапазоне в зависимости от того, сколько ресурсов CPU потребляют работающие поды.

```shell
kubectl autoscale deployment/nginx-deployment --min=10 --max=15 --cpu-percent=80%
```

Пример вывода:
```
deployment.apps/nginx-deployment scaled
```

{{< alert color="info" title="Примечание" >}}
Если включён [функциональный переключатель](/docs/reference/command-line-tools-reference/feature-gates/)
`WorkloadWithDeployment` и Deployment использует
[групповое планирование](#automatic-podgroup-management), размер группы задаётся полем
`schedulingPolicy.gang.minCount`. Если поле `minCount` не задано, размер группы равен `.spec.replicas`.

Изменить размер группы можно двумя способами.

- Задайте, измените или удалите значение `.spec.scheduling.schedulingPolicy.gang.minCount`.
- Если `minCount` не задано, измените `.spec.replicas`.

Контроллер Deployment обновляет шаблон Workload. Прежде чем перейти к управлению
подами, контроллер ReplicaSet обновляет минимальное число подов в PodGroup
согласно шаблону. Если число реплик больше нуля, изменения применяются в следующих циклах
планирования. При этом PodGroup не создаётся заново, а работающие поды не вытесняются.
Если выполнить требования планирования невозможно, дополнительные поды остаются
в состоянии `Pending`.

При положительном числе реплик значение `gang.minCount` не должно превышать `.spec.replicas`.
Таким образом, явно заданное значение `minCount` определяет нижнюю границу как при
ручном масштабировании, так и при горизонтальном автомасштабировании подов.
Если не задавать `minCount`, размер группы будет меняться вместе с числом реплик.

Даже при явно заданном `minCount` можно уменьшить число реплик до нуля.
При этом PodGroup удаляется, а в Workload сохраняется указанное значение `minCount`
или 1, если значение не задано. При увеличении числа реплик с нуля контроллер
заново создаёт PodGroup до создания подов. Если запрошенное число реплик больше нуля,
но меньше явно заданного `minCount`, запрос отклоняется.
{{< /alert >}}

### Пропорциональное масштабирование {#proportional-scaling}

Deployment со стратегией `RollingUpdate` позволяет одновременно запускать несколько версий
приложения. Когда вы или автомасштабировщик меняете число реплик такого Deployment во
время активного или приостановленного развёртывания, контроллер распределяет дополнительные
реплики между активными объектами ReplicaSet, то есть теми, у которых есть поды. Это снижает
риск при обновлении и называется _пропорциональным масштабированием_.

Допустим, у Deployment десять реплик, [maxSurge](#max-surge) равен 3, а
[maxUnavailable](#max-unavailable) равен 2.

* Убедитесь, что все десять реплик запущены.
  ```shell
  kubectl get deploy
  ```

  Пример вывода:

  ```
  NAME                 DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
  nginx-deployment     10        10        10           10          50s
  ```

* Обновите Deployment на образ, который кластер не сможет найти.
  ```shell
  kubectl set image deployment/nginx-deployment nginx=nginx:sometag
  ```

  Пример вывода:
  ```
  deployment.apps/nginx-deployment image updated
  ```

* Обновление образа запускает развёртывание с ReplicaSet `nginx-deployment-1989198191`.
  Развёртывание останавливается из-за указанного выше ограничения `maxUnavailable`.
  Проверьте его статус:
  ```shell
  kubectl get rs
  ```

  Пример вывода:
  ```
  NAME                          DESIRED   CURRENT   READY     AGE
  nginx-deployment-1989198191   5         5         0         9s
  nginx-deployment-618515232    8         8         8         1m
  ```

* Затем автомасштабировщик запрашивает увеличение числа реплик Deployment до 15. Контроллеру
  нужно решить, куда добавить пять новых реплик. Без пропорционального масштабирования
  все пять реплик попали бы в новый ReplicaSet. Пропорциональное масштабирование распределяет
  их между активными объектами ReplicaSet. Чем больше реплик уже есть у ReplicaSet, тем
  больше новых реплик он получит. Остаток получает ReplicaSet с наибольшим числом реплик.
  Объекты ReplicaSet без реплик не участвуют в масштабировании.

В примере старый ReplicaSet получает три реплики, а новый — две. В итоге все реплики
должны перейти в новый ReplicaSet, если его новые поды станут работоспособными.
Чтобы это проверить, выполните команду:

```shell
kubectl get deploy
```

Пример вывода:
```
NAME                 DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment     15        18        7            8           7m
```

События Deployment показывают, сколько реплик получил каждый ReplicaSet.
```shell
kubectl get rs
```

Пример вывода:
```
NAME                          DESIRED   CURRENT   READY     AGE
nginx-deployment-1989198191   7         7         0         7m
nginx-deployment-618515232    11        11        11        7m
```

## Приостановка и возобновление развёртывания {#pausing-and-resuming-a-deployment}

Перед обновлением Deployment можно приостановить его развёртывание. Когда все нужные
изменения будут готовы, возобновите развёртывание. Так можно внести несколько исправлений
за один запуск развёртывания.

* Если Deployment уже создан, запросите сведения о нём:
  ```shell
  kubectl get deploy
  ```

  Пример вывода:
  ```
  NAME      DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
  nginx     3         3         3            3           1m
  ```

  Проверьте статус развёртывания:
  ```shell
  kubectl get rs
  ```

  Пример вывода:
  ```
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   3         3         3         1m
  ```

* Приостановите развёртывание:
  ```shell
  kubectl rollout pause deployment/nginx-deployment
  ```

  Пример вывода:
  ```
  deployment.apps/nginx-deployment paused
  ```

* Обновите образ контейнера в Deployment:
  ```shell
  kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1
  ```

  Пример вывода:
  ```
  deployment.apps/nginx-deployment image updated
  ```

* Убедитесь, что новое развёртывание не началось:
  ```shell
  kubectl rollout history deployment/nginx-deployment
  ```

  Пример вывода:
  ```
  deployments "nginx"
  REVISION  CHANGE-CAUSE
  1   <none>
  ```

* Проверьте статус, чтобы убедиться, что существующий ReplicaSet не изменился:
  ```shell
  kubectl get rs
  ```

  Пример вывода:
  ```
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   3         3         3         2m
  ```

* Внесите остальные изменения, например обновите требования к ресурсам:
  ```shell
  kubectl set resources deployment/nginx-deployment -c=nginx --limits=cpu=200m,memory=512Mi
  ```

  Пример вывода:
  ```
  deployment.apps/nginx-deployment resource requirements updated
  ```

  Пока развёртывание приостановлено, Deployment продолжает работать с исходной
  конфигурацией. Изменения вступят в силу после возобновления.

* Возобновите развёртывание. Deployment создаст новый ReplicaSet со всеми изменениями:
  ```shell
  kubectl rollout resume deployment/nginx-deployment
  ```

  Пример вывода:
  ```
  deployment.apps/nginx-deployment resumed
  ```

* [Наблюдайте](/docs/reference/using-api/api-concepts/#api-verbs) за ходом развёртывания до его завершения.
  ```shell
  kubectl get rs --watch
  ```

  Пример вывода:
  ```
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

* Посмотрите статус последнего развёртывания:
  ```shell
  kubectl get rs
  ```

  Пример вывода:
  ```
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   0         0         0         2m
  nginx-3926361531   3         3         3         28s
  ```

{{< note >}}
Чтобы выполнить откат приостановленного Deployment, сначала возобновите его развёртывание.
{{< /note >}}

## Статус Deployment {#deployment-status}

В течение жизненного цикла Deployment может [развёртывать новый ReplicaSet](#progressing-deployment),
[завершить развёртывание](#complete-deployment) или
[перестать продвигаться](#failed-deployment).

### Развёртывание продолжается {#progressing-deployment}

Kubernetes отмечает, что развёртывание продвигается, если произошло одно из следующих событий.

* Deployment создал новый ReplicaSet.
* Deployment увеличивает число реплик новейшего ReplicaSet.
* Deployment уменьшает число реплик старых объектов ReplicaSet.
* Новые поды переходят в состояние готовности или становятся доступными, то есть остаются
  готовыми не менее [minReadySeconds](#min-ready-seconds).

Когда отмечен прогресс развёртывания, контроллер добавляет в `.status.conditions` объекта
Deployment состояние со следующими атрибутами.

* `type: Progressing`
* `status: "True"`
* `reason: NewReplicaSetCreated` | `reason: FoundNewReplicaSet` | `reason: ReplicaSetUpdated`

Чтобы следить за ходом развёртывания, используйте `kubectl rollout status`.

### Развёртывание завершено {#complete-deployment}

Kubernetes считает развёртывание завершённым, когда выполнены все следующие условия.

* Все реплики Deployment обновлены до последней заданной версии. Все запрошенные изменения применены.
* Все реплики Deployment доступны.
* Старых реплик Deployment больше нет.

Когда развёртывание завершается, контроллер устанавливает в `.status.conditions` объекта
Deployment состояние со следующими атрибутами.

* `type: Progressing`
* `status: "True"`
* `reason: NewReplicaSetAvailable`

Состояние `Progressing` сохраняет значение `"True"` до начала следующего развёртывания.
Изменение доступности реплик влияет на состояние `Available`.

Чтобы проверить, завершилось ли развёртывание, выполните `kubectl rollout status`.
Если оно прошло успешно, команда вернёт код завершения 0.

```shell
kubectl rollout status deployment/nginx-deployment
```

Пример вывода:
```
Waiting for rollout to finish: 2 of 3 updated replicas are available...
deployment "nginx-deployment" successfully rolled out
```

Команда `kubectl rollout` завершилась с кодом 0, что означает успех:
```shell
echo $?
```
```
0
```

### Развёртывание остановилось {#failed-deployment}

Развёртывание нового ReplicaSet может остановиться по нескольким причинам.

* Недостаточная квота ресурсов.
* Ошибки проверок готовности.
* Ошибки загрузки образов.
* Недостаточно прав.
* Ограничения ресурсов, заданные через LimitRange.
* Ошибка в конфигурации среды выполнения приложения.

Для обнаружения остановившегося развёртывания можно задать в спецификации поле
[`.spec.progressDeadlineSeconds`](#progress-deadline-seconds). Оно определяет, сколько
секунд контроллер ждёт дальнейших изменений, прежде чем отметить в статусе Deployment,
что развёртывание больше не продвигается.

Следующая команда `kubectl` задаёт `progressDeadlineSeconds` так, чтобы контроллер
сообщил о прекращении развёртывания, если десять минут не будет изменений:

```shell
kubectl patch deployment/nginx-deployment -p '{"spec":{"progressDeadlineSeconds":600}}'
```

Пример вывода:
```
deployment.apps/nginx-deployment patched
```

По истечении срока контроллер Deployment добавляет условие типа `DeploymentCondition`
в `.status.conditions` со следующими атрибутами.

* `type: Progressing`
* `status: "False"`
* `reason: ProgressDeadlineExceeded`

Состояние может получить значение `"False"` и раньше, например по причине
`ReplicaSetCreateError`. После завершения развёртывания этот срок больше не учитывается.

Подробнее о состояниях см. в разделе о [соглашениях API Kubernetes](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#typical-status-properties).

{{< note >}}
Если развёртывание остановилось, Kubernetes указывает причину
`ProgressDeadlineExceeded` в статусе. Оркестраторы более высокого уровня могут
реагировать на это состояние, например откатить Deployment к предыдущей версии.
{{< /note >}}

{{< note >}}
Пока развёртывание приостановлено, Kubernetes не сверяет его ход с заданным сроком.
Вы можете приостановить развёртывание и затем возобновить его без срабатывания
условия о превышении срока из-за самой паузы.
{{< /note >}}

При слишком коротком сроке ожидания или по другим причинам могут возникнуть временные
ошибки. Например, если квота ресурсов недостаточна, в описании Deployment появится
следующий раздел:

```shell
kubectl describe deployment nginx-deployment
```

Пример вывода:
```
<...>
Conditions:
  Type            Status  Reason
  ----            ------  ------
  Available       True    MinimumReplicasAvailable
  Progressing     True    ReplicaSetUpdated
  ReplicaFailure  True    FailedCreate
<...>
```

Если выполнить `kubectl get deployment nginx-deployment -o yaml`, статус Deployment
будет выглядеть примерно так:

```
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

По истечении срока контроллер обновит статус и причину состояния `Progressing`:

```
Conditions:
  Type            Status  Reason
  ----            ------  ------
  Available       True    MinimumReplicasAvailable
  Progressing     False   ProgressDeadlineExceeded
  ReplicaFailure  True    FailedCreate
```

Проблему с квотой можно решить, уменьшив число реплик текущего Deployment или других
контроллеров либо увеличив квоту пространства имён. Если ресурсов стало достаточно
и контроллер завершил развёртывание, в статусе Deployment появится состояние
`status: "True"` с причиной `NewReplicaSetAvailable`.

```
Conditions:
  Type          Status  Reason
  ----          ------  ------
  Available     True    MinimumReplicasAvailable
  Progressing   True    NewReplicaSetAvailable
```

`type: Available` со значением `status: "True"` означает, что Deployment обеспечивает
минимальную доступность, заданную параметрами стратегии развёртывания. Состояние
`type: Progressing` со значением `status: "True"` означает, что развёртывание
продолжается или уже завершилось и минимально необходимое число новых реплик доступно.
Точное состояние можно определить по причине. Например, `reason: NewReplicaSetAvailable`
означает, что развёртывание завершено.

Чтобы определить, остановилось ли развёртывание, выполните `kubectl rollout status`.
Если срок ожидания истёк, команда вернёт ненулевой код завершения.

```shell
kubectl rollout status deployment/nginx-deployment
```

Пример вывода:
```
Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
error: deployment "nginx" exceeded its progress deadline
```

Команда `kubectl rollout` завершилась с кодом 1, что означает ошибку:
```shell
echo $?
```
```
1
```

### Действия при остановке развёртывания {#operating-on-a-failed-deployment}

К Deployment, развёртывание которого остановилось, применимы те же операции, что и
к успешно развёрнутому Deployment. Можно изменить число его реплик, вернуться к
предыдущей ревизии или приостановить развёртывание, чтобы внести несколько изменений
в шаблон пода.

## Политика очистки {#clean-up-policy}

В поле `.spec.revisionHistoryLimit` можно указать, сколько старых объектов ReplicaSet
должен хранить Deployment. Остальные будут удалены в фоновом режиме. Значение по
умолчанию — 10.

{{< note >}}
Значение 0 приводит к удалению всей истории Deployment и лишает возможности отката.
{{< /note >}}

Kubernetes начинает очистку только **после** того, как
[развёртывание завершится](#complete-deployment). Даже при значении
`.spec.revisionHistoryLimit`, равном 0, при каждом развёртывании Kubernetes сначала
создаёт новый ReplicaSet и только потом удаляет старый.

Даже при ненулевом лимите количество объектов ReplicaSet может превысить его. Например,
если поды постоянно аварийно завершаются и запускается несколько последовательных
обновлений, число объектов ReplicaSet может превысить `.spec.revisionHistoryLimit`,
поскольку развёртывание так и не завершается.

## Канареечные развёртывания {#canary-deployments}

Чтобы развернуть обновление для части пользователей или серверов, создайте несколько
объектов Deployment, по одному на каждый выпуск, по схеме канареечного развёртывания.
Эта схема описана в разделе
[Управление ресурсами](/docs/concepts/workloads/management/#canary-deployments).

Пошаговый пример приведён в руководстве
[Выпуск новой версии с помощью канареечного развёртывания](/docs/tutorials/stateless-application/canary-deployment/).

## Автоматическое управление PodGroup {#automatic-podgroup-management}

{{< feature-state feature_gate_name="WorkloadWithDeployment" >}}

Если включён [функциональный переключатель](/docs/reference/command-line-tools-reference/feature-gates/)
`WorkloadWithDeployment`, контроллер Deployment использует настройки из поля
`.spec.scheduling` для создания объекта
[Workload](/docs/concepts/workloads/workload-api/).
Для каждой активной ревизии ReplicaSet контроллер ReplicaSet создаёт объект
[PodGroup](/docs/concepts/workloads/podgroup-api/) до создания подов этой ревизии.
Так можно явно задать требования к планированию, в том числе
[групповое планирование (gang scheduling)](/docs/concepts/scheduling-eviction/gang-scheduling/),
совместное размещение подов с учётом топологии и поведение при прерывании их работы.

Для этой возможности необходимо включить функциональные переключатели
`WorkloadWithDeployment` и `GenericWorkload`, а также
[группу API](/ru/docs/concepts/overview/kubernetes-api/#api-группы) `scheduling.k8s.io/v1beta1`.
Для совместного размещения с учётом топологии дополнительно требуется
`TopologyAwareWorkloadScheduling`, а для совместного использования заявок на ресурсы —
`DRAWorkloadResourceClaims`.

Если поле `.spec.scheduling` отсутствует, контроллеры не создают объекты Workload
и PodGroup. В этом случае планировщик размещает каждый под Deployment по отдельности.

### Настройка планирования {#scheduling-configuration}

В поле `.spec.scheduling` можно указать следующие параметры.

- `schedulingPolicy` — политика планирования. Если вы задаёте её явно,
  укажите только один вариант — `basic` или `gang`.
  Если поле `.spec.scheduling` задано, но политика не указана, применяется `basic`.
  При групповом планировании `minCount` задаёт минимальное число подов, для которых
  планировщик должен найти место одновременно. Если число реплик больше нуля
  и `gang.minCount` не задано, используется значение `.spec.replicas` объекта Deployment.
  Подробнее см. в разделе [Политики планирования PodGroup](/docs/concepts/workloads/workload-api/policies/).
- `schedulingConstraints` — ограничения на совместное размещение подов Deployment
  с учётом [топологии](/docs/concepts/workloads/workload-api/topology-aware-scheduling/).
- `disruptionMode` — определяет, вытесняет ли планировщик поды по отдельности
  (`single`) или всей группой (`all`). Подробнее см. в разделе
  [Прерывание работы и приоритет](/docs/concepts/workloads/workload-api/disruption-and-priority/).
- `resourceClaims` — заявки на динамически выделяемые ресурсы, которыми совместно
  пользуются поды в каждой PodGroup.

После создания Deployment нельзя добавить или удалить поле `.spec.scheduling`.
Из его полей можно менять только `schedulingPolicy.gang.minCount`.
Чтобы изменить размер группы, задайте, измените или удалите значение этого поля.

### Пример группового планирования {#example-gang-scheduling}

В следующем примере Deployment запрашивает групповое планирование для трёх подов.
Их нужно разместить в одной зоне и при необходимости вытеснять вместе.

{{% code_sample file="controllers/deployment-gang-scheduling.yaml" %}}

На стадии альфа-тестирования для Deployment с групповым планированием требуется
стратегия `Recreate`. Сервер API отклоняет такие Deployment со стратегией `RollingUpdate`.

При обработке этого Deployment контроллеры Deployment и ReplicaSet выполняют следующие действия.

1. Создают в том же пространстве имён объект [Workload](/docs/concepts/workloads/workload-api/)
   с шаблоном `podGroupTemplate`, сформированным на основе `.spec.scheduling`.
   В этом примере используется [политика `gang`](/docs/concepts/workloads/workload-api/policies/)
   со значением `minCount: 3`.
1. Создают ReplicaSet для этой ревизии Deployment.
1. Создают по шаблону объект PodGroup. Он служит единицей планирования во время
   выполнения и содержит копию политики.
1. Создают поды, указывая имя PodGroup в поле `.spec.schedulingGroup.podGroupName`
   каждого пода. Так каждый под связывается со своей группой планирования.

Объект Workload принадлежит Deployment и сохраняется между развёртываниями.
Каждый объект PodGroup принадлежит своему ReplicaSet и ссылается на Workload через
`spec.workloadRef`. У каждой ревизии ReplicaSet свой контекст планирования.
При удалении Deployment сборщик мусора удаляет связанные с ним объекты Workload,
ReplicaSet, PodGroup и поды.

### Пример планирования по умолчанию {#example-default-scheduling}

Если в Deployment отсутствует `.spec.scheduling`, планировщик размещает поды по отдельности.
Deployment создаёт ReplicaSet с описанием всех требуемых подов. ReplicaSet создаёт поды,
а планировщик для каждого нового пода отдельно решает, где его запустить.
Объекты Workload и PodGroup при этом не создаются.

Пример Deployment с планированием по умолчанию.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-server
spec:
  replicas: 3
  # .spec.scheduling omitted → no Workload or PodGroup objects are created.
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

Если же задать `.spec.scheduling: {}`, по умолчанию применяется базовая политика
планирования. Контроллеры создают объекты Workload и PodGroup, но не требуют
одновременного размещения минимального числа подов.

### Ограничения на стадии альфа-тестирования {#workload-integration-limitations}

- Каждому активному ReplicaSet соответствует ровно один объект PodGroup.
  Если `gang.minCount` меньше `.spec.replicas`, реплики по-прежнему входят
  в одну группу и не планируются как несколько независимых групп.
- Для группового планирования требуется стратегия `Recreate`.
  Запросы на использование `RollingUpdate` с групповым планированием отклоняются.
- После создания Deployment из всех полей `.spec.scheduling` можно изменить
  только `schedulingPolicy.gang.minCount`.
- При управлении планированием через контроллеры нельзя использовать объекты
  Workload или PodGroup под внешним управлением. Запросы, в которых одновременно
  заданы `.spec.scheduling` и `.spec.template.spec.schedulingGroup`, отклоняются.
- Привязка к домену топологии сохраняется на всё время существования PodGroup.
  Если в выбранном домене не хватает ресурсов, поды, созданные на замену,
  могут оставаться в состоянии `Pending`, даже если в другом домене есть свободные ресурсы.
- Поле `disruptionMode` влияет только на вытеснение подов планировщиком.
  При добровольном вытеснении через API действуют отдельные ограничения
  PodDisruptionBudget. Они не препятствуют развёртываниям со стратегией
  `Recreate` или масштабированию по инициативе контроллера.
- Для совместного использования заявок на ресурсы нужен функциональный переключатель
  `DRAWorkloadResourceClaims`. Если он отключён, сервер API сохраняет поле
  `.spec.scheduling.resourceClaims` в Deployment, но удаляет его из PodGroup.
- Если отключить `WorkloadWithDeployment`, пока работают поды Deployment с настроенным
  планированием, у части подов могут остаться ссылки на группу планирования,
  а у других таких ссылок не будет. После повторного включения этой возможности
  для восстановления согласованности может потребоваться заново создать затронутые
  поды или их ReplicaSet.

## Описание спецификации Deployment {#writing-a-deployment-spec}

Как и для других объектов Kubernetes, в манифесте Deployment нужны поля `apiVersion`,
`kind` и `metadata`. Общие сведения о работе с манифестами см. в документации по
[развёртыванию приложений](/docs/tasks/run-application/run-stateless-application-deployment/),
настройке контейнеров и
[управлению ресурсами через kubectl](/ru/docs/concepts/overview/working-with-objects/object-management/).

Когда управляющий слой создаёт поды для Deployment, он использует `.metadata.name`
объекта Deployment как часть имени этих подов. Имя Deployment должно быть допустимым
[именем поддомена DNS](/ru/docs/concepts/overview/working-with-objects/names/#имена-поддоменов-dns),
но при этом имена хостов подов могут оказаться неожиданными. Для лучшей совместимости
используйте более строгие правила
[метки DNS](/ru/docs/concepts/overview/working-with-objects/names/#имена-меток-dns).

Deployment также требует [раздел `.spec`](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#spec-and-status).

### Шаблон пода {#pod-template}

У `.spec` два обязательных поля — `.spec.template` и `.spec.selector`.

`.spec.template` — это [шаблон пода](/ru/docs/concepts/workloads/pods/#pod-templates).
У него та же схема, что у [пода](/docs/concepts/workloads/pods/). Шаблон
вложен в Deployment, поэтому у него нет собственных полей `apiVersion` и `kind`.

Помимо обязательных полей пода, в шаблоне Deployment нужно указать подходящие метки
и политику перезапуска. Метки не должны подходить под селекторы других контроллеров.
Подробнее см. в разделе [Селектор](#selector).

Полю [`.spec.template.spec.restartPolicy`](/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy)
разрешено только значение `Always`. Оно используется и по умолчанию.

### Реплики {#replicas}

Необязательное поле `.spec.replicas` задаёт желаемое количество подов. По умолчанию
используется значение 1.

Если сначала изменить число реплик Deployment вручную, например командой
`kubectl scale deployment deployment --replicas=X`, а затем применить манифест командой
`kubectl apply -f deployment.yaml`, значение из манифеста перезапишет результат
ручного масштабирования.

Если числом реплик Deployment управляет
[HorizontalPodAutoscaler](/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
или другой аналогичный API, оставьте `.spec.replicas` незаданным. Тогда
{{< glossary_tooltip text="управляющий слой" term_id="control-plane" >}} Kubernetes
будет управлять этим полем автоматически.

### Селектор {#selector}

Обязательное поле `.spec.selector` задаёт
[селектор меток](/ru/docs/concepts/overview/working-with-objects/labels/), по которому
Deployment выбирает поды.

`.spec.selector` должен соответствовать меткам `.spec.template.metadata.labels`,
иначе API отклонит запрос.

В API `apps/v1` поля `.spec.selector` и `.metadata.labels` нужно задать явно, поскольку
они не наследуют значение `.spec.template.metadata.labels`. После создания Deployment
поле `.spec.selector` в `apps/v1` неизменяемо.

Deployment может завершить поды с подходящими метками, если их шаблон отличается от
`.spec.template` или общее число таких подов превышает `.spec.replicas`. Если подов
меньше, чем требуется, Deployment запускает новые по шаблону `.spec.template`.

{{< note >}}
Не создавайте другие поды с метками, подходящими под этот селектор, напрямую или с помощью
других объектов Deployment и контроллеров, таких как ReplicaSet или ReplicationController.
Kubernetes допускает это, но первый Deployment будет считать такие поды своими.
{{< /note >}}

Контроллеры с пересекающимися селекторами могут конфликтовать и работать некорректно.

### Стратегия {#strategy}

Поле `.spec.strategy` задаёт, как заменяются старые поды новыми. Допустимые значения
`.spec.strategy.type` — `Recreate` и `RollingUpdate`. По умолчанию используется `RollingUpdate`.

#### Пересоздание подов {#recreate-deployment}

Если `.spec.strategy.type` равно `Recreate`, Deployment завершает все существующие
поды перед созданием новых.

{{< note >}}
Такой порядок гарантирован только при обновлении Deployment. Контроллер сразу
инициирует завершение всех подов старой ревизии и ждёт, пока они будут удалены,
прежде чем создавать поды новой ревизии.

Если удалить под вручную, его жизненным циклом управляет ReplicaSet. Он создаст замену
немедленно, даже если старый под ещё находится в состоянии `Terminating`. Если для подов
нужно строго соблюдать верхнюю границу числа реплик, рассмотрите
[StatefulSet](/docs/concepts/workloads/controllers/statefulset/).
{{< /note >}}

#### Последовательное обновление {#rolling-update-deployment}

Если `.spec.strategy.type` равно `RollingUpdate`, Deployment обновляет поды постепенно.
Он уменьшает число реплик старых объектов ReplicaSet и увеличивает число реплик нового.
Для управления этим процессом можно задать `maxUnavailable` и `maxSurge`.

##### Максимум недоступных подов {#max-unavailable}

Необязательное поле `.spec.strategy.rollingUpdate.maxUnavailable` задаёт максимальное
число подов, которые могут быть недоступны во время обновления. Значение задаётся
как абсолютное число, например 5, или как доля от желаемого числа подов, например 10%.
Процент пересчитывается в целое число с округлением вниз. Если
`.spec.strategy.rollingUpdate.maxSurge` равно 0, значение `maxUnavailable` должно быть
ненулевым. По умолчанию используется 25%.

Например, при значении 30% уже в начале последовательного обновления число реплик
старого ReplicaSet можно уменьшить до 70% от желаемого. По мере готовности новых подов
число реплик старого ReplicaSet можно уменьшать, а число реплик нового — увеличивать.
При этом на протяжении всего обновления доступно не менее 70% от желаемого числа подов.

##### Максимум дополнительных подов {#max-surge}

Необязательное поле `.spec.strategy.rollingUpdate.maxSurge` задаёт максимальное число
подов, которые можно создать сверх желаемого. Значение задаётся как абсолютное число,
например 5, или как доля от желаемого числа подов, например 10%. При пересчёте процента
результат округляется вверх. Если `maxUnavailable` равно 0, значение `maxSurge` должно
быть ненулевым. По умолчанию используется 25%.

Например, при значении 30% число реплик нового ReplicaSet можно увеличить сразу после начала
последовательного обновления, так чтобы общее число старых и новых подов не превысило 130%
от желаемого. По мере завершения старых подов число реплик нового ReplicaSet можно
продолжать увеличивать, сохраняя общее число работающих подов в пределах 130%.

Примеры Deployment со стратегией `RollingUpdate` и параметрами `maxUnavailable` и `maxSurge`:

{{< tabs name="tab_with_md" >}}
{{% tab name="maxUnavailable" %}}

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
{{% tab name="maxSurge" %}}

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
{{% tab name="Оба параметра" %}}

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

### Срок ожидания прогресса {#progress-deadline-seconds}

Необязательное поле `.spec.progressDeadlineSeconds` задаёт, сколько секунд ждать прогресса
развёртывания. Если срок истёк, Kubernetes сообщает, что
[развёртывание остановилось](#failed-deployment). В статусе ресурса появляется состояние
с атрибутами `type: Progressing`, `status: "False"` и `reason: ProgressDeadlineExceeded`.
Контроллер Deployment продолжает попытки развёртывания. Значение по умолчанию — 600.

Если вы задаёте это поле, его значение должно быть больше `.spec.minReadySeconds`.

### Минимальное время готовности {#min-ready-seconds}

Необязательное поле `.spec.minReadySeconds` задаёт минимальное число секунд, в течение
которых вновь созданный под должен оставаться готовым, а его контейнеры не должны
аварийно завершаться. По истечении этого времени под считается доступным. Значение
по умолчанию — 0, то есть под считается доступным сразу после перехода в состояние
готовности. Подробнее о готовности см. в разделе
[Проверки контейнеров](/docs/concepts/workloads/pods/pod-lifecycle/#container-probes).

### Завершающиеся поды {#terminating-pods}

{{< feature-state feature_gate_name="DeploymentReplicaSetTerminatingReplicas" >}}

Сведения о завершающихся подах доступны, если
[функциональный переключатель](/docs/reference/command-line-tools-reference/feature-gates/)
`DeploymentReplicaSetTerminatingReplicas` включён на
[сервере API](/docs/reference/command-line-tools-reference/kube-apiserver/)
и в [kube-controller-manager](/docs/reference/command-line-tools-reference/kube-controller-manager/).

Поды могут долго завершаться после удаления или уменьшения числа реплик и в это время
продолжают потреблять ресурсы. Поэтому общее число подов может временно превышать
`.spec.replicas`. Число завершающихся подов можно отслеживать по полю
`.status.terminatingReplicas` объекта Deployment.

### Лимит истории ревизий {#revision-history-limit}

Deployment хранит историю ревизий в объектах ReplicaSet, которыми управляет.

Необязательное поле `.spec.revisionHistoryLimit` задаёт, сколько старых объектов
ReplicaSet хранить для отката. Эти объекты занимают место в `etcd` и увеличивают
объём вывода `kubectl get rs`. Конфигурация ревизии Deployment хранится в соответствующем
ReplicaSet. После его удаления вернуться к этой ревизии нельзя. По умолчанию Kubernetes
хранит десять старых объектов ReplicaSet. Подходящее значение зависит от частоты
обновлений и их стабильности.

При нулевом значении Kubernetes удаляет все старые объекты ReplicaSet, число реплик
которых равно нулю. После удаления истории откатить новое развёртывание нельзя.

### Пауза {#paused}

Необязательное логическое поле `.spec.paused` позволяет приостановить или возобновить
развёртывание Deployment. Пока Deployment приостановлен, изменения его PodTemplateSpec
не запускают новое развёртывание. При создании Deployment развёртывание по умолчанию
активно.

## {{% heading "whatsnext" %}} {#what-s-next}

* Подробнее о [подах](/ru/docs/concepts/workloads/pods/).
* [Запустите приложение без состояния с помощью Deployment](/docs/tasks/run-application/run-stateless-application-deployment/).
* См. {{< api-reference page="apps/deployment-v1" >}} для описания API Deployment.
* Узнайте, как [PodDisruptionBudget](/docs/concepts/workloads/pods/disruptions/) помогает
  поддерживать доступность приложения во время сбоев.
* [Создайте Deployment](/ru/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/) с помощью kubectl.
