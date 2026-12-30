---
content_type: "reference"
title: Kubelet Sync Loop
weight: 42
---

[kubelet](/docs/reference/command-line-tools-reference/kubelet/)は、各ノードでPodを作成して監視する、主要な「ノードエージェント」です。
`kubelet`は、望ましい状態(Podのspec)と、実行中のコンテナの実際の状態を、定期的に調整する同期ループを実行します。

1.  _Sync Loop_: Sync Loopは、自分のノードに割り当てられたPod(`nodeName`がノードと一致するもの)のために、(多くのソースから集約された)作業をキューに入れます。
    各ループの間に、Podワーカーと呼ばれるサブプロセスが、これらのPodの望ましい状態と、実行中のコンテナの現在の状態を調整しようとします。
2.  _Sync Pod_: `kubelet`のロジックの大部分は、`podSyncer`インターフェース内の一連の関数に格納されています。
    これには`SyncPod`関数と、その派生(`SyncTerminatingPod`や`SyncTerminatedPod`など)が含まれています。
    各Sync Loopの間に、Podごとに該当する`podSyncer`関数が実行され、ノード上のPodの状態を望ましい状態に近づけようとします。
3.  _{{< glossary_tooltip term_id="cri" text="Container Runtime Interface" >}}
    (CRI)_: コンテナを実際に実行するために、`kubelet`はCRIを使用して、コンテナランタイム(containerdやCRI-Oなど)と通信します。
    `kubelet`はクライアントとして動作し、ランタイムに「Podサンドボックス」を作成させ、そのあとPodのspecで定義された個々のコンテナを作成・起動するよう指示します。
4.  _PLEG (Pod Lifecycle Event Generator)_: `kubelet`は、コンテナがいつ起動、停止、または失敗したかを知る必要があります。
    そのために、ランタイムに対してすべてのコンテナの標準的な状態を定期的にポーリングする、PLEGと呼ばれるコンポーネントに依存しています。
    PLEGは、Podのステータスを更新するためにSync Loopを起こすイベントを生成します。

このポーリングの仕組みのため、API(`kubectl get pod`など)で見えるステータスには、ノード上のその瞬間の実際の状態と比べてわずかな遅延が生じることがあります。
