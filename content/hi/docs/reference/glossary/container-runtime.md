---
title: कंटेनर रनटाइम (Container Runtime)
id: container-runtime
full_link: /docs/setup/production-environment/container-runtimes
short_description: >
  कंटेनर रनटाइम वह सॉफ़्टवेयर है जो कंटेनर चलाने के लिए ज़िम्मेदार है।

aka:
tags:
  - fundamental
  - workload
---

एक मूलभूत घटक जो Kubernetes को कंटेनर प्रभावी ढंग से चलाने में सक्षम बनाता है। यह Kubernetes वातावरण में कंटेनरों के निष्पादन और जीवनचक्र का प्रबंधन करने के लिए ज़िम्मेदार है।

<!--more-->

Kubernetes {{< glossary_tooltip term_id="containerd" >}}, {{< glossary_tooltip term_id="cri-o" >}} जैसे कंटेनर रनटाइम और [Kubernetes CRI (Container Runtime Interface)](https://github.com/kubernetes/community/blob/main/contributors/devel/sig-node/container-runtime-interface.md) के किसी अन्य कार्यान्वयन का समर्थन करता है।
