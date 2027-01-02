---
title: कंट्रोलर (Controller)
id: controller
full_link: /docs/concepts/architecture/controller/
short_description: >
  एक कंट्रोल लूप जो apiserver के माध्यम से क्लस्टर की साझा स्थिति देखता है और वर्तमान स्थिति को वांछित स्थिति की ओर ले जाने के लिए परिवर्तन करता है।

aka:
tags:
  - architecture
  - fundamental
---

Kubernetes में, कंट्रोलर कंट्रोल लूप होते हैं जो आपके {{< glossary_tooltip term_id="cluster" text="क्लस्टर" >}} की स्थिति देखते हैं, फिर जहाँ आवश्यक हो वहाँ परिवर्तन करते या अनुरोध करते हैं।
प्रत्येक कंट्रोलर वर्तमान क्लस्टर स्थिति को वांछित स्थिति के करीब ले जाने का प्रयास करता है।

<!--more-->

कंट्रोलर {{< glossary_tooltip text="apiserver" term_id="kube-apiserver" >}} ({{< glossary_tooltip term_id="control-plane" >}} का हिस्सा) के माध्यम से आपके क्लस्टर की साझा स्थिति देखते हैं।

कुछ कंट्रोलर कंट्रोल प्लेन के अंदर भी चलते हैं और Kubernetes के संचालन के लिए मुख्य कंट्रोल लूप प्रदान करते हैं। उदाहरण के लिए: डिप्लॉयमेंट कंट्रोलर, डेमनसेट कंट्रोलर, नेमस्पेस कंट्रोलर और पर्सिस्टेंट वॉल्यूम कंट्रोलर (और अन्य) सभी {{< glossary_tooltip term_id="kube-controller-manager" >}} के भीतर चलते हैं।
