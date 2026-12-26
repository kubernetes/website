---
title: Динамічне додавання та видалення ефемерних томів
content_type: task
weight: 217
min-kubernetes-server-version: 1.38
---

<!-- overview -->

{{< feature-state feature_gate_name="DynamicNodeLocalEphemeralVolumes" >}}

На цій сторінці показано, як динамічно додавати й видаляти локальні для вузла [ефемерні томи](/docs/concepts/storage/ephemeral-volumes/) (`emptyDir`, `configMap`, `secret`, `projected` і OCI `image`) у запущеному Podʼі без його повторного створення.

Традиційно `.spec.volumes` не можна змінювати після створення Podʼа. Динамічне додавання й видалення локальних для вузла ефемерних томів дає змогу довготривалим робочим Podʼам, попередньо запущеним ізольованим середовищам і процесам налагодження надавати нові конфігурації, облікові дані або робочі простори для тимчасових файлів новим контейнерам без повторного планування Podʼа, налаштування мережі чи ініціалізації ізольованого середовища.

**Основні поняття:**

* **Субресурс Podʼа `/dynamic`:** Звичайні оновлення точки доступу `/pods` залишають `.spec.volumes` незмінним. Для динамічного додавання й видалення томів потрібно використовувати субресурс `dynamic` Podʼа (`pods/dynamic`).
* **Монтування в нові контейнери:** `volumeMounts` наявних контейнерів не можна змінювати. Динамічно додані томи можна монтувати в нових контейнерах застосунку (доданих через `pods/dynamic`, якщо також увімкнено функціональну можливість `DynamicContainers`) або новостворених [ефемерних контейнерах](/docs/concepts/workloads/pods/ephemeral-containers/). Том можна видалити з `.spec.volumes`, коли жоден контейнер його більше не монтує.
* **Стан тому на вузлі (`status.volumeStatuses`):** kubelet повідомляє про життєвий цикл підтримуваних ефемерних томів на рівні вузла, змонтованих контейнером або відстежуваних на вузлі, у `status.volumeStatuses[*].hostPhase` (`Pending`, `HostMounted` або `Unmounting`).
* **Стан монтування контейнера (`status.containerStatuses[*].volumeMounts`):** Відображає монтування томів, активні наразі в кожному запущеному контейнері (а для ефемерних контейнерів — `status.ephemeralContainerStatuses[*].volumeMounts`).

## {{% heading "prerequisites" %}} {#before-you-begin}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

* Функціональну можливість [`DynamicNodeLocalEphemeralVolumes`](/docs/reference/command-line-tools-reference/feature-gates/#DynamicNodeLocalEphemeralVolumes) потрібно ввімкнути на `kube-apiserver` **і** `kubelet`.
* Щоб динамічно додавати й видаляти контейнери застосунку, які монтують ці томи (як показано в інструкції нижче), потрібно також увімкнути функціональну можливість [`DynamicContainers`](/docs/reference/command-line-tools-reference/feature-gates/#DynamicContainers) на `kube-apiserver` **і** `kubelet`. Якщо `DynamicContainers` не ввімкнено, динамічно додані томи все одно можна монтувати в новостворених [ефемерних контейнерах](/docs/concepts/workloads/pods/ephemeral-containers/).
* Функціональну можливість [`NodeDeclaredFeatures`](/docs/reference/command-line-tools-reference/feature-gates/#NodeDeclaredFeatures) потрібно ввімкнути (за замовчуванням її ввімкнено). Вузли з увімкненою `DynamicNodeLocalEphemeralVolumes` оголошують `DynamicNodeLocalEphemeralVolumes` у `.status.declaredFeatures`, а оновлення Podʼів на вузлах, які не оголосили цю можливість, відхиляються.
* Ви маєте мати дозволи RBAC на `update` або `patch` субресурсу `pods/dynamic`. Стандартні ролі для користувачів (`admin`, `edit`, `view`) **не** надають дозволу на запис до `pods/dynamic`.
* Версія клієнта `kubectl` має бути v1.32 або новішою, щоб використовувати `--subresource=dynamic`.

<!-- steps -->

## Як працюють динамічне виділення та застосування томів {#how-it-works}

Оновлення, надіслані через `pods/dynamic`, проходять такі етапи, які відокремлюють підготовку томів на рівні вузла від запуску й зупинки контейнерів:

1. **Перевірка та підготовка на вузлі:** Після перевірки оновлення `kube-apiserver` (включно з перевірками допуску, як-от `PodSecurity`, `ServiceAccount` і `AlwaysPullImages` для томів OCI `image`) та надання авторизатором Node вузлу, якому призначено Pod, доступу на читання до будь-яких нових обʼєктів `Secret` або `ConfigMap`, kubelet додає оновлену специфікацію Podʼа до свого локального виділеного стану. Менеджер томів kubelet асинхронно готує та монтує нові томи у файловій системі вузла у фоновому режимі. Томи, додані до `.spec.volumes`, які не монтуються жодним контейнером, на вузлі не монтуються.
2. **Запуск у межах контейнера:** Поки новий том готується на вузлі (`hostPhase: Pending`), kubelet відкладає запуск *лише* нових контейнерів (або ефемерних контейнерів), які монтують цей том; наявні контейнери Podʼа продовжують працювати без переривання та перезапуску. Щойно потрібні томи на вузлі переходять у стан `hostPhase: HostMounted`, kubelet запускає новий контейнер із його bind-монтуваннями та повідомляє про них у `status.containerStatuses[*].volumeMounts` (або `status.ephemeralContainerStatuses[*].volumeMounts`). Для томів OCI `image` образ завантажується під час запуску контейнера, а том переходить у стан `HostMounted`, коли його завантажено й змонтовано.
3. **Безпечне відмонтування та очищення під час видалення:** Коли оновлення `/dynamic` видаляє том зі `.spec.volumes` (разом із динамічно доданими контейнерами, які його монтували), kubelet задає `hostPhase: Unmounting` і спершу зупиняє видалені контейнери, щоб вони звільнили посилання на простір імен монтувань і очистили свої `status.containerStatuses[*].volumeMounts`. Лише після того, як жоден запущений контейнер не використовує том, kubelet відмонтовує його та очищує каталоги на вузлі (зокрема монтування `subPath`), після чого запис вилучається з `status.volumeStatuses`.

### Відстеження стану через `status.volumeStatuses` {#volume-statuses}

Кожен запис у `status.volumeStatuses` відстежує підтримуваний динамічний ефемерний том за `name` і повідомляє його `hostPhase`. Томи зі `.spec.volumes`, які не монтуються жодним контейнером і наразі не змонтовані чи не відстежуються на вузлі, не відображаються в `status.volumeStatuses`:

* `Pending`: На том посилається контейнер у `.spec.volumes`; він очікує на виділення kubelet або підготовку монтування на вузлі (чи завантаження образу для томів OCI `image`).
* `HostMounted`: kubelet допустив том і змонтував його на вузлі. (Перевірте `status.containerStatuses[*].volumeMounts` або `status.ephemeralContainerStatuses[*].volumeMounts`, щоб упевнитися, що том активний у контейнері.)
* `Unmounting`: kubelet допустив видалення тому (або Pod перейшов у завершальний стан), і триває завершення контейнерів та очищення каталогів на вузлі. Після завершення очищення на вузлі запис тому вилучається з `status.volumeStatuses`.

## Динамічне додавання та видалення томів у запущеному Podʼі {#walkthrough}

{{< note >}}
У цій інструкції використовуються `DynamicNodeLocalEphemeralVolumes` і `DynamicContainers`, щоб монтувати щойно додані томи в динамічно додані контейнери застосунку, а згодом видалити контейнер і том разом.
{{< /note >}}

### Створення ConfigMap і запущеного Podʼа {#create-a-configmap-and-a-running-pod}

1. Створіть `ConfigMap` із даними конфігурації для динамічного монтування:

   ```shell
   kubectl create configmap task-cm --from-literal=mode=batch-run
   ```

1. Створіть запущений Pod із початковим контейнером `base`:

   ```shell
   cat <<'EOF' | kubectl apply -f -
   apiVersion: v1
   kind: Pod
   metadata:
     name: dynamic-vol-demo
   spec:
     containers:
     - name: base
       image: registry.k8s.io/busybox:1.36
       command: ["sh", "-c", "sleep 3600"]
   EOF
   ```

1. Дочекайтеся, поки Pod буде готовий:

   ```shell
   kubectl wait --for=condition=Ready pod/dynamic-vol-demo --timeout=60s
   ```

### Динамічне додавання томів та контейнерів {#dynamically-add-volumes-and-containers}

1. Застосуйте до Podʼа виправлення через `--subresource=dynamic`, щоб додати тимчасовий том `emptyDir` для робочих файлів (`scratch`) і том `ConfigMap` `task-cm` (`task-config`), а також два динамічні контейнери: `keeper` (монтує `scratch`) і `worker` (монтує `scratch` і `task-config`):

   ```shell
   kubectl patch pod dynamic-vol-demo --subresource=dynamic --patch '
   {
     "spec": {
       "volumes": [
         {"name": "scratch", "emptyDir": {}},
         {"name": "task-config", "configMap": {"name": "task-cm"}}
       ],
       "containers": [
         {
           "name": "keeper",
           "image": "registry.k8s.io/busybox:1.36",
           "command": ["sh", "-c", "sleep 3600"],
           "volumeMounts": [
             {"name": "scratch", "mountPath": "/mnt/scratch"}
           ]
         },
         {
           "name": "worker",
           "image": "registry.k8s.io/busybox:1.36",
           "command": ["sh", "-c", "sleep 3600"],
           "volumeMounts": [
             {"name": "scratch", "mountPath": "/mnt/scratch"},
             {"name": "task-config", "mountPath": "/etc/task-config", "readOnly": true}
           ]
         }
       ]
     }
   }'
   ```

   {{< note >}}
   Ви також можете інтерактивно змінити або замінити специфікацію Podʼа через субресурс `dynamic` за допомогою `kubectl edit pod dynamic-vol-demo --subresource=dynamic`.
   {{< /note >}}

1. Перевірте `status.volumeStatuses` і `status.containerStatuses`, щоб упевнитися, що обидва томи перейшли у стан `HostMounted`, `base` залишився без змін, а `keeper` і `worker` запустилися зі своїми монтуваннями:

   ```shell
   kubectl get pod dynamic-vol-demo -o yaml
   ```

   У виводі `status.volumeStatuses` для `scratch` і `task-config` показує `hostPhase: HostMounted`, `base` продовжує працювати з `restartCount: 0`, а `keeper` і `worker` працюють із відповідними монтуваннями, зазначеними в `status.containerStatuses[*].volumeMounts`.

1. Перевірте доступ до змонтованого `ConfigMap` у `worker` і запишіть файл у спільний том `emptyDir`:

   ```shell
   kubectl exec dynamic-vol-demo -c worker -- cat /etc/task-config/mode
   kubectl exec dynamic-vol-demo -c worker -- sh -c 'echo -n persisted > /mnt/scratch/state.txt'
   ```

### Динамічне розмонтування та видалення тому {#dynamically-unmount-and-delete-volumes}

1. Видаліть том `task-config` і контейнер `worker` разом одним стратегічним патчем злиття `--subresource=dynamic`, залишивши `base`, `keeper` і том `scratch`:

   ```shell
   kubectl patch pod dynamic-vol-demo --subresource=dynamic --patch '
   {
     "spec": {
       "volumes": [
         {"name": "task-config", "$patch": "delete"}
       ],
       "containers": [
         {"name": "worker", "$patch": "delete"}
       ]
     }
   }'
   ```

1. Переконайтеся, що `worker` завершує роботу, а його `status.containerStatuses[*].volumeMounts` очищено, `task-config` переходить через стан `Unmounting` і вилучається з `status.volumeStatuses`, а дані в збереженому томі `scratch` типу `emptyDir` і далі доступні з `keeper`:

   ```shell
   kubectl exec dynamic-vol-demo -c keeper -- cat /mnt/scratch/state.txt
   kubectl get pod dynamic-vol-demo -o jsonpath='{.status.volumeStatuses}'
   ```

### Очищення {#clean-up}

Видаліть Pod і ConfigMap, створені під час виконання вправи:

```shell
kubectl delete pod dynamic-vol-demo
kubectl delete configmap task-cm
```

## Правила перевірки та обмеження {#limitations}

Для Kubernetes {{< skew currentVersion >}} динамічні локальні для вузла ефемерні томи мають такі обмеження:

* **Підтримувані типи томів:** Динамічно додавати або видаляти можна лише томи `emptyDir` (на диску та з `medium: Memory`), `configMap`, `secret`, `projected` і OCI `image`. Запити на динамічне додавання або видалення `persistentVolumeClaim`, `csi`, `hostPath`, окремого `downwardAPI` чи хмарних томів відхиляються. Динамічно доданий том `projected` приймає будь-яке проєктоване джерело, зокрема `downwardAPI`, `serviceAccountToken`, `configMap`, `secret`, `clusterTrustBundle` і `podCertificate`. Щоб використовувати дані Downward API у динамічно доданому томі, використовуйте том `projected` із джерелом `downwardAPI`.
* **Наявні контейнери й томи залишаються незмінними:** `volumeMounts` наявних контейнерів (`containers`, `initContainers` і `ephemeralContainers`) не можна додавати, видаляти або змінювати. Динамічне монтування в уже запущений контейнер не підтримується. Наявні визначення томів у `.spec.volumes` також залишаються незмінними, за винятком оновлення `sizeLimit` для томів `emptyDir` у памʼяті, якщо ввімкнено `InPlacePodVerticalScalingMemoryBackedVolumes`. Зміна порядку `.spec.volumes` вважається динамічним оновленням томів і підпадає під ті самі перевірки життєвого циклу й функціональних можливостей.
* **Стан життєвого циклу Podʼа:** Динамічні оновлення томів дозволено лише тоді, коли Pod перебуває у фазі `Running`, а всі контейнери ініціалізації завершили роботу (стан `Initialized` має значення `True`). Оновлення відхиляються, щойно Pod починає завершуватися (встановлено `metadata.deletionTimestamp`).
* **Заборона невідʼєднаних монтувань і початкове відображення стану:** Не можна видалити том зі `.spec.volumes`, доки його монтує будь-який контейнер Podʼа; у тому самому оновленні `/dynamic` видаліть усі динамічно додані контейнери, які посилаються на цей том. Оскільки ефемерні контейнери не можна видаляти зі `.spec.ephemeralContainers`, том, змонтований ефемерним контейнером, видалити не можна. Змонтований том також не можна видалити, доки він не зʼявиться в `status.volumeStatuses` або його монтування не зʼявиться у `volumeMounts` контейнера, який не завершив роботу (`status.containerStatuses`, `status.initContainerStatuses` або `status.ephemeralContainerStatuses`).
* **Повторне використання імені тому:** Після видалення тому не можна повторно додати новий том із таким самим `name`, доки не завершаться контейнери й очищення на вузлі та імʼя тому більше не буде в `status.volumeStatuses` або в `volumeMounts` жодного контейнера, який не завершив роботу (`status.containerStatuses`, `status.initContainerStatuses` або `status.ephemeralContainerStatuses`).
* **Обмеження допуску:** Динамічно додані томи підлягають перевіркам допуску, зокрема оцінюванню `PodSecurity` відповідно до стандарту безпеки Podʼів простору імен, примусовому застосуванню `AlwaysPullImages` (`pullPolicy: Always`) до нових томів OCI `image` та обмеженням `ServiceAccount` (томи із зарезервованим префіксом `kube-api-access-` не можна динамічно додавати або видаляти, а нові обʼєкти `Secret`, на які посилаються, мають відповідати політиці монтування секретів `ServiceAccount`).
* **Платформи й типи Podʼів:** Статичні (дзеркальні) Podʼи та Podʼи Windows не підтримують динамічні оновлення томів.

## {{% heading "whatsnext" %}} {#what-s-next}

* Дізнайтеся більше про [ефемерні томи](/docs/concepts/storage/ephemeral-volumes/) та [томи](/docs/concepts/storage/volumes/).
* Дізнайтеся більше про [проєктовані томи](/docs/concepts/storage/projected-volumes/) і [томи образів](/docs/tasks/configure-pod-container/image-volumes/).
* Дізнайтеся, як [змінювати розмір томів `emptyDir` у памʼяті безпосередньо](/docs/tasks/configure-pod-container/resize-container-resources/#resizing-memory-backed-emptydir-volumes).
