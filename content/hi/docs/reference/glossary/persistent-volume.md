---
title: पर्सिस्टेंट वॉल्यूम (Persistent Volume)
id: persistent-volume
full_link: /docs/concepts/storage/persistent-volumes/
short_description: >
  क्लस्टर में स्टोरेज के एक हिस्से का प्रतिनिधित्व करने वाला API ऑब्जेक्ट।

aka:
tags:
  - core-object
  - storage
---

क्लस्टर में स्टोरेज के एक हिस्से का प्रतिनिधित्व करने वाला API ऑब्जेक्ट। सामान्य, प्लग करने योग्य स्टोरेज {{< glossary_tooltip text="संसाधन" term_id="infrastructure-resource" >}} का प्रतिनिधित्व जो किसी व्यक्तिगत {{< glossary_tooltip text="पॉड" term_id="pod" >}} के जीवनचक्र से आगे बना रह सकता है।

<!--more-->

PersistentVolumes (PVs) एक API प्रदान करते हैं जो स्टोरेज कैसे प्रदान किया जाता है, इसके विवरण को इससे अलग करता है कि इसका उपभोग कैसे किया जाता है।
PVs का सीधे उपयोग उन परिदृश्यों में किया जाता है जहाँ स्टोरेज पहले से बनाया जा सकता है (स्टैटिक प्रोविज़निंग)।
जिन परिदृश्यों में ऑन-डिमांड स्टोरेज (डायनामिक प्रोविज़निंग) की आवश्यकता होती है, वहाँ PersistentVolumeClaims (PVCs) का उपयोग किया जाता है।
