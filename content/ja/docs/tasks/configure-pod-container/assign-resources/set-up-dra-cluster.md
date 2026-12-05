---
title: "クラスターにDRAをセットアップする"
content_type: task
min-kubernetes-server-version: v1.34
weight: 10
---
{{< feature-state feature_gate_name="DynamicResourceAllocation" >}}

<!-- overview -->

このページでは、APIグループの有効化とデバイスクラスの設定によって、Kubernetesクラスターで _Dynamic Resource Allocation(DRA)_ を構成する方法を示します。
これらの手順は、クラスター管理者向けです。

<!-- body -->

## DRAについて {#about-dra}

{{< glossary_definition term_id="dra" length="all" >}}

DRAの仕組みと、{{< glossary_tooltip text="DeviceClass" term_id="deviceclass" >}}、{{< glossary_tooltip text="ResourceClaim" term_id="resourceclaim" >}}、{{< glossary_tooltip text="ResourceClaimTemplate" term_id="resourceclaimtemplate" >}}などのDRAの用語を理解していることを確認してください。
詳細については、[Dynamic Resource Allocation(DRA)](/docs/concepts/resource-management/dynamic-resource-allocation/)を参照してください。

<!-- prerequisites -->

## {{% heading "prerequisites" %}}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

* デバイスをクラスターに直接または間接的に接続してください。
  ドライバーに関する問題が発生する可能性を避けるため、クラスターのDRA機能をセットアップしてからドライバーをインストールしてください。

<!-- steps -->

## オプション: 追加のDRA APIグループを有効にする {#enable-dra}

Kubernetesでは、DRA全体としては安定した機能ですが、その一部にはアルファ版またはベータ版のものが残っている場合があります。
まだ安定していないDRAの機能を使用したい場合、その機能が専用のAPI kindに依存しているときは、対応するアルファ版またはベータ版のAPIグループを有効にする必要があります。

一部の古いDRAドライバーやワークロードでは、Kubernetes 1.30のv1beta1 API、またはKubernetes 1.32のv1beta2 APIが引き続き必要な場合があります。
これらのサポートが必要な場合に限り、次の{{< glossary_tooltip text="APIグループ" term_id="api-group" >}}を有効にします:

    * `resource.k8s.io/v1beta1`
    * `resource.k8s.io/v1beta2`

個別のAPIタイプを持つアルファ機能には、次が必要です:

   * `resource.k8s.io/v1alpha3`

詳細については、[APIグループの有効化と無効化](/docs/reference/using-api/#enabling-or-disabling)を参照してください。

## DRAが有効であることを確認する {#verify}

クラスターが正しく構成されていることを確認するには、DeviceClassの一覧取得を試します:

```shell
kubectl get deviceclasses
```
コンポーネントの構成が正しい場合、出力は次のようになります:

```
No resources found
```

DRAが正しく構成されていない場合、前述のコマンドの出力は次のようになります:

```
error: the server doesn't have a resource type "deviceclasses"
```

たとえば、これは`resource.k8s.io` APIグループが無効になっている場合に発生することがあります。
同様の確認は、アルファ版またはベータ版のトップレベルの型にも適用されます。

次のトラブルシューティング手順を試してください:

1. `kube-apiserver`コンポーネントを再構成して再起動します。

1. Podから`.spec.resourceClaims`フィールド全体が削除される場合、またはResourceClaimを考慮せずにPodがスケジュールされる場合は、kube-apiserver、kube-controller-manager、kube-scheduler、kubeletで`DynamicResourceAllocation`[フィーチャーゲート](/docs/reference/command-line-tools-reference/feature-gates/)がオフになっていないことを確認します。

## デバイスドライバーをインストールする {#install-drivers}

クラスターでDRAを有効にした後、接続したデバイスのドライバーをインストールできます。
手順については、デバイスの所有者、またはデバイスドライバーを保守しているプロジェクトのドキュメントを確認してください。
インストールするドライバーは、DRAと互換性がある必要があります。

インストールしたドライバーが期待どおりに動作していることを確認するには、クラスター内のResourceSliceを一覧表示します:

```shell
kubectl get resourceslices
```
出力は次のようになります:

```
NAME                                                  NODE                DRIVER               POOL                             AGE
00000-driver.example.com-cluster-1-node-1-abcde      cluster-1-node-1    driver.example.com   cluster-1-device-pool-1-r1gc     7s
00000-driver.example.com-cluster-1-node-2-fghij      cluster-1-node-2    driver.example.com   cluster-1-device-pool-2-446z     8s
```

次のトラブルシューティング手順を試してください:

1. DRAドライバーの正常性を確認し、ログ出力でResourceSliceの公開に関するエラーメッセージを探します。
   ドライバーのベンダーは、インストールとトラブルシューティングに関する追加の手順を示している場合があります。

## DeviceClassを作成する {#create-deviceclasses}

{{< glossary_tooltip text="DeviceClass" term_id="deviceclass" >}}を作成することで、アプリケーション運用者がワークロード内で要求できるデバイスのカテゴリーを定義できます。
一部のデバイスドライバー提供者は、ドライバーのインストール中にDeviceClassを作成するよう指示する場合もあります。

ドライバーが公開するResourceSliceには、ドライバーが管理する容量、メタデータ、属性などのデバイスに関する情報が含まれます。
DeviceClassでは、プロパティで絞り込むために{{< glossary_tooltip term_id="cel" >}}を使用することができます。
これにより、ワークロード運用者がデバイスを見つけやすくなります。

1.  CEL式を使用してDeviceClassで選択できるデバイスプロパティを見つけるには、ResourceSliceの仕様を取得します:

    ```shell
    kubectl get resourceslice <resourceslice-name> -o yaml
    ```
    出力は次のようになります:

    ```yaml
    apiVersion: resource.k8s.io/v1
    kind: ResourceSlice
    # lines omitted for clarity
    spec:
      devices:
      - attributes:
          type:
            string: gpu
        capacity:
          memory:
            value: 64Gi
        name: gpu-0
      - attributes:
          type:
            string: gpu
        capacity:
          memory:
            value: 64Gi
        name: gpu-1
      driver: driver.example.com
      nodeName: cluster-1-node-1
    # lines omitted for clarity
    ```
    利用可能なプロパティと値については、ドライバー提供者のドキュメントも確認できます。

1.  `driver.example.com`デバイスドライバーによって管理された任意のデバイスを選択する、次のDeviceClassマニフェストの例を確認します:

    {{% code_sample file="dra/deviceclass.yaml" %}}

1.  クラスターにDeviceClassを作成します:

    ```shell
    kubectl apply -f https://k8s.io/examples/dra/deviceclass.yaml
    ```

## クリーンアップ {#clean-up}

このタスクで作成したDeviceClassを削除するには、次のコマンドを実行します:

```shell
kubectl delete -f https://k8s.io/examples/dra/deviceclass.yaml
```

## {{% heading "whatsnext" %}}

* [DRAについてさらに学ぶ](/docs/concepts/resource-management/dynamic-resource-allocation/)
* [DRAを使用してワークロードにデバイスを割り当てる](/docs/tasks/configure-pod-container/assign-resources/allocate-devices-dra)
