---
title: डेमनसेट (DaemonSet)
id: daemonset
full_link: /docs/concepts/workloads/controllers/daemonset
short_description: >
  सुनिश्चित करता है कि क्लस्टर के नोड्स के एक समूह में पॉड की एक प्रति चल रही है।

aka:
tags:
  - fundamental
  - core-object
  - workload
---

सुनिश्चित करता है कि {{< glossary_tooltip text="क्लस्टर" term_id="cluster" >}} के नोड्स के एक समूह में {{< glossary_tooltip text="पॉड" term_id="pod" >}} की एक प्रति चल रही है।

<!--more-->

इसका उपयोग सिस्टम डेमन, जैसे लॉग कलेक्टर और मॉनिटरिंग एजेंट, को डिप्लॉयमेंट (Deployment) करने के लिए किया जाता है जिन्हें आमतौर पर हर {{< glossary_tooltip text="नोड" term_id="node" >}} पर चलना होता है।
