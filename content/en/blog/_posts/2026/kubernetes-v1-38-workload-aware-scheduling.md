---
layout: blog
title: "Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta"
draft: true
slug: kubernetes-v1-38-workload-aware-scheduling
author: >
  Antoni Zawodny (Google),
  Dominik Marciński (Google),
  Heba Elayoty (Microsoft),
  Maciej Wyrzuc (Google),
  Matt Matejczyk (Google)
---

<!--
  Notes for reviewers (remove before publication):
  * Shared sections: the introduction, "Workload-aware scheduling in v1.38 at a glance",
    "What's next?", "Getting started" and "Learn more".
  * Area sections are self-contained and owned by the respective KEP owners:
    gang scheduling (KEP-4671), workload-aware preemption (KEP-5710),
    topology-aware scheduling (KEP-5732), the CompositePodGroup API (KEP-6012)
    and the controller integration APIs (KEP-6089, KEP-5547, KEP-6276).
    Please propose changes to your area in dedicated commits.
  * Shared sections link to the area sections only through the explicit heading IDs
    {#gang-scheduling}, {#workload-aware-preemption}, {#topology-aware-scheduling},
    {#compositepodgroup-api}, {#controller-integration-apis}, {#job-integration}
    and {#deployment-integration}.
    Keep those IDs if you rename a heading.
-->

AI/ML training, batch processing and other distributed workloads need the scheduler
to treat a group of Pods as one unit:
place all of it or none of it, keep it close together on the network,
and preempt it as a whole rather than Pod by Pod.
Since Kubernetes v1.35, the Workload-Aware Scheduling (WAS) effort has been building
these capabilities into `kube-scheduler`, one release at a time.

In Kubernetes v1.38, topology-aware scheduling and the CompositePodGroup API graduate to Beta.
They join gang scheduling and workload-aware preemption, which got there in v1.37,
so for the first time the entire WAS core is in Beta.
Workload controllers get a common language for these features, too:
the building blocks they embed in their own APIs graduate alongside the core,
so gang scheduling or a topology constraint looks the same on a Job, a Deployment,
or any other workload whose controller adopts them.
The Job integration built on them is Beta, and the Deployment integration debuts in Alpha.

This release is less about new concepts and more about making the existing ones dependable.
`kube-apiserver` and `kube-scheduler` now enforce the same consistency rules at every level of a workload,
scheduling failures are reported on the objects you would check first,
preemption prefers cheaper victims,
and topology-aware scheduling stays fast in large clusters because it no longer evaluates every possible placement.

## Workload-aware scheduling in v1.38 at a glance {#was-core}

| Area | KEP | Stage in v1.38 | Feature gate | Change since v1.37 |
| --- | --- | --- | --- | --- |
| [Gang scheduling, Workload and PodGroup APIs](#gang-scheduling) | [KEP-4671](https://www.kubernetes.dev/resources/keps/4671/) | Beta | `GenericWorkload` | Stays in Beta |
| [Workload-aware preemption](#workload-aware-preemption) | [KEP-5710](https://www.kubernetes.dev/resources/keps/5710/) | Beta | `GenericWorkload` | Stays in Beta; the PodGroup `preemptionPolicy` field joins the Beta |
| [Topology-aware scheduling](#topology-aware-scheduling) | [KEP-5732](https://www.kubernetes.dev/resources/keps/5732/) | Beta | `TopologyAwareWorkloadScheduling` | Graduates from Alpha |
| [CompositePodGroup API](#compositepodgroup-api) | [KEP-6012](https://www.kubernetes.dev/resources/keps/6012/) | Beta | `CompositePodGroup` | Graduates from Alpha; now served in `v1beta1` |
| [Controller integration APIs](#controller-integration-apis) | [KEP-6089](https://www.kubernetes.dev/resources/keps/6089/) | Beta | None of its own | Graduates from Alpha; building blocks move to `scheduling.k8s.io/v1` |
| [Job controller integration](#job-integration) | [KEP-5547](https://www.kubernetes.dev/resources/keps/5547/) | Beta | `WorkloadWithJob` | Graduates from Alpha |
| [Deployment controller integration](#deployment-integration) | [KEP-6276](https://www.kubernetes.dev/resources/keps/6276/) | Alpha | `WorkloadWithDeployment` | New in v1.38 |

All of these feature gates are disabled by default, and so is the `scheduling.k8s.io/v1beta1` API group;
[Getting started](#getting-started) lists what to enable.

The plan for this release originally included graduating the Workload and PodGroup APIs,
gang scheduling and workload-aware preemption to General Availability (GA).
With work on preemption still in progress, they stay in Beta for one more release,
and GA is now targeted for v1.39.

If you tried any of these features in v1.37, each area section below ends with
the behavior changes to check before you upgrade.

## Gang scheduling and the Workload and PodGroup APIs {#gang-scheduling}

<!-- Area section owned by the KEP-4671 owners. -->

The Workload and PodGroup APIs, together with gang scheduling, remain in Beta in v1.38.
Most of the work in this release went into the extension point that gang scheduling is built on,
and into making it obvious why a group is not being scheduled.

### `PlacementFeasible` is now a configurable extension point

During a [PodGroup scheduling cycle](/docs/concepts/scheduling-eviction/podgroup-scheduling/),
`kube-scheduler` evaluates the Pods of a PodGroup one by one against a single snapshot of the cluster.
After each Pod, `PlacementFeasible` plugins check whether the PodGroup meets its requirements,
or can still meet them, so the scheduler can give up early when it can't.
The `GangScheduling` plugin uses this to enforce `minCount`.
For a CompositePodGroup, the same check runs after each of its child groups is evaluated,
which is how `GangScheduling` enforces `minGroupCount`.

Starting with v1.38, you can configure `placementFeasible` in
[`KubeSchedulerConfiguration`](/docs/reference/scheduling/config/#extension-points)
like any other extension point, so out-of-tree plugins can add their own feasibility rules for PodGroups.
Because it now covers what gang scheduling previously used `Permit` for,
the `GangScheduling` plugin no longer implements `Permit`;
it works only through `PreEnqueue` and `PlacementFeasible`.

### Clearer reasons when a group cannot be scheduled

When a PodGroup fails as a whole, its Pods no longer repeat the group's failure details.
Their `PodScheduled` condition just points at the group
(`parent pod group "training-workers" is unschedulable`),
and the details are reported once, in the `PodGroupInitiallyScheduled` condition of the PodGroup.
For a gang that can't reach its `minCount`, that condition now says how close the gang got:
how many Pods were scheduled, how many were found unschedulable, and how many weren't evaluated yet.

A new `PodGroupError` reason separates configuration problems from capacity problems.
If the Pods of a group don't all use the same `schedulerName`,
or don't match the group's `priority` or `preemptionPolicy`,
the scheduler reports `PodGroupError` on the PodGroup instead of trying to schedule it.

### A note for controller authors

`kube-scheduler` identifies a PodGroup by its namespace and name.
If a controller replaces a PodGroup with a new one that has the same name but a different scheduling policy,
Pods can be placed according to the wrong policy.
Use a new name for every runtime PodGroup instance, for example by deriving it from the UID of the owning object.

### Metrics {#gang-scheduling-metrics}

The PodGroup scheduling and queue metrics now distinguish between PodGroups and CompositePodGroups:

* `scheduler_podgroup_schedule_attempts_total`, `scheduler_podgroup_scheduling_attempt_duration_seconds`
  and `scheduler_podgroup_scheduling_algorithm_duration_seconds` have a new `entity` label
  (`podgroup` or `compositepodgroup`).
  `scheduler_podgroup_scheduling_algorithm_duration_seconds` also gains a `profile` label.
* The `type` label of `scheduler_queued_entities` and `scheduler_queue_incoming_entities_total`
  is renamed to `entity` (`pod`, `podgroup` or `compositepodgroup`).

**Other improvements:**

* Once `PodGroupInitiallyScheduled` is `True`, it stays `True`:
  a race that could flip it back to `False` is fixed.
* Optimizations of the scheduling queue for PodGroups that are still waiting for their Pods to be created.
* If a PodGroup is deleted and recreated under the same name while the scheduler's watch is interrupted,
  the scheduler now treats it as a new object instead of an update of the old one.

**Upgrading from v1.37:**

* If a custom `KubeSchedulerConfiguration` lists `GangScheduling` under `plugins.permit.enabled`,
  remove that entry before upgrading; otherwise `kube-scheduler` fails to start.
* Update dashboards and alerts that filter `scheduler_queued_entities` or
  `scheduler_queue_incoming_entities_total` by the `type` label; the label is now called `entity`.

## Workload-aware preemption {#workload-aware-preemption}

<!-- Area section owned by the KEP-5710 owners. -->

Workload-aware preemption lets `kube-scheduler` evict lower-priority Pods and groups
across many nodes at once to make room for a whole PodGroup,
while honoring the `disruptionMode` of the groups it preempts.
It remains in Beta in v1.38 as part of the `GenericWorkload` feature gate,
and it got considerably better at choosing what to preempt.

### Victim-aware node ranking

To find room for a preemptor PodGroup, the scheduler simulates removing all potential victims,
runs the PodGroup scheduling algorithm once, and then reprieves as many victims as it can.
Until now, all nodes looked equally empty during that simulated pass,
so the Pods of the preemptor could scatter across nodes with expensive victims
even when free nodes, or nodes already being cleared for the same group, were available.

In v1.38, the `DefaultPreemption` plugin ranks candidate nodes by preemption cost during that pass,
before filtering and scoring is performed for each Pod of the group.
When a Pod of the group is tentatively placed on a node, all potential victims on that node become *condemned*.
This simplification keeps ranking fast, but a condemned victim can still be reprieved at the end.
The ranking works as follows:

1. Nodes that need no additional evictions rank best.
   These are nodes without potential victims, and nodes whose victims were already condemned
   by earlier Pods of the same group (for example, the remaining nodes of a multi-node victim group
   with the `all` disruption mode).
2. Other nodes are ordered by preemption cost: fewer PodDisruptionBudget violations first,
   lower-priority victims first, then fewer of them at each priority level,
   and finally less important victim types (individual Pods before PodGroups with mode `all`,
   PodGroups before CompositePodGroups, smaller groups before larger ones).
3. Score plugins only break ties between feasible nodes within the best available rank.
4. Ranks are recomputed for each Pod of the group,
   so later Pods take into account the victims condemned by earlier ones.

As a result, the scheduler packs the preemptor onto free nodes and already-disrupted victim groups first,
minimizing unnecessary evictions across the rest of the cluster.
To track condemned victims, `DefaultPreemption` now also implements the `Reserve` extension point,
which is enabled by default when the `GenericWorkload` feature gate is enabled.

### Group-level preemption policy joins the Beta

In v1.37, PodGroups, CompositePodGroups and Workload templates gained a `preemptionPolicy` field,
gated by the separate Alpha `PodGroupPreemptionPolicy` feature gate.
In v1.38 that feature gate is removed, and the field is part of the Beta API,
gated by `GenericWorkload` (and by `CompositePodGroup` for CompositePodGroups).

The field works like `preemptionPolicy` on Pods: when a PodGroup or
CompositePodGroup is created and the field is omitted,
the priority admission controller fills it in from the group's PriorityClass
or from the global default class.
It is authoritative for the whole group.
A PodGroup with `preemptionPolicy: Never` never triggers workload-aware preemption,
and every Pod in the group must use the same policy as the group:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority-nonpreempting
value: 1000000
preemptionPolicy: Never
---
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: analytics-workers
spec:
  priorityClassName: high-priority-nonpreempting
  # preemptionPolicy: Never is filled in from the PriorityClass.
  schedulingPolicy:
    gang:
      minCount: 8
```

Two consistency rules come with it:

* `kube-apiserver` rejects newly created Workloads whose templates don't all share
  the same `preemptionPolicy`, as it already did for `priorityClassName` and `priority`.
* `kube-scheduler` doesn't schedule a PodGroup whose Pods don't match its `preemptionPolicy`,
  and reports the mismatch with the `PodGroupError` reason.

PodGroups created in v1.37 without `preemptionPolicy` keep working:
for them, the scheduler falls back to the previous behavior,
which requires all Pods in the group to share the same `preemptionPolicy` and uses it for the group.

### Metrics

Workload-aware preemption metrics now tell PodGroup and CompositePodGroup
preemptors apart, and report what kind of victims were evicted:

* `scheduler_workload_preemption_attempts_total` and `scheduler_workload_preemption_victims`
  have a new `preemptor` label (`podgroup` or `compositepodgroup`).
* `scheduler_preemption_evaluation_duration_seconds` now reports CompositePodGroup preemptors
  as `compositepodgroup`.
* `scheduler_preemption_workload_disruptions` has a new `victim` label. A disruption is either
  a whole group evicted with the `all` disruption mode (`victim` is `podgroup` or
  `compositepodgroup`, the type of its topmost `all` group), or a single Pod evicted on
  its own (`victim="pod"`).
* `scheduler_framework_extension_point_duration_seconds` reports the time spent ranking
  nodes during preemption under `extension_point="RankNodes"`.

**Other improvements:**

* The `all` disruption mode now requires the `gang` scheduling policy:
  `kube-apiserver` rejects new PodGroups, CompositePodGroups and Workload templates
  that combine `all` with the `basic` policy. Existing objects can still be updated.
* A Pod of a group with the `single` disruption mode is evicted on its own,
  so when choosing victims, the scheduler now ranks it like a standalone Pod of the same priority.
  Previously, such Pods were needlessly treated as more important than standalone Pods of the same priority,
  which were therefore evicted first.
* Fixed nomination handling for PodGroups: stale `nominatedNodeName` values of failed or
  unplaced PodGroup Pods are cleared, and so are the nominations of lower-priority
  Pods on the nodes nominated for a preempting PodGroup.
* At startup, `kube-scheduler` logs an error for every enabled `PostFilter` plugin
  that is not also enabled at `PodGroupPostFilter`, because such plugins never run for Pods of a PodGroup.

**Upgrading from v1.37:**

* Remove `PodGroupPreemptionPolicy` from the `--feature-gates` flags;
  Kubernetes components refuse to start when they are given an unrecognized feature gate.
* New Workloads must use the same `preemptionPolicy` in all templates;
  a mix of set and unset values is rejected as well.
* New PodGroups, CompositePodGroups and Workload templates can no longer combine
  the `all` disruption mode with the `basic` scheduling policy.
* If a custom `KubeSchedulerConfiguration` disables `DefaultPreemption` at the `Reserve` extension point,
  workload-aware preemption falls back to unranked node selection.
* Adapt dashboards to reflect changes in workload-aware preemption metrics.

## Topology-aware scheduling {#topology-aware-scheduling}

<!-- Area section owned by the KEP-5732 owners. -->

Topology-aware scheduling (TAS) keeps the Pods of a group within a single topology domain,
such as a rack or a zone, which matters for distributed training
and other workloads that are sensitive to network latency between their Pods.
You request it with a topology constraint on a PodGroup, or on its template in a Workload:

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: training-workers
spec:
  schedulingPolicy:
    gang:
      minCount: 8
  schedulingConstraints:
    topology:
    - key: topology.example.com/rack
```

For such a group, `kube-scheduler` generates candidate placements, one for each value of the rack label,
checks whether the group fits into each of them, and picks the best feasible one.
In v1.38, TAS graduates to Beta, behind the `TopologyAwareWorkloadScheduling` feature gate.
The Beta focuses on predictable performance in large clusters
and on working well with the rest of the WAS core.

### Bounded placement evaluation

Checking a placement means simulating the whole group on that placement's nodes,
so in large clusters with fine-grained topology keys, checking every candidate placement gets expensive.
Similar to how `percentageOfNodesToScore` limits node scoring for individual Pods,
the new `percentageOfPlacementsToScore` setting limits how many feasible placements the scheduler looks for
before it stops searching and scores the ones it found.
For example, if 500 placements are generated and the value is 30,
the scheduler stops after finding 150 feasible placements.
You can set it globally or per scheduling profile:

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
percentageOfPlacementsToScore: 30
profiles:
- schedulerName: default-scheduler
```

When the setting is unset or `0`, the scheduler adapts the percentage to the size of the problem.
It decreases linearly from 100% when the generated placements contain few nodes in total,
to 10% when they contain 5,000 nodes, and keeps decreasing beyond that, down to a minimum of 5%.
The scheduler always tries to find at least one feasible placement.

### Preemption and nominated nodes

TAS works together with workload-aware preemption:
if no topology domain has enough free capacity,
the scheduler can preempt lower-priority workloads to make room for the group within a single domain.
After a preemption, the Pods of the group are nominated to the nodes being freed up.
Placement selection now respects these nominations and evaluates the placement
that contains the nominated nodes first,
so the group doesn't end up in a different domain than the one where victims were just evicted.
This also applies within CompositePodGroup hierarchies.

### Composable placement generation

You can now configure more than one `PlacementGenerate` plugin.
The scheduler runs them independently and intersects their results,
so you can combine topology-based placements with placements produced by another plugin,
for example an out-of-tree one.

**Other improvements:**

* Nodes whose topology label value is an empty string are no longer treated as a topology domain.
* Placement metrics (`scheduler_generated_placements_total`, `scheduler_placement_evaluations_total`
  and `scheduler_placement_evaluation_duration_seconds`) now distinguish PodGroups from CompositePodGroups.
* As in v1.37, each group can specify a single topology constraint.

**Upgrading from v1.37:**

* With `TopologyAwareWorkloadScheduling` enabled, the scheduler now evaluates an adaptive subset
  of placements by default. To keep evaluating all placements as in v1.37,
  set `percentageOfPlacementsToScore: 100`.

## CompositePodGroup API {#compositepodgroup-api}

<!-- Area section owned by the KEP-6012 owners. -->

The CompositePodGroup API, introduced in v1.37, lets you express multi-level scheduling requirements
by organizing a workload in a tree-shaped hierarchy consisting of CompositePodGroups (which group
other groups) and PodGroups (which group Pods). `kube-scheduler` treats such a tree as a single
scheduling unit and attempts to satisfy the scheduling requirements specified at every level.

In v1.38, the CompositePodGroup API graduates to Beta and is now served in `scheduling.k8s.io/v1beta1`
behind the `CompositePodGroup` feature gate. The Beta brings improvements in elasticity, performance,
observability and validation mechanisms of the feature.

### Status at every level of the hierarchy

In v1.38, `kube-scheduler` populates `status.conditions` on every CompositePodGroup in a hierarchy.
After each scheduling attempt, the scheduler sets the `CompositePodGroupInitiallyScheduled` condition
with an appropriate reason, indicating if the group has been initially scheduled. Once set to `True`,
the condition does not revert to `False` if Pods or child groups are later evicted or fail in
subsequent scheduling cycles.

Scheduling failures are also propagated down the group tree. When an ancestor CompositePodGroup
cannot be scheduled, descendant groups that fit on their own (or were skipped, once the ancestor's
policy could no longer be satisfied) cannot be bound either. The scheduler marks those descendant
groups `Unschedulable` with a message naming the failed ancestor.

### Elastic hierarchies with a mutable `minGroupCount`

`minGroupCount` field in the `gang` scheduling policy of CompositePodGroup and
CompositePodGroupTemplate is now mutable, matching the mutability of `minCount` in the PodGroup API.
A workload controller can now lower its value to fit a smaller portion of a multi-level workload or
raise it as the workload grows.

Changes apply to future scheduling cycles and don't affect Pods that are already scheduled. When
`minGroupCount` is decreased, the scheduler re-queues the pending hierarchy for another scheduling
attempt.

### Stricter validation and deletion protection

* `kube-apiserver` rejects Workloads whose templates break the parent-child rules: child templates
  of a `CompositePodGroupTemplate` with the `gang` policy must use the `gang` policy too, and child
  templates of a template with the `all` disruption mode must use the `all` mode as well.
* `kube-scheduler` extends the runtime hierarchy validation: all groups must refer to the same
  Workload, all Pods must share the same `schedulerName`, all groups and Pods must share the same
  `priority` and `preemptionPolicy`. Policies and disruption modes must satisfy the same parent-child
  constraints as templates in the Workload API. Violations are reported in the group statuses with
  the `CompositePodGroupError` and `PodGroupError` reasons.
* The maximum depth of a hierarchy increases from 4 to 5 levels, allowing up to 4 levels of
  CompositePodGroups above the leaf PodGroups.
* The `scheduling.k8s.io/compositepodgroup-protection` finalizer, added automatically at admission
  and removed by `kube-controller-manager`, prevents a CompositePodGroup from being deleted while
  child groups still refer to it, so hierarchies are always cleaned up bottom-up.

### Designing hierarchies that schedule well

Finding a valid placement for a multi-level workload is an NP-hard problem, so `kube-scheduler`
evaluates sibling groups greedily, in a single pass without backtracking. When sibling groups with
different resource or scheduling requirements compete for the same nodes, the order of evaluation
can determine whether a placement is found - for example, a more flexible group placed first can
consume the capacity needed by a sibling with stricter requirements.

The documentation now includes
[workload design recommendations](/docs/concepts/scheduling-eviction/podgroup-scheduling/#workload-design-recommendations)
to improve the chances of successfully placing a workload in a resource-constrained cluster.

**Upgrading from v1.37:**

* Switch CompositePodGroup manifests and clients from `scheduling.k8s.io/v1alpha3`
  to `scheduling.k8s.io/v1beta1`. Once migrated, you no longer need to enable the
  `scheduling.k8s.io/v1alpha3` API version.
* Existing hierarchies that violate the runtime validation rules above are no longer scheduled;
  `kube-scheduler` reports the `CompositePodGroupError` reason on affected CompositePodGroups
  and `PodGroupError` on leaf PodGroups.

## Controller integration APIs {#controller-integration-apis}

<!-- Area section owned by the KEP-6089 owners. -->

Most users do not create Workload and PodGroup objects by hand.
They expect workload controllers, such as Job, JobSet, or a training operator, to create those objects for them.
Kubernetes v1.37 introduced the controller integration APIs.
These APIs give controller authors two tools:

* Reusable API building blocks for the scheduling policy, scheduling constraints, disruption mode, and shared ResourceClaims.
  A controller embeds these structs in its own API so that users configure workload-aware scheduling the same way across controllers.
* The `workloadbuilder` Go library.
  This library validates the scheduling configuration and compiles it into Workload, PodGroup, and CompositePodGroup objects.

In v1.38, the controller integration APIs graduate to Beta.
For example, this Job uses the building blocks in its `spec.scheduling` field:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: training
spec:
  parallelism: 8
  completions: 8
  scheduling:
    schedulingPolicy:
      gang:
        minCount: 8
    schedulingConstraints:
      topology:
      - key: topology.example.com/rack
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: worker
        image: registry.example/training:latest
```

The Job controller compiles `spec.scheduling` into a Workload and a PodGroup, and `kube-scheduler` places all 8 Pods in a single rack, or none of them.

### Building blocks move to `scheduling.k8s.io/v1`

Controllers embed the building blocks directly into stable `v1` APIs, such as `spec.scheduling` on a `batch/v1` Job or an `apps/v1` Deployment.
Moving embedded types through a temporary `v1beta1` package breaks client code, so the building blocks move directly into `k8s.io/api/scheduling/v1`.
This example shows how the Job API composes them:

```go
import schedulingv1 "k8s.io/api/scheduling/v1"

// JobSchedulingConfiguration is the type of the spec.scheduling field of a Job.
type JobSchedulingConfiguration struct {
    SchedulingPolicy      *schedulingv1.WorkloadPodGroupSchedulingPolicy
    SchedulingConstraints *schedulingv1.WorkloadPodGroupSchedulingConstraints
    DisruptionMode        *schedulingv1.WorkloadPodGroupDisruptionMode
    ResourceClaims        []schedulingv1.WorkloadPodGroupResourceClaim
}
```

The types in `k8s.io/api/scheduling/v1alpha3` remain as Go type aliases of the `v1` types.
Existing controllers continue to compile while their maintainers update imports.
The leaf (`WorkloadPodGroupSchedulingConstraints`) and composite (`WorkloadCompositePodGroupSchedulingConstraints`) constraint blocks now share a single `WorkloadTopologyConstraint` type.
`CompositePodGroup` does not support ResourceClaims yet, so there is no composite ResourceClaims building block.
The building blocks are not standalone API resources and have no feature gate of their own.
Users interact with them only through the controllers that embed them.

### A stricter, more helpful `workloadbuilder`

In v1.38, the `workloadbuilder` library adds several improvements:

* It compiles `Workload`, `PodGroup`, and `CompositePodGroup` objects to `scheduling.k8s.io/v1beta1`.
* It validates the same hierarchy rules that `kube-apiserver` enforces for `Workload` objects.
  These rules cover depth and size limits, `gang` children under `gang` parents, `all` children under `all` parents, and one `priorityClassName` across the tree.
  Validation errors point to the API field paths of the controller so that the controller can reject invalid input early.
* It supports update-time validation through `ValidationInput.OldRoot`.
  Controllers pass the old configuration there so that declarative validation checks immutability, while each controller decides which fields to freeze.
* It copies `preemptionPolicy` from each template to the `PodGroup` and `CompositePodGroup` objects that the template produces.
* It provides `GenerateWorkloadName` and `GeneratePodGroupName`.
  These helpers derive deterministic names from the UID of the owner.
  As a result, a recreated owner does not collide with leftover objects, and sibling owners get separate PodGroups.

When the scheduling inputs do not change on an update, skip `Validate`.
This ratcheting validation pattern makes sure that stricter checks in future releases never break already-persisted objects.

When a feature gate is disabled, `kube-apiserver` silently drops the compiled fields that depend on that gate.
If `TopologyAwareWorkloadScheduling` is off, `kube-apiserver` drops `schedulingConstraints` without an error.
Therefore, a successful create call does not guarantee that `kube-apiserver` stored every field.

### Delegating group creation across controllers

Some controllers create intermediate objects that lower-level controllers turn into Pods.
For example, a Kubeflow TrainJob creates a JobSet, and that JobSet creates Jobs.
The TrainJob controller can compile the Workload for the full training run.
However, it cannot create a PodGroup for each Job because it does not create those Jobs.

In these chains, the parent controller passes scheduling metadata down through well-known annotations on the child object:

* `scheduling.k8s.io/workload-name` (new in v1.38) names the `Workload` that holds the template, so a controller at any depth can fetch it directly.
* `scheduling.k8s.io/group-template-name` names the `PodGroupTemplate` or `CompositePodGroupTemplate` to build groups from.
* `scheduling.k8s.io/parent-compositepodgroup` names the parent `CompositePodGroup` that the new groups attach to.

The parent controller must set `scheduling.k8s.io/workload-name` and `scheduling.k8s.io/group-template-name` together as non-empty, immutable values without inline `spec.scheduling`.
The lower-level controller reads these annotations, fetches the `Workload`, and passes it to `NewBuilderFromExistingWorkload`.
It then calls `NewPodGroup` or `NewCompositePodGroup` to create the runtime groups without recompiling the `Workload`.
The built-in Job, Deployment, and ReplicaSet controllers honor the Workload and template annotations, and the Job controller also honors the parent annotation.

### Job integration graduates to Beta {#job-integration}

Built on these building blocks and `workloadbuilder`, the
[Job controller integration](/docs/concepts/workloads/controllers/job/#integrate-with-workload-apis)
graduates to Beta in v1.38 behind the `WorkloadWithJob` feature gate.
Key behavior updates since v1.37 include:

* Owned Jobs (such as Jobs created by a CronJob) that omit `spec.scheduling` no longer get `basic` Workload and PodGroup objects.
  A Job that sets `spec.scheduling` always gets a Workload and a PodGroup.
  A Job that omits it gets the `basic` defaults only if it has no controller owner.
* When you suspend a Job, the controller deletes its owned `PodGroup` and keeps the `Workload`.
  When the Job resumes, the controller creates a new `PodGroup` from that `Workload`.
* If referenced scheduling objects are missing or invalid, the controller sets a new `SchedulingBlocked` condition and pauses Pod creation instead of failing the Job.
* The Job controller honors all three delegation annotations (`workload-name`, `group-template-name`, and `parent-compositepodgroup`), so higher-level controllers can delegate `PodGroup` creation to it.

### Deployment integration arrives in Alpha {#deployment-integration}

In v1.38, the
[Deployment and ReplicaSet controllers](/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management)
add an Alpha integration behind the `WorkloadWithDeployment` feature gate.
A Deployment can declare `spec.scheduling` with the same building blocks as a Job.
The Deployment controller compiles `spec.scheduling` into one `Workload` and passes the delegation annotations to each ReplicaSet.
The ReplicaSet controller then creates one `PodGroup` per active ReplicaSet before it creates Pods.
Gang scheduling on a Deployment requires the `Recreate` strategy.
When a Deployment omits `spec.scheduling`, the controllers create no `Workload` or `PodGroup` objects.

### Ecosystem adoption

Several out-of-tree workload controllers already use the building blocks and `workloadbuilder`:

* [JobSet](https://github.com/kubernetes-sigs/jobset),
  [LeaderWorkerSet](https://github.com/kubernetes-sigs/lws), and
  [Kubeflow Trainer](https://github.com/kubeflow/trainer) merged initial `workloadbuilder`-based integrations.
* The [Spark Operator](https://github.com/kubeflow/spark-operator) has design and implementation work in progress.

**Upgrading from v1.37:**

* Controller authors: import the building blocks from `k8s.io/api/scheduling/v1`.
  The `v1alpha3` aliases keep existing code working, and new code must use `v1`.
* Controller authors: the topology field of the building blocks (`WorkloadPodGroupSchedulingConstraints`/`WorkloadCompositePodGroupSchedulingConstraints`)
  now takes `WorkloadTopologyConstraint`. Code that fills it with `v1alpha3.TopologyConstraint`
  no longer compiles. The `PodGroup` and `CompositePodGroup` APIs themselves still use `TopologyConstraint`.
* Controller authors: update callers of `BuildWorkload`, `NewPodGroup`, and `NewCompositePodGroup` to expect `scheduling.k8s.io/v1beta1` objects.
* Controller authors: if the scheduling inputs do not change on an update, skip `Validate`.
  If they change, pass `ValidationInput.OldRoot` so that declarative validation checks immutability.
  Also expect `Validate` to reject invalid trees, such as `basic` children under a `gang` parent or mixed `priorityClassName` values.
* Controller authors: review `AllowedPolicies` and `AllowedDisruptionModes`.
  An empty allow-list now rejects everything, including implicit `basic` and `single` defaults.
* `WorkloadWithJob` users: owned Jobs (for example, CronJob children) without `spec.scheduling` no longer get `Workload` or `PodGroup` objects.
  When you suspend a Job, the controller now deletes its `PodGroup` until resume.

## What's next? {#whats-next}

With the entire core in Beta, the focus of the
[Workload-Aware Scheduling Working Group](https://www.kubernetes.dev/community/community-groups/wg/workload-aware-scheduling/)
shifts to maturity and adoption:

* **GA for the foundation:** the Workload and PodGroup APIs, gang scheduling, workload-aware preemption
  and the controller integration APIs are targeted to graduate to GA in v1.39,
  with topology-aware scheduling and the CompositePodGroup API following as they mature.
* **Ecosystem integration:** helping controllers such as
  [JobSet](https://github.com/kubernetes-sigs/jobset) and
  [LeaderWorkerSet](https://github.com/kubernetes-sigs/lws) complete their integrations
  based on the controller integration APIs, and aligning queueing systems such as
  [Kueue](https://kueue.sigs.k8s.io/) with workload-aware scheduling,
  so that none of them has to implement gang scheduling and topology-aware placement on its own.
* **Your feedback:** Beta is the best time to tell us what doesn't work for your workloads,
  while the APIs can still change.

The priority and order of this work are subject to change.

## Getting started {#getting-started}

The scheduling features in this article are disabled by default.
To try them out in a test cluster:

1. Enable the `scheduling.k8s.io/v1beta1`
   {{< glossary_tooltip text="API group" term_id="api-group" >}} on `kube-apiserver`
   with `--runtime-config=scheduling.k8s.io/v1beta1=true`.
2. Enable the feature gates for the features you want to use:
   * [`GenericWorkload`](/docs/reference/command-line-tools-reference/feature-gates/#GenericWorkload)
     on `kube-apiserver`, `kube-controller-manager` and `kube-scheduler`
     enables the Workload and PodGroup APIs, gang scheduling and workload-aware preemption.
   * [`TopologyAwareWorkloadScheduling`](/docs/reference/command-line-tools-reference/feature-gates/#TopologyAwareWorkloadScheduling)
     on `kube-apiserver` and `kube-scheduler` enables topology-aware scheduling.
     It requires `GenericWorkload`.
   * [`CompositePodGroup`](/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup)
     on `kube-apiserver`, `kube-controller-manager` and `kube-scheduler` enables the CompositePodGroup API.
     It requires both `GenericWorkload` and `TopologyAwareWorkloadScheduling`
     on every component where you enable it.
   * [`WorkloadWithJob`](/docs/reference/command-line-tools-reference/feature-gates/#WorkloadWithJob)
     on `kube-apiserver` and `kube-controller-manager` lets Jobs request these features
     through `spec.scheduling`. It requires `GenericWorkload`.
   * [`WorkloadWithDeployment`](/docs/reference/command-line-tools-reference/feature-gates/#WorkloadWithDeployment) (Alpha)
     on `kube-apiserver` and `kube-controller-manager` lets Deployments request these features
     through `spec.scheduling`. It requires `GenericWorkload`.

For example, to enable all of them:

```shell
# kube-apiserver
--runtime-config=scheduling.k8s.io/v1beta1=true
--feature-gates=GenericWorkload=true,TopologyAwareWorkloadScheduling=true,CompositePodGroup=true,WorkloadWithJob=true,WorkloadWithDeployment=true

# kube-controller-manager
--feature-gates=GenericWorkload=true,TopologyAwareWorkloadScheduling=true,CompositePodGroup=true,WorkloadWithJob=true,WorkloadWithDeployment=true

# kube-scheduler
--feature-gates=GenericWorkload=true,TopologyAwareWorkloadScheduling=true,CompositePodGroup=true
```

If you maintain a workload controller, the building blocks are in the `k8s.io/api/scheduling/v1` package,
and the `workloadbuilder` library, together with usage examples, is in
[`k8s.io/component-helpers`](https://github.com/kubernetes/component-helpers/tree/master/scheduling/schedulingv1/workloadbuilder).
Neither needs a feature gate of its own, but the objects that the library compiles
are only served when the API group and feature gates above are enabled.

We encourage you to try out workload-aware scheduling in your test clusters
and share your experiences to help shape the future of Kubernetes scheduling.
You can send your feedback by:

* Reaching out via [Slack (#wg-workload-aware-scheduling)](https://kubernetes.slack.com/archives/C0AHLJ0EAEL).
* Joining the [WG Workload-Aware Scheduling](https://www.kubernetes.dev/community/community-groups/wg/workload-aware-scheduling/)
  or [SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/#meetings) meetings.
* Filing a new [issue](https://github.com/kubernetes/kubernetes/issues) in the Kubernetes repository.

## Learn more {#learn-more}

To learn how to use these features, read the documentation:

* [Workload API](/docs/concepts/workloads/workload-api/),
  [PodGroup API](/docs/concepts/workloads/podgroup-api/) and
  [CompositePodGroup API](/docs/concepts/workloads/compositepodgroup-api/)
* [PodGroup scheduling](/docs/concepts/scheduling-eviction/podgroup-scheduling/) and
  [gang scheduling](/docs/concepts/scheduling-eviction/gang-scheduling/)
* [Workload-aware preemption](/docs/concepts/scheduling-eviction/workload-aware-preemption/)
* [Topology-aware workload scheduling](/docs/concepts/workloads/workload-api/topology-aware-scheduling/)
* [Scheduling building block APIs and the `workloadbuilder` library](/docs/concepts/workloads/workload-api/workloadbuilder/)
* [Job integration with Workload APIs](/docs/concepts/workloads/controllers/job/#integrate-with-workload-apis)
* [Deployment automatic PodGroup management](/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management)

To dive deeper into the architecture and design of these features, read the KEPs:

* [KEP-4671: Gang Scheduling Support in Kubernetes](https://www.kubernetes.dev/resources/keps/4671/)
* [KEP-5710: Workload-aware preemption](https://www.kubernetes.dev/resources/keps/5710/)
* [KEP-5732: Topology-aware workload scheduling](https://www.kubernetes.dev/resources/keps/5732/)
* [KEP-6012: CompositePodGroup API](https://www.kubernetes.dev/resources/keps/6012/)
* [KEP-6089: WAS: Controller Integration APIs](https://www.kubernetes.dev/resources/keps/6089/)
* [KEP-5547: WAS: Integrate Workload APIs with Job controller](https://www.kubernetes.dev/resources/keps/5547/)
* [KEP-6276: WAS: Integrate Workload APIs with Deployment controller](https://www.kubernetes.dev/resources/keps/6276/)
