---
title: Додавання та видалення контейнерів у запущеному Podʼі
content_type: task
weight: 35
min-kubernetes-server-version: 1.38
---

<!-- overview -->

{{< feature-state feature_gate_name="DynamicContainers" >}}

На цій сторінці показано, як додавати {{< glossary_tooltip text="контейнери застосунків" term_id="app-container" >}} до запущеного {{< glossary_tooltip text="Podʼа" term_id="pod" >}} та видаляти їх без перестворення Podʼа. Ці зміни вносяться через субресурс `dynamic` Podʼа. Ви також можете використовувати цей субресурс для внесення інших змін до Podʼа.

Щоб дізнатися, як це працює, та ознайомитися з повним переліком обмежень, прочитайте [Динамічні контейнери](/docs/concepts/workloads/pods/dynamic-containers/).

## {{% heading "prerequisites" %}} {#before-you-begin}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

Ви маєте увімкнути [функціональну можливість](/docs/reference/command-line-tools-reference/feature-gates/#DynamicContainers) `DynamicContainers` на API-сервері та на kubelet кожного вузла, де ви хочете її використовувати. Якщо вузол не підтримує цю функцію, API-сервер відхиляє оновлення.

Ваші вузли мають працювати під Linux. Вузли Windows не підтримують динамічні контейнери.

Вам потрібні дозволи `get` і `patch` для субресурсу `pods/dynamic` у просторі імен, який ви використовуєте для цього завдання. Типові ролі `admin` і `edit` не надають цього дозволу. Цей дозвіл дає користувачеві змогу вносити будь-які зміни, які дозволяє субресурс `dynamic`, а не лише додавати та видаляти контейнери. Адміністратор кластера може надати його за допомогою Role, подібної до наведеної нижче, та RoleBinding. Докладніше див. [Використання авторизації RBAC](/docs/reference/access-authn-authz/rbac/).

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: dynamic-containers-editor
  namespace: dynamic-containers-example
rules:
- apiGroups: [""]
  resources: ["pods/dynamic"]
  verbs: ["get", "patch", "update"]
```

Для використання `--subresource dynamic` версія клієнта `kubectl` має бути не нижчою за v1.32.

## Створення простору імен {#create-a-namespace}

Створіть простір імен, щоб ресурси, які ви створите в цьому завданні, були ізольовані від решти вашого кластера:

```shell
kubectl create namespace dynamic-containers-example
```

## Створення Podʼа {#create-a-pod}

Нижче наведено маніфест Podʼа з одним контейнером застосунку на імʼя `main`:

{{% code_sample file="pods/dynamic-containers.yaml" %}}

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/dynamic-containers.yaml --namespace=dynamic-containers-example
```

Дочекайтеся запуску Podʼа:

```shell
kubectl wait --for=condition=Ready pod/dynamic-demo --namespace=dynamic-containers-example
```

Ви можете додавати або видаляти контейнери, лише коли Pod перебуває у фазі `Running` і лише після завершення роботи всіх його {{< glossary_tooltip text="контейнерів ініціалізації" term_id="init-container" >}}.

## Додавання контейнера {#add-a-container}

Створіть файл з назвою `add-helper.yaml` з таким вмістом:

```yaml
spec:
  containers:
  - name: helper
    image: busybox:1.28
    command: ["sh", "-c", "trap 'exit 0' TERM; echo helper started; while true; do sleep 1; done"]
    resources:
      requests:
        cpu: "50m"
        memory: "32Mi"
```

Команда `trap` забезпечує швидку зупинку контейнера, коли ви згодом його видалите.

Застосуйте патч до Podʼа через субресурс `dynamic`:

```shell
kubectl patch pod dynamic-demo --namespace=dynamic-containers-example \
  --subresource dynamic --patch-file add-helper.yaml
```

Типово `kubectl patch` використовує стратегічний патч злиття. Цей тип патча зіставляє контейнери за назвою. Оскільки в Podʼі немає контейнера з назвою `helper`, патч додає його до `spec.containers`.

Ви також можете внести таку саму зміну за допомогою однієї з цих команд:

```shell
# kubectl edit pod dynamic-demo --namespace=dynamic-containers-example --subresource dynamic
# kubectl apply -f <updated-manifest> --namespace=dynamic-containers-example --subresource dynamic --server-side
```

Перевірте стан кожного контейнера:

```shell
kubectl get pod dynamic-demo --namespace=dynamic-containers-example \
  --output=jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.state}{"\n"}{end}'
```

Одразу після застосування патча результат буде приблизно таким:

```none
helper {"waiting":{"message":"The container has not been allocated by the kubelet yet","reason":"Unallocated"}}
main {"running":{"startedAt":"2026-11-16T18:00:00Z"}}
```

Причина `Unallocated` означає, що {{< glossary_tooltip text="kubelet" term_id="kubelet" >}} ще не прийняв зміну. kubelet перевіряє, чи достатньо на вузлі ресурсів для запитів контейнера, так само як під час [зміни розміру на місці](/docs/tasks/configure-pod-container/resize-container-resources/). Контейнер у цьому стані не впливає на готовність Podʼа. Після того як kubelet прийме контейнер, Pod не буде готовим, доки цей контейнер не стане готовим.

Стан `Unallocated` може тривати дуже недовго. Якщо вузол уже має образ і достатньо вільних ресурсів, контейнер на момент перевірки може вже працювати.

За кілька секунд виконайте команду ще раз. Ви маєте побачити, що обидва контейнери працюють:

```none
helper {"running":{"startedAt":"2026-11-16T18:00:05Z"}}
main {"running":{"startedAt":"2026-11-16T18:00:00Z"}}
```

Перегляньте журнали доданого контейнера:

```shell
kubectl logs dynamic-demo --namespace=dynamic-containers-example --container=helper
```

Результат буде приблизно таким:

```none
helper started
```

## Видалення контейнера {#remove-a-container}

Ви можете видалити контейнер лише після того, як його статус зʼявиться в `status.containerStatuses` Podʼа.

Видаліть контейнер `helper`. У патчі `$patch: delete` вказує API-серверу видалити контейнер із цією назвою:

```shell
kubectl patch pod dynamic-demo --namespace=dynamic-containers-example \
  --subresource dynamic --patch '{"spec":{"containers":[{"name":"helper","$patch":"delete"}]}}'
```

kubelet зупиняє контейнер. Він використовує `terminationGracePeriodSeconds` Podʼа, так само як і під час зупинки контейнера з інших причин.

Ще раз перевірте стан кожного контейнера:

```shell
kubectl get pod dynamic-demo --namespace=dynamic-containers-example \
  --output=jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.state}{"\n"}{end}'
```

Результат буде приблизно таким:

```none
helper {"terminated":{"exitCode":0,"finishedAt":"2026-11-16T18:02:01Z","reason":"Completed","startedAt":"2026-11-16T18:00:05Z"}}
main {"running":{"startedAt":"2026-11-16T18:00:00Z"}}
```

Контейнера `helper` більше немає в `spec.containers`, але його статус залишається в Podʼі. Доки статус залишається там, ви все ще можете читати журнали видаленого контейнера через API:

```shell
kubectl get --raw "/api/v1/namespaces/dynamic-containers-example/pods/dynamic-demo/log?container=helper"
```

<!-- TODO(KEP-5972): switch to kubectl logs once kubectl accepts removed containers. -->
{{< alert color="info" title="Примітка" >}}
`kubectl logs` поки що не приймає контейнери, які було видалено з Podʼа. Це відома проблема, яку буде виправлено в майбутньому випуску kubectl. До того часу використовуйте команду `kubectl get --raw`, наведену вище.
{{< /alert >}}

kubelet зберігає статуси та журнали не більше ніж 10 видалених контейнерів у кожному Podʼі. Якщо їх більше, він видаляє ті, що зупинилися найраніше. Статус і журнали видаленого контейнера також зникають, якщо цей контейнер видаляє процес [збирання сміття контейнерів](/docs/concepts/architecture/garbage-collection/#container-image-garbage-collection).

Ви не можете додати інший контейнер з назвою `helper`, доки статус видаленого контейнера `helper` залишається в Podʼі. Використайте іншу назву.

## Одночасна зміна кількох контейнерів {#change-several-containers-at-once}

Один запит до субресурсу `dynamic` може додавати й видаляти контейнери, а також змінювати інші поля, наприклад образи та ресурси контейнерів. kubelet застосовує додавання та видалення контейнерів, зміни образів і ресурсів разом або не застосовує жодної з цих змін.

Наприклад, якщо на вузлі недостатньо вільних ЦП та памʼяті для запиту, kubelet очікує:

* Pod має стан `PodResizePending` з причиною `Deferred`.
* Додані контейнери залишаються у стані `Waiting` з причиною `Unallocated`.
* Видалені контейнери продовжують працювати, а зміни образів не застосовуються.

Коли на вузлі достатньо ресурсів, kubelet застосовує зміни. Якщо API-сервер може визначити, що запити ресурсів перевищують загальну місткість вузла для Podʼів, він відхиляє запит. Якщо kubelet визначить, що зміну ніколи не вдасться розмістити на вузлі, причиною буде `Infeasible` замість `Deferred`. Докладніше про стан `PodResizePending` читайте в розділі [Статус зміни розміру Podʼа](/docs/tasks/configure-pod-container/resize-container-resources/#pod-resize-status).

## Усунення несправностей {#troubleshooting}

### Запит заборонено {#the-request-is-forbidden}

Якщо ви не маєте дозволу на використання субресурсу `dynamic`, результат буде приблизно таким:

```none
Error from server (Forbidden): pods "dynamic-demo" is forbidden: User "jane" cannot get resource "pods/dynamic" in API group "" in the namespace "dynamic-containers-example"
```

Попросіть адміністратора кластера надати вам доступ, як показано в розділі [Перш ніж почати](#before-you-begin).

### Сервер не може знайти субресурс {#the-server-cannot-find-the-subresource}

Якщо функціональну можливість `DynamicContainers` (або `DynamicNodeLocalEphemeralVolumes`) не ввімкнено для API-сервера, субресурс `dynamic` не існує. Те саме відбувається, якщо адміністратор кластера вимкнув субресурс за допомогою прапорця `--disable-pod-subresources` компонента kube-apiserver. Результат буде приблизно таким:

```none
Error from server (NotFound): the server could not find the requested resource
```

### Вузол не підтримує динамічні контейнери {#the-node-does-not-support-dynamic-containers}

Якщо функціональну можливість `DynamicContainers` не ввімкнено для kubelet на вузлі Podʼа, API-сервер відхиляє запит із помилкою, подібною до цієї:

```none
pod update requires features DynamicContainers which are not available on node "node-1"
```

Попросіть адміністратора кластера увімкнути функціональну можливість для kubelet на цьому вузлі.

### Запит не використовує субресурс {#the-request-does-not-use-the-subresource}

Якщо пропустити `--subresource dynamic`, запит оновлює Pod безпосередньо. Оновлення Podʼа не може додавати чи видаляти контейнери, тому запит завершується з помилкою, яка містить `pod updates may not add or remove containers`.

### Зміна недопустима {#the-change-is-not-valid}

API-сервер відхиляє зміни, які не підтримуються динамічними контейнерами. У повідомленні про помилку зазначено поле та причину. Ось кілька поширених прикладів:

* Pod не запущено:
  `containers may only be added or removed while the pod is Running, but it is "Pending"`.
* Контейнер є привілейованим:
  `privileged containers may not be added to an existing pod`.
* Контейнер використовує порт хоста:
  `containers with host ports may not be added to an existing pod`.
* Назву використовував видалений контейнер, статус якого все ще залишається в Podʼі:
  `a status for container "helper" is still present; the name may not be reused until the previous container's status is removed`.
* Контейнер додано, але його статус ще не повідомлено:
  `container "helper" may not be removed until its status is reported`.
* Додавання чи видалення контейнера змінило б [клас якості обслуговування](/docs/concepts/workloads/pods/pod-qos/) Podʼа:
  `Pod QOS Class may not change as a result of resizing or adding or removing containers`.

Повний перелік обмежень наведено на сторінці [Динамічні контейнери](/docs/concepts/workloads/pods/dynamic-containers/).

## Прибирання {#clean-up}

Видаліть свій простір імен. Це призведе до видалення Podʼа, створеного для цього завдання:

```shell
kubectl delete namespace dynamic-containers-example
```

## {{% heading "whatsnext" %}} {#what-s-next}

* Прочитайте про [динамічні контейнери](/docs/concepts/workloads/pods/dynamic-containers/).
* Дізнайтеся, як [змінити розмір ресурсів CPU та памʼяті, призначених контейнерам](/docs/tasks/configure-pod-container/resize-container-resources/).
* Прочитайте про [ефемерні контейнери](/docs/concepts/workloads/pods/ephemeral-containers/).
* Дізнайтеся про [використання авторизації RBAC](/docs/reference/access-authn-authz/rbac/).
