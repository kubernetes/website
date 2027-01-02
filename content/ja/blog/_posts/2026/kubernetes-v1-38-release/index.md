---
layout: blog
title: "Kubernetes v1.38: 心の蓮(The Lotus of the Heart)"
draft: false
date: 2026-12-16
slug: kubernetes-v1-38-release
author: >
  [Kubernetes v1.38 Release Team](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)
release_announcement:
  minor_version: "1.38"
  themes:
    - "The Lotus of the Heart"
translator: >
  [Taisuke Okamoto](https://github.com/b1gb4by) ([PLAID, Inc.](https://plaid.co.jp/))
---

**編集者:** Aaron Braundmeier、Arsh Sharma、Kirti Goyal、Omar Nasser、Sayan Chowdhury、Urvashi Choubey

これまでのリリースと同様に、[Kubernetes v1.38](/releases/1.38/)のリリースでは、新しいGA、ベータ、アルファの機能が導入されます。
高品質なリリースの継続的な提供は、私たちの開発サイクルの強さとコミュニティからの活発なサポートを示しています。

このリリースは69件の機能強化で構成されています。
そのうち、12件がGAに昇格し、28件がベータに昇格し、29件がアルファとして導入されます。

## リリースのテーマとロゴ {#release-theme-and-logo}

{{< figure src="k8s-v1.38.svg" alt="Kubernetes v1.38「心の蓮」のロゴ: 途切れることなく巡る一本の線で描かれたピンクのコーラムが、黄色い点の周りに蓮の花びらを形作り、Kubernetesロゴの緑色の七角形の輪郭の内側に収まっている" class="release-logo" >}}

2026年はハル(v1.36)の澄んだ春の空の下で明け、ガルワール(v1.37)のヒマラヤの山道を曲がりくねりながら登ってきました。
一年が終わりを迎えようとしている今、私たちは峰々から、Hridaya Kamalam、すなわち「心の蓮」が咲く静かな水辺へと下りてきます。

「心の蓮」は、家々の玄関先に描かれる幾何学模様の芸術である、南インドの伝統[コーラム](https://en.wikipedia.org/wiki/Kolam)<sup>1</sup>に着想を得て、私たちの誰もが知り、愛するKubernetesのロゴを再解釈しています。
Hridaya Kamalamのコーラムは、すべての点の周りを巡り、描き始めた場所に戻って閉じる、途切れのない一本の線で描かれます。
これは、連続記録を一度も途切れさせることなく、各リリースをまっすぐ次のリリースへとつないでいく私たちのコミュニティと同じです。

また、Kubernetes v1.38は、タミル暦の冬の月であるマールガリ(மார்கழி)<sup>2</sup>の初日に届きます。
これから30日間、南インド各地の人々は夜明け前に起き、一年で最も大きく、最も手の込んだコーラムを描き、それぞれの家が玄関先の模様で日の出を迎えます。
リリースが花開くのにふさわしい季節だと、私たちは考えています。

Kubernetes v1.38は、私たちのマールガリのコーラムです。
コミュニティを動かし続ける何千もの手によって描かれた、途切れのない一本の線です。
この線を描くのを手伝ってくださったすべての方に感謝します！

<sub>1. タミル語のコーラム(கோலம்)は、マラヤーラム語ではKolam(കോലം)、テルグ語ではMuggu(ముగ్గు)、カンナダ語ではRangoli(ರಂಗೋಲಿ)とも呼ばれます。</sub>\
<sub>2. マラヤーラム語ではDhanu(ധനു)、テルグ語ではDhanurmasam(ధనుర్మాసం)、カンナダ語ではDhanurmasa(ಧನುರ್ಮಾಸ)とも呼ばれます。</sub>

## 主なアップデート情報 {#spotlight-on-key-updates}

Kubernetes v1.38は新機能と改善点が満載です。
ここでは、[リリースチーム](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)が特に注目してほしい、選りすぐりのアップデートをご紹介します！

### 安定版: PodレベルのリソースとPodレベルのインプレースリサイズ {#stable-pod-level-resources-and-in-place-pod-level-resize}

Pod内のコンテナごとにリソースのrequestsとlimitsを指定する代わりに、`spec.resources`を使用して、CPU、メモリ、hugepagesの共有の予算を定義できるようになりました。
Pod内のコンテナは、これらのリソースを共有することもできます。
ワークロードのリソース要件が変わった場合は、Podを再作成することなく、PodのCPUとメモリのrequestsとlimitsを調整することもできます。

PodレベルのリソースとPodレベルのインプレースリサイズは、どちらもKubernetes v1.38でGAに昇格し、Linuxノードではデフォルトで有効です。
ノードで`LimitedSwap`を使用している場合は、アップグレードの前に[スワップの動作の変更](#pod-level-resources-swap)を必ずお読みください。

この取り組みは、[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)が主導した[KEP #2837](https://www.kubernetes.dev/resources/keps/2837/)と[KEP #5419](https://www.kubernetes.dev/resources/keps/5419/)の一環として行われました。

### 安定版: DRAのパーティション可能なデバイス {#stable-dra-partitionable-devices}

ワークロードがGPUを必要としていても、GPU全体までは必要としないことはよくあります。
Dynamic Resource Allocation(DRA)におけるパーティション可能なデバイスのサポートにより、デバイスドライバーは物理デバイスをパーティションに分割するさまざまな方法を通知できます。
ワークロードはデバイス全体またはより小さなパーティションを要求でき、スケジューラーは競合するパーティションが同時に割り当てられないことを保証します。

この機能はKubernetes v1.38でGAに昇格し、`DRAPartitionableDevices`フィーチャーゲートは有効の状態でロックされています。

この取り組みは、[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/)が主導した[KEP #4815](https://www.kubernetes.dev/resources/keps/4815/)の一環として行われました。

### 安定版: kubectlにおけるWebSocketストリーミング {#stable-websocket-streaming-in-kubectl}

`kubectl exec`、`attach`、`cp`、`port-forward`といったコマンドは、クライアントとPodの間でデータをストリーミングします。
Kubernetesは、最近のプロキシやロードバランサーとの互換性を向上させるために、これらの接続をSPDYからWebSocketへと移行してきました。

`kubectl`は、`exec`、`attach`、`cp`についてはv1.30以降、`port-forward`についてはv1.31以降、デフォルトでSPDYよりもWebSocketを優先しています。
この機能がv1.38でGAに昇格するのに伴い、対応するAPIサーバーとkubeletのフィーチャーゲートは無効にできなくなります。

この取り組みは、[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/)が主導した[KEP #4006](https://www.kubernetes.dev/resources/keps/4006/)の一環として行われました。

### ベータ: ワークロードを考慮したスケジューリング {#beta-workload-aware-scheduling}

機械学習の学習ジョブのような分散ワークロードでは、Podを個別にスケジューリングするだけでは必ずしも十分ではありません。
これは、ワークロードによっては最小数のPodをまとめてスケジューリングする必要があったり、通信のレイテンシーを低減するためにそれらのPodを同じネットワークトポロジードメイン内で実行する必要があったりするためです。

ワークロードを考慮したスケジューリング(Workload-Aware Scheduling、WAS)により、Kubernetesはスケジューリングとプリエンプションを判断する際に、これらの要件を考慮できます。

Gangスケジューリングとワークロードを考慮したプリエンプションは、v1.37でベータに昇格しました。
このリリースではその成果を基盤として、トポロジーを考慮したスケジューリング、CompositePodGroup API、ワークロードコントローラー向けの再利用可能なスケジューリングAPI、Jobとの統合がベータに昇格します。
Jobのスケジューリング要件を、`spec.scheduling`フィールドを通じて直接表現できるようになりました。

ワークロードを考慮したスケジューリングは、v1.38でも引き続きオプトインです。

この取り組みは、[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/)と[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/)が主導した、[KEP #4671](https://www.kubernetes.dev/resources/keps/4671/)、[KEP #5710](https://www.kubernetes.dev/resources/keps/5710/)、[KEP #5732](https://www.kubernetes.dev/resources/keps/5732/)、[KEP #6012](https://www.kubernetes.dev/resources/keps/6012/)、[KEP #6089](https://www.kubernetes.dev/resources/keps/6089/)、[KEP #5547](https://www.kubernetes.dev/resources/keps/5547/)を含む複数のKEPの一環として行われました。

### アルファ: Dynamic Pod {#alpha-dynamic-pods}

Podは一度作成されると、そのspecの大部分を変更できません。
これは、短時間で終わるタスクのために新しいコンテナを頻繁に起動する必要があるAIエージェントのようなワークロードにとって、制約となる場合があります。
こうしたワークロードは、タスクごとに新しいPodを作成して初期化するよりも、既存のPodを再利用するほうが有益な場合があります。

Kubernetes v1.38では、新しい`pods/dynamic`サブリソースを通じてこれを可能にする、2つのアルファ機能が導入されます。

`DynamicContainers`フィーチャーゲートが有効なクラスターでは、条件を満たす実行中のLinux Podで、通常のコンテナの追加と削除ができます。
`DynamicNodeLocalEphemeralVolumes`フィーチャーゲートは、この機能を`emptyDir`、`configMap`、`secret`といったノードローカルのエフェメラルボリュームに拡張します。

この取り組みは、[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)と[SIG Storage](https://www.kubernetes.dev/community/community-groups/sigs/storage/)が主導した[KEP #5972](https://www.kubernetes.dev/resources/keps/5972/)と[KEP #6395](https://www.kubernetes.dev/resources/keps/6395/)の一環として行われました。

## GAに昇格した機能 {#features-graduating-to-stable}

ここでは、安定版(*一般提供、GA*とも呼ばれる)に昇格した機能強化の一部を紹介します。
このリリースには、GAに昇格した合計*12件の機能強化*が含まれています。
完全な一覧については、[GAへの昇格](#graduations-to-stable)をご覧ください。

### informer向けのlistストリーミング {#streaming-list-for-informers}

大規模なコレクションのlistは、長い間、kube-apiserverに大量のメモリを使わせてしまう代表的な操作でした。
大規模なクラスターでは、わずか数件の **list** リクエストだけで問題が発生します。
この機能により、informerはetcdのデータをページ単位で順に取得することがなくなります。
informerは、APIサーバーのwatchキャッシュから提供される **watch** を開き、既存のオブジェクトをストリームとして受け取ります。
ストリームはブックマークイベントで終わり、これによってinformerは同期が完了したことを認識します。

v1.27でアルファ、v1.32でベータとして導入されたこの機能は、v1.38でGAに昇格します。
`WatchList`および`WatchListClient`フィーチャーゲートは、有効の状態でロックされています。
圧縮を有効にした5000ノードのスケールテストでは、ストリーミングされたPodのlistのP99レイテンシーが、60秒(ヒストグラムが記録できる最大値)から約30秒に短縮されました。

この取り組みは、[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/)が主導した[KEP #3157](https://www.kubernetes.dev/resources/keps/3157/)の一環として行われました。

### SPDYからWebSocketへの移行 {#transition-from-spdy-to-websockets}

`kubectl exec`、`attach`、`cp`、`port-forward`は、データを双方向にストリーミングする接続を必要とします。
長年にわたり、その接続とはSPDY/3.1のことでした。
SPDYは2015年から非推奨であり、多くのプロキシやロードバランサーはSPDYをサポートしていません。
これらのコマンドは、まずWebSocket接続を試み、サーバーが対応できない場合にSPDYへフォールバックするようになりました。
APIサーバーは、新しい`v5.channel.k8s.io`および`v2.portforward.k8s.io`サブプロトコルを使用して、ストリームを変換またはトンネリングします。

v1.29でアルファとして導入され、リモートコマンドのストリーミングがv1.30で、port-forwardがv1.31でベータに到達したこの機能は、v1.38でGAに昇格します。
APIサーバーとkubeletのフィーチャーゲートは有効の状態でロックされ、ユーザーがWebSocketをオプトアウトできるようにしていた2つの`kubectl`環境変数は削除されます。

この取り組みは、[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/)が主導した[KEP #4006](https://www.kubernetes.dev/resources/keps/4006/)の一環として行われました。

### kubercがGAになりました {#kuberc-is-now-stable}

kubeconfigはクラスターのアドレスと認証情報を保持するものであり、個人の習慣を置くのに最適な場所ではありません。
オプションの`kuberc`ファイルは、ユーザー設定を分離して保持します。
このファイルでは、独自のコマンドエイリアスやフラグのデフォルト値を定義できます。
コマンドラインで入力したフラグは、引き続きデフォルト値よりも優先されます。
また、許可リストを含め、kubectlが実行できる認証情報プラグインに関するポリシーも設定できます。
`kubectl kuberc`コマンドで、このファイルを表示および編集できます。

v1.33でアルファ、v1.34でベータとして導入されたkubercは、v1.38でGAに昇格します。
GAのkubercファイルは、`kubectl.config.k8s.io/v1` APIバージョンを使用します。
kubectlは`v1alpha1`や`v1beta1`を使用するファイルも引き続き読み込みますが、これらのバージョンは非推奨です。

この取り組みは、[SIG CLI](https://www.kubernetes.dev/community/community-groups/sigs/cli/)が主導した[KEP #3104](https://www.kubernetes.dev/resources/keps/3104/)の一環として行われました。

### Podレベルのリソースとインプレースリサイズ {#pod-level-resources-and-in-place-resize}

上記の[主なアップデート情報](#stable-pod-level-resources-and-in-place-pod-level-resize)で取り上げたPodレベルのリソースと、その値のインプレースリサイズは、どちらもv1.38でGAに昇格します。
Podレベルのリソースはv1.32でアルファとして導入されてv1.34でベータに到達し、インプレースリサイズはv1.35でアルファとして導入されてv1.36でベータに到達しました。
リサイズには、`UpdatePodSandboxResources`を実装したコンテナランタイムが必要です。
containerdとCRI-Oは、これを実装しています。

この取り組みは、[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)が主導した[KEP #2837](https://www.kubernetes.dev/resources/keps/2837/)と[KEP #5419](https://www.kubernetes.dev/resources/keps/5419/)の一環として行われました。

### GAに昇格したDRA機能 {#dra-features-graduating-to-stable}

#### DRA: パーティション可能なデバイス {#dra-partitionable-devices}

上記の[主なアップデート情報](#stable-dra-partitionable-devices)で取り上げた*パーティション可能なデバイス*により、DRAドライバーは、パーティション同士が重複する場合であっても、デバイスをその取りうるパーティションとともに通知できます。
スケジューラーは、競合する2つのパーティションを決して割り当てないようにします。
このKEPの主なユースケースは、NVIDIA MIGパーティションのオンデマンドでの作成と、マルチホストTPUのスケジューリングの2つです。

v1.33でアルファ、v1.36でベータとして導入されたこの機能は、v1.38でGAに昇格します。

この取り組みは、[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/)が主導した[KEP #4815](https://www.kubernetes.dev/resources/keps/4815/)の一環として行われました。

#### DRA: 消費可能な容量 {#dra-consumable-capacity}

*消費可能な容量*により、独立したResourceClaimは、無関係なPodや異なるNamespaceのものであっても、それぞれが同じデバイスの一部を利用できます。
以前は、共有とは、すでに割り当てを保持している1つのクレームを複数のPodが参照することを意味していました。
現在は、クレームが必要な容量を指定します。
スケジューラーは、クレーム全体の合計をデバイスが提供する容量の範囲内に保ち、クレームごとの最小量など、ドライバーが定義した`requestPolicy`を適用します。
DistinctAttribute制約は、望ましくない場合に、1つのクレームが同じ共有可能なデバイスを二重に取得することを防ぎます。

v1.34でアルファ、v1.36でベータとして導入されたこの機能は、v1.38でGAに昇格します。

この取り組みは、[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/)が主導した[KEP #5075](https://www.kubernetes.dev/resources/keps/5075/)の一環として行われました。

#### DRA: デバイスのバインディング条件 {#dra-device-binding-conditions}

*デバイスバインディング条件*により、スケジューラーは、外部のインフラストラクチャリソースが準備完了を報告するまで、Podのバインディングを保留できます。
これは、ファブリック接続型GPUや再プログラムが必要なFPGAなど、準備に時間がかかるデバイスで役立ちます。
デバイスは`BindingConditions`と`BindingFailureConditions`を宣言し、スケジューラーはPreBindフェーズでそれらを確認します。
準備に失敗した場合は、割り当てを解除し、Podを再度スケジューリングできます。

v1.34でアルファ、v1.36でベータとして導入されたこの機能は、v1.38でGAに昇格します。

この取り組みは、[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/)が主導した[KEP #5007](https://www.kubernetes.dev/resources/keps/5007/)の一環として行われました。

## ベータに昇格した機能 {#features-graduating-to-beta}

### gRPC ProbeにおけるTLS認証情報のサポート {#support-for-tls-credentials-in-grpc-probes}

KubernetesのgRPCヘルスProbeは、平文でgRPCにヘルスProbeを送信することをサポートしていました。
ユーザーがTLSを使用したい場合は、回避策が必要でした。
この機能は、gRPC ProbeにTLS接続モードのサポートを導入し、証明書の検証なしでTLSを使用できるようにします。
この動作は、Probeの`grpc`設定で、`port`および`service`とあわせて`mode: TLS`を設定することで構成できます。

v1.38では、この機能がアルファからベータに昇格します。

この取り組みは、[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)が主導した[KEP #4939](https://www.kubernetes.dev/resources/keps/4939/)の一環として行われました。

### CRIの`List`ストリーミング {#cri-list-streaming}

CRIのList* RPCは、結果を単一のレスポンスで返します。
非常に多くのコンテナやPodを実行しているノードでは、レスポンスがgRPCのメッセージ上限を超える可能性があります。
この機能は、結果を1件ずつストリーミングする新しいストリーミングRPC(StreamContainersやStreamPodSandboxesなど)を追加し、後方互換性を維持しながら、gRPCのメッセージサイズ上限への到達を回避します。

v1.38では、この機能がアルファからベータに昇格します。

この取り組みは、[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)が主導した[KEP #5825](https://www.kubernetes.dev/resources/keps/5825/)の一環として行われました。

### コンテナの停止シグナル {#container-stop-signals}

この機能が導入される前は、コンテナランタイムがコンテナを停止するために使用するSTOPSIGNALは、コンテナイメージのファイルでしか定義できませんでした。
この方式には、ビルド済みのイメージでは停止シグナルを定義したり変更したりできないという制約があります。
この機能は、Pod仕様内でコンテナにカスタムの停止シグナルを設定するためのサポートを追加します。

v1.38では、この機能がアルファからベータに昇格します。

この取り組みは、[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)が主導した[KEP #4960](https://www.kubernetes.dev/resources/keps/4960/)の一環として行われました。

### WindowsのCPUおよびメモリのアフィニティ {#windows-cpu-and-memory-affinity}

Kubernetes v1.38では、Windowsノード向けのCPUマネージャー、メモリマネージャー、トポロジーマネージャーのサポートがベータに昇格します。
これにより、特に複数のワークロードがノードを共有している場合に、WindowsのワークロードがCPUとメモリのアフィニティを活用できます。

この機能強化により、kubeletはWindowsコンテナにCPUアフィニティを割り当て、それを利用してメモリの局所性に影響を与えられます。
トポロジーマネージャーは、ノードのハードウェアトポロジーに基づいてこれらの割り当てを調整します。
WindowsはNUMAローカルなメモリ割り当てを保証しないため、メモリの局所性はベストエフォートです。

`WindowsCPUAndMemoryAffinity`フィーチャーゲートは、v1.38ではデフォルトで有効です。
CPUとメモリのアフィニティは、管理者が対応するマネージャーのポリシーを設定した場合にのみ適用されます。

この取り組みは、[SIG Windows](https://www.kubernetes.dev/community/community-groups/sigs/windows/)が主導した[KEP #4885](https://www.kubernetes.dev/resources/keps/4885/)の一環として行われました。

### APIサーバーの書き込みスループットの改善 {#api-server-write-throughput-improvements}

Kubernetes v1.38には、APIサーバーの書き込みスループットを改善する変更が新たにベータとして含まれており、`ConsistentGetFromCache`フィーチャーゲートはデフォルトで有効です。

この機能強化は、書き込みリクエストを処理する際のkube-apiserverのメモリ割り当てを削減します。
整合性のある **get** リクエストと、トランザクションの競合後の再試行は、etcdからオブジェクトを直接取得する代わりに、watchキャッシュから提供できます。
つまりkube-apiserverは、オブジェクトを再度取得してデコードする代わりに、すでにメモリ上でデコード済みのオブジェクトを再利用できます。

これらの変更は、特にトラフィックスパイクや障害の発生時に、書き込みトラフィックを処理する際にkube-apiserverとetcdが行う必要のある作業を減らすのに役立ちます。

この取り組みは、[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/)が主導した[KEP #6404](https://www.kubernetes.dev/resources/keps/6404/)の一環として行われました。

## アルファの新機能 {#new-features-in-alpha}

### コンテナごとのulimit設定 {#per-container-ulimits-configuration}

ulimitはコンテナランタイムから継承され、そのコンテナランタイムはホストのオペレーティングシステムまたはsystemdの設定からulimitを継承するため、ユーザーは個々のコンテナに対してulimitを設定できません。

特定のリソース要件を持つワークロードでは、よりきめ細かな制御が必要になることがよくあります。
たとえば、同時実行数の多いサーバーでは、オープンするファイル数やプロセス数について、ランタイムのデフォルトよりも高い上限が必要になる場合があります。
ネイティブなサポートがないため、ユーザーは、マルチテナントクラスターにおいて移植性、セキュリティ、スケーラビリティに欠ける回避策に頼っています。

Kubernetes v1.38では、コンテナのSecurityContextに`ulimits`フィールドが追加され、ユーザーは`nofile`(オープンするファイル数)、`nproc`(プロセス数)、`memlock`といったPOSIXのリソース制限(rlimit)をコンテナごとに設定できます。

この取り組みは、[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)が主導した[KEP #5758](https://www.kubernetes.dev/resources/keps/5758/)の一環として行われました。

### Admission Webhookに対するAPIサーバーの認証 {#api-server-authentication-to-admission-webhooks}

デフォルトでは、kube-apiserverはAdmission Webhookに対して自身を認証しないため、Serviceネットワークにアクセスできる任意のエンティティが、Webhookのエンドポイントにリクエストを送信してkube-apiserverになりすますことができます。
ingress-nginxのAdmissionコントローラーにおける[CVE-2025-1974](https://nvd.nist.gov/vuln/detail/cve-2025-1974)は、この種の脆弱性が現実にもたらす影響を示しました。
クライアント証明書やベアラートークンといった既存の選択肢は、認証情報の手動管理を必要とし、変更するにはAPIサーバーの再起動が必要です。

Kubernetes v1.38では、kube-apiserverと集約APIサーバーが、認証情報を手動で設定することなく、Admission Webhookに対して自身を認証できます。
これらのサーバーは、Webhookの設定にバインドされた有効期間の短いServiceAccountトークンを提示し、Webhookはclient-goとcontroller-runtime向けの新しいトークン検証ライブラリを使用してこれを検証できます。
既存のkubeconfigベースのWebhook認証の設定は、変更なしで引き続き動作します。

この取り組みは、[SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/)が主導した[KEP #6060](https://www.kubernetes.dev/resources/keps/6060/)の一環として行われました。

### Deployment向けのワークロードを考慮したスケジューリング {#workload-aware-scheduling-for-deployments}

マルチGPUのモデルサーバーや、分離型のprefill/decodeパイプラインといった長時間稼働する推論サービスは、一般的にDeploymentとして実行されます。
こうしたサービスでは、部分的に配置されたグループによってアクセラレーターの容量が無駄になることを避けるために、すべてのレプリカをアトミックに配置する必要があります。
これまで、DeploymentをGangスケジューリングするネイティブな方法は、PodGroupを手動で作成し、その名前をPodテンプレートに注入することだけでした。
このアプローチは脆弱です。
参照先のPodGroupが存在する前に作成されたPodは、イベントもエラーも出さないまま、`Pending`の状態でとどまり続けます。

Kubernetes v1.38では、ユーザー向けの`spec.scheduling`フィールド(`GenericWorkload`を必要とする`WorkloadWithDeployment`ゲートの下で提供)を通じて、*ワークロードを考慮したスケジューリング*がDeploymentに統合されます。
これによりユーザーは、Gangスケジューリング、トポロジーに基づく配置、Disruptionの扱い、DRAのリソースクレームといったスケジューリングの意図を表現できます。
DeploymentコントローラーとReplicaSetコントローラーは、WorkloadとPodGroupのライフサイクルを自動的に管理するようになりました。
このアルファリリースでは、Gangスケジューリングには`Recreate`戦略が必要です(Gangスケジューリングを伴う`RollingUpdate`は、Admissionの時点で拒否されます)。

この取り組みは、[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/)が主導した[KEP #6276](https://www.kubernetes.dev/resources/keps/6276/)の一環として行われました。

### JobのPod失敗ポリシーにおける名前付きルール {#named-rules-for-job-pod-failure-policies}

[JobSet](https://jobset.sigs.k8s.io/)のような高レベルのAPIは、Jobを構成要素として使用しており、Jobの失敗の種類を区別する必要があります。
この変更以前は、異なる失敗モードを対象とする別々のPod失敗ポリシーのルールが、すべて同じ汎用的な`PodFailurePolicy`というConditionの理由を使用していたため、ユーザーはどのルールがJobの失敗を引き起こしたのかを特定できませんでした。

Kubernetes v1.38では、Job APIの`PodFailurePolicyRule`に、省略可能な`name`フィールドが追加されます。
`action: FailJob`を持つルールが失敗したPodに一致した場合、Jobコントローラーは、Jobの失敗を示すConditionのメッセージにそのルール名を含めます。
`PodFailurePolicy`というConditionの理由と、既存のマッチングおよびアクションのセマンティクスは維持されます。

この取り組みは、[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/)が主導した[KEP #4443](https://www.kubernetes.dev/resources/keps/4443/)の一環として行われました。

### EvictionRequest API {#evictionrequest-api}

Podの退避は、Podを終了させるだけの単純なものとは限りません。
アプリケーションはデータの移行やクリーンアップといった重要な作業の途中である可能性がありますが、kubectl drainのようなツールは、アプリケーションを意識しないAPIを起点とした退避に依存しています。

Kubernetes v1.38では、`EvictionRequestAPI`フィーチャーゲートの下で、EvictionRequestとEvictionという新しい宣言的なAPIが導入されます。
その目的は、ノードからのPodの退避を調整することです。
これらのAPIは、退避の要求者、Pod、応答者の間の取り決めを定めます。

Podには新しい`.spec.evictionResponders`フィールドが追加され、Podが終了される前に、データの移行や重要な計算の完了待ちといった処理を複数のアクターが実行できます。
優先度が最も高い応答者が最初に実行されます。

応答者が存在しない場合、または応答者の処理が進まなくなった場合、退避はPodDisruptionBudgetを考慮したうえで、既存のAPIを起点とした退避にフォールバックします。

この取り組みは、[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)が主導した[KEP #4563](https://www.kubernetes.dev/resources/keps/4563/)の一環として行われました。

## その他の注目すべき変更点 {#other-notable-changes}

### 安定版: IP/CIDRバリデーションの改善 {#stable-ip-cidr-validation-improvements}

Kubernetesはこれまで、Goの`net.ParseIP`と`net.ParseCIDR`がパースできる文字列であれば、パーサーによって解釈が異なるものも含めて、どのような文字列でも受け入れてきました。
Go 1.17より前のバージョンは`012.000.001.002`を`12.0.1.2`として読み取りますが、libcベースのコードは8進数として`10.0.1.2`と読み取ります。
この差異が[CVE-2021-29923](https://nvd.nist.gov/vuln/detail/cve-2021-29923)の背景にあります。
より厳格なバリデーションにより、先頭にゼロが付いたIPv4アドレス、`::ffff:1.2.3.4`のようなIPv4射影IPv6アドレス、ネットワークアドレスが期待される箇所での`192.12.2.8/24`のような曖昧なCIDRが拒否されるようになりました。

v1.33でアルファ、v1.36でベータとして導入されたこの機能は、v1.38でGAに昇格します。
`StrictIPCIDRValidation`フィーチャーゲートはベータ以降デフォルトで有効であり、APIサーバーは数リリースにわたってこうした値について警告してきました。

これまで受け入れられていた値が拒否される可能性があるため、アップグレードの前に次の点を確認してください:

- 値が"will be considered invalid in a future Kubernetes release"(将来のKubernetesリリースで無効とみなされる)であると示す、APIサーバーの警告を探す
- マニフェスト、Helmチャート、自動化の仕組みの中で、先頭にゼロが付いたアドレスや`::ffff:`アドレスを検索する(たとえば`dnsConfig.nameservers`、`hostAliases`、`loadBalancerSourceRanges`、`clusterIPs`)
- DaemonSetのようにPodを再作成するテンプレートや、IPを書き込むサードパーティのコントローラーを確認する。
  テンプレートに無効な値を含むPodは再作成できません。

既存のオブジェクトは引き続き動作します。
すでに保存されている無効な値は、更新によって変更されない限りそのまま残せますが、新しい値や変更された値は有効でなければなりません。
EndpointsとEndpointSliceはより厳格です。
無効なアドレスが残るのは、`subsets`または`endpoints`のリスト全体が変更されていない場合のみです。
値を修正するには、`05.06.07.08`ではなく`5.6.7.8`のように、正規の形式で記述してください。

この取り組みは、[SIG Network](https://www.kubernetes.dev/community/community-groups/sigs/network/)が主導した[KEP #4858](https://www.kubernetes.dev/resources/keps/4858/)の一環として行われました。

### ベータ: 平文HTTP/2(h2c)によるコンテナProbe {#beta-http-2-cleartext-h2c-container-probes}

Kubernetes v1.38では、コンテナProbeにおける平文HTTP/2(h2c)のサポートがベータに昇格します。
これは、gRPCベースのサービスのように、クラスター内でTLSなしのHTTP/2を使用するアプリケーションにとって有用です。

この機能が導入される前は、kubeletのHTTP Probeは、平文のリクエストにHTTP/1.1しか使用できませんでした。
そのため、アプリケーションはProbe用に別のHTTP/1.1ポートを用意するか、ポートが開いているかどうかしか確認しないTCP Probeを使用する必要がありました。

この機能強化により、ユーザーは既存の`httpGet` Probeの設定に`protocol: HTTP2`を設定できます。
これによりkubeletは、別のポートや、アプリケーションがトラフィックを処理する方法の変更を必要とせずに、h2c経由でProbeを実行できます。

この取り組みは、[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)と[SIG Network](https://www.kubernetes.dev/community/community-groups/sigs/network/)が主導した[KEP #5999](https://www.kubernetes.dev/resources/keps/5999/)の一環として行われました。

### ベータ: ワークロードを考慮したプリエンプションが`GenericWorkload`フィーチャーゲートを使用するように {#beta-workload-aware-preemption-now-uses-the-genericworkload-feature-gate}

*ワークロードを考慮したプリエンプション*により、Kubernetesは各Podを個別に扱うのではなく、PodGroup全体をまとめてプリエンプションできます。
これは、Podを一緒に実行する必要があるAIの学習ジョブのようなワークロードで有用です。
Pod単位のプリエンプションでは、1つのPodをプリエンプションすると、ワークロードの残りの部分が何も進行しないまま実行され続ける可能性がありました。

ワークロードを考慮したプリエンプションでは、ユーザーはPodGroupの優先度を設定し、そのPodGroupがどのように中断されうるかを定義できます。
そのうえでスケジューラーは、不要な中断を避けながら、優先度の高いワークロードのための空きを確保できます。

v1.38では、`PodGroupPreemptionPolicy`フィーチャーゲートが`GenericWorkload`に統合されたため、両方の機能が同じフィーチャーゲートの下で管理されるようになりました。

この取り組みは、[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/)が主導した[KEP #5710](https://www.kubernetes.dev/resources/keps/5710/)の一環として行われました。

### アルファ: コントローラーマネージャーのリーダー選出の復旧 {#alpha-leader-election-recovery-for-controller-managers}

Kubernetesのコントローラーマネージャーは、相互排他を実現するためにLeaseベースのリーダー選出を使用しています。
Leaseの更新が、設定された`RenewDeadline`よりも長く失敗し続けると、コントローラーマネージャーは終了します。
その結果、kube-apiserverやetcdの一時的な利用不能がより大きな中断へと拡大し、すべてのコントローラーがキャッシュの再構築と調整の再開を余儀なくされます。

Kubernetes v1.38では、`LeaderElectionRecovery`フィーチャーゲートの下で、オプトインの復旧モードが導入されます。
このモードは、コントローラーマネージャーがリーダーである間だけ開く書き込みゲートを中心に構築されています。
書き込みゲートは、コントローラーマネージャーが、配下のコントローラーが使用するクライアントに適用するトランスポートラッパーです。
ゲートが閉じている間は、安全なHTTPメソッド(GET、HEAD、OPTIONS、TRACE)だけが通過し、それ以外のリクエストはすべて拒否され、処理中の書き込みリクエストはキャンセルされます。
Leaseを失っても、プロセスが強制的に終了することはなくなります。
代わりに、選出ループが同じアイデンティティのまま実行を続け、その後の更新が成功すると、コントローラーマネージャーはゲートを再び開きます。
コントローラーは一度も停止していないため、調整は既存のキャッシュを使ってそのまま再開されます。

この取り組みは、[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/)が主導した[KEP #6361](https://www.kubernetes.dev/resources/keps/6361/)の一環として行われました。

### kubelet証明書の鍵アルゴリズムの選択 {#choose-the-key-algorithm-for-kubelet-certificates}

kubeletの設定ファイルに、kubeletのクライアント証明書とサーバー証明書の鍵アルゴリズムを設定する、`clientCertificateKeyAlgorithm`と`serverCertificateKeyAlgorithm`という2つの新しいフィールドが追加されました。
ECDSA P-256またはP-384、RSA、あるいは耐量子のML-DSAアルゴリズムを選択できます。
デフォルトはECDSA P-256のままです。
これらのフィールドは、それぞれ`rotateCertificates`と`serverTLSBootstrap`が有効な場合にのみ効果があります。

[2026年12月のNSAの勧告](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)は、P-384とP-521以外の楕円曲線を置き換えるべき暗号の一つに挙げているため、両方のフィールドを`ECDSA-P384`に設定することを検討してください。
ML-DSAには、APIサーバーの`CertificateSigningRequestMLDSA`フィーチャーゲート(v1.38ではデフォルトで有効)に加えて、TLS 1.3と、それをサポートするクライアントが必要です。
切り替える前に、外部の署名者、CSRの承認者、またはAPIサーバーの前段にあるプロキシが新しい鍵の種類を受け入れることを確認してください。

この取り組みは、[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)と[SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/)が主導した[kubernetes/kubernetes#142046](https://github.com/kubernetes/kubernetes/pull/142046)の一環として行われました。

## v1.38での昇格、非推奨、削除 {#graduations-deprecations-and-removals-in-v1-38}

### GAへの昇格 {#graduations-to-stable}

これは安定版(一般提供、GAとも呼ばれる)に昇格したすべての機能を一覧にしたものです。
アルファからベータへの昇格や新機能を含む更新の完全なリストについては、[リリースノート](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)をご覧ください。

このリリースには、GAに昇格した合計12件の機能強化が含まれています:

- [informerがチャンク分割ではなくデータのストリームを取得できるようにする](https://www.kubernetes.dev/resources/keps/3157/)
- [kubercの導入](https://www.kubernetes.dev/resources/keps/3104/)
- [Podレベルのリソースのインプレースリサイズ](https://www.kubernetes.dev/resources/keps/5419/)
- [IP/CIDRバリデーションの改善](https://www.kubernetes.dev/resources/keps/4858/)
- [将来の適合性テストの明示](https://www.kubernetes.dev/resources/keps/5922/)
- [kubernetes-mixinのkubernetes-monitoringからkubernetes-sigs Organizationへの移行](https://www.kubernetes.dev/resources/keps/5905/)
- [DRAの消費可能な容量](https://www.kubernetes.dev/resources/keps/5075/)
- [Podレベルのリソース指定](https://www.kubernetes.dev/resources/keps/2837/)
- [SPDYからWebSocketへの移行](https://www.kubernetes.dev/resources/keps/4006/)
- [DRAのデバイスバインディング条件](https://www.kubernetes.dev/resources/keps/5007/)
- [ktestingの公開](https://www.kubernetes.dev/resources/keps/6356/)
- [DRAのパーティション可能なデバイス](https://www.kubernetes.dev/resources/keps/4815/)

## 非推奨、削除、コミュニティの更新 {#deprecations-removals-and-community-updates}

Kubernetesの開発と成熟に伴い、プロジェクト全体の健全性を向上させるために、機能が非推奨になったり、削除されたり、より良いものに置き換えられたりすることがあります。

このプロセスの詳細については、Kubernetesの[非推奨と削除のポリシー](/docs/reference/using-api/deprecation-policy/)をご覧ください。

これらの非推奨と削除の多くは、[Kubernetes v1.38の先行紹介](/blog/2026/11/23/kubernetes-v1-38-sneak-peek/)ブログで告知されました。

### `kubectl`: WebSocketをオプトアウトする環境変数の削除 {#kubectl-websocket-opt-out-environment-variables-removed}

`kubectl`は、`exec`、`attach`、`cp`についてはv1.30以降、`port-forward`についてはv1.31以降、デフォルトでSPDYの代わりにWebSocketを使用しています。
必要な場合は、環境変数`KUBECTL_REMOTE_COMMAND_WEBSOCKETS`と`KUBECTL_PORT_FORWARD_WEBSOCKETS`でこれを無効にできました。
v1.38でWebSocketへの移行がGAになったため、どちらの変数も削除されました。
`kubectl`は常に最初にWebSocketを試み、必要な場合にのみSPDYにフォールバックします。

スクリプトやCIパイプラインでどちらかの変数をまだ設定している場合は、安全に削除できます。
これらの変数は、もう何の効果もありません。

詳細については、[KEP #4006](https://www.kubernetes.dev/resources/keps/4006/)をご覧ください。

### `kubectl`: kubercの認証情報プラグイン許可リストのエントリから`name`を削除 {#kubectl-name-removed-from-kuberc-credential-plugin-allowlist-entries}

`kuberc`はv1.38でGAになり、新しい`kubectl.config.k8s.io/v1` APIが導入されました。
このAPIでは、認証情報プラグインの許可リストのエントリは`command`のみを受け付けます。
古い`name`エイリアス(v1.36以降非推奨)は、このAPIには含まれていません。
許可リストのエントリでまだ`name`を使用している場合は、`command`に切り替えてください。

詳細については、[kubectl user preferences (kuberc)](/docs/reference/kubectl/kuberc/)を読むか、[KEP #3104](https://www.kubernetes.dev/resources/keps/3104/)をご覧ください。

### `kubectl`が`/openapi/v2`スキーマの使用を停止 {#kubectl-stops-using-the-openapi-v2-schema}

`kubectl`は、非推奨の`/openapi/v2`ドキュメントをダウンロードしなくなりました。
`kubectl apply`、`create`、`replace`、`diff`は、代わりに`/openapi/v3`とサーバーサイドのバリデーションを使用し、`kubectl explain`はv3が利用できない場合でもv2にフォールバックしなくなりました。
`kubectl explain --output=plaintext-openapiv2`オプションは非推奨になり、将来のリリースで削除される予定のため、使用している場合は、今がデフォルトの出力に切り替える良い機会です。

詳細については、[kubernetes/kubernetes#143396](https://github.com/kubernetes/kubernetes/pull/143396)と[kubernetes/kubernetes#143328](https://github.com/kubernetes/kubernetes/pull/143328)をご覧ください。

### `metrics.k8s.io/v1alpha1`および`apidiscovery.k8s.io/v2beta1` APIの削除 {#removal-of-the-metrics-k8s-io-v1alpha1-and-apidiscovery-k8s-io-v2beta1-apis}

v1.38では、2つの古いAPIバージョンが削除されました。
`metrics.k8s.io/v1alpha1` APIは、非推奨かつ未使用であったため削除されました。
まだこのAPIを呼び出しているものがある場合は、v1.37でGAになった`metrics.k8s.io/v1`に移行してください。
`apidiscovery.k8s.io/v2beta1`の集約ディスカバリの型(および`AggregatedDiscoveryRemoveBetaType`フィーチャーゲート)も削除されました。
クライアントは`apidiscovery.k8s.io/v2`を使用する必要があります。

詳細については、[kubernetes/kubernetes#140862](https://github.com/kubernetes/kubernetes/pull/140862)と[kubernetes/kubernetes#141208](https://github.com/kubernetes/kubernetes/pull/141208)をご覧ください。

### Podレベルのリソース: `LimitedSwap`ノードでのスワップの動作の変更 {#pod-level-resources-swap}

この変更は見落としやすいものです。
`swapBehavior: LimitedSwap`を設定してcgroup v2で動作しているLinuxノードでは、kubeletは、Podレベルのリソースを使用するPodのスワップの上限を、そのPodのPodレベルのメモリ設定から算出するようになりました。
実際には、Podレベルのメモリのrequestsがlimitsと等しいPodは、コンテナがlimitsより低いメモリのrequestsを設定していても、Pod自体にもそのコンテナにもスワップが一切割り当てられないことを意味します。
スワップに依存するワークロードがある場合は、アップグレードの前に確認してください。

詳細については、[KEP #2837](https://www.kubernetes.dev/resources/keps/2837/)をご覧ください。

### 長期間GAである機能のフィーチャーゲートの削除 {#feature-gates-removed-for-long-stable-features}

数リリースにわたってGAかつ有効の状態でロックされていた機能のフィーチャーゲートが、v1.38でまとめて削除されました。
これには、`DynamicResourceAllocation`、`NodeSwap`、`SeparateTaintEvictionController`、`PodSchedulingReadiness`、`MatchLabelKeysInPodAffinity`、`RelaxedEnvironmentVariableValidation`、`CustomResourceFieldSelectors`、`CRDValidationRatcheting`、`ExecProbeTimeout`、`SystemdWatchdog`、`KubeletTracing`、`SupplementalGroupsPolicy`が含まれます。
機能そのものがなくなるわけではありません。
なくなるのは切り替えのスイッチだけです。
`--feature-gates`やコンポーネントの設定ファイルでこれらのいずれかをまだ設定している場合は、アップグレードの前に取り除いてください。
完全な一覧は[リリースノート](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)にあります。

### リリースノート {#release-notes}

Kubernetes v1.38リリースの詳細については、[リリースノート](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)をご覧ください。

### 入手方法 {#availability}

Kubernetes v1.38は[GitHub](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0)または[Kubernetes公式サイトのダウンロードページ](/releases/download/)からダウンロードできます。

Kubernetesを始めるには、[インタラクティブチュートリアル](/docs/tutorials/)をチェックするか、[minikube](https://minikube.sigs.k8s.io/)を使用してローカルKubernetesクラスターを実行してください。

また、[kubeadm](/docs/setup/independent/create-cluster-kubeadm/)を使用して簡単にv1.38をインストールすることもできます。

### リリースチーム {#release-team}

Kubernetesは、コミュニティの支援、コミットメント、献身的な努力なくしては成り立ちません。
各リリースチームは、皆さんが利用するKubernetesリリースを構成する様々な要素を協力して構築する、献身的なコミュニティボランティアで構成されています。

これを実現するには、コードそのものからドキュメント作成、プロジェクト管理に至るまで、コミュニティのあらゆる分野の専門スキルが必要です。

Kubernetes v1.38リリースをコミュニティに届けるために多くの時間を費やして取り組んでくれた[リリースチーム](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)全体に感謝します。

リリースチームには、初参加のShadow(見習い)から、複数のリリースサイクルで経験を積んだベテランのチームリードまで、様々なメンバーが参加しています。

リリースリードの[Sreeram Venkitesh](https://github.com/sreeram-venkitesh)に心より感謝します。
成功したリリースサイクルを通じて私たちを支え、私たちのために声を上げ、全員が最善の形で貢献できるよう配慮し、そしてリリースプロセスの改善に挑戦させてくれました。

### プロジェクトの活動状況 {#project-velocity}

CNCF K8sの[DevStats](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&var-period=m&var-repogroup_name=All)プロジェクトは、Kubernetesおよび様々なサブプロジェクトの活動状況に関する興味深いデータポイントを集計しています。

これには個人の貢献から貢献企業数まで含まれ、このエコシステムの発展に費やされる取り組みの深さと広さを示しています。

v1.38リリースサイクル(2026年8月31日から2026年12月16日までの15週間)において、Kubernetesには最大328の異なる企業と2762人の個人から貢献がありました。

データソース:

- [Companies contributing to Kubernetes](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&from=1788114600000&to=1797359400000&var-period=m&var-repogroup_name=Kubernetes&var-repo_name=kubernetes%2Fkubernetes)
- [Overall ecosystem contributions](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&from=1788114600000&to=1797359400000&var-period=m&var-repogroup_name=All&var-repo_name=kubernetes%2Fkubernetes)

なお、「貢献」とはコミットの作成、コードレビュー、コメント、IssueやPRの作成、PRのレビュー(ブログやドキュメントを含む)、またはIssueやPRにコメントすることを指します。

貢献に興味がある場合は、[はじめに](https://www.kubernetes.dev/docs/guide/#getting-started)のページをご覧ください。

### イベント情報 {#event-updates}

世界各地で開催される今後のKubeConをご覧ください:

- [KubeCon + CloudNativeCon Europe](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/): 2027年3月15日-18日 | スペイン、バルセロナ
- [KubeCon + CloudNativeCon China](https://www.lfopensource.cn/open-nexus-china/): 2027年5月12日-13日 | 中国、上海
- [KubeCon + CloudNativeCon Japan](https://events.linuxfoundation.org/kubecon-cloudnativecon-japan/): 2027年8月25日-26日 | 日本、横浜
- [KubeCon + CloudNativeCon India](https://events.linuxfoundation.org/kubecon-cloudnativecon-india/): 2027年9月9日-10日 | インド、ベンガルール
- [KubeCon + CloudNativeCon North America](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/): 2027年11月8日-11日 | アメリカ、ニューオーリンズ

2027年前半に開催される今後のKubernetes Community Days(KCDs)をご覧ください:

#### 2027年1月 {#january-2027}

- [KCD Panama](https://community2.cncf.io/events/details/cncf-kcd-panama-presents-kcd-panama/): 2027年1月22日 | パナマ、パナマシティ

#### 2027年2月 {#february-2027}

- [KCD Florida – Miami](https://community2.cncf.io/events/details/cncf-kcd-florida-presents-kcd-florida-2026-miami/): 2027年2月19日 | アメリカ、マイアミ

#### 2027年3月 {#march-2027}

- [KCD Beijing](https://ocgroups.dev/cncf/group/kcd-beijing/event/emqx6ph): 2027年3月20日 | 中国、北京
- [KCD Bangkok](https://sessionize.com/kcd-bangkok-2027/): 2027年3月25日 | タイ、バンコク

#### 2027年4月 {#april-2027}

- [KCD Washington DC](https://community2.cncf.io/events/details/cncf-kcd-washington-dc-presents-kcd-washington-dc-1/): 2027年4月13日 | アメリカ、ワシントンD.C.
- [KCD Cairo](https://kcdcairo.com): 2027年4月16日 | エジプト、カイロ

最新のイベント情報は[CNCFのイベントページ](https://www.cncf.io/events/)でご確認いただけます。

### ウェビナーのご案内 {#upcoming-release-webinar}

Kubernetes v1.38リリースチームのメンバーと一緒に、2027年1月13日(水)午後5時(UTC)から、このリリースのハイライトについて学びましょう。
詳細および参加登録は、[CNCFオンラインプログラム・サイトのイベントページ](https://community2.cncf.io/j/wfjrg6s3mp3c2/)をご覧ください。

## 参加方法 {#get-involved}

Kubernetesに関わる最も簡単な方法は、あなたの興味に合った数多くの[Special Interest Groups](https://kubernetes.dev/community/community-groups/sigs/)(SIGs)のいずれかに参加することです。

どこから始めればよいかわからない場合は、毎月開催されている[New Contributor Orientations](https://www.kubernetes.dev/docs/orientation/)に参加してください。
プロジェクトがどのように構成されているかをコミュニティに向けて解説し、プロジェクトへの最初の貢献の進め方をご案内します。

- Kubernetesのコントリビューターになる方法は[コントリビューターガイド](https://www.kubernetes.dev/docs/guide/)をご覧ください
- Kubernetesの最新の動向については[ブログ](https://kubernetes.io/blog/)をご覧ください
- [Slack](https://slack.k8s.io/)に参加してください
- [X](https://x.com/kubernetesio)でフォローしてください
- [LinkedIn](https://www.linkedin.com/company/kubernetes/)でフォローしてください
- 最新情報は[Bluesky](https://bsky.app/profile/kubernetes.io)でフォローしてください
- [Discuss](https://discuss.kubernetes.io/)でコミュニティのディスカッションに参加してください
- [Stack Overflow](https://stackoverflow.com/questions/tagged/kubernetes)で質問を投稿(または質問に回答)してください
- あなたの[Kubernetesエンドユーザーストーリー](https://www.cncf.io/case-studies/)を共有してください
- [Kubernetes Release Team](https://github.com/kubernetes/sig-release/tree/master/release-team)の詳細をご覧ください
