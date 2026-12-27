---
content_type: "reference"
title: Linuxノードのスワップの動作
weight: 110
---

Linuxノード上でKubernetesワークロードがスワップを使用できるようにするには、スワップを検出すると失敗するkubeletのデフォルトの動作を無効にし、メモリスワップの動作として`LimitedSwap`または`WorkloadControlledSwap`を指定する必要があります:

選択できるスワップの動作は次のとおりです:

`NoSwap`
: (デフォルト)このノード上でPodとして実行されるワークロードは、スワップを使用しませんし、使用できません。
  ただし、システムデーモン(kubelet自体も含みます！)など、Kubernetesの管理範囲外のプロセスは、スワップを利用**できます**。
  この動作は、システムレベルのメモリ急増からノードを保護するのに役立ちますが、そのような急増からワークロード自体を保護するものではありません。

`LimitedSwap`
: Kubernetesワークロードはスワップメモリを利用できます。
  Podが利用できるスワップの量は、ワークロードが`resources.limits.swap`を設定しない限り(`WorkloadControlledSwap`フィーチャーゲートが有効な場合)、自動的に決定されます。

`WorkloadControlledSwap`
: Kubernetesワークロードは、`resources.limits.swap`で設定したスワップ制限の範囲内に限り、スワップメモリを利用できます。
  スワップ制限を設定していないワークロードは、スワップを使用できません。
  この動作には、`WorkloadControlledSwap`[フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)が必要です。

詳細については、[スワップメモリの管理](/docs/concepts/cluster-administration/swap-memory-management/)を参照してください。
