---
title: नोड डिक्लेयर्ड फीचर्स (Node Declared Features)
content_type: concept
weight: 160
---

<!-- overview -->

{{< feature-state feature_gate_name="NodeDeclaredFeatures" >}}

कुबेरनेट्स नोड्स (Kubernetes nodes) नए या फीचर-गेटेड विशिष्ट फीचर्स की उपलब्धता रिपोर्ट करने के लिए *डिक्लेयर्ड फीचर्स* (*declared features*) का उपयोग करते हैं। कंट्रोल प्लेन कंपोनेंट्स बेहतर निर्णय लेने के लिए इस जानकारी का उपयोग करते हैं। kube-scheduler, `NodeDeclaredFeatures` प्लगइन के माध्यम से, यह सुनिश्चित करता है कि पॉड्स केवल उन्हीं नोड्स पर रखे जाएं जो स्पष्ट रूप से पॉड द्वारा आवश्यक फीचर्स का समर्थन करते हैं। इसके अलावा, `NodeDeclaredFeatureValidator` एडमिशन कंट्रोलर किसी नोड के डिक्लेयर्ड फीचर्स के आधार पर पॉड अपडेट्स को वैलिडेट करता है।

यह तरीका वर्ज़न के अंतर को मैनेज करने और क्लस्टर की स्थिरता सुधारने में मदद करता है, खासकर क्लस्टर अपग्रेड के दौरान या अलग-अलग वर्ज़न वाले माहौल में जहाँ हो सकता है कि सभी नोड्स में एक जैसे फीचर्स चालू न हों। यह उन कुबेरनेट्स फीचर डेवलपर्स के लिए बनाया गया है जो नोड-लेवल के नए फीचर्स ला रहे हैं, और यह बैकग्राउंड में काम करता है; पॉड्स डिप्लॉय करने वाले एप्लीकेशन डेवलपर्स को सीधे इस फ्रेमवर्क के साथ काम करने की ज़रूरत नहीं है।

<!-- body -->

## यह कैसे काम करता है

डिक्लेयर्ड फीचर एक स्ट्रिंग होती है जिसे नोड, Node ऑब्जेक्ट के `.status.declaredFeatures` फील्ड में सूचीबद्ध करता है। हर डिक्लेयर किया जा सकने वाला फीचर एक ऐसे नोड-लेवल फीचर को दर्शाता है जो अभी कुबेरनेट्स के फीचर चरणों से गुज़रते हुए आगे बढ़ रहा है।

1.  **क्यूबलेट फीचर रिपोर्टिंग (Kubelet Feature Reporting):** स्टार्ट होने पर, हर नोड पर मौजूद क्यूबलेट यह पता लगाता है कि वर्तमान में कौन से मैनेज्ड कुबेरनेट्स फीचर्स चालू हैं और उन्हें Node के `.status.declaredFeatures` फील्ड में रिपोर्ट करता है। इस फील्ड में केवल वे ही फीचर्स शामिल किए जाते हैं जो सक्रिय रूप से विकसित किए जा रहे हैं।
2.  **शेड्यूलर फ़िल्टरिंग (Scheduler Filtering):** डिफ़ॉल्ट kube-scheduler `NodeDeclaredFeatures` प्लगइन का उपयोग करता है। यह प्लगइन:
    * `PreFilter` स्टेज में, `PodSpec` को चेक करके पॉड के लिए आवश्यक नोड फीचर्स का पता लगाता है।
    * `Filter` स्टेज में, यह चेक करता है कि नोड के `.status.declaredFeatures` में दी गई जानकारी पॉड की आवश्यकताओं को पूरा करती है या नहीं।
      जिन नोड्स में आवश्यक फीचर्स नहीं होते, उन पर पॉड्स शेड्यूल नहीं किए जाएंगे।

    कस्टम शेड्यूलर भी इसी तरह की पाबंदियां लागू करने के लिए `.status.declaredFeatures` फील्ड का इस्तेमाल कर सकते हैं।
3.  **एडमिशन कंट्रोल (Admission Control):**
    [`NodeDeclaredFeatureValidator`](/docs/reference/access-authn-authz/admission-controllers/#nodedeclaredfeaturevalidator)
    एडमिशन कंट्रोलर उन पॉड्स को रिजेक्ट कर सकता है जिन्हें ऐसे फीचर्स की आवश्यकता है जो उस नोड द्वारा डिक्लेयर नहीं किए गए हैं जिससे वे बंधे हैं, जिससे पॉड अपडेट के दौरान होने वाली समस्याओं को रोका जा सके।
4.  **क्यूबलेट एडमिशन (Kubelet Admission):** अंतिम सुरक्षा उपाय के तौर पर, क्यूबलेट पॉड चलाने से पहले उसकी फीचर आवश्यकताओं को अपने नोड पर उपलब्ध फीचर्स से दोबारा मिलाकर देखता है, और अगर कोई आवश्यक फीचर मौजूद नहीं है तो पॉड को रिजेक्ट कर देता है।
5.  **GA के बाद क्लीनअप (Post-GA Cleanup):** जब कोई फीचर क्लस्टर के सभी नोड्स पर उपलब्ध हो जाता है (फीचर के GA होने और कंट्रोल प्लेन व नोड्स के बीच समर्थित वर्ज़न के अंतर की अवधि बीत जाने के बाद), तो नोड्स उस फीचर को डिक्लेयर करना बंद कर देते हैं। यह हर डिक्लेयर्ड फीचर के लिए एक अधिकतम वर्ज़न (`MaxVersion`) तय करके किया जाता है: इस वर्ज़न से नए क्यूबलेट उस फीचर को `.status.declaredFeatures` में सूचीबद्ध करना बंद कर देते हैं, और शेड्यूलर तथा एडमिशन कंट्रोलर उस फीचर को सभी जगह उपलब्ध मानते हैं और उसकी जाँच करना बंद कर देते हैं। आगे चलकर, GA के बाद की सामान्य फीचर क्लीनअप प्रक्रिया के तहत यह फीचर डिक्लेयर्ड फीचर्स के सेट से हटा दिया जाता है।

## डिक्लेयर्ड फीचर का उदाहरण {#example-of-a-declared-feature}

`RestartAllContainersOnContainerExits` डिक्लेयर्ड फीचर बताता है कि नोड
[पॉड के सभी कंटेनरों को इन-प्लेस रीस्टार्ट करने](/docs/concepts/workloads/pods/pod-lifecycle/#restart-all-containers)
का समर्थन करता है। जब क्यूबलेट के लिए
[`RestartAllContainersOnContainerExits`](/docs/reference/command-line-tools-reference/feature-gates/#RestartAllContainersOnContainerExits)
फीचर गेट चालू होता है, तो क्यूबलेट अपने Node के स्टेटस में इस फीचर को डिक्लेयर करता है:

```yaml
apiVersion: v1
kind: Node
metadata:
  name: example-node
status:
  declaredFeatures:
  - RestartAllContainersOnContainerExits
```

किसी पॉड को यह फीचर तब चाहिए होता है जब उसका कोई कंटेनर `RestartAllContainers` एक्शन वाला रीस्टार्ट नियम तय करता है:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example-pod
spec:
  containers:
  - name: main
    image: registry.k8s.io/busybox:1.27.2
    restartPolicy: Never     # Container restart policy must be specified if rules are specified
    restartPolicyRules:      # Restart the whole Pod in place on exit code 42
    - action: RestartAllContainers
      exitCodes:
        operator: In
        values: [42]
```

इस पॉड को शेड्यूल करते समय, kube-scheduler केवल उन्हीं नोड्स पर विचार करता है जिनके `.status.declaredFeatures` में `RestartAllContainersOnContainerExits` सूचीबद्ध है। ऐसे क्लस्टर में जहाँ यह फीचर गेट केवल कुछ नोड्स पर चालू है (उदाहरण के लिए, क्लस्टर अपग्रेड के बीच में), यह पॉड को ऐसे नोड पर जाने से रोकता है जिसका क्यूबलेट रीस्टार्ट नियम को अनदेखा कर देता।

डिक्लेयर्ड फीचर्स चल रहे पॉड्स के अपडेट को भी नियंत्रित करते हैं। उदाहरण के लिए, `InPlacePodVerticalScalingInitContainers` डिक्लेयर्ड फीचर बताता है कि नोड इनिट कंटेनरों के रिसोर्स इन-प्लेस रीसाइज़ करने का समर्थन करता है। अगर चल रहे पॉड के किसी इनिट कंटेनर को रीसाइज़ करने की कोशिश की जाती है, तो `NodeDeclaredFeatureValidator` एडमिशन कंट्रोलर उस अपडेट को तब तक रिजेक्ट कर देता है जब तक कि वह नोड, जिस पर वह पॉड चल रहा है, इस फीचर को डिक्लेयर न करे।

## {{% heading "whatsnext" %}}

* [`NodeDeclaredFeatureValidator` एडमिशन कंट्रोलर](/docs/reference/access-authn-authz/admission-controllers/#nodedeclaredfeaturevalidator) के बारे में पढ़ें।
* अधिक विवरण के लिए KEP पढ़ें:
    [KEP-5328: Node Declared Features](https://github.com/kubernetes/enhancements/blob/6d3210f7dd5d547c8f7f6a33af6a09eb45193cd7/keps/sig-node/5328-node-declared-features/README.md)
