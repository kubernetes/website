---
title: स्टैटिक पॉड (Static Pod)
id: static-pod
full_link: /docs/tasks/configure-pod-container/static-pod/
short_description: >
  किसी विशिष्ट नोड पर kubelet डेमन द्वारा सीधे प्रबंधित पॉड।

aka:
tags:
  - fundamental
---

किसी विशिष्ट नोड पर {{< glossary_tooltip text="kubelet" term_id="kubelet" >}} डेमन द्वारा सीधे प्रबंधित {{< glossary_tooltip text="पॉड" term_id="pod" >}},
<!--more-->

API सर्वर के उसे देखे बिना।

स्टैटिक पॉड्स {{< glossary_tooltip text="एफ़ेमेरल कंटेनरों" term_id="ephemeral-container" >}} का समर्थन नहीं करते।
