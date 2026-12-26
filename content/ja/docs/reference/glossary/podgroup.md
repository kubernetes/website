---
title: PodGroup
id: podgroup
full_link: /docs/concepts/workloads/podgroup-api/
short_description: >
  共通のスケジューリングポリシーと制約を持つPodの集合を表すものです。

aka:
tags:
- core-object
- workload
---
PodGroupは、単一の単位として一緒にスケジュールされるPodのグループを
表すランタイムオブジェクトです。
[Workload API](/docs/concepts/workloads/workload-api/)がスケジューリング
ポリシーのテンプレートを定義するのに対し、PodGroupはそのグループの
特定のインスタンスについて、ポリシーとスケジューリングの状態の両方を
持つランタイム側の対応物です。
