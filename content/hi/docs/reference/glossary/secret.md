---
title: सीक्रेट (Secret)
id: secret
full_link: /docs/concepts/configuration/secret/
short_description: >
  संवेदनशील जानकारी संग्रहीत करता है, जैसे पासवर्ड, OAuth टोकन और ssh कुंजियाँ।

aka:
tags:
  - core-object
  - security
---

संवेदनशील जानकारी संग्रहीत करता है, जैसे पासवर्ड, OAuth टोकन और SSH कुंजियाँ।

<!--more-->

सीक्रेट आपको संवेदनशील जानकारी के उपयोग पर अधिक नियंत्रण देते हैं और आकस्मिक उजागर होने के जोखिम को कम करते हैं। सीक्रेट मान base64 स्ट्रिंग के रूप में एन्कोड होते हैं और डिफ़ॉल्ट रूप से बिना एन्क्रिप्शन के संग्रहीत होते हैं, लेकिन इन्हें [रेस्ट में एन्क्रिप्ट](/docs/tasks/administer-cluster/encrypt-data/#ensure-all-secrets-are-encrypted) करने के लिए कॉन्फ़िगर किया जा सकता है।

{{< glossary_tooltip text="पॉड" term_id="pod" >}} वॉल्यूम माउंट या पर्यावरण चर के रूप में विभिन्न तरीकों से सीक्रेट का संदर्भ दे सकता है।
सीक्रेट गोपनीय डेटा के लिए डिज़ाइन किए गए हैं और [ConfigMaps](/docs/tasks/configure-pod-container/configure-pod-configmap/) गैर-गोपनीय डेटा के लिए डिज़ाइन किए गए हैं।
