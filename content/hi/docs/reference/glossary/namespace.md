---
title: नेमस्पेस (Namespace)
id: namespace
full_link: /docs/concepts/overview/working-with-objects/namespaces
short_description: >
  एक ही क्लस्टर के भीतर संसाधनों के समूहों को अलग रखने के लिए Kubernetes द्वारा उपयोग किया जाने वाला अमूर्तन।

aka:
tags:
  - fundamental
---

एक ही {{< glossary_tooltip text="क्लस्टर" term_id="cluster" >}} के भीतर {{< glossary_tooltip text="API संसाधनों" term_id="api-resource" >}} के समूहों को अलग रखने के लिए Kubernetes द्वारा उपयोग किया जाने वाला अमूर्तन।

<!--more-->

नेमस्पेस का उपयोग क्लस्टर में ऑब्जेक्ट व्यवस्थित करने और क्लस्टर संसाधनों को विभाजित करने के लिए किया जाता है। संसाधनों के नाम नेमस्पेस के भीतर अद्वितीय होने चाहिए, लेकिन नेमस्पेस के बीच नहीं। नेमस्पेस-आधारित दायरा केवल नेमस्पेस वाले संसाधनों पर लागू होता है _(उदाहरण के लिए: पॉड, डिप्लॉयमेंट, सर्विस)_ और क्लस्टर-व्यापी संसाधनों पर नहीं _(उदाहरण के लिए: StorageClass, नोड, PersistentVolume)_।
