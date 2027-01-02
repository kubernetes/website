---
title: Webhookモード
content_type: concept
weight: 36
---

<!-- overview -->
Webhookは、HTTPのコールバック(イベントが発生したときのHTTP POST)であり、HTTP POSTを介したシンプルなイベント通知です。
Webhookを実装しているWebアプリケーションは、特定のイベントが発生したときに、URLにメッセージをPOSTします。


<!-- body -->
`Webhook`モードを指定した場合、Kubernetesはユーザーの権限を判断する際に外部のRESTサービスへ問い合わせます。

## 設定ファイルのフォーマット {#configuration-file-format}

`Webhook`モードは、`--authorization-webhook-config-file=SOME_FILENAME`フラグで指定するHTTPの設定ファイルを必要とします。

設定ファイルは、[kubeconfig](/ja/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)のファイル形式を使用します。
ファイル内で、`clusters`はリモートサービスを、`users`はAPIサーバーのWebhookを指します。
HTTPSクライアント認証を使用する設定例は以下のようになります。

```yaml
# Kubernetes APIのバージョン
apiVersion: v1
# APIオブジェクトの種類
kind: Config
# clustersは、リモートサービスを指します。
clusters:
  - name: name-of-remote-authz-service
    cluster:
      # リモートサービスを検証するためのCA
      certificate-authority: /path/to/ca.pem
      # クエリするリモートサービスのURL。'https'を使用する必要があります。パラメーターを含んではいけません。
      server: https://authz.example.com/authorize

# usersは、APIサーバーのWebhook設定を指します。
users:
  - name: name-of-api-server
    user:
      client-certificate: /path/to/cert.pem # Webhookプラグインが使用する証明書
      client-key: /path/to/key.pem          # 証明書に合致する鍵

# kubeconfigファイルにはコンテキストが必要です。APIサーバー用のものを用意してください。
current-context: webhook
contexts:
- context:
    cluster: name-of-remote-authz-service
    user: name-of-api-server
  name: webhook
```

## リクエストペイロード {#request-payloads}

認可の判断をする際、APIサーバーはアクションを記述した、JSONでシリアライズされた`authorization.k8s.io/v1beta1` `SubjectAccessReview`オブジェクトをPOSTします。
このオブジェクトには、リクエストを送ろうとしているユーザーを記述したフィールドと、アクセスされるリソースの詳細かリクエストの属性のうち、どちらかを記述したフィールドが含まれます。

Webhook APIオブジェクトは、他のKubernetes APIオブジェクトと同じように、[バージョニングの互換性ルール](/ja/docs/concepts/overview/kubernetes-api/)に従うことに注意してください。
実装者は、ベータオブジェクトで保証される互換性が緩いことを踏まえ、正しくデシリアライズされるようにリクエストの"apiVersion"フィールドを確認する必要があります。
さらにAPIサーバーは、API拡張グループ`authorization.k8s.io/v1beta1`を有効にしなければなりません(`--runtime-config=authorization.k8s.io/v1beta1=true`)。

リクエストボディの例は、以下の通りです。

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "spec": {
    "resourceAttributes": {
      "namespace": "kittensandponies",
      "verb": "get",
      "group": "unicorn.example.org",
      "resource": "pods"
    },
    "user": "jane",
    "group": [
      "group1",
      "group2"
    ]
  }
}
```

リモートサービスは、アクセスを許可するか拒否するかを応答するために、リクエストの`status`フィールドを埋めることが期待されます。
レスポンスボディの`spec`フィールドは無視され、省略することができます。
アクセスを許可する場合のレスポンスは、以下のようになります。

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "status": {
    "allowed": true
  }
}
```

アクセスを拒否するための方法は2通りあります。

1つ目は、ほとんどの場合に推奨される方法であり、認可Webhookがリクエストを許可しないこと、またはリクエストについて"no opinion"であることを示しています。
ただし、他のオーソライザーが設定されている場合、それらにリクエストを許可する機会が与えられます。
もし他にオーソライザーがない場合、もしくは、どのオーソライザーもリクエストを許可しない場合、リクエストは禁止されます。
Webhookは以下を返します。

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "status": {
    "allowed": false,
    "reason": "user does not have read access to the namespace"
  }
}
```

2つ目は、他の設定済みオーソライザーの評価を待たずに、即座に拒否する方法です。
この方法はクラスターのオーソライザー設定全体について、詳細な知識を持つWebhookでのみ使用されるべきです。
Webhookは以下を返します。

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "status": {
    "allowed": false,
    "denied": true,
    "reason": "user does not have read access to the namespace"
  }
}
```

非リソースパスへのアクセスは以下のように送信されます。

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "spec": {
    "nonResourceAttributes": {
      "path": "/debug",
      "verb": "get"
    },
    "user": "jane",
    "group": [
      "group1",
      "group2"
    ]
  }
}
```

{{< feature-state feature_gate_name="AuthorizeWithSelectors" >}}

認可Webhookを呼び出す際に、Kubernetesはラベルとフィールドセレクターを含んだリクエストを認可Webhookに渡します。
認可Webhookは必要に応じて、スコープされたフィールドとラベルセレクターを踏まえて認可の判断を行うことができます。

[SubjectAccessReview APIドキュメント](/docs/reference/kubernetes-api/definitions/subject-access-review-v1-authorization/)は認可Webhookがこれらのフィールドをどのように解釈して扱うべきかのガイドラインを提供しています。
特に、生のセレクター文字列ではなく、パース済みの`requirements`を使うことや、認識できない演算子を安全に扱う方法が示されています。

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "spec": {
    "resourceAttributes": {
      "verb": "list",
      "group": "",
      "resource": "pods",
      "fieldSelector": {
        "requirements": [
          {"key":"spec.nodeName", "operator":"In", "values":["mynode"]}
        ]
      },
      "labelSelector": {
        "requirements": [
          {"key":"example.com/mykey", "operator":"In", "values":["myvalue"]}
        ]
      }
    },
    "user": "jane",
    "group": [
      "group1",
      "group2"
    ]
  }
}
```

非リソースパスには`/api`、`/apis`、`/metrics`、`/logs`、`/debug`、`/healthz`、`/livez`、`/openapi/v2`、`/readyz`、`/version`があります。
クライアントは、サーバーで提供されているリソースやバージョンを探すために`/api`、`/api/*`、`/apis`、`/apis/*`、`/version`へのアクセスを必要とします。
他の非リソースパスへのアクセスはREST APIへのアクセスを制限することなく拒否できます。

詳細については[SubjectAccessReview APIドキュメント](/docs/reference/kubernetes-api/definitions/subject-access-review-v1-authorization/)および[webhook.goの実装](https://github.com/kubernetes/kubernetes/blob/master/staging/src/k8s.io/apiserver/plugin/pkg/authorizer/webhook/webhook.go)を参照してください。

