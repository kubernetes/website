---
reviewers:
- liggitt
- mikedanese
- munnerz
- enj
title: 証明書と証明書署名リクエスト
api_metadata:
- apiVersion: "certificates.k8s.io/v1"
  kind: "CertificateSigningRequest"
  override_link_text: "CSR v1"
- apiVersion: "certificates.k8s.io/v1"
  kind: "PodCertificateRequest"
- apiVersion: "certificates.k8s.io/v1"
  kind: "ClusterTrustBundle"
content_type: concept
weight: 60
---

<!-- overview -->

Kubernetesの証明書およびトラストバンドルAPIは、Kubernetes APIのクライアントが認証局（CA）から[X.509](https://www.itu.int/rec/T-REC-X.509) {{< glossary_tooltip term_id="certificate" text="certificates" >}}をプログラムから要求・取得できるインターフェースを提供し、X.509認証情報のプロビジョニングを自動化します。

[トラストバンドル](#cluster-trust-bundles)の配布もサポートしています。

<!-- body -->

## 証明書署名リクエスト

{{< feature-state for_k8s_version="v1.19" state="stable" >}}

[CertificateSigningRequest](/docs/reference/kubernetes-api/authentication-resources/certificate-signing-request-v1/)（CSR）リソースは、指定した署名者に証明書への署名を要求するために使用します。要求は、署名される前に承認または拒否できます。

### 署名リクエストの処理

CertificateSigningRequestリソースタイプを使用すると、クライアントは署名リクエストに基づいてX.509証明書の発行を要求できます。CertificateSigningRequestオブジェクトには、PEMでエンコードされたPKCS#10署名リクエストが`spec.request`フィールドに含まれます。CertificateSigningRequestでは、リクエストの宛先となる署名者を`spec.signerName`フィールドで指定します。APIバージョン`certificates.k8s.io/v1`以降では、`spec.signerName`は必須フィールドです。Kubernetes v1.22以降では、クライアントは`spec.expirationSeconds`フィールドを設定して、発行される証明書に特定の有効期間を要求できます。このフィールドに設定できる最小値は`600`（10分）です。

作成したCertificateSigningRequestは、署名される前に承認されていなければなりません。選択された署名者によっては、CertificateSigningRequestが{{< glossary_tooltip text="controller" term_id="controller" >}}によって自動的に承認されることがあります。それ以外の場合は、REST API（またはclient-go）を使うか、`kubectl certificate approve`を実行して、CertificateSigningRequestを手動で承認する必要があります。同様に、CertificateSigningRequestを拒否することもできます。拒否すると、設定された署名者に対して、そのリクエストに署名してはならないことを通知します。

承認された証明書については、次に署名を行います。署名コントローラーはまず署名の条件が満たされていることを検証し、その後、証明書を作成します。続いて署名コントローラーはCertificateSigningRequestを更新し、作成した証明書を既存のCertificateSigningRequestオブジェクトの`status.certificate`フィールドに格納します。`status.certificate`フィールドは空であるか、PEM形式でエンコードされたX.509証明書を含みます。署名者が処理するまで、CertificateSigningRequestの`status.certificate`フィールドは空です。

`status.certificate`フィールドに値が設定されるとリクエストは完了し、クライアントはCertificateSigningRequestリソースから署名済み証明書のPEMデータを取得できます。承認の条件が満たされない場合、署名者は証明書への署名を拒否できます。

古いCertificateSigningRequestリソースがクラスター内に残り続ける数を減らすため、ガベージコレクションコントローラーが定期的に実行されます。ガベージコレクションは、一定期間状態が変化していないCertificateSigningRequestを削除します。

* 承認済みリクエスト: 1時間後に自動的に削除
* 拒否済みリクエスト: 1時間後に自動的に削除
* 失敗したリクエスト: 1時間後に自動的に削除
* 保留中のリクエスト: 24時間後に自動的に削除
* すべてのリクエスト: 発行された証明書の有効期限が切れた後に自動的に削除

### 証明書署名の認可 {#authorization}

CertificateSigningRequestの作成と、任意のCertificateSigningRequestの取得を許可するには、次の権限が必要です。

* Verbs: `create`、`get`、`list`、`watch`、group: `certificates.k8s.io`、resource: `certificatesigningrequests`

例:

{{% code_sample file="access/certificate-signing-request/clusterrole-create.yaml" %}}

CertificateSigningRequestの承認を許可するには、次の権限が必要です。

* Verbs: `get`、`list`、`watch`、group: `certificates.k8s.io`、resource: `certificatesigningrequests`
* Verbs: `update`、group: `certificates.k8s.io`、resource: `certificatesigningrequests/approval`
* Verbs: `approve`、group: `certificates.k8s.io`、resource: `signers`、resourceName: `<signerNameDomain>/<signerNamePath>`または`<signerNameDomain>/*`

例:

{{% code_sample file="access/certificate-signing-request/clusterrole-approve.yaml" %}}

CertificateSigningRequestへの署名を許可するには、次の権限が必要です。

* Verbs: `get`、`list`、`watch`、group: `certificates.k8s.io`、resource: `certificatesigningrequests`
* Verbs: `update`、group: `certificates.k8s.io`、resource: `certificatesigningrequests/status`
* Verbs: `sign`、group: `certificates.k8s.io`、resource: `signers`、resourceName: `<signerNameDomain>/<signerNamePath>`または`<signerNameDomain>/*`

{{% code_sample file="access/certificate-signing-request/clusterrole-sign.yaml" %}}

## 署名者

署名者は、セキュリティ証明書に署名する可能性のある、または署名したエンティティを抽象的に表します。

特定のクラスターの外部から利用できる署名者は、その仕組みに関する情報を提供する必要があります。そうすることで利用者は、その署名者がCertificateSigningRequestおよび（有効になっている場合は）[ClusterTrustBundles](#cluster-trust-bundles)に対して何を意味するのかを理解できます。情報には次の項目を含めます。

1. **信頼の配布**: トラストアンカー（CA証明書または証明書バンドル）の配布方法。
1. **許可されるサブジェクト**: 許可されないサブジェクトが要求された場合の制限と動作。
1. **許可されるx509拡張**: IP subjectAltName、DNS subjectAltName、Email subjectAltName、URI subjectAltNameなど、および許可されない拡張が要求された場合の動作。
1. **許可されるキー用途 / 拡張キー用途**: CSRに署名者が決定した用途と異なる用途が指定された場合の制限と動作。
1. **有効期限 / 証明書の有効期間**: 署名者が固定するのか、管理者が設定できるのか、CSRの`spec.expirationSeconds`フィールドで決まるのかなど。また、署名者が決定した有効期限がCSRの`spec.expirationSeconds`フィールドと異なる場合の動作。
1. **CAビットの許可 / 不許可**: 署名者が許可していないにもかかわらず、CSRにCA証明書の要求が含まれている場合の動作。

通常、CertificateSigningRequestの`status.certificate`フィールドには、CSRが承認され証明書が発行されると、PEMでエンコードされた単一のX.509証明書が格納されます。署名者によっては、`status.certificate`フィールドに複数の証明書を格納します。その場合は、追加の証明書が何を意味するのかを署名者のドキュメントに記載してください。たとえば、TLSハンドシェイクで提示する証明書と中間証明書を格納する場合があります。

_トラストアンカー_（ルート証明書）を利用可能にする場合は、CertificateSigningRequestおよびその`status.certificate`フィールドとは別に提供してください。たとえば、ClusterTrustBundleを使用できます。

PKCS#10署名リクエスト形式には、証明書の有効期限や有効期間を指定する標準的な仕組みがありません。そのため、有効期限や有効期間はCSRオブジェクトの`spec.expirationSeconds`フィールドで設定する必要があります。組み込みの署名者は、`spec.expirationSeconds`が指定されていない場合のデフォルトとして、`ClusterSigningDuration`設定オプション（kube-controller-managerの`--cluster-signing-duration`コマンドラインフラグ）を使用します。このデフォルトは1年です。`spec.expirationSeconds`が指定されている場合は、`spec.expirationSeconds`と`ClusterSigningDuration`のうち短い方が使用されます。

{{< note >}}
`spec.expirationSeconds`フィールドはKubernetes v1.22で追加されました。それより前のKubernetesバージョンでは、このフィールドは考慮されません。v1.22より前のKubernetes APIサーバーは、オブジェクト作成時にこのフィールドを黙って削除します。
{{< /note >}}

### Kubernetesの署名者

Kubernetesには、よく知られた`signerName`をそれぞれ持つ組み込み署名者があります。

1. `kubernetes.io/kube-apiserver-client`: APIサーバーがクライアント証明書として認める証明書に署名します。{{< glossary_tooltip term_id="kube-controller-manager" >}}によって自動承認されることはありません。
   1. 信頼の配布: 署名済み証明書はAPIサーバーによってクライアント証明書として認められなければなりません。CAバンドルは他の手段では配布されません。
   1. 許可されるサブジェクト: サブジェクトに制限はありません。ただし、承認者と署名者は承認または署名しないことを選択できます。クラスター管理者レベルのユーザーやグループなど、特定のサブジェクトはディストリビューションやインストールによって異なりますが、承認・署名前に十分な確認が必要です。`CertificateSubjectRestriction`アドミッションプラグインは、`system:masters`を制限するためデフォルトで有効ですが、クラスター内のクラスター管理者サブジェクトはこれだけとは限りません。
   1. 許可されるx509拡張: subjectAltNameとキー用途の拡張を認め、それ以外の拡張を破棄します。
   1. 許可されるキー用途: `["client auth"]`を含めなければなりません。`["digital signature", "key encipherment", "client auth"]`に含まれないキー用途を指定してはなりません。
   1. 有効期限 / 証明書の有効期間: この署名者のkube-controller-manager実装では、`--cluster-signing-duration`オプション、または指定されている場合はCSRオブジェクトの`spec.expirationSeconds`フィールドのうち短い方に設定されます。
   1. CAビットの許可 / 不許可: 許可されません。

1. `kubernetes.io/kube-apiserver-client-kubelet`: APIサーバーがクライアント証明書として認めるクライアント証明書に署名します。{{< glossary_tooltip term_id="kube-controller-manager" >}}によって自動承認されることがあります。
   1. 信頼の配布: 署名済み証明書はAPIサーバーによってクライアント証明書として認められなければなりません。CAバンドルは他の手段では配布されません。
   1. 許可されるサブジェクト: 組織は厳密に`["system:nodes"]`、コモンネームは"`system:node:${NODE_NAME}`"です。
   1. 許可されるx509拡張: キー用途の拡張を認め、subjectAltName拡張を禁止し、それ以外の拡張を破棄します。
   1. 許可されるキー用途: `["key encipherment", "digital signature", "client auth"]`または`["digital signature", "client auth"]`。
   1. 有効期限 / 証明書の有効期間: この署名者のkube-controller-manager実装では、`--cluster-signing-duration`オプション、または指定されている場合はCSRオブジェクトの`spec.expirationSeconds`フィールドのうち短い方に設定されます。
   1. CAビットの許可 / 不許可: 許可されません。

1. `kubernetes.io/kubelet-serving`: APIサーバーが有効なkubeletサービング証明書として認めるサービング証明書に署名しますが、それ以外の保証はありません。{{< glossary_tooltip term_id="kube-controller-manager" >}}によって自動承認されることはありません。
   1. 信頼の配布: 署名済み証明書は、kubeletへの接続を終端するために有効な証明書としてAPIサーバーに認められなければなりません。CAバンドルは他の手段では配布されません。
   1. 許可されるサブジェクト: 組織は厳密に`["system:nodes"]`、コモンネームは"`system:node:${NODE_NAME}`"です。
   1. 許可されるx509拡張: キー用途およびDNSName/IPAddress subjectAltName拡張を認め、EmailAddressおよびURI subjectAltName拡張を禁止し、それ以外の拡張を破棄します。少なくとも1つのDNSまたはIP subjectAltNameが存在しなければなりません。
   1. 許可されるキー用途: `["key encipherment", "digital signature", "server auth"]`または`["digital signature", "server auth"]`。
   1. 有効期限 / 証明書の有効期間: この署名者のkube-controller-manager実装では、`--cluster-signing-duration`オプション、または指定されている場合はCSRオブジェクトの`spec.expirationSeconds`フィールドのうち短い方に設定されます。
   1. CAビットの許可 / 不許可: 許可されません。

1. `kubernetes.io/legacy-unknown`: 信頼について一切保証しません。Kubernetesのサードパーティー製ディストリビューションによっては、この署名者が署名したクライアント証明書を認める場合があります。安定版のCertificateSigningRequest API（`certificates.k8s.io/v1`以降）では、`signerName`に`kubernetes.io/legacy-unknown`を設定できません。{{< glossary_tooltip term_id="kube-controller-manager" >}}によって自動承認されることはありません。
   1. 信頼の配布: なし。Kubernetesクラスターにおいて、この署名者に対する標準的な信頼や配布方法はありません。
   1. 許可されるサブジェクト: 任意。
   1. 許可されるx509拡張: subjectAltNameとキー用途の拡張を認め、それ以外の拡張を破棄します。
   1. 許可されるキー用途: 任意。
   1. 有効期限 / 証明書の有効期間: この署名者のkube-controller-manager実装では、`--cluster-signing-duration`オプション、または指定されている場合はCSRオブジェクトの`spec.expirationSeconds`フィールドのうち短い方に設定されます。
   1. CAビットの許可 / 不許可: 許可されません。

1. `kubernetes.io/kube-apiserver-serving`: kube-apiserverのサービング証明書の検証に使用できる証明書に署名します。署名と承認はkube-controller-managerの外部で処理されます。
    - {{< feature-state feature_gate_name="ClusterTrustBundle" >}}
    1. 信頼の配布: 署名済み証明書は、TLSサーバー認証のためにkube-apiserverによって使用されます。CAバンドルは、`kubernetes.io/kube-apiserver-serving`署名者名で識別できるClusterTrustBundleオブジェクトを使って配布されます。
    1. 許可されるサブジェクト: TLSサーバー認証では、RFC2818により「Subject」自体が非推奨です。ただし、下記の「許可されるx509拡張」セクションにあるDNS/IP {{< glossary_tooltip text="SANs" term_id="san" >}}と同じ規則に従う必要があります。
    1. 許可されるx509拡張: subjectAltNameとキー用途の拡張を認めます。少なくとも1つのDNSまたはIP subjectAltNameが存在しなければなりません。証明書のSANのDNS/IPは、kube-apiserverのホスト名/IPを解決するか指し示す必要があります。
    1. 許可されるキー用途: ["key encipherment", "digital signature", "server auth"]または["digital signature", "server auth"]。
    1. 有効期限 / 証明書の有効期間: 推奨される最大有効期間は30日です。
    1. CAビットの許可 / 不許可: Kubernetesプロジェクトでは推奨していません。

{{< note >}}
`spec.expirationSeconds`フィールドはKubernetes v1.22で追加されました。それより前のKubernetesバージョンでは、このフィールドは考慮されません。v1.22より前のKubernetes APIサーバーは、オブジェクト作成時にこのフィールドを黙って削除します。
{{< /note >}}

kube-controller-managerは、`kubernetes.io/kube-apiserver-serving`を除く各組み込み署名者について[コントロールプレーンの署名](#signer-control-plane)を実装しています。これらの署名者に関する失敗は、kube-controller-managerのログにのみ報告されます。`kubernetes.io/kube-apiserver-serving`署名者の信頼ドメインにおける証明書の署名は、クラスター管理者が完全に制御します。

上記で説明した場合以外の信頼は、厳密には偶然のものです。たとえば、一部のディストリビューションでは`kubernetes.io/legacy-unknown`をkube-apiserverのクライアント証明書として認める場合がありますが、これは標準ではありません。

これらの用途はいずれも、ServiceAccountトークンSecretの`.data[ca.crt]`とは関係ありません。このCAバンドルで保証されるのは、デフォルトサービス（`kubernetes.default.svc`）を使用したAPIサーバーへの接続を検証することだけです。

### カスタム署名者

独自のカスタム署名者を導入することもできます。署名者名には同様の接頭辞を付けますが、独自のドメイン名を使用してください。たとえば、`open-fictional.example`ドメインを使用するオープンソースプロジェクトを代表する場合は、署名者名として`issuer.open-fictional.example/service-mesh`を使用できます。

カスタム署名者はKubernetes APIを使用して証明書を発行します。[APIベースの署名者](#signer-api)を参照してください。

## 署名

### コントロールプレーンの署名者 {#signer-control-plane}

Kubernetesのコントロールプレーンは、kube-controller-managerの一部として、[Kubernetesの署名者](/docs/reference/access-authn-authz/certificate-signing-requests/#kubernetes-signers)をそれぞれ実装しています。

CertificateSigningRequestを作成し、Kubernetesのコントロールプレーンに承認・署名させる実践的な例については、[CertificateSigningRequestを使用してKubernetes APIクライアントの証明書を発行する](/docs/tasks/tls/certificate-issue-client-csr/)を参照してください。

{{< note >}}
Kubernetes v1.18より前のkube-controller-managerは、承認済みとマークされたCSRにはどれでも署名していました。
{{< /note >}}

## 承認または拒否 {#approval-rejection}

[署名者](#signers)は、CertificateSigningRequestに基づいて証明書を発行する前に、通常、そのCSRの発行が_承認_されていることを確認します。

### コントロールプレーンによる自動承認 {#approval-rejection-control-plane}

kube-controller-managerには、`kubernetes.io/kube-apiserver-client-kubelet`というsignerNameを持つ証明書用の組み込み承認者が含まれています。この承認者は、ノード認証情報用CSRに対するさまざまな権限を認可に委ねます。

kube-controller-managerは、証明書の承認権限を確認するため、SubjectAccessReviewリソースをAPIサーバーにPOSTします。

### `kubectl`を使用した承認または拒否 {#approval-rejection-kubectl}

適切な権限を持つKubernetes管理者は、`kubectl certificate approve`および`kubectl certificate deny`コマンドを使ってCertificateSigningRequestを手動で承認（または拒否）できます。

kubectlでCSRを承認するには、次のようにします。

```shell
kubectl certificate approve <certificate-signing-request-name>
```

同様に、CSRを拒否するには次のようにします。

```shell
kubectl certificate deny <certificate-signing-request-name>
```

### Kubernetes APIを使用した承認または拒否 {#approval-rejection-api-client}

REST APIのユーザーは、承認対象のCSRの`approval`サブリソースにUPDATEリクエストを送信することで、CSRを承認できます。たとえば、特定の種類のCSRを監視し、承認するためのUPDATEを送信する{{< glossary_tooltip term_id="operator-pattern" text="operator" >}}を作成できます。

承認または拒否のリクエストを行うときは、判断した状態に応じて`Approved`または`Denied`のステータス条件を設定します。

`Approved` CSRの場合:

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
...
status:
  conditions:
  - lastUpdateTime: "2020-02-08T11:37:35Z"
    lastTransitionTime: "2020-02-08T11:37:35Z"
    message: Approved by my custom approver controller
    reason: ApprovedByMyPolicy # You can set this to any string
    type: Approved
```

`Denied` CSRの場合:

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
...
status:
  conditions:
  - lastUpdateTime: "2020-02-08T11:37:35Z"
    lastTransitionTime: "2020-02-08T11:37:35Z"
    message: Denied by my custom approver controller
    reason: DeniedByMyPolicy # You can set this to any string
    type: Denied
```

通常、`status.conditions.reason`にはTitleCaseの機械可読な理由コードを設定します。これは慣例であり、任意の値を設定することもできます。人間向けの注記を追加したい場合は、`status.conditions.message`フィールドを使用します。

## APIベースの署名者 {#signer-api}

REST APIのユーザーは、署名対象CSRの`status`サブリソースに**update**リクエストを送信することでCSRに署名できます。

このリクエストでは、`status.certificate`フィールドに署名済み証明書を設定します。このフィールドには、PEMでエンコードされた1つ以上の証明書を格納します。

すべてのPEMブロックには「CERTIFICATE」ラベルが必要で、ヘッダーを含めてはなりません。また、エンコードされたデータは、[RFC5280のセクション4](https://tools.ietf.org/html/rfc5280#section-4.1)に記載されたBERエンコードのASN.1 Certificate構造でなければなりません。

証明書の内容の例:

```
-----BEGIN CERTIFICATE-----
MIIDgjCCAmqgAwIBAgIUC1N1EJ4Qnsd322BhDPRwmg3b/oAwDQYJKoZIhvcNAQEL
BQAwXDELMAkGA1UEBhMCeHgxCjAIBgNVBAgMAXgxCjAIBgNVBAcMAXgxCjAIBgNV
BAoMAXgxCjAIBgNVBAsMAXgxCzAJBgNVBAMMAmNhMRAwDgYJKoZIhvcNAQkBFgF4
MB4XDTIwMDcwNjIyMDcwMFoXDTI1MDcwNTIyMDcwMFowNzEVMBMGA1UEChMMc3lz
dGVtOm5vZGVzMR4wHAYDVQQDExVzeXN0ZW06bm9kZToxMjcuMC4wLjEwggEiMA0G
CSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDne5X2eQ1JcLZkKvhzCR4Hxl9+ZmU3
+e1zfOywLdoQxrPi+o4hVsUH3q0y52BMa7u1yehHDRSaq9u62cmi5ekgXhXHzGmm
kmW5n0itRECv3SFsSm2DSghRKf0mm6iTYHWDHzUXKdm9lPPWoSOxoR5oqOsm3JEh
Q7Et13wrvTJqBMJo1GTwQuF+HYOku0NF/DLqbZIcpI08yQKyrBgYz2uO51/oNp8a
sTCsV4OUfyHhx2BBLUo4g4SptHFySTBwlpRWBnSjZPOhmN74JcpTLB4J5f4iEeA7
2QytZfADckG4wVkhH3C2EJUmRtFIBVirwDn39GXkSGlnvnMgF3uLZ6zNAgMBAAGj
YTBfMA4GA1UdDwEB/wQEAwIFoDATBgNVHSUEDDAKBggrBgEFBQcDAjAMBgNVHRMB
Af8EAjAAMB0GA1UdDgQWBBTREl2hW54lkQBDeVCcd2f2VSlB1DALBgNVHREEBDAC
ggAwDQYJKoZIhvcNAQELBQADggEBABpZjuIKTq8pCaX8dMEGPWtAykgLsTcD2jYr
L0/TCrqmuaaliUa42jQTt2OVsVP/L8ofFunj/KjpQU0bvKJPLMRKtmxbhXuQCQi1
qCRkp8o93mHvEz3mTUN+D1cfQ2fpsBENLnpS0F4G/JyY2Vrh19/X8+mImMEK5eOy
o0BMby7byUj98WmcUvNCiXbC6F45QTmkwEhMqWns0JZQY+/XeDhEcg+lJvz9Eyo2
aGgPsye1o3DpyXnyfJWAWMhOz7cikS5X2adesbgI86PhEHBXPIJ1v13ZdfCExmdd
M1fLPhLyR54fGaY+7/X8P9AZzPefAkwizeXwe9ii6/a08vWoiE4=
-----END CERTIFICATE-----
```

説明用テキストを許可するため、CERTIFICATE PEMブロックの前後に非PEMコンテンツが現れることがありますが、その内容は検証されません。詳細は[RFC7468のセクション5.2](https://www.rfc-editor.org/rfc/rfc7468#section-5.2)を参照してください。

JSONまたはYAMLでエンコードする場合、このフィールドはbase-64エンコードされます。CertificateSigningRequestが承認・署名されると、`status.certificate`フィールドに署名済み証明書が含まれます。上記の証明書例を含むCertificateSigningRequestは、次のようになります。

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
...
status:
  certificate: "LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JS..."
```

## PodCertificateRequests {#pod-certificate-requests}

{{< feature-state feature_gate_name="PodCertificateRequest" >}}

PodCertificateRequestは、クラスター内でPodとして実行されるワークロードに証明書をプロビジョニングするためのAPIオブジェクトです。通常、ユーザーがPodCertificateRequestを直接操作することはありません。[podCertificate
projected volume source](
/docs/concepts/storage/projected-volumes#podcertificate)を使用します。これは、セキュアな鍵のプロビジョニングと証明書の自動更新を処理するkubeletの機能です。Pod内のアプリケーションは、ファイルシステムから証明書を読み取る方法だけを知っていれば済みます。

PodCertificateRequestはCertificateSigningRequestに似ていますが、用途が限定されているため、より単純な形式になっています。

PodCertificateRequestには次のspecフィールドがあります。

* `signerName`: このリクエストの宛先となる署名者。
* `podName`および`podUID`: Kubeletが証明書を要求しているPod。
* `serviceAccountName`および`serviceAccountUID`: Podに対応するServiceAccount。
* `nodeName`および`nodeUID`: Podに対応するNode。
* `maxExpirationSeconds`: ワークロードの作成者がこの証明書について受け入れる最大有効期間。指定しない場合のデフォルトは24時間です。
* `stubPKCS10Request`: 最小限の[PKCS#10](https://www.rfc-editor.org/rfc/rfc2986) CSR。署名者はこのCSRから公開鍵を抽出してください。通常、署名者側でこのフィールドに対して他の処理を行う必要はありません。CSRの署名はAPIサーバーが検証します。Kubeletからのリクエストには、CSR内に公開鍵情報だけが含まれます。
* `unverifiedUserAnnotations`: 署名者の実装に追加情報を渡すためのマップ。[podCertificate projected volume source](/docs/concepts/storage/projected-volumes#podcertificate)の`userAnnotations`フィールドから逐語的にコピーされます。エントリーはオブジェクトメタデータのアノテーションと同じ検証を受けますが、すべてのキーにドメインの接頭辞が必要という点が異なります。値には、フィールド全体のサイズ制限を除き、制限はありません。これらの基本的な検証以外に、APIサーバーは追加の検証を行いません。署名者の実装は、このデータを利用する際に十分注意してください。適切な検証手順を実行するまでは、このデータを本質的に信頼してはなりません。署名者はサポートするキーと値を文書化し、認識できないキーを含むリクエストを拒否してください。

Nodeには、PodCertificateRequestの作成と、自分に関連するPodCertificateRequestの読み取りを行う権限が自動的に付与されます（`spec.nodeName`フィールドで決まります）。`NodeRestriction`アドミッションプラグインが有効な場合、Nodeが現在そのNode上で実行されている実在のPodに対応するPodCertificateRequestだけを作成できるようにします。

作成後、PodCertificateRequestの`spec`は不変です。

CSRとは異なり、PodCertificateRequestには承認フェーズがありません。PodCertificateRequestが作成されると、署名者のコントローラーがリクエストを発行するか拒否するかを直接決定します。発行を試みた際に永続的なエラーが発生した場合は、リクエストを失敗としてマークすることもできます。

これらのいずれかの処理を行うには、署名コントローラーがPodCertificateRequestタイプと署名者名の両方に対する適切な権限を持っている必要があります。

* Verbs: **update**、group: `certificates.k8s.io`、resource: `podcertificaterequests/status`
* Verbs: **sign**、group: `certificates.k8s.io`、resource: `signers`、resourceName: `<signerNameDomain>/<signerNamePath>`または`<signerNameDomain>/*`

署名コントローラーは、リクエストに含まれる情報以外の情報も自由に考慮できますが、リクエスト内の情報は正確であるとみなせます。たとえば、署名コントローラーはPodを読み込み、Podに設定されたアノテーションを読み取ったり、ServiceAccountに対してSubjectAccessReviewを実行したりできます。

リクエストに応じて証明書を発行するには、署名コントローラーは次の処理を行います。

* `status.conditions`に`Issued`条件を追加する。
* 発行した証明書を`status.certificateChain`に格納する。
* 証明書の`NotBefore`と`NotAfter`フィールドを`status.notBefore`および`status.notAfter`フィールドに格納する。これらのフィールドはデバッグを容易にするため、Kubernetes APIに非正規化して格納されます。
* 証明書の更新を開始する時刻として`status.beginRefreshAt`を提示する。

リクエストを拒否するには、署名コントローラーが`status.conditions[]`に「Denied」条件を追加します。

リクエストを失敗としてマークするには、署名コントローラーが`status.conditions[]`に「Failed」条件を追加します。

これらの条件はすべて相互排他的であり、statusは"True"でなければなりません。PodCertificateRequestでは、他の条件タイプは許可されません。また、これらの条件のいずれかが設定されると、`status`フィールドは不変になります。

すべての条件と同様に、`status.conditions[].reason`フィールドには条件を説明するTitleCaseの機械可読コードを格納します。`status.conditions[].message`フィールドには、人間が読むための自由形式の説明を格納します。

終了状態のPodCertificateRequestがクラスター内に蓄積しないように、`kube-controller-manager`のコントローラーが15分より古いPodCertificateRequestをすべて削除します。すべての証明書発行フローは、この15分の制限時間内に完了することが想定されています。

## Cluster trust bundle {#cluster-trust-bundles}

{{< feature-state feature_gate_name="ClusterTrustBundle" >}}

ClusterTrustBundleは、クラスター内のワークロードにX.509トラストアンカー（ルート証明書）を配布するためのクラスター・スコープのオブジェクトです。CertificateSigningRequestの[署名者](#signers)の概念とうまく連携できるよう設計されています。

ClusterTrustBundleは、[署名者にリンクされた](#ctb-signer-linked)モードと[署名者にリンクされていない](#ctb-signer-unlinked)モードの2通りで使用できます。

### 共通プロパティと検証 {#ctb-common}

すべてのClusterTrustBundleオブジェクトには、`trustBundle`フィールドの内容に対する厳格な検証があります。このフィールドには、DERシリアライズされた1つ以上のX.509証明書が含まれていなければならず、それぞれがPEMの`CERTIFICATE`ブロックでラップされている必要があります。証明書は有効なX.509証明書として解析できなければなりません。

ブロック間データやブロック内ヘッダーなど、特殊なPEM機能は、オブジェクトの検証時に拒否されるか、オブジェクトの利用者によって無視されます。また、利用者はバンドル内の証明書を、任意でありながら一貫した独自の順序に並べ替えることができます。

ClusterTrustBundleオブジェクトは、クラスター内で誰でも読み取れるものとみなしてください。[RBAC](/docs/reference/access-authn-authz/rbac/)認可を使用している場合、すべてのServiceAccountには、すべてのClusterTrustBundleオブジェクトに対して**get**、**list**、**watch**を許可するデフォルトの権限が付与されます。独自の認可機構を使用し、クラスターでClusterTrustBundlesを有効にしている場合は、意図したとおりに機能するよう、これらのオブジェクトをクラスター内で公開する同等のルールを設定してください。

クラスターでデフォルトではクラスタートラストバンドルをlistする権限がない場合、アクセスできるサービスアカウントになりすまして、利用可能なClusterTrustBundleを確認できます。

```bash
kubectl get clustertrustbundles --as='system:serviceaccount:mynamespace:default'
```

### 署名者にリンクされたClusterTrustBundle {#ctb-signer-linked}

署名者にリンクされたClusterTrustBundleは、次のように_署名者名_と関連付けられます。

```yaml
apiVersion: certificates.k8s.io/v1
kind: ClusterTrustBundle
metadata:
  name: example.com:mysigner:foo
spec:
  signerName: example.com/mysigner
  trustBundle: "<... PEM data ...>"
```

これらのClusterTrustBundleは、クラスター内の署名者固有コントローラーによって管理されることを想定しているため、いくつかのセキュリティ機能があります。

* 署名者にリンクされたClusterTrustBundleを作成または更新するには、署名者に対する**attest**権限（カスタム認可Verb `attest`、APIグループ`certificates.k8s.io`、リソースパス`signers`）が必要です。特定のリソース名`<signerNameDomain>/<signerNamePath>`に対する認可、または`<signerNameDomain>/*`のようなパターンに一致する認可を設定できます。
* 署名者にリンクされたClusterTrustBundleの名前は、`spec.signerName`フィールドから導出した接頭辞で始まらなければなりません。スラッシュ（`/`）はコロン（`:`）に置き換え、末尾にコロンを付けます。その後に任意の名前を続けます。たとえば、署名者`example.com/mysigner`は、ClusterTrustBundle `example.com:mysigner:<arbitrary-name>`にリンクできます。

署名者にリンクされたClusterTrustBundleは通常、署名者名に対する[field selector](/docs/concepts/overview/working-with-objects/field-selectors/)と、別の[label selector](/docs/concepts/overview/working-with-objects/labels/#label-selectors)を組み合わせてワークロードから参照します。

### 署名者にリンクされていないClusterTrustBundle {#ctb-signer-unlinked}

署名者にリンクされていないClusterTrustBundleでは、次の例のように`spec.signerName`フィールドが空です。

```yaml
apiVersion: certificates.k8s.io/v1
kind: ClusterTrustBundle
metadata:
  name: foo
spec:
  # no signerName specified, so the field is blank
  trustBundle: "<... PEM data ...>"
```

これらは主にクラスター構成のユースケースを想定しています。署名者にリンクされていない各ClusterTrustBundleは、署名者にリンクされたClusterTrustBundleで一般的なグループ化が行われるのとは異なり、独立したオブジェクトです。

署名者にリンクされていないClusterTrustBundleには、`attest` Verbの要件はありません。代わりに、ロールベースアクセス制御など、通常の仕組みを使用して直接アクセスを制御します。

署名者にリンクされたClusterTrustBundleと区別するため、署名者にリンクされていないClusterTrustBundleの名前にはコロン（`:`）を含めてはなりません。

### PodからClusterTrustBundleにアクセスする {#ctb-projection}

{{< feature-state feature_gate_name="ClusterTrustBundleProjection" >}}

ClusterTrustBundleの内容は、ConfigMapやSecretと同じようにコンテナのファイルシステムへ注入できます。詳しくは、[clusterTrustBundle projected volume source](/docs/concepts/storage/projected-volumes#clustertrustbundle)を参照してください。

## {{% heading "whatsnext" %}}

* [クラスター内のTLS証明書を管理する](/docs/tasks/tls/managing-tls-in-a-cluster/)を読む
* [CertificateSigningRequestを使用してKubernetes APIクライアントの証明書を発行する](/docs/tasks/tls/certificate-issue-client-csr/)を読む
* kube-controller-managerに組み込まれた[署名者](https://github.com/kubernetes/kubernetes/blob/32ec6c212ec9415f604ffc1f4c1f29b782968ff1/pkg/controller/certificates/signer/cfssl_signer.go)のソースコードを見る
* kube-controller-managerに組み込まれた[承認者](https://github.com/kubernetes/kubernetes/blob/32ec6c212ec9415f604ffc1f4c1f29b782968ff1/pkg/controller/certificates/approver/sarapprove.go)のソースコードを見る
* X.509自体の詳細については、[RFC 5280](https://tools.ietf.org/html/rfc5280#section-3.1)のセクション3.1を参照する
* PKCS#10証明書署名リクエストの構文については、[RFC 2986](https://tools.ietf.org/html/rfc2986)を参照する
* ClusterTrustBundle APIについて読む:
  * {{< page-api-reference kind="ClusterTrustBundle" >}}
