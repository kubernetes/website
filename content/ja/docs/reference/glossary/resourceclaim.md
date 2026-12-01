---
title: ResourceClaim
id: resourceclaim
full_link: /ja/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#resourceclaims-templates
short_description: >
  デバイスなど、ワークロードが必要とするリソースを記述するものです。ResourceClaimは
  DeviceClassからデバイスを要求できます。

tags:
- workload
---
デバイスなど、ワークロードが必要とするリソースを記述します。ResourceClaimは
[動的リソース割り当て（DRA）](/ja/docs/concepts/resource-management/dynamic-resource-allocation/)
において、Podに特定のリソースへのアクセスを提供するために使用されます。

<!--more-->

ResourceClaimは、ワークロードの運用者が作成することも、ResourceClaimTemplateに
基づいてKubernetesが生成することもできます。
