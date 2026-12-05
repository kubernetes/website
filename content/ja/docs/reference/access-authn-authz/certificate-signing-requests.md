---
title: 証明書と証明書署名リクエスト
content_type: concept
weight: 60
---


<!-- overview -->

Kubernetes 証明書とトラスト バンドル API により、
[X.509](https://www.itu.int/rec/T-REC-X.509) を提供することによる資格情報のプロビジョニング
Kubernetes API のクライアントがリクエストおよび取得するためのプログラム インターフェイス
認証局 (CA) からの X.509 {{< glossary_tooltip term_id="certificate" text="certificates" >}}。
[トラストバンドル](#cluster-trust-bundles)の配布もサポートされています。
<!-- body -->

## 証明書署名リクエスト
{{< feature-state for_k8s_version="v1.19" state="stable" >}}

[CertificateSigningRequest](/docs/reference/kubernetes-api/authentication-resources/certificate-signing-request-v1/)
(CSR) リソースは、証明書の署名を要求するために使用されます。
指定された署名者によって、その後リクエストは承認または拒否される可能性があります。
ついにサインされます。

### リクエスト署名プロセス
CertificateSigningRequest リソース タイプを使用すると、クライアントは X.509 証明書を要求できます。
署名リクエストに基づいて発行されます。
CertificateSigningRequest オブジェクトには、PEM エンコードされた PKCS#10 署名リクエストが含まれています。
`spec.request` フィールド。 CertificateSigningRequest は署名者 (
`spec.signerName` フィールドを使用して、リクエストが行われる受信者）を指定します。
API バージョン `certificates.k8s.io/v1` 以降では、`spec.signerName` が必須キーであることに注意してください。
Kubernetes v1.22 以降では、クライアントはオプションで `spec.expirationSeconds` を設定できます。
フィールドを使用して、発行された証明書の特定の有効期間を要求します。有効な最小値
このフィールドの値は `600`、つまり 10 分です。
CertificateSigningRequest を作成したら、署名する前に承認する必要があります。
選択した署名者に応じて、CertificateSigningRequest が自動的に承認される場合があります
{{< glossary_tooltip text="controller" term_id="controller" >}} による。
それ以外の場合は、CertificateSigningRequest を REST API (または client-go) 経由で手動で承認する必要があります。
または、`kubectl certificate approve` を実行します。同様に、CertificateSigningRequest も拒否される場合があります。
これにより、構成された署名者にリクエストに署名してはならないことが通知されます。
承認された証明書の場合、次のステップは署名です。関連する署名コントローラー
まず署名条件が満たされていることを検証してから、証明書を作成します。
次に、署名コントローラーは CertificateSigningRequest を更新し、新しい証明書を
既存の CertificateSigningRequest オブジェクトの `status.certificate` フィールド。の
`status.certificate` フィールドが空であるか、PEM 形式でエンコードされた X.509 証明書が含まれています。
署名者がこれを行うまで、CertificateSigningRequest `status.certificate` フィールドは空です。
`status.certificate` フィールドに値が入力されると、リクエストは完了し、クライアントは次の操作を行うことができます。
CertificateSigningRequest リソースから署名付き証明書 PEM データを取得します。
承認条件が満たされない場合、署名者は代わりに証明書の署名を拒否できます。
クラスター内に残る古い CertificateSigningRequest リソースの数を減らすために、ガベージ コレクション
コントローラーは定期的に実行されます。ガベージ コレクションにより、変更されていない CertificateSigningRequest が削除されます
一定期間の状態:
* 承認されたリクエスト: 1 時間後に自動的に削除されます
* 拒否されたリクエスト: 1 時間後に自動的に削除されます
* 失敗したリクエスト: 1 時間後に自動的に削除されます
* 保留中のリクエスト: 24 時間後に自動的に削除されます
* すべてのリクエスト: 発行された証明書の有効期限が切れると自動的に削除されます
### 証明書署名承認 {#authorization}
CertificateSigningRequest の作成と CertificateSigningRequest の取得を許可するには:
* 動詞: `create`、`get`、`list`、`watch`、グループ: `certificates.k8s.io`、リソース: `certificatesigningrequests`
例えば：
{{% code_sample file="access/certificate-signing-request/clusterrole-create.yaml" %}}
CertificateSigningRequest の承認を許可するには:
* 動詞: `get`、`list`、`watch`、グループ: `certificates.k8s.io`、リソース: `certificatesigningrequests`
* 動詞: `update`、グループ: `certificates.k8s.io`、リソース: `certificatesigningrequests/approval`
* 動詞: `approve`、グループ: `certificates.k8s.io`、リソース: `signers`、リソース名: `<signerNameDomain>/<signerNamePath>` または `<signerNameDomain>/*`
例えば：
{{% code_sample file="access/certificate-signing-request/clusterrole-approve.yaml" %}}
CertificateSigningRequest への署名を許可するには:
* 動詞: `get`、`list`、`watch`、グループ: `certificates.k8s.io`、リソース: `certificatesigningrequests`
* 動詞: `update`、グループ: `certificates.k8s.io`、リソース: `certificatesigningrequests/status`
* 動詞: `sign`、グループ: `certificates.k8s.io`、リソース: `signers`、リソース名: `<signerNameDomain>/<signerNamePath>` または `<signerNameDomain>/*`
{{% code_sample file="access/certificate-signing-request/clusterrole-sign.yaml" %}}

## 署名者
署名者は、署名する可能性のある、または署名するエンティティを抽象的に表します。
署名されたセキュリティ証明書。
特定のクラスターの外部で利用できる署名者は、情報を提供する必要があります。
署名者の仕組みについて消費者が CertificateSigningRequest の意味を理解できるようにする
および (有効な場合) [ClusterTrustBundles](#cluster-trust-bundles)。
これには以下が含まれます:
1. **信頼の配布**: トラスト アンカー (CA 証明書または証明書バンドル) がどのように配布されるか。
1. **許可されたサブジェクト**: 禁止されたサブジェクトが要求された場合の制限および動作。
1. **許可された x509 拡張機能**: IP subjectAltNames、DNS subjectAltNames、
   電子メールの subjectAltNames、URI subjectAltNames など、および許可されていない拡張子が要求された場合の動作。
1. **許可されたキーの使用法/拡張キーの使用法**: および動作に対する制限
   署名者が決定した使用法と異なる使用法が CSR に指定されている場合。
1. **有効期限/証明書の有効期間**: 署名者によって修正されるか、管理者によって構成可能か、CSR `spec.expirationSeconds` フィールドによって決定されるかなど
   署名者が決定した有効期限が CSR `spec.expirationSeconds` フィールドと異なる場合の動作。
1. **CA ビットの許可/不許可**: 署名者が許可していない場合に CSR に CA 証明書の要求が含まれている場合の動作。
通常、CertificateSigningRequest の `status.certificate` フィールドには、
CSR が承認され、証明書が発行されると、単一の PEM エンコードされた X.509 証明書が発行されます。
一部の署名者は、複数の証明書を `status.certificate` フィールドに保存します。で
その場合、署名者向けの文書でその意味を明記する必要があります。
追加の証明書。たとえば、これは証明書に加えて
TLS ハンドシェイク中に提示される中間ファイル。
_トラストアンカー_ (ルート証明書) を利用可能にしたい場合は、これを行う必要があります。
CertificateSigningRequest およびその `status.certificate` フィールドとは別に。たとえば、
ClusterTrustBundle を使用することもできます。
PKCS#10 署名要求フォーマットには、
証明書の有効期限または有効期間。したがって、有効期限または有効期間を設定する必要があります
CSR オブジェクトの `spec.expirationSeconds` フィールドを通じて。組み込みの署名者
`ClusterSigningDuration` 構成オプションを使用します。デフォルトは 1 年です。
(kube-controller-manager の `--cluster-signing-duration` コマンドライン フラグ)
`spec.expirationSeconds` が指定されていない場合のデフォルトとして。 `spec.expirationSeconds`の場合
が指定されている場合、`spec.expirationSeconds` と `ClusterSigningDuration` の最小値は
使用されています。
{{< note >}}
`spec.expirationSeconds` フィールドは Kubernetes v1.22 で追加されました。 Kubernetes の以前のバージョンでは、このフィールドは考慮されません。
v1.22 より前の Kubernetes API サーバーは、オブジェクトの作成時にこのフィールドをサイレントに削除します。
{{< /note >}}
### Kubernetes 署名者
Kubernetes は、それぞれがよく知られている `signerName` を持つ組み込み署名者を提供します。
1. `kubernetes.io/kube-apiserver-client`: API サーバーによってクライアント証明書として受け入れられる証明書に署名します。
   {{< glossary_tooltip term_id="kube-controller-manager" >}} によって自動承認されることはありません。
   1. 信頼配布: 署名された証明書は、API サーバーによってクライアント証明書として受け入れられる必要があります。 CA バンドルは他の手段では配布されません。
   1. 許可された件名 - 件名に制限はありませんが、承認者と署名者は承認または署名しないことを選択できます。
      クラスター管理者レベルのユーザーやグループなどの特定の主題は、ディストリビューションとインストールの間で異なります。
      ただし、承認と署名の前に追加の精査が必要です。
      `CertificateSubjectRestriction` アドミッション プラグインは、`system:masters` を制限するためにデフォルトで有効になっています。
      ただし、多くの場合、これはクラスター内の唯一のクラスター管理サブジェクトではありません。
   1. 許可された x509 拡張子 - subjectAltName およびキー使用法の拡張子を尊重し、他の拡張子を破棄します。
   1. 許可されたキーの使用 - `["client auth"]` を含める必要があります。 `["digital signature", "key encipherment", "client auth"]` を超えるキーの使用法を含めてはなりません。
   1. 有効期限/証明書の有効期間 - この署名者の kube-controller-manager 実装では、最小値に設定されます。
      `--cluster-signing-duration` オプション、または指定されている場合は CSR オブジェクトの `spec.expirationSeconds` フィールド。
   1. CA ビットの許可/不許可 - 許可されません。
1. `kubernetes.io/kube-apiserver-client-kubelet`: によってクライアント証明書として受け入れられるクライアント証明書に署名します。
   APIサーバー。
   {{< glossary_tooltip term_id="kube-controller-manager" >}} によって自動承認される場合があります。
   1. 信頼配布: 署名された証明書は、API サーバーによってクライアント証明書として受け入れられる必要があります。 CA バンドル
      他の手段では配布されません。
   1. 許可される対象 - 組織は正確に `["system:nodes"]`、一般名は「`system:node:${NODE_NAME}`」です。
   1. 許可された x509 拡張子 - キー使用拡張子を尊重し、subjectAltName 拡張子を禁止し、他の拡張子を削除します。
   1. 許可されたキーの使用法 - `["key encipherment", "digital signature", "client auth"]` または `["digital signature", "client auth"]`。
   1. 有効期限/証明書の有効期間 - この署名者の kube-controller-manager 実装では、最小値に設定されます。
      `--cluster-signing-duration` オプション、または指定されている場合は CSR オブジェクトの `spec.expirationSeconds` フィールド。
   1. CA ビットの許可/不許可 - 許可されません。
1. `kubernetes.io/kubelet-serving`: 有効な kubelet サービス証明書として受け入れられるサービス証明書に署名します。
   API サーバーによって保証されますが、その他の保証はありません。
   {{< glossary_tooltip term_id="kube-controller-manager" >}} によって自動承認されることはありません。
   1. 信頼配布: 署名された証明書は、kubelet への接続を終了するために有効なものとして API サーバーによって受け入れられる必要があります。
      CA バンドルは他の手段では配布されません。
   1. 許可される対象 - 組織は正確に `["system:nodes"]`、一般名は「`system:node:${NODE_NAME}`」です。
   1. 許可された x509 拡張子 - キーの使用法と DNSName/IPAddress subjectAltName 拡張子を尊重し、EmailAddress と
      URI subjectAltName 拡張子は、他の拡張子を削除します。少なくとも 1 つの DNS または IP subjectAltName が存在する必要があります。
   1. 許可されたキーの使用法 - `["key encipherment", "digital signature", "server auth"]` または `["digital signature", "server auth"]`。
   1. 有効期限/証明書の有効期間 - この署名者の kube-controller-manager 実装では、最小値に設定されます。
      `--cluster-signing-duration` オプション、または指定されている場合は CSR オブジェクトの `spec.expirationSeconds` フィールド。
   1. CA ビットの許可/不許可 - 許可されません。
1. `kubernetes.io/legacy-unknown`: 信頼性の保証はまったくありません。 Kubernetes の一部のサードパーティ ディストリビューション
   は、それによって署名されたクライアント証明書を尊重する場合があります。安定した CertificateSigningRequest API (バージョン `certificates.k8s.io/v1` 以降)
   `signerName` を `kubernetes.io/legacy-unknown` として設定することはできません。
   {{< glossary_tooltip term_id="kube-controller-manager" >}} によって自動承認されることはありません。
   1. 信託分配：なし。 Kubernetes クラスターには、この署名者に対する標準の信頼または配布はありません。
   1. 許可される科目 - 任意
   1. 許可された x509 拡張子 - subjectAltName およびキー使用法の拡張子を尊重し、他の拡張子を破棄します。
   1. 許可されたキーの使用法 - 任意
   1. 有効期限/証明書の有効期間 - この署名者の kube-controller-manager 実装では、最小値に設定されます。
      `--cluster-signing-duration` オプションの、または指定されている場合は CSR オブジェクトの `spec.expirationSeconds` フィールド。
   1. CA ビットの許可/不許可 - 許可されません。
1. `kubernetes.io/kube-apiserver-serving`: kube-apiserver の提供を検証するために使用できる証明書に署名します。
   証明書。署名と承認は kube-controller-manager の外部で処理されます。
    - {{< feature-state feature_gate_name="ClusterTrustBundle" >}}
    1.信頼配布: 署名付き証明書は、TLS の kube-apiserver によって使用されます。
       サーバー認証。 CA バンドルは ClusterTrustBundle オブジェクトを使用して配布されます
       `kubernetes.io/kube-apiserver-serving` 署名者名で識別できます。
    1. 許可されたサブジェクト - 「サブジェクト」自体は、RFC2818 により TLS サーバー認証では非推奨になりました。ただし、
       DNS/IP {{< glossary_tooltip text="SANs" term_id="san" >}} では同じルールに従う必要があります。
       以下の「許可される x509 拡張子」セクションから。
    1. 許可された x509 拡張子 - subjectAltName およびキー使用法の拡張子を尊重します。で
       少なくとも 1 つの DNS または IP subjectAltName が存在する必要があります。証明書の SAN DNS/IP
       kube-apiserver のホスト名/IP を解決/ポイントする必要があります。
    1. 許可されたキーの使用法 - ["キー暗号化"、"デジタル署名"、"サーバー認証"] または ["デジタル署名"、"サーバー認証"]。
    1. 有効期限/証明書の有効期間 - 推奨される最大有効期間は 30 日です。
    1. CA ビットの許可/不許可 - Kubernetes プロジェクトでは推奨されていません。
{{< note >}}
`spec.expirationSeconds` フィールドは Kubernetes v1.22 で追加されました。 Kubernetes の以前のバージョンでは、このフィールドは考慮されません。
v1.22 より前の Kubernetes API サーバーは、オブジェクトの作成時にこのフィールドをサイレントに削除します。
{{< /note >}}
kube-controller-manager は、組み込みの各コントローラーに対して [コントロール プレーン署名](#signer-control-plane) を実装します。
`kubernetes.io/kube-apiserver-serving` を除く署名者。これらすべての障害は、kube-controller-manager ログでのみ報告されます。
`kubernetes.io/kube-apiserver-serving` 署名者の信頼ドメインでの証明書の署名は完全に制御されます。
クラスター管理者。
上記のケース以外の信頼は厳密に禁止されています。
偶然のこと。たとえば、一部のディストリビューションでは、`kubernetes.io/legacy-unknown` をクライアント証明書として受け入れる場合があります。
kube-apiserver ですが、これは標準ではありません。
これらの使用法は、ServiceAccount トークンのシークレット `.data[ca.crt]` とはまったく関係ありません。その CA バンドルは
デフォルトのサービス (`kubernetes.default.svc`) を使用して API サーバーへの接続を検証することが保証されています。
### カスタム署名者
独自のカスタム署名者を導入することもできます。署名者には同様のプレフィックスが付いた名前が必要ですが、
独自のドメイン名。たとえば、ドメイン `open-fictional.example` を使用するオープン ソース プロジェクトを表す場合、
その場合は、署名者名として `issuer.open-fictional.example/service-mesh` を使用できます。
カスタム署名者は、Kubernetes API を使用して証明書を発行します。 [API ベースの署名者](#signer-api) を参照してください。
## 署名
### コントロール プレーンの署名者 {#signer-control-plane}
Kubernetes コントロール プレーンは、それぞれの機能を実装します。
[Kubernetes 署名者](/docs/reference/access-authn-authz/certificate-signing-requests/#kubernetes-signers)、
kube-controller-manager の一部として。
CertificateSigningRequest を作成し、それを承認してもらう実際の例については、
Kubernetes コントロール プレーンによって署名されています。を参照してください。
[CertificateSigningRequest を使用して Kubernetes API クライアントの証明書を発行する](/docs/tasks/tls/certificate-issue-client-csr/)。
{{< note >}}
Kubernetes v1.18 より前では、kube-controller-manager は次の CSR に署名します。
承認済みとしてマークされました。
{{< /note >}}
## 承認または拒否 {#approval-rejection}
[署名者](#signers) が CertificateSigningRequest に基づいて証明書を発行する前に、
署名者は通常、その CSR の発行が「承認」されたことを確認します。
### コントロール プレーンの自動承認 {#approval-rejection-control-plane}
kube-controller-manager には、証明書の組み込み承認者が付属しています。
さまざまな権限を委任する `kubernetes.io/kube-apiserver-client-kubelet` の署名者名
認可に対するノード認証情報の CSR に対する権限。
kube-controller-manager は SubjectAccessReview リソースを API サーバーに POST します。
証明書承認の権限を確認するため。
### `kubectl` {#approval-rejection-kubectl} を使用した承認または拒否
`kubectl certificate approve` および `kubectl certificate deny` コマンドを使用して CertificateSigningRequest を手動で承認 (または拒否) できます。
kubectl を使用して CSR を承認するには:
```shell
kubectl certificate approve <certificate-signing-request-name>
```

同様に、CSR を拒否するには:
```shell
kubectl certificate deny <certificate-signing-request-name>
```

### Kubernetes API {#approval-rejection-api-client} を使用した承認または拒否
REST API のユーザーは、`approval` に UPDATE リクエストを送信することで CSR を承認できます。
承認される CSR のサブリソース。たとえば、次のように書くことができます
特定のものを監視する {{< glossary_tooltip term_id="operator-pattern" text="operator" >}}
CSR の種類を確認し、それを承認するために UPDATE を送信します。
承認または拒否リクエストを行う場合は、`Approved` または `Denied` を設定します。
決定した状態に基づくステータス条件:
`Approved` CSR の場合:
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

`Denied` CSR の場合:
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

マシンに優しい理由で `status.conditions.reason` を設定するのが通常です
TitleCase を使用したコード。これは規則ですが、任意に設定できます
あなたが好きです。人間が使用するためのメモを追加したい場合は、
`status.conditions.message` フィールド。
## API ベースの署名者 {#signer-api}
REST API のユーザーは、**update** リクエストを `status` に送信することで CSR に署名できます。
署名する CSR のサブリソース。
このリクエストの一部として、`status.certificate` フィールドを設定して、
署名された証明書。このフィールドには、1 つ以上の PEM エンコードされた証明書が含まれます。
すべての PEM ブロックには「CERTIFICATE」ラベルがあり、ヘッダーが含まれていない必要があります。
エンコードされたデータは BER エンコードされた ASN.1 証明書構造である必要があります。
[RFC5280 のセクション 4](https://tools.ietf.org/html/rfc5280#section-4.1) に記載されているとおり。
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

非 PEM コンテンツは、CERTIFICATE PEM ブロックの前後に表示される可能性があり、検証されていません。
[RFC7468 のセクション 5.2](https://www.rfc-editor.org/rfc/rfc7468#section-5.2) で説明されている説明テキストを許可するため。
JSON または YAML でエンコードされる場合、このフィールドは Base-64 でエンコードされます。
CertificateSigningRequest が承認されて署名されると、署名された 
`status.certificate` フィールドに証明書を入力します。を含む CertificateSigningRequest 
上記の証明書の例は次のようになります。
```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
...
status:
  certificate: "LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JS..."
```

## PodCertificateRequests {#pod-certificate-requests}
{{< feature-state feature_gate_name="PodCertificateRequest" >}}

PodCertificateRequests は、証明書をプロビジョニングするために調整された API オブジェクトです。
クラスター内でポッドとして実行されるワークロード。  通常、ユーザーはそうではありません
PodCertificateRequests と直接対話しますが、[podCertificate] を使用します。
投影されたボリューム ソース](
/docs/concepts/storage/projected-volumes#podcertificate)、これは `kubelet`
安全なキーのプロビジョニングと証明書の自動更新を処理する機能。
ポッド内のアプリケーションは、証明書の読み取り方法のみを知る必要があります。
ファイルシステムから。
PodCertificateRequests は CertificateSigningRequests に似ていますが、
より狭いユースケースによって可能になる、よりシンプルなフォーマット。
PodCertificateRequest には次の仕様フィールドがあります。
* `signerName`: このリクエストの宛先となる署名者。
* `podName` および `podUID`: Kubelet が証明書を要求しているポッド。
* `serviceAccountName` および `serviceAccountUID`: ポッドに対応する ServiceAccount。
* `nodeName` および `nodeUID`: ポッドに対応するノード。
* `maxExpirationSeconds`: ワークロード作成者が有効にする最大存続期間
  この証明書を受け入れます。  指定しない場合、デフォルトは 24 時間です。
* `stubPKCS10Request`: 最小限
  [PKCS#10](https://www.rfc-editor.org/rfc/rfc2986) CSR。署名者は抽出する必要があります
  この CSR からの公開キー。通常、他のアクションを実行する必要はありません
  署名者側からこのフィールドを使用すると、CSR 署名が API によってチェックされます。
  サーバー。 Kubelet からのリクエストには公開鍵情報のみが含まれます
  CSRの中で。
* `unverifiedUserAnnotations`: ユーザーが追加のパスを渡すことができるマップ
  署名者実装への情報。からそのままコピーしたものです
  [podCertificate 投影ボリュームの `userAnnotations`] フィールド
  ソース](/docs/concepts/storage/projected-volumes#podcertificate)。エントリは次のとおりです。
  オブジェクトのメタデータ注釈と同じ検証の対象になります。
  さらに、すべてのキーにはドメイン接頭辞を付ける必要があります。制限はありません
  ただし、フィールド全体の全体的なサイズ制限は除きます。以外
  これらの基本的な検証に加えて、API サーバーは追加の検証を実行しません。
  検証。署名者の実装は、使用する際に細心の注意を払う必要があります。
  このデータ。署名者は、事前にこのデータを本質的に信頼してはなりません。
  適切な検証手順を実行します。署名者は次のことを文書化する必要があります。
  サポートされるキーと値。署名者はキーを含むリクエストを拒否する必要があります
  彼らは認識していません。
ノードは、PodCertificateRequest を作成するためのアクセス許可を自動的に受け取り、
それらに関連する PodCertificateRequests を読み取ります (
`spec.nodeName` フィールド)。  `NodeRestriction` アドミッション プラグイン (有効な場合)
ノードが、に対応する PodCertificateRequest のみを作成できるようにします。
現在ノード上で実行されている実際のポッド。
作成後、PodCertificateRequest の `spec` は不変になります。
CSR とは異なり、PodCertificateRequest には
承認フェーズ。  PodCertificateRequest が作成されると、署名者の
コントローラーはリクエストを発行するか拒否するかを直接決定します。  また、
永続的なエラーが発生した場合に、リクエストを失敗としてマークするオプション
リクエストを発行しようとしています。
これらのアクションのいずれかを実行するには、署名コントローラーに
PodCertificateRequest タイプと
署名者の名前:
* 動詞: **update**、グループ: `certificates.k8s.io`、リソース:
  `podcertificaterequests/status`
* 動詞: **sign**、グループ: `certificates.k8s.io`、リソース: `signers`、
  リソース名: `<signerNameDomain>/<signerNamePath>` または `<signerNameDomain>/*`
署名管理者は、本来の情報以外の情報を自由に考慮できます。
リクエストに含まれていますが、リクエスト内の情報に依存する可能性があります。
正確であること。  たとえば、署名コントローラーはポッドをロードして次の情報を読み取る可能性があります。
注釈を設定するか、ServiceAccount で SubjectAccessReview を実行します。
要求に応じて証明書を発行するには、署名コントローラーは次の操作を行います。
* `status.conditions` に `Issued` 条件を追加します。
※発行された証明書を`status.certificateChain`に入れます
* 証明書の `NotBefore` フィールドと `NotAfter` フィールドを
  `status.notBefore` および `status.notAfter` フィールド — これらのフィールドは
  デバッグを容易にするために、Kubernetes API に非正規化されています。
* を使用して証明書の更新を開始する時間を提案します。
  `status.beginRefreshAt`。
リクエストを拒否するには、署名コントローラーは「拒否」条件をリクエストに追加します。
`status.conditions[]`。
リクエストを失敗としてマークするには、署名コントローラーは「失敗」条件をリクエストに追加します。
`status.conditions[]`。
これらの条件はすべて相互に排他的であり、ステータスが「True」である必要があります。  いいえ
他の条件タイプは PodCertificateRequests で許可されます。  さらに、
これらの条件のいずれかが設定されると、`status` フィールドは不変になります。
すべての条件と同様、`status.conditions[].reason` フィールドには以下が含まれます。
TitleCase 内の条件を説明する機械可読コード。  の
`status.conditions[].message` フィールドは、自由形式の説明を目的としています。
人間の消費。
端末の PodCertificateRequest がクラスター内に蓄積されないようにするには、
`kube-controller-manager` コントローラーは古いすべての PodCertificateRequests を削除します
15分以上。  すべての証明書発行フローは 以内に完了することが期待されます。
この15分の制限。
## クラスター信頼バンドル {#cluster-trust-bundles}
{{< feature-state feature_gate_name="ClusterTrustBundle" >}}

ClusterTrustBundles は、X.509 信頼を配布するためのクラスタースコープのオブジェクトです。
クラスター内のワークロードにアンカー (ルート証明書) を追加します。それらは設計されています
CertificateSigningRequests の [署名者](#signers) の概念とうまく連携します。
ClusterTrustBundles は 2 つのモードで使用できます。
[署名者リンク](#ctb-signer-linked) および [署名者リンクなし](#ctb-signer-unlinked)。
### 共通プロパティと検証 {#ctb-common}
すべての ClusterTrustBundle オブジェクトには、その内容に対する強力な検証があります。
`trustBundle` フィールド。このフィールドには 1 つ以上の X.509 証明書が含まれている必要があります。
DER シリアル化されており、それぞれが PEM `CERTIFICATE` ブロックでラップされています。証明書
有効な X.509 証明書として解析する必要があります。
ブロック間データやブロック内ヘッダーなどの難解な PEM 機能は、次のいずれかです。
オブジェクトの検証中に拒否されるか、オブジェクトのコンシューマによって無視される可能性があります。
さらに、消費者は証明書を並べ替えることができます。
独自の任意だが安定した順序を持つバンドル。
ClusterTrustBundle オブジェクトは、
クラスター。クラスターが [RBAC](/docs/reference/access-authn-authz/rbac/) を使用している場合
すべての ServiceAccount には、次のことを許可するデフォルトの権限があります。
すべての ClusterTrustBundle オブジェクトを **get**、**list**、**watch** します。
独自の認証メカニズムを使用し、有効にしている場合
クラスター内の ClusterTrustBundles を使用するには、同等のルールを設定する必要があります。
これらのオブジェクトをクラスター内で公開すると、意図したとおりに動作します。
クラスター信頼バンドルをデフォルトでリストする権限がない場合は、
クラスターでは、アクセス権のあるサービス アカウントになりすまして、次のことを行うことができます。
利用可能な ClusterTrustBundle を参照してください。
```bash
kubectl get clustertrustbundles --as='system:serviceaccount:mynamespace:default'
```

### 署名者にリンクされた ClusterTrustBundles {#ctb-signer-linked}
署名者にリンクされた ClusterTrustBundle は、次のように _署名者名_ に関連付けられます。
```yaml
apiVersion: certificates.k8s.io/v1
kind: ClusterTrustBundle
metadata:
  name: example.com:mysigner:foo
spec:
  signerName: example.com/mysigner
  trustBundle: "<... PEM data ...>"
```

これらの ClusterTrustBundle は、署名者固有のコントローラーによって保守されることを目的としています。
コントローラはクラスタ内にあるため、いくつかのセキュリティ機能があります。
* 署名者にリンクされた ClusterTrustBundle を作成または更新するには、許可されている必要があります
  署名者に対する **attest** 権限 (カスタム認可動詞 `attest`、
  API グループ `certificates.k8s.io`;リソース パス `signers`)。設定できます
  特定のリソース名の認可
  `<signerNameDomain>/<signerNamePath>` または次のようなパターンに一致します
  `<signerNameDomain>/*`。
* 署名者にリンクされた ClusterTrustBundles は、**spec.signerName から派生したプレフィックス**を付けて名前を付ける必要があります
  `spec.signerName` フィールド。スラッシュ (`/`) はコロン (`:`) に置き換えられます。
  最後にコロンが追加されます。この後に任意の名前が続きます。のために
  たとえば、署名者 `example.com/mysigner` は、
  ClusterTrustBundle `example.com:mysigner:<arbitrary-name>`。
署名者にリンクされた ClusterTrustBundle は通常、ワークロードで使用されます。
の組み合わせによって
署名者名の [フィールド セレクター](/docs/concepts/overview/working-with-objects/field-selector/)、および別の
[ラベル セレクター](/docs/concepts/overview/working-with-objects/labels/#label-selector)。
### 署名者がリンクされていない ClusterTrustBundles {#ctb-signer-unlinked}
署名者がリンクされていない ClusterTrustBundles には、次のように空の `spec.signerName` フィールドがあります。
```yaml
apiVersion: certificates.k8s.io/v1
kind: ClusterTrustBundle
metadata:
  name: foo
spec:
  # no signerName specified, so the field is blank
  trustBundle: "<... PEM data ...>"
```

これらは主にクラスター構成の使用例を目的としています。
署名者からリンクされていない各 ClusterTrustBundle は、独立したオブジェクトです。
署名者にリンクされた ClusterTrustBundles の慣習的なグループ化動作。
署名者がリンクされていない ClusterTrustBundle には、`attest` 動詞要件はありません。
代わりに、通常のメカニズムを使用してそれらへのアクセスを直接制御します。
ロールベースのアクセス制御など。
署名者にリンクされた ClusterTrustBundles と区別するために、次の名前が付けられます。
署名者がリンクされていない ClusterTrustBundles には **コロン (`:`) を含めてはなりません**。
### ポッドから ClusterTrustBundles にアクセスする {#ctb-projection}
{{< feature-state feature_gate_name="ClusterTrustBundleProjection" >}}
ClusterTrustBundles のコンテンツは、ConfigMap や Secret と同様に、コンテナ ファイル システムに注入できます。
詳細については、[clusterTrustBundle プロジェクト ボリューム ソース](/docs/concepts/storage/projected-volumes#clustertrustbundle) を参照してください。
## {{% heading "whatsnext" %}}
* [クラスター内の TLS 証明書の管理](/docs/tasks/tls/managing-tls-in-a-cluster/) を読む
* [CertificateSigningRequest を使用して Kubernetes API クライアントの証明書を発行する](/docs/tasks/tls/certificate-issue-client-csr/) を読む
* 組み込みの kube-controller-manager のソース コードを表示します。
  [署名者](https://github.com/kubernetes/kubernetes/blob/32ec6c212ec9415f604ffc1f4c1f29b782968ff1/pkg/controller/certificates/signer/cfssl_signer.go)
* 組み込みの kube-controller-manager のソース コードを表示します。
  [承認者](https://github.com/kubernetes/kubernetes/blob/32ec6c212ec9415f604ffc1f4c1f29b782968ff1/pkg/controller/certificates/approver/sarapprove.go)
* X.509 自体の詳細については、[RFC 5280](https://tools.ietf.org/html/rfc5280#section-3.1) セクション 3.1 を参照してください。
* PKCS#10 証明書署名リクエストの構文については、[RFC 2986](https://tools.ietf.org/html/rfc2986) を参照してください。
* ClusterTrustBundle API についてお読みください。
  * {{< page-api-reference kind="ClusterTrustBundle" >}}