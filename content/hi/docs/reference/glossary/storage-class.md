---
title: स्टोरेज क्लास (Storage Class)
id: storageclass
full_link: /docs/concepts/storage/storage-classes
short_description: >
  StorageClass प्रशासकों को विभिन्न उपलब्ध स्टोरेज प्रकारों का वर्णन करने का तरीका प्रदान करता है।

aka:
tags:
  - core-object
  - storage
---

StorageClass प्रशासकों को विभिन्न उपलब्ध स्टोरेज प्रकारों का वर्णन करने का तरीका प्रदान करता है।

<!--more-->

StorageClasses सेवा-गुणवत्ता स्तरों, बैकअप पॉलिसियों या क्लस्टर प्रशासकों द्वारा निर्धारित मनमानी पॉलिसियों से मैप हो सकती हैं। प्रत्येक StorageClass में `provisioner`, `parameters` और `reclaimPolicy` फ़ील्ड होते हैं, जिनका उपयोग तब किया जाता है जब क्लास से संबंधित {{< glossary_tooltip text="पर्सिस्टेंट वॉल्यूम" term_id="persistent-volume" >}} को डायनामिक रूप से प्रोविज़न करने की आवश्यकता होती है। उपयोगकर्ता StorageClass ऑब्जेक्ट के नाम का उपयोग करके किसी विशेष क्लास का अनुरोध कर सकते हैं।
