---
title: कंडिशन (Condition)
id: condition
full_link: /docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions
short_description: >
  कंडिशन किसी Kubernetes संसाधन की वर्तमान स्थिति का प्रतिनिधित्व करता है और बताता है कि संसाधन के कुछ पहलू सत्य हैं या नहीं।
aka:
tags:
- fundamental
---
कंडिशन, Kubernetes संसाधन की status का एक फ़ील्ड है जो उस संसाधन की वर्तमान स्थिति का वर्णन करता है।

<!--more-->

कंडिशन, Kubernetes घटकों को संसाधनों की स्थिति संप्रेषित करने का एक मानक तरीका प्रदान करते हैं। प्रत्येक कंडिशन में एक `type`, एक `status` (True, False, या Unknown), और वैकल्पिक फ़ील्ड होते हैं, जैसे `reason` और `message`, जो अतिरिक्त विवरण देते हैं। उदाहरण के लिए, किसी {{< glossary_tooltip text="पॉड" term_id="pod" >}} में `Ready`, `ContainersReady`, या `PodScheduled` जैसे कंडिशन हो सकते हैं।
