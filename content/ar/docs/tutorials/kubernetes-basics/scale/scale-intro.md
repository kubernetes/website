---
title: تشغيل عدة نسخ من تطبيقك
weight: 10
---

## {{% heading "objectives" %}}

* تحجيم تطبيق موجود يدويًا باستخدام kubectl.

## {{% heading "prerequisites" %}}

تستخدم أوامر الغلاف (shell commands) الواردة في هذا البرنامج التعليمي صيغة POSIX، وهي صيغة تدعمها أغلفة الأوامر الافتراضية في معظم أنظمة Linux وmacOS (مثل bash أو zsh أو sh). أما بالنسبة لمستخدمي نظام Windows، فيجب عليهم استخدام غلاف متوافق مع معايير POSIX — مثل [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/install) أو [Git Bash](https://gitforwindows.org/) — لتنفيذ هذه الأوامر كما هي مكتوبة. تجدر الإشارة إلى أن الأوامر التي تستخدم `export` أو `$()` أو صيغًا مشابهة **غير** متوافقة مع PowerShell أو Windows Command Prompt.

## تحجيم تطبيق

{{% alert %}}
_يمكنك من البداية إنشاء كائن نشر (Deployment) بعدة نسخ باستخدام المعامل --replicas مع الأمر kubectl create deployment._
{{% /alert %}}

أنشأنا سابقًا [كائن نشر](/docs/concepts/workloads/controllers/deployment/)، ثم أتحناه للعموم عبر [خدمة](/docs/concepts/services-networking/service/). وقد أنشأ كائن النشر حجيرة واحدة فقط لتشغيل تطبيقنا. وعندما تزداد حركة البيانات، سنحتاج إلى تحجيم التطبيق لمواكبة طلب المستخدمين.

إذا لم تكن قد أكملت الأقسام السابقة، فابدأ من [استخدام مينيكيوب لإنشاء عنقود](/docs/tutorials/kubernetes-basics/create-cluster/cluster-intro/).

يتم _التحجيم_ من خلال تغيير عدد النسخ المتماثلة (replicas) في كائن النشر.

{{< alert color="info" title="ملاحظة" >}}
إذا كنت تجرّب هذا بعد [القسم السابق](/docs/tutorials/kubernetes-basics/expose/expose-intro/)، فربما تكون قد حذفت الخدمة التي أنشأتها، أو أنشأت خدمة من النوع `type: NodePort`. يفترض هذا القسم وجود خدمة من النوع `type: LoadBalancer` لكائن النشر kubernetes-bootcamp.

إذا _لم_ تحذف الخدمة التي أنشأتها في [القسم السابق](/docs/tutorials/kubernetes-basics/expose/expose-intro)، فاحذفها أولًا، ثم شغّل الأمر التالي لإنشاء خدمة جديدة تكون قيمة `type` فيها `LoadBalancer`:

```shell
kubectl expose deployment/kubernetes-bootcamp --type="LoadBalancer" --port 8080
```
{{< /alert >}}

## نظرة عامة على التحجيم

<!-- animation -->
{{< tutorials/carousel id="myCarousel" interval="3000" >}}
  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_05_scaling1.svg"
      active="true" >}}

  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_05_scaling2.svg" >}}
{{< /tutorials/carousel >}}

{{% alert %}}
_يتم التحجيم من خلال تغيير عدد النسخ المتماثلة في كائن النشر._
{{% /alert %}}

تضمن زيادة حجم كائن النشر إنشاء حجيرات جديدة وجدولتها على عُقد تتوفر فيها الموارد. ويزيد التحجيم عدد الحجيرات للوصول إلى الحالة المرغوبة الجديدة. يدعم كوبيرنيتيس أيضًا [التوسع الآلي](/docs/concepts/workloads/autoscaling/) للحجيرات، لكنه خارج نطاق هذا البرنامج التعليمي. ويمكن أيضًا التحجيم إلى الصفر، وسيؤدي ذلك إلى إنهاء جميع حجيرات كائن النشر المحدد.

يتطلب تشغيل عدة نسخ من التطبيق وسيلة لتوزيع حركة البيانات عليها جميعًا. وتحتوي الخدمات على موزع حمل مدمج يوزع حركة بيانات الشبكة على جميع حجيرات كائن النشر المتاح. وتراقب الخدمات باستمرار الحجيرات قيد التشغيل باستخدام نقاط النهاية (endpoints)، لضمان إرسال حركة البيانات إلى الحجيرات المتاحة فقط.

عند تشغيل عدة نسخ من التطبيق، يمكنك إجراء تحديثات تدريجية دون أي توقف عن العمل. وسنتناول ذلك في القسم التالي من البرنامج التعليمي. والآن، لننتقل إلى الطرفية ونحجّم تطبيقنا.

### تحجيم كائن النشر

لعرض قائمة كائنات النشر لديك، استخدم الأمر الفرعي `get deployments`:

```shell
kubectl get deployments
```

ينبغي أن يكون الناتج مشابهًا لما يلي:

```
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
kubernetes-bootcamp   1/1     1            1           11m
```

ينبغي أن تكون لدينا حجيرة واحدة. وإذا لم يكن الأمر كذلك، فشغّل الأمر مرة أخرى. يعرض الناتج ما يلي:

* يعرض _NAME_ أسماء كائنات النشر في العنقود.
* يعرض _READY_ نسبة النسخ المتماثلة الجاهزة إلى المرغوبة (READY/DESIRED).
* يعرض _UP-TO-DATE_ عدد النسخ المتماثلة التي حُدِّثت لتحقيق الحالة المرغوبة.
* يعرض _AVAILABLE_ عدد النسخ المتماثلة من التطبيق المتاحة لمستخدميك.
* يعرض _AGE_ المدة التي مضت على تشغيل التطبيق.

لعرض مجموعة النسخ المتماثلة (ReplicaSet) التي أنشأها كائن النشر، شغّل:

```shell
kubectl get rs
```

لاحظ أن اسم مجموعة النسخ المتماثلة يكون دائمًا بالتنسيق <nobr dir="ltr">[DEPLOYMENT-NAME]-[RANDOM-STRING]</nobr>. وتُولَّد السلسلة العشوائية عشوائيًا باستخدام pod-template-hash كبذرة للتوليد.

في هذا الناتج عمودان مهمان:

* يعرض _DESIRED_ العدد المرغوب من النسخ المتماثلة للتطبيق، وهو العدد الذي تحدده عند إنشاء كائن النشر. وهذه هي الحالة المرغوبة.
* يعرض _CURRENT_ عدد النسخ المتماثلة قيد التشغيل حاليًا.

بعد ذلك، لنحجّم كائن النشر إلى 4 نسخ متماثلة. سنستخدم الأمر `kubectl scale`، متبوعًا بنوع كائن النشر واسمه وعدد النسخ المرغوب:

```shell
kubectl scale deployments/kubernetes-bootcamp --replicas=4
```

لعرض قائمة كائنات النشر لديك مرة أخرى، استخدم `get deployments`:

```shell
kubectl get deployments
```

طُبِّق التغيير، وأصبحت لدينا 4 نسخ متاحة من التطبيق. بعد ذلك، لنتحقق مما إذا كان عدد الحجيرات قد تغيّر:

```shell
kubectl get pods -o wide
```

توجد الآن 4 حجيرات بعناوين IP مختلفة. وقد سُجِّل التغيير في سجل أحداث كائن النشر. وللتحقق من ذلك، استخدم الأمر الفرعي `describe`:

```shell
kubectl describe deployments/kubernetes-bootcamp
```

يمكنك أيضًا أن ترى في ناتج هذا الأمر أن هناك 4 نسخ متماثلة الآن.

### توزيع الحمل

لنتحقق من أن الخدمة توزّع حمل حركة البيانات. ولمعرفة عنوان IP والمنفذ المتاحين، يمكننا استخدام `describe service` كما تعلمنا في الجزء السابق من البرنامج التعليمي:

```shell
kubectl describe services/kubernetes-bootcamp
```

أنشئ متغير بيئة باسم NODE_PORT يحمل قيمة منفذ العُقدة:

```shell
export NODE_PORT="$(kubectl get services/kubernetes-bootcamp -o go-template='{{(index .spec.ports 0).nodePort}}')"
echo NODE_PORT=$NODE_PORT
```

بعد ذلك، سننفّذ الأمر `curl` على عنوان IP والمنفذ المتاحين. نفّذ الأمر عدة مرات:

```shell
curl http://"$(minikube ip):$NODE_PORT"
```

نصل إلى حجيرة مختلفة مع كل طلب. وهذا يوضح أن توزيع الحمل يعمل.

ينبغي أن يكون الناتج مشابهًا لما يلي:

```
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-644c5687f4-wp67j | v=1
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-644c5687f4-hs9dj | v=1
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-644c5687f4-4hjvf | v=1
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-644c5687f4-wp67j | v=1
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-644c5687f4-4hjvf | v=1
```

{{< alert color="info" title="ملاحظة" >}}
إذا كنت تشغّل مينيكيوب مع Docker Desktop كمشغّل للحاويات (container driver)، فستحتاج إلى نفق مينيكيوب (minikube tunnel). ويرجع ذلك إلى أن الحاويات داخل Docker Desktop معزولة عن حاسوبك المضيف.

في نافذة طرفية منفصلة، نفّذ:

```shell
minikube service kubernetes-bootcamp --url
```

يبدو الناتج كما يلي:

```
http://127.0.0.1:51082
!  Because you are using a Docker driver on darwin, the terminal needs to be open to run it.
```

ثم استخدم عنوان URL المعطى للوصول إلى التطبيق:

```shell
curl 127.0.0.1:51082
```
{{< /alert >}}

### تقليص الحجم

لتقليص حجم كائن النشر إلى نسختين متماثلتين، شغّل الأمر الفرعي `scale` مرة أخرى:

```shell
kubectl scale deployments/kubernetes-bootcamp --replicas=2
```

اعرض قائمة كائنات النشر للتحقق من تطبيق التغيير باستخدام الأمر الفرعي `get deployments`:

```shell
kubectl get deployments
```

انخفض عدد النسخ المتماثلة إلى 2. اعرض قائمة الحجيرات باستخدام `get pods`:

```shell
kubectl get pods -o wide
```

يؤكد هذا أنه تم إنهاء حجيرتين.

## {{% heading "whatsnext" %}}

* البرنامج التعليمي [إجراء تحديث تدريجي](/docs/tutorials/kubernetes-basics/update/update-intro/).
* تعرَّف على المزيد حول [مجموعة النسخ المتماثلة](/docs/concepts/workloads/controllers/replicaset/).
* تعرَّف على المزيد حول [التوسع الآلي](/docs/concepts/workloads/autoscaling/).
