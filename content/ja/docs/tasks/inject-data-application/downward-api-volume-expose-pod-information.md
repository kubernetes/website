---
title: ファイルによりコンテナにPod情報を共有する
content_type: task
weight: 40
---

<!-- overview -->

このページでは、Podが[`downwardAPI`ボリューム](/docs/reference/storage/volume-types/#downwardapi)を使って、Pod内で実行しているコンテナに自身の情報を共有する方法を説明します。
`downwardAPI`ボリュームでは、Podのフィールドとコンテナのフィールドを共有することができます。

Kubernetesでは、Podとコンテナのフィールドを実行中のコンテナに共有する方法が2つあります:

* [環境変数](/docs/tasks/inject-data-application/environment-variable-expose-pod-information/)
* ボリュームファイル(このタスクで説明します)

これら2つの方法を合わせて、Podとコンテナのフィールドを共有する方法を*Downward API*と呼びます。

## {{% heading "prerequisites" %}}

{{< include "task-tutorial-prereqs.md" >}}


<!-- steps -->

## Podのフィールドを保存する {#store-pod-fields}

この演習では、1つのコンテナを持つPodを作成し、Podレベルのフィールドをファイルとして実行中のコンテナに投影します。
Podのマニフェストは次のとおりです:

{{% code_sample file="pods/inject/dapi-volume.yaml" %}}

マニフェストを見ると、Podには`downwardAPI`ボリュームがあり、コンテナがそのボリュームを`/etc/podinfo`にマウントしていることがわかります。

`downwardAPI`の下の`items`配列を見てください。
配列の各要素は`downwardAPI`ボリュームを定義しています。
最初の要素は、Podの`metadata.labels`フィールドの値を`labels`という名前のファイルに保存することを指定しています。
2番目の要素は、Podの`annotations`フィールドの値を`annotations`という名前のファイルに保存することを指定しています。

{{< note >}}
この例のフィールドはPodのフィールドです。
これらはPod内のコンテナのフィールドではありません。
{{< /note >}}

Podを作成します:

```shell
kubectl apply -f https://k8s.io/examples/pods/inject/dapi-volume.yaml
```

Podのコンテナが実行されていることを確認します:

```shell
kubectl get pods
```

コンテナのログを表示します:

```shell
kubectl logs kubernetes-downwardapi-volume-example
```

出力には、`labels`ファイルと`annotations`ファイルの内容が表示されます:

```
cluster="test-cluster1"
rack="rack-22"
zone="us-est-coast"

build="two"
builder="john-doe"
```

Pod内で実行中のコンテナのシェルを取得します:

```shell
kubectl exec -it kubernetes-downwardapi-volume-example -- sh
```

シェル内で、`labels`ファイルを表示します:

```shell
/# cat /etc/podinfo/labels
```

出力を見ると、Podのすべてのラベルが`labels`ファイルに書き込まれていることがわかります:

```shell
cluster="test-cluster1"
rack="rack-22"
zone="us-est-coast"
```

同様に、`annotations`ファイルを表示します:

```shell
/# cat /etc/podinfo/annotations
```

`/etc/podinfo`ディレクトリ内のファイルを表示します:

```shell
/# ls -laR /etc/podinfo
```

出力を見ると、`labels`ファイルと`annotations`ファイルは一時的なサブディレクトリ(この例では`..2982_06_02_21_47_53.299460680`)にあることがわかります。
`/etc/podinfo`ディレクトリ内の`..data`は、この一時的なサブディレクトリへのシンボリックリンクです。
また、`/etc/podinfo`ディレクトリ内の`labels`と`annotations`もシンボリックリンクです。

```
drwxr-xr-x  ... Feb 6 21:47 ..2982_06_02_21_47_53.299460680
lrwxrwxrwx  ... Feb 6 21:47 ..data -> ..2982_06_02_21_47_53.299460680
lrwxrwxrwx  ... Feb 6 21:47 annotations -> ..data/annotations
lrwxrwxrwx  ... Feb 6 21:47 labels -> ..data/labels

/etc/..2982_06_02_21_47_53.299460680:
total 8
-rw-r--r--  ... Feb  6 21:47 annotations
-rw-r--r--  ... Feb  6 21:47 labels
```

シンボリックリンクを使うことで、メタデータを動的かつアトミックに更新できます。
更新内容は新しい一時ディレクトリに書き込まれ、`..data`シンボリックリンクは[rename(2)](http://man7.org/linux/man-pages/man2/rename.2.html)を使ってアトミックに更新されます。

{{< note >}}
Downward APIを[subPath](/docs/concepts/storage/volumes/#using-subpath)ボリュームとしてマウントしているコンテナは、Downward APIの更新を受け取りません。
{{< /note >}}

シェルを終了します:

```shell
/# exit
```

## コンテナのフィールドを保存する {#store-container-fields}

前の演習では、Downward APIを使ってPodレベルのフィールドにアクセスできるようにしました。
次の演習では、Podの定義の一部であるものの、Pod全体ではなく特定の[コンテナ](/docs/reference/kubernetes-api/workload-resources/pod-v1/#Container)から取得するフィールドを渡します。
ここでも1つのコンテナだけを持つPodのマニフェストは次のとおりです:

{{% code_sample file="pods/inject/dapi-volume-resources.yaml" %}}

マニフェストを見ると、Podには[`downwardAPI`ボリューム](/docs/reference/storage/volume-types/#downwardapi)があり、Pod内の唯一のコンテナがそのボリュームを`/etc/podinfo`にマウントしていることがわかります。

`downwardAPI`の下の`items`配列を見てください。
配列の各要素は、Downward APIボリューム内のファイルを定義しています。

最初の要素は、`client-container`という名前のコンテナの`limits.cpu`フィールドの値を、`1m`で指定された形式で`cpu_limit`という名前のファイルとして公開することを指定しています。
`divisor`フィールドは省略可能で、デフォルト値は`1`です。
divisorが1の場合、`cpu`リソースではコア、`memory`リソースではバイトを意味します。

Podを作成します:

```shell
kubectl apply -f https://k8s.io/examples/pods/inject/dapi-volume-resources.yaml
```

Pod内で実行中のコンテナのシェルを取得します:

```shell
kubectl exec -it kubernetes-downwardapi-volume-example-2 -- sh
```

シェル内で、`cpu_limit`ファイルを表示します:

```shell
# コンテナ内のシェルで実行します
cat /etc/podinfo/cpu_limit
```

同様のコマンドで、`cpu_request`、`mem_limit`、`mem_request`ファイルも表示できます。

<!-- discussion -->

## キーを特定のパスとファイルパーミッションに投影する {#project-keys-to-specific-paths-and-file-permissions}

キーは、ファイルごとに特定のパスと特定のパーミッションに投影できます。
詳しくは[Secret](/docs/concepts/configuration/secret/)を参照してください。

## {{% heading "whatsnext" %}}

* Podの[`spec`](/docs/reference/kubernetes-api/workload-resources/pod-v1/#PodSpec) APIの定義を読む。
  これにはContainer(Podの一部)の定義も含まれます。
* Downward APIで共有できる[利用可能なフィールド](/docs/concepts/workloads/pods/downward-api/#available-fields)の一覧を読む。

レガシーAPIリファレンスでボリュームについて読む:
* Pod内のコンテナがアクセスする汎用的なボリュームを定義する[`Volume`](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#volume-v1-core) APIの定義を確認する。
* Downward APIの情報を含むボリュームを定義する[`DownwardAPIVolumeSource`](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#downwardapivolumesource-v1-core) APIの定義を確認する。
* Downward APIボリューム内のファイルに値を設定するための、オブジェクトやリソースのフィールドへの参照を含む[`DownwardAPIVolumeFile`](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#downwardapivolumefile-v1-core) APIの定義を確認する。
* コンテナのリソースとその出力形式を指定する[`ResourceFieldSelector`](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#resourcefieldselector-v1-core) APIの定義を確認する。
