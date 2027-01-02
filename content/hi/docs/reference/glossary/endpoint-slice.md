---
title: EndpointSlice
id: endpoint-slice
full_link: /docs/concepts/services-networking/endpoint-slices/
short_description: >
  EndpointSlices Services के लिए पॉड्स के IP पतों को ट्रैक करते हैं।

aka:
tags:
  - networking
---

EndpointSlices बैकएंड एंडपॉइंट्स के IP पतों को ट्रैक करते हैं। EndpointSlices आमतौर पर {{< glossary_tooltip text="Service" term_id="service" >}} से जुड़े होते हैं और बैकएंड एंडपॉइंट्स आमतौर पर {{< glossary_tooltip text="पॉड्स" term_id="pod" >}} का प्रतिनिधित्व करते हैं।

<!--more-->

एक Service कई पॉड्स द्वारा समर्थित हो सकती है। Kubernetes Service के बैकिंग एंडपॉइंट्स को उस Service से जुड़े EndpointSlices के समूह के साथ दर्शाता है। बैकिंग एंडपॉइंट्स आमतौर पर, लेकिन हमेशा नहीं, क्लस्टर में चल रहे पॉड होते हैं।

कंट्रोल प्लेन आमतौर पर आपके लिए EndpointSlices स्वचालित रूप से प्रबंधित करता है। हालाँकि, EndpointSlices को बिना {{< glossary_tooltip text="सेलेक्टर" term_id="selector" >}} निर्दिष्ट {{< glossary_tooltip text="Services" term_id="service" >}} के लिए मैन्युअल रूप से परिभाषित किया जा सकता है।
