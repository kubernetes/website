---
title: عرض الـ Pods والـ Nodes
weight: 30
---

<!-- overview -->

بعد نشر التطبيق باستخدام **Deployment**، ينشئ Kubernetes الـ [Pods](/docs/concepts/workloads/pods/) لاستضافة مثيل (instance) التطبيق. كل Pod مرتبط بالـ **Node** الذي سيعمل عليه، ويبقى هناك حتى تتم إزالته (من خلال تغيير إعدادات الـ Deployment) أو حذفه. وفي حال فشل الـ Node، تُجدول الـ Pods المماثلة على Nodes أخرى متاحة في الـ Cluster.

الـ Node هو عامل (worker) في Kubernetes، وقد يكون جهازًا افتراضيًا أو فعليًا، وذلك بحسب نوع الـ Cluster. يُدار كل Node بواسطة الـ [Control Plane](/docs/concepts/overview/components/#control-plane-components). قد يحتوي الـ Node على عدة Pods، وتتولى الـ Control Plane في Kubernetes جدولة الـ Pods تلقائيًا على الـ Nodes في الـ Cluster. وتأخذ الجدولة التلقائية في الحسبان الموارد المتاحة على كل Node.

كل Node في Kubernetes يشغّل على الأقل:

* [Kubelet](/docs/reference/command-line-tools-reference/kubelet/)، وهي عملية مسؤولة عن التواصل بين الـ Control Plane في Kubernetes والـ Node؛ إذ تدير الـ Pods والحاويات (containers) العاملة على الجهاز.
* بيئة تشغيل للحاويات (container runtime) (مثل [containerd](/docs/setup/production-environment/container-runtimes/#containerd) أو [CRI-O](/docs/setup/production-environment/container-runtimes/#cri-o)) المسؤولة عن سحب صورة الحاوية من سجلّ (registry)، وفكّ ضغط الحاوية، وتشغيل التطبيق.

إذا كنت تستخدم الدروس التفاعلية (interactive tutorials) عبر الإنترنت، فمن المفترض أن يكون لديك Cluster من Kubernetes يعمل ويحتوي على Node واحد.

إذا كنت تتابع على جهازك الخاص، فسيكون لديك على الأقل Node واحد يعمل كـ Control Plane، وNode عامل واحد على الأقل، أو Node واحد يجمع بين الدورين. وبحسب طريقة إنشاء الـ Cluster، قد يكون الـ Node جهازًا افتراضيًا أو فعليًا.

{{< figure src="/images/docs/module_03_nodes.svg" alt="Kubernetes Nodes" class="diagram-large" >}}

## {{% heading "objectives" %}}

* التعرّف على الـ Pods
* التعرّف على الـ Nodes
* استكشاف التطبيقات المنشورة

## {{% heading "prerequisites" %}}

{{% include "task-tutorial-prereqs.md" %}} [نشر تطبيق](/docs/tutorials/kubernetes-basics/deploy-app/deploy-interactive/)

## استكشاف تطبيقك

<!-- step1 -->

للحصول على معلومات حول موارد الـ Cluster المنشورة، يمكنك استخدام واجهة سطر الأوامر في Kubernetes، أي `kubectl`.

الاستخدام الأكثر شيوعًا هو:

```shell
kubectl get
kubectl describe
kubectl logs
kubectl exec
```

يمكنك استخدام هذه الأوامر لعرض المعلومات حول التطبيق الذي نشرته في [الوحدة السابقة](/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/).

### التحقق من إعدادات التطبيق

<!-- step2 -->

لسرد الـ Pods:

```shell
kubectl get pods
```

ناتج المثال:

```console
NAME                              READY   STATUS    RESTARTS   AGE
kubernetes-bootcamp-69f5999c46-2b7k6   1/1     Running   0          1m
```

بعد ذلك، لعرض معلومات حول الـ Pod:

```shell
kubectl describe pods
```

ناتج المثال:

```console
Name:           kubernetes-bootcamp-69f5999c46-2b7k6
Namespace:      default
Priority:       0
Node:           docker-desktop/192.168.65.3
Start Time:     Wed, 01 Apr 2020 12:31:34 -0400
Labels:         app=kubernetes-bootcamp
                pod-template-hash=69f5999c46
Annotations:     <none>
Status:         Running
IP:             10.1.0.104
IPs:
  IP:           10.1.0.104
Controlled By:  ReplicaSet/kubernetes-bootcamp-69f5999c46
Containers:
  kubernetes-bootcamp:
    Container ID:   docker://... (truncated)
    Image:          docker.io/jocatalin/kubernetes-bootcamp:v1
    Image ID:       docker.io/jocatalin/kubernetes-bootcamp@sha256:...
    Port:           8080/TCP
    Host Port:     0/TCP
    State:          Running
      Started:      Wed, 01 Apr 2020 12:31:36 -0400
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access (ro)
Conditions:
  Type              Status
  Initialized       True
  Ready             True
  ContainersReady   True
  PodScheduled      True
Volumes:
  kube-api-access:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:       BestEffort
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                 node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  5m    default-scheduler  Successfully assigned default/kubernetes-bootcamp-69f5999c46-2b7k6 to docker-desktop
  Normal  Pulling    5m    kubelet            Pulling image "docker.io/jocatalin/kubernetes-bootcamp:v1"
  Normal  Pulled     5m    kubelet            Successfully pulled image "docker.io/jocatalin/kubernetes-bootcamp:v1" in 1.234s
  Normal  Created    5m    kubelet            Created container kubernetes-bootcamp
  Normal  Started    5m    kubelet            Started container kubernetes-bootcamp
```

يُظهر ناتج أمر `kubectl describe` معلومات مفيدة حول الـ Pod، مثل عنوان IP الخاص به، والمنافذ المستخدمة، وقائمة الأحداث المتعلقة بدورة حياة الـ Pod. وهذه المعلومات مفيدة عند تصحيح المشكلات التي قد تحدث عند نشر التطبيق.

### عرض الناتج في الطرفية (terminal)

<!-- step3 -->

تذكّر أن الـ Pods تعمل على شبكة خاصة معزولة، ولذلك نحتاج إلى الوصول إليها عبر Proxy حتى نتمكن من تصحيحها والتفاعل معها. وللقيام بذلك، سنستخدم أمر `kubectl proxy` لتشغيل Proxy في **طرفية ثانية**. افتح نافذة طرفية جديدة، ونفّذ فيها:

```shell
kubectl proxy
```

الآن سنحصل مرة أخرى على اسم الـ Pod ونستعلم عن ذلك الـ Pod مباشرةً عبر الـ Proxy. للحصول على اسم الـ Pod وتخزينه في متغيّر البيئة `POD_NAME`:

```shell
export POD_NAME="$(kubectl get pods -o go-template --template '{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}')"
echo Name of the Pod: $POD_NAME
```

لعرض ناتج تطبيقنا، نفّذ طلب `curl`:

```shell
curl http://localhost:8001/api/v1/namespaces/default/pods/$POD_NAME:8080/proxy/
```

هذا الـ URL هو المسار إلى واجهة برمجة التطبيقات (API) الخاصة بالـ Pod.

{{< alert color="info" title="ملاحظة" >}}
لا نحتاج إلى تحديد اسم الحاوية، لأن لدينا حاوية واحدة فقط داخل الـ Pod.
{{< /alert >}}

### تنفيذ الأوامر على الحاوية

<!-- step4 -->

يمكننا تنفيذ الأوامر مباشرةً على الحاوية بمجرد أن يعمل الـ Pod. وللقيام بذلك، نستخدم الأمر الفرعي `exec` ونمرّر اسم الـ Pod كمعامل. لنعرض متغيّرات البيئة:

```shell
kubectl exec "$POD_NAME" -- env
```

مرة أخرى، يجدر ذكر أن اسم الحاوية نفسه يمكن حذفه لأن لدينا حاوية واحدة فقط في الـ Pod.

بعد ذلك، لنبدأ جلسة bash في حاوية الـ Pod:

```shell
kubectl exec -ti $POD_NAME -- bash
```

لدينا الآن وحدة تحكّم (console) مفتوحة على الحاوية التي يعمل فيها تطبيق NodeJS الخاص بنا. الشيفرة المصدرية للتطبيق موجودة في ملف `server.js`:

```shell
cat server.js
```

يمكنك التحقق من أن التطبيق يعمل بتنفيذ أمر curl:

```shell
curl http://localhost:8080
```

{{< alert color="info" title="ملاحظة" >}}
استخدمنا هنا `localhost` لأننا نفّذنا الأمر داخل Pod الخاص بـ NodeJS. إذا تعذّر عليك الاتصال بـ `localhost:8080`، فتحقق من أنك نفّذت أمر `kubectl exec` وأنك تشغّل الأمر من داخل الـ Pod.
{{< /alert >}}

لإغلاق اتصال الحاوية، اكتب `exit`.

```shell
exit
```

### عرض سجلات الـ Pod

<!-- step5 -->

أي شيء يطبعه التطبيق على `STDOUT` يصبح سجلًّا للحاوية داخل الـ Pod. يمكننا استرداد هذه السجلات باستخدام أمر `kubectl logs`:

```shell
kubectl logs "$POD_NAME"
```

ناتج المثال:

```console
Kubernetes Bootcamp App Started At: 2020-04-01T16:31:36.540Z | Running On:  kubernetes-bootcamp-69f5999c46-2b7k6
Running On: kubernetes-bootcamp-69f5999c46-2b7k6 | Total Requests: 1 | App Uptime: 1.234s | Log Time: 2020-04-01T16:32:00.000Z
```

{{< alert color="info" title="ملاحظة" >}}
لم نحدد اسم الحاوية، لأن لدينا حاوية واحدة فقط في الـ Pod.
{{< /alert >}}

## استكشاف الـ Nodes

<!-- step6 -->

لعرض الـ Nodes في الـ Cluster:

```shell
kubectl get nodes
```

ناتج المثال:

```console
NAME             STATUS   ROLES           AGE   VERSION
docker-desktop   Ready    control-plane   5m    v1.35.0
```

بعد ذلك، لعرض معلومات حول الـ Node:

```shell
kubectl describe nodes
```

ناتج المثال:

```console
Name:               docker-desktop
Roles:              control-plane
Labels:             beta.kubernetes.io/arch=amd64
                    beta.kubernetes.io/os=linux
                    kubernetes.io/arch=amd64
                    kubernetes.io/hostname=docker-desktop
                    kubernetes.io/os=linux
                    node-role.kubernetes.io/control-plane=
                    node.kubernetes.io/exclude-from-external-load-balancers=
Annotations:        kubeadm.alpha.kubernetes.io/cri-socket: unix:///var/run/docker.sock
                    node.alpha.kubernetes.io/ttl: 0
                    volumes.kubernetes.io/controller-managed-annotations: true
CreationTimestamp:  Wed, 01 Apr 2020 12:30:00 -0400
Taints:             node-role.kubernetes.io/control-plane:NoSchedule
Unschedulable:      false
Lease:
  HolderIdentity:  docker-desktop
  AcquireTime:     Wed, 01 Apr 2020 12:31:00 -0400
  RenewTime:       Wed, 01 Apr 2020 12:31:40 -0400
Conditions:
  Type             Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----             ------  -----------------                 ------------------                ------                       -------
  MemoryPressure   False   Wed, 01 Apr 2020 12:31:40 -0400   Wed, 01 Apr 2020 12:31:40 -0400   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure     False   Wed, 01 Apr 2020 12:31:40 -0400   Wed, 01 Apr 2020 12:31:40 -0400   KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure      False   Wed, 01 Apr 2020 12:31:40 -0400   Wed, 01 Apr 2020 12:31:40 -0400   KubeletHasSufficientPID      kubelet has no remaining pid available
  Ready            True    Wed, 01 Apr 2020 12:28:40 -0400   Wed, 01 Apr 2020 12:31:40 -0400   KubeletReady                 kubelet is posting ready status. AppArmor enabled
Addresses:
  InternalIP:  192.168.65.3
  Hostname:    docker-desktop
Capacity:
  cpu:                16
  ephemeral-storage:  19394872Ki
  hugepages-1Gi:      0
  hugepages-2Mi:      9984Ki
  memory:             8118016Ki
  pods:               15
Allocatable:
  cpu:                16
  ephemeral-storage:  17887995672
  hugepages-1Gi:      0
  hugepages-2Mi:  9984Ki
  memory: 8118016Ki
  pods:               15
System Info:
  Machine ID:                 7f8a9c2b4d5e6f7a8b9c0d1e2f3a4b5c
  System UUID:                7F8A9C2B-4D5E-6F7A-8B9C-0D1E2F3A4B5C
  Boot ID:                    9a8b7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d
  Kernel Version:             5.4.0-linuxkit
  OS Image:                   Docker Desktop
  Operating System:           linux
  Architecture:               amd64
  Container Runtime Version:  docker://20.10.12
  Kubelet Version:            v1.35.0
  Kubelet Proxy Version:      v1.35.0
Non-terminated Pods:          (1 in total)
  Namespace                   Name                                     CPU Requests  CPU Limits  Memory Requests  Memory Limits  AGE
  ---------                   ----                                     ------------  ----------  ---------------  -------------  ---
  default                     kubernetes-bootcamp-69f5999c46-2b7k6  0 (0%)        0 (0%)      0 (0%)           0 (0%)        5m
Allocated resources:
  (Total limits may be over 100 percent, i.e. overcommitted.)
  Resource           Requests     Limits
  --------           --------     -----
    cpu               0 (0%)       0 (0%)
  memory            0 (0%)       0 (0%)
  ephemeral-storage  0 (0%)       0 (0%)
  hugepages-1Gi      0 (0%)       0 (0%)
  hugepages-2Mi      0 (0%)       0 (0%)
Events:                      <none>
```

## {{% heading "whatsnext" %}}

<!-- step7 -->

* [إتاحة تطبيقك للعموم](/docs/tutorials/kubernetes-basics/expose/expose-intro/)
