---
title: Зміна розміру ресурсів CPU Podʼів із ексклюзивними CPU
content_type: task
weight: 35
min-kubernetes-server-version: 1.38
---

<!-- overview -->

{{< feature-state feature_gate_name="InPlacePodVerticalScalingExclusiveCPUs" >}}

На цій сторінці пояснюється, як змінити кількість CPU, призначених контейнеру, що працює, без його перезапуску, якщо контейнер використовує CPU, які kubelet ексклюзивно виділив для нього.

На цій сторінці розглядається зміна розміру на місці для контейнерів, які використовують ексклюзивні CPU. Загальні відомості про зміну розміру CPU та памʼяті на місці дивіться в розділі [Зміна розміру CPU та памʼяті, призначених контейнерам](/docs/tasks/configure-pod-container/resize-container-resources/).

Функціональну можливість `InPlacePodVerticalScalingExclusiveCPUs` було впроваджено в Kubernetes 1.32. Kubelet реалізує описану на цій сторінці поведінку, починаючи з Kubernetes 1.38.

## {{% heading "prerequisites" %}} {#before-you-begin}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

Для виконання вправи на цій сторінці вам потрібно:

* Увімкнути [функціональну можливість](/docs/reference/command-line-tools-reference/feature-gates/#InPlacePodVerticalScalingExclusiveCPUs) `InPlacePodVerticalScalingExclusiveCPUs` для всіх вузлів кластера.
* Налаштувати на вузлах [статичну політику керування CPU](/docs/tasks/administer-cluster/cpu-management-policies/).
* Клієнт `kubectl` версії v1.32 або новішої для використання прапорця `--subresource=resize`.
* Щонайменше 3 CPU на вузлі, доступних для ексклюзивного виділення статичною політикою керування CPU, додатково до CPU, зарезервованих для системних служб, і запитів CPU всіх інших Podʼів, зокрема Podʼів `kube-system`.

## Про ексклюзивні CPU {#about-exclusive-cpus}

За [статичної політики керування CPU](/docs/tasks/administer-cluster/cpu-management-policies/) kubelet ексклюзивно призначає CPU контейнерам у Podʼах класу [Guaranteed](/docs/concepts/workloads/pods/pod-qos/), які запитують ціле число CPU. У Podʼі класу Guaranteed запит CPU дорівнює обмеженню CPU. Контейнер, який використовує ексклюзивні CPU, працює лише на цих CPU і не ділить їх з іншими контейнерами. Усі інші контейнери kubelet запускає на решті CPU вузла, які називаються *спільним пулом*.

*Базові CPU* контейнера — це ексклюзивні CPU, призначені цьому контейнеру kubelet під час його запуску. Під час зміни розміру kubelet продовжує призначати контейнеру базові CPU.

## Як працює зміна розміру CPU на місці {#how-in-place-cpu-resizing-works}

Щоб змінити запит і обмеження CPU контейнера, який використовує ексклюзивні CPU, оновіть субресурс `resize` Podʼа, наприклад за допомогою `kubectl patch`. Kubelet змінює призначення CPU для контейнера, що працює. За стандартної політики `resizePolicy` CPU `NotRequired` контейнер не перезапускається, а значення `status.containerStatuses[*].restartCount` не змінюється.

Залежно від напряму зміни розміру kubelet поводиться так:

* **Збільшення:** kubelet зберігає всі CPU, які контейнер уже використовує, і додає CPU зі спільного пулу, що топологічно близькі до них. Якщо ви налаштували політику [Topology Manager](/docs/tasks/administer-cluster/topology-manager/), відмінну від `none`, нові CPU також відповідають спорідненості NUMA Podʼа.
* **Зменшення:** kubelet вилучає з контейнера надлишкові CPU і повертає їх до спільного пулу. Контейнер зберігає свої базові CPU.
* **Кількість CPU не змінюється:** якщо зміна розміру стосується лише памʼяті або лише іншого контейнера Podʼа, призначення CPU цьому контейнеру не змінюється.

У більшості випадків, якщо kubelet не може виконати запит на зміну розміру, він відхиляє його як нездійсненний і не повторює спробу. Pod отримує стан `PodResizePending` з `reason: Infeasible`, а kubelet збільшує метрику `kubelet_pod_infeasible_resizes_total`. Для контейнера, який використовує ексклюзивні CPU, нездійсненними є такі запити на зміну розміру:

* Перехід контейнера зі спільного пулу на ексклюзивні CPU або навпаки. Запит на ціле число CPU можна змінити лише на інший запит на ціле число CPU. Наприклад, змінити запит з 2 на 3 CPU можливо, а з 2 на 2500m або з 800m на 2 — ні.
* Зміна розміру контейнера ініціалізації, який використовує ексклюзивні CPU і не перезапускається.
* Додавання або вилучення контейнера, який використовує ексклюзивні CPU, у Podʼі класу Guaranteed.
* Зменшення кількості CPU контейнера нижче за базову.
* Збільшення кількості CPU контейнера, якщо менеджер CPU не може виділити додаткові CPU, наприклад через те, що інші контейнери вже використовують усі CPU, які kubelet може виділити ексклюзивно.
* Зміна розміру контейнера, коли статична політика працює з параметром `full-pcpus-only`, а запитана кількість CPU не відповідає вирівнюванню SMT: кількість не кратна числу CPU на фізичне ядро або на вузлі недостатньо вільних фізичних CPU.

В одному випадку kubelet відкладає зміну розміру, а не відхиляє її: менеджер CPU може виділити запитані CPU, але загальні запити CPU Podʼів на вузлі, зокрема Podʼа зі зміненим розміром, перевищують обсяг CPU, доступний для виділення на вузлі, наприклад через запити Podʼів у спільному пулі. Pod отримує стан `PodResizePending` з `reason: Deferred`, а kubelet повторює спробу, коли інші Podʼи звільнять ресурси.

Podʼи, які запитують дробову кількість CPU, як-от 800m, працюють у спільному пулі. Коли ввімкнено функціональну можливість `InPlacePodVerticalScalingExclusiveCPUs`, kubelet, як і раніше, змінює розмір таких Podʼів на місці. Наприклад, у Podʼі класу Guaranteed запит CPU 800m можна змінити на 1500m на місці. Цей шлях зміни розміру не використовує ексклюзивні CPU.

### Зміна розміру за допомогою Topology Manager {#resizing-with-the-topology-manager}

Якщо ви налаштували політику [Topology Manager](/docs/tasks/administer-cluster/topology-manager/), відмінну від `none`, під час виділення нових CPU kubelet враховує спорідненість NUMA:

* Під час збільшення kubelet зберігає поточну спорідненість NUMA Podʼа, якщо вона вміщує нову кількість CPU. Якщо kubelet потрібно розширити спорідненість, нова спорідненість NUMA включатиме всі вузли NUMA з поточної спорідненості.
* За області дії `pod` kubelet вирівнює CPU всіх контейнерів Podʼа разом. За області дії `container` kubelet вирівнює лише CPU контейнера, розмір якого змінюється.
* За області дії `pod` і політики `restricted` або `single-numa-node` один запит на зміну розміру може змінити ексклюзивні CPU лише одного контейнера. Щоб змінити розмір кількох контейнерів, надішліть окремий запит для кожного контейнера.
* Якщо Topology Manager не може вирівняти зміну розміру, kubelet відхиляє її зі станом `PodResizePending`, у якого `reason: Infeasible`, і повідомленням `Resources cannot be allocated with Topology locality`. Kubelet не повторює спробу такої зміни розміру. За політики `restricted` або `single-numa-node` це також може стосуватися зменшення розміру. Під час зменшення зберігаються лише CPU, які контейнер уже використовує, але бажаною є найвужча спорідненість NUMA, що вміщує нову кількість CPU. Якщо збережені контейнером CPU не відповідають цій спорідненості, kubelet відхиляє зменшення.

## Приклад: зміна розміру CPU Podʼа з ексклюзивними CPU {#example-resize-cpus-of-a-pod-using-exclusive-cpus}

### Створення Podʼа з ексклюзивними CPU {#create-a-pod-with-exclusive-cpus}

Створіть простір імен для цієї вправи:

```shell
kubectl create namespace cpu-exclusive-example
```

{{% code_sample file="pods/resource/pod-resize-exclusive-cpus.yaml" %}}

Контейнер у цьому Podʼі не має власного робочого навантаження. Щоб перевірити призначення CPU, прочитайте поле `Cpus_allowed_list` у файловій системі `/proc` контейнера.

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/resource/pod-resize-exclusive-cpus.yaml \
  -n cpu-exclusive-example
```

Дочекайтеся, поки Pod стане готовим:

```shell
kubectl wait --for=condition=Ready pod/resize-exclusive-cpus-demo -n cpu-exclusive-example
```

Результат буде приблизно таким:

```
pod/resize-exclusive-cpus-demo condition met
```

Перевірте CPU контейнера:

```shell
kubectl exec resize-exclusive-cpus-demo -n cpu-exclusive-example -- \
  grep Cpus_allowed_list /proc/1/status
```

Результат буде приблизно таким:

```
Cpus_allowed_list:	1-2
```

Точні CPU залежать від вузла. Перевірте призначення CPU у стані Podʼа:

```shell
kubectl get pod resize-exclusive-cpus-demo -n cpu-exclusive-example --output=yaml
```

У результаті буде показано:

* `spec.containers[0].resources` із запитом і обмеженням CPU, що дорівнюють 2.
* `status.containerStatuses[0].allocatedResources` зі значенням `cpu`, рівним 2.
* `status.containerStatuses[0].resources` зі значенням `cpu`, рівним 2.
* `status.containerStatuses[0].restartCount`, що дорівнює 0.

### Збільшення на один CPU {#scale-up-by-one-cpu}

Збільште запит і обмеження CPU з 2 до 3:

```shell
kubectl -n cpu-exclusive-example patch pod resize-exclusive-cpus-demo --subresource resize --patch \
  '{"spec":{"containers":[{"name":"app-container","resources":{"requests":{"cpu":"3"},"limits":{"cpu":"3"}}}]}}'
```

Ще раз перевірте стан Podʼа:

```shell
kubectl get pod resize-exclusive-cpus-demo -n cpu-exclusive-example --output=yaml
```

У результаті буде показано:

* `spec.containers[0].resources` із запитом і обмеженням CPU, що дорівнюють 3.
* `status.containerStatuses[0].allocatedResources` зі значенням `cpu`, рівним 3.
* `status.containerStatuses[0].resources` зі значенням `cpu`, рівним 3.
* `status.containerStatuses[0].restartCount`, як і раніше, рівним 0.

Ще раз перевірте CPU контейнера:

```shell
kubectl exec resize-exclusive-cpus-demo -n cpu-exclusive-example -- \
  grep Cpus_allowed_list /proc/1/status
```

Результат буде приблизно таким:

```
Cpus_allowed_list:	1-3
```

Контейнер зберіг базові CPU 1-2 і отримав додатковий CPU 3 зі спільного пулу.

### Спроба змінити розмір, яку kubelet не може виконати {#attempt-a-resize-the-kubelet-cannot-fulfill}

Зменште запит і обмеження CPU до 2500m. Контейнер, який використовує ексклюзивні CPU, не може перейти до спільного пулу, тому kubelet відхиляє цю зміну розміру:

```shell
kubectl -n cpu-exclusive-example patch pod resize-exclusive-cpus-demo --subresource resize --patch \
  '{"spec":{"containers":[{"name":"app-container","resources":{"requests":{"cpu":"2500m"},"limits":{"cpu":"2500m"}}}]}}'
```

Перевірте стан Podʼа:

```shell
kubectl get pod resize-exclusive-cpus-demo -n cpu-exclusive-example --output=yaml
```

У результаті буде показано:

* Стан `PodResizePending` з `reason: Infeasible`. У полі `message` стану міститься `cannot move container from exclusive to shared pool, (requested CPUs = 2500m)`.
* `spec.containers[0].resources` зі значенням `cpu`, рівним 2500m, — бажаний стан запиту на зміну розміру, що очікує.
* `status.containerStatuses[0].resources` зі значенням `cpu`, яке, як і раніше, дорівнює 3.
* `status.containerStatuses[0].restartCount`, як і раніше, рівним 0.

Переконайтеся, що контейнер і далі працює на попередніх CPU:

```shell
kubectl exec resize-exclusive-cpus-demo -n cpu-exclusive-example -- \
  grep Cpus_allowed_list /proc/1/status
```

Результат буде приблизно таким:

```
Cpus_allowed_list:	1-3
```

Запит на зміну розміру, що очікує, залишається в специфікації Podʼа, доки ви не надішлете інший запит на зміну розміру.

### Зменшення до базової кількості CPU {#scale-down-to-the-baseline-cpus}

Зменште запит і обмеження CPU з 3 до 2:

```shell
kubectl -n cpu-exclusive-example patch pod resize-exclusive-cpus-demo --subresource resize --patch \
  '{"spec":{"containers":[{"name":"app-container","resources":{"requests":{"cpu":"2"},"limits":{"cpu":"2"}}}]}}'
```

Ще раз перевірте CPU контейнера:

```shell
kubectl exec resize-exclusive-cpus-demo -n cpu-exclusive-example -- \
  grep Cpus_allowed_list /proc/1/status
```

Результат буде приблизно таким:

```
Cpus_allowed_list:	1-2
```

Контейнер зберігає базові CPU 1-2. Kubelet повернув додатковий CPU до спільного пулу, де ним можуть користуватися інші Podʼи.

### Очищення {#clean-up}

Видаліть простір імен. Це також видалить Pod із цієї вправи:

```shell
kubectl delete namespace cpu-exclusive-example
```

## Усунення несправностей {#troubleshooting}

Коли kubelet не може застосувати зміну розміру, Pod отримує стан `PodResizePending`. Значення `reason` стану — `Deferred`, якщо зміну розміру можна виконати пізніше, або `Infeasible`, якщо її неможливо виконати. Поле `message` стану пояснює причину. Для нездійсненної зміни розміру kubelet також збільшує метрику `kubelet_pod_infeasible_resizes_total` із міткою `reason_detail`, яка визначає причину. Докладніше про стани зміни розміру дивіться в розділі [Статус зміни розміру Podʼа](/docs/tasks/configure-pod-container/resize-container-resources/#pod-resize-status).

Поширені причини, з яких kubelet не застосовує зміну розміру CPU контейнера, що використовує ексклюзивні CPU:

* **Функціональну можливість вимкнено:** kubelet відхиляє кожну зміну CPU на місці для Podʼа класу Guaranteed, яким керує статична політика керування CPU, якщо функціональну можливість `InPlacePodVerticalScalingExclusiveCPUs` не ввімкнено. Повідомлення стану містить `Resize is infeasible for Guaranteed Pods`. Увімкніть функціональну можливість на вузлах.
* **Недостатньо вільних CPU:** на вузлі недостатньо вільних CPU, які kubelet може виділити ексклюзивно, оскільки інші контейнери вже їх використовують. Поле `message` стану містить `Unable to resize container exclusively allocated pool` і `not enough cpus available to satisfy request`, а kubelet не повторює спробу змінити розмір. Звільніть CPU, а потім надішліть запит знову або надішліть запит на меншу кількість CPU. За політики Topology Manager `restricted` або `single-numa-node` Topology Manager відхиляє запит до того, як менеджер CPU виділить CPU, і в полі `message` стану буде `Resources cannot be allocated with Topology locality`.
* **Недостатньо CPU, доступних для виділення на вузлі:** менеджер CPU може виділити CPU, але загальні запити CPU Podʼів на вузлі, зокрема Podʼа зі зміненим розміром, перевищують обсяг CPU, доступний для виділення на вузлі. Значення `reason` стану — `Deferred`, а kubelet повторює спробу змінити розмір, коли інші Podʼи звільнять ресурси.
* **Не можна поєднувати спільний пул і ексклюзивні CPU:** контейнер, що працює на спільних CPU, не може перейти на ексклюзивні CPU, а контейнер, який використовує ексклюзивні CPU, не може перейти до спільного пулу. Натомість відтворіть Pod із потрібним запитом CPU.
* **Зменшення нижче за базову кількість CPU:** контейнер не може звільнити базові CPU. Поле `message` стану містить `not allowed to reduce container exclusively allocated pool below baseline`.
* **Помилка вирівнювання SMT:** для параметра статичної політики `full-pcpus-only`, якщо запитана кількість CPU не кратна числу CPU на фізичне ядро або на вузлі недостатньо вільних фізичних CPU, у полі `message` стану міститься `SMT Alignment Error`. Kubelet не повторює спробу змінити розмір. Надішліть новий запит на кількість CPU, кратну числу CPU на фізичне ядро, або звільніть фізичні CPU, а потім повторіть запит.
* **Помилка вирівнювання топології:** Topology Manager не може вирівняти нові CPU зі спорідненістю NUMA Podʼа. Це також може впливати на зменшення розміру. У полі `message` стану буде `Resources cannot be allocated with Topology locality`, а kubelet не повторює спробу змінити розмір. Щоб збільшити розмір, звільніть CPU, які дадуть топології змогу вирівняти розміщення, а потім надішліть запит знову. Для зменшення розміру звільнення CPU не допоможе, оскільки контейнер зберігає лише CPU, які вже використовує. Натомість надішліть запит на іншу кількість CPU. В обох випадках можна також використати менш обмежувальну політику Topology Manager.
* **Кілька контейнерів в одному запиті:** за області дії `pod` і політики `restricted` або `single-numa-node` поле `message` стану містить `not allowed to resize exclusive CPUs of more than one container in a single operation`. Надсилайте окремий запит на зміну розміру для кожного контейнера.

## {{% heading "whatsnext" %}} {#what-s-next}

* [Зміна розміру CPU та памʼяті, призначених контейнерам](/docs/tasks/configure-pod-container/resize-container-resources/)
* [Політики керування CPU](/docs/tasks/administer-cluster/cpu-management-policies/)
* [Налаштування якості обслуговування для Podʼів](/docs/tasks/configure-pod-container/quality-service-pod/)
