---
title: Deployment の水平方向の手動スケーリング
content_type: task
weight: 15
---

<!-- overview -->

このページでは、レプリカ数を変更することで、Deployment を手動で水平方向にスケーリングする方法を説明します。
手動スケーリングでは、実行中の Pod の数を直接制御できるため、予測可能な負荷の変化やコスト管理に対応できます。

これは、レプリカ数を同じに保ちながら各 Pod が使えるリソースの量を調整する _垂直スケーリング_ とは異なります。

## {{% heading "objectives" %}}

- より多くのトラフィックを処理するために Deployment をスケールアップする。
- リソースを節約するために Deployment をスケールダウンする。
- ワークロードを一時停止するために Deployment をゼロにスケールする。
- 手動スケーリングと HorizontalPodAutoscaler のどちらを使うべきかを理解する。

## {{% heading "prerequisites" %}}

{{< include "task-tutorial-prereqs.md" >}}

既存の Deployment が必要です。ない場合で、単に練習したいだけなら、[Deployment を使ってステートレスなアプリケーションを実行する](/ja/docs/tasks/run-application/run-stateless-application-deployment/) の nginx Deployment を作成できます:

```shell
kubectl apply -f https://k8s.io/examples/application/deployment.yaml
```

Deployment が2つの Pod を実行していることを確認します:

```shell
kubectl get deployment nginx-deployment
```

出力は次のようになります:

```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   2/2     2            2           10s
```

<!-- steps -->

## Deployment をスケールアップする

既存の Deployment のレプリカ数を変更する方法はいくつかあります。

### `kubectl scale` を使ってスケールアップする


`kubectl scale` を使ってレプリカ数を設定します:

```shell
kubectl scale deployment/nginx-deployment --replicas=4
```

出力は次のようになります:

```
deployment.apps/nginx-deployment scaled
```

Deployment に4つの Pod があることを確認します:

```shell
kubectl get deployment nginx-deployment
```

出力は次のようになります:

```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   4/4     4            4           1m
```

### `kubectl apply` を使った宣言的なスケーリング

命令的なコマンドを実行する代わりに、マニフェストファイルを更新して適用することもできます。このアプローチは、バージョン管理された設定のワークフローによく合います。

現在の Deployment の設定をローカルファイルに保存します:

```shell
kubectl get deployment nginx-deployment -o yaml > /tmp/nginx-deployment.yaml
```

`/tmp/nginx-deployment.yaml` を編集し、`.spec.replicas` を `4` に変更します。

適用する前に、ローカルの変更をクラスターの状態と比較します:

```shell
kubectl diff -f /tmp/nginx-deployment.yaml
```

編集したマニフェストを適用します:

```shell
kubectl apply -f /tmp/nginx-deployment.yaml
```

## Deployment をスケールダウンする

Pod の数を減らすには、`--replicas` をより小さい値に設定します:

```shell
kubectl scale deployment/nginx-deployment --replicas=2
```

Kubernetes は、各 Pod の `terminationGracePeriodSeconds` 設定を尊重しながら、余分な Pod をグレースフルに終了します。

Deployment に2つの Pod があることを確認します:

```shell
kubectl get pods -l app=nginx
```

出力は次のようになります:

```
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-66b6c48dd5-7gl6h   1/1     Running   0          2m
nginx-deployment-66b6c48dd5-v8mkd   1/1     Running   0          2m
```

## ゼロへのスケーリング

Deployment 自体を削除することなくワークロードを一時的に停止するために、Deployment をゼロにスケールできます:

```shell
kubectl scale deployment/nginx-deployment --replicas=0
```

Pod が実行されていないことを確認します:

```shell
kubectl get deployment nginx-deployment
```

出力は次のようになります:

```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   0/0     0            0           5m
```

{{< note >}}
ゼロへのスケーリングは、すべての Pod を取り除きますが、Deployment とその ReplicaSet は保持します。`--replicas` を正の数に設定すれば、いつでもスケールアップして戻せます。
{{< /note >}}

ゼロへのスケーリングの一般的なユースケースは次のとおりです:

- リソースを節約するためにワークロードを一時的に停止する
- デバッグやメンテナンスの時間帯
- 開発環境やステージング環境でのコスト管理

## レプリカ数を変更する他の方法

`kubectl scale` の他に、`kubectl edit` や `kubectl patch` でも `.spec.replicas` を変更できます。

### `kubectl edit` を使ってスケールする

```shell
kubectl edit deployment nginx-deployment
```

エディターで `.spec.replicas` フィールドを変更し、保存して終了します。

### `kubectl patch` を使ってスケールする

strategic merge patch で `.spec.replicas` を更新できます:

```shell
kubectl patch deployment nginx-deployment -p '{"spec":{"replicas":4}}'
```

スクリプト用途には、前提条件のテストを伴う JSON patch を使います。次のコマンドは、現在の数が2の場合にのみ、レプリカ数を4に設定します:

```shell
kubectl patch deployment nginx-deployment --type=json -p='[
  {"op": "test", "path": "/spec/replicas", "value": 2},
  {"op": "replace", "path": "/spec/replicas", "value": 4}
]'
```

`test` 操作により、現在の値が一致しなければパッチは失敗します。これにより、複数の人やスクリプトが同じ Deployment を変更する際の意図しない変更を防げます。

## 手動スケーリングと自動スケーリングの使い分け

| 観点 | 手動スケーリング | 自動スケーリング（HPA） |
|--------|---------------|------------------------|
| 適している場合 | 予測可能、スケジュール済み、または一度きりの負荷の変化 | 変動する、または予測不可能な需要 |
| 仕組み | `.spec.replicas` を直接設定する | HPA が観測されたメトリクスに基づいてレプリカを調整する |
| 応答時間 | コマンドを実行すると即時 | 短い遅延を伴ってメトリクスに反応する |
| メトリクスの認識 | なし — レプリカ数は自分で決める | CPU、メモリ、またはカスタムメトリクスを監視する |
| メンテナンス | 調整には手動の介入が必要 | 設定後は自律的に動作する |

{{< caution >}}
HorizontalPodAutoscaler が Deployment を管理している場合は、レプリカを手動で設定しないでください。
HPA はレプリカ数を継続的に調整し、手動の変更を上書きします。
{{< /caution >}}

## {{% heading "cleanup" %}}

Deployment を削除します:

```shell
kubectl delete deployment nginx-deployment
```

## {{% heading "whatsnext" %}}

- [Deployment](/ja/docs/concepts/workloads/controllers/deployment/) についてさらに学ぶ。
- [水平 Pod オートスケーリング](/ja/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/) を実際に試す。
- [StatefulSet をスケールする](/ja/docs/tasks/run-application/scale-stateful-set/)方法を学ぶ。
- [リソースの管理](/ja/docs/concepts/cluster-administration/manage-deployment/) について読む。
