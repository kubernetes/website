---
title: إجراء تحديث تدريجي
weight: 10
---

## {{% heading "objectives" %}}

إجراء تحديث تدريجي باستخدام kubectl.

## {{% heading "prerequisites" %}}

تستخدم أوامر الغلاف (shell commands) الواردة في هذا البرنامج التعليمي صيغة POSIX، وهي صيغة تدعمها أغلفة الأوامر الافتراضية في معظم أنظمة Linux وmacOS (مثل bash أو zsh أو sh). أما بالنسبة لمستخدمي نظام Windows، فيجب عليهم استخدام غلاف متوافق مع معايير POSIX — مثل [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/install) أو [Git Bash](https://gitforwindows.org/) — لتنفيذ هذه الأوامر كما هي مكتوبة. تجدر الإشارة إلى أن الأوامر التي تستخدم `export` أو `$()` أو صيغًا مشابهة **غير** متوافقة مع PowerShell أو Windows Command Prompt.


## تحديث تطبيق

{{% alert %}}
_تتيح التحديثات التدريجية تحديث كائنات النشر (Deployments) دون أي توقف عن العمل، وذلك باستبدال نسخ الحجيرات بأخرى جديدة على نحو تدريجي._
{{% /alert %}}

يتوقع المستخدمون أن تكون التطبيقات متاحة طوال الوقت، ويُتوقع من المطورين نشر إصدارات جديدة منها عدة مرات في اليوم. ويتحقق ذلك في كوبيرنيتيس من خلال التحديثات التدريجية. يتيح **التحديث التدريجي** (rolling update) تحديث كائن النشر دون أي توقف عن العمل، إذ يستبدل الحجيرات الحالية بأخرى جديدة على نحو تدريجي. وتُجدوَل الحجيرات الجديدة على عُقد تتوفر فيها الموارد، وينتظر كوبيرنيتيس بدء تشغيل هذه الحجيرات الجديدة قبل إزالة الحجيرات القديمة.

في الوحدة السابقة، قمنا بتحجيم تطبيقنا لتشغيل عدة نسخ منه. وهذا شرط لإجراء التحديثات دون التأثير في توافر التطبيق. افتراضيًا، يكون الحد الأقصى لعدد الحجيرات التي يمكن أن تكون غير متاحة أثناء التحديث، والحد الأقصى لعدد الحجيرات الجديدة التي يمكن إنشاؤها، حجيرة واحدة. ويمكن ضبط كلا الخيارين إما كأعداد أو كنسب مئوية (من الحجيرات). وفي كوبيرنيتيس، يُحفظ لكل تحديث رقم إصدار، ويمكن التراجع عن أي تحديث لكائن النشر والعودة إلى إصدار سابق (مستقر).

## نظرة عامة على التحديثات التدريجية

<!-- animation -->
{{< tutorials/carousel id="myCarousel" interval="3000" >}}
  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates1.svg"
      active="true" >}}

  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates2.svg" >}}

  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates3.svg" >}}

  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates4.svg" >}}
{{< /tutorials/carousel >}}

{{% alert %}}
إذا كان كائن النشر متاحًا للعموم، فسترسل الخدمة حركة البيانات فقط إلى الحجيرات القادرة على معالجة الطلبات.  
ويضمن ذلك استمرار وصول المستخدمين إلى التطبيق أثناء التحديث.
{{% /alert %}}

أثناء التحديث التدريجي، يحافظ هذا السلوك على توافر التطبيق من خلال توجيه حركة البيانات فقط إلى الحجيرات التي تخدم الطلبات.
وتتيح التحديثات التدريجية الإجراءات التالية:

* نقل التطبيق من بيئة إلى أخرى (عبر تحديثات صورة الحاوية)
* التراجع إلى إصدارات سابقة
* التكامل المستمر والتسليم المستمر للتطبيقات دون أي توقف عن العمل

في البرنامج التعليمي التفاعلي التالي، سنحدّث تطبيقنا إلى إصدار جديد، وسنُجري أيضًا عملية تراجع.

### تحديث إصدار التطبيق

لعرض قائمة كائنات النشر لديك، شغّل الأمر الفرعي `get deployments`:

```shell
kubectl get deployments
```

لعرض قائمة الحجيرات قيد التشغيل، شغّل الأمر الفرعي `get pods`:

```shell
kubectl get pods
```

لعرض الإصدار الحالي لصورة التطبيق، شغّل الأمر الفرعي `describe pods` وابحث عن الحقل `Image`:

```shell
kubectl describe pods
```

لتحديث صورة التطبيق إلى الإصدار 2، استخدم الأمر الفرعي `set image`، متبوعًا باسم كائن النشر وإصدار الصورة الجديد:

```shell
kubectl set image deployments/kubernetes-bootcamp kubernetes-bootcamp=docker.io/jocatalin/kubernetes-bootcamp:v2
```

أبلغ هذا الأمر كائن النشر باستخدام صورة مختلفة لتطبيقك، وبدأ تحديثًا تدريجيًا. تحقق من حالة الحجيرات الجديدة، وشاهد إنهاء الحجيرة القديمة باستخدام الأمر الفرعي `get pods`:

```shell
kubectl get pods
```

### التحقق من التحديث

أولًا، تحقق من أن الخدمة قيد التشغيل، فربما تكون قد حذفتها في خطوة سابقة من البرنامج التعليمي. وللتحقق، شغّل `describe services/kubernetes-bootcamp`. وإذا لم تكن الخدمة موجودة، فيمكنك إنشاؤها مجددًا باستخدام:

```shell
kubectl expose deployment/kubernetes-bootcamp --type="NodePort" --port 8080
```

أنشئ متغير بيئة باسم `NODE_PORT` يحمل قيمة منفذ العُقدة المخصَّص:

```shell
export NODE_PORT="$(kubectl get services/kubernetes-bootcamp -o go-template='{{(index .spec.ports 0).nodePort}}')"
echo "NODE_PORT=$NODE_PORT"
```

بعد ذلك، نفّذ الأمر `curl` على عنوان IP والمنفذ المتاحين:

```shell
curl http://"$(minikube ip):$NODE_PORT"
```

في كل مرة تشغّل فيها الأمر `curl`، ستصل إلى حجيرة مختلفة. لاحظ أن جميع الحجيرات تشغّل الآن أحدث إصدار (`v2`).

يمكنك أيضًا تأكيد التحديث بتشغيل الأمر الفرعي `rollout status`:

```shell
kubectl rollout status deployments/kubernetes-bootcamp
```

لعرض الإصدار الحالي لصورة التطبيق، شغّل الأمر الفرعي describe pods:

```shell
kubectl describe pods
```

في الحقل `Image` من الناتج، تحقق من أنك تشغّل أحدث إصدار من الصورة (`v2`).

### التراجع عن التحديث

لنُجرِ تحديثًا آخر، ونحاول نشر صورة تحمل الوسم `v10`:

```shell
kubectl set image deployments/kubernetes-bootcamp kubernetes-bootcamp=gcr.io/google-samples/kubernetes-bootcamp:v10
```

استخدم `get deployments` لعرض حالة كائن النشر:

```shell
kubectl get deployments
```

لاحظ أن الناتج لا يعرض العدد المرغوب من الحجيرات المتاحة. شغّل الأمر الفرعي `get pods` لعرض قائمة جميع الحجيرات:

```shell
kubectl get pods
```

لاحظ أن حالة بعض الحجيرات هي `ImagePullBackOff`.

للحصول على مزيد من التفاصيل حول المشكلة، شغّل الأمر الفرعي `describe pods` مع الخيار `--show-events`:

```shell
kubectl describe pods --show-events=true
```

في القسم `Events` من ناتج الحجيرات المتأثرة، لاحظ أن إصدار الصورة `v10` غير موجود في المستودع.

للتراجع بكائن النشر إلى آخر إصدار يعمل لديك، استخدم الأمر الفرعي `rollout undo`:

```shell
kubectl rollout undo deployments/kubernetes-bootcamp
```

يعيد الأمر `rollout undo` كائن النشر إلى الحالة السابقة المعروفة (الإصدار `v2` من الصورة). ولأن لكل تحديث رقم إصدار محفوظًا، يمكنك العودة إلى أي حالة سابقة معروفة لكائن النشر.

استخدم الأمر الفرعي `get pods` لعرض قائمة الحجيرات مرة أخرى:

```shell
kubectl get pods
```

للتحقق من الصورة المنشورة على الحجيرات قيد التشغيل، استخدم الأمر الفرعي `describe pods`:

```shell
kubectl describe pods
```

يستخدم كائن النشر الآن مجددًا إصدارًا مستقرًا من التطبيق (`v2`). لقد نجحت عملية التراجع.

تذكّر تنظيف عنقودك المحلي.

```shell
kubectl delete deployments/kubernetes-bootcamp services/kubernetes-bootcamp
```

## {{% heading "whatsnext" %}}

* تعرَّف على المزيد حول [كائنات النشر](/docs/concepts/workloads/controllers/deployment/).
