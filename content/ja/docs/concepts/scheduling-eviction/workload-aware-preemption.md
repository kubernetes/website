---
title: ワークロードを考慮したプリエンプション
content_type: concept
weight: 80
---

<!-- overview -->
{{< feature-state feature_gate_name="GenericWorkload">}}


{{< note >}}
v1.36では、ワークロードを考慮したプリエンプションのロジックは`WorkloadAwarePreemption`フィーチャーゲートで制御されていました。このフィーチャーゲートはv1.37で`GenericWorkload`フィーチャーゲートに統合されました。
{{< /note >}}


ワークロードを考慮したプリエンプションは、PodGroup専用に設計されたプリエンプションの仕組みを導入します。PodGroupをスケジュールできない場合、スケジューラーはプリエンプションのロジックを使って、そのPodGroupをスケジュールできるように試みます。この方法はPodGroupのスケジューリングのときにだけ使われ、対象のPodGroupに属するPodに対するデフォルトのプリエンプションの仕組みを置き換えます。

この機能が有効な場合、スケジューラーはPodGroupを1つのプリエンプション実行単位として扱い、PodGroup内の個々のPodを切り離して評価しません。グループ内の保留中のPodのための空きを作るために、クラスター全体からプリエンプションの対象を探し、他のPodGroupについてはそのDisruptionモードに従って対象として扱い、プリエンプトする方法を判断します。

この機能は[Gangスケジューリング](/docs/concepts/scheduling-eviction/gang-scheduling/)と連動し、[Workload API](/docs/concepts/workloads/workload-api/)に依存します。クラスターで[`scheduling.k8s.io/v1beta1`]{{< glossary_tooltip text="APIグループ" term_id="api-group" >}}が有効になっていることを確認してください。

<!-- body -->

## 動作の仕組み {#how-it-works}

ワークロードを考慮したプリエンプションの処理は、[デフォルトのプリエンプション](/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption)と同じ原則に従いますが、いくつか違いがあります。

1. クラスター全体を対象とする評価: プリエンプションをノードごとに評価するのではなく、スケジューラーはクラスター全体を1つの対象として評価します。プリエンプションを実行する側のPodGroupをスケジュールできるだけの空きを作るために、複数のノードにまたがる対象の集合を選びます。

2. 対象の重要度の階層: スケジューラーは、どのプリエンプション単位(個々のPodまたはPodGroup)がより重要で、プリエンプションを免れるべきかを、厳密な階層を使って判断します。
   * 優先度: 優先度が高い単位は常により重要です。
   * ワークロードの種類: 同じ優先度では、PodGroupは個々のPodより重要とみなされます。
   * グループのサイズ(PodGroupの場合): 両方の単位がPodGroupの場合、メンバーが多い(サイズが大きい)方がより重要とみなされます。
   * 開始時刻: 早く開始した単位の方がより重要です。

3. PodGroupの優先度とDisruption: スケジューラーは、PodGroupの[優先度とDisruptionモード](/docs/concepts/workloads/workload-api/disruption-and-priority/)を考慮して、プリエンプションイベントの際にそのPodGroupのPodをプリエンプトできるかどうか、またどのようにプリエンプトできるかを評価します。

4. パフォーマンスと最適性の考慮: パフォーマンス上の理由から、ワークロードを考慮したプリエンプションは、まず対象候補をすべて取り除くシミュレーションを行い、スケジューリングを1回実行します。その後、選ばれた配置に対して、できるだけ多くの対象を救済しようとします。このトレードオフにより、プリエンプションがより少なくて済む別の配置が存在しても、パフォーマンス上の理由からスケジューラーには選ばれない場合があります。

{{< note >}}
単一のPodをスケジュールする場合は、デフォルトのPodプリエンプションが適用されます。v1.36では、スケジューラーが単一のPodに対してデフォルトのプリエンプションを行い、PodGroupに属するPodをプリエンプトしようとする場合、そのPodGroupの`priority`フィールドや`disruptionMode`フィールドを尊重しませんでした。この制限はv1.37では適用されません。
{{< /note >}}

### 救済アルゴリズム {#reprieval-algorithm}

ワークロードを考慮したプリエンプションを実行する場合、スケジューラーは対象候補を取り除いてPodGroupのスケジューリングアルゴリズムを実行するシミュレーションを行います。その後、返された配置に対して、できるだけ多くの対象を救済しようとします。そのために、スケジューラーはPodGroupのスケジューリングで使われたCycleStatesを再利用します。対象候補ごとに、重要度の順に、スケジューラーは次の処理を行います。

1. 対象のPodをそのノードに戻し、プリエンプションを実行する側のPodのCycleStatesにも戻します。
2. PodGroup内の各Podについて(スケジューリングアルゴリズムと同じ順序で)、次の処理を行います。
   * 配置先候補のノードで、そのPodに対するFilterプラグインを実行します。
   * そのPodを配置先候補のノードに追加します。
   * 配置先候補のノードで、そのPodに対するReserveプラグインを実行します。

すべてのPodについてフィルタリングが成功した場合、対象のPodはそのノードに残ります。

少なくとも1つのPodについてフィルタリングが失敗した場合、対象のPodはCycleStatesとノードから取り除かれます。

どちらの場合も、スケジューラーはプリエンプションを実行する側のPodをそのノードから取り除き、そのUnreserveを呼び出します。これにより、次の救済の試行でPodGroupのスケジューリングを検証できます。その後、スケジューラーは別の対象候補について処理を続け、すべての対象候補を処理するまで繰り返します。

### CompositePodGroupに対するプリエンプション {#preemption-for-compositepodgroups}

{{< feature-state feature_gate_name="CompositePodGroup" >}}

[`CompositePodGroup`](/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup)フィーチャーゲートと`scheduling.k8s.io/v1alpha3` {{< glossary_tooltip text="APIグループ" term_id="api-group" >}}が有効な場合、ワークロードを考慮したプリエンプションは`CompositePodGroup`もサポートします。

基本となるプリエンプションの仕組みは`PodGroup`の場合と同じです。スケジューラーがルートの`CompositePodGroup`を配置するために容量を空ける必要がある場合、個々のPodではなく、グループ階層全体についてプリエンプションを評価します。

`CompositePodGroup`がプリエンプションの対象として選ばれることもあります。対象の選択処理は、`CompositePodGroup`を考慮して次のように調整されます。

1. 対象の重要度の階層:
   - `CompositePodGroup`は、同じ優先度の単独の`PodGroup`より重要とみなされます。
   - 同じ優先度の2つの`CompositePodGroup`では、メンバーが多い(サイズが大きい)方がより重要とみなされます。

2. Disruptionモード: `PodGroup`と同様に、`CompositePodGroup`は[Disruptionモード](/docs/concepts/workloads/workload-api/disruption-and-priority/)を指定し、プリエンプションの際に子グループをどのように扱うかを決めます。

ワークロードを考慮したプリエンプションに加えて、`CompositePodGroup`は、PodのスケジューリングサイクルにおけるデフォルトのPodプリエンプションによっても、`PodGroup`やPodと並んでプリエンプションの対象として選ばれることがあります。デフォルトのPodプリエンプションは、ワークロードを考慮したプリエンプションと対象の重要度の階層のロジックを共有し、`CompositePodGroup`の`disruptionMode`フィールドを尊重します。

## {{% heading "whatsnext" %}}

* [PodグループのDisruptionと優先度](/docs/concepts/workloads/workload-api/disruption-and-priority/)について詳しく学ぶ。
* [Workload API](/docs/concepts/workloads/workload-api/)について学ぶ。
* [Gangスケジューリング](/docs/concepts/scheduling-eviction/gang-scheduling/)について詳しく読む。
