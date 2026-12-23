---
title: Swap memory management
content_type: concept
weight: 10
---

<!-- overview -->

Kubernetes can be configured to use swap memory on a {{< glossary_tooltip text="node" term_id="node" >}},
allowing the kernel to free up physical memory by swapping out pages to backing storage.
This is useful for multiple use-cases.
For example, nodes running workloads that can benefit from using swap,
such as those that have large memory footprints but only access a portion of that memory at any given time.
It also helps prevent Pods from being terminated during memory pressure spikes, 
shields nodes from system-level memory spikes that might compromise its stability,
allows for more flexible memory management on the node, and much more.

To learn about configuring swap in your cluster, read
[Configuring swap memory on Kubernetes nodes](/docs/tutorials/cluster-management/provision-swap-memory/).

<!-- body -->

## Operating system support

* Linux nodes support swap; you need to configure each node to enable it.
  By default, the kubelet will **not** start on a Linux node that has swap enabled.
* Windows nodes require swap space.
  By default, the kubelet does **not** start on a Windows node that has swap disabled.

## How does it work?

There are a number of possible ways that one could envision swap use on a node.
If kubelet is already running on a node, it would need to be restarted after swap is provisioned in order to identify it.

When kubelet starts on a node in which swap is provisioned and available
(with the `failSwapOn: false` configuration), kubelet will:
- Be able to start on this swap-enabled node.
- Direct the Container Runtime Interface (CRI) implementation, often referred to as the container runtime,
to allocate zero swap memory to Kubernetes workloads by default.

Swap configuration on a node is exposed to a cluster admin via the
[`memorySwap` in the KubeletConfiguration](/docs/reference/config-api/kubelet-config.v1).
As a cluster administrator, you can specify the node's behaviour in the
presence of swap memory by setting `memorySwap.swapBehavior`.

### Swap behaviors

You need to pick a [swap behavior](/docs/reference/node/swap-behavior/) to
use. Different nodes in your cluster can use different swap behaviors.

The swap behaviors you can choose for Linux nodes are:

`NoSwap` (default)
: Workloads running as Pods on this node do not and cannot use swap.

`LimitedSwap`
: Kubernetes workloads can utilize swap memory.

`WorkloadControlledSwap`
: Kubernetes workloads can utilize swap memory only up to the swap limit that they set in
  `resources.limits.swap`. A workload that does not set a swap limit cannot use swap.
  This behavior requires the `WorkloadControlledSwap`
  [feature gate](/docs/reference/command-line-tools-reference/feature-gates/).
  See [workload-controlled swap limits](#workload-controlled-swap-limits).

{{< note >}}
If you choose the NoSwap behavior, and you configure the kubelet to tolerate
swap space (`failSwapOn: false`), then your workloads don't use any swap.

However, processes outside of Kubernetes-managed containers, such as systemd
services (and even the kubelet itself!) **can** utilize swap.
{{< /note >}}

You can read [configuring swap memory on Kubernetes nodes](/docs/tutorials/cluster-management/provision-swap-memory/) to learn about enabling swap for your cluster.

### Container runtime integration

The kubelet uses the container runtime API, and directs the container runtime to
apply specific configuration (for example, in the cgroup v2 case, `memory.swap.max`) in a manner that will
enable the desired swap configuration for a container. For runtimes that use control groups, or cgroups,
the container runtime is then responsible for writing these settings to the container-level cgroup.

## Workload-controlled swap limits {#workload-controlled-swap-limits}

{{< feature-state feature_gate_name="WorkloadControlledSwap" >}}

You can set the maximum amount of swap that a container or a Pod is allowed to use.
You set it as a limit for the `swap` resource, next to the limits for `cpu` and `memory`:

- `resources.limits.swap` on a container, including an init container, limits that container.
- `spec.resources.limits.swap` limits the whole Pod. This uses
  [pod-level resources](/docs/tasks/configure-pod-container/assign-pod-level-resources/).

The swap limit is separate from the memory limit. For example, a container with a memory
limit of 2Gi and a swap limit of 1Gi can use up to 2Gi of RAM and up to 1Gi of swap.

To use swap limits, enable the `WorkloadControlledSwap`
[feature gate](/docs/reference/command-line-tools-reference/feature-gates/) on the API server,
and on the kubelet of every node where the limits should apply.

### Configure a node for workload-controlled swap {#workload-controlled-swap-node}

To make swap opt-in for every Pod on a node, set the swap behavior of that node to
`WorkloadControlledSwap` in the kubelet configuration:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
failSwapOn: false
featureGates:
  WorkloadControlledSwap: true
memorySwap:
  swapBehavior: WorkloadControlledSwap
```

On this node, a container can use swap only if it has a swap limit, either its own or the Pod's.

### Set a swap limit {#set-a-swap-limit}

The container in this Pod can use up to 1Gi of swap:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: swap-limit-demo
spec:
  containers:
  - name: app
    image: busybox:1.28
    command: ["sleep", "3600"]
    resources:
      requests:
        memory: 1Gi
      limits:
        memory: 2Gi
        swap: 1Gi
```

The following rules apply to swap limits:

- You can set `swap` only in `limits`. The API server rejects `requests.swap`.
- A swap limit does not change the [QoS class](/docs/concepts/workloads/pods/pod-qos/) of the Pod.
  A Pod in the Guaranteed QoS class can use swap up to its limit.
- If both the Pod and a container set a swap limit, the limit of the container cannot be higher
  than the limit of the Pod.
- You cannot set a swap limit for a Windows Pod, or in the overhead of a Pod.
- LimitRange and ResourceQuota do not support the `swap` resource.
- The scheduler does not take swap limits into account. To run a Pod on a node that has swap,
  use node labels or taints, as described in [swap-aware scheduling](#swap-aware-scheduling).
- The sum of the swap limits of the Pods on a node can be larger than the swap capacity of the node.

### How the kubelet determines the swap limit {#swap-limit-precedence}

For each container, the kubelet uses the first of the following that is set:

1. The swap limit of the container.
1. The swap limit of the Pod. Containers that do not set their own swap limit share the limit of the Pod.
1. The default of the swap behavior of the node.

The outcome depends on the swap behavior of the node:

| Swap limit of the container or Pod | `NoSwap` | `LimitedSwap` | `WorkloadControlledSwap` |
| --- | --- | --- | --- |
| Not set | No swap | The [calculated limit](#how-is-the-swap-limit-being-determined-with-limitedswap) | No swap |
| Set to more than zero | No swap | Swap up to the limit that you set | Swap up to the limit that you set |
| Set to `0` | No swap | No swap | No swap |

{{< note >}}
On a `LimitedSwap` node, when a Pod sets
[pod-level resources](/docs/tasks/configure-pod-container/assign-pod-level-resources/)
(`spec.resources`) for CPU or memory without setting `spec.resources.limits.swap`, the kubelet
still sets the Pod's cgroup swap limit to the calculated `LimitedSwap` value (for example, `0` for
a Guaranteed Pod). Because the Pod's cgroup limit also caps every container inside it, a container's
own `resources.limits.swap` cannot exceed that Pod cap, and the kubelet records a
`SwapLimitNotEnforced` warning event if it does. To use swap above the calculated cap (or at all
in a Guaranteed Pod with pod-level CPU or memory resources), set `spec.resources.limits.swap` on
the Pod as well.
{{< /note >}}

If a Pod with a swap limit runs on a node that cannot enforce the limit (for example, a node with
the `NoSwap` behavior or a node that uses cgroup v1), the Pod still starts and its containers run
without swap. The kubelet records a `SwapLimitNotEnforced` warning event for the Pod.

### Share a swap limit between the containers of a Pod {#pod-level-swap-limit}

This Pod sets a swap limit of 200Mi for the whole Pod, and two of its containers
set their own swap limit:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-swap-limit-demo
spec:
  resources:
    limits:
      memory: 512Mi
      swap: 200Mi
  containers:
  - name: worker
    image: busybox:1.28
    command: ["sleep", "3600"]
    resources:
      requests:
        memory: 64Mi
      limits:
        memory: 128Mi
        swap: 64Mi
  - name: cache
    image: busybox:1.28
    command: ["sleep", "3600"]
    resources:
      requests:
        memory: 64Mi
      limits:
        memory: 128Mi
        swap: "0"
  - name: helper
    image: busybox:1.28
    command: ["sleep", "3600"]
    resources:
      requests:
        memory: 64Mi
      limits:
        memory: 128Mi
```

The `worker` container can use up to 64Mi of swap and the `cache` container cannot use swap.
The `helper` container does not set a swap limit, so it can use up to the 200Mi of the Pod.
Together, the containers cannot use more than 200Mi of swap.

### Resize swap limits in place {#resize-swap-limits}

You can change the swap limit of a running Pod through the `resize` subresource, in the same way as
you [resize CPU and memory](/docs/tasks/configure-pod-container/resize-container-resources/).
The kubelet applies the new limit without restarting the container. For example:

```shell
kubectl patch pod swap-limit-demo --subresource resize --patch \
  '{"spec":{"containers":[{"name":"app", "resources":{"limits":{"swap":"2Gi"}}}]}}'
```

If you lower a swap limit below the amount of swap that is in use, the kubelet keeps the resize
in progress and applies the new limit once the swap usage has dropped below it. While waiting,
the `PodResizeInProgress` condition reports reason `Error` and the kubelet emits a `ResizeError`
event; this is expected, and the kubelet continues to retry the resize.

With the feature gate enabled, you can also resize the memory request of a container that uses
swap on a node with the `LimitedSwap` behavior. The kubelet recalculates the swap limit of that
container. The kubelet still rejects three kinds of resize as infeasible:

- a change to the pod-level memory request of a Pod that has no pod-level swap limit
- a change that makes the memory request of a container equal to its memory limit,
  when neither the container nor the Pod has a swap limit
- a change to a swap limit on a node where swap is disabled

### Swap limits in the Pod status {#swap-limit-status}

The Pod status reports the swap limits that the kubelet has applied:
`status.containerStatuses[*].resources.limits.swap` for containers that set their own swap limit,
and `status.resources.limits.swap` for the Pod. A container that inherits the Pod's swap limit
does not report it in container status. A swap limit that the kubelet has not applied,
for example on a node with the `NoSwap` behavior, does not appear in the status.

## Observability for swap use

### Node and container level metric statistics

Kubelet now collects node and container level metric statistics,
which can be accessed at the `/metrics/resource` (which is used mainly by monitoring
tools like Prometheus) and `/stats/summary` (which is used mainly by Autoscalers) kubelet HTTP endpoints.
This allows clients who can directly request the kubelet to
monitor swap usage and remaining swap memory when using `LimitedSwap`.
Additionally, a `machine_swap_bytes` metric has been added to cadvisor to show
the total physical swap capacity of the machine.
See [this page](/docs/reference/instrumentation/node-metrics/) for more info.

For example, these `/metrics/resource` are supported:
- `node_swap_usage_bytes`: Current swap usage of the node in bytes.
- `container_swap_usage_bytes`: Current amount of the container swap usage in bytes.
- `container_swap_limit_bytes`: Current amount of the container swap limit in bytes.

### Using `kubectl top --show-swap`

Querying metrics is valuable, but somewhat cumbersome, as these metrics
are designed to be used by software rather than humans.
In order to consume this data in a more user-friendly way,
the `kubectl top` command has been extended to support swap metrics, using the `--show-swap` flag.

In order to receive information about swap usage on nodes, `kubectl top nodes --show-swap` can be used:
```shell
kubectl top nodes --show-swap
```

This will result in an output similar to:
```
NAME    CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)   SWAP(bytes)    SWAP(%)       
node1   1m           10%      2Mi             10%         1Mi            0%   
node2   5m           10%      6Mi             10%         2Mi            0%   
node3   3m           10%      4Mi             10%         <unknown>      <unknown>   
```

In order to receive information about swap usage by pods, `kubectl top pods --show-swap` can be used:
```shell
kubectl top pod -n kube-system --show-swap
```

This will result in an output similar to:
```
NAME                                      CPU(cores)   MEMORY(bytes)   SWAP(bytes)
coredns-58d5bc5cdb-5nbk4                  2m           19Mi            0Mi
coredns-58d5bc5cdb-jsh26                  3m           37Mi            0Mi
etcd-node01                               51m          143Mi           5Mi
kube-apiserver-node01                     98m          824Mi           16Mi
kube-controller-manager-node01            20m          135Mi           9Mi
kube-proxy-ffgs2                          1m           24Mi            0Mi
kube-proxy-fhvwx                          1m           39Mi            0Mi
kube-scheduler-node01                     13m          69Mi            0Mi
metrics-server-8598789fdb-d2kcj           5m           26Mi            0Mi   
```

### Nodes to report swap capacity as part of node status

A new node status field is now added, `node.status.nodeInfo.swap.capacity`, to report the swap capacity of a node.

As an example, the following command can be used to retrieve the swap capacity of the nodes in a cluster:
```shell
kubectl get nodes -o go-template='{{range .items}}{{.metadata.name}}: {{if .status.nodeInfo.swap.capacity}}{{.status.nodeInfo.swap.capacity}}{{else}}<unknown>{{end}}{{"\n"}}{{end}}'
```

This will result in an output similar to:
```
node1: 21474836480
node2: 42949664768
node3: <unknown>
```

{{< note >}}

The `<unknown>` value indicates that the `.status.nodeInfo.swap.capacity` field is not set for that Node.
This probably means that the node does not have swap provisioned, or less likely,
that the kubelet is not able to determine the swap capacity of the node.

{{< /note >}}

### Swap discovery using Node Feature Discovery (NFD) {#node-feature-discovery}

[Node Feature Discovery](https://github.com/kubernetes-sigs/node-feature-discovery)
is a Kubernetes addon for detecting hardware features and configuration.
It can be utilized to discover which nodes are provisioned with swap.

As an example, to figure out which nodes are provisioned with swap,
use the following command:
```shell
kubectl get nodes -o jsonpath='{range .items[?(@.metadata.labels.feature\.node\.kubernetes\.io/memory-swap)]}{.metadata.name}{"\t"}{.metadata.labels.feature\.node\.kubernetes\.io/memory-swap}{"\n"}{end}'
```

This will result in an output similar to:
```
k8s-worker1: true
k8s-worker2: true
k8s-worker3: false
```

In this example, swap is provisioned on nodes `k8s-worker1` and `k8s-worker2`, but not on `k8s-worker3`.

## Risks and caveats

{{< caution >}}

It is deeply encouraged to encrypt the swap space.
See Memory-backed volumes [memory-backed volumes](#memory-backed-volumes) for more info.

{{< /caution >}}

Having swap available on a system reduces predictability.
While swap can enhance performance by making more RAM available, swapping data
back to memory is a heavy operation, sometimes slower by many orders of magnitude,
which can cause unexpected performance regressions.
Furthermore, swap changes a system's behaviour under memory pressure.
Enabling swap increases the risk of noisy neighbors,
where Pods that frequently use their RAM may cause other Pods to swap.
In addition, since swap allows for greater memory usage for workloads in Kubernetes that cannot be predictably accounted for,
and due to unexpected packing configurations,
the scheduler currently does not account for swap memory usage.
This heightens the risk of noisy neighbors.

The performance of a node with swap memory enabled depends on the underlying physical storage.
When swap memory is in use, performance will be significantly worse in an I/O
operations per second (IOPS) constrained environment, such as a cloud VM with
I/O throttling, when compared to faster storage mediums like solid-state drives
or NVMe.
As swap might cause IO pressure, it is recommended to give a higher IO latency
priority to system critical daemons. See the relevant section in the
[recommended practices](#good-practice-for-using-swap-in-a-kubernetes-cluster) section below.

### Memory-backed volumes

On Linux nodes, memory-backed volumes (such as [`secret`](/docs/concepts/configuration/secret/)
volume mounts, or [`emptyDir`](/docs/reference/storage/volume-types/#emptydir) with `medium: Memory`)
are implemented with a `tmpfs` filesystem.
The contents of such volumes should remain in memory at all times, hence should
not be swapped to disk.
To ensure the contents of such volumes remain in memory, the `noswap` tmpfs option
is being used.

The Linux kernel officially supports the `noswap` option from version 6.3 (more info
can be found in [Linux Kernel Version Requirements](/docs/reference/node/kernel-version-requirements/#requirements-other)).
However, the different distributions often choose to backport this mount option to older
Linux versions as well.

In order to verify whether the node supports the `noswap` option, the kubelet will do the following:
* If the kernel's version is above 6.3 then the `noswap` option will be assumed to be supported.
* Otherwise, kubelet would try to mount a dummy tmpfs with the `noswap` option at startup.
  If kubelet fails with an error indicating of an unknown option, `noswap` will be assumed
  to not be supported, hence will not be used.
  A kubelet log entry will be emitted to warn the user about memory-backed volumes might swap to disk.
  If kubelet succeeds, the dummy tmpfs will be deleted and the `noswap` option will be used.
  * If the `noswap` option is not supported, kubelet will emit a warning log entry,
    then continue its execution.

See [Configuring swap memory on Kubernetes nodes](/docs/tutorials/cluster-management/provision-swap-memory/) for an example of setting up swap.
However, handling encrypted swap is not within the scope of kubelet;
rather, it is a general OS configuration concern and should be addressed at that level.
It is the administrator's responsibility to provision encrypted swap to mitigate this risk.

### Evictions

Configuring memory eviction thresholds for swap-enabled nodes can be tricky.

With swap being disabled, it is reasonable to configure kubelet's eviction thresholds
to be a bit lower than the node's memory capacity.
The rationale is that we want Kubernetes to start evicting Pods before the node runs out of memory
and invokes the Out Of Memory (OOM) killer, since the OOM killer is not Kubernetes-aware,
therefore does not consider things like QoS, pod priority, or other Kubernetes-specific factors.

With swap enabled, the situation is more complex.
In Linux, the `vm.min_free_kbytes` parameter defines the memory threshold for the kernel
to start aggressively reclaiming memory, which includes swapping out pages.
If the kubelet's eviction thresholds are set in a way that eviction would take place
before the kernel starts reclaiming memory, it could lead to workloads never
being able to swap out during node memory pressure.
However, setting the eviction thresholds too high could result in the node running out of memory
and invoking the OOM killer, which is not ideal either.

To address this, it is recommended to set the kubelet's eviction thresholds
to be slightly lower than the `vm.min_free_kbytes` value.
This way, the node can start swapping before kubelet would start evicting Pods,
allowing workloads to swap out unused data and preventing evictions from happening.
On the other hand, since it is just slightly lower, kubelet is likely to start evicting Pods
before the node runs out of memory, thus avoiding the OOM killer.

The value of `vm.min_free_kbytes` can be determined by running the following command on the node:
```shell
cat /proc/sys/vm/min_free_kbytes
```

### Unutilized swap space

Under the `LimitedSwap` behavior, when no explicit [swap limit](#workload-controlled-swap-limits)
is set, the amount of swap available to a Pod is determined automatically,
based on the proportion of the memory requested relative to the node's total memory
(For more details, see the [section below](#how-is-the-swap-limit-being-determined-with-limitedswap)).

This design means that usually there would be some portion of swap that will remain
restricted for Kubernetes workloads.
For example, without an explicit `limits.swap`, `LimitedSwap` does not permit swap use for
Pods in the Guaranteed {{< glossary_tooltip text="QoS class" term_id="qos-class" >}}, so
the amount of swap that's proportional to the memory request for Guaranteed pods would
remain unused by Kubernetes workloads.

This behavior carries some risk in a situation where many pods are not eligible for swapping.
On the other hand, it effectively keeps some system-reserved amount of swap memory that can be used by processes
outside of Kubernetes' scope, such as system daemons and even kubelet itself.

## Good practice for using swap in a Kubernetes cluster

### Disable swap for system-critical daemons

During the testing phase and based on user feedback, it was observed that the performance
of system-critical daemons and services might degrade.
This implies that system daemons, including the kubelet, could operate slower than usual.
If this issue is encountered, it is advisable to configure the cgroup of the system slice
to prevent swapping (i.e., set `memory.swap.max=0`).

### Protect system-critical daemons for I/O latency

Swap can increase the I/O load on a node.
When memory pressure causes the kernel to rapidly swap pages in and out,
system-critical daemons and services that rely on I/O operations may
experience performance degradation.

To mitigate this, it is recommended for systemd users to prioritize the system slice in terms of I/O latency.
For non-systemd users,
setting up a dedicated cgroup for system daemons and processes and prioritizing I/O latency in the same way is advised.
This can be achieved by setting `io.latency` for the system slice,
thereby granting it higher I/O priority.
See [cgroup's documentation](https://www.kernel.org/doc/Documentation/admin-guide/cgroup-v2.rst) for more info.

### Swap and control plane nodes

The Kubernetes project recommends running control plane nodes without any swap space configured.
The control plane primarily hosts Guaranteed QoS Pods, so swap can generally be disabled.
The main concern is that swapping critical services on the control plane could negatively impact performance.

### Use of a dedicated disk for swap

The Kubernetes project recommends using encrypted swap, whenever you run nodes with swap enabled.
If swap resides on a partition or the root filesystem, workloads may interfere
with system processes that need to write to disk.
When they share the same disk, processes can overwhelm swap,
disrupting the I/O of kubelet, container runtime, and systemd, which would impact other workloads.
Since swap space is located on a disk, it is crucial to ensure the disk is fast enough for the intended use cases.
Alternatively, one can configure I/O priorities between different mapped areas of a single backing device.

### Swap-aware scheduling

Kubernetes {{< skew currentVersion >}} does not support allocating Pods to nodes in a way that accounts
for swap memory usage. The scheduler typically uses _requests_ for infrastructure resources
to guide Pod placement, and Pods do not request swap space; they just request `memory`.
This means that the scheduler does not consider swap memory when making scheduling decisions.
While this is something we are actively working on, it is not yet implemented.

In order for administrators to ensure that Pods are not scheduled on nodes
with swap memory unless they are specifically intended to use it,
Administrators can taint nodes with swap available to protect against this problem.
Taints will ensure that workloads which tolerate swap will not spill onto nodes without swap under load.

### Selecting storage for optimal performance

The storage device designated for swap space is critical to maintaining system responsiveness
during high memory usage.
Rotational hard disk drives (HDDs) are ill-suited for this task as their mechanical nature introduces significant latency,
leading to severe performance degradation and system thrashing.
For modern performance needs, a device such as a Solid State Drive (SSD) is probably the appropriate choice for swap,
as its low-latency electronic access minimizes the slowdown.


## Swap behavior details

### How is the swap limit being determined with LimitedSwap?

The configuration of swap memory, including its limitations, presents a significant
challenge. Not only is it prone to misconfiguration, but as a system-level property, any
misconfiguration could potentially compromise the entire node rather than just a specific
workload. To mitigate this risk and ensure the health of the node, we have implemented
Swap with automatic configuration of limitations.

The rules and formula below apply when no explicit `limits.swap` is set on the container or Pod.
With the `WorkloadControlledSwap` feature gate enabled, an explicit
[swap limit](#workload-controlled-swap-limits) overrides these automatic `LimitedSwap` rules.

With `LimitedSwap`, when no explicit swap limit is set, Pods that do not fall under the Burstable QoS classification (i.e.
`BestEffort`/`Guaranteed` QoS Pods) are prohibited from utilizing swap memory.
`BestEffort` QoS Pods exhibit unpredictable memory consumption patterns and lack
information regarding their memory usage, making it difficult to determine a safe
allocation of swap memory.
Conversely, `Guaranteed` QoS Pods are typically employed for applications that rely on the
precise allocation of resources specified by the workload, with memory being immediately available.
To maintain the aforementioned security and node health guarantees,
these Pods are not permitted to use swap memory automatically when `LimitedSwap` is in effect.
In addition, high-priority pods are not permitted to use swap automatically in order to ensure the memory
they consume always resides in RAM, hence ready to use.

Prior to detailing the calculation of the swap limit, it is necessary to define the following terms:
* `nodeTotalMemory`: The total amount of physical memory available on the node.
* `totalPodsSwapAvailable`: The total amount of swap memory on the node that is available for use by Pods (some swap memory may be reserved for system use).
* `containerMemoryRequest`: The container's memory request.

Swap limitation is configured as:  
( `containerMemoryRequest` / `nodeTotalMemory` ) × `totalPodsSwapAvailable`

In other words, the amount of swap that a container is able to use is proportionate to its
memory request, the node's total physical memory and the total amount of swap memory on
the node that is available for use by Pods.

It is important to note that, for containers within Burstable QoS Pods that do not set an explicit
`limits.swap`, it is possible to opt-out of swap usage by specifying memory requests that are equal
to memory limits. Containers configured in this manner will not have access to swap memory.

### LimitedSwap with Pod-level resources {#limitedswap-pod-level-resources}

When a Pod uses [Pod-level resources](/docs/concepts/configuration/manage-resources-containers/#pod-level-resource-specification)
on a Linux node configured with cgroup v2 and `LimitedSwap`, the kubelet enforces
swap limits at both the Pod cgroup and container cgroup levels.

A Pod with Pod-level resources is eligible for swap only if it has `Burstable`
QoS, is not a critical Pod, has a non-zero effective memory request, and its
effective Pod memory request does not equal its effective Pod memory limit.
Ineligible Pods (including `Burstable` Pods whose Pod-level memory request equals
their Pod-level memory limit) receive no swap (`memory.swap.max` is set to `0`)
at both the Pod and container levels.

For an eligible Pod, `podMemoryRequest` is the Pod's effective memory request
excluding Pod overhead (`spec.resources.requests.memory` when set, or the
aggregate container memory request otherwise). The Pod cgroup's swap limit is
configured using the same proportional formula:

( `podMemoryRequest` / `nodeTotalMemory` ) × `totalPodsSwapAvailable`

Inside an eligible Pod, each container's swap limit depends on its memory
specification and remains bounded by the parent Pod cgroup's swap limit:

{{< table caption="Container swap behavior inside a swap-eligible Pod with Pod-level resources" >}}
| Container memory specification | Container swap behavior |
| --- | --- |
| No memory request or limit | Shares the Pod's swap limit (`memory.swap.max` set to `max`) when `spec.resources.requests.memory` is set; otherwise no swap (`0`). |
| Memory request less than limit, or memory request only | Proportional to `containerMemoryRequest`, bounded by the Pod cgroup's swap limit. |
| Memory request equal to limit | Opts out of swap (`memory.swap.max` set to `0`). |
| Ephemeral container | No swap (`memory.swap.max` set to `0`). |
{{< /table >}}


## {{% heading "whatsnext" %}}

- To learn about managing swap on Linux nodes, read
  [configuring swap memory on Kubernetes nodes](/docs/tutorials/cluster-management/provision-swap-memory/).
- You can check out a [blog post about Kubernetes and swap](/blog/2025/03/25/swap-linux-improvements/)
- For background information, please see the original KEP, [KEP-2400](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/2400-node-swap),
and its [design](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/2400-node-swap/README.md).
