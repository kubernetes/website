---
title: वॉल्यूम (Volume)
id: volume
full_link: /docs/concepts/storage/volumes/
short_description: >
  डेटा वाली एक डायरेक्टरी, जो पॉड में कंटेनर के लिए सुलभ है।

aka:
tags:
  - fundamental
---

डेटा वाली एक डायरेक्टरी, जो {{< glossary_tooltip text="पॉड" term_id="pod" >}} में {{< glossary_tooltip text="कंटेनर" term_id="container" >}} के लिए सुलभ है।

<!--more-->

Kubernetes वॉल्यूम उतने समय तक रहता है जितने समय तक उसे घेरने वाला पॉड रहता है। परिणामस्वरूप, वॉल्यूम पॉड के भीतर चलने वाले किसी भी कंटेनर से अधिक समय तक रहता है, और वॉल्यूम में डेटा कंटेनर पुनरारंभ के दौरान संरक्षित रहता है।

अधिक जानकारी के लिए [स्टोरेज](/docs/concepts/storage/) देखें।
