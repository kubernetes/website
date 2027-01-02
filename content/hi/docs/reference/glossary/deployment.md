---
title: डिप्लॉयमेंट (Deployment)
id: deployment
full_link: /docs/concepts/workloads/controllers/deployment/
short_description: >
  आपके क्लस्टर पर प्रतिकृति वाले एप्लिकेशन का प्रबंधन करता है।

aka:
tags:
  - fundamental
  - core-object
  - workload
---

एक API ऑब्जेक्ट जो प्रतिकृति वाले एप्लिकेशन का प्रबंधन करता है, आमतौर पर बिना स्थानीय स्थिति वाले पॉड्स चलाकर।

<!--more-->

प्रत्येक प्रतिकृति को एक {{< glossary_tooltip text="पॉड" term_id="pod" >}} द्वारा दर्शाया जाता है, और पॉड क्लस्टर के {{< glossary_tooltip text="नोड्स" term_id="node" >}} पर वितरित होते हैं।
जिन वर्कलोड को स्थानीय स्थिति की आवश्यकता होती है, उनके लिए {{< glossary_tooltip text="StatefulSet" term_id="statefulset" >}} का उपयोग करने पर विचार करें।
