---
content_type: "reference"
title: kubeletによって設定されるノードラベル
weight: 40
---

Kubernetesの{{< glossary_tooltip text="ノード" term_id="node" >}}には、標準的な{{< glossary_tooltip text="ラベル" term_id="label" >}}一式が最初から設定されています。

また、kubeletの設定を通じて、またはKubernetes APIを使用して、ノードに独自のラベルを設定することもできます。

## プリセットラベル {#preset-labels}

Kubernetesがノードに設定するプリセットラベルは次のとおりです:

* [`kubernetes.io/arch`](/docs/reference/labels-annotations-taints/#kubernetes-io-arch)
* [`kubernetes.io/hostname`](/docs/reference/labels-annotations-taints/#kubernetesiohostname)
* [`kubernetes.io/os`](/docs/reference/labels-annotations-taints/#kubernetes-io-os)
* [`node.kubernetes.io/instance-type`](/docs/reference/labels-annotations-taints/#nodekubernetesioinstance-type)
  (kubeletが把握している場合 &ndash; Kubernetesはラベルを設定するための情報を持っていないことがあります)
* [`topology.kubernetes.io/region`](/docs/reference/labels-annotations-taints/#topologykubernetesioregion)
  (kubeletが把握している場合 &ndash; Kubernetesはラベルを設定するための情報を持っていないことがあります)
* [`topology.kubernetes.io/zone`](/docs/reference/labels-annotations-taints/#topologykubernetesiozone)
  (kubeletが把握している場合 &ndash; Kubernetesはラベルを設定するための情報を持っていないことがあります)

{{<note>}}
これらのラベルの値はクラウドプロバイダー固有であり、信頼できることは保証されていません。
例えば、`kubernetes.io/hostname`の値は、ある環境ではノード名と同じになり、別の環境では異なる値になることがあります。
{{</note>}}

## {{% heading "whatsnext" %}}

- 一般的なラベルの一覧は、[よく知られたラベル、アノテーションとTaint](/docs/reference/labels-annotations-taints/)を参照する。
- [ラベルをノードに追加する](/docs/tasks/configure-pod-container/assign-pods-nodes/#add-a-label-to-a-node)方法を学ぶ。
