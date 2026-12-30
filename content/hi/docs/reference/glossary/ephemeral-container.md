---
title: एफ़ेमेरल कंटेनर (Ephemeral Container)
id: ephemeral-container
full_link: /docs/concepts/workloads/pods/ephemeral-containers/
short_description: >
  एक प्रकार का कंटेनर जिसे आप अस्थायी रूप से पॉड के अंदर चला सकते हैं।

aka:
tags:
  - fundamental
---

{{< glossary_tooltip text="कंटेनर" term_id="container" >}} का एक प्रकार जिसे आप अस्थायी रूप से {{< glossary_tooltip text="पॉड" term_id="pod" >}} के अंदर चला सकते हैं।

<!--more-->

यदि आप समस्याओं के साथ चल रहे पॉड की जाँच करना चाहते हैं, तो आप उस पॉड में एफ़ेमेरल कंटेनर जोड़कर निदान कर सकते हैं। एफ़ेमेरल कंटेनरों के पास कोई {{< glossary_tooltip text="संसाधन" term_id="infrastructure-resource" >}} या शेड्यूलिंग गारंटी नहीं होती, और आपको उनका उपयोग वर्कलोड के किसी भी हिस्से को चलाने के लिए नहीं करना चाहिए।

एफ़ेमेरल कंटेनर {{< glossary_tooltip text="स्टैटिक पॉड्स" term_id="static-pod" >}} द्वारा समर्थित नहीं हैं।
