---
title: ボリュームポピュレーターとデータソース
content_type: concept
weight: 71
---

<!-- overview -->

このドキュメントでは、Kubernetesにおける*ボリュームポピュレーター*と*データソース*について説明します。
[永続ボリューム](/docs/concepts/storage/persistent-volumes/)について理解していることを推奨します。

<!-- body -->

{{< glossary_tooltip text="PersistentVolumeClaim" term_id="persistent-volume-claim" >}}を作成すると、Kubernetesがそれに対してプロビジョニングするボリュームは、通常は空の状態で始まります。
*データソース*を使用すると、代わりに、既存のデータがあらかじめ投入された状態で新しいボリュームを作成するよう要求できます。
*ボリュームポピュレーター*は、PersistentVolumeClaimが参照するデータソースに基づいて、データの投入を実行するコントローラーです。

Kubernetesは、[既存のボリュームを複製する](/docs/concepts/storage/volume-pvc-datasource/)データソースと、[ボリュームスナップショットを復元する](/docs/concepts/storage/volume-snapshots/)データソースを、組み込みの機能としてサポートしています。
カスタムボリュームポピュレーターは、この仕組みを拡張するものです。
データソースはカスタムリソース、つまり{{< glossary_tooltip text="CustomResourceDefinition" term_id="CustomResourceDefinition" >}}によって型が定義されたオブジェクトです。
ポピュレーターコントローラーは、そのようなリソースを参照するPersistentVolumeClaimを監視し、そのリソースから新しいボリュームにデータを投入します。

## ボリュームポピュレーターとデータソース {#volume-populators-and-data-sources}

{{< feature-state for_k8s_version="v1.24" state="beta" >}}

Kubernetesはカスタムボリュームポピュレーターをサポートしています。
カスタムボリュームポピュレーターを使用するには、kube-apiserverとkube-controller-managerで`AnyVolumeDataSource`[フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)を有効にする必要があります。

ボリュームポピュレーターは、`dataSourceRef`というPVCのspecフィールドを利用します。
別のPersistentVolumeClaimまたはVolumeSnapshotへの参照のみを含められる`dataSource`フィールドとは異なり、`dataSourceRef`フィールドには同じNamespace内の任意のオブジェクトへの参照を含めることができます。
ただし、PVC以外のコアオブジェクトは除きます。
フィーチャーゲートが有効になっているクラスターでは、`dataSource`よりも`dataSourceRef`の使用が推奨されます。

## データソース参照 {#data-source-references}

`dataSourceRef`フィールドは、`dataSource`フィールドとほぼ同じように動作します。
一方のフィールドだけが指定された場合、APIサーバーは両方のフィールドに同じ値を設定します。
どちらのフィールドも、PVCの作成後には変更できません。
2つのフィールドに異なる値を指定しようとすると、バリデーションエラーになります。
そのため、2つのフィールドの内容は常に同じです。

`dataSourceRef`フィールドと`dataSource`フィールドには、ユーザーが注意すべき違いが2つあります:

* `dataSource`フィールドは無効な値を(フィールドが空であるかのように)無視するが、`dataSourceRef`フィールドは値を無視せず、無効な値が使用されるとエラーになる。
  無効な値とは、PVCを除くすべてのコアオブジェクト(apiGroupを持たないオブジェクト)のことです。
* `dataSourceRef`フィールドにはさまざまな種類のオブジェクトを含めることができるが、`dataSource`フィールドはPVCとVolumeSnapshotのみを許可する。

`CrossNamespaceVolumeDataSource`機能が有効になっている場合は、さらに次の違いがあります:

* `dataSource`フィールドはローカルのオブジェクトのみを許可するが、`dataSourceRef`フィールドは任意のNamespaceのオブジェクトを許可する。
* Namespaceが指定された場合、`dataSource`と`dataSourceRef`は同期されない。

フィーチャーゲートが有効になっているクラスターでは常に`dataSourceRef`を使用し、有効になっていないクラスターでは`dataSource`を使用してください。
どのような場合でも、両方のフィールドを確認する必要はありません。
わずかに異なるセマンティクスを持つ値が重複して存在するのは、後方互換性のためだけです。
特に、2つのフィールドが同じであるため、古いコントローラーと新しいコントローラーが混在していても相互に連携できます。

### ボリュームポピュレーターの使用 {#using-volume-populators}

ボリュームポピュレーターは、空ではないボリュームを作成できる{{< glossary_tooltip text="コントローラー" term_id="controller" >}}であり、ボリュームの内容はカスタムリソースによって決まります。
ユーザーは、`dataSourceRef`フィールドでカスタムリソースを参照することで、データが投入されたボリュームを作成します:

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

ボリュームポピュレーターは外部コンポーネントであるため、必要なコンポーネントがすべて正しくインストールされていない場合、ボリュームポピュレーターを使用するPVCの作成は失敗することがあります。
外部コントローラーは、PVCに関するEventを生成して作成状況に関するフィードバックを提供するべきです。
これには、何らかのコンポーネントが不足しているためにPVCを作成できない場合の警告も含まれます。

アルファ版の[volume data source validator](https://github.com/kubernetes-csi/volume-data-source-validator)コントローラーをクラスターにインストールできます。
このコントローラーは、その種類のデータソースを処理するポピュレーターが登録されていない場合に、PVCに関する警告のEventを生成します。
PVCに適したポピュレーターがインストールされている場合は、ボリュームの作成やその過程で発生した問題に関するEventを報告するのは、そのポピュレーターコントローラーの役割です。

## Namespace間のデータソース {#cross-namespace-data-sources}

{{< feature-state for_k8s_version="v1.26" state="alpha" >}}

Kubernetesは、Namespace間のボリュームデータソースをサポートしています。
Namespace間のボリュームデータソースを使用するには、kube-apiserverとkube-controller-managerで`AnyVolumeDataSource`と`CrossNamespaceVolumeDataSource`の[フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)を有効にする必要があります。
また、csi-provisionerでも`CrossNamespaceVolumeDataSource`フィーチャーゲートを有効にする必要があります。

`CrossNamespaceVolumeDataSource`フィーチャーゲートを有効にすると、dataSourceRefフィールドにNamespaceを指定できるようになります。

{{< note >}}
ボリュームデータソースにNamespaceを指定すると、Kubernetesは参照を受け入れる前に、参照先のNamespaceにReferenceGrantがあるかどうかを確認します。
ReferenceGrantは、`gateway.networking.k8s.io`拡張APIの一部です。
詳細については、Gateway APIドキュメントの[ReferenceGrant](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/)を参照してください。
つまり、この仕組みを使用する前に、少なくともGateway APIのReferenceGrantでKubernetesクラスターを拡張しておく必要があります。
{{< /note >}}

### Namespace間のボリュームデータソースの使用 {#using-a-cross-namespace-volume-data-source}

{{< feature-state for_k8s_version="v1.26" state="alpha" >}}

Namespaceの所有者が参照を受け入れられるように、ReferenceGrantを作成します。
`dataSourceRef`フィールドでNamespace間のボリュームデータソースを指定することで、データが投入されたボリュームを定義します。
ソースとなるNamespaceには、有効なReferenceGrantがすでに存在している必要があります:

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

* [永続ボリューム](/docs/concepts/storage/persistent-volumes/)について学ぶ
* [CSIボリュームの複製](/docs/concepts/storage/volume-pvc-datasource/)について学ぶ
* [ボリュームのスナップショット](/docs/concepts/storage/volume-snapshots/)について学ぶ
* このページで言及した[フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)について読む
