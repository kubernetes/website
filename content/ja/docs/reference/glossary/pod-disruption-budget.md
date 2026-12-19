---
id: pod-disruption-budget
title: Pod Disruption Budget
full_link: /ja/docs/concepts/workloads/pods/disruptions/
short_description: >
 自発的なDisruptionによって同時にダウンできる、レプリケーションされた
 アプリケーションのPodの数を制限するオブジェクトです。

aka:
 - PDB
related:
 - pod
 - container
tags:
 - operation
---

 [Pod Disruption Budget](/ja/docs/concepts/workloads/pods/disruptions/)を
 使うと、アプリケーションの所有者は、レプリケーションされたアプリケーション
 向けのオブジェクトを作成して、割り当てられたラベルを持つ
 {{< glossary_tooltip text="Pod" term_id="pod" >}}のうち一定数または一定割合が、
 どの時点でも自発的に退去させられないようにできます。

<!--more--> 

非自発的なDisruptionはPDBでは防げませんが、バジェットに対しては
カウントされます。
