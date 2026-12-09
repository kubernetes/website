---
title: Gateway API
content_type: concept
description: >-
  Gateway APIは動的なインフラストラクチャのプロビジョニングと高度なトラフィックルーティングを提供するAPIのkindのファミリーです。
weight: 55
---

<!-- overview -->

拡張可能でロール指向な、プロトコルを意識した設定メカニズムを使用して、ネットワークサービスを利用可能にします。
[Gateway API](https://gateway-api.sigs.k8s.io/)は、動的なインフラストラクチャのプロビジョニングと高度なトラフィックルーティングを提供するAPIの[kind](https://gateway-api.sigs.k8s.io/references/spec/)を含む{{<glossary_tooltip text="アドオン" term_id="addons">}}です。

<!-- body -->

## デザイン原則 {#design-principles}

Gateway APIのデザインとアーキテクチャは次の原則から成ります:

* __ロール指向:__ Gateway APIのkindは、Kubernetesのサービスネットワークの管理に対して責任を持つ組織のロールをモデルとしています:
  * __インフラストラクチャプロバイダー:__ クラウドプロバイダーなどが該当し、複数の独立したクラスターを複数のテナントに提供できるよう、インフラストラクチャを管理します。
  * __クラスター管理者:__ クラスターを管理し、通常はポリシー、ネットワークアクセス、アプリケーションのパーミッションなどに関わります。
  * __アプリケーション開発者:__ クラスター上で実行されるアプリケーションを管理し、通常はアプリケーションレベルの設定や[Service](/docs/concepts/services-networking/service/)の構成に関わります。
* __ポータビリティ:__ Gateway APIの仕様は[カスタムリソース](/docs/concepts/extend-kubernetes/api-extension/custom-resources)として定義され、多くの[実装](https://gateway-api.sigs.k8s.io/implementations/)によってサポートされています。
* __豊富な機能:__ Gateway APIのkindは、ヘッダーベースのマッチング、トラフィックの重み付けといった、一般的なトラフィックルーティングのユースケースに対する機能をサポートしています。
  これは、[Ingress](/docs/concepts/services-networking/ingress/)ではカスタムアノテーションを使用することでのみ実現可能でした。
* __拡張可能:__ GatewayはカスタムリソースをAPIのさまざまなレイヤーでリンクさせることができます。
  これにより、APIの構造内の適切な場所で細かなカスタマイズが可能です。

## リソースモデル {#resource-model}

Gateway APIには4つの安定版のAPIのkindがあります:

* __GatewayClass:__ 共通の設定を持ち、クラスを実装するコントローラーによって管理されたGatewayの集合を定義します。

* __Gateway:__ クラウドロードバランサーなどのトラフィックを処理するインフラストラクチャのインスタンスを定義します。

* __HTTPRoute:__ Gatewayリスナーからバックエンドのネットワークエンドポイントへのトラフィックのマッピングに関する、HTTP固有のルールを定義します。
これらのエンドポイントは多くの場合、{{<glossary_tooltip text="Service" term_id="service">}}で表されます。

* __GRPCRoute:__ Gatewayリスナーからバックエンドのネットワークエンドポイントへのトラフィックのマッピングに関する、gRPC固有のルールを定義します。
これらのエンドポイントは多くの場合、{{<glossary_tooltip text="Service" term_id="service">}}で表されます。

Gateway APIは、組織のロール指向の性質をサポートするために、相互に依存関係を持つ異なるAPIのkindによって構成されます。
Gatewayオブジェクトはただ1つのGatewayClassと関連づけられます。
GatewayClassは、このクラスのGatewayを管理する責任を持つGatewayコントローラーを記述します。
HTTPRouteのような1つ以上のルートのkindがGatewayに関連づけられます。
Gatewayは、その`listeners`にアタッチされる可能性のあるルートをフィルタリングすることができ、ルートとの双方向の信頼モデルを形成します。

次の図は、3つの安定版のGateway APIのkindの関係を示しています:

{{< figure src="/docs/images/gateway-kind-relationships.svg" alt="3つの安定版のGateway APIのkindの関係を示す図" class="diagram-medium" >}}

### GatewayClass {#api-kind-gateway-class}

Gatewayは通常、異なる設定を持つ、異なるコントローラーによって実装されます。
Gatewayはクラスを実装したコントローラーの名前を含むGatewayClassを参照する必要があります。

最小のGatewayClassの例:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: example-class
spec:
  controllerName: example.com/gateway-controller
```

この例では、Gateway APIを実装したコントローラーは、コントローラー名が`example.com/gateway-controller`であるGatewayClassを管理するように構成されます。
このクラスのGatewayは、その実装のコントローラーによって管理されます。

このAPIのkindの完全な定義については、[GatewayClass](https://gateway-api.sigs.k8s.io/references/spec/#gateway.networking.k8s.io/v1.GatewayClass)のリファレンスを参照してください。

### Gateway {#api-kind-gateway}

Gatewayはトラフィックを処理するインフラストラクチャのインスタンスを記述します。
これは、Serviceのようなバックエンドに対して、フィルタリング、分散、分割などのようなトラフィック処理のために使用されるネットワークエンドポイントを定義します。
例えばGatewayは、HTTPトラフィックを受け付けるために構成された、クラウドロードバランサーやクラスター内のプロキシサーバーを表す場合があります。

典型的なGatewayリソースの例:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: example-gateway
  namespace: example-namespace
spec:
  gatewayClassName: example-class
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    hostname: "www.example.com"
    allowedRoutes:
      namespaces:
        from: Same
```

この例では、トラフィックを処理するインフラストラクチャのインスタンスは、80番ポートでHTTPトラフィックをリッスンするようにプログラムされています。
`addresses`フィールドが指定されていないため、アドレスまたはホスト名は実装のコントローラーによってGatewayに割り当てられます。
このアドレスは、ルートで定義されたバックエンドのネットワークエンドポイントのトラフィックを処理するためのネットワークエンドポイントとして使用されます。

このAPIのkindの完全な定義については、[Gateway](https://gateway-api.sigs.k8s.io/references/spec/#gateway.networking.k8s.io/v1.Gateway)のリファレンスを参照してください。
HTTPS/TLSリスナーの構成に関するガイダンスについては、[Gateway API TLS Guide](https://gateway-api.sigs.k8s.io/guides/tls/)を参照してください。

{{< note >}}
デフォルトでは、Gatewayは同じNamespaceからのルートのみを受け入れます。
Namespaceをまたぐルートを受け入れるためには、`allowedRoutes`を設定する必要があります。
{{< /note >}}


### HTTPRoute {#api-kind-httproute}

HTTPRouteのkindは、Gatewayリスナーからバックエンドのネットワークエンドポイントに対するHTTPリクエストのルーティングの振る舞いを指定します。
Serviceバックエンドに対して、実装はバックエンドのネットワークエンドポイントをService IPまたはServiceの背後のEndpointSliceとして表すことができます。
基盤となるGatewayの実装に適用される設定はHTTPRouteによって表されます。
例えば、新しいHTTPRouteを定義することにより、クラウドロードバランサーやクラスター内のプロキシサーバーの追加のトラフィックルートを構成する場合があります。

典型的なHTTPRouteの例:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: example-httproute
spec:
  parentRefs:
  - name: example-gateway
  hostnames:
  - "www.example.com"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /login
    backendRefs:
    - name: example-svc
      port: 8080
```

この例では、Hostヘッダーに`www.example.com`が設定され、リクエストパスに`/login`が指定されたHTTPトラフィックが、`example-gateway`という名前のGatewayから、`8080`番ポート上の`example-svc`という名前のServiceにルーティングされます。

このAPIのkindの完全な定義については、[HTTPRoute](https://gateway-api.sigs.k8s.io/references/spec/#gateway.networking.k8s.io/v1.HTTPRoute)のリファレンスを参照してください。

### GRPCRoute {#api-kind-grpcroute}

GRPCRouteのkindは、Gatewayリスナーからバックエンドのネットワークエンドポイントに対するgRPCリクエストのルーティングの振る舞いを指定します。
Serviceバックエンドに対して、実装はバックエンドのネットワークエンドポイントをService IPまたはServiceの背後のEndpointSliceとして表すことができます。
基盤となるGatewayの実装に適用される設定はGRPCRouteによって表されます。
例えば、新しいGRPCRouteを定義することにより、クラウドロードバランサーやクラスター内のプロキシサーバーの追加のトラフィックルートを構成する場合があります。

GRPCRouteをサポートするGatewayは、HTTP/1からの初期アップグレードを行うことなく、HTTP/2をサポートする必要があります。
これにより、gRPCトラフィックが適切に流れることが保証されます。

典型的なGRPCRouteの例:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GRPCRoute
metadata:
  name: example-grpcroute
spec:
  parentRefs:
  - name: example-gateway
  hostnames:
  - "svc.example.com"
  rules:
  - backendRefs:
    - name: example-svc
      port: 50051
```

この例では、ホストに`svc.example.com`が設定されたgRPCトラフィックが、`example-gateway`という名前のGatewayから、同じNamespaceの`50051`番ポート上の`example-svc`という名前のServiceにルーティングされます。

GRPCRouteを使うと、以下の例のように特定のgRPCサービスにマッチさせることができます:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GRPCRoute
metadata:
  name: example-grpcroute
spec:
  parentRefs:
  - name: example-gateway
  hostnames:
  - "svc.example.com"
  rules:
  - matches:
    - method:
        service: com.example.User
        method: Login
    backendRefs:
    - name: foo-svc
      port: 50051
```

このケースでは、GRPCRouteはsvc.example.comへのいかなるトラフィックにもマッチし、正しいバックエンドにトラフィックをフォワードするためにルーティングルールを適用します。
指定されているマッチは1つだけであるため、svc.example.comへのcom.example.User.Loginメソッドのリクエストのみがフォワードされます。
このルートでは、他のいかなるメソッドのRPCもマッチしません。

このAPIのkindの完全な定義については、[GRPCRoute](https://gateway-api.sigs.k8s.io/references/spec/#grpcroute)のリファレンスを参照してください。

## リクエストフロー {#request-flow}

以下は、GatewayとHTTPRouteを使用してHTTPトラフィックをServiceにルーティングする簡単な例です:

{{< figure src="/docs/images/gateway-request-flow.svg" alt="GatewayとHTTPRouteを使用してServiceにHTTPトラフィックをルーティングする例の図" class="diagram-medium" >}}

この例では、リバースプロキシとして実装されたGatewayに対するリクエストフローは次のようになります:

1. クライアントはURL `http://www.example.com`に対するHTTPリクエストの準備を開始します。
2. クライアントのDNSリゾルバーは宛先の名前をクエリし、Gatewayに関連づけられた1つ以上のIPアドレスとのマッピングを学習します。
3. クライアントはGatewayのIPアドレスにリクエストを送信します。
   リバースプロキシはHTTPリクエストを受信し、Hostヘッダーを使用してGatewayとそれに関連づけられたHTTPRouteから導かれた構成にマッチさせます。
4. オプションで、リバースプロキシはHTTPRouteのマッチングルールに基づいて、リクエストヘッダーもしくはパスのマッチングを実行することができます。
5. オプションで、リバースプロキシはリクエストを変更することができます。
   例えば、HTTPRouteのフィルタールールに従ってヘッダーを追加または削除します。
6. 最後に、リバースプロキシはリクエストを1つ以上のバックエンドにフォワードします。

## 適合性 {#conformance}

Gateway APIは幅広い機能をカバーし、広く実装されています。
この組み合わせは、APIがどこで使われても一貫した体験を提供することを保証するために、明確な適合性の定義とテストを必要とします。

リリースチャンネル、サポートレベル、そして適合テストの実行などの詳細を理解するためには、[適合性](https://gateway-api.sigs.k8s.io/docs/concepts/conformance/)のドキュメントを参照してください。

## Ingressからの移行 {#migrating-from-ingress}

Gateway APIは[Ingress](/docs/concepts/services-networking/ingress/) APIの後継です。
しかし、Ingressのkind自体は含まれていません。
このため、既存のIngressリソースからGateway APIリソースへの変換を1度だけ行う必要があります。

IngressリソースからGateway APIリソースへの移行の詳細に関するガイドは、[Ingressの移行](https://gateway-api.sigs.k8s.io/guides/getting-started/migrating-from-ingress)を参照してください。

## {{% heading "whatsnext" %}} {#what-s-next}

Gateway APIリソースをKubernetesでネイティブに実装する代わりに、幅広い[実装](https://gateway-api.sigs.k8s.io/implementations/)によってサポートされた[カスタムリソース](/docs/concepts/extend-kubernetes/api-extension/custom-resources/)として仕様が定義されています。
Gateway API CRDを[インストール](https://gateway-api.sigs.k8s.io/guides/#installing-gateway-api)するか、選んだ実装のインストール手順に従ってください。
実装をインストールした後、[Getting Started](https://gateway-api.sigs.k8s.io/guides/)ガイドを使用してGateway APIをすぐに使い始めることができます。

{{< note >}}
選択した実装のドキュメントを必ず確認し、注意点を理解するようにしてください。
{{< /note >}}

すべてのGateway APIのkindに関する詳細については[API仕様](https://gateway-api.sigs.k8s.io/reference/api-spec/main/spec/)を参照してください。
