---
layout: blog
title: "Kubernetes v1.38: Scheduler Preemption for In-Place Pod Resize Graduates to Beta"
slug: kubernetes-v1-38-scheduler-preemption-for-in-place-pod-resize-beta
draft: true
author: "Natasha Sarkar (Google)"
---

With Kubernetes v1.38, *scheduler preemption for in-place Pod resize* ([KEP-5836](https://www.kubernetes.dev/resources/keps/5836/)) has graduated to **Beta** and is now **enabled by default**.

First introduced as an Alpha feature in the [Kubernetes v1.37 release](/blog/2026/09/10/kubernetes-v1-37-scheduler-preemption-for-in-place-pod-resize-alpha/), scheduler preemption for in-place Pod resize closes an operational gap left after core [In-Place Pod Resize](/blog/2025/12/19/kubernetes-v1-35-in-place-pod-resize-ga/) graduated to Stable in v1.35. Previously, when a running Pod requested a CPU or memory scale-up that exceeded the remaining allocatable headroom on its node, the Kubelet had to mark the Pod with the `PodResizePending` condition (`reason: Deferred`) and wait indefinitely for capacity to free up naturally.

With this feature `kube-scheduler` watches for running Pods whose resize requests are `Deferred` and actively preempts lower-priority Pods on the same node to clear the needed capacity.

This post explains why scheduler preemption for in-place resize matters for production clusters, how to try the feature out on a v1.38 cluster, what changed between Alpha and Beta, the new observability tools available to cluster operators, and what being enabled by default means for upgrades.

## Why this matters

In production clusters, operators constantly balance high resource utilization against the reliability of latency-sensitive and stateful workloads. Scheduler preemption for in-place Pod resize improves that trade-off in several practical ways:

* **Confident cluster bin-packing without idle buffers**: A common cost-optimization strategy is to fill unused node headroom with lower-priority workloads such as batch jobs, offline data processing, or best-effort tasks. Without resize preemption, those lower-priority Pods could consume the remaining space on a node and trap a critical service's scale-up request in the `Deferred` state during a traffic surge or memory spike—forcing operators to either leave expensive buffer capacity idle on every node or risk starving critical applications. With resize preemption, you can bin-pack unused space with lower-priority workloads while maintaining confidence that higher-priority Pods can still scale up when needed.
* **Non-disruptive Vertical Pod Autoscaler (VPA) scale-ups**: When controllers such as the [Vertical Pod Autoscaler](/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/) adjust container resources in place on a heavily utilized node, hitting a `Deferred` resize could only be resolved by evicting and rescheduling the *scaling-up* Pod itself (or waiting for a cluster autoscaler to spin up a larger node and recreate it)—defeating the zero-restart benefit of in-place vertical scaling. With scheduler preemption for in-place resize, Kubernetes instead preempts lower-priority Pods on the node, allowing the higher-priority workload to absorb its new resources in place without restarting.
* **Automated, policy-aware capacity reclamation**: Instead of operators manually evicting lower-priority Pods to unblock a stuck resize, `kube-scheduler` reclaims capacity automatically using the same priority and disruption controls clusters already rely on—honoring `PriorityClass` weights, `preemptionPolicy`, `PodDisruptionBudget`s, and graceful termination periods.

## Try it out in Kubernetes v1.38

Because the feature gate is enabled by default in Kubernetes v1.38, you no longer need a custom feature-gate configuration to test resize preemption locally.

### 1. Create a v1.38 `kind` cluster

Create a single-node [`kind`](https://kind.sigs.k8s.io/) cluster using a Kubernetes v1.38 node image:

```shell
kind create cluster --image kindest/node:v1.38.0
```

{{< note >}}
Make sure the node image corresponds to Kubernetes **v1.38** or later (such as `kindest/node:v1.38.0`), which runs both the control plane and Kubelet at v1.38 where `InPlacePodVerticalScalingSchedulerPreemption` is enabled by default. (If you are using another cluster setup, both the control plane and worker nodes should be on v1.38 or later.)
{{< /note >}}

Verify the node's allocatable CPU:

```shell
kubectl get nodes -o custom-columns=NAME:.metadata.name,ALLOCATABLE_CPU:.status.allocatable.cpu
```

In an 8-core local environment, the output looks like:

```shell
NAME                 ALLOCATABLE_CPU
kind-control-plane   8
```

(If your local machine exposes a different number of CPU cores, adjust the CPU requests in the manifest below so the two Pods together leave roughly 1 CPU of headroom.)

### 2. Deploy PriorityClasses and workloads

Save the following manifest as `preemption-demo.yaml`. It creates `high-priority` and `low-priority` PriorityClasses and deploys two Pods consuming `7` of `8` allocatable CPUs, leaving `1` CPU free:

```yaml
# preemption-demo.yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "High priority workload"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 1000
globalDefault: false
description: "Low priority workload"
---
apiVersion: v1
kind: Pod
metadata:
  name: low-priority-pod
spec:
  priorityClassName: low-priority
  containers:
  - name: worker
    image: nginx
    resources:
      requests:
        cpu: "3"
        memory: "500Mi"
      limits:
        cpu: "3"
        memory: "500Mi"
---
apiVersion: v1
kind: Pod
metadata:
  name: high-priority-pod
spec:
  priorityClassName: high-priority
  containers:
  - name: app
    image: nginx
    resources:
      requests:
        cpu: "4"
        memory: "1Gi"
      limits:
        cpu: "4"
        memory: "1Gi"
```

Apply the manifest and wait until both Pods are `Running`:

```shell
kubectl apply -f preemption-demo.yaml
kubectl get pods
```

Output:

```shell
NAME                READY   STATUS    RESTARTS   AGE
high-priority-pod   1/1     Running   0          10s
low-priority-pod    1/1     Running   0          10s
```

### 3. Test node-level policy and `FailedScheduling` warning events

Before allowing preemption, temporarily disable resize preemption on the node to observe the Beta `FailedScheduling` warning event:

```shell
kubectl patch node kind-control-plane --patch \
  '{"spec":{"podPreemptionPolicy":{"disableResizePreemption":["demo-override"]}}}'
```

Now request an in-place CPU scale-up on `high-priority-pod` from `4` to `6` CPU (+2 CPU delta, exceeding the `1` CPU of free headroom):

```shell
kubectl patch pod high-priority-pod --subresource resize --patch \
  '{"spec":{"containers":[{"name":"app","resources":{"requests":{"cpu":"6"},"limits":{"cpu":"6"}}}]}}'
```

Inspect the events on `high-priority-pod`:

```shell
kubectl get events --field-selector involvedObject.name=high-priority-pod
```

You will see `ResizeDeferred` from the Kubelet followed by a `FailedScheduling` warning event from `kube-scheduler` scoped strictly to the assigned node, while `low-priority-pod` remains untouched and `high-priority-pod` stays `PodScheduled=True`:

```shell
LAST SEEN   TYPE      REASON             OBJECT                  MESSAGE
5s          Warning   ResizeDeferred     pod/high-priority-pod   Pod resize OutOfcpu: ...
4s          Warning   FailedScheduling   pod/high-priority-pod   0/1 nodes are available: 1 node had resize preemption disabled. preemption: 0/1 nodes are available: 1 Preemption is not helpful for pod resize.
```

### 4. Re-enable resize preemption and observe automatic actuation

Remove the node-level override so `kube-scheduler` automatically re-evaluates the queued deferred resize:

```shell
kubectl patch node kind-control-plane --type=merge --patch \
  '{"spec":{"podPreemptionPolicy":null}}'
```

Inspect the events on `low-priority-pod` to confirm preemption:

```shell
kubectl get events --field-selector involvedObject.name=low-priority-pod
```

Output:

```shell
LAST SEEN   TYPE     REASON      OBJECT                 MESSAGE
4s          Normal   Preempted   pod/low-priority-pod   Preempted by pod <high-priority-pod-uid> on node kind-control-plane
4s          Normal   Killing     pod/low-priority-pod   Stopping container worker
```

Once `low-priority-pod` terminates and frees capacity, the Kubelet accepts the resize (setting `PodResizeInProgress` and clearing `PodResizePending`, along with `SchedulerEvaluationCompleted` if set by `kube-scheduler`) and actuates the change. Verify the resize events and the newly allocated CPU on `high-priority-pod`:

```shell
kubectl get events --field-selector involvedObject.name=high-priority-pod
```

```shell
LAST SEEN   TYPE      REASON            OBJECT                  MESSAGE
25s         Warning   ResizeDeferred    pod/high-priority-pod   Pod resize OutOfcpu: ...
3s          Normal    ResizeStarted     pod/high-priority-pod   Pod resize started: ...
3s          Normal    ResizeCompleted   pod/high-priority-pod   Pod resize completed: ...
```

Confirm the updated CPU allocation without any container restarts:

```shell
kubectl get pod high-priority-pod -o jsonpath='{.status.containerStatuses[0].allocatedResources.cpu}{"\n"}'
```

Output:

```shell
6
```

## What changed from Alpha to Beta

Graduating scheduler preemption for in-place Pod resize to Beta involved hardening the coordination loop between `kube-scheduler` and `Kubelet`, tightening preemption accuracy under contention, adding framework extensibility, and introducing production-ready observability.

### Enabled by default and Beta node-level preemption policy

The `InPlacePodVerticalScalingSchedulerPreemption` feature gate defaults to `true` in Kubernetes v1.38 across the control plane (`kube-apiserver`, `kube-scheduler`) and `Kubelet`. Along with the feature gate, the node-level `spec.podPreemptionPolicy.disableResizePreemption` field graduates to Beta, giving cluster operators and autoscalers a supported mechanism to opt individual nodes out of resize-triggered preemption.

Node-local Kubelet admission preemption applies only to system-critical Pods. Enabling this feature gate causes the Kubelet to bypass node-local admission preemption for critical-Pod resize requests and mark insufficient-capacity resizes as `Deferred`, centralizing and unifying resize preemption logic across all Pods (both critical and non-critical) in `kube-scheduler`. This ensures every resize preemption honors `PriorityClass` rules, `preemptionPolicy`, `PodDisruptionBudget`s, graceful termination periods, and node-level preemption policies.

### Tracking scheduler evaluation completion with `SchedulerEvaluationCompleted`

In Alpha, once `kube-scheduler` determined that a deferred resize fit on its node (either immediately or after preempted victims finished terminating), it intentionally kept the Pod parked in the scheduler's unschedulable queue until the Kubelet accepted the resize and cleared `PodResizePending`. Keeping already-evaluated Pods parked required specialized scale-up queueing hints to re-trigger evaluation if another workload claimed headroom in the meantime.

Kubernetes v1.38 replaces that parking model with an explicit coordination condition: **`SchedulerEvaluationCompleted`** (with `status: "True"`, `reason: "DeferredPodResize"`, and `observedGeneration`).

The Beta lifecycle works as follows:

1. **Scheduler evaluation completes**: When `kube-scheduler` confirms that a deferred resize fits on the Pod's assigned node, it completes the cycle through the `DeferredPodScheduling` bind path, patching `SchedulerEvaluationCompleted=True` (`reason: DeferredPodResize`) onto the Pod's status without re-binding the Pod, and cleanly removes the Pod from the scheduling queue.
2. **Stale generation protection**: If the Pod's `spec` is modified again (`metadata.generation` advances) while an evaluation is in flight, `kube-scheduler` detects the stale generation and re-evaluates the updated request instead of marking an outdated evaluation complete.
3. **Kubelet acceptance or retry signal**: The Kubelet does not wait for `SchedulerEvaluationCompleted` and can accept the resize as soon as node capacity becomes available. When the Kubelet accepts the resize (setting `PodResizeInProgress`) or the resize request is reverted, the Kubelet removes both `PodResizePending` and `SchedulerEvaluationCompleted`. If another workload—such as a higher-priority resize or a static Pod—consumed the freed capacity before acceptance, the Kubelet keeps `PodResizePending` (`reason: Deferred`) and **removes** `SchedulerEvaluationCompleted` (rather than setting it to `False`). Removing that condition immediately signals `kube-scheduler` to re-enqueue the Pod for another evaluation and preemption cycle.

### Preventing duplicate preemption without `nominatedNodeName`

For standard initial Pod placement, `kube-scheduler` sets `status.nominatedNodeName` on a preempting Pod so that subsequent scheduling cycles can detect terminating victims on the nominated node and avoid triggering redundant rounds of preemption. Because a resizing Pod is already bound to and running on its node, `nominatedNodeName` is intentionally left unset.

In Alpha, if a deferred resize Pod was re-evaluated while previously preempted victims on its node were still gracefully terminating, the absence of `nominatedNodeName` could allow duplicate preemption attempts—evicting more lower-priority Pods than necessary.

In Beta, `kube-scheduler` inspects the resizing Pod's `spec.nodeName` directly during preemption eligibility checks. While any lower-priority Pod on that assigned node is already terminating due to scheduler preemption (marked with the `DisruptionTarget` condition and `reason: PreemptionByScheduler`), duplicate preemption attempts are suppressed—across long termination grace periods and even across scheduler restarts.

### Accurate multi-resize resource accounting and victim reprieval

In the scheduler cache, a running Pod with a pending resize is accounted for at `max(desired, allocated, actual)` so newly arriving Pods cannot claim capacity reserved for an ongoing resize. However, when a node has *multiple* Pods in the `Deferred` state at the same time, counting *other* deferred Pods at their unfulfilled `desired` spec during fit checks and candidate victim reprieval overestimates physical node consumption compared to what the Kubelet actually enforces—potentially causing `kube-scheduler` to evict more lower-priority Pods than necessary.

Kubernetes v1.38 refines resource accounting for deferred resizes in three ways:

* **Consistent snapshot evaluation**: At the start of each scheduling cycle, `kube-scheduler` evaluates the resizing Pod using the exact resource state recorded in the node snapshot (without double-counting the Pod against the node's maximum Pod count, since it is already running on that node).
* **Deferred-resize accounting at `max(allocated, actual)`**: On every resource fit check for a resizing Pod (both initial evaluation and candidate victim reprieval), `kube-scheduler` evaluates the resizing Pod at `max(desired, allocated, actual)` while counting *other* `Deferred` Pods on the same node at `max(allocated, actual)`—ignoring their unactuated desired requests to match Kubelet resize admission. For example, consider a node where a mid-priority Pod currently uses 20% CPU with a deferred resize to 60%, a low-priority Pod uses 50% CPU, and a high-priority Pod requests a resize to 60% CPU. Even though the two desired targets sum to 120%, the high-priority target (60%) plus the mid-priority Pod's actual allocation (20%) is only 80%. `kube-scheduler` therefore preempts only the low-priority Pod and reprieves the mid-priority Pod, keeping it running in the `Deferred` state rather than unnecessarily evicting it.
* **Kubelet deferred retry ordering**: Kubelet also updates its local retry order for pending deferred resizes. Among Pods of equal priority, Pods eligible to preempt (`PreemptLowerPriority`) are prioritized ahead of `PreemptNever` Pods (after no-increase resizes and `PriorityClass`, and before QoS class and wait duration). This prevents a waiting `PreemptNever` Pod from jumping ahead and claiming capacity that an equal-priority preempting Pod just freed.

### Framework extensibility, custom profiles, and Workload-Aware Scheduling

Beta also cleans up how resize preemption integrates with the broader Kubernetes scheduling ecosystem:

* **Plugin opt-in via `RelevancePlugin`**: In Alpha, bypassing irrelevant placement plugins for already-bound resizing Pods relied on hardcoded checks scattered across individual built-in plugins. Beta introduces the `RelevancePlugin` interface in the [scheduler framework](/docs/concepts/scheduling-eviction/scheduling-framework/) so plugins explicitly declare whether they apply to deferred in-place resizes. Among default plugins, only `NodeName`, `DeferredPodScheduling`, `NodeResourcesFit`, and `DefaultPreemption` opt in; placement-only plugins (such as node affinity, taints and tolerations, Pod topology spread, and volume binding) and scheduler HTTP extenders are excluded by the framework. Custom and out-of-tree placement plugins are also skipped safely by default, while resize-aware custom plugins can opt in cleanly.
* **Custom scheduler profiles and opportunistic batching**: `kube-scheduler` now only queues deferred resize Pods for scheduler profiles that enable `DeferredPodScheduling` at both the `Filter` and `Bind` extension points, protecting custom profiles that intentionally omit the plugin. In addition, `DeferredPodScheduling` integrates with opportunistic scheduling batching so regular Pod placement retains full batching performance while deferred resize Pods are evaluated individually.
* **Workload-Aware Scheduling (`PodGroup`) compatibility**: Deferred resize Pods that belong to a `PodGroup` are queued, tracked during asynchronous preemption, and evaluated individually on their assigned node without disrupting `PodGroup` cache membership. When selecting victims on that node, `kube-scheduler` honors workload-aware preemption rules—such as preferring to evict standalone lower-priority Pods rather than disrupting an entire `PodGroup` (note that if a multi-node `PodGroup` is selected as a victim, evicting it can also preempt member Pods on other nodes).

## Production observability: Events and Prometheus metrics

A key requirement for Beta graduation was making resize preemption clearly visible to operators without distorting existing cluster scheduling SLIs.

### `FailedScheduling` warning events for deferred resizes

In Alpha, `kube-scheduler` did not emit `FailedScheduling` warning events for deferred resize Pods. In Beta, `kube-scheduler` emits `FailedScheduling` warning events whenever a scheduling cycle cannot immediately fit a deferred resize—both when preemption is triggered and in progress (reporting `found potential victims for pod resize on node <node>, preempting N victims`) and when preemption cannot proceed (for example, when resize preemption is disabled on the node via `node had resize preemption disabled`, or when evicting all eligible lower-priority Pods still cannot free enough headroom via `No preemption victims found for pod resize` / `Preemption is not helpful for pod resize`).

These events report status strictly against the Pod's single assigned node (`0/1 nodes are available...`) and never overwrite the Pod's `PodScheduled=True` condition or `nominatedNodeName`. Meanwhile, evicted victims continue to receive a `Preempted` event and the `DisruptionTarget` condition (`reason: PreemptionByScheduler`).

### Dedicated resize preemption metrics and `operation` labels

Kubernetes v1.38 adds dedicated Prometheus metrics on `kube-scheduler` for deferred resize cycles while isolating them from standard initial-placement metrics (such as `scheduler_schedule_attempts_total`, `scheduler_pod_scheduling_sli_duration_seconds`, and `scheduler_scheduling_algorithm_duration_seconds`):

* **New resize-specific metrics**:
  * `scheduler_resize_preemption_attempts_total` (Counter): Total preemption attempts initiated by deferred resize Pods.
  * `scheduler_resize_preemption_victims` (Histogram): Number of victims selected per deferred resize preemption.
  * `scheduler_resize_scheduling_algorithm_duration_seconds` (Histogram): Scheduling algorithm latency for deferred resize evaluations.
* **Operation-labeled queueing and preemption metrics**: Existing metrics—including `scheduler_queued_entities`, `scheduler_preemption_evaluation_duration_seconds`, `scheduler_preemption_execution_duration_seconds`, `scheduler_preemption_goroutines_execution_total`, and `scheduler_preemption_pdb_violations_total`—now carry an `operation` label distinguishing `"pod_resize"` from `"initial_placement"`. Incoming event handling metrics also record `event="AssignedPodResize"` when deferred resize Pods enter the scheduling queue.

## Operational considerations for Kubernetes v1.38

Because `InPlacePodVerticalScalingSchedulerPreemption` is enabled by default in v1.38, keep the following operational details in mind when upgrading:

* **Default-on preemption for deferred resizes**: Once upgraded to v1.38, a higher-priority Pod whose in-place resize is marked `Deferred` on a full node will automatically trigger preemption of lower-priority Pods on that node unless restricted by `PriorityClass` (`preemptionPolicy: Never`) or a node-level policy.
* **Upgrade both control plane and worker nodes**: For full Beta coordination—specifically Kubelet clearing `SchedulerEvaluationCompleted`, bypassing local critical-Pod admission preemption for resizes, and prioritizing preempting Pods ahead of `PreemptNever` Pods during retries—both the control plane (`kube-apiserver`, `kube-scheduler`) and worker node `Kubelet`s need the feature gate enabled. During rolling upgrades, mixed-version nodes running v1.37 without the gate enabled will not participate in the Kubelet side of this coordination until upgraded.
* **Opting out per node or cluster-wide**:
  * To disable resize preemption on specific nodes (for example, nodes managed by a controller that scales down lower-priority workloads or resizes nodes dynamically before resorting to eviction), set `spec.podPreemptionPolicy.disableResizePreemption` on the `Node`:

    ```yaml
    apiVersion: v1
    kind: Node
    metadata:
      name: batch-workload-node
    spec:
      podPreemptionPolicy:
        disableResizePreemption:
          - "cluster-autoscaler.kubernetes.io/disable-preemption"
          - "operator.example.com/policy-override"
    ```

    As long as `disableResizePreemption` is non-empty, resize-induced preemption is suppressed on that node; once all entries are removed, `kube-scheduler` automatically re-evaluates queued deferred resizes on that node.
  * To disable the feature cluster-wide during a phased rollout, set `--feature-gates=InPlacePodVerticalScalingSchedulerPreemption=false` on `kube-apiserver`, `kube-scheduler`, and `Kubelet`.

## What's next and getting involved

With Beta graduation and default-on enablement in Kubernetes v1.38, scheduler preemption for in-place Pod resize is ready for broader production testing as the community prepares for General Availability (GA). Your feedback on default behavior during upgrades, interactions with higher-level autoscalers like the [Vertical Pod Autoscaler](/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/), and the new Prometheus metrics will directly inform the graduation to Stable.

To learn more:

* Read the [Preemption for in-place Pod resize](/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption-for-in-place-pod-resize) documentation.
* Review [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/) and [Pod resize conditions](/docs/concepts/workloads/pods/pod-condition/#pod-resize-conditions).
* Read the design in [KEP-5836](https://www.kubernetes.dev/resources/keps/5836/).

If you try out scheduler preemption for in-place Pod resize in v1.38 or have feedback to share, join the conversation in [SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/) or [SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/)!
