---
title: Зміна розміру ресурсів CPU та памʼяті, призначених для Podʼів
content_type: task
weight: 30
min-kubernetes-server-version: 1.36
---

<!-- overview -->

{{< feature-state feature_gate_name="InPlacePodLevelResourcesVerticalScaling" >}}

На цій сторінці пояснюється, як змінити ресурси CPU та памʼяті, встановлені на рівні Podʼа, без повторного створення Podʼа.

Функція In-place Pod Resize дозволяє змінювати розподіл ресурсів запущеного Podʼа, уникнувши перерв у роботі застосунку. Процес зміни ресурсів окремих контейнерів описано в розділі [Зміна розміру ресурсів CPU та памʼяті, призначених контейнерам](/docs/tasks/configure-pod-container/resize-container-resources/).

Ця сторінка зосереджена на зміні розміру ресурсів рівня Podʼа на місці. Ресурси рівня Podʼа визначаються в `spec.resources` і є верхньою межею сукупних ресурсів, що споживають усі контейнери в Podʼі. Можливість зміни розміру ресурсів рівня Podʼа на місці дає змогу безпосередньо змінювати ці сукупні виділення CPU та памʼяті для запущеного Podʼа.

**Ключові поняття:**

* **Бажані ресурси (`spec.resources`):** Змінювані запити та ліміти CPU і памʼяті на рівні Podʼа, які оновлюються через субресурс `/resize` Podʼа.
* **Поточні ресурси (`status.resources`):** Запити та ліміти ресурсів на рівні Podʼа, які наразі налаштовано для запущеного Podʼа на вузлі, з урахуванням `spec.overhead`; для лімітів overhead додається лише до ненульових лімітів.
* **Виділені ресурси (`status.allocatedResources`):** Загальні запити ресурсів, допущені й виділені kubelet для Podʼа на вузлі, з урахуванням `spec.overhead`. Під час очікування або виконання зміни розміру планувальник враховує максимальне значення серед бажаних, виділених і поточних запитів.

## {{% heading "prerequisites" %}} {#before-you-begin}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

* Версія клієнта `kubectl` має бути не нижчою за v1.32, щоб використовувати прапорець `--subresource=resize`.
* У Linux worker-вузлах рекомендовано використовувати версію контейнерного runtime, яка підтримує API CRI `UpdatePodSandboxResources` (наприклад containerd v2.3.0 або новішу чи CRI-O v1.33.0 або новішу), щоб runtime залишався синхронізованим із оновленнями ресурсів на рівні Podʼа. У runtime, які його ще не реалізують, kubelet продовжує дію в режимі найкращої можливості.

## Статус зміни розміру Podʼа та логіка повторної спроби {#pod-resize-status-and-retry-logic}

Механізм, який kubelet використовує для відстеження та повторних спроб зміни ресурсів, спільний для запитів на зміну розміру на рівні контейнера та Podʼа.

Статуси, причини та пріоритети повторних спроб є ідентичними тим, що визначені для зміни розміру контейнера:

* **Стани Podʼа:** kubelet використовує `PodResizePending` із причинами `Infeasible` або `Deferred`, а також `PodResizeInProgress`, щоб повідомляти про стан запиту.

* **Пріоритет повторної спроби:** відкладені зміни розміру повторюються за PriorityClass, потім за класом QoS (`Guaranteed` перед `Burstable`) і нарешті за тривалістю відкладення.

* **Відстеження:** Ви можете використовувати поля `observedGeneration`, щоб встановити, якій специфікації Podʼа (`metadata.generation`) відповідає стан останнього обробленого запиту на зміну розміру.

Повний опис цих станів і логіки повторних спроб дивіться в розділі [Статус зміни розміру Podʼа](/docs/tasks/configure-pod-container/resize-container-resources/#pod-resize-status) документації щодо зміни розміру контейнерів.

## Політика зміни розміру контейнера та зміна розміру на рівні Podʼа {#container-resize-policy-and-pod-level-resize}

Зміна розміру ресурсів на рівні Podʼа не підтримує і не вимагає власної політики перезапуску.

* **Немає окремої політики на рівні Podʼа:** зміни сукупних ресурсів Podʼа (`spec.resources`) завжди застосовуються на місці без перезапуску Podʼа. Ресурси на рівні Podʼа є загальним обмеженням для cgroup Podʼа й не керують безпосередньо середовищем виконання застосунку в контейнерах.

* **[Політика контейнера](/docs/tasks/configure-pod-container/resize-container-resources/#container-resize-policies) усе ще діє**: поле `resizePolicy` і далі має бути налаштовано на рівні контейнера (`spec.containers[*].resizePolicy`, а для побічних контейнерів — `spec.initContainers[*].resizePolicy`). Ця політика визначає, чи перезапуститься окремий контейнер, коли зміняться ефективні запити або ліміти його ресурсів, незалежно від того, чи ініційовано зміни безпосередньо на рівні контейнера, чи через оновлення специфікації ресурсів Podʼа.

## Обмеження {#limitations}

Для Kubernetes {{< skew currentVersion >}} зміна розміру ресурсів на рівні Podʼа підлягає всім обмеженням, описаним для зміни розміру ресурсів на рівні контейнера, які можна знайти тут: [Зміна розміру ресурсів CPU та памʼяті, призначених контейнерам: обмеження](/docs/tasks/configure-pod-container/resize-container-resources/#limitations).

Крім того, для зміни розміру ресурсів на рівні Podʼа існують такі обмеження:

* **Перевірка запитів контейнерів:** Зміну розміру дозволено лише тоді, коли запити на ресурси на рівні Podʼа (`spec.resources.requests`) більші за або дорівнюють сукупним ефективним запитам ресурсів усіх контейнерів у Podʼі, зокрема ініціалізуючих і побічних контейнерів. Це зберігає мінімальну гарантовану доступність ресурсів для Podʼа.

* **Перевірка лімітів контейнерів:** Зміну розміру дозволено лише тоді, коли ліміт кожного окремого контейнера, зокрема ініціалізуючого або побічного, менший за або дорівнює ліміту ресурсу на рівні Podʼа (`spec.resources.limits`). Ліміт Podʼа є межею, яку жоден окремий контейнер не може перевищити, тоді як сума лімітів CPU або памʼяті контейнерів може перевищувати ліміт Podʼа, що дає змогу спільно використовувати ресурси всередині Podʼа.

* **Вилучення ресурсів:** На запущеному Podʼі можна додавати або змінювати запити й ліміти CPU та памʼяті на рівні Podʼа без зміни його класу QoS, але після встановлення `spec.resources` або окремого запиту чи ліміту на рівні Podʼа їх не можна вилучити.

* **Swap (`LimitedSwap`):** На вузлах із налаштованим `LimitedSwap` ліміт swap cgroup Podʼа, для якого доступний swap, налаштовується під час створення Podʼа, а не змінюється на місці. Запити, які змінюють доступність Podʼа до swap, змінюють ефективні запити памʼяті Podʼа для Podʼа із swap або додають ресурси на рівні Podʼа до запущеного Podʼа з увімкненим swap і лише контейнерними ресурсами, відхиляються з причиною `Infeasible`, навіть якщо контейнер має політику зміни памʼяті `RestartContainer`. Зміни лише CPU, зміни лімітів памʼяті, які зберігають доступність до swap, і зміни Podʼів, які не підтримують swap, залишаються дозволеними.

* **Ексклюзивні CPU:** Якщо вузли використовують [статичну політику менеджера CPU](/docs/tasks/administer-cluster/cpu-management-policies/) і ввімкнено функціональні можливості [`InPlacePodVerticalScalingExclusiveCPUs`](/docs/reference/command-line-tools-reference/feature-gates/#InPlacePodVerticalScalingExclusiveCPUs) та [`PodLevelResourceManagers`](/docs/reference/command-line-tools-reference/feature-gates/#PodLevelResourceManagers), kubelet відхиляє як нездійсненну будь-яку зміну кількості ексклюзивних CPU Guaranteed Podʼа з ресурсами на рівні Podʼа. Це стосується запиту CPU на рівні Podʼа та запиту CPU кожного контейнера, коли попереднє або нове значення є цілим числом CPU. Наприклад, зміни з 2 до 3 CPU, з 800m до 2 або з 2 до 1500m нездійсненні. Зміни дробового значення на дробове, наприклад з 200m на 300m, під це обмеження не підпадають. Додавання або вилучення контейнера, який використовує ексклюзивні CPU, також нездійсненне, навіть якщо функціональну можливість `PodLevelResourceManagers` не ввімкнено. Докладніше див. [Зміна розміру ресурсів CPU Podʼів із ексклюзивними CPU](/docs/tasks/configure-pod-container/resize-exclusive-cpus/).

## Приклад: Зміна розміру ресурсів на рівні Podʼа {#example-resizing-pod-level-resources}

Спочатку створіть Pod із `pause`, налаштованим для зміни розміру CPU на місці (`NotRequired`), і `nginx-server`, налаштованим на перезапуск при зміні розміру CPU (`RestartContainer`), без явних обмежень на рівні контейнера.

{{% code_sample file="pods/resource/pod-level-resize.yaml" %}}

Створіть Pod:

```shell
kubectl create -f pod-level-resize.yaml
```

Цей Pod запускається в класі Guaranteed QoS, оскільки запити на рівні Podʼа дорівнюють обмеженням. Перевірте його початковий стан:

```shell
# Зачекайте, поки Pod запуститься.
kubectl get pod pod-level-resize-demo --output=yaml
```

Спостерігайте за `spec.resources`, `status.resources` і `status.allocatedResources` (200m CPU, 200Mi памʼяті). Зверніть увагу, що `status.containerStatuses[0].restartCount` для `pause` і `status.containerStatuses[1].restartCount` для `nginx-server` дорівнюють `0`.

Тепер збільште запит і ліміт CPU на рівні Podʼа до `300m`. Використовуйте `kubectl patch` з аргументом командного рядка `--subresource resize`.

```shell
kubectl patch pod pod-level-resize-demo --subresource resize --patch \
  '{"spec":{"resources":{"requests":{"cpu":"300m"}, "limits":{"cpu":"300m"}}}}'

# Альтернативні методи:
# kubectl edit pod pod-level-resize-demo --subresource resize
# kubectl apply -f <updated-manifest> --subresource resize --server-side
```

{{< note >}}
Для використання аргументу командного рядка `--subresource resize` необхідна версія клієнта `kubectl` v1.32.0 або новіша. Старіші версії видаватимуть помилку `invalid subresource`.
{{< /note >}}

Після застосування патча перевірте стан Podʼа ще раз:

```shell
kubectl get pod pod-level-resize-demo --output=yaml
```

Ви повинні побачити:

* `spec.resources.requests` та `spec.resources.limits` тепер показують `cpu: 300m`.
* Після завершення зміни розміру поля `status.resources` і `status.allocatedResources` відображають `cpu: 300m`.
* `status.containerStatuses[0].restartCount` контейнера `pause` залишиться `0`, оскільки для його CPU політика `resizePolicy` має значення `NotRequired`.
* `status.containerStatuses[1].restartCount` контейнера `nginx-server` збільшиться до `1`, що вказує на перезапуск контейнера для застосування зміни CPU. Оскільки контейнер `nginx-server` не мав явного ліміту CPU на рівні контейнера, він успадкував ліміт CPU Podʼа як ефективний ліміт. Зміна `spec.resources.limits.cpu` з `200m` на `300m` змінює цей ефективний ліміт, тому kubelet застосовує політику `RestartContainer` для зміни CPU контейнера `nginx-server` і перезапускає контейнер.

## Очищення {#clean-up}

Видаліть Pod:

```shell
kubectl delete pod pod-level-resize-demo
```

## {{% heading "whatsnext" %}} {#what-s-next}

### Для розробників застосунків {#for-application-developers}

* [Призначення ресурсів памʼяті контейнерам і Podʼам](/docs/tasks/configure-pod-container/assign-memory-resource/)

* [Призначення ресурсів CPU контейнерам і Podʼам](/docs/tasks/configure-pod-container/assign-cpu-resource/)

* [Призначення ресурсів CPU і памʼяті на рівні Podʼа](/docs/tasks/configure-pod-container/assign-pod-level-resources/)

* [Зміна розміру ресурсів CPU та памʼяті, призначених контейнерам](/docs/tasks/configure-pod-container/resize-container-resources/)

### Для адміністраторів кластерів {#for-cluster-administrators}

* [Налаштування стандартних запитів та обмежень памʼяті для простору імен](/docs/tasks/administer-cluster/manage-resources/memory-default-namespace/)

* [Налаштування стандартних запитів і обмежень CPU для простору імен](/docs/tasks/administer-cluster/manage-resources/cpu-default-namespace/)

* [Налаштування мінімальних і максимальних обмежень памʼяті для простору імен](/docs/tasks/administer-cluster/manage-resources/memory-constraint-namespace/)

* [Налаштування мінімальних і максимальних обмежень CPU для простору імен](/docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace/)

* [Налаштування квот памʼяті та CPU для простору імен](/docs/tasks/administer-cluster/manage-resources/quota-memory-cpu-namespace/)
