---
reviewers:
- erictune
- lavalamp
- deads2k
- liggitt
title: 認可
content_type: concept
weight: 30
description: >
  Kubernetes の認可の仕組みと、サポートされている認可モードの詳細。
---

<!-- overview -->

Kubernetes の認可は、[認証](/docs/reference/access-authn-authz/authentication/)の
後に行われます。
通常、リクエストを行うクライアントは、そのリクエストが許可される前に認証
（ログイン）されている必要があります。しかし、Kubernetes は状況によっては
匿名のリクエストも許可します。

認可が API アクセス制御のより広い文脈にどのように位置づけられるかを概要で
把握するには、
[Kubernetes API へのアクセスの制御](/docs/concepts/security/controlling-access/)
を参照してください。

<!-- body -->

## 認可の評決 {#determine-whether-a-request-is-allowed-or-denied}

API リクエストに対する Kubernetes の認可は、API サーバー内で行われます。
API サーバーは、すべてのリクエスト属性をすべてのポリシーに対して評価し、
必要に応じて外部サービスも参照したうえで、リクエストを許可または拒否します。

API リクエストのすべての部分が、何らかの認可メカニズムによって許可される必要が
あります。言い換えると、アクセスはデフォルトで拒否されます。

{{% note %}}
特定の種類のオブジェクトの特定のフィールドに依存するアクセス制御とポリシーは、
{{< glossary_tooltip text="アドミッションコントローラー" term_id="admission-controller" >}}
によって処理されます。

Kubernetes のアドミッションコントロールは、認可が完了した後
（したがって、認可の決定がリクエストの許可であった場合にのみ）に行われます。
{{% /note %}}

複数の[認可モジュール](#authorization-modules)が設定されている場合、
それぞれが順番にチェックされます。
いずれかの authorizer がリクエストを _承認_ または _拒否_ した場合、その決定は
即座に返され、他の authorizer は参照されません。すべてのモジュールがリクエストに
ついて _意見なし（no opinion）_ である場合、リクエストは拒否されます。
全体的な拒否の評決は、API サーバーがリクエストを拒否し、HTTP 403（Forbidden）
ステータスで応答することを意味します。

## 認可で使用されるリクエスト属性

Kubernetes は、以下の API リクエスト属性のみを評価します:

 * **user** - 認証時に提供される `user` 文字列。
 * **group** - 認証されたユーザーが属するグループ名のリスト。
 * **extra** - 認証レイヤーによって提供される、任意の文字列キーから文字列値へのマップ。
 * **API** - リクエストが API リソースに対するものかどうかを示します。
 * **Request path** - `/api` や `/healthz` のような、リソース以外のエンドポイントへのパス。
 * **API request verb** - `get`、`list`、`create`、`update`、`patch`、`watch`、`delete`、`deletecollection` のような API 動詞は、リソースリクエストに使用されます。リソース API エンドポイントのリクエスト動詞を判断するには、[リクエスト動詞と認可](/docs/reference/access-authn-authz/authorization/#determine-the-request-verb)を参照してください。
 * **HTTP request verb** - `get`、`post`、`put`、`delete` のような小文字化された HTTP メソッドは、リソース以外のリクエストに使用されます。
 * **Resource** - アクセスされるリソースの ID または名前（リソースリクエストの場合のみ）。`get`、`update`、`patch`、`delete` 動詞を使用するリソースリクエストでは、リソース名を指定する必要があります。
 * **Subresource** - アクセスされるサブリソース（リソースリクエストの場合のみ）。これは標準のサブリソース（たとえば `status` や `scale`）也可以是、きめ細かい認可に使用される合成サブリソースです。
 * **Namespace** - アクセスされるオブジェクトの名前空間（名前空間付きリソースリクエストの場合のみ）。
 * **API group** - アクセスされる {{< glossary_tooltip text="API グループ" term_id="api-group" >}}（リソースリクエストの場合のみ）。空の文字列は _コア_ [API グループ](/docs/reference/using-api/#api-groups)を指定します。

### リクエスト動詞と認可 {#determine-the-request-verb}

#### リソース以外のリクエスト {#request-verb-non-resource}

`/api/v1/...` や `/apis/<group>/<version>/...` 以外のエンドポイントへのリクエストは
_リソース以外のリクエスト_ と見なされ、リクエストの小文字化された HTTP メソッドが
動詞として使用されます。
たとえば、`/api` や `/healthz` のようなエンドポイントに HTTP で `GET` リクエストを
行う場合、動詞として **get** が使用されます。

#### リソースリクエスト {#request-verb-resource}

リソース API エンドポイントのリクエスト動詞を判断するには、Kubernetes は使用された
HTTP 動詞をマッピングし、リクエストが個々のリソースに対して作用するのか、
リソースのコレクションに対して作用するのかを考慮します:

HTTP 動詞     | リクエスト動詞
--------------|---------------
`POST`        | **create**
`GET`, `HEAD` | **get**（個々のリソースの場合）、**list**（コレクションの場合、完全なオブジェクトの内容を含む）、**watch**（個々のリソースまたはリソースのコレクションを監視する場合）
`PUT`         | **update**
`PATCH`       | **patch**
`DELETE`      | **delete**（個々のリソースの場合）、**deletecollection**（コレクションの場合）

{{< caution >}}
**get**、**list**、**watch** の各動詞は、いずれもリソースの完全な詳細を返すことが
できます。返されるデータへのアクセスという点では、これらは同等です。
たとえば、`secrets` に対する **list** は、返される任意のリソースの **data** 属性を
明らかにします。
{{< /caution >}}

Kubernetes は、特殊化された動詞を使用して追加の権限の認可をチェックすることが
あります。たとえば:

* [認証](/docs/reference/access-authn-authz/authentication/)の特殊なケース
  * コア API グループの `users`、`groups`、`serviceaccounts` に対する **impersonate** 動詞、および `authentication.k8s.io` API グループの `userextras`。
* [CertificateSigningRequests の認可](/docs/reference/access-authn-authz/certificate-signing-requests/#authorization)
  * CertificateSigningRequests に対する **approve** 動詞、および既存の承認の改訂に対する **update**。
* [RBAC](/docs/reference/access-authn-authz/rbac/#privilege-escalation-prevention-and-bootstrapping)
  * `rbac.authorization.k8s.io` API グループの `roles` および `clusterroles` リソースに対する **bind** 動詞および **escalate** 動詞。
* [動的リソース割り当て（DRA）](/docs/concepts/scheduling-eviction/dynamic-resource-allocation/)
  * `resource.k8s.io` API グループの `resourceclaims/binding` や `resourceclaims/driver` のような合成サブリソース。
  * DRA ドライバーの `resourceclaims/status` 更新のための `associated-node:update`、`associated-node:patch`、`arbitrary-node:update`、`arbitrary-node:patch` のようなノード認識動詞。
* [破損したリソースの強制削除](/docs/reference/using-api/api-concepts/#force-deletion)
  * リソースに対する **unsafe-delete-ignore-read-errors** 動詞。**delete** 動詞に加えてチェックされます。

## 認可コンテキスト

Kubernetes は、REST API リクエストに共通の属性を想定しています。これは、
Kubernetes の認可が、Kubernetes API 以外の API も処理する可能性のある、
組織全体またはクラウドプロバイダー全体の既存のアクセス制御システムと連携して
動作することを意味します。

## 認可モード {#authorization-modules}

Kubernetes API サーバーは、いくつかの認可モードのいずれかを使用してリクエストを
認可できます:

`AlwaysAllow`
: このモードはすべてのリクエストを許可します。これにより[セキュリティリスク](#warning-always-allow)が生じます。この認可モードは、API リクエストの認可を必要としない場合（たとえばテストの場合）にのみ使用してください。

`AlwaysDeny`
: このモードはすべてのリクエストをブロックします。この認可モードはテストにのみ使用してください。

`ABAC` ([属性ベースアクセス制御](/docs/reference/access-authn-authz/abac/))
: Kubernetes の ABAC モードは、属性を組み合わせてポリシーを使用してユーザーにアクセス権を付与するアクセス制御パラダイムを定義します。ポリシーは任意の種類の属性（ユーザー属性、リソース属性、オブジェクト、環境属性など）を使用できます。

`RBAC` ([ロールベースアクセス制御](/docs/reference/access-authn-authz/rbac/))
: Kubernetes RBAC は、エンタープライズ内の個々のユーザーの役割に基づいて、コンピューターやネットワークリソースへのアクセスを規制する方法です。この文脈では、アクセスとは、個々のユーザーがファイルの表示、作成、変更などの特定のタスクを実行する能力を指します。
  このモードでは、Kubernetes は `rbac.authorization.k8s.io` API グループを使用して認可の決定を駆動し、Kubernetes API を通じて権限ポリシーを動的に構成できるようにします。

`Node`
: kubelet が実行するようにスケジュールされている Pod に基づいて kubelet に権限を付与する、特殊用途の認可モードです。Node 認可モードの詳細については、[Node 認可](/docs/reference/access-authn-authz/node/)を参照してください。

`Webhook`
: 認可のための Kubernetes [Webhook モード](/docs/reference/access-authn-authz/webhook/)は、同期的な HTTP 呼び出しを行い、リモート HTTP サービスがクエリに応答するまでリクエストをブロックします。呼び出しを処理する独自のソフトウェアを作成するか、エコシステムのソリューションを使用できます。

<a id="warning-always-allow" />

{{< warning >}}
`AlwaysAllow` モードを有効にすると認可がバイパスされます。信頼できない
**すべて** の潜在的な API クライアント（実行するワークロードを含む）が存在する
クラスターでは、このモードを使用しないでください。

認可メカニズムは通常、_拒否_ または _意見なし_ の結果のいずれかを返します。
詳細については、[認可の評決](#determine-whether-a-request-is-allowed-or-denied)を参照してください。
`AlwaysAllow` を有効にすると、他のすべての authorizer が「意見なし」を返した場合に
リクエストが許可されることを意味します。たとえば、`--authorization-mode=AlwaysAllow,RBAC` は、
Kubernetes RBAC が否定的（拒否）なアクセスルールを提供しないため、
`--authorization-mode=AlwaysAllow` と同じ効果を持ちます。

API サーバーがパブリックインターネットから到達可能な Kubernetes クラスターでは、
`AlwaysAllow` モードを使用しないでください。
{{< /warning >}}

### system:masters グループ

`system:masters` グループは、API サーバーへの無制限のアクセスを付与する
Kubernetes の組み込みグループです。このグループに割り当てられた任意のユーザーは、
RBAC または Webhook メカニズムによって課される認可制限をバイパスして、
完全なクラスター管理者権限を持ちます。
このグループに[ユーザーを追加することは避けてください](/docs/concepts/security/rbac-good-practices/#least-privilege)。
ユーザーに cluster-admin 権限を付与する必要がある場合は、組み込みの
`cluster-admin` ClusterRole への
[ClusterRoleBinding](/docs/reference/access-authn-authz/rbac/#user-facing-roles)
を作成できます。

### 認可モードの構成 {#choice-of-authz-config}

Kubernetes API サーバーの authorizer チェーンは、
[構成ファイル](#using-configuration-file-for-authorization)のみ、
または[コマンドライン引数](#using-flags-for-your-authorization-module)
のいずれかを使用して構成できます。

2 つの構成アプローチのいずれか 1 つを選択する必要があります。
`--authorization-config` パスと、`--authorization-mode` および
`--authorization-webhook-*` コマンドライン引数を使用した認可 Webhook の構成の
両方を設定することは許可されていません。
これを試みると、API サーバーは起動時にエラーメッセージを報告し、直ちに終了します。

<!-- keep legacy hyperlinks working -->
<a id="configuring-the-api-server-using-an-authorization-config-file" />

### 認可構成ファイルを使用した API サーバーの構成 {#using-configuration-file-for-authorization}

{{< feature-state feature_gate_name="StructuredAuthorizationConfiguration" >}}

Kubernetes では、複数の Webhook を含む認可チェーンを構成できます。
そのチェーン内の認可項目は、特定順でリクエストを検証する明確に定義された
パラメ関数を持つことができ、失敗時の明示的な Deny など、きめ細かい制御を提供します。

構成ファイルのアプローチでは、リクエストが Webhook に送出される前に
リクエストを事前フィルタリングする
[CEL](/docs/reference/using-api/cel/) ルールを指定することさえでき、
不要な呼び出しを防ぐのに役立ちます。API サーバーは、構成ファイルが変更されると
authorizer チェーンを自動的にリロードします。

認可構成へのパスは、`--authorization-config` コマンドライン引数を使用して
指定します。

構成ファイルの代わりにコマンドライン引数を使用したい場合も、それは有効で
サポートされているアプローチです。
一部の認可機能（たとえば、複数の Webhook、Webhook の失敗ポリシー、
事前フィルタールール）は、認可構成ファイルを使用した場合にのみ利用できます。

#### 構成の例 {#authz-config-example}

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

構成ファイルを使用して authorizer チェーンを構成する場合は、すべての
コントロールプレーンノードが同じファイル内容を持つようにしてください。
クラスターのアップグレード/ダウングレー 時には、API サーバーの構成に注意してください。
たとえば、Kubernetes {{< skew currentVersionAddMinor -1 >}} から
Kubernetes {{< skew currentVersion >}} にアップグレードする場合、
クラスターをアップグレードする前に、構成ファイルが
Kubernetes {{< skew currentVersion >}} が理解できる形式であることを確認する
必要があります。{{< skew currentVersionAddMinor -1 >}} にダウングレー する場合は、
構成を適切に設定する必要があります。

#### 認可構成とリロード

Kubernetes は、API サーバーがファイルへの変更を観測したときに認可構成ファイルを
リロードし、変更イベントが観測されなかった場合は 60 秒のスケジュールでも
リロードします。

{{< note >}}
リロード時に、ファイル内のすべての非 Webhook authorizer タイプが変更されないことを
確認する必要があります。

リロードは、Node または RBAC の authorizer を追加または削除しては**なりません**
（並べ替えはできますが、追加や削除はできません）。
{{< /note >}}

### コマンドラインによる認可モードの構成 {#using-flags-for-your-authorization-module}

以下のモードを使用できます:

* `--authorization-mode=ABAC`（属性ベースアクセス制御モード）
* `--authorization-mode=RBAC`（ロールベースアクセス制御モード）
* `--authorization-mode=Node`（Node authorizer）
* `--authorization-mode=Webhook`（Webhook 認可モード）
* `--authorization-mode=AlwaysAllow`（常にリクエストを許可します。[セキュリティリスク](#warning-always-allow)があります）
* `--authorization-mode=AlwaysDeny`（常にリクエストを拒否します）

複数の認可モードを選択できます。たとえば:
`--authorization-mode=Node,RBAC,Webhook`

Kubernetes は、API サーバーのコマンドラインで指定した順序に基づいて認可モジュールを
チェックするため、より前のモジュールがリクエストを許可または拒否する優先度を
持ちます。

`--authorization-mode` コマンドライン引数を、[ローカルファイルを使用した認可の構成](#using-configuration-file-for-authorization-mode)に
使用される `--authorization-config` コマンドライン引数と組み合わせることはできません。

API サーバーのコマンドライン引数の詳細については、
[`kube-apiserver` リファレンス](/docs/reference/command-line-tools-reference/kube-apiserver/)
を参照してください。

## ワークロードの作成または編集による権限昇格 {#privilege-escalation-via-pod-creation}

名前空間内の Pod を直接、または間接的な[ワークロード管理](/docs/concepts/architecture/controller/)を
可能にするオブジェクトを介して作成/編集できるユーザーは、その名前空間で
権限を昇格できる可能性があります。
権限昇格の潜在的な経路には、Kubernetes の
[API 拡張](/docs/concepts/extend-kubernetes/#api-extensions)
とそれに関連する {{< glossary_tooltip term_id="controller" text="コントローラー" >}} が含まれます。

{{< caution >}}
クラスター管理者として、ワークロードを作成または編集するアクセスを付与する際は
注意してください。
これらがどのように悪用される可能性があるかの詳細は、
[昇格経路](/docs/reference/access-authn-authz/authorization/#escalation-paths)
に文書化されています。
{{< /caution >}}

### 昇格経路 {#escalation-paths}

その名前空間で任意の Pod を実行することをユーザーに許可する場合、
攻撃者や信頼できないユーザーが名前空間内で追加の権限を得る方法はいくつかあります:

- その名前空間内の任意の Secret をマウントする
  - 他のワークロード向けの機密情報へのアクセスに使用できます
  - より特権的な ServiceAccount のサービスアカウントトークンを取得するために使用できます
- その名前空間内の任意の ServiceAccount を使用する
  - 別のワークロードとして Kubernetes API アクションを実行できます（impersonation）
  - その ServiceAccount が持つ任意の特権アクションを実行できます
- その名前空間内の他のワークロード向けの ConfigMap をマウントまたは使用する
  - データベースのホスト名など、他のワークロード向けの情報を取得するために使用できます
- その名前空間内の他のワークロード向けのボリュームをマウントする
  - 他のワークロード向けの情報を取得するため、およびそれを変更するために使用できます

{{< caution >}}
システム管理者として、上記の領域への変更をユーザーに許可する
CustomResourceDefinition をデプロイする際は注意してください。
これにより権限昇格の経路が開かれる可能性があります。
認可制御を決定する際には、この種別の変更の影響を検討してください。
{{< /caution >}}

## API アクセスの確認

`kubectl` は、API 認可レイヤーをすばやくクエリするための `auth can-i` サブコマンドを
提供します。
このコマンドは `SelfSubjectAccessReview` API を使用して、現在のユーザーが特定の
アクションを実行できるかどうかを判断し、使用されている認可モードに関係なく
機能します。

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

管理者は、これを[ユーザー impersonation](/docs/reference/access-authn-authz/authentication/#user-impersonation)
と組み合わせて、他のユーザーが実行できるアクションを判断できます。

```bash
kubectl auth can-i list secrets --namespace dev --as dave
```

出力は次のようになります:

```
no
```

同様に、Namespace `dev` の `dev-sa` という名前の ServiceAccount が Namespace
`target` の Pod を list できるかどうかを確認するには:

```bash
kubectl auth can-i list pods \
    --namespace target \
    --as system:serviceaccount:dev:dev-sa
```

出力は次のようになります:

```
yes
```

SelfSubjectAccessReview は `authorization.k8s.io` API グループの一部であり、
API サーバーの認可を外部サービスに公開します。
このグループの他のリソースには以下が含まれます:

SubjectAccessReview
: 現在のユーザーだけでなく、任意のユーザーのアクセスレビュー。認可の決定を API サーバーに委任するのに有用です。たとえば、kubelet と拡張 API サーバーは、これを使用して、自らの API へのユーザーアクセスを判断します。

LocalSubjectAccessReview
: SubjectAccessReview と同様ですが、特定の名前空間に制限されます。

SelfSubjectRulesReview
: ユーザーが名前空間内で実行できるアクションのセットを返すレビュー。ユーザーが自分のアクセスをすばやく要約したり、UI がアクションを非表示/表示したりするのに有用です。

これらの API は、通常の Kubernetes リソースを作成することでクエリでき、
返されるオブジェクトの応答 `status` フィールドがクエリの結果です。
たとえば:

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

生成される SelfSubjectAccessReview は次のようになります:

{{< highlight yaml "linenos=false,hl_lines=11-13" >}}
apiVersion: authorization.k8s.io/v1
kind: SelfSubjectAccessReview
metadata:
  creationTimestamp: null
spec:
  resourceAttributes:
    group: apps
    resource: deployments
    namespace: dev
    verb: create
status:
  allowed: true
  denied: false
{{< /highlight >}}

## {{% heading "whatsnext" %}}

* 認証の詳細については、[認証](/docs/reference/access-authn-authz/authentication/)を参照してください。
* 概要については、[Kubernetes API へのアクセスの制御](/docs/concepts/security/controlling-access/)を参照してください。
* アドミッションコントロールの詳細については、[アドミッションコントローラーの使用](/docs/reference/access-authn-authz/admission-controllers/)を参照してください。
* [Kubernetes の Common Expression Language](/docs/reference/using-api/cel/) の詳細を参照してください。