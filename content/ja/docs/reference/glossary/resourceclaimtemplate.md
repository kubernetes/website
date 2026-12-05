---
title: ResourceClaimTemplate
id: resourceclaimtemplate
full_link: /ja/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#resourceclaims-templates
short_description: >
  KubernetesがResourceClaimを作成するためのテンプレートを定義するものです。Podごと、
  またはPodGroupごとに、別々でありながら類似したリソースへのアクセスを提供するために使われます。

tags:
- workload
---
KubernetesがResourceClaimを作成するためのテンプレートを定義します。ResourceClaimTemplateは
[動的リソース割り当て（DRA）](/ja/docs/concepts/resource-management/dynamic-resource-allocation/)
において、_Podごと、またはPodGroupごとに、別々でありながら類似したリソースへのアクセス_
を提供するために使われます。

<!--more-->

ワークロードの仕様でResourceClaimTemplateが参照されると、Kubernetesはテンプレートに
基づいてResourceClaimオブジェクトを自動的に作成します。各ResourceClaimは特定のPod
またはPodGroupに紐付けられます。Podが終了するかPodGroupが削除されると、Kubernetesは
対応するResourceClaimを削除します。PodGroup向けのResourceClaimTemplateには、
[`DRAWorkloadResourceClaims`](/docs/reference/command-line-tools-reference/feature-gates/#DRAWorkloadResourceClaims)
フィーチャーゲートが有効になっている必要があります。
