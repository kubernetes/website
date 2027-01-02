---
title: पॉड टेम्पलेट (PodTemplate)
id: pod-template
short_description: >
  पॉड बनाने के लिए एक टेम्पलेट।

aka:
  - pod template
tags:
  - core-object
---

एक API ऑब्जेक्ट जो {{< glossary_tooltip text="पॉड्स" term_id="pod" >}} बनाने के लिए एक टेम्पलेट परिभाषित करता है। PodTemplate API वर्कलोड प्रबंधन के API परिभाषाओं में भी अंतर्निहित है, जैसे {{< glossary_tooltip text="डिप्लॉयमेंट" term_id="deployment" >}} या {{< glossary_tooltip text="स्टेटफुलसेट" term_id="StatefulSet" >}}।

<!--more-->

पॉड टेम्पलेट आपको सामान्य मेटाडेटा (जैसे लेबल, या नए पॉड के नाम का टेम्पलेट) परिभाषित करने और पॉड की वांछित स्थिति निर्दिष्ट करने देते हैं। [वर्कलोड प्रबंधन](/docs/concepts/workloads/controllers/) कंट्रोलर एक या अधिक {{< glossary_tooltip text="पॉड्स" term_id="pod" >}} को परिभाषित और प्रबंधित करने के लिए पॉड टेम्पलेट (किसी अन्य ऑब्जेक्ट, जैसे डिप्लॉयमेंट या स्टेटफुलसेट में अंतर्निहित) का उपयोग करते हैं। जब एक ही टेम्पलेट पर आधारित कई पॉड हो सकते हैं, तो उन्हें {{< glossary_tooltip text="प्रतिकृतियाँ" term_id="replica" >}} कहा जाता है। हालाँकि आप सीधे PodTemplate ऑब्जेक्ट बना सकते हैं, आपको ऐसा करने की आवश्यकता शायद ही कभी होती है।
