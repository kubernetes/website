---
title: इनिट कंटेनर (Init Container)
id: init-container
full_link: /docs/concepts/workloads/pods/init-containers/
short_description: >
  एक या अधिक इनिशियलाइज़ेशन कंटेनर जिन्हें किसी ऐप कंटेनर के चलने से पहले पूरा चलना होता है।
aka:
tags:
  - fundamental
---

एक या अधिक इनिशियलाइज़ेशन {{< glossary_tooltip text="कंटेनर" term_id="container" >}} जिन्हें किसी ऐप कंटेनर के चलने से पहले पूरी तरह चलना होता है।

<!--more-->

इनिशियलाइज़ेशन (init) कंटेनर नियमित ऐप कंटेनरों जैसे होते हैं, एक अंतर के साथ: इनिट कंटेनरों को किसी ऐप कंटेनर के शुरू होने से पहले पूरी तरह चलना होता है। इनिट कंटेनर क्रम में चलते हैं: प्रत्येक इनिट कंटेनर को अगले इनिट कंटेनर के शुरू होने से पहले पूरी तरह चलना होता है।

{{< glossary_tooltip text="साइडकार कंटेनरों" term_id="sidecar-container" >}} के विपरीत, इनिट कंटेनर पॉड शुरू होने के बाद चलते नहीं रहते।

अधिक जानकारी के लिए [इनिट कंटेनरस](/docs/concepts/workloads/pods/init-containers/) पढ़ें।
