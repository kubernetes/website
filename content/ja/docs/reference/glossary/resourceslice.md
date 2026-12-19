---
title: ResourceSlice
id: resourceslice
full_link: /docs/reference/kubernetes-api/resource/resource-slice-v1/
short_description: >
  類似したリソースのプールの中にある、デバイスなどのインフラストラクチャ
  リソースを1つ以上表すものです。

tags:
- workload
---
ノードに接続された、デバイスなどのインフラストラクチャリソースを1つ以上
表します。ドライバーがクラスター内でResourceSliceを作成し、管理します。
ResourceSliceは
[動的リソース割り当て（DRA）](/ja/docs/concepts/resource-management/dynamic-resource-allocation/)
で使用されます。

<!--more-->

ResourceClaimが作成されると、KubernetesはResourceSliceを使って、その要求を
満たせるリソースにアクセスできるノードを探します。Kubernetesはリソースを
ResourceClaimに割り当て、そのリソースにアクセスできるノードにPodを
スケジュールします。
