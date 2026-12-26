---
title: Mixed Version Proxy (MVP)
id: mvp
full_link: /ja/docs/concepts/architecture/mixed-version-proxy/
short_description: >
  kube-apiserverがリソースリクエストを別のピアAPIサーバーにプロキシ
  できるようにする機能です。
aka: ["MVP"]
tags:
- architecture
---
kube-apiserverがリソースリクエストを別のピアAPIサーバーにプロキシ
できるようにする機能です。

<!--more-->

クラスター内に異なるバージョンのKubernetesを実行する複数のAPIサーバーが
ある場合、この機能により
{{< glossary_tooltip text="リソース" term_id="api-resource" >}}
リクエストを正しいAPIサーバーで処理できます。

MVPはデフォルトでは無効で、
{{< glossary_tooltip text="APIサーバー" term_id="kube-apiserver" >}}
の起動時に `UnknownVersionInteroperabilityProxy` という名前の
[フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)
を有効化することで有効化できます。
