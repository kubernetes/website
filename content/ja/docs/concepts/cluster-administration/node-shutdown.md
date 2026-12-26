---
title: ノードのシャットダウン
content_type: concept
weight: 10
---

<!-- overview -->

Kubernetes クラスターでは、{{< glossary_tooltip text="node" term_id="node" >}}は計画的にグレースフルな方法でシャットダウンされることもあれば、停電やその他の外部要因によって予期せずシャットダウンされることもあります。シャットダウンの前にノードがドレインされていないと、ノードのシャットダウンによってワークロードが失敗する可能性があります。ノードのシャットダウンには、**グレースフル**なものと**非グレースフル**なものがあります。

{{< caution >}}
Debian の `unattended-upgrades` パッケージは、通常の設定ではノードのグレースフルシャットダウンと競合します。
サーバーのシャットダウン猶予期間をカスタマイズする `unattended-upgrades` のデフォルト設定を使うと、kubelet はシャットダウンイベントを適切に処理するために必要なロックを取得できません。

これは、`shutdownGracePeriod` の値が30秒より大きい場合に発生します。
これを避けるには、`/etc/systemd/logind.conf.d/unattended-upgrades-logind-maxdelay.conf` を `/dev/null` へのシンボリックリンクにすることで、`unattended-upgrades` の設定の一部を無効化できます。

詳しくは、[`logind.conf` のドキュメント](https://www.freedesktop.org/software/systemd/man/latest/logind.conf.html)を参照してください。
{{< /caution >}}

<!-- body -->

## グレースフルなノードシャットダウン {#graceful-node-shutdown}

kubelet はノードのシステムシャットダウンを検知しようとし、そのノード上で実行中の Pod を終了します。

kubelet は、ノードのシャットダウン中も Pod が通常の[Pod 終了プロセス](/docs/concepts/workloads/pods/pod-termination/)に従うようにします。ノードのシャットダウン中、kubelet は新しい Pod を受け付けません（その Pod がすでにそのノードにバインドされていたとしても）。

### グレースフルなノードシャットダウンを有効にする

{{< tabs name="graceful_shutdown_os" >}}
{{% tab name="Linux" %}}
{{< feature-state feature_gate_name="GracefulNodeShutdown" >}}

Linux では、グレースフルなノードシャットダウン機能は `GracefulNodeShutdown` [フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)で制御され、1.21 以降デフォルトで有効です。

{{< note >}}
グレースフルなノードシャットダウン機能は systemd に依存します。[systemd の inhibitor ロック](https://www.freedesktop.org/wiki/Software/systemd/inhibit/)を利用して、指定した時間だけノードのシャットダウンを遅らせるためです。
{{< /note >}}
{{% /tab %}}

{{% tab name="Windows" %}}
{{< feature-state feature_gate_name="WindowsGracefulNodeShutdown" >}}

Windows では、グレースフルなノードシャットダウン機能は `WindowsGracefulNodeShutdown` [フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)で制御され、1.32 でアルファ機能として導入されました。Kubernetes 1.34 ではこの機能はベータとなり、デフォルトで有効です。

{{< note >}}
Windows のグレースフルなノードシャットダウン機能は、kubelet が Windows サービスとして実行されていることに依存します。その場合、[サービスコントロールハンドラー](https://learn.microsoft.com/en-us/windows/win32/services/service-control-handler-function)が登録され、指定した時間だけ preshutdown イベントを遅らせることができます。
{{< /note >}}

Windows のグレースフルなノードシャットダウンはキャンセルできません。

kubelet が Windows サービスとして実行されていない場合、[Preshutdown](https://learn.microsoft.com/en-us/windows/win32/api/winsvc/ns-winsvc-service_preshutdown_info) イベントを設定・監視できないため、そのノードは後述の[非グレースフルなノードシャットダウン](#non-graceful-node-shutdown)の手順を経ることになります。

Windows のグレースフルなノードシャットダウン機能が有効でも kubelet が Windows サービスとして実行されていない場合、kubelet は失敗せずに実行を続けます。ただし、Windows サービスとして実行する必要があることを示すエラーをログに記録します。
{{% /tab %}}

{{< /tabs >}}

### グレースフルなノードシャットダウンを設定する

なお、デフォルトでは、後述する2つの設定オプション `shutdownGracePeriod` と `shutdownGracePeriodCriticalPods` はどちらもゼロに設定されており、グレースフルなノードシャットダウン機能は有効になりません。
この機能を有効にするには、両方のオプションを適切に設定し、ゼロ以外の値にする必要があります。

kubelet はノードのシャットダウンを通知されると、その Node に `NotReady` コンディションを設定し、`reason` を `"node is shutting down"` にします。kube-scheduler はこのコンディションを尊重し、影響を受けるノードには Pod をスケジュールしません。他のサードパーティ製スケジューラーも同じロジックに従うことが期待されます。つまり、そのノードには新しい Pod がスケジュールされず、したがって何も起動しません。

kubelet は **さらに**、進行中のノードシャットダウンが検知された場合、`PodAdmission` フェーズでも Pod を拒否します。そのため、`node.kubernetes.io/not-ready:NoSchedule` に対する {{< glossary_tooltip text="toleration" term_id="toleration" >}} を持つ Pod であっても、そこで起動することはありません。

kubelet が API 経由で自分の Node にそのコンディションを設定すると、kubelet はローカルで実行中の Pod の終了も開始します。

グレースフルシャットダウンの間、kubelet は2つのフェーズで Pod を終了します:

1. ノード上で実行中の通常の Pod を終了します。
1. ノード上で実行中の[クリティカルな Pod](/ja/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/#marking-pod-as-critical)を終了します。

グレースフルなノードシャットダウン機能は、2つの [`KubeletConfiguration`](/ja/docs/tasks/administer-cluster/kubelet-config-file/) オプションで設定します:

- `shutdownGracePeriod`:

  ノードがシャットダウンを遅らせる合計時間を指定します。これは、通常の Pod と[クリティカルな Pod](/ja/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/#marking-pod-as-critical)の両方に対する Pod 終了の猶予期間の合計です。

- `shutdownGracePeriodCriticalPods`:

  ノードのシャットダウン中に[クリティカルな Pod](/ja/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/#marking-pod-as-critical)を終了するために使う時間を指定します。この値は `shutdownGracePeriod` より小さくなければなりません。

{{< note >}}

システムによって（あるいは管理者が手動で）Node の終了がキャンセルされる場合があります。そのどちらの状況でも、Node は `Ready` 状態に戻ります。
ただし、すでに終了プロセスを開始した Pod は kubelet によって復元されず、再スケジュールが必要になります。

{{< /note >}}

たとえば、`shutdownGracePeriod=30s`、`shutdownGracePeriodCriticalPods=10s` の場合、kubelet はノードのシャットダウンを30秒遅らせます。シャットダウン中、最初の20秒（30-10）は通常の Pod をグレースフルに終了するために確保され、最後の10秒は[クリティカルな Pod](/ja/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/#marking-pod-as-critical)を終了するために確保されます。

{{< note >}}
グレースフルなノードシャットダウン中に退去させられた Pod は、シャットダウン済みとしてマークされます。
`kubectl get pods` を実行すると、退去させられた Pod のステータスは `Terminated` と表示されます。
また `kubectl describe pod` では、その Pod がノードのシャットダウンのために退去させられたことが示されます:

```
Reason:         Terminated
Message:        Pod was terminated in response to imminent node shutdown.
```

{{< /note >}}

### Pod の優先度に基づくグレースフルなノードシャットダウン {#pod-priority-graceful-node-shutdown}

{{< feature-state feature_gate_name="GracefulNodeShutdownBasedOnPodPriority" >}}

シャットダウン中の Pod の順序について、グレースフルなノードシャットダウンでより柔軟に対応できるように、グレースフルなノードシャットダウンは Pod の PriorityClass を尊重します（この機能をクラスターで有効にした場合）。この機能により、クラスター管理者は[優先度クラス](/ja/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass)に基づいて、グレースフルなノードシャットダウン中の Pod の順序を明示的に定義できます。

前述の[グレースフルなノードシャットダウン](#graceful-node-shutdown)機能は、クリティカルでない Pod、続いてクリティカルな Pod という2つのフェーズで Pod をシャットダウンします。シャットダウン中の順序をより細かく明示的に定義する柔軟性が必要な場合は、Pod の優先度に基づくグレースフルシャットダウンを使うことができます。

グレースフルなノードシャットダウンが Pod の優先度を尊重すると、グレースフルなノードシャットダウンを複数のフェーズで実行でき、各フェーズで特定の優先度クラスの Pod をシャットダウンできます。kubelet には、正確なフェーズとフェーズごとのシャットダウン時間を設定できます。

クラスターに次のようなカスタム Pod [優先度クラス](/ja/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass)があるとします:

| Pod 優先度クラス名 | Pod 優先度クラスの値 |
| ----------------------- | ------------------------ |
| `custom-class-a`        | 100000                   |
| `custom-class-b`        | 10000                    |
| `custom-class-c`        | 1000                     |
| `regular/unset`         | 0                        |

[kubelet の設定](/docs/reference/config-api/kubelet-config.v1beta1/)の中で、`shutdownGracePeriodByPodPriority` の設定は次のようになります:

| Pod 優先度クラスの値 | シャットダウン期間 |
| ------------------------ | --------------- |
| 100000                   | 10 秒      |
| 10000                    | 180 秒     |
| 1000                     | 120 秒     |
| 0                        | 60 秒      |

対応する kubelet 設定の YAML は次のようになります:

```yaml
shutdownGracePeriodByPodPriority:
  - priority: 100000
    shutdownGracePeriodSeconds: 10
  - priority: 10000
    shutdownGracePeriodSeconds: 180
  - priority: 1000
    shutdownGracePeriodSeconds: 120
  - priority: 0
    shutdownGracePeriodSeconds: 60
```

上の表は、`priority` の値が 100000 以上の Pod はシャットダウンに10秒だけが与えられ、値が 10000 以上 100000 未満の Pod は180秒、値が 1000 以上 10000 未満の Pod は120秒が与えられることを意味します。
最後に、その他のすべての Pod には60秒が与えられます。

すべてのクラスに対応する値を指定する必要はありません。たとえば、代わりに次の設定を使うこともできます:

| Pod 優先度クラスの値 | シャットダウン期間 |
| ------------------------ | --------------- |
| 100000                   | 300 秒     |
| 1000                     | 120 秒     |
| 0                        | 60 秒      |

上の場合、`custom-class-b` の Pod は、シャットダウンに関して `custom-class-c` と同じグループに入ります。

特定の範囲に Pod が存在しない場合、kubelet はその優先度範囲の Pod を待ちません。代わりに、kubelet は直ちに次の優先度クラスの値の範囲へ進みます。

この機能が有効でも設定が提供されない場合、順序に関する処理は行われません。

この機能を使うには、`GracefulNodeShutdownBasedOnPodPriority` [フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)を有効にし、[kubelet の設定](/docs/reference/config-api/kubelet-config.v1beta1/)の `ShutdownGracePeriodByPodPriority` に、Pod 優先度クラスの値とそれぞれのシャットダウン期間を含む希望の設定を行う必要があります。

{{< note >}}
グレースフルなノードシャットダウン中に Pod の優先度を考慮する機能は、Kubernetes v1.23 でアルファ機能として導入されました。Kubernetes {{< skew currentVersion >}} では、この機能はベータであり、デフォルトで有効です。
{{< /note >}}

ノードのシャットダウンを監視するために、kubelet サブシステムの下で `graceful_shutdown_start_time_seconds` と `graceful_shutdown_end_time_seconds` のメトリクスが発行されます。

## 非グレースフルなノードシャットダウンへの対応 {#non-graceful-node-shutdown}

{{< feature-state feature_gate_name="NodeOutOfServiceVolumeDetach" >}}

ノードのシャットダウン操作が kubelet の Node Shutdown Manager に検知されないことがあります。そのコマンドが kubelet の使う inhibitor ロックの仕組みをトリガーしない場合や、ユーザーのミス、つまり `ShutdownGracePeriod` と `ShutdownGracePeriodCriticalPods` が適切に設定されていない場合です。詳しくは前述の[グレースフルなノードシャットダウン](#graceful-node-shutdown)のセクションを参照してください。

ノードがシャットダウンされたのに kubelet の Node Shutdown Manager に検知されなかった場合、{{< glossary_tooltip text="StatefulSet" term_id="statefulset" >}} の一部である Pod は、シャットダウンしたノード上で terminating 状態のままになり、新しい実行中のノードへ移動できません。
これは、シャットダウンしたノード上の kubelet が Pod を削除できないため、StatefulSet が同じ名前の新しい Pod を作成できないからです。Pod がボリュームを使っている場合、元のシャットダウンしたノードから VolumeAttachment が削除されないため、それらの Pod が使うボリュームを新しい実行中のノードにアタッチできません。その結果、StatefulSet 上で実行中のアプリケーションは正常に機能できなくなります。元のシャットダウンしたノードが復帰すれば、Pod は kubelet によって削除され、別の実行中のノード上に新しい Pod が作成されます。元のシャットダウンしたノードが復帰しなければ、それらの Pod はシャットダウンしたノード上で terminating 状態のまま永久に残ります。

上記の状況を緩和するために、ユーザーは Node に `node.kubernetes.io/out-of-service` という taint を `NoExecute` または `NoSchedule` のいずれかのエフェクトで手動で追加し、サービス停止中としてマークできます。
Node がこの taint でサービス停止中とマークされると、一致する toleration がない場合、そのノード上の Pod は強制的に削除され、そのノード上で終了中の Pod のボリュームデタッチ操作が直ちに行われます。これにより、サービス停止中のノード上の Pod は別のノード上で素早く復旧できます。

非グレースフルなシャットダウンの間、Pod は2つのフェーズで終了します:

1. 一致する `out-of-service` toleration を持たない Pod を強制削除します。
1. そのような Pod に対して直ちにボリュームのデタッチ操作を実行します。

{{< note >}}

- taint `node.kubernetes.io/out-of-service` を追加する前に、そのノードがすでにシャットダウンまたは電源オフの状態である（再起動の途中ではない）ことを確認してください。
- ユーザーは、Pod が新しいノードへ移動し、シャットダウンしたノードが復旧したことを確認した後で、サービス停止中の taint を手動で取り除く必要があります。その taint を最初に追加したのがユーザー自身だからです。

{{< /note >}}

### タイムアウト時の強制ストレージ デタッチ {#storage-force-detach-on-timeout}

Pod の削除が6分間成功しない状況では、その時点でノードが異常であれば、Kubernetes はアンマウント中のボリュームを強制的にデタッチします。強制デタッチされたボリュームを使い続ける、そのノード上でまだ実行中のワークロードは、[CSI 仕様](https://github.com/container-storage-interface/spec/blob/master/spec.md#controllerunpublishvolume)に違反します。この仕様では、`ControllerUnpublishVolume` は「そのボリュームに対するすべての `NodeUnstageVolume` と `NodeUnpublishVolume` が呼ばれて成功した後に呼ばれなければならない」と定められています。
そのような状況では、問題のノード上のボリュームでデータ破損が発生する可能性があります。

強制ストレージデタッチの挙動は任意であり、代わりに「非グレースフルなノードシャットダウン」機能を使うこともできます。

タイムアウト時の強制デタッチは、`kube-controller-manager` の `disable-force-detach-on-timeout` 設定フィールドを設定することで無効化できます。タイムアウト時の強制デタッチ機能を無効にすると、6分を超えて異常なノード上にホストされているボリュームについて、関連する [VolumeAttachment](/docs/reference/kubernetes-api/config-and-storage-resources/volume-attachment-v1/) は削除されなくなります。

この設定を適用した後も、ボリュームにアタッチされたままの異常な Pod は、前述の[非グレースフルなノードシャットダウン](#non-graceful-node-shutdown)の手順で復旧しなければなりません。

{{< note >}}

- [非グレースフルなノードシャットダウン](#non-graceful-node-shutdown)の手順を使う際は注意してください。
- 前述の手順から逸脱すると、データ破損につながる可能性があります。

{{< /note >}}

## {{% heading "whatsnext" %}}

次についてさらに学ぶ:

- ブログ: [Non-Graceful Node Shutdown](/blog/2023/08/16/kubernetes-1-28-non-graceful-node-shutdown-ga/)
- クラスターアーキテクチャ: [ノード](/ja/docs/concepts/architecture/nodes/)

クラスターをシャットダウンする方法については、[クラスターのシャットダウンと再起動](/docs/tasks/administer-cluster/cluster-shutdown-and-restart/)を参照してください。
