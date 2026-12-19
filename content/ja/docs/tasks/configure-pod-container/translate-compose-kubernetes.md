---
title: Docker ComposeファイルをKubernetesリソースに変換する
content_type: task
weight: 230
---

<!-- overview -->

Komposeとは何でしょうか？
Komposeは、Compose(つまりDocker Compose)のファイルを、コンテナオーケストレーター(KubernetesまたはOpenShift)用の設定ファイルに変換するツールです。

詳細は、Komposeのウェブサイト[https://kompose.io/](https://kompose.io/)を参照してください。

## {{% heading "prerequisites" %}}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

<!-- steps -->

## Komposeをインストールする {#install-kompose}

Komposeのインストール方法はいくつかありますが、推奨される方法はGitHubの最新リリースからバイナリをダウンロードすることです。

{{< tabs name="install_ways" >}}
{{% tab name="GitHubからダウンロード" %}}

Komposeは3週間ごとにGitHubからリリースされています。
現在公開されているリリースはすべて[GitHubのリリースページ](https://github.com/kubernetes/kompose/releases)で確認できます。

```sh
# Linux
curl -L https://github.com/kubernetes/kompose/releases/download/v1.34.0/kompose-linux-amd64 -o kompose

# macOS
curl -L https://github.com/kubernetes/kompose/releases/download/v1.34.0/kompose-darwin-amd64 -o kompose

# Windows
curl -L https://github.com/kubernetes/kompose/releases/download/v1.34.0/kompose-windows-amd64.exe -o kompose.exe

chmod +x kompose
sudo mv ./kompose /usr/local/bin/kompose
```

または、[tarball](https://github.com/kubernetes/kompose/releases)をダウンロードすることもできます。

{{% /tab %}}
{{% tab name="ソースからビルド" %}}

`go get`を使用してインストールすると、最新の開発中の変更を含むmasterブランチから取得されます。

```sh
go get -u github.com/kubernetes/kompose
```

{{% /tab %}}
{{% tab name="Homebrew (macOS)" %}}

macOSでは、[Homebrew](https://brew.sh)を使用して最新リリースをインストールできます:

```bash
brew install kompose
```

{{% /tab %}}
{{< /tabs >}}

## Komposeを使用する {#use-kompose}

わずかな手順で、Docker ComposeからKubernetesへ移行できます。
必要なのは既存の`docker-compose.yml`ファイルだけです。

1. `docker-compose.yml`ファイルがあるディレクトリに移動します。
   ファイルがない場合、次のファイルを使って試してください。

   ```yaml

   services:

     redis-leader:
       container_name: redis-leader
       image: redis
       ports:
         - "6379"

     redis-replica:
       container_name: redis-replica
       image: redis
       ports:
         - "6379"
       command: redis-server --replicaof redis-leader 6379 --dir /tmp

     web:
       container_name: web
       image: quay.io/kompose/web
       ports:
         - "8080:8080"
       environment:
         - GET_HOSTS_FROM=dns
       labels:
         kompose.service.type: LoadBalancer
   ```

2. `docker-compose.yml`ファイルを`kubectl`で使用できるファイルに変換するには、`kompose convert`を実行し、その後`kubectl apply -f <output file>`を実行します。

   ```bash
   kompose convert
   ```

   出力は次のようになります:

   ```none
   INFO Kubernetes file "redis-leader-service.yaml" created
   INFO Kubernetes file "redis-replica-service.yaml" created
   INFO Kubernetes file "web-tcp-service.yaml" created
   INFO Kubernetes file "redis-leader-deployment.yaml" created
   INFO Kubernetes file "redis-replica-deployment.yaml" created
   INFO Kubernetes file "web-deployment.yaml" created
   ```

   ```bash
    kubectl apply -f web-tcp-service.yaml,redis-leader-service.yaml,redis-replica-service.yaml,web-deployment.yaml,redis-leader-deployment.yaml,redis-replica-deployment.yaml
   ```

   出力は次のようになります:

   ```none
   deployment.apps/redis-leader created
   deployment.apps/redis-replica created
   deployment.apps/web created
   service/redis-leader created
   service/redis-replica created
   service/web-tcp created
   ```

    デプロイしたアプリケーションがKubernetes上で実行されています。

3. アプリケーションにアクセスします。

   開発ですでに`minikube`を使用している場合:

   ```bash
   minikube service web-tcp
   ```

   そうでない場合、Serviceが使用しているIPアドレスを調べてみましょう。

   ```sh
   kubectl describe svc web-tcp
   ```

   ```none
    Name:                     web-tcp
    Namespace:                default
    Labels:                   io.kompose.service=web-tcp
    Annotations:              kompose.cmd: kompose convert
                              kompose.service.type: LoadBalancer
                              kompose.version: 1.33.0 (3ce457399)
    Selector:                 io.kompose.service=web
    Type:                     LoadBalancer
    IP Family Policy:         SingleStack
    IP Families:              IPv4
    IP:                       10.102.30.3
    IPs:                      10.102.30.3
    Port:                     8080  8080/TCP
    TargetPort:               8080/TCP
    NodePort:                 8080  31624/TCP
    Endpoints:                10.244.0.5:8080
    Session Affinity:         None
    External Traffic Policy:  Cluster
    Events:                   <none>
   ```

   クラウドプロバイダーを使用している場合、IPアドレスは`LoadBalancer Ingress`の横に表示されます。

   ```sh
   curl http://192.0.2.89
   ```

4. クリーンアップします。

   デプロイしたサンプルアプリケーションを試し終わったら、シェルで次のコマンドを実行するだけで、使用したリソースを削除できます。

   ```sh
   kubectl delete -f web-tcp-service.yaml,redis-leader-service.yaml,redis-replica-service.yaml,web-deployment.yaml,redis-leader-deployment.yaml,redis-replica-deployment.yaml
   ```

<!-- discussion -->

## ユーザーガイド {#user-guide}

- CLI
  - [`kompose convert`](#kompose-convert)
- ドキュメント
  - [その他の変換方法](#alternative-conversions)
  - [ラベル](#labels)
  - [再起動](#restart)
  - [Docker Composeのバージョン](#docker-compose-versions)

Komposeは、OpenShiftとKubernetesの2つのプロバイダーをサポートしています。
対象のプロバイダーは、グローバルオプション`--provider`で指定できます。
プロバイダーを指定しない場合、Kubernetesがデフォルトで設定されます。

## `kompose convert` {#kompose-convert}

Komposeは、V1、V2、V3のDocker ComposeファイルをKubernetesとOpenShiftのオブジェクトに変換できます。

### Kubernetesでの`kompose convert`の例 {#kubernetes-kompose-convert-example}

```shell
kompose --file docker-voting.yml convert
```

```none
WARN Unsupported key networks - ignoring
WARN Unsupported key build - ignoring
INFO Kubernetes file "worker-svc.yaml" created
INFO Kubernetes file "db-svc.yaml" created
INFO Kubernetes file "redis-svc.yaml" created
INFO Kubernetes file "result-svc.yaml" created
INFO Kubernetes file "vote-svc.yaml" created
INFO Kubernetes file "redis-deployment.yaml" created
INFO Kubernetes file "result-deployment.yaml" created
INFO Kubernetes file "vote-deployment.yaml" created
INFO Kubernetes file "worker-deployment.yaml" created
INFO Kubernetes file "db-deployment.yaml" created
```

```shell
ls
```

```none
db-deployment.yaml  docker-compose.yml         docker-gitlab.yml  redis-deployment.yaml  result-deployment.yaml  vote-deployment.yaml  worker-deployment.yaml
db-svc.yaml         docker-voting.yml          redis-svc.yaml     result-svc.yaml        vote-svc.yaml           worker-svc.yaml
```

複数のdocker-composeファイルを同時に指定することもできます:

```shell
kompose -f docker-compose.yml -f docker-guestbook.yml convert
```

```none
INFO Kubernetes file "frontend-service.yaml" created         
INFO Kubernetes file "mlbparks-service.yaml" created         
INFO Kubernetes file "mongodb-service.yaml" created          
INFO Kubernetes file "redis-master-service.yaml" created     
INFO Kubernetes file "redis-slave-service.yaml" created      
INFO Kubernetes file "frontend-deployment.yaml" created      
INFO Kubernetes file "mlbparks-deployment.yaml" created      
INFO Kubernetes file "mongodb-deployment.yaml" created       
INFO Kubernetes file "mongodb-claim0-persistentvolumeclaim.yaml" created
INFO Kubernetes file "redis-master-deployment.yaml" created  
INFO Kubernetes file "redis-slave-deployment.yaml" created   
```

```shell
ls
```

```none
mlbparks-deployment.yaml  mongodb-service.yaml                       redis-slave-service.jsonmlbparks-service.yaml  
frontend-deployment.yaml  mongodb-claim0-persistentvolumeclaim.yaml  redis-master-service.yaml
frontend-service.yaml     mongodb-deployment.yaml                    redis-slave-deployment.yaml
redis-master-deployment.yaml
```

複数のdocker-composeファイルを指定した場合、設定はマージされます。
共通する設定は、後から指定したファイルで上書きされます。

### OpenShiftでの`kompose convert`の例 {#openshift-kompose-convert-example}

```sh
kompose --provider openshift --file docker-voting.yml convert
```

```none
WARN [worker] Service cannot be created because of missing port.
INFO OpenShift file "vote-service.yaml" created             
INFO OpenShift file "db-service.yaml" created               
INFO OpenShift file "redis-service.yaml" created            
INFO OpenShift file "result-service.yaml" created           
INFO OpenShift file "vote-deploymentconfig.yaml" created    
INFO OpenShift file "vote-imagestream.yaml" created         
INFO OpenShift file "worker-deploymentconfig.yaml" created  
INFO OpenShift file "worker-imagestream.yaml" created       
INFO OpenShift file "db-deploymentconfig.yaml" created      
INFO OpenShift file "db-imagestream.yaml" created           
INFO OpenShift file "redis-deploymentconfig.yaml" created   
INFO OpenShift file "redis-imagestream.yaml" created        
INFO OpenShift file "result-deploymentconfig.yaml" created  
INFO OpenShift file "result-imagestream.yaml" created  
```

また、サービスのbuildディレクティブに対してbuildconfigを作成することもできます。
デフォルトでは、ビルドのソースとして、現在のgitブランチのリモートリポジトリと、現在のブランチが使用されます。
別のソースリポジトリとブランチは、それぞれ``--build-repo``オプションと``--build-branch``オプションで指定できます。

```sh
kompose --provider openshift --file buildconfig/docker-compose.yml convert
```

```none
WARN [foo] Service cannot be created because of missing port.
INFO OpenShift Buildconfig using git@github.com:rtnpro/kompose.git::master as source.
INFO OpenShift file "foo-deploymentconfig.yaml" created     
INFO OpenShift file "foo-imagestream.yaml" created          
INFO OpenShift file "foo-buildconfig.yaml" created
```

{{< note >}}
``oc create -f``を使用してOpenShiftのアーティファクトを手動でプッシュする場合、OpenShiftの次のissueを回避するために、buildconfigアーティファクトより先にimagestreamアーティファクトをプッシュする必要があります: https://github.com/openshift/origin/issues/4518
{{< /note >}}

## その他の変換方法 {#alternative-conversions}

`kompose`のデフォルトの変換では、Kubernetesの[Deployment](/docs/concepts/workloads/controllers/deployment/)と[Service](/docs/concepts/services-networking/service/)がYAML形式で生成されます。
`-j`オプションを使用すると、代わりにJSON形式で生成できます。
また、[ReplicationController](/docs/concepts/workloads/controllers/replicationcontroller/)オブジェクト、[DaemonSet](/docs/concepts/workloads/controllers/daemonset/)オブジェクト、または[Helm](https://github.com/helm/helm)チャートを生成することもできます。

```sh
kompose convert -j
INFO Kubernetes file "redis-svc.json" created
INFO Kubernetes file "web-svc.json" created
INFO Kubernetes file "redis-deployment.json" created
INFO Kubernetes file "web-deployment.json" created
```

`*-deployment.json`ファイルには、Deploymentオブジェクトが含まれます。

```sh
kompose convert --replication-controller
INFO Kubernetes file "redis-svc.yaml" created
INFO Kubernetes file "web-svc.yaml" created
INFO Kubernetes file "redis-replicationcontroller.yaml" created
INFO Kubernetes file "web-replicationcontroller.yaml" created
```

`*-replicationcontroller.yaml`ファイルには、ReplicationControllerオブジェクトが含まれます。
レプリカ数(デフォルトは1)を指定したい場合、`--replicas`フラグを使用します: `kompose convert --replication-controller --replicas 3`。

```shell
kompose convert --daemon-set
INFO Kubernetes file "redis-svc.yaml" created
INFO Kubernetes file "web-svc.yaml" created
INFO Kubernetes file "redis-daemonset.yaml" created
INFO Kubernetes file "web-daemonset.yaml" created
```

`*-daemonset.yaml`ファイルには、DaemonSetオブジェクトが含まれます。

[Helm](https://github.com/kubernetes/helm)で使用するチャートを生成したい場合、次のコマンドを実行します:

```shell
kompose convert -c
```

```none
INFO Kubernetes file "web-svc.yaml" created
INFO Kubernetes file "redis-svc.yaml" created
INFO Kubernetes file "web-deployment.yaml" created
INFO Kubernetes file "redis-deployment.yaml" created
chart created in "./docker-compose/"
```

```shell
tree docker-compose/
```

```none
docker-compose
├── Chart.yaml
├── README.md
└── templates
    ├── redis-deployment.yaml
    ├── redis-svc.yaml
    ├── web-deployment.yaml
    └── web-svc.yaml
```

このチャートの構成は、Helmチャートを作成するための骨組みを提供することを目的としています。

## ラベル {#labels}

`kompose`は、変換時のサービスの動作を明示的に定義するために、`docker-compose.yml`ファイル内のKompose固有のラベルをサポートしています。

- `kompose.service.type`は、作成するServiceタイプを定義します。

  例:

  ```yaml
  version: "2"
  services:
    nginx:
      image: nginx
      dockerfile: foobar
      build: ./foobar
      cap_add:
        - ALL
      container_name: foobar
      labels:
        kompose.service.type: nodeport
  ```

- `kompose.service.expose`は、サービスをクラスターの外部からアクセスできるようにするかどうかを定義します。
  値が"true"の場合、プロバイダーがエンドポイントを自動的に設定し、それ以外の値の場合、その値がホスト名として設定されます。
  サービスに複数のポートが定義されている場合、最初のポートが公開されます。
  - Kubernetesプロバイダーの場合、Ingressリソースが作成されます。
    Ingressコントローラーがすでに設定されていることを前提としています。
  - OpenShiftプロバイダーの場合、routeが作成されます。

  例:

  ```yaml
  version: "2"
  services:
    web:
      image: tuna/docker-counter23
      ports:
      - "5000:5000"
      links:
      - redis
      labels:
        kompose.service.expose: "counter.example.com"
    redis:
      image: redis:3.0
      ports:
      - "6379"
  ```

現在サポートされているオプションは次のとおりです:

| キー                 | 値                                  |
|----------------------|-------------------------------------|
| kompose.service.type | nodeport / clusterip / loadbalancer |
| kompose.service.expose| true / hostname |

{{< note >}}
`kompose.service.type`ラベルは、`ports`がある場合にのみ定義する必要があります。
そうでない場合、`kompose`は失敗します。
{{< /note >}}

## 再起動 {#restart}

コントローラーを使用せずに通常のPodを作成したい場合、docker-composeの`restart`構文を使用して定義できます。
`restart`の値によって何が起こるかは、次の表を参照してください。

| `docker-compose`の`restart` | 作成されるオブジェクト | Podの`restartPolicy` |
|-----------------------------|------------------------|----------------------|
| `""`                        | コントローラーオブジェクト | `Always`             |
| `always`                    | コントローラーオブジェクト | `Always`             |
| `on-failure`                | Pod                    | `OnFailure`          |
| `no`                        | Pod                    | `Never`              |

{{< note >}}
コントローラーオブジェクトは、`deployment`または`replicationcontroller`のいずれかです。
{{< /note >}}

例えば、次の`pival`サービスはPodになります。
このコンテナは`pi`の値を計算します。

```yaml
version: '2'

services:
  pival:
    image: perl
    command: ["perl",  "-Mbignum=bpi", "-wle", "print bpi(2000)"]
    restart: "on-failure"
```

### Deploymentの設定に関する注意 {#warning-about-deployment-configurations}

Docker Composeファイルでサービスにボリュームが指定されている場合、Deployment(Kubernetes)またはDeploymentConfig(OpenShift)の更新戦略は、デフォルトの"RollingUpdate"ではなく"Recreate"に変更されます。
これは、サービスの複数のインスタンスが同時にボリュームにアクセスすることを防ぐためです。

Docker Composeファイルのサービス名に`_`が含まれている場合(例: `web_service`)、`_`は`-`に置き換えられ、サービス名もそれに合わせて変更されます(例: `web-service`)。
Komposeがこのように変換するのは、Kubernetesではオブジェクト名に`_`を使用できないためです。

サービス名を変更すると、一部の`docker-compose`ファイルが動作しなくなる可能性があることに注意してください。

## Docker Composeのバージョン {#docker-compose-versions}

Komposeは、Docker Composeのバージョン1、2、3をサポートしています。
バージョン2.1と3.2は実験的な位置付けのため、サポートは限定的です。

3つのバージョンすべての互換性の一覧は、互換性のないDocker Composeのキーの一覧も含めて、[変換に関するドキュメント](https://github.com/kubernetes/kompose/blob/master/docs/conversion.md)に記載されています。
