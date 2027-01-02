---
reviewers:
- dchen1107
- egernst
- tallclair
title: पॉड ओवरहेड
content_type: concept
weight: 30
---

<!-- overview -->

{{< feature-state for_k8s_version="v1.24" state="stable" >}}

जब आप किसी नोड पर पॉड चलाते हैं, तो पॉड के अंदर मौजूद कंटेनरों को चलाने के लिए ज़रूरी संसाधनों के
अलावा, खुद पॉड को चलाने में भी सिस्टम के कुछ संसाधन लगते हैं।
कुबेरनेट्स में _पॉड ओवरहेड_ की मदद से कंटेनरों के संसाधन अनुरोधों (requests) और सीमाओं (limits)
के साथ-साथ पॉड के बुनियादी ढाँचे के लिए ज़रूरी इन अतिरिक्त संसाधनों का भी हिसाब रखा जाता है।

<!-- body -->

कुबेरनेट्स में [एडमिशन](/docs/reference/access-authn-authz/extensible-admission-controllers/#what-are-admission-webhooks)
के समय पॉड का ओवरहेड तय होता है। इसका मान पॉड की
[RuntimeClass](/docs/concepts/containers/runtime-class/) में परिभाषित ओवरहेड के अनुसार तय किया जाता है।

पॉड की शेड्यूलिंग करते समय उसके [संसाधन अनुरोधों](/docs/concepts/configuration/manage-resources-containers/)
में पॉड का ओवरहेड भी जोड़ा जाता है। ये अनुरोध पॉड के स्तर पर `spec.resources` में दिए जा सकते हैं
या सभी कंटेनरों के अनुरोधों को जोड़कर निकाले जा सकते हैं। इसी तरह, क्यूबलेट पॉड के cgroup का आकार
तय करते समय और यह निर्धारित करते समय भी ओवरहेड को ध्यान में रखता है कि किन पॉड्स को पहले हटाया जाए।

## पॉड ओवरहेड कॉन्फ़िगर करना {#set-up}

सुनिश्चित करें कि आप ऐसी `RuntimeClass` का उपयोग कर रहे हैं जिसमें `overhead` फ़ील्ड परिभाषित हो।

## उपयोग का उदाहरण {#usage-example}

पॉड ओवरहेड का उपयोग करने के लिए आपको ऐसी RuntimeClass चाहिए जिसमें `overhead` फ़ील्ड परिभाषित हो।
उदाहरण के लिए, वर्चुअलाइज़ेशन पर आधारित कंटेनर रनटाइम के लिए आप नीचे दी गई RuntimeClass का उपयोग कर सकते हैं।
इस उदाहरण में Kata Containers के साथ Firecracker वर्चुअल मशीन मॉनिटर का उपयोग किया गया है।
वर्चुअल मशीन और गेस्ट ऑपरेटिंग सिस्टम के लिए इस रनटाइम को हर पॉड पर लगभग 120 MiB मेमोरी की ज़रूरत होती है।

```yaml
# You need to change this example to match the actual runtime name, and per-Pod
# resource overhead, that the container runtime is adding in your cluster.
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: kata-fc
handler: kata-fc
overhead:
  podFixed:
    memory: "120Mi"
    cpu: "250m"
```

जिन वर्कलोड में `kata-fc` RuntimeClass हैंडलर का उपयोग होता है, उनके लिए संसाधन कोटे की गणना करते समय,
पॉड को किसी नोड पर शेड्यूल करते समय और पॉड के cgroup का आकार तय करते समय मेमोरी और CPU,
दोनों के ओवरहेड को ध्यान में रखा जाता है।

उदाहरण के लिए, मान लें कि आप नीचे दिया गया `test-pod` वर्कलोड चलाते हैं।

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  runtimeClassName: kata-fc
  containers:
  - name: busybox-ctr
    image: busybox:1.28
    stdin: true
    tty: true
    resources:
      limits:
        cpu: 500m
        memory: 100Mi
  - name: nginx-ctr
    image: nginx
    resources:
      limits:
        cpu: 1500m
        memory: 100Mi
```

{{< note >}}
यदि पॉड की परिभाषा में केवल `limits` दिए गए हैं, तो इस उदाहरण में `requests` के मान भी
संबंधित `limits` के बराबर हो जाते हैं।
{{< /note >}}

एडमिशन के समय RuntimeClass [एडमिशन कंट्रोलर](/docs/reference/access-authn-authz/admission-controllers/)
वर्कलोड के PodSpec में RuntimeClass के अनुसार `overhead` फ़ील्ड जोड़ता है।
यदि PodSpec में यह फ़ील्ड पहले से परिभाषित है, तो पॉड को अस्वीकार कर दिया जाता है।
इस उदाहरण में केवल RuntimeClass का नाम दिया गया है, इसलिए एडमिशन कंट्रोलर पॉड में `overhead` जोड़ता है।

RuntimeClass एडमिशन कंट्रोलर के बदलाव करने के बाद, आप पॉड के ओवरहेड का नया मान इस तरह देख सकते हैं।

```bash
kubectl get pod test-pod -o jsonpath='{.spec.overhead}'
```

आउटपुट इस प्रकार है।

```
map[cpu:250m memory:120Mi]
```

यदि [ResourceQuota](/docs/concepts/policy/resource-quotas/) परिभाषित है, तो कोटे की गणना में
पॉड के संसाधन अनुरोधों के साथ `overhead` फ़ील्ड का मान भी शामिल होता है। ये अनुरोध पॉड के स्तर पर
दिए गए हो सकते हैं या सभी कंटेनरों के अनुरोधों का योग हो सकते हैं।

जब kube-scheduler किसी नए पॉड के लिए नोड चुनता है, तो वह पॉड के संसाधन अनुरोधों और उसके
`overhead`, दोनों को ध्यान में रखता है। अनुरोध पॉड के स्तर पर दिए गए हो सकते हैं या सभी कंटेनरों
के अनुरोधों का योग हो सकते हैं। इस उदाहरण में शेड्यूलर अनुरोधों और ओवरहेड को जोड़कर ऐसा नोड
खोजता है जिस पर 2.25 CPU और 320 MiB मेमोरी उपलब्ध हो।

पॉड को किसी नोड पर शेड्यूल करने के बाद, उस नोड का क्यूबलेट पॉड के लिए एक नया {{< glossary_tooltip
text="cgroup" term_id="cgroup" >}} बनाता है। कंटेनर रनटाइम इसी पॉड में कंटेनर बनाता है।

यदि किसी संसाधन की सीमा पॉड के स्तर पर या हर कंटेनर के लिए अलग-अलग तय की गई है
(Guaranteed QoS या सीमाओं के साथ Burstable QoS), तो क्यूबलेट पॉड के cgroup में उस संसाधन की
अधिकतम सीमा तय करता है। cgroup v1 में CPU के लिए `cpu.cfs_quota_us` और मेमोरी के लिए
`memory.limit_in_bytes` का उपयोग होता है। cgroup v2 में इनके लिए क्रमशः `cpu.max` और `memory.max`
का उपयोग होता है। अधिकतम सीमा तय करने के लिए क्यूबलेट PodSpec में परिभाषित `overhead` को
पॉड की संसाधन सीमा में जोड़ता है। यह संसाधन सीमा पॉड के स्तर पर दी गई सीमा या सभी कंटेनरों की सीमाओं का योग होती है।

यदि पॉड की QoS क्लास Guaranteed या Burstable है, तो क्यूबलेट CPU के लिए `cpu.shares`
(cgroup v2 में `cpu.weight`) का मान तय करता है। इसके लिए वह पॉड के CPU अनुरोध में PodSpec में
परिभाषित `overhead` जोड़ता है। CPU अनुरोध पॉड के स्तर पर दिया गया अनुरोध या सभी कंटेनरों के
CPU अनुरोधों का योग होता है।

हमारे उदाहरण में कंटेनरों के संसाधन अनुरोध उनकी सीमाओं के बराबर हैं। इन सीमाओं को इस तरह देखें।

```bash
kubectl get pod test-pod -o jsonpath='{.spec.containers[*].resources.limits}'
```

दोनों कंटेनरों के अनुरोधों का कुल योग 2000m CPU और 200 MiB मेमोरी है।

```
map[cpu: 500m memory:100Mi] map[cpu:1500m memory:100Mi]
```

अब इन मानों की तुलना नोड पर दिखने वाले मानों से करें।

```bash
kubectl describe node | grep test-pod -B2
```

आउटपुट में 2250m CPU और 320 MiB मेमोरी के अनुरोध दिखते हैं। इनमें पॉड का ओवरहेड भी शामिल है।

```
  Namespace    Name       CPU Requests  CPU Limits   Memory Requests  Memory Limits  AGE
  ---------    ----       ------------  ----------   ---------------  -------------  ---
  default      test-pod   2250m (56%)   2250m (56%)  320Mi (1%)       320Mi (1%)     36m
```

## पॉड के cgroup की सीमाओं की जाँच करना {#verify-pod-cgroup-limits}

जिस नोड पर वर्कलोड चल रहा है, उस पर पॉड के मेमोरी cgroups की जाँच करें। नीचे दिए गए उदाहरण में
नोड पर [`crictl`](https://github.com/kubernetes-sigs/cri-tools/blob/master/docs/crictl.md)
का उपयोग किया गया है। यह टूल CRI के साथ काम करने वाले कंटेनर रनटाइम के लिए कमांड लाइन इंटरफ़ेस (CLI)
प्रदान करता है। यह एक उन्नत उदाहरण है जो दिखाता है कि पॉड ओवरहेड कैसे काम करता है।
आमतौर पर आपको नोड पर सीधे cgroups की जाँच करने की ज़रूरत नहीं होती।

सबसे पहले, उसी नोड पर पॉड की आईडी पता करें।

```bash
# Run this on the node where the Pod is scheduled
POD_ID="$(sudo crictl pods --name test-pod -q)"
```

इस आईडी की मदद से आप पॉड के cgroup का पाथ पता कर सकते हैं।

```bash
# Run this on the node where the Pod is scheduled
sudo crictl inspectp -o=json $POD_ID | grep cgroupsPath
```

आउटपुट में मिले cgroup पाथ में पॉड का `pause` कंटेनर भी शामिल है।
पॉड के स्तर का cgroup इससे एक डायरेक्टरी ऊपर है।

```
  "cgroupsPath": "/kubepods/podd7f4b509-cf94-4951-9417-d1087c92a5b2/7ccf55aee35dd16aca4189c952d83487297f3cd760f1bbf09620e206e7d0c27a"
```

इस उदाहरण में पॉड के cgroup का पाथ `kubepods/podd7f4b509-cf94-4951-9417-d1087c92a5b2` है।
पॉड के स्तर पर cgroup की मेमोरी सीमा की जाँच करें।

```bash
# Run this on the node where the Pod is scheduled.
# Also, change the name of the cgroup to match the cgroup allocated for your pod.
 cat /sys/fs/cgroup/memory/kubepods/podd7f4b509-cf94-4951-9417-d1087c92a5b2/memory.limit_in_bytes
```

उम्मीद के अनुसार, यह मान 320 MiB के बराबर है।

```
335544320
```

### निगरानी {#observability}

[kube-state-metrics](https://github.com/kubernetes/kube-state-metrics) में `kube_pod_overhead_*`
पैटर्न से मेल खाने वाले कुछ मेट्रिक्स उपलब्ध हैं। इनकी मदद से आप पता लगा सकते हैं कि पॉड ओवरहेड का
उपयोग कब हो रहा है और जिन वर्कलोड के लिए ओवरहेड तय है, उनकी स्थिरता की निगरानी कर सकते हैं।

## {{% heading "whatsnext" %}}

* [RuntimeClass](/docs/concepts/containers/runtime-class/) के बारे में और जानें।
* अधिक जानकारी के लिए [पॉड ओवरहेड के डिज़ाइन का प्रस्ताव](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/688-pod-overhead) पढ़ें।
