---
title: Надання ресурсів CPU та памʼяті рівня Pod
content_type: task
weight: 30
min-kubernetes-server-version: 1.34
---

<!-- overview -->

{{< feature-state feature_gate_name="PodLevelResources" >}}

Ця сторінка показує, як вказати ресурси CPU та памʼяті для Podʼа на рівні Podʼа, додатково до специфікацій ресурсів на рівні контейнера. Вузол Kubernetes виділяє ресурси для Podʼів на основі запитів ресурсів Podʼа. Ці запити можуть бути визначені на рівні Podʼа або індивідуально для контейнерів у Podʼі. Коли присутні обидва, запити на рівні Pod мають пріоритет.

Аналогічно, використання ресурсів Pod обмежується лімітами, які також можуть бути встановлені на рівні Podʼа або індивідуально для контейнерів у Podʼі. Знову ж таки, ліміти рівня Pod мають пріоритет, коли присутні обидва. Це дозволяє гнучко керувати ресурсами, дозволяючи контролювати розподіл ресурсів як на рівні Pod, так і на рівні контейнера.

Для ресурсів на рівні Podʼа:

* Пріоритет: Коли вказані як ресурси на рівні Pod, так і на рівні контейнера, ресурси на рівні Pod мають пріоритет.
* QoS: Ресурси на рівні Pod мають пріоритет у впливі на клас QoS Pod.
* OOM Score: Розрахунок коригування OOM score враховує як ресурси на рівні Pod, так і на рівні контейнера.

## {{% heading "prerequisites" %}} {#before-you-begin}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

## Обмеження {#limitations}

Для Kubernetes {{< skew currentVersion >}}, зміна розміру ресурсів на рівні Pod має такі обмеження:

* **Типи ресурсів:** На рівні Pod можна вказати CPU, памʼять, великі сторінки та PID. Для PID потрібні [функціональна можливість](/docs/reference/command-line-tools-reference/feature-gates/) `PerPodPIDLimit` і cgroup v2; підтримуються лише `limits`, а не `requests`. Докладніше дивіться [Обмеження PID для окремих Podʼів](/docs/concepts/policy/pid-limiting/#per-pod-pid-limits).
* **Операційна система:** Ресурси на рівні Pod не підтримуються для Windows Podʼів.
* **Менеджери ресурсів:** Менеджери ресурсів Topology Manager, Memory Manager та CPU Manager підтримують ресурси на рівні Pod, коли увімкнено функціональну можливість [`PodLevelResourceManagers`](/docs/reference/command-line-tools-reference/feature-gates/#PodLevelResourceManagers). Див. [Менеджери ресурсів на рівні Pod](/docs/concepts/resource-management/resource-managers/#pod-level-resource-managers) для отримання додаткової інформації. Без увімкнення цієї функціональної можливості вони не вирівнюють Podʼи та контейнери на основі ресурсів на рівні Pod.

<!-- steps -->

## Створіть простір імен {#create-a-namespace}

Створіть простір імен, щоб ресурси, які ви створюєте в цій вправі, були ізольовані від решти вашого кластера.

```shell
kubectl create namespace pod-resources-example
```

## Створіть Pod із запитами та лімітами памʼяті на рівні Podʼа {#create-a-pod-with-memory-requests-and-limits-at-pod-level}

Щоб вказати запити памʼяті для Podʼа на рівні Podʼа, включіть поле `resources.requests.memory` у маніфест Podʼа. Щоб вказати ліміт памʼяті, включіть `resources.limits.memory`.

У цій вправі ви створюєте Pod, який має один контейнер. Pod має запит памʼяті 100 MiB і ліміт памʼяті 200 MiB. Ось конфігураційний файл для Podʼа:

{{% code_sample file="pods/resource/pod-level-memory-request-limit.yaml" %}}

Розділ `args` у маніфесті надає аргументи для контейнера під час його запуску. Аргументи `"--vm-bytes", "150M"` вказують контейнеру спробувати виділити 150 MiB памʼаяті.

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/resource/pod-level-memory-request-limit.yaml --namespace=pod-resources-example
```

Перевірте, що Pod працює:

```shell
kubectl get pod memory-demo --namespace=pod-resources-example
```

Перегляньте детальну інформацію про Pod:

```shell
kubectl get pod memory-demo --output=yaml --namespace=pod-resources-example
```

Вивід показує, що Pod має запит памʼяті 100 MiB і ліміт памʼяті 200 MiB.

```yaml
...
spec:
  containers:
  ...
  resources:
    requests:
      memory: 100Mi
    limits:
      memory: 200Mi
...
```

Запустіть `kubectl top`, щоб отримати метрики для Podʼа:

```shell
kubectl top pod memory-demo --namespace=pod-resources-example
```

Вивід показує, що Pod використовує близько 162,900,000 байтів памʼяті, що становить близько 150 MiB. Це більше, ніж запит Pod у 100 MiB, але в межах ліміту Pod у 200 MiB.

```none
NAME                        CPU(cores)   MEMORY(bytes)
memory-demo                 <something>  162856960
```

## Створіть Pod із запитами та лімітами CPU на рівні Podʼа {#create-a-pod-with-cpu-requests-and-limits-at-pod-level}

Щоб вказати запит CPU для Podʼа, включіть поле `resources.requests.cpu` у маніфест Podʼа. Щоб вказати ліміт CPU, включіть `resources.limits.cpu`.

У цій вправі ви створюєте Pod, який має один контейнер. Pod має запит 0.5 CPU і ліміт 1 CPU. Ось конфігураційний файл для Podʼа:

{{% code_sample file="pods/resource/pod-level-cpu-request-limit.yaml" %}}

Розділ `args` конфігураційного файлу надає аргументи для контейнера під час його запуску. Аргумент `-cpus "2"` вказує контейнеру спробувати використовувати 2 CPU.

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/resource/pod-level-cpu-request-limit.yaml --namespace=pod-resources-example
```

Перевірте, що Pod працює:

```shell
kubectl get pod cpu-demo --namespace=pod-resources-example
```

Перегляньте детальну інформацію про Pod:

```shell
kubectl get pod cpu-demo --output=yaml --namespace=pod-resources-example
```

Вивід показує, що Pod має запит CPU 500 milliCPU і ліміт CPU 1 CPU.

```yaml
spec:
  containers:
  ...
  resources:
    limits:
      cpu: "1"
    requests:
      cpu: 500m
```

Використовуйте `kubectl top`, щоб отримати метрики для Podʼа:

```shell
kubectl top pod cpu-demo --namespace=pod-resources-example
```

Цей приклад виходу показує, що Pod використовує 974 milliCPU, що трохи менше ліміту 1 CPU, вказаного в конфігурації Pod.

```none
NAME                        CPU(cores)   MEMORY(bytes)
cpu-demo                    974m         <something>
```

Нагадаємо, що встановивши `-cpus "2"`, ви налаштували контейнер на спробу використовувати 2 CPU, але контейнеру дозволено використовувати лише близько 1 CPU. Використання CPU контейнера обмежується, оскільки контейнер намагається використовувати більше ресурсів CPU, ніж ліміт CPU Pod.

## Створіть Pod із запитами та лімітами ресурсів як на рівні Podʼа, так і на рівні контейнера {#create-a-pod-with-resource-requests-and-limits-at-both-pod-level-and-container-level}

Щоб призначити ресурси CPU та памʼяті Podʼа, ви можете вказати їх як на рівні Podʼа, так і на рівні контейнера. Включіть поле `resources` у специфікацію Podʼа, щоб визначити ресурси для всього Podʼа. Додатково включіть поле `resources` у специфікацію контейнера в маніфесті Podʼа, щоб встановити вимоги до ресурсів для конкретного контейнера.

У цій вправі ви створите Pod із двома контейнерами, щоб дослідити взаємодію специфікацій ресурсів на рівні Podʼа і контейнера. Сам Pod матиме визначені запити та ліміти CPU, тоді як лише один із контейнерів матиме власні явні запити та ліміти ресурсів. Інший контейнер успадкує обмеження ресурсів від налаштувань на рівні Podʼа. Ось конфігураційний файл для Podʼа:

{{% code_sample file="pods/resource/pod-level-resources.yaml" %}}

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/resource/pod-level-resources.yaml --namespace=pod-resources-example
```

Перевірте, що контейнер Podʼа працює:

```shell
kubectl get pod pod-resources-demo --namespace=pod-resources-example
```

Перегляньте детальну інформацію про Pod:

```shell
kubectl get pod pod-resources-demo --output=yaml --namespace=pod-resources-example
```

Вивід показує, що один контейнер у Podʼі має запит памʼяті 50 MiB і запит CPU 0.5 ядер, з лімітом памʼяті 100 MiB і лімітом CPU 0.5 ядер. Сам Pod має запит памʼяті 100 MiB і запит CPU 1 ядро, і ліміт памʼяті 200 MiB і ліміт CPU 1 ядро.

```yaml
...
  containers:
  -
    name: pod-resources-demo-ctr-1
    resources:
      limits:
        cpu: 500m
        memory: 100Mi
      requests:
        cpu: 500m
        memory: 50Mi
...
  -
    name: pod-resources-demo-ctr-2
    resources: {}
...
  resources:
    limits:
      cpu: "1"
      memory: 200Mi
    requests:
      cpu: "1"
      memory: 100Mi
...
```

Оскільки вказані запити та ліміти на рівні Podʼа, сумарні запити, гарантовані Podʼу для обох контейнерів, дорівнюють 1 ядру CPU та 100 MiB памʼяті. Крім того, обидва контейнери разом не зможуть перевищити ліміти Podʼа — 200 MiB памʼяті та 1 ядро CPU.

## Очищення {#clean-up}

Видаліть простір імен:

```shell
kubectl delete namespace pod-resources-example
```

## {{% heading "whatsnext" %}} {#what-s-next}

### Для розробників застосунків {#for-application-developers}

* [Призначення обмежень PID для окремих Podʼів](/docs/tasks/configure-pod-container/assign-pod-pid-limit/)

* [Призначення ресурсів памʼяті для контейнерів та Podʼів](/docs/tasks/configure-pod-container/assign-memory-resource/)

* [Призначення ресурсів ЦП для Контейнерів та Podʼів](/docs/tasks/configure-pod-container/assign-cpu-resource/)

* [Зміна ресурсів ЦП і памʼяті, призначених Podʼам](/docs/tasks/configure-pod-container/resize-pod-resources/)

### Для адміністраторів кластера {#for-cluster-administrators}

* [Налаштування стандартних запитів та обмежень памʼяті для простору імен](/docs/tasks/administer-cluster/manage-resources/memory-default-namespace/)

* [Налаштування стандартних запитів та обмежень ЦП для простору імен](/docs/tasks/administer-cluster/manage-resources/cpu-default-namespace/)

* [Налаштування мінімальних та максимальних обмежень памʼяті для простору імен](/docs/tasks/administer-cluster/manage-resources/memory-constraint-namespace/)

* [Налаштування мінімальних та максимальних обмежень ЦП для простору імен](/docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace/)

* [Налаштування квот памʼяті та ЦП для простору імен](/docs/tasks/administer-cluster/manage-resources/quota-memory-cpu-namespace/)

* [Менеджери ресурсів на рівні Podʼа](/docs/concepts/resource-management/resource-managers/#pod-level-resource-managers)
