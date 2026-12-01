---
title: ボリュームポピュレーターとデータソース
content_type: concept
weight: 71
---

<!-- overview -->

このドキュメントでは、Kubernetes における _ボリュームポピュレーター_ と _データソース_ について説明します。
[永続ボリューム](/ja/docs/concepts/storage/persistent-volumes/)に慣れていることが推奨されます。

<!-- body -->

{{< glossary_tooltip text="PersistentVolumeClaim" term_id="persistent-volume-claim" >}}を作成すると、
Kubernetes がそれに対してプロビジョニングするボリュームは、通常は空の状態で始まります。
_データソース_ を使うと、代わりに新しいボリュームへ既存のデータをあらかじめ投入するようリクエストできます。
_ボリュームポピュレーター_ は、PersistentVolumeClaim が参照するデータソースに基づいて、その投入を実行するコントローラーです。

Kubernetes には、[既存のボリュームをクローンする](/ja/docs/concepts/storage/volume-pvc-datasource/)データソースや、
[ボリュームスナップショットを復元する](/ja/docs/concepts/storage/volume-snapshots/)データソースに対する組み込みのサポートがあります。
カスタムボリュームポピュレーターは、この仕組みを拡張します。データソースはカスタムリソース、つまり
{{< glossary_tooltip text="CustomResourceDefinition" term_id="CustomResourceDefinition" >}}で型が定義されるオブジェクトです。
ポピュレーターコントローラーは、そのようなリソースを参照する PersistentVolumeClaim を監視し、
そこから新しいボリュームを満たします。

## ボリュームポピュレーターとデータソース

{{< feature-state for_k8s_version="v1.24" state="beta" >}}

Kubernetes はカスタムボリュームポピュレーターをサポートします。
カスタムボリュームポピュレーターを使うには、kube-apiserver と kube-controller-manager に対して
`AnyVolumeDataSource` [フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)を有効にする必要があります。

ボリュームポピュレーターは、`dataSourceRef` と呼ばれる PVC の spec フィールドを利用します。
別の PersistentVolumeClaim への参照か VolumeSnapshot への参照しか入れられない `dataSource` フィールドとは異なり、
`dataSourceRef` フィールドには、PVC 以外のコアオブジェクトを除いて、同じ名前空間内の任意のオブジェクトへの参照を入れることができます。
フィーチャーゲートが有効なクラスターでは、`dataSource` よりも `dataSourceRef` の使用が推奨されます。

## データソース参照

`dataSourceRef` フィールドは、`dataSource` フィールドとほぼ同じように動作します。
一方だけが指定されてもう一方が指定されていない場合、API サーバーは両方のフィールドに同じ値を設定します。
どちらのフィールドも作成後に変更することはできず、2つのフィールドに異なる値を指定しようとするとバリデーションエラーになります。
したがって、2つのフィールドの内容は常に同じになります。

ユーザーが知っておくべき、`dataSourceRef` フィールドと `dataSource` フィールドの違いが2つあります:

* `dataSource` フィールドは無効な値を無視します（フィールドが空であるかのように扱います）が、
  `dataSourceRef` フィールドは値を決して無視せず、無効な値が使われるとエラーになります。
  無効な値とは、PVC を除くすべてのコアオブジェクト（apiGroup を持たないオブジェクト）です。
* `dataSourceRef` フィールドにはさまざまな種類のオブジェクトを入れることができますが、
  `dataSource` フィールドは PVC と VolumeSnapshot のみを許可します。

`CrossNamespaceVolumeDataSource` フィーチャーが有効な場合は、さらに次の違いがあります:

* `dataSource` フィールドはローカルなオブジェクトのみを許可しますが、`dataSourceRef` フィールドは
  任意の名前空間のオブジェクトを許可します。
* 名前空間が指定された場合、`dataSource` と `dataSourceRef` は同期されません。

ユーザーは、フィーチャーゲートが有効なクラスターでは常に `dataSourceRef` を使い、
有効でないクラスターでは `dataSource` にフォールバックすべきです。
どのような状況でも、両方のフィールドを見る必要はありません。
わずかに異なるセマンティクスを持つ重複した値は、後方互換性のためだけに存在します。
特に、フィールドが同じであるため、古いコントローラーと新しいコントローラーが混在しても相互運用できます。

### ボリュームポピュレーターの使用

ボリュームポピュレーターは、内容がカスタムリソースによって決まる、空でないボリュームを作成できる
{{< glossary_tooltip text="コントローラー" term_id="controller" >}}です。
ユーザーは、`dataSourceRef` フィールドを使ってカスタムリソースを参照することで、データが投入されたボリュームを作成します:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: populated-pvc
spec:
  dataSourceRef:
    name: example-name
    kind: ExampleDataSource
    apiGroup: example.storage.k8s.io
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

ボリュームポピュレーターは外部コンポーネントであるため、それを使う PVC の作成は、
正しいコンポーネントがすべてインストールされていないと失敗することがあります。
外部コントローラーは、コンポーネントの不足によって PVC を作成できない場合の警告を含め、
作成の状態に関するフィードバックを提供するために、PVC にイベントを生成すべきです。

アルファ版の [volume data source validator](https://github.com/kubernetes-csi/volume-data-source-validator)
コントローラーをクラスターにインストールできます。
このコントローラーは、その種類のデータソースを処理するポピュレーターが登録されていない場合に、PVC に警告イベントを生成します。
PVC に適したポピュレーターがインストールされている場合は、ボリューム作成に関連するイベントや、
プロセス中に発生した問題に関するイベントを報告する責任は、そのポピュレーターコントローラーにあります。

## 名前空間をまたぐデータソース

{{< feature-state for_k8s_version="v1.26" state="alpha" >}}

Kubernetes は、名前空間をまたぐボリュームデータソースをサポートします。
名前空間をまたぐボリュームデータソースを使うには、kube-apiserver と kube-controller-manager に対して
`AnyVolumeDataSource` と `CrossNamespaceVolumeDataSource` の
[フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)を有効にする必要があります。
また、csi-provisioner に対しても `CrossNamespaceVolumeDataSource` フィーチャーゲートを有効にする必要があります。

`CrossNamespaceVolumeDataSource` フィーチャーゲートを有効にすると、dataSourceRef フィールドに名前空間を指定できるようになります。

{{< note >}}
ボリュームデータソースに名前空間を指定すると、Kubernetes は参照を受け付ける前に、
もう一方の名前空間に ReferenceGrant があるかを確認します。
ReferenceGrant は `gateway.networking.k8s.io` 拡張 API の一部です。
詳細は Gateway API ドキュメントの [ReferenceGrant](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/) を参照してください。
つまり、この仕組みを使う前に、少なくとも Gateway API の ReferenceGrant で Kubernetes クラスターを拡張しておく必要があります。
{{< /note >}}

### 名前空間をまたぐボリュームデータソースの使用

{{< feature-state for_k8s_version="v1.26" state="alpha" >}}

名前空間の所有者が参照を受け入れられるよう、ReferenceGrant を作成します。
`dataSourceRef` フィールドを使って、名前空間をまたぐボリュームデータソースを指定することで、データが投入されたボリュームを定義します。
ソースの名前空間に、有効な ReferenceGrant がすでに存在している必要があります:

   ```yaml
   apiVersion: gateway.networking.k8s.io/v1beta1
   kind: ReferenceGrant
   metadata:
     name: allow-ns1-pvc
     namespace: default
   spec:
     from:
     - group: ""
       kind: PersistentVolumeClaim
       namespace: ns1
     to:
     - group: snapshot.storage.k8s.io
       kind: VolumeSnapshot
       name: new-snapshot-demo
   ```

   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: foo-pvc
     namespace: ns1
   spec:
     storageClassName: example
     accessModes:
     - ReadWriteOnce
     resources:
       requests:
         storage: 1Gi
     dataSourceRef:
       apiGroup: snapshot.storage.k8s.io
       kind: VolumeSnapshot
       name: new-snapshot-demo
       namespace: default
     volumeMode: Filesystem
   ```

## {{% heading "whatsnext" %}}

* [永続ボリューム](/ja/docs/concepts/storage/persistent-volumes/)について学ぶ。
* [CSI ボリュームクローニング](/ja/docs/concepts/storage/volume-pvc-datasource/)について学ぶ。
* [ボリュームスナップショット](/ja/docs/concepts/storage/volume-snapshots/)について学ぶ。
* このページで触れた[フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)について読む。
