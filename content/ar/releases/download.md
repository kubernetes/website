---
title: تنزيل كوبيرنيتيس
type: docs
---

يُصدر كوبيرنيتيس ملفات ثنائية لكل مكوّن، إضافة إلى مجموعة قياسية من تطبيقات
العميل لتهيئة عنقود أو التفاعل معه. ويمكن لمكوّنات مثل خادم واجهة برمجة
التطبيقات (API server) أن تعمل داخل صور حاويات ضمن عنقود. وتُصدر هذه
المكوّنات أيضًا في صور حاويات ضمن عملية الإصدار الرسمية. وتتوفر جميع
الملفات الثنائية وصور الحاويات لأنظمة تشغيل متعددة ومعماريات عتاد متعددة.

### kubectl

<!-- overview -->

تتيح لك أداة سطر أوامر كوبيرنيتيس، [kubectl](/docs/reference/kubectl/kubectl/)،
تشغيل الأوامر على عناقيد كوبيرنيتيس.

يمكنك استخدام kubectl لنشر التطبيقات وفحص موارد العنقود وإدارتها
وعرض السجلات. لمزيد من المعلومات، بما في ذلك قائمة كاملة بعمليات kubectl،
راجع [وثائق مرجع `kubectl`](/docs/reference/kubectl/).

يمكن تثبيت kubectl على مجموعة متنوعة من منصات لينكس وmacOS وWindows.
ابحث عن نظام التشغيل المفضّل لديك أدناه.

- [تثبيت kubectl على لينكس](/docs/tasks/tools/install-kubectl-linux)
- [تثبيت kubectl على macOS](/docs/tasks/tools/install-kubectl-macos)
- [تثبيت kubectl على Windows](/docs/tasks/tools/install-kubectl-windows)

## صور الحاويات

تُنشر جميع صور حاويات كوبيرنيتيس في سجلّ صور الحاويات
`registry.k8s.io`.

| صورة الحاوية                                                              | المعماريات المدعومة             |
| ------------------------------------------------------------------------- | --------------------------------- |
| registry.k8s.io/kube-apiserver:v{{< skew currentPatchVersion >}}          | amd64, arm, arm64, ppc64le, s390x |
| registry.k8s.io/kube-controller-manager:v{{< skew currentPatchVersion >}} | amd64, arm, arm64, ppc64le, s390x |
| registry.k8s.io/kube-proxy:v{{< skew currentPatchVersion >}}              | amd64, arm, arm64, ppc64le, s390x |
| registry.k8s.io/kube-scheduler:v{{< skew currentPatchVersion >}}          | amd64, arm, arm64, ppc64le, s390x |
| registry.k8s.io/conformance:v{{< skew currentPatchVersion >}}             | amd64, arm, arm64, ppc64le, s390x |

### معماريات صور الحاويات

تتوفر جميع صور الحاويات لمعماريات متعددة، بينما ينبغي أن يختار وقت تشغيل
الحاوية الصورة الصحيحة بناءً على المنصة الأساسية. ومن الممكن أيضًا سحب
صورة لمعمارية مخصصة بإضافة لاحقة إلى اسم صورة الحاوية، على سبيل المثال
`registry.k8s.io/kube-apiserver-arm64:v{{< skew currentPatchVersion >}}`.

### توقيعات صور الحاويات

{{< feature-state for_k8s_version="v1.26" state="beta" >}}

بالنسبة إلى كوبيرنيتيس {{< param "version" >}}،
تُوقَّع صور الحاويات باستخدام توقيعات [sigstore](https://sigstore.dev):

ينشر مشروع كوبيرنيتيس قائمة بصور حاويات كوبيرنيتيس الموقَّعة
بتنسيق [SPDX 2.3](https://spdx.dev/specifications/).
ويمكنك جلب تلك القائمة باستخدام:

```shell
curl -Ls "https://sbom.k8s.io/$(curl -Ls https://dl.k8s.io/release/stable.txt)/release" | grep "SPDXID: SPDXRef-Package-registry.k8s.io" |  grep -v sha256 | cut -d- -f3- | sed 's/-/\\//' | sed 's/-v1/:v1/'
```

للتحقق يدويًا من صور حاويات مكوّنات كوبيرنيتيس الأساسية الموقَّعة، راجع
[التحقق من العناصر الموقَّعة لصور الحاويات](/docs/tasks/administer-cluster/verify-signed-artifacts).

إذا سحبت صورة حاوية لمعمارية محددة، تُوقَّع الصورة ذات المعمارية الواحدة
بالطريقة نفسها التي تُوقَّع بها قوائم بيان المعماريات المتعددة.

## الملفات الثنائية

{{< release-binaries >}}
