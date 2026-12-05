---
title: Pod 障害ポリシーで再試行可能な障害と再試行不可能な障害を処理する
content_type: task
min-kubernetes-server-version: v1.25
weight: 60
---

{{< feature-state feature_gate_name="JobPodFailurePolicy" >}}

<!-- overview -->

このドキュメントでは、[Pod 障害ポリシー](/ja/docs/concepts/workloads/controllers/job#pod-failure-policy)を、デフォルトの [Pod バックオフ障害ポリシー](/ja/docs/concepts/workloads/controllers/job#pod-backoff-failure-policy)と組み合わせて使い、{{<glossary_tooltip text="Job" term_id="job">}} 内のコンテナレベルまたは Pod レベルの障害の処理に対する制御を改善する方法を説明します。

Pod 障害ポリシーの定義は、次のことに役立ちます:
* 不要な Pod の再試行を避けることで、計算リソースをより有効に活用できます。
* Pod の中断（{{<glossary_tooltip text="preemption" term_id="preemption" >}}、{{<glossary_tooltip text="API-initiated eviction" term_id="api-eviction" >}}、{{<glossary_tooltip text="taint" term_id="taint" >}} ベースの退去など）による Job の失敗を避けられます。

## {{% heading "prerequisites" %}}

[Job](/ja/docs/concepts/workloads/controllers/job/) の基本的な使い方にすでに慣れている必要があります。

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

## 利用シナリオ

Pod 障害ポリシーを定義する Job について、次の利用シナリオを考えます:
- [不要な Pod の再試行を避ける](#pod-failure-policy-failjob)
- [Pod の中断を無視する](#pod-failure-policy-ignore)
- [カスタム Pod コンディションに基づいて不要な Pod の再試行を避ける](#pod-failure-policy-config-issue)
- [インデックスごとに不要な Pod の再試行を避ける](#backoff-limit-per-index-failindex)

### Pod 障害ポリシーを使って不要な Pod の再試行を避ける {#pod-failure-policy-failjob}

次の例では、Pod の障害が再試行不可能なソフトウェアのバグを示している場合に、Pod 障害ポリシーを使って不要な Pod の再起動を避ける方法を学べます。

1. 次のマニフェストを確認します:

   {{% code_sample file="/controllers/job-pod-failure-policy-failjob.yaml" %}}

1. マニフェストを適用します:

   ```sh
   kubectl create -f https://k8s.io/examples/controllers/job-pod-failure-policy-failjob.yaml
   ```

1. 約30秒後、Job 全体が終了するはずです。次を実行して Job のステータスを確認します:

   ```sh
   kubectl get jobs -l job-name=job-pod-failure-policy-failjob -o yaml
   ```

   Job のステータスには、次のコンディションが表示されます:
   - `FailureTarget` コンディション: `reason` フィールドが `PodFailurePolicy` に設定され、`message` フィールドに終了に関する詳しい情報（例: `Container main for pod default/job-pod-failure-policy-failjob-8ckj8 failed with exit code 42 matching FailJob rule at index 0`）が含まれます。
     Job コントローラーは、Job が失敗とみなされると直ちにこのコンディションを追加します。
     詳しくは、[Job の Pod の終了](/ja/docs/concepts/workloads/controllers/job/#termination-of-job-pods)を参照してください。
   - `Failed` コンディション: `FailureTarget` コンディションと同じ `reason` と `message` です。Job コントローラーは、Job のすべての Pod が終了した後でこのコンディションを追加します。

   比較のために、Pod 障害ポリシーが無効な場合、Job は `backoffLimit`（6回の失敗）に達するまで再試行します。再試行には指数バックオフが使われ、`parallelism: 2` の場合、失敗はペアで発生するため、試行のたびに試行間の遅延が増えます。その結果、この例では Job が失敗するまでに少なくとも9分かかります。

#### クリーンアップ

作成した Job を削除します:

```sh
kubectl delete jobs/job-pod-failure-policy-failjob
```

クラスターは自動的に Pod をクリーンアップします。

### Pod 障害ポリシーを使って Pod の中断を無視する {#pod-failure-policy-ignore}

次の例では、Pod の中断が `.spec.backoffLimit` の上限に向けた Pod の再試行カウンターを増やさないように、Pod 障害ポリシーを使う方法を学べます。

{{< caution >}}
この例ではタイミングが重要なので、実行前に手順を読んでおくとよいでしょう。Pod の中断をトリガーするには、Pod が実行中のノードを（Pod がスケジュールされてから90秒以内に）ドレインすることが重要です。
{{< /caution >}}

1. 次のマニフェストを確認します:

   {{% code_sample file="/controllers/job-pod-failure-policy-ignore.yaml" %}}

1. マニフェストを適用します:

   ```sh
   kubectl create -f https://k8s.io/examples/controllers/job-pod-failure-policy-ignore.yaml
   ```

1. このコマンドを実行して、Pod がスケジュールされている `nodeName` を確認します:

   ```sh
   nodeName=$(kubectl get pods -l job-name=job-pod-failure-policy-ignore -o jsonpath='{.items[0].spec.nodeName}')
   ```

1. Pod が完了する前に退去させるため、ノードをドレインします（90秒以内）:

   ```sh
   kubectl drain nodes/$nodeName --ignore-daemonsets --grace-period=0
   ```

1. `.status.failed` を確認して、Job のカウンターが増えていないことをチェックします:

   ```sh
   kubectl get jobs -l job-name=job-pod-failure-policy-ignore -o yaml
   ```

1. ノードの cordon を解除します:

   ```sh
   kubectl uncordon nodes/$nodeName
   ```

Job は再開され、成功します。

比較のために、Pod 障害ポリシーが無効な場合、Pod の中断によって Job 全体が終了します（`.spec.backoffLimit` が0に設定されているため）。

#### クリーンアップ

作成した Job を削除します:

```sh
kubectl delete jobs/job-pod-failure-policy-ignore
```

クラスターは自動的に Pod をクリーンアップします。

### カスタム Pod コンディションに基づいて、Pod 障害ポリシーを使って不要な Pod の再試行を避ける {#pod-failure-policy-config-issue}

次の例では、カスタム Pod コンディションに基づいて不要な Pod の再起動を避けるために、Pod 障害ポリシーを使う方法を学べます。

{{< note >}}
以下の例は、削除された Pod が `Pending` フェーズからターミナルフェーズへ遷移することに依存するため、バージョン 1.27 以降で動作します（参照: [Pod のフェーズ](/ja/docs/concepts/workloads/pods/pod-lifecycle/#pod-phase)）。
{{< /note >}}

1. 次のマニフェストを確認します:

   {{% code_sample file="/controllers/job-pod-failure-policy-config-issue.yaml" %}}

1. マニフェストを適用します:

   ```sh
   kubectl create -f https://k8s.io/examples/controllers/job-pod-failure-policy-config-issue.yaml
   ```

   なお、イメージは存在しないため、誤って設定されています。

1. 次を実行して、Job の Pod のステータスを確認します:

   ```sh
   kubectl get pods -l job-name=job-pod-failure-policy-config-issue -o yaml
   ```

   次のような出力が表示されます:
   ```yaml
   containerStatuses:
   - image: non-existing-repo/non-existing-image:example
      ...
      state:
      waiting:
         message: Back-off pulling image "non-existing-repo/non-existing-image:example"
         reason: ImagePullBackOff
         ...
   phase: Pending
   ```

   なお、Pod は誤って設定されたイメージのプルに失敗するため、`Pending` フェーズのままになります。これは原則として一時的な問題である可能性があり、イメージがプルできるようになることもあります。しかし、この場合はイメージが存在しないため、その事実をカスタムコンディションで示します。

1. カスタムコンディションを追加します。まず、次を実行してパッチを準備します:

   ```sh
   cat <<EOF > patch.yaml
   status:
     conditions:
     - type: ConfigIssue
       status: "True"
       reason: "NonExistingImage"
       lastTransitionTime: "$(date -u +"%Y-%m-%dT%H:%M:%SZ")"
   EOF
   ```
   次に、次を実行して、Job が作成した Pod の1つを選択します:
   ```
   podName=$(kubectl get pods -l job-name=job-pod-failure-policy-config-issue -o jsonpath='{.items[0].metadata.name}')
   ```

   その後、次のコマンドを実行して、その Pod の1つにパッチを適用します:

   ```sh
   kubectl patch pod $podName --subresource=status --patch-file=patch.yaml
   ```

   正常に適用されると、次のような通知が表示されます:

   ```sh
   pod/job-pod-failure-policy-config-issue-k6pvp patched
   ```

1. 次のコマンドを実行して Pod を削除し、`Failed` フェーズへ遷移させます:

   ```sh
   kubectl delete pods/$podName
   ```

1. 次を実行して Job のステータスを確認します:

   ```sh
   kubectl get jobs -l job-name=job-pod-failure-policy-config-issue -o yaml
   ```

   Job のステータスで、`reason` フィールドが `PodFailurePolicy` と等しい Job の `Failed` コンディションを確認します。さらに、`message` フィールドには Job の終了に関するより詳しい情報（例: `Pod default/job-pod-failure-policy-config-issue-k6pvp has condition ConfigIssue matching FailJob rule at index 0`）が含まれます。

{{< note >}}
本番環境では、手順3と4はユーザーが提供するコントローラーによって自動化されるべきです。
{{< /note >}}

#### クリーンアップ

作成した Job を削除します:

```sh
kubectl delete jobs/job-pod-failure-policy-config-issue
```

クラスターは自動的に Pod をクリーンアップします。

### Pod 障害ポリシーを使ってインデックスごとに不要な Pod の再試行を避ける {#backoff-limit-per-index-failindex}

インデックスごとに不要な Pod の再起動を避けるには、_Pod 障害ポリシー_ と _インデックスごとのバックオフ上限_ の機能を使うことができます。このページのこのセクションでは、これらの機能を一緒に使う方法を説明します。

1. 次のマニフェストを確認します:

   {{% code_sample file="/controllers/job-backoff-limit-per-index-failindex.yaml" %}}

1. マニフェストを適用します:

   ```sh
   kubectl create -f https://k8s.io/examples/controllers/job-backoff-limit-per-index-failindex.yaml
   ```

1. 約15秒後、Job の Pod のステータスを確認します。次を実行することで確認できます:

   ```shell
   kubectl get pods -l job-name=job-backoff-limit-per-index-failindex -o yaml
   ```

   次のような出力が表示されます:

   ```none
   NAME                                            READY   STATUS      RESTARTS   AGE
   job-backoff-limit-per-index-failindex-0-4g4cm   0/1     Error       0          4s
   job-backoff-limit-per-index-failindex-0-fkdzq   0/1     Error       0          15s
   job-backoff-limit-per-index-failindex-1-2bgdj   0/1     Error       0          15s
   job-backoff-limit-per-index-failindex-2-vs6lt   0/1     Completed   0          11s
   job-backoff-limit-per-index-failindex-3-s7s47   0/1     Completed   0          6s
   ```

   出力には次のことが示されています:

   * インデックスの1回の再試行を許可するバックオフ上限のため、インデックス 0 の Pod が2つあります。
   * 失敗した Pod の終了コードが `FailIndex` アクションを持つ Pod 障害ポリシーに一致したため、インデックス 1 の Pod は1つだけです。

1. 次を実行して Job のステータスを確認します:

   ```sh
   kubectl get jobs -l job-name=job-backoff-limit-per-index-failindex -o yaml
   ```

   Job のステータスで、`failedIndexes` フィールドが "0,1" と表示されていることを確認します。両方のインデックスが失敗したためです。インデックス 1 は再試行されなかったため、ステータスフィールド "failed" で示される失敗した Pod の数は3と等しくなります。

#### クリーンアップ

作成した Job を削除します:

```sh
kubectl delete jobs/job-backoff-limit-per-index-failindex
```

クラスターは自動的に Pod をクリーンアップします。

## 代替手段

Job の `.spec.backoffLimit` フィールドを指定することで、[Pod バックオフ障害ポリシー](/ja/docs/concepts/workloads/controllers/job#pod-backoff-failure-policy)だけに頼ることもできます。しかし、多くの状況では、不要な Pod の再試行を避けるために `.spec.backoffLimit` に低い値を設定することと、Job が Pod の中断によって終了しないように十分に高く設定することのバランスを見つけるのは困難です。
