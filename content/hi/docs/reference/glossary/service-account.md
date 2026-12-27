---
title: सर्विसअकाउंट (ServiceAccount)
id: service-account
full_link: /docs/tasks/configure-pod-container/configure-service-account/
short_description: >
  पॉड में चलने वाली प्रक्रियाओं के लिए पहचान प्रदान करता है।

aka:
tags:
  - fundamental
  - core-object
---

{{< glossary_tooltip text="पॉड" term_id="pod" >}} में चलने वाली प्रक्रियाओं के लिए पहचान प्रदान करता है।

<!--more-->

जब पॉड के अंदर की प्रक्रियाएँ क्लस्टर तक पहुँचती हैं, तो API सर्वर द्वारा उन्हें किसी विशेष सर्विस अकाउंट के रूप में प्रमाणित किया जाता है, उदाहरण के लिए `default`। जब आप पॉड बनाते हैं, यदि आप सर्विस अकाउंट निर्दिष्ट नहीं करते हैं, तो उसे स्वचालित रूप से उसी {{< glossary_tooltip text="नेमस्पेस" term_id="namespace" >}} में डिफ़ॉल्ट सर्विस अकाउंट सौंपा जाता है।
