---
title: Налаштування контексту безпеки для Podʼа або контейнера
content_type: task
weight: 110
---

<!-- overview -->

Контекст безпеки визначає параметри привілеїв та контролю доступу для Podʼа або контейнера. Налаштування контексту безпеки включають, але не обмежуються:

* Дискреційний контроль доступу: Дозвіл на доступ до обʼєкта, такого як файл, базується на [ідентифікаторі користувача (UID) та ідентифікаторі групи (GID)](https://wiki.archlinux.org/index.php/users_and_groups).

* [Security Enhanced Linux (SELinux)](https://en.wikipedia.org/wiki/Security-Enhanced_Linux): обʼєктам призначаються мітки безпеки.

* Виконання з привілеями або без них.

* [Linux Capabilities](https://linux-audit.com/linux-capabilities-hardening-linux-binaries-by-removing-setuid/): Надає процесу деякі привілеї, але не всі привілеї користувача root.

* [AppArmor](/docs/tutorials/security/apparmor/): Використовуйте профілі програм для обмеження можливостей окремих програм.

* [Seccomp](/docs/tutorials/security/seccomp/): Фільтрує системні виклики процесу.

* `allowPrivilegeEscalation`: Контролює, чи може процес отримувати більше привілеїв, ніж його батьківський процес, наприклад, шляхом виконання [setuid-бінарного файлу](https://en.wikipedia.org/wiki/Setuid). Ця логічна величина безпосередньо контролює, чи встановлюється прапорець [`no_new_privs`](https://www.kernel.org/doc/Documentation/prctl/no_new_privs.txt) для процесу контейнера, зауважте, що значення інвертоване: якщо `allowPrivilegeEscalation` дорівнює true, то `no_new_privs` буде встановлено на false.

  Якщо `allowPrivilegeEscalation` не визначено в полі `securityContext` специфікації контейнера, стандартно воно дорівнює true.

  `allowPrivilegeEscalation: false` є несумісним, і тому не може бути встановлено в поєднанні з контейнером, який:

  - запущений з привілеями, або
  - має можливість `CAP_SYS_ADMIN`

* `readOnlyRootFilesystem`: Підключає кореневу файлову систему контейнера тільки для читання.

* `cgroupOptions`: Визначає, чи може контейнер створювати cgroup і керувати ними у власному піддереві cgroup.

Наведені вище пункти не є повним набором налаштувань контексту безпеки — повний перелік дивіться в [SecurityContext](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#securitycontext-v1-core).

## {{% heading "prerequisites" %}} {#before-you-begin}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

<!-- steps -->

## Встановлення контексту безпеки для Podʼа {#set-the-security-context-for-a-pod}

Щоб вказати параметри безпеки для Podʼа, включіть поле `securityContext` у специфікацію Podʼа. Поле `securityContext` є обʼєктом [PodSecurityContext](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#podsecuritycontext-v1-core). Параметри безпеки, які ви вказуєте для Podʼа, застосовуються до всіх контейнерів у Podʼі. Ось файл конфігурації для Podʼа з `securityContext` та томом `emptyDir`:

{{% code_sample file="pods/security/security-context.yaml" %}}

У файлі конфігурації поле `runAsUser` вказує, що для будь-яких контейнерів в Podʼі, всі процеси виконуються з ідентифікатором користувача 1000. Поле `runAsGroup` вказує основний ідентифікатор групи 3000 для усіх процесів у контейнерах Pod. Якщо це поле відсутнє, основний ідентифікатор групи контейнерів буде root(0). Будь-які створені файли також належатимуть користувачу 1000 та групі 3000, якщо вказано `runAsGroup`. Оскільки вказано поле `fsGroup`, всі процеси контейнера також належать до додаткової групи ідентифікатора 2000. Власником тому `/data/demo` та всіх створених файлів у цьому томі буде груповий ідентифікатор 2000. Додатково, коли вказане поле `supplementalGroups`, всі процеси контейнера також є частиною вказаних груп. Якщо це поле пропущене, це означає, що воно порожнє.

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/security-context.yaml
```

Перевірте, що контейнер Pod запущений:

```shell
kubectl get pod security-context-demo
```

Отримайте оболонку до запущеного контейнера:

```shell
kubectl exec -it security-context-demo -- sh
```

У вашій оболонці перелічіть запущені процеси:

```shell
ps
```

Вивід показує, що процеси виконуються від імені користувача 1000, що є значенням `runAsUser`:

```none
PID   USER     TIME  COMMAND
    1 1000      0:00 sleep 1h
    6 1000      0:00 sh
...
```

У вашій оболонці перейдіть до `/data`, та виведіть список тек:

```shell
cd /data
ls -l
```

Вивід показує, що тека `/data/demo` має ідентифікатор групи 2000, що є значенням `fsGroup`.

```none
drwxrwsrwx 2 root 2000 4096 Jun  6 20:08 demo
```

У вашій оболонці перейдіть до `/data/demo`, та створіть файл:

```shell
cd demo
echo hello > testfile
```

Виведіть список файлів у теці `/data/demo`:

```shell
ls -l
```

Вивід показує, що `testfile` має ідентифікатор групи 2000, що є значенням `fsGroup`.

```none
-rw-r--r-- 1 1000 2000 6 Jun  6 20:08 testfile
```

Виконайте таку команду:

```shell
id
```

Результат буде схожий на цей:

```none
uid=1000 gid=3000 groups=2000,3000,4000
```

З результату видно, що `gid` дорівнює 3000, що є таким самим, як поле `runAsGroup`. Якби поле `runAsGroup` було пропущено, `gid` залишився б 0 (root), і процес зміг би взаємодіяти з файлами, які належать групі root(0) та групам, які мають необхідні права групи для групи root (0). Ви також можете побачити, що `groups` містить ідентифікатори груп, які вказані в `fsGroup` і `supplementalGroups`, поряд з `gid`.

Вийдіть з оболонки:

```shell
exit
```

### Неявне членство в групах, визначене в `/etc/group` в образі контейнера {#implicit-group-memberships-defined-in-etc-group-in-the-container-image}

Стандартно Kubernetes обʼєднує інформацію про групи з Podʼа з інформацією, визначеною в `/etc/group` в контейнерному образі.

{{% code_sample file="pods/security/security-context-5.yaml" %}}

Цей контекст безпеки Podʼа містить `runAsUser`, `runAsGroup` та `supplementalGroups`. Проте ви можете побачити, що фактичні додаткові групи, що прикріплені до процесу контейнера, включатимуть ідентифікатори груп, які походять з `/etc/group` всередині контейнерного образу.

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/security-context-5.yaml
```

Перевірте, чи контейнер Pod запущений:

```shell
kubectl get pod security-context-demo
```

Отримайте оболонку для запущеного контейнера:

```shell
kubectl exec -it security-context-demo -- sh
```

Перевірте ідентичність процесу:

```shell
id
```

Вивід буде схожий на:

```none
uid=1000 gid=3000 groups=3000,4000,50000
```

Ви можете побачити, що `groups` включає ідентифікатор групи `50000`. Це тому, що користувач (`uid=1000`), який визначений в образі, належить до групи (`gid=50000`), яка визначена в `/etc/group` всередині контейнерного образу.

Перевірте `/etc/group` в контейнерному образі:

```shell
cat /etc/group
```

Ви побачите, що `uid 1000` належить до групи `50000`.

```none
...
user-defined-in-image:x:1000:
group-defined-in-image:x:50000:user-defined-in-image
```

Вийдіть з оболонки:

```shell
exit
```

{{< note >}}
_Неявно обʼєднані_ додаткові групи можуть викликати проблеми з безпекою, особливо під час доступу до томів (див. [kubernetes/kubernetes#112879](https://issue.k8s.io/112879) для деталей). Щоб уникнути цього, перегляньте розділ нижче.
{{< /note >}}

## Детальне налаштування SupplementalGroups для Podʼа {#supplementalgroupspolicy}

{{< feature-state feature_gate_name="SupplementalGroupsPolicy" >}}

Цю можливість можна увімкнути, встановивши функціональну можливість [`SupplementalGroupsPolicy`](/docs/reference/command-line-tools-reference/feature-gates/#SupplementalGroupsPolicy) для kubelet і kube-apiserver, а також налаштувавши поле `.spec.securityContext.supplementalGroupsPolicy` для Podʼа.

Поле `supplementalGroupsPolicy` визначає політику для розрахунку додаткових груп для процесів контейнера в Podʼі. Для цього поля є два дійсних
значення:

* `Merge`: Членство в групах, визначене в `/etc/group` для основного користувача контейнера, буде обʼєднано. Це є стандартною політикою, якщо не зазначено інше.

* `Strict`: Тільки ідентифікатори груп у полях `fsGroup`, `supplementalGroups` або `runAsGroup` прикріплюються як додаткові групи для процесів контейнера. Це означає, що жодне членство в групах з `/etc/group` для основного користувача контейнера не буде обʼєднано.

Коли цю можливість увімкнено, вона також показує ідентичність процесу, приєднану до першого процесу контейнера, у полі `.status.containerStatuses[].user.linux`. Це корисно для виявлення того, чи приєднано неявні ідентифікатори груп.

{{% code_sample file="pods/security/security-context-6.yaml" %}}

Цей маніфест Podʼа визначає `supplementalGroupsPolicy=Strict`. Ви можете побачити, що жодне членство в групах, визначене в `/etc/group`, не обʼєднується в додаткові групи для процесів контейнера.

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/security-context-6.yaml
```

Перевірте, що контейнер Podʼа працює:

```shell
kubectl get pod security-context-demo
```

Перевірте ідентичність процесу:

```shell
kubectl exec -it security-context-demo -- id
```

Вивід буде подібним до цього:

```none
uid=1000 gid=3000 groups=3000,4000
```

Перегляньте статус Podʼа:

```shell
kubectl get pod security-context-demo -o yaml
```

Ви можете побачити, що поле `status.containerStatuses[].user.linux` надає ідентичність процесу, прикріплену до першого процесу контейнера.

```none
...
status:
  containerStatuses:
  - name: sec-ctx-demo
    user:
      linux:
        gid: 3000
        supplementalGroups:
        - 3000
        - 4000
        uid: 1000
...
```

{{< note >}}
Зверніть увагу, що значення в полі `status.containerStatuses[].user.linux` є _першою прикріпленою_ ідентичністю процесу до першого процесу контейнера в контейнері. Якщо контейнер має достатні привілеї для здійснення системних викликів, повʼязаних з ідентичністю процесу (наприклад, [`setuid(2)`](https://man7.org/linux/man-pages/man2/setuid.2.html), [`setgid(2)`](https://man7.org/linux/man-pages/man2/setgid.2.html) або [`setgroups(2)`](https://man7.org/linux/man-pages/man2/setgroups.2.html) та ін.), процес контейнера може змінити свою ідентичність. Отже, _реальна_ ідентичність процесу буде динамічною.
{{< /note >}}

### Реалізації {#implementations-supplementalgroupspolicy}

{{% thirdparty-content %}}

Відомо, що такі середовища виконання контейнерів підтримують детальне керування SupplementalGroups.

На рівні CRI:

- [containerd](https://containerd.io/), починаючи з v2.0
- [CRI-O](https://cri-o.io/), починаючи з v1.31

Чи підтримується ця можливість, можна побачити в статусі вузла.

```yaml
apiVersion: v1
kind: Node
...
status:
  features:
    supplementalGroupsPolicy: true
```

{{< note >}}
У цьому альфа-випуску (з v1.31 до v1.32), коли Pod з `SupplementalGroupsPolicy=Strict` призначається на вузол, який НЕ підтримує цю можливість (тобто `.status.features.supplementalGroupsPolicy=false`), політика додаткових груп Podʼа _непомітно_ повертається до політики `Merge`.

Однак, починаючи з бета-випуску (v1.33), для суворішого забезпечення політики __kubelet відхилятиме створення таких Podʼів, оскільки вузол не може забезпечити вказану політику__. Коли ваш Pod буде відхилено, ви побачите події з попередженням `reason=SupplementalGroupsPolicyNotSupported`, як показано нижче:

```yaml
apiVersion: v1
kind: Event
...
type: Warning
reason: SupplementalGroupsPolicyNotSupported
message: "SupplementalGroupsPolicy=Strict is not supported in this node"
involvedObject:
  apiVersion: v1
  kind: Pod
  ...
```

{{< /note >}}

## Налаштування політики зміни дозволів та прав власності тому для Podʼа {#configure-volume-permission-and-ownership-change-policy-for-pods}

{{< feature-state for_k8s_version="v1.23" state="stable" >}}

Стандартно Kubernetes рекурсивно змінює права власності та дозволи для вмісту кожного тому відповідно до `fsGroup`, вказаного в `securityContext` Podʼа, під час монтування цього тому. Для великих томів перевірка та зміна власності й дозволів може займати багато часу й сповільнювати запуск Podʼів. Поле `fsGroupChangePolicy` у `securityContext` дає змогу керувати тим, як Kubernetes перевіряє власність і дозволи тому та керує ними.

**fsGroupChangePolicy** — `fsGroupChangePolicy` визначає поведінку зміни власності та дозволів тому перед тим, як він буде використаний у Podʼі. Це поле застосовується лише до типів томів, які підтримують контроль власності та дозволів за допомогою `fsGroup`. Це поле має два можливі значення:

* _OnRootMismatch_: Змінювати дозволи та права власності тільки у випадку, якщо дозволи та права кореневої теки не відповідають очікуваним дозволам тому. Це може допомогти скоротити час зміни власності та дозволів тому.
* _Always_: Завжди змінювати дозволи та права власності тому під час підключення.

Наприклад:

```yaml
securityContext:
  runAsUser: 1000
  runAsGroup: 3000
  fsGroup: 2000
  fsGroupChangePolicy: "OnRootMismatch"
```

{{< note >}}
Це поле не впливає на типи ефемерних томів, таких як [`secret`](/docs/concepts/storage/volumes/#secret), [`configMap`](/docs/concepts/storage/volumes/#configmap), та [`emptyDir`](/docs/concepts/storage/volumes/#emptydir).
{{< /note >}}

## Делегування зміни прав власності та дозволів тому до драйвера CSI {#delegating-volume-permission-and-ownership-change-to-csi-driver}

{{< feature-state for_k8s_version="v1.26" state="stable" >}}

Якщо ви розгортаєте драйвер [Container Storage Interface (CSI)](https://github.com/container-storage-interface/spec/blob/master/spec.md), який підтримує `VOLUME_MOUNT_GROUP` `NodeServiceCapability`, встановлення власності та дозволів файлів на основі `fsGroup`, вказаного в `securityContext`, виконуватиме драйвер CSI, а не Kubernetes. У цьому випадку, оскільки Kubernetes не змінює власність і дозволи, `fsGroupChangePolicy` не діє, і, як визначено в CSI, драйвер має змонтувати том із наданим `fsGroup`, у результаті чого том буде доступний для читання й запису для `fsGroup`.

## Встановлення контексту безпеки для контейнера {#set-the-security-context-for-a-container}

Для вказання параметрів безпеки для контейнера, включіть поле `securityContext` в маніфест контейнера. Поле `securityContext` є обʼєктом [SecurityContext](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#securitycontext-v1-core). Параметри безпеки, які ви вказуєте для контейнера, застосовуються тільки до окремого контейнера, і вони перевизначають налаштування, зроблені на рівні Podʼа, коли є перетин. Налаштування контейнера не впливають на томи Podʼів.

Ось файл конфігурації для Podʼа з одним контейнером. Як Pod, так і контейнер мають поле `securityContext`:

{{% code_sample file="pods/security/security-context-2.yaml" %}}

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/security-context-2.yaml
```

Перевірте, що контейнер Pod запущений:

```shell
kubectl get pod security-context-demo-2
```

Отримайте оболонку до запущеного контейнера:

```shell
kubectl exec -it security-context-demo-2 -- sh
```

У вашій оболонці перегляньте запущені процеси:

```shell
ps aux
```

Вивід показує, що процеси виконуються від імені користувача 2000. Це значення
`runAsUser`, вказане для контейнера. Воно перевизначає значення 1000, вказане для Podʼа.

```
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
2000         1  0.0  0.0   4336   764 ?        Ss   20:36   0:00 /bin/sh -c node server.js
2000         8  0.1  0.5 772124 22604 ?        Sl   20:36   0:00 node server.js
...
```

Вийдіть з оболонки:

```shell
exit
```

## Встановлення можливостей для контейнера {#set-capabilities-for-a-container}

За допомогою [можливостей Linux](https://man7.org/linux/man-pages/man7/capabilities.7.html), ви можете надати певні привілеї процесу, не надаючи всі привілеї користувачеві з правами root. Щоб додати або видалити можливості Linux для контейнера, включіть поле `capabilities` в розділ `securityContext` маніфесту контейнера.

Спочатку подивімося, що відбувається, коли ви не включаєте поле `capabilities`. Ось файл конфігурації, який не додає або не видаляє жодних можливостей контейнера:

{{% code_sample file="pods/security/security-context-3.yaml" %}}

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/security-context-3.yaml
```

Перевірте, що контейнер Pod запущений:

```shell
kubectl get pod security-context-demo-3
```

Отримайте оболонку до запущеного контейнера:

```shell
kubectl exec -it security-context-demo-3 -- sh
```

У вашій оболонці перегляньте запущені процеси:

```shell
ps aux
```

Вивід показує ідентифікатори процесів (PID) для контейнера:

```
USER  PID %CPU %MEM    VSZ   RSS TTY   STAT START   TIME COMMAND
root    1  0.0  0.0   4336   796 ?     Ss   18:17   0:00 /bin/sh -c node server.js
root    5  0.1  0.5 772124 22700 ?     Sl   18:17   0:00 node server.js
```

У вашій оболонці перегляньте статус для процесу 1:

```shell
cd /proc/1
cat status
```

Вивід показує bitmap можливостей для процесу:

```
...
CapPrm:	00000000a80425fb
CapEff:	00000000a80425fb
...
```

Запамʼятайте bitmap можливостей, а потім вийдіть з оболонки:

```shell
exit
```

Далі, запустіть контейнер, який є такий самий, як попередній контейнер, за винятком того, що він має додаткові можливості.

Ось файл конфігурації для Podʼа, який запускає один контейнер. Конфігурація додає можливості `CAP_NET_ADMIN` та `CAP_SYS_TIME`:

{{% code_sample file="pods/security/security-context-4.yaml" %}}

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/security-context-4.yaml
```

Отримайте оболонку до запущеного контейнера:

```shell
kubectl exec -it security-context-demo-4 -- sh
```

У вашій оболонці перегляньте можливості для процесу 1:

```shell
cd /proc/1
cat status
```

Вивід показує бітову карту можливостей для процесу:

```
...
CapPrm:	00000000aa0435fb
CapEff:	00000000aa0435fb
...
```

Порівняйте можливості двох контейнерів:

```
00000000a80425fb
00000000aa0435fb
```

У bitmap можливостей першого контейнера біти 12 і 25 не встановлені. У другому контейнері, біти 12 і 25 встановлені. Біт 12 — це `CAP_NET_ADMIN`, а біт 25 — це `CAP_SYS_TIME`. Дивіться [capability.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/capability.h) для визначень констант можливостей.

{{< note >}}
Константи можливостей Linux мають форму `CAP_XXX`. Але коли ви перелічуєте можливості у маніфесті вашого контейнера, вам необхідно пропустити частину `CAP_` константи. Наприклад, для додавання `CAP_SYS_TIME`, включіть `SYS_TIME` у ваш список можливостей.
{{< /note >}}

## Встановлення профілю Seccomp для контейнера {#set-the-seccomp-profile-for-a-container}

Щоб встановити профіль Seccomp для контейнера, додайте поле `seccompProfile` до розділу `securityContext` маніфесту вашого Podʼа або контейнера. Поле `seccompProfile` є обʼєктом [SeccompProfile](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#seccompprofile-v1-core), який складається з `type` та `localhostProfile`. Допустимі значення `type`: `RuntimeDefault`, `Unconfined` та `Localhost`. `localhostProfile` слід встановлювати лише якщо `type: Localhost`. Він вказує шлях до попередньо налаштованого профілю на вузлі відносно налаштованого в kubelet розташування профілів Seccomp (задається прапорцем `--root-dir`).

Ось приклад, який встановлює профіль Seccomp на стандартний профіль середовища виконання контейнерів вузла:

```yaml
...
securityContext:
  seccompProfile:
    type: RuntimeDefault
```

Ось приклад, який встановлює профіль Seccomp до попередньо налаштованого файлу за шляхом `<kubelet-root-dir>/seccomp/my-profiles/profile-allow.json`:

```yaml
...
securityContext:
  seccompProfile:
    type: Localhost
    localhostProfile: my-profiles/profile-allow.json
```

## Налаштування профілю AppArmor для контейнера {#set-the-apparmor-profile-for-a-container}

Щоб налаштувати профіль AppArmor для контейнера, включіть поле `appArmorProfile` в секцію `securityContext` вашого контейнера. Поле `appArmorProfile` є [обʼєктом AppArmorProfile](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#apparmorprofile-v1-core), що складається з `type` та `localhostProfile`. Допустимі значення `type`: `RuntimeDefault` (стандартно), `Unconfined` і `Localhost`. `localhostProfile` слід встановлювати тільки якщо `type` є `Localhost`. Це вказує на назву попередньо налаштованого профілю на вузлі. Профіль повинен бути завантажений на всіх вузлах, які підходять для Podʼа, оскільки ви не знаєте, де буде розгорнуто Pod. Підходи до налаштування власних профілів обговорюються в [Налаштування вузлів з профілями](/docs/tutorials/security/apparmor/#setting-up-nodes-with-profiles).

Примітка: Якщо `containers[*].securityContext.appArmorProfile.type` явно встановлено на `RuntimeDefault`, то Pod не буде допущено, якщо AppArmor не включено на вузлі. Однак, якщо `containers[*].securityContext.appArmorProfile.type` не зазначено, то стандартне значення (що також є `RuntimeDefault`) буде застосовано тільки якщо вузол має увімкнений AppArmor. Якщо вузол має вимкнений AppArmor, Pod буде допущено, але контейнер не буде обмежено профілем `RuntimeDefault`.

Ось приклад, який встановлює профіль AppArmor на стандартний профіль середовища виконання контейнерів вузла:

```yaml
...
containers:
- name: container-1
  securityContext:
    appArmorProfile:
      type: RuntimeDefault
```

Ось приклад, який встановлює профіль AppArmor на попередньо налаштований профіль
з назвою `k8s-apparmor-example-deny-write`:

```yaml
...
containers:
- name: container-1
  securityContext:
    appArmorProfile:
      type: Localhost
      localhostProfile: k8s-apparmor-example-deny-write
```

Для отримання додаткової інформації дивіться [Обмеження доступу контейнера до ресурсів з AppArmor](/docs/tutorials/security/apparmor/).

## Призначення міток SELinux контейнеру {#assign-selinux-labels-to-a-container}

Щоб призначити мітки SELinux контейнеру, включіть поле `seLinuxOptions` в розділ `securityContext` вашого маніфесту Podʼа або контейнера. Поле `seLinuxOptions` є обʼєктом [SELinuxOptions](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#selinuxoptions-v1-core). Ось приклад, який застосовує рівень SELinux:

```yaml
...
securityContext:
  seLinuxOptions:
    level: "s0:c123,c456"
```

{{< note >}}
Для призначення міток SELinux модуль безпеки SELinux повинен бути завантажений в операційну систему хосту. На робочих вузлах Windows та Linux без підтримки SELinux це поле та будь-які описані нижче функціональні можливості SELinux не мають жодного впливу.
{{< /note >}}

### Ефективне переозначення обʼєктів SELinux в томах {#efficient-selinux-volume-relabeling}

{{< feature-state feature_gate_name="SELinuxMountReadWriteOncePod" >}}

Стандартно Kubernetes одразу застосовує мітку SELinux до відповідних томів, використовуючи параметр монтування `-o context=<label>`.

Щоб скористатися цим прискоренням, мають бути виконані всі ці умови:

* Pod повинен використовувати PersistentVolumeClaim.
* Pod має `spec.securityContext.seLinuxChangePolicy` або nil (стандартно), або `MountOption`.
* Pod (або всі його контейнери, які використовують PersistentVolumeClaim) повинні мати встановлені параметри `seLinuxOptions`.
* Відповідний PersistentVolume повинен бути або:
  * Том, який використовує старі типи томів `iscsi`, `rbd` або `fc`.
  * Або том, який використовує драйвер {{< glossary_tooltip text="CSI" term_id="csi" >}}. Драйвер CSI має оголосити, що підтримує монтування з `-o context`, встановивши `spec.seLinuxMount: true` у своєму екземплярі CSIDriver.

Коли будь-яка з цих умов не задовольняється, переозначення SELinux відбувається іншим шляхом: контейнерне середовище рекурсивно змінює мітку SELinux для всіх inodes (файлів і тек) у томі. Якщо вказати явно, це стосується ефемерних томів Kubernetes, таких як `secret`, `configMap` та `projected`, а також усіх томів, екземпляр CSIDriver яких явно не оголошує монтування за допомогою `-o context`.

Коли використовується це прискорення, всі Podʼи, які одночасно використовують той самий відповідний том на одному вузлі, **повинні мати однакову мітку SELinux**. Pod з іншою міткою SELinux не запуститься та буде у стані `ContainerCreating`, доки всі Podʼи з іншими мітками SELinux, що використовують цей том, не будуть видалені.

{{< feature-state feature_gate_name="SELinuxChangePolicy" >}}
Podʼи, які хочуть відмовитися від переозначення за допомогою параметрів монтування, можуть встановити `spec.securityContext.seLinuxChangePolicy` у значення `Recursive`. Це потрібно, коли кілька Podʼів спільно використовують один том на одному вузлі, але працюють з різними мітками SELinux, що дозволяють одночасний доступ до тому. Наприклад, привілейований Pod працює з міткою `spc_t`, а непривілейований Pod — зі стандартною міткою `container_file_t`. Якщо `spec.securityContext.seLinuxChangePolicy` не задано (або задано стандартне значення `MountOption`), на вузлі може працювати лише один з таких Podʼів, а інший залишається в ContainerCreating з помилкою `conflicting SELinux labels of volume <name of the volume>: <label of the running pod> and <label of the pod that can't start>`.

#### SELinuxWarningController {#selinuxwarningcontroller}

Щоб полегшити виявлення Podʼів, на які впливає зміна переозначення томів SELinux, у kube-controller-manager додано новий контролер `SELinuxWarningController`. Стандартно він вимкнений, і його можна увімкнути [прапорцем командного рядка](/docs/reference/command-line-tools-reference/kube-controller-manager/) `--controllers=*,selinux-warning-controller` або встановивши [поле `genericControllerManagerConfiguration.controllers` у KubeControllerManagerConfiguration](/docs/reference/config-api/kube-controller-manager-config.v1alpha1/#controllermanager-config-k8s-io-v1alpha1-GenericControllerManagerConfiguration). Цей контролер потребує увімкнення функціональної можливості `SELinuxChangePolicy`.

Якщо його увімкнено, контролер стежить за запущеними Podʼами і, коли виявляє, що два Podʼи використовують один том з різними мітками SELinux:

1. Надсилає подію обом Podʼам. `kubectl describe pod <pod-name>` показує `SELinuxLabel "<label on the pod>" conflicts with pod <the other pod name> that uses the same volume as this pod with SELinuxLabel "<the other pod label>". If both pods land on the same node, only one of them may access the volume`.
2. Збільшує метрику `selinux_warning_controller_selinux_volume_conflict`. Метрика має імена та простори імен обох Podʼів як мітки, щоб легко визначити уражені Podʼи.

Адміністратор кластера може використовувати цю інформацію, щоб визначити, на які саме Podʼи впливає ця зміна, і проактивно виключити їх з оптимізації (наприклад, встановити `spec.securityContext.seLinuxChangePolicy: Recursive`).

{{< warning >}}
Ми наполегливо рекомендуємо кластерам, що використовують SELinux, увімкнути цей контролер і переконатися, що метрика `selinux_warning_controller_selinux_volume_conflict` не повідомляє про жодні конфлікти, перш ніж оновити Kubernetes до v1.37 або новішої версії, де `SELinuxMount` є GA та стандартно увімкненим.
{{< /warning >}}

#### Функціональні можливості {#feature-gates}

Такі функціональні можливості керують поведінкою переозначення томів SELinux:

* `SELinuxMountReadWriteOncePod`: вмикає оптимізацію для томів з `accessModes: ["ReadWriteOncePod"]`. Цю функціональну можливість дуже безпечно вмикати, оскільки з таким режимом доступу два Podʼи не можуть спільно використовувати один том. GA з 1.36.
* `SELinuxChangePolicy`: вмикає поле `spec.securityContext.seLinuxChangePolicy` у Podʼі й повʼязаний з ним SELinuxWarningController у kube-controller-manager. Це можна використовувати, щоб виключити Podʼи з оптимізації монтування, коли декілька Podʼів з різними мітками SELinux спільно використовують том. GA з v1.36.
* `SELinuxMount`: вмикає оптимізацію для всіх допустимих томів. GA з v1.37. Під час оновлення зі старіших версій Kubernetes, де `SELinuxMount` було стандартно вимкнено, ми рекомендуємо спочатку увімкнути функціональну можливість `SELinuxChangePolicy` + SELinuxWarningController, щоб перевірити вплив змін.

## Керування доступом до файлової системи `/proc` {#proc-access}

{{< feature-state feature_gate_name="ProcMountType" >}}

Для середовищ виконання, що відповідають специфікації середовища виконання OCI, контейнери стандартно працюють у режимі, де кілька шляхів замасковано й доступно лише для читання. У результаті ці шляхи присутні в просторі імен монтування контейнера і можуть працювати так, ніби контейнер був ізольованим хостом, але процес контейнера не може в них записувати. Перелік замаскованих і доступних лише для читання шляхів такий:

- Замасковані шляхи:
  - `/proc/asound`
  - `/proc/acpi`
  - `/proc/kcore`
  - `/proc/keys`
  - `/proc/latency_stats`
  - `/proc/timer_list`
  - `/proc/timer_stats`
  - `/proc/sched_debug`
  - `/proc/scsi`
  - `/sys/firmware`
  - `/sys/devices/virtual/powercap`

- Шляхи, доступні лише для читання:
  - `/proc/bus`
  - `/proc/fs`
  - `/proc/irq`
  - `/proc/sys`
  - `/proc/sysrq-trigger`


Для деяких Podʼів може знадобитися обійти це стандартне маскування шляхів. Найпоширеніша ситуація, коли це потрібно, — спроба запускати контейнери всередині контейнера Kubernetes (усередині Podʼа).

Поле `procMount` у `securityContext` дає змогу користувачу запитати, щоб `/proc` контейнера був `Unmasked`, тобто змонтований процесом контейнера для читання й запису. Це також стосується `/sys/firmware`, який розташований не в `/proc`.

```yaml
...
securityContext:
  procMount: Unmasked
```

{{< note >}}
Встановлення `procMount` у Unmasked потребує, щоб значення `spec.hostUsers` у специфікації Podʼа було `false`. Іншими словами: контейнер, якому потрібен Unmasked `/proc` або незамаскований `/sys`, також має бути в [просторі імен користувача](/docs/concepts/workloads/pods/user-namespaces/). Kubernetes з v1.12 до v1.29 цю вимогу не застосовував.
{{< /note >}}

## Налаштування параметрів cgroup для контейнера {#cgroupoptions}

{{< feature-state feature_gate_name="CgroupOptions" >}}

Стандартно контейнер отримує доступ до файлової системи cgroup у `/sys/fs/cgroup` лише для читання. Контейнер із доступною для запису файловою системою cgroup може запускати вкладені контейнери або розподіляти власні ресурси між запущеними ним процесами.

Поле `cgroupOptions` у `securityContext` контейнера визначає, як середовище виконання монтує для нього файлову систему cgroup. Поле `mountMode` може мати такі значення:

* `ReadWrite`: контейнер може створювати cgroup і керувати ними у власному піддереві cgroup. Обмеження ресурсів, встановлені Kubernetes для контейнера, залишаються чинними.
* `ReadOnly`: файлова система cgroup доступна лише для читання незалежно від стандартного режиму середовища виконання.
* Не встановлено: середовище виконання використовує свій стандартний режим монтування.

Ось файл конфігурації Podʼа з одним контейнером, для якого встановлено `mountMode: ReadWrite`:

{{% code_sample file="pods/security/security-context-7.yaml" %}}

### Вимоги до вузла {#cgroupoptions-node-requirements}

Контейнер може встановити `mountMode` у `ReadOnly` або `ReadWrite` лише на вузлі, де:

* [Функціональну можливість `CgroupOptions`](/docs/reference/command-line-tools-reference/feature-gates/#CgroupOptions) увімкнено на kube-apiserver та kubelet.
* {{< glossary_tooltip text="Середовище виконання контейнерів" term_id="container-runtime" >}} підтримує режим монтування cgroup.

Kubelet на вузлі, що відповідає цим вимогам, повідомляє про `CgroupOptions` у полі `.status.declaredFeatures` вузла. Дивіться [Функціональні можливості, задекларовані вузлом](/docs/concepts/scheduling-eviction/node-declared-features/). Планувальник розміщує Pod із заданим `mountMode` лише на вузлі, який декларує цю можливість. Якщо жоден вузол її не декларує, Pod залишається в стані `Pending`. Якщо такий Pod безпосередньо привʼязано до вузла, який не декларує цю можливість, kubelet відхиляє його з причиною `PodFeatureUnsupported`.

Для `ReadWrite` також потрібно, щоб:

* Вузол працював на Linux із [cgroup v2](/docs/concepts/architecture/cgroups/), а `/sys/fs/cgroup` було змонтовано з параметром `nsdelegate`.
* Kubelet керував cgroup для кожного Podʼа (параметр `cgroupsPerQOS` у [конфігурації kubelet](/docs/reference/config-api/kubelet-config.v1beta1/), який стандартно увімкнено).

Kubelet перевіряє ці вимоги під час створення контейнера. Якщо перевірка не проходить, контейнер залишається в стані `Waiting` із причиною `CreateContainerConfigError` та повідомленням про невдалу перевірку.

### Обмеження cgroup, створюваних Podʼом {#cgroupoptions-limits}

Якщо Pod має контейнер із `mountMode: ReadWrite`, kubelet обмежує кількість cgroup під cgroup Podʼа, включно з cgroup контейнерів Podʼа, до 250 загалом і 50 рівнів вкладеності. Створення cgroup понад ці обмеження завершується невдачею.

### Обмеження {#cgroupoptions-restrictions}

API-сервер відхиляє Pod, у якому:

* `spec.os.name` має значення `windows`, а контейнер задає `cgroupOptions`.
* Контейнер задає `privileged: true` і `mountMode: ReadOnly`.
* Pod задає `hostNetwork: true` і `hostUsers: false`, а контейнер задає `mountMode: ReadWrite`.
* Ефемерний контейнер задає `cgroupOptions`.
* Контейнер, доданий до запущеного Podʼа, задає `cgroupOptions`.

Як і інші поля `securityContext` контейнера, `cgroupOptions` не можна змінювати після створення Podʼа. Стандарт безпеки Podʼів [Restricted](/docs/concepts/security/pod-security-standards/#restricted) забороняє `mountMode: ReadWrite`.

### Перевірка режиму монтування cgroup {#cgroupoptions-verify}

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/security-context-7.yaml
```

Переконайтеся, що контейнер Podʼа працює:

```shell
kubectl get pod security-context-demo-7
```

Відкрийте оболонку в запущеному контейнері:

```shell
kubectl exec -it security-context-demo-7 -- sh
```

В оболонці перевірте, як змонтовано файлову систему cgroup:

```shell
mount | grep '^cgroup2'
```

У виводі видно, що `/sys/fs/cgroup` змонтовано з параметром `rw`:

```none
cgroup2 on /sys/fs/cgroup type cgroup2 (rw,nosuid,nodev,noexec,relatime,nsdelegate,memory_recursiveprot)
```

Створіть і видаліть cgroup, щоб переконатися, що контейнер може керувати своїм піддеревом:

```shell
mkdir /sys/fs/cgroup/test && rmdir /sys/fs/cgroup/test
```

## Обговорення {#discussion}

Контекст безпеки Podʼа застосовується до контейнерів Podʼа, а також, якщо це можливо, до томів Podʼа. Зокрема, `fsGroup` і `seLinuxOptions` застосовуються до томів так:

* `fsGroup`: томи, які підтримують керування власністю, змінюються так, щоб належати GID, указаному в `fsGroup`, і бути доступними йому для запису. Докладніше дивіться [проєктний документ з керування власністю](https://git.k8s.io/design-proposals-archive/storage/volume-ownership-management.md).

* `seLinuxOptions`: томи, які підтримують мітки SELinux, переозначаються так, щоб бути доступними за міткою, указаною в `seLinuxOptions`. Зазвичай потрібно встановити лише розділ `level`. Це встановлює мітку [Multi-Category Security (MCS)](https://selinuxproject.org/page/NB_MLS), яку отримують усі контейнери в Podʼі, а також томи.

{{< warning >}}
Після того як ви вкажете мітку MCS для Podʼа, усі Podʼи з такою самою міткою зможуть отримати доступ до тому. Якщо потрібен захист між Podʼами, слід призначити кожному Podʼу унікальну мітку MCS.
{{< /warning >}}

## Очищення {#clean-up}

Видаліть Pod:

```shell
kubectl delete pod security-context-demo
kubectl delete pod security-context-demo-2
kubectl delete pod security-context-demo-3
kubectl delete pod security-context-demo-4
```

## {{% heading "whatsnext" %}} {#what-s-next}

* [PodSecurityContext](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#podsecuritycontext-v1-core)
* [SecurityContext](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#securitycontext-v1-core)
* [Посібник з налаштування втулків CRI](https://github.com/containerd/containerd/blob/main/docs/cri/config.md)
* [Документ проєктування контекстів безпеки](https://git.k8s.io/design-proposals-archive/auth/security_context.md)
* [Документ проєктування управління власністю](https://git.k8s.io/design-proposals-archive/storage/volume-ownership-management.md)
* [Допуск PodSecurity](/docs/concepts/security/pod-security-admission/)
* [Документ проєктування AllowPrivilegeEscalation](https://git.k8s.io/design-proposals-archive/auth/no-new-privs.md)
* Для отримання додаткової інформації про механізми безпеки в Linux дивіться [Огляд можливостей безпеки ядра Linux](https://www.linux.com/learn/overview-linux-kernel-security-features) (Примітка: деяка інформація може бути застарілою)
* Дізнайтеся більше про [простори імен користувача](/docs/concepts/workloads/pods/user-namespaces/) для Podʼів Linux.
* [Промасковані шляхи в специфікації OCI Runtime](https://github.com/opencontainers/runtime-spec/blob/f66aad47309/config-linux.md#masked-paths)
