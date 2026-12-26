---
title: クラスターで TLS 証明書を管理する
content_type: task
reviewers:
- mikedanese
- beacham
- liggit
---

<!-- overview -->

Kubernetes は `certificates.k8s.io` API を提供します。これにより、自分が管理する認証局（CA）に署名された TLS 証明書をプロビジョニングできます。これらの CA と証明書は、ワークロードが信頼を確立するために使うことができます。

`certificates.k8s.io` API は、[ACME ドラフト](https://github.com/ietf-wg-acme/acme/)に似たプロトコルを使います。

{{< note >}}
`certificates.k8s.io` API を使って作成された証明書は、[専用の CA](#configuring-your-cluster-to-provide-signing)によって署名されます。この目的のためにクラスターのルート CA を使うようクラスターを設定することも可能ですが、それに依存すべきではありません。これらの証明書がクラスターのルート CA に対して検証できると想定しないでください。
{{< /note >}}




## {{% heading "prerequisites" %}}


{{< include "task-tutorial-prereqs.md" >}}

`cfssl` ツールが必要です。`cfssl` は [https://github.com/cloudflare/cfssl/releases](https://github.com/cloudflare/cfssl/releases) からダウンロードできます。

このページの一部の手順では `jq` ツールを使います。`jq` がない場合は、オペレーティングシステムのソフトウェアソース経由でインストールするか、[https://jqlang.github.io/jq/](https://jqlang.github.io/jq/) から取得できます。

<!-- steps -->

## クラスターで TLS を信頼する

Pod として実行中のアプリケーションから[カスタム CA](#configuring-your-cluster-to-provide-signing)を信頼するには、通常、アプリケーションの追加設定が必要です。TLS クライアントまたはサーバーが信頼する CA 証明書のリストに、その CA 証明書バンドルを追加する必要があります。たとえば、Golang の TLS 設定では、証明書チェーンを解析し、解析した証明書を [`tls.Config`](https://pkg.go.dev/crypto/tls#Config) 構造体の `RootCAs` フィールドに追加することで行います。

{{< note >}}
カスタム CA 証明書がファイルシステムに含まれている場合（ConfigMap `kube-root-ca.crt` の中）でも、その認証局を、内部の Kubernetes エンドポイントを検証する以外の目的に使うべきではありません。内部の Kubernetes エンドポイントの例は、default 名前空間にある `kubernetes` という名前の Service です。

ワークロード用にカスタム認証局を使いたい場合は、その CA を別途生成し、Pod が読み取りアクセスできる [ConfigMap](/ja/docs/tasks/configure-pod-container/configure-pod-configmap) を使ってその CA 証明書を配布すべきです。
{{< /note >}}

## 証明書をリクエストする

次のセクションでは、DNS 経由でアクセスされる Kubernetes サービスのための TLS 証明書を作成する方法を示します。

{{< note >}}
このチュートリアルでは CFSSL（Cloudflare の PKI および TLS ツールキット）を使います。詳しくは、Cloudflare のブログ記事 [Introducing CFSSL - CloudFlare's PKI toolkit](https://blog.cloudflare.com/introducing-cfssl/) を参照してください。
{{< /note >}}

## 証明書署名リクエストを作成する

次のコマンドを実行して、秘密鍵と証明書署名リクエスト（CSR）を生成します:

```shell
cat <<EOF | cfssl genkey - | cfssljson -bare server
{
  "hosts": [
    "my-svc.my-namespace.svc.cluster.local",
    "my-pod.my-namespace.pod.cluster.local",
    "192.0.2.24",
    "10.0.34.2"
  ],
  "CN": "my-pod.my-namespace.pod.cluster.local",
  "key": {
    "algo": "ecdsa",
    "size": 256
  }
}
EOF
```

ここで、`192.0.2.24` はサービスのクラスター IP、`my-svc.my-namespace.svc.cluster.local` はサービスの DNS 名、`10.0.34.2` は Pod の IP、`my-pod.my-namespace.pod.cluster.local` は Pod の DNS 名です。次のような出力が表示されるはずです:

```
2022/02/01 11:45:32 [INFO] generate received request
2022/02/01 11:45:32 [INFO] received CSR
2022/02/01 11:45:32 [INFO] generating key: ecdsa-256
2022/02/01 11:45:32 [INFO] encoded CSR
```

このコマンドは2つのファイルを生成します。PEM エンコードされた [PKCS#10](https://tools.ietf.org/html/rfc2986) 証明書リクエストを含む `server.csr` と、まだ作成されていない証明書に対する PEM エンコードされた鍵を含む `server-key.pem` です。

## Kubernetes API に送る CertificateSigningRequest オブジェクトを作成する

CSR マニフェスト（YAML）を生成し、API サーバーに送ります。次のコマンドを実行することで行えます:

```shell
cat <<EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: my-svc.my-namespace
spec:
  request: $(cat server.csr | base64 | tr -d '\n')
  signerName: example.com/serving
  usages:
  - digital signature
  - key encipherment
  - server auth
EOF
```

手順1で作成した `server.csr` ファイルが base64 エンコードされ、`.spec.request` フィールドに格納されていることに注目してください。また、例示の `example.com/serving` 署名者によって署名される、"digital signature"、"key encipherment"、"server auth" の鍵用途を持つ証明書をリクエストしています。
特定の `signerName` をリクエストしなければなりません。
詳しくは、[サポートされる署名者名](/docs/reference/access-authn-authz/certificate-signing-requests/#signers)のドキュメントを参照してください。

CSR はこれで、API 内に Pending 状態で見えるはずです。次を実行して確認できます:

```shell
kubectl describe csr my-svc.my-namespace
```

```none
Name:                   my-svc.my-namespace
Labels:                 <none>
Annotations:            <none>
CreationTimestamp:      Tue, 01 Feb 2022 11:49:15 -0500
Requesting User:        yourname@example.com
Signer:                 example.com/serving
Status:                 Pending
Subject:
        Common Name:    my-pod.my-namespace.pod.cluster.local
        Serial Number:
Subject Alternative Names:
        DNS Names:      my-pod.my-namespace.pod.cluster.local
                        my-svc.my-namespace.svc.cluster.local
        IP Addresses:   192.0.2.24
                        10.0.34.2
Events: <none>
```

## CertificateSigningRequest を承認する {#get-the-certificate-signing-request-approved}

[証明書署名リクエスト](/docs/reference/access-authn-authz/certificate-signing-requests/)の承認は、自動化された承認プロセスによって行われるか、クラスター管理者がその都度行います。証明書リクエストを承認する権限がある場合は、`kubectl` を使って手動で行えます。たとえば:

```shell
kubectl certificate approve my-svc.my-namespace
```

```none
certificatesigningrequest.certificates.k8s.io/my-svc.my-namespace approved
```

次に、次が表示されるはずです:

```shell
kubectl get csr
```

```none
NAME                  AGE   SIGNERNAME            REQUESTOR              REQUESTEDDURATION   CONDITION
my-svc.my-namespace   10m   example.com/serving   yourname@example.com   <none>              Approved
```

これは、証明書リクエストが承認され、リクエストされた署名者が署名するのを待っていることを意味します。

## CertificateSigningRequest に署名する {#sign-the-certificate-signing-request}

次に、証明書の署名者の役割を果たし、証明書を発行して API にアップロードします。

署名者は通常、自分の `signerName` を持つオブジェクトがないか CertificateSigningRequest API を監視し、それらが承認されていることを確認し、それらのリクエストに対する証明書に署名し、発行された証明書で API オブジェクトのステータスを更新します。

### 認証局を作成する

新しい証明書にデジタル署名を提供する機関が必要です。

まず、次を実行して署名用証明書を作成します:

```shell
cat <<EOF | cfssl gencert -initca - | cfssljson -bare ca
{
  "CN": "My Example Signer",
  "key": {
    "algo": "rsa",
    "size": 2048
  }
}
EOF
```

次のような出力が表示されるはずです:

```none
2022/02/01 11:50:39 [INFO] generating a new CA key and certificate from CSR
2022/02/01 11:50:39 [INFO] generate received request
2022/02/01 11:50:39 [INFO] received CSR
2022/02/01 11:50:39 [INFO] generating key: rsa-2048
2022/02/01 11:50:39 [INFO] encoded CSR
2022/02/01 11:50:39 [INFO] signed certificate with serial number 263983151013686720899716354349605500797834580472
```

これにより、認証局の鍵ファイル（`ca-key.pem`）と証明書（`ca.pem`）が生成されます。

### 証明書を発行する

{{% code_sample file="tls/server-signing-config.json" %}}

`server-signing-config.json` 署名設定と、認証局の鍵ファイルおよび証明書を使って、証明書リクエストに署名します:

```shell
kubectl get csr my-svc.my-namespace -o jsonpath='{.spec.request}' | \
  base64 --decode | \
  cfssl sign -ca ca.pem -ca-key ca-key.pem -config server-signing-config.json - | \
  cfssljson -bare ca-signed-server
```

次のような出力が表示されるはずです:

```
2022/02/01 11:52:26 [INFO] signed certificate with serial number 576048928624926584381415936700914530534472870337
```

これにより、署名されたサービング証明書ファイル `ca-signed-server.pem` が生成されます。

### 署名された証明書をアップロードする

最後に、署名された証明書を API オブジェクトのステータスに設定します:

```shell
kubectl get csr my-svc.my-namespace -o json | \
  jq '.status.certificate = "'$(base64 ca-signed-server.pem | tr -d '\n')'"' | \
  kubectl replace --raw /apis/certificates.k8s.io/v1/certificatesigningrequests/my-svc.my-namespace/status -f -
```

{{< note >}}
これは、コマンドラインツール [`jq`](https://jqlang.github.io/jq/) を使って、base64 エンコードされた内容を `.status.certificate` フィールドに設定します。
`jq` がない場合は、JSON 出力をファイルに保存し、このフィールドを手動で設定して、結果のファイルをアップロードすることもできます。
{{< /note >}}

CSR が承認され、署名された証明書がアップロードされたら、次を実行します:

```shell
kubectl get csr
```

出力は次のようになります:
```none
NAME                  AGE   SIGNERNAME            REQUESTOR              REQUESTEDDURATION   CONDITION
my-svc.my-namespace   20m   example.com/serving   yourname@example.com   <none>              Approved,Issued
```

## 証明書をダウンロードして使う

これで、リクエストしたユーザーとして、発行された証明書をダウンロードし、次のコマンドを実行して `server.crt` ファイルに保存できます:

```shell
kubectl get csr my-svc.my-namespace -o jsonpath='{.status.certificate}' \
    | base64 --decode > server.crt
```

これで、`server.crt` と `server-key.pem` を {{< glossary_tooltip text="Secret" term_id="secret" >}} に設定でき、後で Pod にマウントできます（たとえば、HTTPS を提供する Web サーバーで使うため）。

```shell
kubectl create secret tls server --cert server.crt --key server-key.pem
```

```none
secret/server created
```

最後に、`ca.pem` を {{< glossary_tooltip text="ConfigMap" term_id="configmap" >}} に保存し、サービング証明書を検証するための信頼ルートとして使うことができます:

```shell
kubectl create configmap example-serving-ca --from-file ca.crt=ca.pem
```

```none
configmap/example-serving-ca created
```

## CertificateSigningRequest を承認する {#approving-certificate-signing-requests}

Kubernetes 管理者（適切な権限を持つ）は、`kubectl certificate approve` および `kubectl certificate deny` コマンドを使って、CertificateSigningRequest を手動で承認（または拒否）できます。ただし、この API を大量に使うつもりなら、自動化された証明書コントローラーを書くことを検討するとよいでしょう。

{{< caution >}}
CSR を承認できる能力は、環境内で誰が誰を信頼するかを決定します。CSR を承認する能力は、広く、または軽々しく付与すべきではありません。

`approve` 権限を付与する前に、承認者に課せられる検証要件 **と**、特定の証明書を発行することの影響の両方を、確信を持って理解していることを確認してください。
{{< /caution >}}

承認者が前述のように kubectl を使う機械であれ人間であれ、_承認者_ の役割は、CSR が2つの要件を満たすことを検証することです:

1. CSR のサブジェクトが、CSR の署名に使われた秘密鍵を管理していること。これは、権限のないサブジェクトになりすます第三者という脅威に対処します。
   前述の例では、この手順は、Pod が CSR の生成に使われた秘密鍵を管理していることを検証することになります。
2. CSR のサブジェクトが、リクエストされたコンテキストで行動する権限を持っていること。これは、望ましくないサブジェクトがクラスターに参加するという脅威に対処します。
   前述の例では、この手順は、その Pod がリクエストされたサービスに参加する許可があることを検証することになります。

これら2つの要件が満たされた場合にのみ、承認者は CSR を承認すべきであり、そうでなければ CSR を拒否すべきです。

証明書の承認とアクセス制御について詳しくは、[証明書署名リクエスト](/docs/reference/access-authn-authz/certificate-signing-requests/)のリファレンスページを読んでください。

## 署名を提供するようクラスターを設定する

このページは、証明書 API を提供する署名者が設定されていることを前提としています。
Kubernetes のコントローラーマネージャーは、署名者のデフォルト実装を提供します。これを有効にするには、認証局のキーペアへのパスを指定して、`--cluster-signing-cert-file` および `--cluster-signing-key-file` パラメータをコントローラーマネージャーに渡します。
