---
title: पर्सिस्टेंट वॉल्यूम क्लेम (Persistent Volume Claim)
id: persistent-volume-claim
full_link: /docs/concepts/storage/persistent-volumes/#persistentvolumeclaims
short_description: >
  PersistentVolume में परिभाषित स्टोरेज संसाधनों का दावा करता है ताकि उसे कंटेनर में वॉल्यूम के रूप में माउंट किया जा सके।

aka:
tags:
  - core-object
  - storage
---

{{< glossary_tooltip text="PersistentVolume" term_id="persistent-volume" >}} में परिभाषित स्टोरेज {{< glossary_tooltip text="संसाधनों" term_id="infrastructure-resource" >}} का दावा करता है, ताकि स्टोरेज को {{< glossary_tooltip text="कंटेनर" term_id="container" >}} में वॉल्यूम के रूप में माउंट किया जा सके।

<!--more-->

स्टोरेज की मात्रा, स्टोरेज तक कैसे पहुँचा जाएगा (रीड-ओनली, रीड-राइट और/या एक्सक्लूसिव) और उसे कैसे पुनः प्राप्त किया जाता है (रखा, पुनर्चक्रित या हटाया) निर्दिष्ट करता है। स्टोरेज के विवरण PersistentVolume ऑब्जेक्ट में वर्णित हैं।
