---
id: pod-disruption-budget
title: Pod Disruption Budget
full_link: /docs/concepts/workloads/pods/disruptions/
short_description: >
 自発的な中断(voluntary disruption)によって同時に停止する、レプリカを持つアプリケーションのPod数を制限するオブジェクトです。

aka:
 - PDB
related:
 - pod
 - container
tags:
 - operation
---

 [Pod Disruption Budget](/docs/concepts/workloads/pods/disruptions/)を使用すると、
 アプリケーションの所有者は、レプリカを持つアプリケーションに対してオブジェクトを作成できます。
 このオブジェクトは、指定されたラベルを持つ{{< glossary_tooltip text="Pod" term_id="pod" >}}のうち、
 一定の数または割合が、いかなる時点においても自発的に退避(evict)されないことを保証します。

<!--more--> 

非自発的な中断(involuntary disruption)はPDBでは防げませんが、
バジェットにはカウントされます。
