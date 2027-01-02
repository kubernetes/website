---
title: क्यूब-कंट्रोलर-मैनेजर (kube-controller-manager)
id: kube-controller-manager
full_link: /docs/reference/command-line-tools-reference/kube-controller-manager/
short_description: >
  कंट्रोल प्लेन घटक जो कंट्रोलर प्रक्रियाएँ चलाता है।

aka:
tags:
  - architecture
  - fundamental
---

कंट्रोल प्लेन घटक जो {{< glossary_tooltip text="कंट्रोलर" term_id="controller" >}} प्रक्रियाएँ चलाता है।

<!--more-->

तार्किक रूप से, प्रत्येक {{< glossary_tooltip text="कंट्रोलर" term_id="controller" >}} एक अलग प्रक्रिया है, लेकिन जटिलता कम करने के लिए वे सभी एक ही बाइनरी में संकलित होकर एक ही प्रक्रिया में चलते हैं।
