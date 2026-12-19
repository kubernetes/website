---
title: 認可
content_type: concept
weight: 30
description: >
  Kubernetesの認可メカニズムおよびサポートされる認可モードの詳細。
---

<!-- overview -->

Kubernetesの認可は[認証](/ja/docs/reference/access-authn-authz/authentication/)の後に行われます。
通常、リクエストを行うクライアントは、そのリクエストが許可される前に認証（ログイン）されている必要があります。ただし、Kubernetesでは状況によって匿名リクエストも許可されます。

APIアクセス制御のより広い文脈において認可がどのように位置づけられるかの概要については、
[Kubernetes APIへのアクセス制御](/ja/docs/concepts/security/controlling-access/)を参照してください。

<!-- body -->

## 認可の判定 {#determine-whether-a-request-is-allowed-or-denied}

APIリクエストに対するKubernetesの認可は、APIサーバー内で行われます。
APIサーバーはすべてのリクエスト属性をすべてのポリシーに対して評価し、
必要に応じて外部サービスにも問い合わせた上で、リクエストを許可または拒否します。

APIリクエストのすべての部分は、処理を続行するために何らかの認可メカニズムによって許可される必要があります。言い換えると、アクセスはデフォルトで拒否されます。

{{% note %}}
特定の種類のオブジェクトの特定フィールドに依存するアクセス制御とポリシーは、
{{< glossary_tooltip text="アドミッションコントローラー" term_id="admission-controller" >}}によって処理されます。

Kubernetesのアドミッション制御は、認可が完了した後に（したがって、認可の決定がリクエストを許可する場合にのみ）実行されます。
{{% /note %}}

複数の[認可モジュール](#authorization-modules)が設定されている場合、
各モジュールが順番にチェックされます。
いずれかの認可器（authorizer）がリクエストを _許可（approve）_ または _拒否（deny）_ した場合、その決定が即座に返され、
他の認可器には問い合わせられません。すべてのモジュールがそのリクエストに対して _意見なし（no opinion）_ を返した場合、
リクエストは拒否されます。全体としての拒否判定は、APIサーバーがリクエストを却下し、
HTTP 403 (Forbidden) ステータスを返すことを意味します。

## 認可で使用されるリクエスト属性

Kubernetesは、以下のAPIリクエスト属性のみを審査します。

 * **user** - 認証時に提供される `user` 文字列。
 * **group** - 認証済みユーザーが属するグループ名のリスト。
 * **extra** - 認証レイヤーから提供される、任意の文字列キーから文字列値へのマップ。
 * **API** - リクエストがAPIリソースに対するものかどうかを示します。
 * **Request path** - `/api` や `/healthz` のような各種非リソースエンドポイントへのパス。
 * **API request verb** - リソースリクエストでは `get`、`list`、`create`、`update`、`patch`、`watch`、`delete`、`deletecollection` のようなAPI動詞が使用されます。リソースAPIエンドポイントに対するリクエスト動詞を判別するには、[リクエスト動詞と認可](/ja/docs/reference/access-authn-authz/authorization/#determine-the-request-verb)を参照してください。
 * **HTTP request verb** - 非リソースリクエストでは `get`、`post`、`put`、`delete` のような小文字のHTTPメソッドが使用されます。
 * **Resource** - アクセス対象のリソースのIDまたは名前（リソースリクエストのみ）-- `get`、`update`、`patch`、`delete` 動詞を使用するリソースリクエストでは、リソース名を指定する必要があります。
 * **Subresource** - アクセス対象のサブリソース（リソースリクエストのみ）。標準のサブリソース（例: `status` や `scale`）またはきめ細かい認可に使用される合成サブリソースを指定できます。
 * **Namespace** - アクセス対象オブジェクトのNamespace（Namespaceに属するリソースリクエストのみ）。
 * **API group** - アクセス対象の {{< glossary_tooltip text="APIグループ" term_id="api-group" >}}（リソースリクエストのみ）。空文字列は _コア_ [APIグループ](/ja/docs/reference/using-api/#api-groups)を表します。

### リクエスト動詞と認可 {#determine-the-request-verb}

#### 非リソースリクエスト {#request-verb-non-resource}

`/api/v1/...` または `/apis/<group>/<version>/...` 以外のエンドポイントへのリクエストは
_非リソースリクエスト_ とみなされ、リクエストのHTTPメソッドを小文字にしたものが動詞として使用されます。
たとえば、`/api` や `/healthz` などのエンドポイントにHTTPの `GET` リクエストを行う場合、動詞として **get** が使用されます。

#### リソースリクエスト {#request-verb-resource}

リソースAPIエンドポイントに対するリクエスト動詞を判別するために、Kubernetesは使用されたHTTP動詞をマッピングし、
リクエストが個別のリソースに対するものか、リソースのコレクションに対するものかを考慮します。

HTTP動詞      | リクエスト動詞
--------------|---------------
`POST`        | **create**
`GET`, `HEAD` | **get**（個別リソース向け）、**list**（コレクション向け、オブジェクトの全内容を含む）、**watch**（個別リソースまたはリソースのコレクションの監視向け）
`PUT`         | **update**
`PATCH`       | **patch**
`DELETE`      | **delete**（個別リソース向け）、**deletecollection**（コレクション向け）

{{< caution >}}
**get**、**list**、**watch** の各動詞は、いずれもリソースの完全な詳細を返すことができます。
返されるデータへのアクセスという観点では、これらは同等です。たとえば、`secrets` に対する **list** は、
返されたすべてのリソースの **data** 属性を公開します。
{{< /caution >}}

Kubernetesは、追加の権限について特殊な動詞を使用して認可をチェックすることがあります。たとえば以下のようなものがあります。

* [認証](/ja/docs/reference/access-authn-authz/authentication/)の特殊なケース
  * コアAPIグループの `users`、`groups`、`serviceaccounts`、および `authentication.k8s.io` APIグループの `userextras` に対する **impersonate** 動詞。
* [CertificateSigningRequestsの認可](/docs/reference/access-authn-authz/certificate-signing-requests/#authorization)
  * CertificateSigningRequestsに対する **approve** 動詞、および既存の承認の改訂に対する **update**。
* [RBAC](/ja/docs/reference/access-authn-authz/rbac/#privilege-escalation-prevention-and-bootstrapping)
  * `rbac.authorization.k8s.io` APIグループの `roles` および `clusterroles` リソースに対する **bind** および **escalate** 動詞。
* [動的リソース割り当て（DRA）](/docs/concepts/resource-management/dynamic-resource-allocation/)
  * `resource.k8s.io` APIグループにおける `resourceclaims/binding` や `resourceclaims/driver` などの合成サブリソース。
  * DRAドライバーの `resourceclaims/status` 更新のための `associated-node:update`、`associated-node:patch`、`arbitrary-node:update`、`arbitrary-node:patch` などのノード認識動詞。
* [破損したリソースの強制削除](/docs/reference/using-api/api-concepts/#force-deletion)
  * **delete** 動詞に加えてチェックされる、リソースに対する **unsafe-delete-ignore-read-errors** 動詞。

## 認可コンテキスト

KubernetesはREST APIリクエストに共通する属性を期待します。これは、
Kubernetesの認可が、Kubernetes API以外のAPIも扱う既存の組織全体またはクラウドプロバイダー全体のアクセス制御システムと連携できることを意味します。

## 認可モード {#authorization-modules}

Kubernetes APIサーバーは、いくつかの認可モードのいずれかを使用してリクエストを認可します。

`AlwaysAllow`
: このモードはすべてのリクエストを許可するため、[セキュリティリスク](#warning-always-allow)を伴います。APIリクエストの認可を必要としない場合（たとえばテスト目的）にのみこの認可モードを使用してください。

`AlwaysDeny`
: このモードはすべてのリクエストをブロックします。この認可モードはテスト目的でのみ使用してください。

`ABAC` ([属性ベースアクセス制御](/docs/reference/access-authn-authz/abac/))
: Kubernetes ABACモードは、属性を組み合わせたポリシーを使用してユーザーにアクセス権を付与するアクセス制御パラダイムを定義します。ポリシーにはあらゆる種類の属性（ユーザー属性、リソース属性、オブジェクト、環境属性など）を使用できます。

`RBAC` ([ロールベースアクセス制御](/ja/docs/reference/access-authn-authz/rbac/))
: Kubernetes RBACは、企業内の個別ユーザーのロールに基づいてコンピューターまたはネットワークリソースへのアクセスを制御する手法です。この文脈において、アクセスとは、個別ユーザーがファイルの閲覧、作成、変更といった特定のタスクを実行する能力を指します。  
  このモードでは、Kubernetesは `rbac.authorization.k8s.io` APIグループを使用して認可決定を行い、Kubernetes APIを通じて権限ポリシーを動的に構成できるようにします。

`Node`
: kubeletがスケジュールされて実行しているPodに基づいてkubeletに権限を付与する、特別な目的の認可モードです。Node認可モードの詳細については、[Node認可](/docs/reference/access-authn-authz/node/)を参照してください。

`Webhook`
: 認可のためのKubernetes [Webhookモード](/docs/reference/access-authn-authz/webhook/)は同期HTTPコールアウトを行い、リモートのHTTPサービスがクエリに応答するまでリクエストをブロックします。コールアウトを処理する独自のソフトウェアを作成するか、エコシステムのソリューションを使用できます。

<a id="warning-always-allow" />

{{< warning >}}
`AlwaysAllow` モードを有効にすると認可がバイパスされます。実行するワークロードを含め、
**すべての**潜在的なAPIクライアントを信頼できないクラスターでは使用しないでください。

通常、認可メカニズムは _拒否（deny）_ または _意見なし（no opinion）_ のいずれかの結果を返します。詳細は
[認可の判定](#determine-whether-a-request-is-allowed-or-denied)を参照してください。
`AlwaysAllow` を有効にすると、他のすべての認可器が「意見なし」を返した場合にリクエストが許可されます。
たとえば、Kubernetes RBACは否定（拒否）アクセスルールを提供しないため、`--authorization-mode=AlwaysAllow,RBAC` は
`--authorization-mode=AlwaysAllow` と同じ効果になります。

APIサーバーがパブリックインターネットから到達可能なKubernetesクラスターでは、`AlwaysAllow` モードを使用しないでください。
{{< /warning >}}

### system:masters グループ

`system:masters` グループは、APIサーバーへの無制限アクセスを付与する組み込みのKubernetesグループです。
このグループに割り当てられたユーザーはすべてクラスター管理者の全権限を持ち、RBACやWebhookメカニズムによって課された認可制限をバイパスします。
このグループへの[ユーザーの追加は避けてください](/ja/docs/concepts/security/rbac-good-practices/#least-privilege)。ユーザーにcluster-admin権限を付与する必要がある場合は、
組み込みの `cluster-admin` ClusterRoleへの[ClusterRoleBinding](/ja/docs/reference/access-authn-authz/rbac/#user-facing-roles)を作成できます。

### 認可モードの設定 {#choice-of-authz-config}

Kubernetes APIサーバーの認可器チェーンは、
[設定ファイルのみ](#using-configuration-file-for-authorization)または
[コマンドライン引数](#using-flags-for-your-authorization-module)のいずれかを使用して設定できます。

2つの設定アプローチのどちらか一方を選択する必要があります。`--authorization-config` パスの設定と、
`--authorization-mode` および `--authorization-webhook-*` コマンドライン引数を使用した認可Webhookの設定を同時に行うことは許可されていません。
これを行おうとすると、APIサーバーは起動時にエラーメッセージを報告して即座に終了します。

<!-- keep legacy hyperlinks working -->
<a id="configuring-the-api-server-using-an-authorization-config-file" />

### 認可設定ファイルを使用したAPIサーバーの設定 {#using-configuration-file-for-authorization}

{{< feature-state feature_gate_name="StructuredAuthorizationConfiguration" >}}

Kubernetesでは、複数のWebhookを含めることができる認可チェーンを設定できます。
そのチェーン内の認可項目には、リクエストを特定の順序で検証するための明確に定義されたパラメーターを持たせることができ、
失敗時の明示的なDeny（拒否）などのきめ細かい制御が可能になります。

設定ファイルによるアプローチでは、Webhookにディスパッチする前にリクエストを事前フィルタリングする
[CEL](/docs/reference/using-api/cel/)ルールを指定することもでき、不要な呼び出しを防ぐのに役立ちます。
また、APIサーバーは設定ファイルが変更されると認可器チェーンを自動的にリロードします。

認可設定へのパスは、`--authorization-config` コマンドライン引数を使用して指定します。

設定ファイルの代わりにコマンドライン引数を使用したい場合でも、それは有効でサポートされたアプローチです。
一部の認可機能（例: 複数Webhook、Webhookの失敗ポリシー、事前フィルタリングルール）は、
認可設定ファイルを使用する場合にのみ利用できます。

#### 設定例 {#authz-config-example}

{{< highlight yaml "linenos=false,hl_lines=2-4" >}}
---
#
# DO NOT USE THE CONFIG AS IS. THIS IS AN EXAMPLE.
#
apiVersion: apiserver.config.k8s.io/v1
kind: AuthorizationConfiguration
authorizers:
  - type: Webhook
    # Name used to describe the authorizer
    # This is explicitly used in monitoring machinery for metrics
    # Note:
    #   - Validation for this field is similar to how K8s labels are validated today.
    # Required, with no default
    name: webhook
    webhook:
      # The duration to cache 'authorized' responses from the webhook
      # authorizer.
      # Same as setting `--authorization-webhook-cache-authorized-ttl` flag
      # Default: 5m0s
      authorizedTTL: 30s
      # If set to false, 'authorized' responses from the webhook are not cached
      # and the specified authorizedTTL is ignored/has no effect.
      # Same as setting `--authorization-webhook-cache-authorized-ttl` flag to `0`.
      # Note: Setting authorizedTTL to `0` results in its default value being used.
      # Default: true
      cacheAuthorizedRequests: true
      # The duration to cache 'unauthorized' responses from the webhook
      # authorizer.
      # Same as setting `--authorization-webhook-cache-unauthorized-ttl` flag
      # Default: 30s
      unauthorizedTTL: 30s
      # If set to false, 'unauthorized' responses from the webhook are not cached
      # and the specified unauthorizedTTL is ignored/has no effect.
      # Same as setting `--authorization-webhook-cache-unauthorized-ttl` flag to `0`.
      # Note: Setting unauthorizedTTL to `0` results in its default value being used.
      # Default: true
      cacheUnauthorizedRequests: true
      # Timeout for the webhook request
      # Maximum allowed is 30s.
      # Required, with no default.
      timeout: 3s
      # The API version of the authorization.k8s.io SubjectAccessReview to
      # send to and expect from the webhook.
      # Same as setting `--authorization-webhook-version` flag
      # Required, with no default
      # Valid values: v1beta1, v1
      subjectAccessReviewVersion: v1
      # MatchConditionSubjectAccessReviewVersion specifies the SubjectAccessReview
      # version the CEL expressions are evaluated against
      # Valid values: v1
      # Required, no default value
      matchConditionSubjectAccessReviewVersion: v1
      # Controls the authorization decision when a webhook request fails to
      # complete or returns a malformed response or errors evaluating
      # matchConditions.
      # Valid values:
      #   - NoOpinion: continue to subsequent authorizers to see if one of
      #     them allows the request
      #   - Deny: reject the request without consulting subsequent authorizers
      # Required, with no default.
      failurePolicy: Deny
      connectionInfo:
        # Controls how the webhook should communicate with the server.
        # Valid values:
        # - KubeConfigFile: use the file specified in kubeConfigFile to locate the
        #   server.
        # - InClusterConfig: use the in-cluster configuration to call the
        #   SubjectAccessReview API hosted by kube-apiserver. This mode is not
        #   allowed for kube-apiserver.
        type: KubeConfigFile
        # Path to KubeConfigFile for connection info
        # Required, if connectionInfo.Type is KubeConfigFile
        kubeConfigFile: /kube-system-authz-webhook.yaml
        # matchConditions is a list of conditions that must be met for a request to be sent to this
        # webhook. An empty list of matchConditions matches all requests.
        # There are a maximum of 64 match conditions allowed.
        #
        # The exact matching logic is (in order):
        #   1. If at least one matchCondition evaluates to FALSE, then the webhook is skipped.
        #   2. If ALL matchConditions evaluate to TRUE, then the webhook is called.
        #   3. If at least one matchCondition evaluates to an error (but none are FALSE):
        #      - If failurePolicy=Deny, then the webhook rejects the request
        #      - If failurePolicy=NoOpinion, then the error is ignored and the webhook is skipped
      matchConditions:
      # expression represents the expression which will be evaluated by CEL. Must evaluate to bool.
      # CEL expressions have access to the contents of the SubjectAccessReview in v1 version.
      # If version specified by subjectAccessReviewVersion in the request variable is v1beta1,
      # the contents would be converted to the v1 version before evaluating the CEL expression.
      #
      # Documentation on CEL: https://kubernetes.io/docs/reference/using-api/cel/
      #
      # only send resource requests to the webhook
      - expression: has(request.resourceAttributes)
      # only intercept requests to kube-system
      - expression: request.resourceAttributes.namespace == 'kube-system'
      # don't intercept requests from kube-system service accounts
      - expression: "!('system:serviceaccounts:kube-system' in request.groups)"
  - type: Node
    name: node
  - type: RBAC
    name: rbac
  - type: Webhook
    name: in-cluster-authorizer
    webhook:
      authorizedTTL: 5m
      unauthorizedTTL: 30s
      timeout: 3s
      subjectAccessReviewVersion: v1
      failurePolicy: NoOpinion
      connectionInfo:
        type: InClusterConfig
{{< /highlight >}}

設定ファイルを使用して認可器チェーンを構成する場合は、すべてのコントロールプレーンノードで同じファイル内容になっていることを確認してください。
クラスターのアップグレードまたはダウングレードを行う際は、APIサーバーの設定に注意してください。たとえば、
Kubernetes {{< skew currentVersionAddMinor -1 >}} から Kubernetes {{< skew currentVersion >}} へアップグレードする場合、
クラスターをアップグレードする前に、設定ファイルが Kubernetes {{< skew currentVersion >}} で解釈可能な形式であることを確認する必要があります。
{{< skew currentVersionAddMinor -1 >}} にダウングレードする場合は、それに応じて設定を適切に変更する必要があります。

#### 認可設定とリロード

Kubernetesは、APIサーバーが認可設定ファイルへの変更を検知したとき、および変更イベントが検知されなかった場合でも60秒間隔でファイルをリロードします。

{{< note >}}
リロード時に、Webhook以外のすべての認可器タイプがファイル内で変更されていないことを保証する必要があります。

リロードによって Node または RBAC 認可器を**追加または削除してはなりません**（順序の入れ替えは可能ですが、追加・削除はできません）。
{{< /note >}}

### コマンドラインによる認可モードの設定 {#using-flags-for-your-authorization-module}

以下のモードを使用できます。

* `--authorization-mode=ABAC` (属性ベースアクセス制御モード)
* `--authorization-mode=RBAC` (ロールベースアクセス制御モード)
* `--authorization-mode=Node` (Node認可器)
* `--authorization-mode=Webhook` (Webhook認可モード)
* `--authorization-mode=AlwaysAllow` (すべてのリクエストを許可します。[セキュリティリスク](#warning-always-allow)を伴います)
* `--authorization-mode=AlwaysDeny` (すべてのリクエストを拒否します)

複数の認可モードを選択することもできます。例:
`--authorization-mode=Node,RBAC,Webhook`

Kubernetesは、APIサーバーのコマンドラインで指定した順序に基づいて認可モジュールをチェックするため、
先に指定したモジュールほどリクエストを許可または拒否する優先度が高くなります。

`--authorization-mode` コマンドライン引数は、
[ローカルファイルを使用した認可の設定](#using-configuration-file-for-authorization)に使用する `--authorization-config` コマンドライン引数と併用することはできません。

APIサーバーのコマンドライン引数の詳細については、
[`kube-apiserver` リファレンス](/docs/reference/command-line-tools-reference/kube-apiserver/)を参照してください。

## ワークロードの作成・編集による権限昇格 {#privilege-escalation-via-pod-creation}

Namespace内で直接的または間接的な[ワークロード管理](/ja/docs/concepts/architecture/controller/)を可能にするオブジェクトを通じてPodを作成・編集できるユーザーは、
そのNamespace内で権限を昇格できる可能性があります。権限昇格の潜在的な経路には、
Kubernetes [API拡張機能](/ja/docs/concepts/extend-kubernetes/#api-extensions)およびそれらに関連する {{< glossary_tooltip term_id="controller" text="コントローラー" >}}が含まれます。

{{< caution >}}
クラスター管理者として、ワークロードの作成や編集のアクセス権を付与する際は注意してください。
これらがどのように悪用され得るかの詳細は、
[権限昇格の経路](/ja/docs/reference/access-authn-authz/authorization/#escalation-paths)に記載されています。
{{< /caution >}}

### 権限昇格の経路 {#escalation-paths}

特定のNamespace内で任意のPodを実行できるようにすると、攻撃者または信頼できないユーザーがそのNamespace内で追加の権限を取得する方法がいくつか存在します。

- そのNamespace内の任意のSecretをマウントする
  - 他のワークロード向けの機密情報にアクセスするために使用される可能性があります
  - より高い権限を持つServiceAccountのサービスアカウントトークンを取得するために使用される可能性があります
- そのNamespace内の任意のServiceAccountを使用する
  - 別のワークロードとしてKubernetes APIアクションを実行できます（権限借用 / impersonation）
  - そのServiceAccountが持つ任意の特権アクションを実行できます
- そのNamespace内の他のワークロード向けのConfigMapをマウントまたは使用する
  - データベースのホスト名など、他のワークロード向けの情報を取得するために使用される可能性があります
- そのNamespace内の他のワークロード向けのボリュームをマウントする
  - 他のワークロード向けの情報を取得し、それを変更するために使用される可能性があります

{{< caution >}}
システム管理者として、上記の領域に対してユーザーが変更を行えるようなCustomResourceDefinitionをデプロイする際は注意が必要です。
これらは権限昇格の経路を開く可能性があります。
認可制御を決定する際は、この種の変更がもたらす影響を考慮してください。
{{< /caution >}}

## APIアクセスの確認

`kubectl` には、API認可レイヤーを素早く照会するための `auth can-i` サブコマンドが用意されています。
このコマンドは `SelfSubjectAccessReview` APIを使用して現在のユーザーが特定のアクションを実行できるかどうかを判定し、
使用されている認可モードに関係なく動作します。


```bash
kubectl auth can-i create deployments --namespace dev
```

出力は次のようになります:

```
yes
```

```shell
kubectl auth can-i create deployments --namespace prod
```

出力は次のようになります:

```
no
```

管理者はこれを[ユーザー権限借用（impersonation）](/ja/docs/reference/access-authn-authz/authentication/#user-impersonation)と組み合わせて、
他のユーザーがどのアクションを実行できるかを判定できます。

```bash
kubectl auth can-i list secrets --namespace dev --as dave
```

出力は次のようになります:

```
no
```

同様に、Namespace `dev` 内の `dev-sa` という名前のServiceAccountが
Namespace `target` 内のPodをリストできるかどうかを確認するには次のようにします。

```bash
kubectl auth can-i list pods \
    --namespace target \
    --as system:serviceaccount:dev:dev-sa
```

出力は次のようになります:

```
yes
```

SelfSubjectAccessReviewは `authorization.k8s.io` APIグループの一部であり、
APIサーバーの認可を外部サービスに公開します。このグループに含まれるその他のリソースは次のとおりです。

SubjectAccessReview
: 現在のユーザーだけでなく、任意のユーザーに対するアクセスレビュー。APIサーバーに認可決定を委譲するのに有用です。たとえば、kubeletや拡張APIサーバーは、独自のAPIへのユーザーアクセスを判定するためにこれを使用します。

LocalSubjectAccessReview
: SubjectAccessReviewと同様ですが、特定のNamespaceに限定されます。

SelfSubjectRulesReview
: ユーザーがNamespace内で実行できるアクションの集合を返すレビュー。ユーザーが自身のアクセス権を素早く要約したり、UIでアクションを表示・非表示にしたりするのに有用です。

これらのAPIは通常のKubernetesリソースを作成することで照会でき、返されたオブジェクトのレスポンス `status` フィールドがクエリの結果となります。例:

```bash
kubectl create -f - -o yaml << EOF
apiVersion: authorization.k8s.io/v1
kind: SelfSubjectAccessReview
spec:
  resourceAttributes:
    group: apps
    resource: deployments
    verb: create
    namespace: dev
EOF
```

生成されるSelfSubjectAccessReviewは次のようになります:

{{< highlight yaml "linenos=false,hl_lines=11-13" >}}
apiVersion: authorization.k8s.io/v1
kind: SelfSubjectAccessReview
metadata:
  creationTimestamp: null
spec:
  resourceAttributes:
    group: apps
    resource: deployments
    verb: create
    namespace: dev
status:
  allowed: true
  denied: false
{{< /highlight >}}

## {{% heading "whatsnext" %}}

* 認証の詳細については、[認証](/ja/docs/reference/access-authn-authz/authentication/)を参照してください。
* 概要については、[Kubernetes APIへのアクセス制御](/ja/docs/concepts/security/controlling-access/)を参照してください。
* アドミッション制御の詳細については、[Using Admission Controllers](/docs/reference/access-authn-authz/admission-controllers/)を参照してください。
* [Common Expression Language in Kubernetes](/docs/reference/using-api/cel/)の詳細を確認してください。
