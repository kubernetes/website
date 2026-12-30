---
title: साइडकार कंटेनर (Sidecar Container)
id: sidecar-container
full_link: /docs/concepts/workloads/pods/sidecar-containers/
short_description: >
  एक सहायक कंटेनर जो पॉड के पूरे जीवनचक्र में चलता रहता है।
tags:
  - fundamental
---

एक या अधिक {{< glossary_tooltip text="कंटेनर" term_id="container" >}} जो आमतौर पर किसी ऐप कंटेनर के चलने से पहले शुरू होते हैं।

<!--more-->

साइडकार कंटेनर नियमित ऐप कंटेनरों जैसे होते हैं, लेकिन अलग उद्देश्य के साथ: साइडकार पॉड के भीतर ही मुख्य ऐप कंटेनर को सहायक सेवा प्रदान करता है। {{< glossary_tooltip text="इनिट कंटेनरों" term_id="init-container" >}} के विपरीत, साइडकार कंटेनर पॉड शुरू होने के बाद भी चलते रहते हैं।

अधिक जानकारी के लिए [Sidecar containers](/docs/concepts/workloads/pods/sidecar-containers/) पढ़ें।
