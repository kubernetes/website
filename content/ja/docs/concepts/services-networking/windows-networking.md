---
reviewers:
- aravindhp
- jayunit100
- jsturtevant
- marosset
title: Windows でのネットワーキング
content_type: concept
weight: 110
---

<!-- overview -->

Kubernetes は、Linux または Windows のどちらでもノードを実行できます。1つのクラスター内に両方の種類のノードを混在させることもできます。
このページでは、Windows オペレーティングシステムに固有のネットワーキングの概要を説明します。

<!-- body -->
## Windows でのコンテナネットワーキング {#networking}

Windows コンテナのネットワーキングは、[CNI プラグイン](/ja/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/) を通じて公開されます。
Windows コンテナは、ネットワーキングに関して仮想マシンと同様に機能します。各コンテナには、Hyper-V 仮想スイッチ（vSwitch）に接続された仮想ネットワークアダプター（vNIC）があります。Host Networking Service（HNS）と Host Compute Service（HCS）が連携してコンテナを作成し、コンテナの vNIC をネットワークに接続します。HCS はコンテナの管理を担当し、HNS は次のようなネットワーキングリソースの管理を担当します:

* 仮想ネットワーク（vSwitch の作成を含む）
* エンドポイント / vNIC
* 名前空間
* パケットカプセル化、ロードバランシングルール、ACL、NAT ルールなどのポリシー

Windows の HNS と vSwitch は名前空間を実装し、Pod やコンテナに必要な仮想 NIC を作成できます。しかし、DNS、ルート、メトリクスなどの多くの設定は、Linux がそれらの設定を保存するように `/etc` 内のファイルとしてではなく、Windows レジストリデータベースに保存されます。コンテナの Windows レジストリはホストのものとは別であるため、ホストからコンテナへ `/etc/resolv.conf` をマッピングするような概念は、Linux と同じ効果を持ちません。これらは、そのコンテナのコンテキストで実行される Windows API を使って設定しなければなりません。そのため、CNI の実装は、ネットワークの詳細を Pod やコンテナに渡すためにファイルマッピングに頼るのではなく、HNS を呼び出す必要があります。

## ネットワークモード

Windows は5つの異なるネットワーキングドライバー/モードをサポートします: L2bridge、L2tunnel、Overlay（ベータ）、Transparent、NAT です。Windows と Linux のワーカーノードが混在する異種クラスターでは、Windows と Linux の両方で互換性のあるネットワーキングソリューションを選択する必要があります。次の表は、Windows でサポートされるツリー外プラグインの一覧と、各 CNI をいつ使うべきかの推奨を示します:

| ネットワークドライバー | 説明 | コンテナパケットの変更 | ネットワークプラグイン | ネットワークプラグインの特性 |
| -------------- | ----------- | ------------------------------ | --------------- | ------------------------------ |
| L2bridge       | コンテナは外部 vSwitch に接続されます。コンテナはアンダーレイネットワークに接続されますが、コンテナの MAC は入力/出力時に書き換えられるため、物理ネットワークがコンテナの MAC を学習する必要はありません。 | MAC はホスト MAC に書き換えられ、IP は HNS OutboundNAT ポリシーを使ってホスト IP に書き換えられることがあります。 | [win-bridge](https://www.cni.dev/plugins/current/main/win-bridge/)、[Azure-CNI](https://github.com/Azure/azure-container-networking/blob/master/docs/cni.md)、[Flannel host-gateway](https://github.com/flannel-io/flannel/blob/master/Documentation/backends.md#host-gw) は win-bridge を使用 | win-bridge は L2bridge ネットワークモードを使い、コンテナをホストのアンダーレイに接続し、最良のパフォーマンスを提供します。ノード間接続にはユーザー定義ルート（UDR）が必要です。 |
| L2Tunnel | これは l2bridge の特殊なケースですが、Azure でのみ使われます。すべてのパケットは仮想化ホストに送られ、そこで SDN ポリシーが適用されます。 | MAC は書き換えられ、IP はアンダーレイネットワーク上で見えます | [Azure-CNI](https://github.com/Azure/azure-container-networking/blob/master/docs/cni.md) | Azure-CNI により、コンテナを Azure vNET と統合でき、[Azure Virtual Network が提供する](https://azure.microsoft.com/en-us/services/virtual-network/)一連の機能を活用できます。たとえば、Azure サービスへの安全な接続や Azure NSG の使用です。[いくつかの例については azure-cni を参照](https://docs.microsoft.com/azure/aks/concepts-network#azure-cni-advanced-networking)してください |
| Overlay | コンテナには、外部 vSwitch に接続された vNIC が与えられます。各オーバーレイネットワークは、カスタム IP プレフィックスで定義された独自の IP サブネットを持ちます。オーバーレイネットワークドライバーは VXLAN カプセル化を使います。 | 外側のヘッダーでカプセル化されます。 | [win-overlay](https://www.cni.dev/plugins/current/main/win-overlay/)、[Flannel VXLAN](https://github.com/flannel-io/flannel/blob/master/Documentation/backends.md#vxlan)（win-overlay を使用） | win-overlay は、仮想コンテナネットワークをホストのアンダーレイから分離したい場合（たとえばセキュリティ上の理由）に使うべきです。データセンターで IP が制限されている場合に、異なるオーバーレイネットワーク（異なる VNID タグを持つ）で IP を再利用できます。このオプションには、Windows Server 2019 の [KB4489899](https://support.microsoft.com/help/4489899) が必要です。 |
| Transparent（[ovn-kubernetes](https://github.com/openvswitch/ovn-kubernetes) 向けの特殊なユースケース） | 外部 vSwitch が必要です。コンテナは外部 vSwitch に接続され、論理ネットワーク（論理スイッチとルーター）経由の Pod 内通信が可能になります。 | パケットは、同じホスト上にない Pod に到達するために、[GENEVE](https://datatracker.ietf.org/doc/draft-gross-geneve/) または [STT](https://datatracker.ietf.org/doc/draft-davie-stt/) トンネリングのいずれかでカプセル化されます。<br/> パケットは、ovn ネットワークコントローラーが提供するトンネルメタデータ情報によって転送または破棄されます。<br/> NAT は南北方向の通信に対して行われます。 | [ovn-kubernetes](https://github.com/openvswitch/ovn-kubernetes) | [Ansible でデプロイ](https://github.com/openvswitch/ovn-kubernetes/tree/master/contrib)。分散 ACL は Kubernetes ポリシー経由で適用できます。IPAM をサポートします。kube-proxy なしでロードバランシングを実現できます。NAT は iptables/netsh を使わずに行われます。 |
| NAT（*Kubernetes では使われません*） | コンテナには、内部 vSwitch に接続された vNIC が与えられます。DNS/DHCP は [WinNAT](https://techcommunity.microsoft.com/t5/virtualization/windows-nat-winnat-capabilities-and-limitations/ba-p/382303) という内部コンポーネントを使って提供されます | MAC と IP はホストの MAC/IP に書き換えられます。 | [nat](https://github.com/Microsoft/windows-container-networking/tree/master/plugins/nat) | 完全性のために記載しています |

前述のように、[Flannel](https://github.com/coreos/flannel) [CNI プラグイン](https://github.com/flannel-io/cni-plugin) も、[VXLAN ネットワークバックエンド](https://github.com/coreos/flannel/blob/master/Documentation/backends.md#vxlan)（**ベータサポート**。win-overlay に委譲）および [host-gateway ネットワークバックエンド](https://github.com/coreos/flannel/blob/master/Documentation/backends.md#host-gw)（安定サポート。win-bridge に委譲）経由で Windows でも[サポートされています](https://github.com/flannel-io/cni-plugin#windows-support-experimental)。

このプラグインは、参照 CNI プラグイン（win-overlay、win-bridge）のいずれかへの委譲をサポートし、Windows 上の Flannel デーモン（Flanneld）と連携して、ノードのサブネットリースの自動割り当てと HNS ネットワークの作成を行います。このプラグインは独自の設定ファイル（cni.conf）を読み取り、FlannelD が生成した subnet.env ファイルの環境変数と集約します。その後、参照 CNI プラグインのいずれかにネットワーク配管を委譲し、ノードに割り当てられたサブネットを含む正しい設定を IPAM プラグイン（例: `host-local`）に送ります。

Node、Pod、Service オブジェクトについては、TCP/UDP トラフィックに対して次のネットワークフローがサポートされます:

* Pod → Pod（IP）
* Pod → Pod（名前）
* Pod → Service（Cluster IP）
* Pod → Service（PQDN、ただし "." がない場合のみ）
* Pod → Service（FQDN）
* Pod → 外部（IP）
* Pod → 外部（DNS）
* Node → Pod
* Pod → Node

## IP アドレス管理（IPAM） {#ipam}

Windows では次の IPAM オプションがサポートされます:

* [host-local](https://github.com/containernetworking/plugins/tree/master/plugins/ipam/host-local)
* [azure-vnet-ipam](https://github.com/Azure/azure-container-networking/blob/master/docs/ipam.md)（azure-cni 専用）
* [Windows Server IPAM](https://docs.microsoft.com/windows-server/networking/technologies/ipam/ipam-top)（IPAM が設定されていない場合のフォールバックオプション）

## Direct Server Return（DSR） {#dsr}

{{< feature-state feature_gate_name="WinDSR" >}}

IP アドレスの修正と LBNAT がコンテナの vSwitch ポートで直接行われるロードバランシングモードです。サービストラフィックは、送信元 IP が発信元 Pod の IP に設定された状態で到着します。
これにより、ロードバランサーを経由する戻りトラフィックがロードバランサーをバイパスし、クライアントに直接応答できるようになるため、パフォーマンスが最適化されます。ロードバランサーの負荷が減り、全体のレイテンシも削減されます。
詳しくは、[Direct Server Return (DSR) in a nutshell](https://techcommunity.microsoft.com/blog/networkingblog/direct-server-return-dsr-in-a-nutshell/693710) を読んでください。

## ロードバランシングと Service

Kubernetes の {{< glossary_tooltip text="Service" term_id="service" >}} は、Pod の論理的な集合と、ネットワーク経由でそれらにアクセスする手段を定義する抽象化です。
Windows ノードを含むクラスターでは、次の種類の Service を使うことができます:

* `NodePort`
* `ClusterIP`
* `LoadBalancer`
* `ExternalName`

Windows のコンテナネットワーキングは、いくつかの重要な点で Linux のネットワーキングと異なります。
[Windows コンテナネットワーキングに関する Microsoft のドキュメント](https://docs.microsoft.com/en-us/virtualization/windowscontainers/container-networking/architecture)には、追加の詳細と背景が記載されています。

Windows では、次の設定を使って Service とロードバランシングの挙動を設定できます:

{{< table caption="Windows Service Settings" >}}
| 機能 | 説明 | サポートされる最小の Windows OS ビルド | 有効化の方法 |
| ------- | ----------- | -------------------------- | ------------- |
| セッションアフィニティ | 特定のクライアントからの接続が、毎回同じ Pod に渡されることを保証します。 | Windows Server 2022 | `service.spec.sessionAffinity` を "ClientIP" に設定する |
| Direct Server Return（DSR） | 前述の [DSR](#dsr) の注記を参照してください。 | Windows Server 2019 | 次のコマンドライン引数を設定する（バージョン {{< skew currentVersion >}} を想定）: ` --enable-dsr=true` |
| Preserve-Destination | サービストラフィックの DNAT を省略し、それによってバックエンド Pod に到達するパケット内でターゲットサービスの仮想 IP を保持します。ノード間の転送も無効にします。 | Windows Server バージョン 1903 | Service のアノテーションで `"preserve-destination": "true"` を設定し、kube-proxy で DSR を有効にする |
| IPv4/IPv6 デュアルスタックネットワーキング | クラスターへの、クラスターからの、およびクラスター内の IPv6-to-IPv6 通信と並行したネイティブな IPv4-to-IPv4 | Windows Server 2019 | [IPv4/IPv6 デュアルスタック](/ja/docs/concepts/services-networking/dual-stack/#windows-support) を参照 |
| クライアント IP の保持 | 着信するイングレストラフィックの送信元 IP が保持されることを保証します。ノード間の転送も無効にします。 |  Windows Server 2019  | `service.spec.externalTrafficPolicy` を "Local" に設定し、kube-proxy で DSR を有効にする |
{{< /table >}}

## 制限事項

次のネットワーキング機能は、Windows ノードではサポートされ *ません*:

* ホストネットワーキングモード
* ノード自体からのローカル NodePort アクセス（他のノードや外部クライアントでは動作します）
* 単一の Service に対する64を超えるバックエンド Pod（または一意の宛先アドレス）
* オーバーレイネットワークに接続された Windows Pod 間の IPv6 通信
* 非 DSR モードでのローカルトラフィックポリシー
* `win-overlay`、`win-bridge`、または Azure-CNI プラグインを使った ICMP プロトコルによるアウトバウンド通信。
  具体的には、Windows のデータプレーン（[VFP](https://www.microsoft.com/research/project/azure-virtual-filtering-platform/)）は ICMP パケットの変換をサポートしていないため、次のようになります:
  * 同じネットワーク内の宛先に向けた ICMP パケット（ping による Pod 間通信など）は期待どおりに動作します;
  * TCP/UDP パケットは期待どおりに動作します;
  * リモートネットワークを通過する宛先に向けた ICMP パケット（ping による Pod から外部インターネットへの通信など）は変換できず、そのため送信元にルーティングされ戻りません;
  * TCP/UDP パケットは変換できるため、外部との接続性をデバッグする際は `ping <destination>` の代わりに `curl <destination>` を使うことができます。

その他の制限事項:

* Windows の参照ネットワークプラグイン win-bridge と win-overlay は、`CHECK` の実装がないため、[CNI 仕様](https://github.com/containernetworking/cni/blob/master/SPEC.md) v0.4.0 を実装していません。
* Flannel VXLAN CNI プラグインには、Windows で次の制限があります:
  * ノードと Pod の接続は、Flannel v0.12.0（以降）でのローカル Pod に対してのみ可能です。
  * Flannel は VNI 4096 と UDP ポート 4789 の使用に制限されています。これらのパラメータの詳細は、公式の [Flannel VXLAN](https://github.com/coreos/flannel/blob/master/Documentation/backends.md#vxlan) バックエンドドキュメントを参照してください。
