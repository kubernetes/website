---
title: Group Version Resource
id: gvr
short_description: >
  Kubernetes APIのAPIグループ、APIバージョン、名前です。

aka: ["GVR"]
tags:
- architecture
---
特定のKubernetes APIを一意に表す手段です。

<!--more-->

Group Version Resource（GVR）は、Kubernetes内のある種類のオブジェクトに
アクセスする際のAPIグループ、APIバージョン、_リソース_（URIに現れる
オブジェクト種別の名前）を指定します。GVRを使うと、異なるKubernetes
オブジェクトを定義して区別でき、APIが変化しても安定したオブジェクトへの
アクセス方法を指定できます。

ここでいう_リソース_は、HTTPリソースを指します。一部のAPIは名前空間に
属するため、GVRは特定の
{{< glossary_tooltip text="APIリソース" term_id="api-resource" >}}
を指さない場合があります。
