---
title: Pod がストレージに PersistentVolume を使うよう設定する
content_type: tutorial
weight: 90
---

<!-- overview -->

このページでは、Pod がストレージに {{< glossary_tooltip text="PersistentVolumeClaim" term_id="persistent-volume-claim" >}} を使うよう設定する方法を説明します。
プロセスの概要は次のとおりです:

1. あなたはクラスター管理者として、物理ストレージに支えられた PersistentVolume を作成します。そのボリュームをどの Pod とも関連付けません。

1. 次に、開発者 / クラスターユーザーの役割で、適切な PersistentVolume に自動的にバインドされる PersistentVolumeClaim を作成します。

1. 上記の PersistentVolumeClaim をストレージに使う Pod を作成します。

## {{% heading "prerequisites" %}}

* ノードが1つだけの Kubernetes クラスターが必要であり、{{< glossary_tooltip text="kubectl" term_id="kubectl" >}} コマンドラインツールがそのクラスターと通信するよう設定されている必要があります。シングルノードクラスターがまだない場合は、[Minikube](https://minikube.sigs.k8s.io/docs/) を使って作成できます。

* [Persistent Volumes](/ja/docs/concepts/storage/persistent-volumes/) の資料に目を通してください。

<!-- steps -->

## ノード上に index.html ファイルを作成する

クラスター内の単一のノードにシェルを開きます。シェルの開き方は、クラスターのセットアップ方法によって異なります。たとえば、Minikube を使っている場合は、`minikube ssh` と入力することでノードにシェルを開けます。

そのノード上のシェルで、`/mnt/data` ディレクトリを作成します:

```shell
# This assumes that your Node uses "sudo" to run commands
# as the superuser
sudo mkdir /mnt/data
```

`/mnt/data` ディレクトリに、`index.html` ファイルを作成します:

```shell
# This again assumes that your Node uses "sudo" to run commands
# as the superuser
sudo sh -c "echo 'Hello from Kubernetes storage' > /mnt/data/index.html"
```

{{< note >}}
ノードがスーパーユーザーアクセスに `sudo` 以外のツールを使っている場合、通常は `sudo` をそのツールの名前に置き換えれば動作します。
{{< /note >}}

`index.html` ファイルが存在することをテストします:

```shell
cat /mnt/data/index.html
```

出力は次のようになるはずです:

```
Hello from Kubernetes storage
```

これでノードへのシェルを閉じることができます。

## PersistentVolume を作成する

この演習では、*hostPath* PersistentVolume を作成します。Kubernetes は、シングルノードクラスターでの開発とテストのために hostPath をサポートします。hostPath PersistentVolume は、ノード上のファイルまたはディレクトリを使って、ネットワーク接続ストレージをエミュレートします。

本番クラスターでは、hostPath は使いません。代わりに、クラスター管理者が Google Compute Engine の永続ディスク、NFS 共有、Amazon Elastic Block Store ボリュームなどのネットワークリソースをプロビジョニングします。クラスター管理者は、[StorageClass](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#storageclass-v1-storage-k8s-io) を使って [動的プロビジョニング](/ja/docs/concepts/storage/dynamic-provisioning/) を設定することもできます。

hostPath PersistentVolume の設定ファイルは次のとおりです:

{{% code_sample file="pods/storage/pv-volume.yaml" %}}

設定ファイルは、そのボリュームがクラスターのノード上の `/mnt/data` にあることを指定します。設定はまた、10 ギビバイトのサイズと `ReadWriteOnce` のアクセスモードを指定します。これは、そのボリュームが単一のノードによって読み書き可能にマウントできることを意味します。PersistentVolume に対して [StorageClass 名](/ja/docs/concepts/storage/persistent-volumes/#class) `manual` を定義します。これは、PersistentVolumeClaim のリクエストをこの PersistentVolume にバインドするために使われます。

{{< note >}}
この例では、簡潔さのために `ReadWriteOnce` アクセスモードを使います。本番用途では、代わりに `ReadWriteOncePod` アクセスモードを使うことを Kubernetes プロジェクトは推奨します。
{{< /note >}}

PersistentVolume を作成します:

```shell
kubectl apply -f https://k8s.io/examples/pods/storage/pv-volume.yaml
```

PersistentVolume に関する情報を表示します:

```shell
kubectl get pv task-pv-volume
```

出力は、その PersistentVolume の `STATUS` が `Available` であることを示します。これは、まだ PersistentVolumeClaim にバインドされていないことを意味します。

```
NAME             CAPACITY   ACCESSMODES   RECLAIMPOLICY   STATUS      CLAIM     STORAGECLASS   REASON    AGE
task-pv-volume   10Gi       RWO           Retain          Available             manual                   4s
```

## PersistentVolumeClaim を作成する

次の手順は、PersistentVolumeClaim を作成することです。Pod は、物理ストレージをリクエストするために PersistentVolumeClaim を使います。この演習では、少なくとも3ギビバイトのボリュームをリクエストし、一度に最大で1つのノードに対して読み書きアクセスを提供できる PersistentVolumeClaim を作成します。

PersistentVolumeClaim の設定ファイルは次のとおりです:

{{% code_sample file="pods/storage/pv-claim.yaml" %}}

PersistentVolumeClaim を作成します:

```shell
kubectl apply -f https://k8s.io/examples/pods/storage/pv-claim.yaml
```

PersistentVolumeClaim を作成した後、Kubernetes のコントロールプレーンは、その要求を満たす PersistentVolume を探します。コントロールプレーンが同じ StorageClass を持つ適切な PersistentVolume を見つけると、その要求をそのボリュームにバインドします。

PersistentVolume をもう一度見ます:

```shell
kubectl get pv task-pv-volume
```

今度は出力に `STATUS` が `Bound` と表示されます。

```
NAME             CAPACITY   ACCESSMODES   RECLAIMPOLICY   STATUS    CLAIM                   STORAGECLASS   REASON    AGE
task-pv-volume   10Gi       RWO           Retain          Bound     default/task-pv-claim   manual                   2m
```

PersistentVolumeClaim を見ます:

```shell
kubectl get pvc task-pv-claim
```

出力は、その PersistentVolumeClaim があなたの PersistentVolume である `task-pv-volume` にバインドされていることを示します。

```
NAME            STATUS    VOLUME           CAPACITY   ACCESSMODES   STORAGECLASS   AGE
task-pv-claim   Bound     task-pv-volume   10Gi       RWO           manual         30s
```

## Pod を作成する

次の手順は、PersistentVolumeClaim をボリュームとして使う Pod を作成することです。

Pod の設定ファイルは次のとおりです:

{{% code_sample file="pods/storage/pv-pod.yaml" %}}

Pod の設定ファイルは PersistentVolumeClaim を指定しますが、PersistentVolume は指定しないことに注目してください。Pod の観点では、その要求がボリュームです。

Pod を作成します:

```shell
kubectl apply -f https://k8s.io/examples/pods/storage/pv-pod.yaml
```

Pod 内のコンテナが実行中であることを確認します:

```shell
kubectl get pod task-pv-pod
```

Pod 内で実行中のコンテナにシェルを取得します:

```shell
kubectl exec -it task-pv-pod -- /bin/bash
```

シェルで、nginx が hostPath ボリュームから `index.html` ファイルを提供していることを確認します:

```shell
# Be sure to run these 3 commands inside the root shell that comes from
# running "kubectl exec" in the previous step
apt update
apt install curl
curl http://localhost/
```

出力は、hostPath ボリューム上の `index.html` ファイルに書いたテキストを示します:

```
Hello from Kubernetes storage
```

そのメッセージが表示されれば、PersistentVolumeClaim からのストレージを使うよう Pod を設定することに成功しています。

## クリーンアップ

Pod を削除します:

```shell
kubectl delete pod task-pv-pod
```

## 同じ PersistentVolume を2か所にマウントする

PersistentVolume と PersistentVolumeClaim の作成方法と、そのボリュームをコンテナ内の1か所にマウントする方法を理解しました。同じ PersistentVolume をコンテナ内の2つの異なる場所にマウントする方法を探ってみましょう。以下はその例です:

{{% code_sample file="pods/storage/pv-duplicate.yaml" %}}

ここで:

- `subPath`: このフィールドにより、マウントされた PersistentVolume から特定のファイルやディレクトリを、コンテナ内の異なる場所に公開できます。この例では:
  - `subPath: html` は html ディレクトリをマウントします。
  - `subPath: nginx.conf` は特定のファイル nginx.conf をマウントします。

最初の subPath が `html` であるため、ノード上の `/mnt/data/` の中に `html` ディレクトリを作成しなければなりません。

2番目の subPath `nginx.conf` は、`/mnt/data/` ディレクトリ内のファイルが使われることを意味します。他のディレクトリを作成する必要はありません。

nginx コンテナには2つのボリュームマウントが行われます:

- 静的ウェブサイト用の `/usr/share/nginx/html`
- デフォルト設定用の `/etc/nginx/nginx.conf`

### ノード上の index.html ファイルを新しいフォルダに移動する

ここで言及する `index.html` ファイルは、「[ノード上に index.html ファイルを作成する](#create-an-index-html-file-on-your-node)」セクションで作成したものを指します。

クラスター内の単一のノードにシェルを開きます。シェルの開き方は、クラスターのセットアップ方法によって異なります。
たとえば、Minikube を使っている場合は、`minikube ssh` と入力することでノードにシェルを開けます。

`/mnt/data/html` ディレクトリを作成します:

```shell
# This assumes that your Node uses "sudo" to run commands
# as the superuser
sudo mkdir /mnt/data/html
```

index.html をそのディレクトリに移動します:

```shell
# Move index.html from its current location to the html sub-directory
sudo mv /mnt/data/index.html /mnt/data/html/index.html
```

### 新しい nginx.conf ファイルを作成する

{{% code_sample file="pods/storage/nginx.conf" %}}

これは、デフォルトの `nginx.conf` ファイルを変更したバージョンです。ここでは、デフォルトの `keepalive_timeout` が `60` に変更されています

nginx.conf ファイルを作成します:

```shell
cat <<EOF > /mnt/data/nginx.conf
user  nginx;
worker_processes  auto;
error_log  /var/log/nginx/error.log notice;
pid        /var/run/nginx.pid;

events {
    worker_connections  1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '\$remote_addr - \$remote_user [\$time_local] "\$request" '
                      '\$status \$body_bytes_sent "\$http_referer" '
                      '"\$http_user_agent" "\$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  60;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}
EOF
```

### Pod を作成する

ここでは、既存の persistentVolume と persistentVolumeClaim を使う Pod を作成します。
ただし、その Pod は特定のファイル `nginx.conf` とディレクトリ `html` だけをコンテナにマウントします。

Pod を作成します:

```shell
kubectl apply -f https://k8s.io/examples/pods/storage/pv-duplicate.yaml
```

Pod 内のコンテナが実行中であることを確認します:

```shell
kubectl get pod test
```

Pod 内で実行中のコンテナにシェルを取得します:

```shell
kubectl exec -it test -- /bin/bash
```

シェルで、nginx が hostPath ボリュームから `index.html` ファイルを提供していることを確認します:

```shell
# Be sure to run these 3 commands inside the root shell that comes from
# running "kubectl exec" in the previous step
apt update
apt install curl
curl http://localhost/
```

出力は、hostPath ボリューム上の `index.html` ファイルに書いたテキストを示します:

```
Hello from Kubernetes storage
```

シェルで、nginx が hostPath ボリュームから `nginx.conf` ファイルを提供していることも確認します:

```shell
# Be sure to run these commands inside the root shell that comes from
# running "kubectl exec" in the previous step
cat /etc/nginx/nginx.conf | grep keepalive_timeout
```

出力は、hostPath ボリューム上の `nginx.conf` ファイルに書いた、変更されたテキストを示します:

```
keepalive_timeout  60;
```

これらのメッセージが表示されれば、PersistentVolumeClaim からのストレージ内の特定のファイルとディレクトリを使うよう Pod を設定することに成功しています。

## クリーンアップ

Pod を削除します:

```shell
kubectl delete pod test
kubectl delete pvc task-pv-claim
kubectl delete pv task-pv-volume
```

クラスター内のノードへのシェルがまだ開いていない場合は、前と同じ方法で新しいシェルを開きます。

そのノード上のシェルで、作成したファイルとディレクトリを取り除きます:

```shell
# This assumes that your Node uses "sudo" to run commands
# as the superuser
sudo rm /mnt/data/html/index.html
sudo rm /mnt/data/nginx.conf
sudo rmdir /mnt/data/html
sudo rmdir /mnt/data
```

これでノードへのシェルを閉じることができます。

<!-- discussion -->

## アクセス制御

グループ ID（GID）で設定されたストレージは、同じ GID を使う Pod による書き込みだけを許可します。GID が一致しない、または GID がないと、権限拒否エラーが発生します。ユーザーとの調整の必要性を減らすために、管理者は PersistentVolume に GID のアノテーションを付けることができます。すると、その GID は、その PersistentVolume を使うすべての Pod に自動的に追加されます。

`pv.beta.kubernetes.io/gid` アノテーションを次のように使います:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv1
  annotations:
    pv.beta.kubernetes.io/gid: "1234"
```

Pod が GID アノテーションを持つ PersistentVolume を使うと、そのアノテーションされた GID は、Pod のセキュリティコンテキストで指定された GID と同じ方法で、その Pod 内のすべてのコンテナに適用されます。すべての GID は、それが PersistentVolume のアノテーション由来であれ Pod の仕様由来であれ、各コンテナで実行される最初のプロセスに適用されます。

{{< note >}}
Pod が PersistentVolume を使う場合、その PersistentVolume に関連付けられた GID は、Pod リソース自体には存在しません。
{{< /note >}}

## {{% heading "whatsnext" %}}

* [PersistentVolumes](/ja/docs/concepts/storage/persistent-volumes/) についてさらに学ぶ。
* [Persistent Storage の設計ドキュメント](https://git.k8s.io/design-proposals-archive/storage/persistent-storage.md) を読む。

### リファレンス

* [PersistentVolume](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#persistentvolume-v1-core)
* [PersistentVolumeSpec](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#persistentvolumespec-v1-core)
* [PersistentVolumeClaim](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#persistentvolumeclaim-v1-core)
* [PersistentVolumeClaimSpec](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#persistentvolumeclaimspec-v1-core)
