---
reviewers:
- timstclair
- deads2k
- liggitt
title: ノード認可を使用する
content_type: concept
weight: 34
---

<!-- overview -->
ノード認可は、kubeletが行うAPIリクエストを特に認可するための、専用の認可モードです。


<!-- body -->
## 概要 {#overview}

ノードオーソライザーは、kubeletがAPI操作を行うことを許可します。これには以下が含まれます:

読み取り操作:

* サービス
* エンドポイント
* ノード
* Pod
* kubeletのノードにバインドされたPodに関連するSecret、ConfigMap、PersistentVolumeClaim、PersistentVolume

{{< feature-state feature_gate_name="AuthorizeNodeWithSelectors" >}}

kubeletは、自分自身のNodeオブジェクトの読み取りと、そのノードにバインドされたPodの読み取りに制限されます。

書き込み操作:

* ノードとノードのステータス（`NodeRestriction`アドミッションプラグインを有効にすると、kubeletが変更できる対象を自分自身のノードに制限できます）
* PodとPodのステータス（`NodeRestriction`アドミッションプラグインを有効にすると、kubeletが変更できる対象を自分自身にバインドされたPodに制限できます）
* イベント

認証関連の操作:

* TLSブートストラップのための
  [CertificateSigningRequests API](/docs/reference/access-authn-authz/certificate-signing-requests/)
  への読み取り/書き込みアクセス
* 委任された認証/認可チェックのためにTokenReviewとSubjectAccessReviewを作成する機能

将来のリリースでは、kubeletが正しく動作するために必要な最小限の権限セットを持つことを保証するために、ノードオーソライザーが権限を追加または削除する場合があります。

ノードオーソライザーによって認可されるためには、kubeletは`system:nodes`グループに属していることを示す認証情報を、`system:node:<nodeName>`という形式のユーザー名とともに使用しなければなりません。
このグループとユーザー名の形式は、[kubelet TLSブートストラップ](/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)の一部として各kubelet用に作成されるIDと一致します。

`<nodeName>`の値は、kubeletによって登録されたノードの名前と正確に一致しなければ**なりません**。デフォルトでは、これは`hostname`によって提供されるホスト名、または[kubeletのオプション](/docs/reference/command-line-tools-reference/kubelet/)`--hostname-override`で上書きされたものです。ただし、`--cloud-provider` kubeletオプションを使用する場合、特定のホスト名はクラウドプロバイダーによって決定され、ローカルの`hostname`と`--hostname-override`オプションは無視されることがあります。
kubeletがホスト名を決定する方法の詳細については、[kubeletオプションのリファレンス](/docs/reference/command-line-tools-reference/kubelet/)を参照してください。

ノードオーソライザーを有効にするには、`Node`オーソライザーを含むファイルに`--authorization-config`フラグを設定して、{{< glossary_tooltip text="APIサーバー" term_id="kube-apiserver" >}}を起動します。例えば:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AuthorizationConfiguration
authorizers:
  ...
  - type: Node
  ...
```

または、`Node`を含むカンマ区切りのリストに`--authorization-mode`フラグを設定して、{{< glossary_tooltip text="APIサーバー" term_id="kube-apiserver" >}}を起動します。例えば:
```shell
kube-apiserver --authorization-mode=...,Node --other-options --more-options
```

kubeletが書き込みできるAPIオブジェクトを制限するには、apiserverを`--enable-admission-plugins=...,NodeRestriction,...`で起動して、[NodeRestriction](/docs/reference/access-authn-authz/admission-controllers#noderestriction)アドミッションプラグインを有効にします。

## サービスアカウントトークンのオーディエンス制限 {#service-account-token-audience-restriction}

{{< feature-state feature_gate_name="ServiceAccountNodeAudienceRestriction" >}}

`ServiceAccountNodeAudienceRestriction`[フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)が有効で、`NodeRestriction`アドミッションプラグインがアクティブな場合、kubeletは、そのノードで実行中のPodがすでに参照しているオーディエンスに対するサービスアカウントトークンしかリクエストできません。これにより、侵害されたノードが任意のオーディエンスに対するトークンを取得することを防ぎます。

許可されるオーディエンスは、Podのspecから決定されます:

- デフォルトのAPIサーバーのオーディエンス（空、またはAPIサーバーに設定されたオーディエンス）。
- プロジェクトされたサービスアカウントトークンボリュームのソースに設定されたオーディエンス。
- Podが使用するCSIドライバーの`spec.tokenRequests`に設定されたオーディエンス。インラインCSIボリューム、PersistentVolumeClaimベースのボリューム、エフェメラルボリュームのいずれを経由する場合も含みます。

これは、[イメージ認証情報プロバイダーのためのサービスアカウントトークン](/docs/tasks/administer-cluster/kubelet-credential-provider/#service-account-token-for-image-pulls)を使用する場合に特に関連します。この場合、kubeletはPodに代わって、レジストリ固有のオーディエンスを持つトークンをリクエストします。

### RBACで追加のオーディエンスを許可する {#allowing-additional-audiences}

kubeletに、Podのspecが参照する範囲を超えたオーディエンスに対するトークンのリクエストを許可できます。kubeletがPodのspecに見つからないオーディエンスを持つトークンをリクエストすると、NodeRestrictionアドミッションプラグインは、次の属性で認可チェックを実行し、kubeletが認可されているかどうかを確認します:

| 属性  | 値 |
| ---------- | ----- |
| Verb       | `request-serviceaccounts-token-audience` |
| APIグループ  | （空文字列。コアAPIグループを意味します） |
| Resource   | リクエストされたオーディエンスの値 |
| Name       | サービスアカウント名 |
| Namespace  | サービスアカウントの名前空間 |

これらのチェックを認可するには、標準的なRBACルールを使用できます。`resources`フィールドは許可されるオーディエンスを制御し、`resourceNames`フィールドはルールが適用されるサービスアカウントを制御します。

例えば、特定のサービスアカウントに対して、kubeletがオーディエンス`my-registry-audience`をリクエストできるようにするには:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-audience-my-registry
rules:
- verbs: ["request-serviceaccounts-token-audience"]
  apiGroups: [""]
  resources: ["my-registry-audience"]
  resourceNames: ["my-service-account"]
```

`resourceNames`を省略すると、そのオーディエンスはすべてのサービスアカウントに対して許可されます。`resources`にワイルドカード（`"*"`）を使用すると、すべてのオーディエンスが許可されます:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-audience-unrestricted
rules:
- verbs: ["request-serviceaccounts-token-audience"]
  apiGroups: [""]
  resources: ["*"]  # any audience
  # no resourceNames: any service account
```

ClusterRoleを`system:nodes`グループにバインドすると、すべてのkubeletに適用されます:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-audience-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: node-audience-my-registry
subjects:
- kind: Group
  name: system:nodes
  apiGroup: rbac.authorization.k8s.io
```

{{< note >}}
この制限はNodeRestrictionアドミッションプラグインの一部であり、ノードID（kubelet）にのみ適用されます。`TokenRequest` APIの他の呼び出し元がリクエストできるオーディエンスを制限するものではありません。他の呼び出し元を制限する必要がある場合は、[ValidatingAdmissionPolicy](/docs/reference/access-authn-authz/validating-admission-policy/)の使用を検討してください。
{{< /note >}}

## 移行時の考慮事項 {#migration-considerations}

### `system:nodes`グループの外にあるkubelet

`system:nodes`グループの外にあるkubeletは、`Node`認可モードでは認可されず、現在それらを認可している仕組みによって引き続き認可される必要があります。
ノードアドミッションプラグインは、これらのkubeletからのリクエストを制限しません。

### 区別されていないユーザー名を持つkubelet

一部のデプロイメントでは、kubeletは`system:nodes`グループに属する認証情報を持っていますが、`system:node:...`形式のユーザー名を持っていないため、関連付けられた特定のノードを識別できません。
これらのkubeletは、`Node`認可モードでは認可されず、現在それらを認可している仕組みによって引き続き認可される必要があります。

デフォルトのノード識別子の実装ではこれらのkubeletをノードIDとは見なさないため、`NodeRestriction`アドミッションプラグインはこれらのkubeletからのリクエストを無視します。
