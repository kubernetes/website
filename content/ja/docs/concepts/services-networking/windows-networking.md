---
title: Windowsにおけるネットワーキング
content_type: concept
weight: 110
---

<!-- overview -->

Kubernetesは、LinuxまたはWindows上のノードの実行をサポートしています。1つのクラスター内に両方の種類のノードを混在させることができます。
このページでは、Windowsオペレーティングシステム固有のネットワーキングの概要について説明します。

<!-- body -->
## Windowsにおけるコンテナーネットワーキング {#networking}

Windowsコンテナーのネットワーキングは、[CNIプラグイン](/ja/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)を通じて公開されます。
Windowsコンテナーは、ネットワーキングに関しては仮想マシンと同様に動作します。各コンテナーには仮想ネットワークアダプター（vNIC）があり、
Hyper-V仮想スイッチ（vSwitch）に接続されています。Host Networking Service（HNS）と
Host Compute Service（HCS）が連携してコンテナーを作成し、コンテナーのvNICをネットワークに接続します。
HCSはコンテナーの管理を担当し、HNSは次のようなネットワーキングリソースの管理を担当します。

* 仮想ネットワーク（vSwitchの作成を含む）
* エンドポイント / vNIC
* Namespace
* パケットカプセル化、ロードバランシングルール、ACL、NATルールなどのポリシー

WindowsのHNSとvSwitchは名前空間化を実装し、Podまたはコンテナーの必要に応じて仮想NICを作成できます。
ただし、DNS、ルート、メトリックなどの多くの設定は、Linuxがそれらの設定を保存するような `/etc` 内のファイルではなく、
Windowsレジストリデータベースに保存されます。コンテナー用のWindowsレジストリはホストのものと分離されているため、
ホストからコンテナーへ `/etc/resolv.conf` をマッピングするような概念は、Linuxと同じ効果を持ちません。
これらは、そのコンテナーのコンテキストで実行されるWindows APIを使用して設定する必要があります。
そのため、CNI実装はファイルマッピングに頼るのではなく、HNSを呼び出してPodまたはコンテナーにネットワーク詳細を渡す必要があります。

## ネットワークモード

Windowsは、L2bridge、L2tunnel、Overlay（ベータ）、Transparent、およびNATという5つの異なるネットワーキングドライバー/モードをサポートしています。
WindowsとLinuxのワーカーノードが混在する異種混合クラスターでは、WindowsとLinuxの両方で互換性のあるネットワーキングソリューションを選択する必要があります。
次の表は、Windowsでサポートされているアウトオブツリープラグインと、各CNIを使用する際の推奨事項を示しています。

| ネットワークドライバー | 説明 | コンテナーパケットの変更 | ネットワークプラグイン | ネットワークプラグインの特徴 |
| ---------------------- | ---- | ---------------------- | ---------------------- | -------------------------- |
| L2bridge               | コンテナーは外部vSwitchに接続されます。物理ネットワークがコンテナーのMACアドレスを学習する必要はありませんが（イングレス/エグレス時に書き換えられるため）、コンテナーはアンダーレイネットワークに接続されます。 | MACはホストのMACに書き換えられ、IPはHNSのOutboundNATポリシーを使用してホストのIPに書き換えられる場合があります。 | [win-bridge](https://www.cni.dev/plugins/current/main/win-bridge/)、[Azure-CNI](https://github.com/Azure/azure-container-networking/blob/master/docs/cni.md)、win-bridgeを使用する[Flannel host-gateway](https://github.com/flannel-io/flannel/blob/master/Documentation/backends.md#host-gw) | win-bridgeはL2bridgeネットワークモードを使用し、コンテナーをホストのアンダーレイに接続して最高のパフォーマンスを提供します。ノード間接続にはユーザー定義ルート（UDR）が必要です。 |
| L2Tunnel | これはl2bridgeの特殊なケースですが、Azureでのみ使用されます。すべてのパケットは、SDNポリシーが適用される仮想化ホストに送信されます。 | MACが書き換えられ、IPはアンダーレイネットワーク上で可視になります。 | [Azure-CNI](https://github.com/Azure/azure-container-networking/blob/master/docs/cni.md) | Azure-CNIを使用すると、コンテナーをAzure vNETと統合し、[Azure Virtual Networkが提供する一連の機能](https://azure.microsoft.com/en-us/services/virtual-network/)を活用できます。たとえば、Azureサービスへの安全な接続やAzure NSGの使用などが可能です。例については[azure-cniの例](https://docs.microsoft.com/azure/aks/concepts-network#azure-cni-advanced-networking)を参照してください。 |
| Overlay | コンテナーには外部vSwitchに接続されたvNICが割り当てられます。各オーバーレイネットワークには、カスタムIPプレフィックスで定義された独自のIPサブネットが割り当てられます。オーバーレイネットワークドライバーはVXLANカプセル化を使用します。 | 外側のヘッダーでカプセル化されます。 | [win-overlay](https://www.cni.dev/plugins/current/main/win-overlay/)、[Flannel VXLAN](https://github.com/flannel-io/flannel/blob/master/Documentation/backends.md#vxlan)（win-overlayを使用） | win-overlayは、仮想コンテナーネットワークをホストのアンダーレイから分離したい場合（セキュリティ上の理由など）に使用する必要があります。データセンターのIPが不足している場合でも、異なるオーバーレイネットワーク（異なるVNIDタグを持つ）でIPを再利用できます。このオプションをWindows Server 2019で使用するには、[KB4489899](https://support.microsoft.com/help/4489899)が必要です。 |
| Transparent（[ovn-kubernetes](https://github.com/openvswitch/ovn-kubernetes)向けの特殊なユースケース） | 外部vSwitchが必要です。コンテナーは外部vSwitchに接続され、論理ネットワーク（論理スイッチおよび論理ルーター）を介したPod間通信が可能になります。 | 同じホスト上にないPodに到達するため、パケットは[GENEVE](https://datatracker.ietf.org/doc/draft-gross-geneve/)または[STT](https://datatracker.ietf.org/doc/draft-davie-stt/)トンネリングによってカプセル化されます。<br/>パケットはovnネットワークコントローラーから提供されるトンネルメタデータ情報に基づいて転送またはドロップされます。<br/>南北通信（north-south communication）にはNATが実行されます。 | [ovn-kubernetes](https://github.com/openvswitch/ovn-kubernetes) | [Ansible経由でのデプロイ](https://github.com/openvswitch/ovn-kubernetes/tree/master/contrib)。Kubernetesポリシーを介して分散ACLを適用できます。IPAMをサポートします。kube-proxyなしでロードバランシングを実現できます。iptables/netshを使用せずにNAT処理が行われます。 |
| NAT（*Kubernetesでは使用されません*） | コンテナーには内部vSwitchに接続されたvNICが割り当てられます。DNS/DHCPは[WinNAT](https://techcommunity.microsoft.com/t5/virtualization/windows-nat-winnat-capabilities-and-limitations/ba-p/382303)と呼ばれる内部コンポーネントを使用して提供されます。 | MACおよびIPがホストのMAC/IPに書き換えられます。 | [nat](https://github.com/Microsoft/windows-container-networking/tree/master/plugins/nat) | 参考情報として記載しています。 |

上記のように、[Flannel](https://github.com/coreos/flannel)の[CNIプラグイン](https://github.com/flannel-io/cni-plugin)も、
[VXLANネットワークバックエンド](https://github.com/coreos/flannel/blob/master/Documentation/backends.md#vxlan)（**ベータサポート**、win-overlayに委譲）および
[host-gatewayネットワークバックエンド](https://github.com/coreos/flannel/blob/master/Documentation/backends.md#host-gw)（安定サポート、win-bridgeに委譲）を通じてWindowsで[サポートされています](https://github.com/flannel-io/cni-plugin#windows-support-experimental)。

このプラグインは、リファレンスCNIプラグイン（win-overlay、win-bridge）の1つへの委譲をサポートしており、
自動的なノードサブネットのリース割り当ておよびHNSネットワーク作成のためにWindows上のFlannelデーモン（Flanneld）と連携して動作します。
このプラグインは独自の設定ファイル（cni.conf）を読み込み、FlannelDが生成したsubnet.envファイルの環境変数と統合します。
その後、ネットワーク配線の処理をリファレンスCNIプラグインの1つに委譲し、ノードに割り当てられたサブネットを含む正しい設定をIPAMプラグイン（例: `host-local`）に送信します。

Node、Pod、およびServiceオブジェクトに対して、TCP/UDPトラフィックでは次のネットワークフローがサポートされています。

* Pod → Pod（IP）
* Pod → Pod（名前）
* Pod → Service（Cluster IP）
* Pod → Service（PQDN、ただし "." が含まれない場合のみ）
* Pod → Service（FQDN）
* Pod → 外部（IP）
* Pod → 外部（DNS）
* Node → Pod
* Pod → Node

## IPアドレス管理（IPAM） {#ipam}

Windowsでは以下のIPAMオプションがサポートされています。

* [host-local](https://github.com/containernetworking/plugins/tree/master/plugins/ipam/host-local)
* [azure-vnet-ipam](https://github.com/Azure/azure-container-networking/blob/master/docs/ipam.md)（azure-cniのみ）
* [Windows Server IPAM](https://docs.microsoft.com/windows-server/networking/technologies/ipam/ipam-top)（IPAMが設定されていない場合のフォールバックオプション）

## Direct Server Return (DSR) {#dsr}

{{< feature-state feature_gate_name="WinDSR" >}}

IPアドレスの修正とLBNATがコンテナーのvSwitchポートで直接実行されるロードバランシングモードです。
サービストラフィックは、送信元IPとして送信元PodのIPが設定された状態で到着します。
これにより、ロードバランサーを経由してルーティングされたリターントラフィックがロードバランサーをバイパスしてクライアントに直接応答できるようになり、
ロードバランサーの負荷と全体のレイテンシを削減するパフォーマンス最適化が実現されます。
詳細については、[Direct Server Return (DSR) in a nutshell](https://techcommunity.microsoft.com/blog/networkingblog/direct-server-return-dsr-in-a-nutshell/693710)を参照してください。

## ロードバランシングとService

Kubernetesの {{< glossary_tooltip text="Service" term_id="service" >}} は、論理的なPodの集合とそれらにネットワーク経由でアクセスする手段を定義する抽象化です。
Windowsノードを含むクラスターでは、次の種類のServiceを使用できます。

* `NodePort`
* `ClusterIP`
* `LoadBalancer`
* `ExternalName`

Windowsコンテナーネットワーキングは、Linuxネットワーキングといくつかの重要な点で異なります。
追加の詳細や背景については、[MicrosoftのWindowsコンテナーネットワーキングに関するドキュメント](https://docs.microsoft.com/en-us/virtualization/windowscontainers/container-networking/architecture)を参照してください。

Windowsでは、以下の設定を使用してServiceとロードバランシングの動作を構成できます。

{{< table caption="WindowsのService設定" >}}
| 機能 | 説明 | 最小サポートWindows OSビルド | 有効化方法 |
| ---- | ---- | ----------------------------- | ---------- |
| セッションアフィニティ | 特定のクライアントからの接続が毎回同じPodに渡されることを保証します。 | Windows Server 2022 | `service.spec.sessionAffinity` に "ClientIP" を設定します |
| Direct Server Return (DSR) | 上記の[DSR](#dsr)に関する注記を参照してください。 | Windows Server 2019 | 次のコマンドライン引数を設定します（バージョン {{< skew currentVersion >}} を想定）: `--enable-dsr=true` |
| Preserve-Destination | サービストラフィックのDNATをスキップし、バックエンドPodに到達するパケット内でターゲットServiceの仮想IPを保持します。また、ノード間転送を無効にします。 | Windows Server, version 1903 | Serviceのアノテーションに `"preserve-destination": "true"` を設定し、kube-proxyでDSRを有効にします。 |
| IPv4/IPv6デュアルスタックネットワーキング | クラスターへの、クラスターからの、およびクラスター内のIPv6-to-IPv6通信と並行したネイティブIPv4-to-IPv4通信 | Windows Server 2019 | [IPv4/IPv6デュアルスタック](/ja/docs/concepts/services-networking/dual-stack/#windows-support)を参照してください |
| クライアントIPの保持 | 着信Ingressトラフィックの送信元IPが保持されることを保証します。また、ノード間転送を無効にします。 | Windows Server 2019 | `service.spec.externalTrafficPolicy` に "Local" を設定し、kube-proxyでDSRを有効にします |
{{< /table >}}

## 制限事項

Windowsノードでは、次のネットワーキング機能はサポート**されていません**。

* ホストネットワーキングモード
* ノード自体からのローカルNodePortアクセス（他のノードや外部クライアントからは動作します）
* 単一のServiceに対して64を超えるバックエンドPod（または一意の宛先アドレス）
* オーバーレイネットワークに接続されたWindows Pod間のIPv6通信
* 非DSRモードでのLocal Traffic Policy
* `win-overlay`、`win-bridge`、またはAzure-CNIプラグインを使用したICMPプロトコル経由の送信通信。
  具体的には、Windowsデータプレーン（[VFP](https://www.microsoft.com/research/project/azure-virtual-filtering-platform/)）はICMPパケットの変換（transposition）をサポートしていません。つまり、次のようになります。
  * 同一ネットワーク内の宛先に向けられたICMPパケット（pingによるPod間通信など）は期待どおりに動作します。
  * TCP/UDPパケットは期待どおりに動作します。
  * リモートネットワークを経由する宛先に向けられたICMPパケット（pingによるPodから外部インターネットへの通信など）は変換できないため、送信元にルーティングされません。
  * TCP/UDPパケットは引き続き変換できるため、外部との接続性をデバッグする際は `ping <destination>` の代わりに `curl <destination>` を使用できます。

その他の制限事項:

* Windowsのリファレンスネットワークプラグインであるwin-bridgeおよびwin-overlayは、`CHECK` の実装が欠落しているため、
  [CNI仕様](https://github.com/containernetworking/cni/blob/master/SPEC.md) v0.4.0を実装していません。
* Flannel VXLAN CNIプラグインには、Windows上で次の制限があります。
  * ノード-Pod間の接続は、Flannel v0.12.0（以上）のローカルPodに対してのみ可能です。
  * FlannelはVNI 4096およびUDPポート4789の使用に制限されています。これらのパラメーターの詳細については、公式の
    [Flannel VXLAN](https://github.com/coreos/flannel/blob/master/Documentation/backends.md#vxlan)バックエンドドキュメントを参照してください。
