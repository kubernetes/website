---
title: "Kubernetesのオブジェクト"
content_type: concept
weight: 30
description: >
  Kubernetesオブジェクトは、Kubernetes上で永続的なエンティティです。Kubernetesはこれらのエンティティを使い、クラスターの状態を表現します。
  Kubernetesオブジェクトモデルと、これらのオブジェクトの利用方法について学びます。
simple_list: true
card:
  name: concepts
  weight: 40
---

<!-- overview -->

このページでは、KubernetesオブジェクトがKubernetes APIでどのように表現されるか、またそれらを`.yaml`フォーマットでどのように表現するかを説明します。

<!-- body -->

## Kubernetesオブジェクトを理解する {#kubernetes-objects}

*Kubernetesオブジェクト*は、Kubernetes上で永続的なエンティティです。
Kubernetesはこれらのエンティティを使い、クラスターの状態を表現します。
具体的には、次のような内容を表現できます:

* どのようなコンテナ化されたアプリケーションが稼働しているか(またそれらはどのノード上で動いているか)
* それらのアプリケーションから利用可能なリソース
* アプリケーションがどのように振る舞うかのポリシー、例えば再起動、アップグレード、耐障害性のポリシーなど

Kubernetesオブジェクトは「意図の記録」です。
一度オブジェクトを作成すると、Kubernetesは常にそのオブジェクトが存在し続けるように動きます。
オブジェクトを作成することで、クラスターのワークロードがどのような状態であってほしいかをKubernetesに伝えていることになります。
これが、クラスターの*望ましい状態*です。

Kubernetesオブジェクトを操作するには、作成、変更、削除のいずれの場合も[Kubernetes API](/docs/concepts/overview/kubernetes-api/)を使う必要があります。
例えば`kubectl`コマンドラインインターフェースを使うと、CLIが必要なKubernetes API呼び出しを代わりに行います。
[クライアントライブラリ](/docs/reference/using-api/client-libraries/)を利用して、自分のプログラムから直接Kubernetes APIを利用することもできます。

### オブジェクトのspec(仕様)とstatus(状態) {#object-spec-and-status}

ほとんどのKubernetesオブジェクトは、オブジェクトの設定を管理する2つの入れ子になったフィールド、`spec`と`status`を持っています。
`spec`を持つオブジェクトでは、オブジェクトの作成時に`spec`を設定し、リソースに持たせたい特徴、つまり*望ましい状態*を記述する必要があります。

`status`はオブジェクトの*現在の状態*を示し、その情報はKubernetesシステムとそのコンポーネントによって提供、更新されます。
Kubernetesの{{< glossary_tooltip text="コントロールプレーン" term_id="control-plane" >}}は、すべてのオブジェクトの実際の状態が、指定された望ましい状態と一致するように、継続的かつ能動的に管理します。

例えば、KubernetesのDeploymentは、クラスター上で稼働するアプリケーションを表現できるオブジェクトです。
Deploymentを作成するときに、アプリケーションのレプリカを3つ稼働させるようDeploymentの`spec`で指定するとします。
KubernetesシステムはDeploymentのspecを読み取り、指定されたアプリケーションのインスタンスを3つ起動し、specに一致するようにstatusを更新します。
それらのインスタンスのいずれかに障害が発生すると(statusの変化)、Kubernetesシステムはspecとstatusの差異に反応して修正を行います。
この場合は、代わりのインスタンスを起動します。

オブジェクトのspec、status、metadataに関する詳細は、[Kubernetes API Conventions](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md)を参照してください。

### Kubernetesオブジェクトを記述する {#describing-a-kubernetes-object}

Kubernetesでオブジェクトを作成する場合、オブジェクトの基本的な情報(名前など)に加えて、望ましい状態を記述したオブジェクトのspecを渡す必要があります。
Kubernetes APIを利用してオブジェクトを作成する場合(直接、または`kubectl`経由のいずれでも)、APIリクエストはそれらの情報をJSON形式でリクエストボディに含める必要があります。
ほとんどの場合、これらの情報は*マニフェスト*と呼ばれるファイルで`kubectl`に渡します。
慣例として、マニフェストにはYAMLを使用します(JSON形式も使用できます)。
`kubectl`などのツールは、HTTP経由でAPIリクエストを行う際に、マニフェストの情報をJSONまたはサポートされている別のシリアル化形式に変換します。

次に、KubernetesのDeploymentに必要なフィールドとオブジェクトのspecを示すマニフェストの例を示します:

{{% code_sample file="application/deployment.yaml" %}}

上記のようなマニフェストファイルを使用してDeploymentを作成する方法の1つは、`kubectl`コマンドラインインターフェースの[`kubectl apply`](/docs/reference/generated/kubectl/kubectl-commands#apply)コマンドに、`.yaml`ファイルを引数として渡すことです。
以下に例を示します:

```shell
kubectl apply -f https://k8s.io/examples/application/deployment.yaml
```

出力は次のようになります:

```
deployment.apps/nginx-deployment created
```

### 必須フィールド {#required-fields}

作成するKubernetesオブジェクトのマニフェスト(YAMLまたはJSONファイル)では、次のフィールドに値を設定する必要があります:

* `apiVersion` - オブジェクトの作成に使用するKubernetes APIのバージョン
* `kind` - 作成するオブジェクトの種類
* `metadata` - `name`の文字列、`UID`、任意の`namespace`など、オブジェクトを一意に特定するための情報
* `spec` - オブジェクトの望ましい状態

オブジェクトの`spec`の正確なフォーマットは、Kubernetesオブジェクトごとに異なり、そのオブジェクトに固有の入れ子のフィールドを含みます。
[Kubernetes APIリファレンス](/docs/reference/kubernetes-api/)は、Kubernetesで作成できるすべてのオブジェクトのspecのフォーマットを探すのに役立ちます。

例えば、PodのAPIリファレンスの[`spec`フィールド](/docs/reference/kubernetes-api/workload-resources/pod-v1/#PodSpec)を参照してください。
各Podの`.spec`フィールドは、Podとその望ましい状態(Pod内の各コンテナのコンテナイメージ名など)を指定します。
オブジェクトの仕様の別の例として、StatefulSet APIの[`spec`フィールド](/docs/reference/kubernetes-api/workload-resources/stateful-set-v1/#StatefulSetSpec)があります。
StatefulSetの場合、`.spec`フィールドはStatefulSetとその望ましい状態を指定します。
StatefulSetの`.spec`の中には、Podオブジェクトの[テンプレート](/docs/concepts/workloads/pods/#pod-templates)があります。
このテンプレートは、StatefulSetの仕様を満たすためにStatefulSetコントローラーが作成するPodを記述します。
オブジェクトの種類によって`.status`も異なります。
`.status`フィールドの構造と、オブジェクトの種類ごとの内容についても、APIリファレンスのページで詳しく説明しています。

YAML設定ファイルの記述に関する詳細は、[Kubernetes Configuration Best Practices](/blog/2025/11/25/configuration-good-practices/)を参照してください。

## サーバーサイドのフィールド検証 {#server-side-field-validation}

Kubernetes v1.25以降、APIサーバーはサーバーサイドの[フィールド検証](/docs/reference/using-api/api-concepts/#field-validation)を提供しています。
これは、オブジェクト内の認識できないフィールドや重複したフィールドを検出するものです。
`kubectl --validate`のすべての機能をサーバーサイドで提供します。

`kubectl`ツールは、`--validate`フラグを使用してフィールド検証のレベルを設定します。
このフラグには`ignore`、`warn`、`strict`の値を指定でき、`true`(`strict`と同等)と`false`(`ignore`と同等)も指定できます。
`kubectl`のデフォルトの検証設定は`--validate=true`です。

`Strict`
: 厳格なフィールド検証を行い、検証に失敗した場合はエラーになります

`Warn`
: フィールド検証は行われますが、エラーはリクエストを失敗させず、警告として表示されます

`Ignore`
: サーバーサイドのフィールド検証は行われません

フィールド検証をサポートするAPIサーバーに`kubectl`が接続できない場合は、クライアントサイドの検証にフォールバックします。
Kubernetes 1.27以降のバージョンは常にフィールド検証を提供しますが、それより古いリリースでは提供されない場合があります。
クラスターがv1.27より古い場合は、使用しているバージョンのKubernetesのドキュメントを確認してください。

## {{% heading "whatsnext" %}}

Kubernetesを初めて使用する場合は、次の項目について読んでください:

* 最も重要かつ基本的なKubernetesオブジェクトである[Pod](/docs/concepts/workloads/pods/)
* [Deployment](/docs/concepts/workloads/controllers/deployment/)オブジェクト
* Kubernetesの[コントローラー](/docs/concepts/architecture/controller/)
* [kubectl](/docs/reference/kubectl/)と[kubectlコマンド](/docs/reference/generated/kubectl/kubectl-commands)

[Kubernetesオブジェクト管理](/docs/concepts/overview/working-with-objects/object-management/)では、`kubectl`を使用してオブジェクトを管理する方法を説明しています。
`kubectl`をまだ利用できない場合は、[kubectlのインストール](/docs/tasks/tools/#kubectl)が必要な場合があります。

Kubernetes API全般について学ぶには、次のページを参照してください:

* [Kubernetes APIの概要](/docs/reference/using-api/)

Kubernetesのオブジェクトについてさらに詳しく学ぶには、このセクションの他のページを参照してください:
<!-- Docsyはセクション内のページの一覧を自動的に含めます -->
