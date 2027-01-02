---
title: Pod Priority and Preemption
content_type: concept
weight: 90
---

<!-- overview -->

{{< feature-state for_k8s_version="v1.14" state="stable" >}}

[Pods](/docs/concepts/workloads/pods/) can have _priority_. Priority indicates the
importance of a Pod relative to other Pods. If a Pod cannot be scheduled, the
scheduler tries to preempt (evict) lower priority Pods to make scheduling of the
pending Pod possible.



<!-- body -->


{{< warning >}}
In a cluster where not all users are trusted, a malicious user could create Pods
at the highest possible priorities, causing other Pods to be evicted/not get
scheduled.
An administrator can use ResourceQuota to prevent users from creating pods at
high priorities.

See [limit Priority Class consumption by default](/docs/concepts/policy/resource-quotas/#limiting-priorityclass-consumption-by-default)
for details.
{{< /warning >}}

## How to use priority and preemption

To use priority and preemption:

1.  Add one or more [PriorityClasses](#priorityclass).

1.  Create Pods with[`priorityClassName`](#pod-priority) set to one of the added
    PriorityClasses. Of course you do not need to create the Pods directly;
    normally you would add `priorityClassName` to the Pod template of a
    collection object like a Deployment.

Keep reading for more information about these steps.

## PriorityClass

A PriorityClass is a non-namespaced object that defines a mapping from a
priority class name to the integer value of the priority. The name is specified
in the `name` field of the PriorityClass object's metadata. The value is
specified in the required `value` field. The higher the value, the higher the
priority.
The name of a PriorityClass object must be a valid
[DNS subdomain name](/docs/concepts/overview/working-with-objects/names#dns-subdomain-names),
and it cannot be prefixed with `system-`.

A PriorityClass object can have any 32-bit integer value smaller than or equal
to 1 billion. This means that the range of values for a PriorityClass object is
from -2147483648 to 1000000000 inclusive. Larger numbers are reserved for
built-in PriorityClasses that represent critical system Pods. A cluster
admin should create one PriorityClass object for each such mapping that they want.

{{< note >}}
Kubernetes already ships with two PriorityClasses:
`system-cluster-critical` and `system-node-critical`.
These are common classes and are used to [ensure that critical components are always scheduled first](/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/).
For Kubernetes v{{< skew currentVersion >}} their priority values are 2000000000 for `system-cluster-critical` and 2000001000 for `system-node-critical`.
{{< /note >}}

PriorityClass also has two optional fields: `globalDefault` and `description`.
The `globalDefault` field indicates that the value of this PriorityClass should
be used for Pods without a `priorityClassName`. Only one PriorityClass with
`globalDefault` set to true can exist in the system. If there is no
PriorityClass with `globalDefault` set, the priority of Pods with no
`priorityClassName` is zero.

The `description` field is an arbitrary string. It is meant to tell users of the
cluster when they should use this PriorityClass.

### Notes about PodPriority and existing clusters

-   If you upgrade an existing cluster without this feature, the priority
    of your existing Pods is effectively zero.

-   Addition of a PriorityClass with `globalDefault` set to `true` does not
    change the priorities of existing Pods. The value of such a PriorityClass is
    used only for Pods created after the PriorityClass is added.

-   If you delete a PriorityClass, existing Pods that use the name of the
    deleted PriorityClass remain unchanged, but you cannot create more Pods that
    use the name of the deleted PriorityClass.

### Example PriorityClass

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "This priority class should be used for XYZ service pods only."
```

## Non-preempting PriorityClass {#non-preempting-priority-class}

{{< feature-state for_k8s_version="v1.24" state="stable" >}}

Pods with `preemptionPolicy: Never` will be placed in the scheduling queue
ahead of lower-priority pods,
but they cannot preempt other pods.
A non-preempting pod waiting to be scheduled will stay in the scheduling queue,
until sufficient resources are free,
and it can be scheduled.
Non-preempting pods,
like other pods,
are subject to scheduler back-off.
This means that if the scheduler tries these pods and they cannot be scheduled,
they will be retried with lower frequency,
allowing other pods with lower priority to be scheduled before them.

Non-preempting pods may still be preempted by other,
high-priority pods.

`preemptionPolicy` defaults to `PreemptLowerPriority`,
which will allow pods of that PriorityClass to preempt lower-priority pods
(as is existing default behavior).
If `preemptionPolicy` is set to `Never`,
pods in that PriorityClass will be non-preempting.

An example use case is for data science workloads.
A user may submit a job that they want to be prioritized above other workloads,
but do not wish to discard existing work by preempting running pods.
The high priority job with `preemptionPolicy: Never` will be scheduled
ahead of other queued pods,
as soon as sufficient cluster resources "naturally" become free.

### Example Non-preempting PriorityClass

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority-nonpreempting
value: 1000000
preemptionPolicy: Never
globalDefault: false
description: "This priority class will not cause other pods to be preempted."
```

## Pod priority

After you have one or more PriorityClasses, you can create Pods that specify one
of those PriorityClass names in their specifications. The priority admission
controller uses the `priorityClassName` field and populates the integer value of
the priority. If the priority class is not found, the Pod is rejected.

The following YAML is an example of a Pod configuration that uses the
PriorityClass created in the preceding example. The priority admission
controller checks the specification and resolves the priority of the Pod to
1000000.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    env: test
spec:
  containers:
  - name: nginx
    image: nginx
    imagePullPolicy: IfNotPresent
  priorityClassName: high-priority
```

### Effect of Pod priority on scheduling order

When Pod priority is enabled, the scheduler orders pending Pods by
their priority and a pending Pod is placed ahead of other pending Pods
with lower priority in the scheduling queue. As a result, the higher
priority Pod may be scheduled sooner than Pods with lower priority if
its scheduling requirements are met. If such Pod cannot be scheduled, the
scheduler will continue and try to schedule other lower priority Pods.

#### PodGroups and scheduling order

{{< feature-state feature_gate_name="GenericWorkload">}}

When the `GenericWorkload` feature gate is enabled, PodGroups are interleaved
with the standalone Pods in the scheduling queue. PodGroup object has its own
`priority` field which is used for ordering with respect to other Pods and
PodGroups. The details on how to set the priority of a PodGroup are available on the
[Pod Group Disruption and Priority](/docs/concepts/workloads/workload-api/disruption-and-priority/)
page.

#### CompositePodGroups and scheduling order

{{< feature-state feature_gate_name="CompositePodGroup">}}

When the `CompositePodGroup` feature gate is enabled, the scheduler treats the following objects as
units of scheduling that can be enqueued:

- Standalone Pods - Pods that are not part of any PodGroup,
- Standalone PodGroups - PodGroups that do not specify `spec.parentCompositePodGroupName`,
- Root CompositePodGroups - CompositePodGroups that do not specify
  `spec.parentCompositePodGroupName`.

These objects specify a `priority` field value of which is used to determine their position in the
active scheduling queue.

## Preemption

When Pods are created, they go to a queue and wait to be scheduled. The
scheduler picks a Pod from the queue and tries to schedule it on a Node. If no
Node is found that satisfies all the specified requirements of the Pod,
preemption logic is triggered for the pending Pod. Let's call the pending Pod P.
Preemption logic tries to find a Node where removal of one or more Pods with
lower priority than P would enable P to be scheduled on that Node. If such a
Node is found, one or more lower priority Pods get evicted from the Node. After
the Pods are gone, P can be scheduled on the Node.

### PodGroup preemption

{{< feature-state feature_gate_name="GenericWorkload">}}

When the `GenericWorkload` feature gate is enabled, PodGroups can participate
in preemption as either the initiator or the victim. When a PodGroup triggers
preemption, it follows the
[workload-aware preemption](/docs/concepts/scheduling-eviction/workload-aware-preemption/)
logic to preempt other Pods and PodGroups to make room for itself.
When a Pod triggers preemption, a PodGroup can become a victim. In that case the
PodGroup `priority` field is used for ordering with respect to other potential
victims and `disruptionMode` field is used to dictate the PodGroup disruption behavior.
The detailed description of those fields is available on the
[Pod Group Disruption and Priority](/docs/concepts/workloads/workload-api/disruption-and-priority/)
page.

### User exposed information

When Pod P preempts one or more Pods on Node N, `nominatedNodeName` field of Pod
P's status is set to the name of Node N. This field helps the scheduler track
resources reserved for Pod P and also gives users information about preemptions
in their clusters.

Please note that Pod P is not necessarily scheduled to the "nominated Node".
The scheduler always tries the "nominated Node" before iterating over any other nodes.
After victim Pods are preempted, they get their graceful termination period. If
another node becomes available while scheduler is waiting for the victim Pods to
terminate, scheduler may use the other node to schedule Pod P. As a result
`nominatedNodeName` and `nodeName` of Pod spec are not always the same. Also, if
the scheduler preempts Pods on Node N, but then a higher priority Pod than Pod P
arrives, the scheduler may give Node N to the new higher priority Pod. In such a
case, scheduler clears `nominatedNodeName` of Pod P. By doing this, scheduler
makes Pod P eligible to preempt Pods on another Node.

### Limitations of preemption

#### Graceful termination of preemption victims

When Pods are preempted, the victims get their
[graceful termination period](/docs/concepts/workloads/pods/pod-termination/).
They have that much time to finish their work and exit. If they don't, they are
killed. This graceful termination period creates a time gap between the point
that the scheduler preempts Pods and the time when the pending Pod (P) can be
scheduled on the Node (N). In the meantime, the scheduler keeps scheduling other
pending Pods. As victims exit or get terminated, the scheduler tries to schedule
Pods in the pending queue. Therefore, there is usually a time gap between the
point that scheduler preempts victims and the time that Pod P is scheduled. In
order to minimize this gap, one can set graceful termination period of lower
priority Pods to zero or a small number.

#### PodDisruptionBudget is supported, but not guaranteed

A [PodDisruptionBudget](/docs/concepts/workloads/pods/disruptions/) (PDB)
allows application owners to limit the number of Pods of a replicated application
that are down simultaneously from voluntary disruptions. Kubernetes supports
PDB when preempting Pods, but respecting PDB is best effort. The scheduler tries
to find victims whose PDB are not violated by preemption, but if no such victims
are found, preemption will still happen, and lower priority Pods will be removed
despite their PDBs being violated.

#### Inter-Pod affinity on lower-priority Pods

A Node is considered for preemption only when the answer to this question is
yes: "If all the Pods with lower priority than the pending Pod are removed from
the Node, can the pending Pod be scheduled on the Node?"

{{< note >}}
Preemption does not necessarily remove all lower-priority
Pods. If the pending Pod can be scheduled by removing fewer than all
lower-priority Pods, then only a portion of the lower-priority Pods are removed.
Even so, the answer to the preceding question must be yes. If the answer is no,
the Node is not considered for preemption.
{{< /note >}}

If a pending Pod has inter-pod {{< glossary_tooltip text="affinity" term_id="affinity" >}}
to one or more of the lower-priority Pods on the Node, the inter-Pod affinity
rule cannot be satisfied in the absence of those lower-priority Pods. In this case,
the scheduler does not preempt any Pods on the Node. Instead, it looks for another
Node. The scheduler might find a suitable Node or it might not. There is no
guarantee that the pending Pod can be scheduled.

Our recommended solution for this problem is to create inter-Pod affinity only
towards equal or higher priority Pods.

#### Cross node preemption

Suppose a Node N is being considered for preemption so that a pending Pod P can
be scheduled on N. P might become feasible on N only if a Pod on another Node is
preempted. Here's an example:

*   Pod P is being considered for Node N.
*   Pod Q is running on another Node in the same Zone as Node N.
*   Pod P has Zone-wide anti-affinity with Pod Q (`topologyKey:
    topology.kubernetes.io/zone`).
*   There are no other cases of anti-affinity between Pod P and other Pods in
    the Zone.
*   In order to schedule Pod P on Node N, Pod Q can be preempted, but scheduler
    does not perform cross-node preemption. So, Pod P will be deemed
    unschedulable on Node N.

If Pod Q were removed from its Node, the Pod anti-affinity violation would be
gone, and Pod P could possibly be scheduled on Node N.

We may consider adding cross Node preemption in future versions if there is
enough demand and if we find an algorithm with reasonable performance.

### Preemption for in-place Pod resize {#preemption-for-in-place-pod-resize}

{{< feature-state feature_gate_name="InPlacePodVerticalScalingSchedulerPreemption" >}}

When the `InPlacePodVerticalScalingSchedulerPreemption` feature gate is enabled,
preemption also applies when a running Pod's in-place resize request is `Deferred`
(meaning the requested resize is temporarily not possible, but might become
feasible later) due to insufficient node capacity.
For details on resize states, see
[Pod resize status](/docs/tasks/configure-pod-container/resize-container-resources/#pod-resize-status).

If a higher-priority Pod cannot be resized in-place because its node lacks
available CPU or memory, `kube-scheduler` attempts to preempt lower-priority Pods
on that node to free up the required capacity.

Preemption for in-place Pod resize differs from standard Pod placement
preemption in several key ways:

* **Assigned-node evaluation**: Because the resizing Pod remains on its
  currently assigned node, `kube-scheduler` evaluates only that node and
  bypasses placement constraints unrelated to resource fit (such as node
  affinity or topology spread constraints). Candidate victims are selected
  from lower-priority Pods running on that node; however, if workload-aware
  scheduling (`GenericWorkload`) is enabled and a multi-node `PodGroup` is
  selected as a victim, evicting that group can also preempt its member Pods
  on other nodes.
* **Resource delta and deferred-resize accounting**: On every resource fit
  check for a resizing Pod (both initial evaluation and candidate victim
  reprieval), `kube-scheduler` evaluates the resizing Pod at
  `max(desired, allocated, actual)` so only the resource delta above its
  current footprint needs to be freed, while evaluating other `Deferred`
  Pods on the node at `max(allocated, actual)` (ignoring their unfulfilled
  desired resize requests) to match kubelet admission and avoid preempting
  more lower-priority Pods than physically necessary.
* **Resource blocking**: For newly scheduled Pods, the desired resources of a
  resizing Pod are considered already consumed on its node, blocking any
  incoming Pod that cannot preempt the resizing Pod (not only lower-priority
  Pods) from using that capacity until the resize is performed or the `Deferred`
  status is removed by the kubelet. In contrast, as noted above, other
  `Deferred` resizes on the same node ignore this Pod's unfulfilled desired
  resize request.
* **Duplicate preemption suppression without `nominatedNodeName`**: The
  `nominatedNodeName` field in the Pod's status is not set because the Pod is
  already bound to its target node. Instead, `kube-scheduler` inspects the
  resizing Pod's `spec.nodeName`: while any lower-priority Pod on that node is
  already terminating due to scheduler preemption (marked with the
  `DisruptionTarget` condition), duplicate preemption attempts are suppressed
  across victim termination grace periods and scheduler restarts.
* **Scheduler evaluation completion (`SchedulerEvaluationCompleted`)**: Once
  `kube-scheduler` determines that the resize fits on the node (either
  immediately or on a subsequent scheduling cycle after preempted victims finish
  terminating and are deleted), it sets the `SchedulerEvaluationCompleted` Pod
  condition (`status: "True"`, `reason: DeferredPodResize`) and removes the Pod
  from the scheduling queue without re-binding it. The kubelet does not wait for
  this condition and can accept the resize as soon as node capacity becomes
  available. When the kubelet accepts the resize (setting
  `PodResizeInProgress`) or the resize is reverted, it clears both
  `PodResizePending` and `SchedulerEvaluationCompleted`. If freed capacity was
  consumed before acceptance (for example, by a higher-priority resize or static
  Pod), the kubelet keeps `PodResizePending` (`reason: Deferred`) and clears
  `SchedulerEvaluationCompleted`, prompting `kube-scheduler` to re-enqueue the
  Pod for another evaluation cycle.
* **Unified preemption authority**: Node-local kubelet admission preemption
  applies only to system-critical Pods. When this feature gate is enabled, the
  kubelet bypasses node-local admission preemption for critical-Pod resize
  requests and marks insufficient-capacity resizes as `Deferred`, centralizing
  and unifying resize preemption logic across all Pods (both critical and
  non-critical) in `kube-scheduler` (honoring `PriorityClass` rules, graceful
  termination, `PodDisruptionBudget`s, and node-level preemption policies).
* **Workload-aware scheduling interaction**: Deferred resize Pods belonging to a
  `PodGroup` are evaluated and trigger preemption individually on their assigned
  node, while candidate victim selection honors workload-aware preemption rules
  (such as preferring standalone Pods for eviction over disrupting an entire
  `PodGroup`).
* **Node-level preemption policy**: Preemption can be disabled specifically for
  in-place resizes on specific nodes using the Node spec's
  `spec.podPreemptionPolicy.disableResizePreemption` field.
  Unlike standard preemption, which can only be disabled per-priority-class
  using `preemptionPolicy: Never`, this allows operators or autoscaling systems
  to disable preemption on individual nodes.

{{< note >}}
Enable the `InPlacePodVerticalScalingSchedulerPreemption` feature gate
consistently across both `kube-scheduler` and nodes (kubelet). During version
skew or mismatched enablement:

* If enabled on `kube-scheduler` but disabled on a node, the kubelet does not
  clear the `SchedulerEvaluationCompleted` condition, so `kube-scheduler` will
  not re-evaluate a deferred resize if freed capacity is claimed by another
  workload before acceptance.
* If enabled on a node but disabled on `kube-scheduler`, the kubelet still
  bypasses node-local admission preemption for critical Pod resizes, leaving
  those resizes without preemption.
{{< /note >}}

#### Observability for in-place resize preemption {#observability-for-in-place-resize-preemption}

* **Events**: `kube-scheduler` emits `FailedScheduling` warning events on the
  resizing Pod whenever a scheduling cycle cannot immediately fit the resize—both
  when preemption is triggered and in progress (reporting the number of victims
  being preempted) and when preemption cannot proceed (for example, when resize
  preemption is disabled on the node or evicting lower-priority Pods still
  cannot satisfy the deficit). Preempted victim Pods receive a `Preempted` event
  and the `DisruptionTarget` condition (`reason: PreemptionByScheduler`).
* **Metrics**: `kube-scheduler` exposes dedicated metrics for deferred resize
  cycles (`scheduler_resize_preemption_attempts_total`,
  `scheduler_resize_preemption_victims`, and
  `scheduler_resize_scheduling_algorithm_duration_seconds`), labels queueing and
  preemption metrics (such as `scheduler_queued_entities` and
  `scheduler_preemption_evaluation_duration_seconds`) with
  `operation="pod_resize"` versus `operation="initial_placement"`, and records
  `event="AssignedPodResize"` on incoming queue metrics.

For more details on in-place Pod resizing, see
[Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/).

#### Disabling preemption for in-place Pod resize at the Node level {#disabling-preemption-for-in-place-pod-resize-at-the-node-level}

Cluster operators and controllers can disable scheduler-triggered preemption
caused by in-place Pod resize requests on specific nodes.
This is useful for resizable nodes or nodes with custom autoscaling solutions,
protecting existing workloads from disruption and allowing node-upsizing to
handle the resource deficit instead.

This is configured using the `spec.podPreemptionPolicy` field on the `Node` spec.
If the `disableResizePreemption` list is non-empty, resize-induced preemption
is disabled on that node, and `kube-scheduler` will skip preemption attempts
for any deferred resizes running on that node.

Here is an example Node configuration:

```yaml
apiVersion: v1
kind: Node
metadata:
  name: resizable-node
spec:
  podPreemptionPolicy:
    disableResizePreemption:
      - autoscaling.k8s.io/cluster-autoscaler
      - autoscaling.k8s.io/vpa-updater
```

Constraints and validation rules:
* **Label format**: Each entry in the `disableResizePreemption` list must follow
  the standard Kubernetes label key format (for example, a DNS subdomain prefix
  and a name separated by a `/`).
* **Max items**: The list can contain a maximum of 20 entries.
* **Non-empty list**: The policy is honored (preemption is disabled) if the
  list contains at least one entry.
  If the list is empty or the `podPreemptionPolicy` field is omitted,
  preemption for in-place resize is enabled on the node.

### Preemption for Dynamic Resource Allocation (DRA) {#dra-preemption}

{{< feature-state feature_gate_name="DRAPreemption" >}}

By default, `kube-scheduler` does not preempt lower-priority Pods to free
devices allocated through
[Dynamic Resource Allocation (DRA)](/docs/concepts/resource-management/dynamic-resource-allocation/).
When the `DRAPreemption` feature gate is enabled on `kube-scheduler`, the
scheduler can preempt lower-priority Pods that hold exclusively allocated,
node-local DRA devices using Pod-owned ResourceClaims (such as claims generated
from a ResourceClaimTemplate).

For more details and limitations, see
[Preemption for DRA](/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#preemption).

## Troubleshooting

Pod priority and preemption can have unwanted side effects. Here are some
examples of potential problems and ways to deal with them.

### Pods are preempted unnecessarily

Preemption removes existing Pods from a cluster under resource pressure to make
room for higher priority pending Pods. If you give high priorities to
certain Pods by mistake, these unintentionally high priority Pods may cause
preemption in your cluster. Pod priority is specified by setting the
`priorityClassName` field in the Pod's specification. The integer value for
priority is then resolved and populated to the `priority` field of `podSpec`.

To address the problem, you can change the `priorityClassName` for those Pods
to use lower priority classes, or leave that field empty. An empty
`priorityClassName` is resolved to zero by default.

When a Pod is preempted, there will be events recorded for the preempted Pod.
Preemption should happen only when a cluster does not have enough resources for
a Pod. In such cases, preemption happens only when the priority of the pending
Pod (preemptor) is higher than the victim Pods. Preemption must not happen when
there is no pending Pod, or when the pending Pods have equal or lower priority
than the victims. If preemption happens in such scenarios, please file an issue.

### Pods are preempted, but the preemptor is not scheduled

When pods are preempted, they receive their requested graceful termination
period, which is by default 30 seconds. If the victim Pods do not terminate within
this period, they are forcibly terminated. Once all the victims go away, the
preemptor Pod can be scheduled.

While the preemptor Pod is waiting for the victims to go away, a higher priority
Pod may be created that fits on the same Node. In this case, the scheduler will
schedule the higher priority Pod instead of the preemptor.

This is expected behavior: the Pod with the higher priority should take the place
of a Pod with a lower priority.

### Higher priority Pods are preempted before lower priority pods

The scheduler tries to find nodes that can run a pending Pod. If no node is
found, the scheduler tries to remove Pods with lower priority from an arbitrary
node in order to make room for the pending pod.
If a node with low priority Pods is not feasible to run the pending Pod, the scheduler
may choose another node with higher priority Pods (compared to the Pods on the
other node) for preemption. The victims must still have lower priority than the
preemptor Pod.

When there are multiple nodes available for preemption, the scheduler tries to
choose the node with a set of Pods with lowest priority. However, if such Pods
have PodDisruptionBudget that would be violated if they are preempted then the
scheduler may choose another node with higher priority Pods.

When multiple nodes exist for preemption and none of the above scenarios apply,
the scheduler chooses a node with the lowest priority.

## Interactions between Pod priority and quality of service {#interactions-of-pod-priority-and-qos}

Pod priority and {{< glossary_tooltip text="QoS class" term_id="qos-class" >}}
are two orthogonal features with few interactions and no default restrictions on
setting the priority of a Pod based on its QoS classes. The scheduler's
preemption logic does not consider QoS when choosing preemption targets.
Preemption considers Pod priority and attempts to choose a set of targets with
the lowest priority. Higher-priority Pods are considered for preemption only if
the removal of the lowest priority Pods is not sufficient to allow the scheduler
to schedule the preemptor Pod, or if the lowest priority Pods are protected by
`PodDisruptionBudget`.

The kubelet uses Priority to determine pod order for [node-pressure eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/).
You can use the QoS class to estimate the order in which pods are most likely
to get evicted. The kubelet ranks pods for eviction based on the following factors:

  1. Whether the starved resource usage exceeds requests
  1. Pod Priority
  1. Amount of resource usage relative to requests

See [Pod selection for kubelet eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/#pod-selection-for-kubelet-eviction)
for more details.

kubelet node-pressure eviction does not evict Pods when their
usage does not exceed their requests. If a Pod with lower priority is not
exceeding its requests, it won't be evicted. Another Pod with higher priority
that exceeds its requests may be evicted.

## {{% heading "whatsnext" %}}

* Read about using ResourceQuotas in connection with PriorityClasses: [limit Priority Class consumption by default](/docs/concepts/policy/resource-quotas/#limiting-priorityclass-consumption-by-default)
* Learn about [Pod Disruption](/docs/concepts/workloads/pods/disruptions/)
* Learn about [API-initiated Eviction](/docs/concepts/scheduling-eviction/api-eviction/)
* Learn about [EvictionRequest API](/docs/concepts/scheduling-eviction/evictionrequest-api/)
* Learn about [Node-pressure Eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/)
