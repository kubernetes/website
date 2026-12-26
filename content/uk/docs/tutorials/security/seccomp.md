---
title: Обмеження системних викликів контейнера за допомогою seccomp
content_type: tutorial
weight: 40
min-kubernetes-server-version: v1.22
---

<!-- overview -->

{{< feature-state for_k8s_version="v1.19" state="stable" >}}

Seccomp походить від secure computing mode (безпечний режим обчислень) і є функцією ядра Linux починаючи з версії 2.6.12. Її можна використовувати для обмеження привілеїв процесу в ізольованому середовищі: вона обмежує виклики, які процес може здійснювати з простору користувача до ядра. Kubernetes дає змогу автоматично застосовувати профілі seccomp, завантажені на {{< glossary_tooltip text="вузол" term_id="node" >}}, до ваших Podʼів і контейнерів.

Визначити привілеї, необхідні вашим робочим навантаженням, буває складно. У цьому посібнику ви дізнаєтеся, як завантажувати профілі seccomp у локальний кластер Kubernetes, застосовувати їх до Podʼа та створювати профілі, які надають процесам контейнера лише необхідні привілеї.

## {{% heading "objectives" %}} {#objectives}

* Навчитися завантажувати профілі seccomp на вузол
* Навчитися застосовувати профіль seccomp до контейнера
* Спостерігати за аудитом системних викликів, здійснюваних процесом контейнера
* Спостерігати поведінку при відсутності вказаного профілю
* Спостерігати порушення профілю seccomp
* Навчитися створювати деталізовані профілі seccomp
* Навчитися застосовувати типовий профіль seccomp середовища виконання контейнерів
* Навчитися використовувати профіль seccomp з реєстру OCI

## {{% heading "prerequisites" %}} {#before-you-begin}

Для завершення всіх кроків у цьому посібнику вам потрібно встановити [kind](/docs/tasks/tools/#kind) та [kubectl](/docs/tasks/tools/#kubectl).

Команди в посібнику передбачають використання [Docker](https://www.docker.com/) як середовища виконання контейнерів. (Кластер, створений за допомогою `kind`, може використовувати інше середовище виконання контейнерів.) Ви також можете використовувати [Podman](https://podman.io/), але для успішного виконання завдань вам доведеться дотримуватися спеціальних [інструкцій](https://kind.sigs.k8s.io/docs/user/rootless/).

У цьому посібнику деякі приклади використовують функціональність, що перебуває у стані бета з версії v1.25, а інші — лише стабільну функціональність seccomp. Переконайтеся, що ваш кластер [правильно налаштований](https://kind.sigs.k8s.io/docs/user/quick-start/#setting-kubernetes-version) для використовуваної версії.

У посібнику також використовується інструмент `curl` для завантаження прикладів на ваш компʼютер. Ви можете адаптувати кроки, щоб використовувати інший інструмент, якщо вам це зручно.

{{< alert color="info" title="Примітка" >}}
Неможливо застосувати профіль seccomp до контейнера, який працює з параметром `privileged: true`, встановленим в `securityContext` контейнера. Привілейовані контейнери завжди виконуються як `Unconfined`.
{{< /alert >}}

<!-- steps -->

## Завантаження прикладів профілів seccomp {#download-profiles}

Вміст цих профілів буде розглянуто пізніше. Зараз завантажте їх у теку `profiles/`, щоб їх можна було завантажити в кластер.

{{< tabs name="tab_with_code" >}}
{{< tab name="audit.json" >}}
{{% code_sample file="pods/security/seccomp/profiles/audit.json" %}}
{{< /tab >}}
{{< tab name="violation.json" >}}
{{% code_sample file="pods/security/seccomp/profiles/violation.json" %}}
{{< /tab >}}
{{< tab name="fine-grained.json" >}}
{{% code_sample file="pods/security/seccomp/profiles/fine-grained.json" %}}
{{< /tab >}}
{{< /tabs >}}

Виконайте ці команди:

```shell
mkdir ./profiles
curl -L -o profiles/audit.json https://k8s.io/examples/pods/security/seccomp/profiles/audit.json
curl -L -o profiles/violation.json https://k8s.io/examples/pods/security/seccomp/profiles/violation.json
curl -L -o profiles/fine-grained.json https://k8s.io/examples/pods/security/seccomp/profiles/fine-grained.json
ls profiles
```

Ви повинні побачити три профілі, перераховані в кінці останнього кроку:

```none
audit.json  fine-grained.json  violation.json
```

## Створення локального кластера Kubernetes за допомогою kind {#create-a-local-kubernetes-cluster-with-kind}

Для спрощення можна використати [kind](https://kind.sigs.k8s.io/), щоб створити кластер з одним вузлом і завантаженими профілями seccomp. Kind запускає Kubernetes у Docker, тому кожен вузол кластера є контейнером. Це дає змогу монтувати файли у файлову систему кожного контейнера подібно до завантаження файлів на вузол.

{{% code_sample file="pods/security/seccomp/kind.yaml" %}}

Завантажте цей приклад конфігурації kind та збережіть його у файлі з назвою `kind.yaml`:

```shell
curl -L -O https://k8s.io/examples/pods/security/seccomp/kind.yaml
```

Ви можете вибрати конкретну версію Kubernetes, задавши образ контейнера Node. Докладніше про це читайте в розділі [Nodes](https://kind.sigs.k8s.io/docs/user/configuration/#nodes) документації з налаштування kind. Цей посібник передбачає використання Kubernetes {{< param "version" >}}.

Як функцію бета-стадії, ви можете налаштувати Kubernetes на використання типового профілю, якому віддає перевагу {{< glossary_tooltip text="середовище виконання контейнерів" term_id="container-runtime" >}}, замість `Unconfined`. Якщо ви хочете спробувати це, перед продовженням дивіться розділ [Увімкнення використання `RuntimeDefault` як типового профілю seccomp для всіх робочих навантажень](#enable-the-use-of-runtimedefault-as-the-default-seccomp-profile-for-all-workloads).

Як тільки у вас буде конфігурація kind, створіть кластер kind з цією конфігурацією:

```shell
kind create cluster --config=kind.yaml
```

Коли новий кластер Kubernetes буде готовий, знайдіть контейнер Docker, що працює як єдиний вузол кластера:

```shell
docker ps
```

Ви повинні побачити вивід, який вказує на те, що контейнер працює з назвою `kind-control-plane`, подібний до:

```none
CONTAINER ID        IMAGE                  COMMAND                  CREATED             STATUS              PORTS                       NAMES
6a96207fed4b        kindest/node:v1.18.2   "/usr/local/bin/entr…"   27 seconds ago      Up 24 seconds       127.0.0.1:42223->6443/tcp   kind-control-plane
```

Перевіривши файлову систему цього контейнера, ви побачите, що теку `profiles/` успішно завантажено за типовим шляхом seccomp для kubelet. Використовуйте `docker exec`, щоб виконати команду в Podʼі:

```shell
docker exec -it kind-control-plane ls /var/lib/kubelet/seccomp/profiles
```

```none
audit.json  fine-grained.json  violation.json
```

Ви перевірили, що ці профілі seccomp доступні для kubelet, що працює всередині kind.

## Створення Pod, що використовує стандартний профіль seccomp середовища виконання контейнерів {#create-a-pod-that-uses-the-container-runtime-default-seccomp-profile}

Більшість середовищ виконання контейнерів надають розумний типовий набір дозволених і заборонених системних викликів. Ви можете використовувати ці типові налаштування для свого робочого навантаження, встановивши тип seccomp у контексті безпеки Podʼа або контейнера на `RuntimeDefault`.

{{< alert color="info" title="Примітка" >}}
Якщо у вас увімкнуто параметр [конфігурації](/docs/reference/config-api/kubelet-config.v1beta1/) `seccompDefault`, то Podʼи використовують профіль seccomp `RuntimeDefault`, якщо не вказано жодного іншого профілю seccomp. В іншому випадку, використовується `Unconfined`.
{{< /alert >}}

Ось маніфест Podʼа, який запитує профіль seccomp `RuntimeDefault` для всіх своїх контейнерів:

{{% code_sample file="pods/security/seccomp/ga/default-pod.yaml" %}}

Створіть цей Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/seccomp/ga/default-pod.yaml
```

```shell
kubectl get pod default-pod
```

Pod має успішно запуститися:

```none
NAME        READY   STATUS    RESTARTS   AGE
default-pod 1/1     Running   0          20s
```

Видаліть Pod перед переходом до наступного розділу:

```shell
kubectl delete pod default-pod --wait --now
```

## Створення Podʼа з профілем seccomp для аудиту системних викликів {#create-a-pod-with-a-seccomp-profile-for-syscall-auditing}

Для початку, застосуйте профіль `audit.json`, який буде записувати всі системні виклики процесу, до нового Podʼа.

Ось маніфест для цього Podʼа:

{{% code_sample file="pods/security/seccomp/ga/audit-pod.yaml" %}}

{{< alert color="info" title="Примітка" >}}
Старі версії Kubernetes дозволяли налаштовувати поведінку seccomp за допомогою {{< glossary_tooltip text="анотацій" term_id="annotation" >}}. Kubernetes {{< skew currentVersion >}} підтримує лише використання полів у межах `.spec.securityContext` для налаштування seccomp, і цей посібник пояснює саме цей підхід.
{{< /alert >}}

Створіть Pod у кластері:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/seccomp/ga/audit-pod.yaml
```

Цей профіль не обмежує жодні системні виклики, тому Pod повинен успішно запуститися.

```shell
kubectl get pod audit-pod
```

```none
NAME        READY   STATUS    RESTARTS   AGE
audit-pod   1/1     Running   0          30s
```

Щоб взаємодіяти з цією точкою доступу, відкритою контейнером, створіть {{< glossary_tooltip text="Service" term_id="service" >}} типу NodePort, який дозволяє доступ до неї зсередини контейнера панелі управління kind.

```shell
kubectl expose pod audit-pod --type NodePort --port 5678
```

Перевірте, який порт призначено Service на Node.

```shell
kubectl get service audit-pod
```

Вивід буде схожим на:

```none
NAME        TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
audit-pod   NodePort   10.111.36.142   <none>        5678:32373/TCP   72s
```

Тепер ви можете використати `curl` для доступу до цієї точки доступу зсередини контейнера панелі управління kind через порт, відкритий цим Service. Використовуйте `docker exec`, щоб виконати команду `curl` у контейнері панелі управління:

```shell
# Замініть 32373 на номер порту, який ви побачили в "kubectl get service audit-pod"
docker exec -it kind-control-plane curl localhost:32373
```

```none
just made some syscalls!
```

Ви бачите, що процес працює, але які саме системні виклики він здійснив? Оскільки цей Pod працює в локальному кластері, ви маєте побачити їх у `/var/log/syslog` в локальній системі. Відкрийте нове вікно термінала та використайте `tail`, щоб переглянути виклики від `http-echo`:

```shell
# Шлях до логу на вашому компʼютері може відрізнятися від "/var/log/syslog"
tail -f /var/log/syslog | grep 'http-echo'
```

Ви вже маєте бачити деякі записи про системні виклики, здійснені `http-echo`. Якщо ви знову запустите `curl` усередині контейнера панелі управління, у журналі зʼявляться додаткові записи.

Наприклад:

```log
Jul  6 15:37:40 my-machine kernel: [369128.669452] audit: type=1326 audit(1594067860.484:14536): auid=4294967295 uid=0 gid=0 ses=4294967295 pid=29064 comm="http-echo" exe="/http-echo" sig=0 arch=c000003e syscall=51 compat=0 ip=0x46fe1f code=0x7ffc0000
Jul  6 15:37:40 my-machine kernel: [369128.669453] audit: type=1326 audit(1594067860.484:14537): auid=4294967295 uid=0 gid=0 ses=4294967295 pid=29064 comm="http-echo" exe="/http-echo" sig=0 arch=c000003e syscall=54 compat=0 ip=0x46fdba code=0x7ffc0000
Jul  6 15:37:40 my-machine kernel: [369128.669455] audit: type=1326 audit(1594067860.484:14538): auid=4294967295 uid=0 gid=0 ses=4294967295 pid=29064 comm="http-echo" exe="/http-echo" sig=0 arch=c000003e syscall=202 compat=0 ip=0x455e53 code=0x7ffc0000
Jul  6 15:37:40 my-machine kernel: [369128.669456] audit: type=1326 audit(1594067860.484:14539): auid=4294967295 uid=0 gid=0 ses=4294967295 pid=29064 comm="http-echo" exe="/http-echo" sig=0 arch=c000003e syscall=288 compat=0 ip=0x46fdba code=0x7ffc0000
Jul  6 15:37:40 my-machine kernel: [369128.669517] audit: type=1326 audit(1594067860.484:14540): auid=4294967295 uid=0 gid=0 ses=4294967295 pid=29064 comm="http-echo" exe="/http-echo" sig=0 arch=c000003e syscall=0 compat=0 ip=0x46fd44 code=0x7ffc0000
Jul  6 15:37:40 my-machine kernel: [369128.669519] audit: type=1326 audit(1594067860.484:14541): auid=4294967295 uid=0 gid=0 ses=4294967295 pid=29064 comm="http-echo" exe="/http-echo" sig=0 arch=c000003e syscall=270 compat=0 ip=0x4559b1 code=0x7ffc0000
Jul  6 15:38:40 my-machine kernel: [369188.671648] audit: type=1326 audit(1594067920.488:14559): auid=4294967295 uid=0 gid=0 ses=4294967295 pid=29064 comm="http-echo" exe="/http-echo" sig=0 arch=c000003e syscall=270 compat=0 ip=0x4559b1 code=0x7ffc0000
Jul  6 15:38:40 my-machine kernel: [369188.671726] audit: type=1326 audit(1594067920.488:14560): auid=4294967295 uid=0 gid=0 ses=4294967295 pid=29064 comm="http-echo" exe="/http-echo" sig=0 arch=c000003e syscall=202 compat=0 ip=0x455e53 code=0x7ffc0000
```

Ви можете почати розуміти системні виклики, необхідні для процесу `http-echo`, переглядаючи запис `syscall=` на кожному рядку. Хоча ці виклики навряд чи охоплюють усі системні виклики, які він використовує, це може слугувати основою для профілю seccomp для цього контейнера.

Видаліть Service та Pod перед переходом до наступного розділу:

```shell
kubectl delete service audit-pod --wait
kubectl delete pod audit-pod --wait --now
```

## Створення Podʼа з профілем seccomp, що спричиняє порушення правил {#create-a-pod-with-a-seccomp-profile-that-causes-a-violation}

Для демонстрації застосуйте до Podʼа профіль, який не дозволяє жодних системних викликів.

Ось маніфест для цієї демонстрації:

{{% code_sample file="pods/security/seccomp/ga/violation-pod.yaml" %}}

Спробуйте створити Pod у кластері:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/seccomp/ga/violation-pod.yaml
```

Pod буде створено, але виникне проблема. Якщо ви перевірите стан Podʼа, ви побачите, що його не вдалося запустити.

```shell
kubectl get pod violation-pod
```

```none
NAME            READY   STATUS             RESTARTS   AGE
violation-pod   0/1     CrashLoopBackOff   1          6s
```

Як видно з попереднього прикладу, процес `http-echo` потребує досить багато системних викликів. У цьому випадку seccomp було налаштовано на помилку при будь-якому системному виклику, встановивши `"defaultAction": "SCMP_ACT_ERRNO"`. Це надзвичайно безпечно, але робить неможливим виконання будь-яких значущих дій. Насправді ви хочете надати робочим навантаженням тільки ті привілеї, які їм потрібні.

Видаліть Pod перед переходом до наступного розділу:

```shell
kubectl delete pod violation-pod --wait --now
```

## Створення Podʼа з профілем seccomp, що дозволяє лише необхідні системні виклики {#create-a-pod-with-a-seccomp-profile-that-allows-only-necessary-syscalls}

Якщо ви подивитеся на профіль `fine-grained.json`, ви помітите деякі з системних викликів, які спостерігалися в syslog у першому прикладі, де профіль встановлював `"defaultAction": "SCMP_ACT_LOG"`. Тепер профіль встановлює `"defaultAction": "SCMP_ACT_ERRNO"`, але явно дозволяє набір системних викликів у блоці `"action": "SCMP_ACT_ALLOW"`. Ідеально, якщо контейнер буде успішно працювати, і ви не побачите жодних повідомлень у `syslog`.

Маніфест для цього прикладу:

{{% code_sample file="pods/security/seccomp/ga/fine-pod.yaml" %}}

Створіть Pod у вашому кластері:

```shell
kubectl apply -f https://k8s.io/examples/pods/security/seccomp/ga/fine-pod.yaml
```

```shell
kubectl get pod fine-pod
```

Pod має успішно запуститися:

```none
NAME        READY   STATUS    RESTARTS   AGE
fine-pod   1/1     Running   0          30s
```

Відкрийте нове вікно термінала і використовуйте `tail` для моніторингу записів лога, які згадують виклики від `http-echo`:

```shell
# Шлях до лога на вашому компʼютері може відрізнятися від "/var/log/syslog"
tail -f /var/log/syslog | grep 'http-echo'
```

Далі, опублікуйте Pod за допомогою Service NodePort:

```shell
kubectl expose pod fine-pod --type NodePort --port 5678
```

Перевірте, який порт призначено Service на Node:

```shell
kubectl get service fine-pod
```

Вихідні дані можуть виглядати приблизно так:

```none
NAME        TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
fine-pod    NodePort   10.111.36.142   <none>        5678:32373/TCP   72s
```

Використовуйте `curl` для доступу до цієї точки доступу з контейнера панелі управління kind:

```shell
# Замініть 32373 на номер порту, який ви побачили в "kubectl get service fine-pod"
docker exec -it kind-control-plane curl localhost:32373
```

```none
just made some syscalls!
```

Ви не повинні побачити жодних записів у `syslog`. Це тому, що профіль дозволив усі необхідні системні виклики та вказав, що повинна статися помилка, якщо буде викликано виклик, який не входить до списку. Це ідеальна ситуація з погляду безпеки, але потребує певних зусиль для аналізу програми. Було б добре, якби існував простий спосіб наблизитися до такої безпеки без стількох зусиль.

Видаліть Service і Pod перед переходом до наступного розділу:

```shell
kubectl delete service fine-pod --wait
kubectl delete pod fine-pod --wait --now
```

## Увімкнення використання `RuntimeDefault` як стандартного профілю seccomp для всіх робочих навантажень {#enable-the-use-of-runtimedefault-as-the-default-seccomp-profile-for-all-workloads}

{{< feature-state state="stable" for_k8s_version="v1.27" >}}

Щоб типовий профіль seccomp застосовувався автоматично, необхідно запустити kubelet з увімкненим [параметром командного рядка](/docs/reference/command-line-tools-reference/kubelet) `--seccomp-default` на кожному Node, де ви хочете його використовувати.

Якщо цю функцію увімкнено, kubelet типово використовуватиме профіль seccomp `RuntimeDefault`, визначений середовищем виконання контейнерів, замість режиму `Unconfined` (seccomp вимкнено). Типові профілі покликані забезпечити надійні типові налаштування безпеки, зберігаючи функціональність робочого навантаження. Типові профілі можуть відрізнятися залежно від середовища виконання контейнерів і його версії, наприклад, у CRI-O та containerd.

{{< alert color="info" title="Примітка" >}}
Увімкнення цієї функції не змінює поле API `securityContext.seccompProfile` у Kubernetes і не додає застарілі анотації робочих навантажень. Це дає користувачам можливість повернутися до попереднього стану в будь-який час без фактичної зміни конфігурації робочих навантажень. Такі інструменти, як [`crictl inspect`](https://github.com/kubernetes-sigs/cri-tools), можуть бути використані для перевірки, який профіль seccomp використовується контейнером.
{{< /alert >}}

Деякі робочі навантаження можуть вимагати меншої кількості обмежень системних викликів, ніж інші. Це означає, що вони можуть зазнати невдачі під час виконання навіть із профілем `RuntimeDefault`. Для помʼякшення таких невдач можна:

* Запустити робоче навантаження явно як `Unconfined`.
* Вимкнути функцію `SeccompDefault` на вузлі, забезпечивши планування робочих навантажень на вузлі, де її вимкнено.
* Створити власний профіль seccomp для робочого навантаження.

Якщо ви впроваджуєте цю функцію в кластері, подібному до промислового, проєкт Kubernetes рекомендує увімкнути її на частині вузлів та перевірити виконання робочих навантажень, перш ніж поширювати зміни на весь кластер.

Детальнішу інформацію про можливу стратегію оновлення та відкату ви можете знайти в повʼязаній пропозиції щодо поліпшення Kubernetes (KEP): [Увімкнення seccomp стандартно](https://github.com/kubernetes/enhancements/tree/9a124fd29d1f9ddf2ff455c49a630e3181992c25/keps/sig-node/2413-seccomp-by-default#upgrade--downgrade-strategy).

Kubernetes {{< skew currentVersion >}} дозволяє налаштувати профіль seccomp, який застосовується, коли специфікація Podʼа не визначає конкретного профілю seccomp. Однак вам усе одно потрібно увімкнути це типове налаштування на кожному вузлі, де ви хочете його використовувати.

Якщо ви працюєте у кластері Kubernetes {{< skew currentVersion >}} і хочете увімкнути цю функцію, ви можете запустити kubelet з параметром командного рядка `--seccomp-default` або увімкнути її через [файл конфігурації kubelet](/docs/tasks/administer-cluster/kubelet-config-file/). Щоб увімкнути цю функцію у [kind](https://kind.sigs.k8s.io), переконайтеся, що kind забезпечує мінімально необхідну версію Kubernetes і вмикає функцію `SeccompDefault` [у конфігурації kind](https://kind.sigs.k8s.io/docs/user/quick-start/#enable-feature-gates-in-your-cluster):

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    image: kindest/node:v1.28.0@sha256:9f3ff58f19dcf1a0611d11e8ac989fdb30a28f40f236f59f0bea31fb956ccf5c
    kubeadmConfigPatches:
      - |
        kind: JoinConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            seccomp-default: "true"
  - role: worker
    image: kindest/node:v1.28.0@sha256:9f3ff58f19dcf1a0611d11e8ac989fdb30a28f40f236f59f0bea31fb956ccf5c
    kubeadmConfigPatches:
      - |
        kind: JoinConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            seccomp-default: "true"
```

Якщо кластер готовий, тоді запустіть Pod:

```shell
kubectl run --rm -it --restart=Never --image=alpine alpine -- sh
```

Тепер до нього має бути застосовано типовий профіль seccomp. Це можна перевірити, використавши `docker exec` для запуску `crictl inspect` для контейнера на робочому вузлі kind:

```shell
docker exec -it kind-worker bash -c \
    'crictl inspect $(crictl ps --name=alpine -q) | jq .info.runtimeSpec.linux.seccomp'
```

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_X86", "SCMP_ARCH_X32"],
  "syscalls": [
    {
      "names": ["..."]
    }
  ]
}
```

## Створення Podʼа з профілем seccomp з реєстру OCI {#seccomp-oci}

{{< feature-state feature_gate_name="SecurityProfileOCI" >}}

Замість копіювання профілю на кожен вузол ви можете опублікувати його в реєстрі OCI та посилатися на нього за дайджестом. Для цього потрібно увімкнути [функціональну можливість `SecurityProfileOCI`](/docs/reference/command-line-tools-reference/feature-gates/#SecurityProfileOCI) на API-сервері та kubelet, а також використовувати середовище виконання контейнерів, яке реалізує виклики профілів безпеки {{< glossary_tooltip text="CRI" term_id="cri" >}}. Кластер, створений за допомогою `kind` у цьому посібнику, не підтримує цю функцію, оскільки його середовище виконання контейнерів ще не може завантажувати профілі seccomp.

Опублікуйте профіль `fine-grained.json` з попередніх кроків як артефакт OCI, наприклад, за допомогою [ORAS](https://oras.land/):

```shell
oras push registry.example.com/profiles/fine-grained:v1 \
  --config /dev/null:application/vnd.cncf.seccomp-profile.config.v1+json \
  profiles/fine-grained.json:application/json
```

Артефакт містить профіль як єдиний шар, збережений без змін, а тип медіа конфігурації повідомляє середовищу виконання контейнерів, що артефакт є профілем seccomp (опис формату дивіться в розділі [Профілі seccomp з реєстрів OCI](/docs/concepts/security/linux-kernel-security-constraints/#seccomp-oci)). ORAS виводить дайджест опублікованого артефакту. Pod посилається на профіль за цим дайджестом, оскільки теґи не приймаються:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oci-pod
  labels:
    app: oci-pod
spec:
  securityContext:
    seccompProfile:
      type: OCI
      oci:
        ref: registry.example.com/profiles/fine-grained@sha256:<digest>
  containers:
  - name: test-container
    image: hashicorp/http-echo:1.0
    args:
    - "-text=just made some syscalls!"
    securityContext:
      allowPrivilegeEscalation: false
```

Перш ніж створити Pod, kubelet просить середовище виконання контейнерів завантажити профіль, використовуючи ті самі облікові дані, що й для образів контейнерів Podʼа, та записує подію `SecurityProfilePulled` для Podʼа. Середовище виконання обʼєднує завантажений профіль зі своїм типовим профілем seccomp, тому підсумковий профіль може бути лише суворішим за типовий. Якщо профіль не вдається завантажити, Pod залишається в стані `Pending` з подією `SecurityProfilePullFailed`, а kubelet повторює спробу; якщо ж середовище виконання відхиляє профіль як недійсний, Pod переходить у стан помилки з причиною `SecurityProfileRejected`.

Щоб обʼєднати завантажений профіль із профілем на Node замість типового профілю середовища виконання, задайте `oci.baseProfile`:

```yaml
    seccompProfile:
      type: OCI
      oci:
        ref: registry.example.com/profiles/fine-grained@sha256:<digest>
        baseProfile:
          type: Localhost
          localhostProfile: profiles/audit.json
```

Шлях `localhostProfile` задається відносно каталогу профілів seccomp kubelet, як і для `type: Localhost`. Базовий профіль `Localhost` під час обʼєднання замінює типовий профіль середовища виконання.

## {{% heading "whatsnext" %}} {#what-s-next}

Ви можете дізнатися більше про Linux seccomp:

* [Огляд seccomp](https://lwn.net/Articles/656307/)
* [Seccomp Security Profiles для Docker](https://docs.docker.com/engine/security/seccomp/)
