---
title: क्यूब-शेड्यूलर (kube-scheduler)
id: kube-scheduler
full_link: /docs/reference/command-line-tools-reference/kube-scheduler/
short_description: >
  कंट्रोल प्लेन घटक जो बिना नियत नोड वाले नए बनाए गए पॉड्स पर नज़र रखता है और उनके चलने के लिए नोड चुनता है।

aka:
tags:
  - architecture
---

कंट्रोल प्लेन घटक जो बिना नियत {{< glossary_tooltip text="नोड" term_id="node" >}} वाले नए बनाए गए {{< glossary_tooltip text="पॉड्स" term_id="pod" >}} पर नज़र रखता है और उनके चलने के लिए नोड चुनता है।

<!--more-->

शेड्यूलिंग निर्णयों में व्यक्तिगत और सामूहिक {{< glossary_tooltip text="संसाधन" term_id="infrastructure-resource" >}} आवश्यकताओं, हार्डवेयर/सॉफ़्टवेयर/नीति बाधाओं, एफ़िनिटी और एंटी-एफ़िनिटी विनिर्देशों, डेटा स्थानीयता, वर्कलोडों के बीच हस्तक्षेप और समय-सीमाओं को ध्यान में रखा जाता है।
