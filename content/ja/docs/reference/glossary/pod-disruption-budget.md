---
title: Pod Disruption Budget
id: pod-disruption-budget
full_link: /docs/concepts/workloads/pods/disruptions/
short_description: >
  レプリカを持っているアプリケーションのうち、自発的なDisruptionによって同時にダウンするPodの数を制限するオブジェクト。

aka:
 - PDB
related:
 - pod
 - container
tags:
 - operation
---

[Pod Disruption Budget](/docs/concepts/workloads/pods/disruptions/)を使用すると、アプリケーションの所有者は、レプリカを持つアプリケーション向けのオブジェクトを作成できます。
このオブジェクトは、ラベルが付与されたPodの一定数または一定の割合が、常に自発的なDisruptionによって退避されないことを保証します。

<!--more-->

非自発的なDisruptionはPDBによって防ぐことはできませんが、予算には計上されます。