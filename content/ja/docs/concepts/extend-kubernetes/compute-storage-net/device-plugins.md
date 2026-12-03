---
title: デバイスプラグイン
description: >
  デバイスプラグインを使うと、GPU、NIC、FPGA、不揮発性メインメモリなど、ベンダー固有のセットアップを必要とするデバイスやリソースをクラスターでサポートするように構成できます。
content_type: concept
weight: 20
---

<!-- overview -->
{{< feature-state for_k8s_version="v1.26" state="stable" >}}

Kubernetesには、システムのハードウェアリソースを{{< glossary_tooltip term_id="kubelet" >}}に通知するために使える、デバイスプラグインのフレームワークが用意されています。

Kubernetes自体のコードをカスタマイズする代わりに、ベンダーはデバイスプラグインを実装し、それを手動で、または{{< glossary_tooltip term_id="daemonset" >}}としてデプロイできます。
対象となるデバイスには、GPU、高性能NIC、FPGA、InfiniBandアダプター、その他ベンダー固有の初期化やセットアップを必要とする可能性がある同様のコンピューティングリソースが含まれます。

<!-- body -->

## デバイスプラグインの登録 {#device-plugin-registration}

kubeletは`Registration` gRPCサービスを公開しています。

```gRPC
service Registration {
	rpc Register(RegisterRequest) returns (Empty) {}
}
```

デバイスプラグインは、このgRPCサービスを通じて自身をkubeletに登録できます。
登録時に、デバイスプラグインは次の情報を送信する必要があります。

* Unixソケットの名前。
* ビルド時に対象としたDevice Plugin APIのバージョン。
* 通知したい`ResourceName`。
  `ResourceName`は、`vendor-domain/resourcetype`という形式の[拡張リソースの命名規則](/docs/concepts/configuration/manage-resources-containers/#extended-resources)に従う必要があります。
  (例: NVIDIA GPUは`nvidia.com/gpu`として通知されます。)

登録に成功すると、デバイスプラグインは管理しているデバイスの一覧をkubeletに送信します。
その後、kubeletがノードステータスの更新の一部として、それらのリソースをAPIサーバーに通知します。
たとえば、デバイスプラグインが`hardware-vendor.example/foo`をkubeletに登録し、ノード上で正常な2つのデバイスを報告すると、ノードのステータスが更新され、そのノードに利用可能な"Foo"デバイスが2つインストールされていることが通知されます。

次に、ユーザーはPodの仕様の一部としてデバイスを要求できます(参照: [`container`](/docs/reference/kubernetes-api/workload-resources/pod-v1/#Container))。
拡張リソースを要求する方法は、他のリソースの`requests`と`limits`を管理する方法と似ていますが、次の点が異なります。

* 拡張リソースは整数のリソースとしてのみサポートされ、オーバーコミットはできない。
* デバイスをコンテナ間で共有できない。

### 例 {#example-pod}

Kubernetesクラスターの一部のノードで、`hardware-vendor.example/foo`というリソースを通知するデバイスプラグインが動作しているとします。
次は、このリソースを要求してデモワークロードを実行するPodの例です。

```yaml
---
apiVersion: v1
kind: Pod
metadata:
  name: demo-pod
spec:
  containers:
    - name: demo-container-1
      image: registry.k8s.io/pause:3.8
      resources:
        limits:
          hardware-vendor.example/foo: 2
#
# このPodには、hardware-vendor.example/fooのデバイスが2つ必要です。
# そのため、要求を満たせるノードにのみスケジュールできます。
#
# ノードに利用可能なデバイスが2つより多い場合、
# 残りは他のPodが使用できます。
#
```

## デバイスプラグインの実装 {#device-plugin-implementation}

デバイスプラグインの一般的な処理の流れは、次のステップで構成されます。

1. 初期化。
   この段階で、デバイスプラグインはデバイスが準備完了の状態になるように、ベンダー固有の初期化とセットアップを実行します。

1. プラグインは、ホストパス`/var/lib/kubelet/device-plugins/`配下のUnixソケットを使ってgRPCサービスを起動する。
   このパスはハードコードされており、kubeletの`--root-dir`やその他の設定の影響を受けません。
   このサービスは次のインターフェースを実装します。

   ```gRPC
   service DevicePlugin {
         // GetDevicePluginOptions returns options to be communicated with Device Manager.
         rpc GetDevicePluginOptions(Empty) returns (DevicePluginOptions) {}

         // ListAndWatch returns a stream of List of Devices
         // Whenever a Device state change or a Device disappears, ListAndWatch
         // returns the new list
         rpc ListAndWatch(Empty) returns (stream ListAndWatchResponse) {}

         // Allocate is called during container creation so that the Device
         // Plugin can run device specific operations and instruct Kubelet
         // of the steps to make the Device available in the container
         rpc Allocate(AllocateRequest) returns (AllocateResponse) {}

         // GetPreferredAllocation returns a preferred set of devices to allocate
         // from a list of available ones. The resulting preferred allocation is not
         // guaranteed to be the allocation ultimately performed by the
         // devicemanager. It is only designed to help the devicemanager make a more
         // informed allocation decision when possible.
         rpc GetPreferredAllocation(PreferredAllocationRequest) returns (PreferredAllocationResponse) {}

         // PreStartContainer is called, if indicated by Device Plugin during registration phase,
         // before each container start. Device plugin can run device specific operations
         // such as resetting the device before making devices available to the container.
         rpc PreStartContainer(PreStartContainerRequest) returns (PreStartContainerResponse) {}
   }
   ```

   {{< note >}}
   プラグインは、`GetPreferredAllocation()`や`PreStartContainer()`に有用な実装を提供する必要はありません。
   これらの呼び出しを利用できるかどうかは、`GetDevicePluginOptions()`の呼び出しで返される`DevicePluginOptions`メッセージのフラグで示す必要があります。
   `kubelet`は、オプションの関数を直接呼び出す前に、利用できる関数を確認するため、必ず`GetDevicePluginOptions()`を呼び出します。
   {{< /note >}}

1. プラグインは、ホストパス`/var/lib/kubelet/device-plugins/kubelet.sock`のUnixソケットを通じて、自身をkubeletに登録する。

   {{< note >}}
   処理の順序は重要です。
   登録を成功させるには、プラグインはkubeletに登録する前に、gRPCサービスの提供を開始している必要があります。
   {{< /note >}}

1. 登録に成功すると、デバイスプラグインはサービングモードで動作する。
   このモードでは、デバイスの正常性を監視し、デバイスの状態が変化するたびにkubeletに報告します。
   また、gRPCの`Allocate`リクエストを処理する役割も担います。
   `Allocate`の間、デバイスプラグインはデバイス固有の準備を行うことがあります。
   たとえば、GPUのクリーンアップやQRNGの初期化などです。
   操作が成功すると、デバイスプラグインは、割り当てられたデバイスにアクセスするためのコンテナランタイムの構成を含む`AllocateResponse`を返します。
   kubeletは、この情報をコンテナランタイムに渡します。

   `AllocateResponse`には、0個以上の`ContainerAllocateResponse`オブジェクトが含まれます。
   デバイスプラグインは、これらのオブジェクトで、デバイスにアクセスできるようにするためにコンテナの定義に加える必要がある変更を定義します。
   これらの変更には次のものが含まれます。

   * [アノテーション](/docs/concepts/overview/working-with-objects/annotations/)
   * デバイスノード
   * 環境変数
   * マウント
   * 完全修飾のCDIデバイス名

   {{< note >}}
   Device Managerが完全修飾のCDIデバイス名を処理するには、kubeletとkube-apiserverの両方で[フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)の`DevicePluginCDIDevices`が有効になっている必要があります。
   この機能はKubernetes v1.28でアルファ機能として追加され、v1.29でベータに、v1.31で一般提供(GA)になりました。
   {{< /note >}}

### kubeletの再起動への対応 {#handling-kubelet-restarts}

デバイスプラグインは、kubeletの再起動を検出し、新しいkubeletインスタンスに自身を再登録することが求められます。
新しいkubeletインスタンスは起動時に、`/var/lib/kubelet/device-plugins`(デバイスプラグイン用のハードコードされたパス)配下の既存のUnixソケットをすべて削除します。
デバイスプラグインは、自身のUnixソケットが削除されたことを監視し、そのイベントが発生したら再登録できます。

### デバイスプラグインと正常でないデバイス {#device-plugin-and-unhealthy-devices}

デバイスが障害を起こしたり、停止したりすることがあります。
この場合、デバイスプラグインの役割は、`ListAndWatchResponse` APIを使ってkubeletに状況を通知することです。

デバイスが正常でないと判定されると、kubeletはそのノードにおけるこのリソースの割り当て可能数を減らし、新しいPodのスケジューリングに使えるデバイス数を反映させます。
リソースの容量(capacity)は変わりません。

障害の発生したデバイスに割り当てられていたPodは、引き続きそのデバイスに割り当てられたままになります。
このデバイスに依存するコードは失敗し始めるのが一般的です。
Podの`restartPolicy`が`Always`でない場合、Podは`Failed`フェーズに入ることがあります。
それ以外の場合は、クラッシュループに入ることがあります。

Kubernetes v1.31より前では、Podが障害の発生したデバイスに関連付けられているかどうかを知るには、[PodResources API](#monitoring-device-plugin-resources)を使用します。

{{< feature-state feature_gate_name="ResourceHealthStatus" >}}

`ResourceHealthStatus`フィーチャーゲートが有効な場合(v1.36からベータ版となり、デフォルトで有効です)、Podの`.status`内の、各コンテナのステータスに`allocatedResourcesStatus`フィールドが追加されます。
`allocatedResourcesStatus`フィールドは、コンテナに割り当てられた各デバイスの正常性情報を報告します。
各リソースの正常性エントリには、エラーの詳細や障害の理由などを説明する、任意の`message`フィールドを含めることができます。

Podが失敗した場合や、障害が疑われる場合は、このステータスを使って、Podの動作がデバイスの障害に関連しているかどうかを確認できます。
たとえば、アクセラレーターが過熱イベントを報告している場合、`allocatedResourcesStatus`フィールドにそれが示されることがあります。

## デバイスプラグインのデプロイ {#device-plugin-deployment}

デバイスプラグインは、DaemonSetとして、ノードのオペレーティングシステム用のパッケージとして、または手動でデプロイできます。

kubeletにハードコードされている正規のディレクトリ`/var/lib/kubelet/device-plugins`には特権アクセスが必要なため、デバイスプラグインは特権付きのセキュリティコンテキストで実行する必要があります。
DaemonSetとしてデバイスプラグインをデプロイする場合、`/var/lib/kubelet/device-plugins`を、プラグインの[PodSpec](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#podspec-v1-core)で{{< glossary_tooltip term_id="volume" >}}としてマウントする必要があります。

DaemonSetの方法を選ぶと、Kubernetesに次のことを任せられます。
デバイスプラグインのPodをノードに配置すること、障害後にデーモンPodを再起動すること、アップグレードを自動化するのを支援することです。

## API互換性 {#api-compatibility}

以前は、バージョン管理の方式により、デバイスプラグインのAPIバージョンがkubeletのバージョンと完全に一致している必要がありました。
この機能がv1.12でベータに昇格して以降、これは厳密な要件ではなくなりました。
APIはバージョン管理されており、ベータに昇格して以来安定しています。
そのため、kubeletのアップグレードはシームレスに行えるはずです。
ただし、安定版になるまでにAPIが変更される可能性があるため、アップグレードが後方互換性を保つことは保証されません。

{{< note >}}
KubernetesのDevice Managerコンポーネントは一般提供(GA)の機能ですが、_デバイスプラグインAPI_は安定していません。
デバイスプラグインAPIとバージョンの互換性については、[デバイスプラグインAPIのバージョン](/docs/reference/node/device-plugin-api-versions/)を参照してください。
{{< /note >}}

Kubernetesプロジェクトは、デバイスプラグインの開発者に次のことを推奨しています。

* 将来のリリースでのデバイスプラグインAPIの変更を注視すること。
* 後方互換性と前方互換性のため、デバイスプラグインAPIの複数のバージョンをサポートすること。

新しいデバイスプラグインAPIのバージョンを持つKubernetesリリースにアップグレードする必要があるノードでデバイスプラグインを動作させるには、これらのノードをアップグレードする前に、デバイスプラグインを両方のバージョンに対応するようアップグレードしてください。
このアプローチを取ることで、アップグレード中もデバイスの割り当てが継続して機能します。

## デバイスプラグインリソースのモニタリング {#monitoring-device-plugin-resources}

{{< feature-state for_k8s_version="v1.28" state="stable" >}}

デバイスプラグインが提供するリソースを監視するには、モニタリングエージェントが、ノード上で使用中のデバイスの一覧を検出し、どのコンテナにメトリクスを関連付けるべきかを示すメタデータを取得できる必要があります。
デバイス監視エージェントが公開する[Prometheus](https://prometheus.io/)のメトリクスは、[Kubernetesのインストルメンテーションガイドライン](https://github.com/kubernetes/community/blob/main/contributors/devel/sig-instrumentation/metric-instrumentation.md)に従い、`pod`、`namespace`、`container`のPrometheusラベルを使ってコンテナを識別する必要があります。

kubeletは、使用中のデバイスを検出し、それらのデバイスのメタデータを提供するためのgRPCサービスを提供します。

```gRPC
// PodResourcesLister is a service provided by the kubelet that provides information about the
// node resources consumed by pods and containers on the node
service PodResourcesLister {
    rpc List(ListPodResourcesRequest) returns (ListPodResourcesResponse) {}
    rpc GetAllocatableResources(AllocatableResourcesRequest) returns (AllocatableResourcesResponse) {}
    rpc Get(GetPodResourcesRequest) returns (GetPodResourcesResponse) {}
}
```

### `List` gRPCエンドポイント {#grpc-endpoint-list}

`List`エンドポイントは、実行中のPodのリソースに関する情報を提供します。
情報には、排他的に割り当てられたCPUのID、デバイスプラグインが報告したデバイスID、これらのデバイスが割り当てられたNUMAノードのIDなどの詳細が含まれます。
また、NUMAベースのマシンでは、コンテナ用に予約されたメモリとhugepagesに関する情報も含まれます。

Kubernetes v1.27以降、`List`エンドポイントは、DynamicResourceAllocation APIによって`ResourceClaim`に割り当てられた、実行中のPodのリソースに関する情報も提供できます。
Kubernetes v1.34以降、この機能はデフォルトで有効になっています。

```gRPC
// ListPodResourcesResponse is the response returned by List function
message ListPodResourcesResponse {
    repeated PodResources pod_resources = 1;
}

// PodResources contains information about the node resources assigned to a pod
message PodResources {
    string name = 1;
    string namespace = 2;
    repeated ContainerResources containers = 3;
}

// ContainerResources contains information about the resources assigned to a container
message ContainerResources {
    string name = 1;
    repeated ContainerDevices devices = 2;
    repeated int64 cpu_ids = 3;
    repeated ContainerMemory memory = 4;
    repeated DynamicResource dynamic_resources = 5;
}

// ContainerMemory contains information about memory and hugepages assigned to a container
message ContainerMemory {
    string memory_type = 1;
    uint64 size = 2;
    TopologyInfo topology = 3;
}

// Topology describes hardware topology of the resource
message TopologyInfo {
        repeated NUMANode nodes = 1;
}

// NUMA representation of NUMA node
message NUMANode {
        int64 ID = 1;
}

// ContainerDevices contains information about the devices assigned to a container
message ContainerDevices {
    string resource_name = 1;
    repeated string device_ids = 2;
    TopologyInfo topology = 3;
}

// DynamicResource contains information about the devices assigned to a container by Dynamic Resource Allocation
message DynamicResource {
    string class_name = 1;
    string claim_name = 2;
    string claim_namespace = 3;
    repeated ClaimResource claim_resources = 4;
}

// ClaimResource contains per-plugin resource information
message ClaimResource {
    repeated CDIDevice cdi_devices = 1 [(gogoproto.customname) = "CDIDevices"];
}

// CDIDevice specifies a CDI device information
message CDIDevice {
    // Fully qualified CDI device name
    // for example: vendor.com/gpu=gpudevice1
    // see more details in the CDI specification:
    // https://github.com/container-orchestrated-devices/container-device-interface/blob/main/SPEC.md
    string name = 1;
}
```
{{< note >}}
`List`エンドポイントの`ContainerResources`にある`cpu_ids`は、特定のコンテナに排他的に割り当てられたCPUに対応します。
共有プールに属するCPUを評価したい場合は、以下のように`GetAllocatableResources`エンドポイントと組み合わせて`List`エンドポイントを使う必要があります。
1. `GetAllocatableResources`を呼び出して、割り当て可能なすべてのCPUの一覧を取得する
2. システム内のすべての`ContainerResources`に対して`GetCpuIds`を呼び出す
3. `GetAllocatableResources`の呼び出し結果から、`GetCpuIds`の呼び出しで得られたすべてのCPUを差し引く
{{< /note >}}

### `GetAllocatableResources` gRPCエンドポイント {#grpc-endpoint-getallocatableresources}

{{< feature-state state="stable" for_k8s_version="v1.28" >}}

`GetAllocatableResources`は、ワーカーノードで最初に利用可能なリソースに関する情報を提供します。
kubeletがAPIServerに通知する情報よりも多くの情報を提供します。

{{< note >}}
`GetAllocatableResources`は、ノード上の[割り当て可能な(allocatable)](/docs/tasks/administer-cluster/reserve-compute-resources/#node-allocatable)リソースを評価する場合にのみ使用してください。
空きや未割り当てのリソースを評価したい場合は、`List()`エンドポイントと組み合わせて使用してください。
`GetAllocatableResources`の結果は、kubeletに公開されている基盤のリソースが変わらない限り同じままです。
これはまれにしか起きませんが、ホットプラグやホットアンプラグ、デバイスの正常性の変化などが発生した場合は、クライアントが`GetAllocatableResources`エンドポイントを呼び出す必要があります。

ただし、CPUやメモリの更新の場合は、`GetAllocatableResources`エンドポイントを呼び出すだけでは不十分です。
正しいリソースの容量と割り当て可能量を反映させるには、kubeletを再起動する必要があります。
{{< /note >}}

```gRPC
// AllocatableResourcesResponses contains information about all the devices known by the kubelet
message AllocatableResourcesResponse {
    repeated ContainerDevices devices = 1;
    repeated int64 cpu_ids = 2;
    repeated ContainerMemory memory = 3;
}
```

`ContainerDevices`には、デバイスがどのNUMAセルに関連しているかを示すトポロジー情報が含まれます。
NUMAセルは不透明な整数のIDで識別され、その値はデバイスプラグインが[kubeletに登録するとき](/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/#device-plugin-integration-with-the-topology-manager)に報告する値と一致します。

gRPCサービスは、kubeletのルートディレクトリ内の`pod-resources/kubelet.sock`にあるUnixソケットで提供されます(通常は`/var/lib/kubelet/pod-resources/kubelet.sock`)。
デバイスプラグインのリソースを監視するモニタリングエージェントは、デーモンとして、またはDaemonSetとしてデプロイできます。
kubeletのルートディレクトリ内の正規のディレクトリ`pod-resources`(通常は`/var/lib/kubelet/pod-resources`)には特権アクセスが必要なため、モニタリングエージェントは特権付きのセキュリティコンテキストで実行する必要があります。
デバイス監視エージェントがDaemonSetとして動作する場合、`pod-resources`ディレクトリを、デバイス監視エージェントの[PodSpec](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#podspec-v1-core)で{{< glossary_tooltip term_id="volume" >}}としてマウントする必要があります。

{{< note >}}

ホスト上でDaemonSetやその他のアプリをコンテナとして実行し、ソケットをボリュームとしてマウントして`pod-resources/kubelet.sock`にアクセスする場合は、ソケットファイルそのものではなく、`pod-resources`ディレクトリをマウントするのがよい方法です。
こうすると、kubeletの再起動後も、コンテナがこのソケットに再接続できるようになります。

一般的なLinuxノードでは、これは`/var/lib/kubelet/pod-resources/kubelet.sock`ではなく、`/var/lib/kubelet/pod-resources/`をマウントすることを意味します。

コンテナのマウントは、マウントされたものがソケットかディレクトリかに応じて、ソケットまたはディレクトリへのinodeによって管理されます。
kubeletが再起動すると、ソケットは削除されて新しいソケットが作成されますが、ディレクトリはそのまま残ります。
そのため、ソケットの元のinodeは使えなくなります。
ディレクトリへのinodeは引き続き機能します。

{{< /note >}}

### `Get` gRPCエンドポイント {#grpc-endpoint-get}

{{< feature-state state="beta" for_k8s_version="v1.34" >}}

`Get`エンドポイントは、実行中のPodのリソースに関する情報を提供します。
`List`エンドポイントで説明した情報と似た情報を公開します。
`Get`エンドポイントには、実行中のPodの`PodName`と`PodNamespace`が必要です。

```gRPC
// GetPodResourcesRequest contains information about the pod
message GetPodResourcesRequest {
    string pod_name = 1;
    string pod_namespace = 2;
}
```

`Get`エンドポイントは、DynamicResourceAllocation APIによって割り当てられた動的リソースに関連するPodの情報を提供できます。
Kubernetes v1.34以降、この機能はデフォルトで有効になっています。

## デバイスプラグインとTopology Managerの統合 {#device-plugin-integration-with-the-topology-manager}

{{< feature-state for_k8s_version="v1.27" state="stable" >}}

Topology Managerは、リソースをトポロジーに沿って調整できるようにするkubeletのコンポーネントです。
これを実現するため、Device Plugin APIには`TopologyInfo`構造体が追加されました。

```gRPC
message TopologyInfo {
    repeated NUMANode nodes = 1;
}

message NUMANode {
    int64 ID = 1;
}
```

Topology Managerを利用したいデバイスプラグインは、デバイスの登録時に、デバイスIDや正常性とともに、値を設定した`TopologyInfo`構造体を返すことができます。
Device Managerは、この情報を使ってTopology Managerに問い合わせ、リソースの割り当てを決定します。

`TopologyInfo`の`nodes`フィールドには、`nil`またはNUMAノードの一覧を設定できます。
これにより、デバイスプラグインは複数のNUMAノードにまたがるデバイスを通知できます。

`TopologyInfo`を`nil`に設定するか、特定のデバイスに対してNUMAノードの一覧を空にすると、そのデバイスにはNUMAの親和性の希望がないことを示します。

デバイスプラグインが、あるデバイスについて値を設定した`TopologyInfo`の例は次のとおりです。

```
pluginapi.Device{ID: "25102017", Health: pluginapi.Healthy, Topology:&pluginapi.TopologyInfo{Nodes: []*pluginapi.NUMANode{&pluginapi.NUMANode{ID: 0,},}}}
```

## デバイスプラグインの例 {#examples}

{{% thirdparty-content %}}

デバイスプラグインの実装例を次に示します。

* [Akri](https://github.com/project-akri/akri)。
  IPカメラやUSBデバイスなど、異種のリーフデバイスを簡単に公開できます。
* [AMD GPUデバイスプラグイン](https://github.com/ROCm/k8s-device-plugin)
* [汎用デバイスプラグイン](https://github.com/squat/generic-device-plugin)。
  汎用のLinuxデバイスとUSBデバイス向けです。
* [HAMi](https://github.com/Project-HAMi/HAMi)。
  異種のAIコンピューティング仮想化ミドルウェア向けです(例: NVIDIA、Cambricon、Hygon、Iluvatar、MThreads、Ascend、Metax)。
* [Intelデバイスプラグイン](https://github.com/intel/intel-device-plugins-for-kubernetes)。
  Intel GPU、FPGA、QAT、VPU、SGX、DSA、DLB、IAAデバイス向けです。
* [KubeVirtデバイスプラグイン](https://github.com/kubevirt/kubernetes-device-plugins)。
  ハードウェア支援の仮想化向けです。
* [NVIDIA GPUデバイスプラグイン](https://github.com/NVIDIA/k8s-device-plugin)。
  NVIDIAの公式デバイスプラグインで、NVIDIA GPUを公開し、GPUの正常性を監視します。
* [Container-Optimized OS向けNVIDIA GPUデバイスプラグイン](https://github.com/GoogleCloudPlatform/container-engine-accelerators/tree/master/cmd/nvidia_gpu)
* [RDMAデバイスプラグイン](https://github.com/hustcat/k8s-rdma-device-plugin)
* [SocketCANデバイスプラグイン](https://github.com/collabora/k8s-socketcan)
* [Solarflareデバイスプラグイン](https://github.com/vikaschoudhary16/sfc-device-plugin)
* [SR-IOV Networkデバイスプラグイン](https://github.com/intel/sriov-network-device-plugin)
* [Xilinx FPGAデバイスプラグイン](https://github.com/Xilinx/FPGA_as_a_Service/tree/master/k8s-device-plugin)。
  Xilinx FPGAデバイス向けです。

## {{% heading "whatsnext" %}}

* デバイスプラグインを使った[GPUリソースのスケジューリング](/docs/tasks/manage-gpus/scheduling-gpus/)について学ぶ
* ノードでの[拡張リソースの通知](/docs/tasks/administer-cluster/extended-resource-node/)について学ぶ
* [Topology Manager](/docs/tasks/administer-cluster/topology-manager/)について学ぶ
* Kubernetesで[TLS Ingressのハードウェアアクセラレーション](/blog/2019/04/24/hardware-accelerated-ssl/tls-termination-in-ingress-controllers-using-kubernetes-device-plugins-and-runtimeclass/)を使う方法を読む
* [DRAによる拡張リソースの割り当て](/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#extended-resource)について詳しく読む
