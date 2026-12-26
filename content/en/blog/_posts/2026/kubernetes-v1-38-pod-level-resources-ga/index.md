---
layout: blog
title: "Kubernetes v1.38: Pod-Level Resources Brings Simpler Management, Flexible Sharing, and In-Place Resizing"
draft: true
math: true
slug: kubernetes-v1-38-pod-level-resources-ga
author: >
  Narang Dixita Sohanlal (Google)
---

On behalf of SIG Node and the Kubernetes community, I am excited to share that
[Pod-level resource specifications](/docs/concepts/configuration/manage-resources-containers/#pod-level-resource-specification)
([KEP-2837](https://www.kubernetes.dev/resources/keps/2837/)) and
[in-place Pod-level resource resizing](/docs/tasks/configure-pod-container/resize-pod-resources/)
([KEP-5419](https://www.kubernetes.dev/resources/keps/5419/)) have both graduated
to **General Availability (GA)** in Kubernetes v1.38.

First introduced as Alpha in v1.32 and promoted to Beta in
[Kubernetes v1.34](/blog/2025/09/22/kubernetes-v1-34-pod-level-resources/), the
[`PodLevelResources`](/docs/reference/command-line-tools-reference/feature-gates/#PodLevelResources)
feature gate is now stable and locked on by default in v1.38, alongside
[`InPlacePodLevelResourcesVerticalScaling`](/docs/reference/command-line-tools-reference/feature-gates/#InPlacePodLevelResourcesVerticalScaling)
(Alpha in v1.35,
[Beta in v1.36](/blog/2026/04/30/kubernetes-v1-36-inplace-pod-level-resources-beta/)).
On Linux nodes, you can set CPU, memory, and
[huge pages](/docs/tasks/manage-hugepages/scheduling-hugepages/)
(`hugepages-<size>`) requests and limits directly at the Pod level
(`spec.resources`) with no extra cluster configuration required — backed by
Kubernetes Linux conformance test coverage. You can also resize Pod-level CPU
and memory in place without recreating your Pods.

## Why Pod-level resources?

Early Kubernetes modeled resource requests and limits exclusively at the
container level because the project grew up around Docker and single-container
isolation. In Docker, Linux cgroup controls mapped one-to-one onto individual
containers, so Kubernetes 1.0 naturally placed CPU and memory `requests` and
`limits` on each container spec — even though Kubernetes introduced the Pod as
the fundamental unit of scheduling and co-located execution. That mismatch was
easy to live with for single-container Pods, but over time Pods evolved into
composite execution units bundling sidecars (service mesh proxies, log shippers,
credential helpers) and multi-stage pipelines inside a shared lifecycle.
Forcing users to size every container individually in those Pods creates two
recurring problems:

* **Multi-sidecar workloads are hard to size up front.** Think of a web IDE
  running alongside helper tool sidecars, or an application paired with a
  service mesh proxy and log shipper. Predicting exact per-container CPU and
  memory for every sidecar often forces teams into a bad tradeoff:
  over-provision every sidecar and waste capacity, or cap them tightly and
  suffer avoidable throttling during brief spikes.
* **Uncoordinated peaks waste cluster capacity.** In multi-stage batch or
  AI/ML processing Pods, different containers tend to peak at different times
  (for example, data loading versus transformation). Sizing each container's
  requests and limits for its individual peak over-allocates cluster capacity
  and traps idle headroom inside one container while another container is
  starved.

Pod-level resources solves this by separating Pod-wide guarantees and ceilings
from optional per-container controls:

* **Pod-level requests (`spec.resources.requests`)** declare the aggregate
  capacity the scheduler reserves for the Pod on a node and govern its
  [Quality of Service (QoS) class](/docs/concepts/workloads/pods/pod-qos/) and
  OOM protection — without requiring you to guess requests for every helper or
  sidecar container.
* **Pod-level limits (`spec.resources.limits`)** enforce a single hard upper
  ceiling across all containers in the Pod combined, allowing containers to
  dynamically share unused headroom inside the Pod boundary.

Individual containers can still set their own requests or limits when they need
dedicated floors or per-container caps. Setting container-level resources alone
(as in a `Burstable` Pod without Pod-level limits) lets containers draw spare
capacity opportunistically from the **node**, but it cannot express resource
sharing inside a Pod boundary. Pod-level limits enforce that shared ceiling
across all containers in the Pod — and setting equal Pod-level CPU and memory
requests and limits even lets you run a `Guaranteed` QoS Pod without sizing
every sidecar individually.

{{< figure src="pod-level-vs-container-level.svg" alt="Side-by-side comparison of container-level only resources versus Pod-level resources for a two-container Pod with equal CPU requests and limits where app peaks at 1.0 CPU at T1 and sidecar peaks at 1.4 CPUs at T2 while combined usage stays within 2.0 CPUs. On the left, without Pod-level resources, each container must set its own requests and limits for its peak (1.0 plus 1.4 equals 2.4 CPUs total), leaving unused CPU trapped during each phase. On the right, with Pod-level resources, you set one shared 2.0 CPU Pod-level request and limit without guessing individual container sizes, simplifying configuration and saving 0.4 CPU." caption="Comparing equal CPU requests and limits: without Pod-level resources, you must size each container's request and limit for its own peak (1.0 + 1.4 = 2.4 CPUs total). With Pod-level resources, you configure one shared 2.0 CPU Pod-level request and limit without estimating per-container sizes — simplifying setup and saving 0.4 CPU." >}}

## Using Pod-level resources in practice

To use Pod-level resources, add `spec.resources` to your Pod manifest. You can
combine Pod-level requests and limits with optional container-level settings,
or omit per-container limits so containers dynamically share the Pod's headroom.

For example, consider a web IDE Pod with native sidecar tools. The Pod reserves
2 CPUs and 1 GiB of memory and caps combined usage at 4 CPUs and 2 GiB. The
main `ide` container sets its own request (1 CPU and 512 MiB) without a
container-level limit — guaranteeing a responsive floor under contention while
still letting it burst up to the Pod's ceiling — while the `shell` and
`build-helper` sidecars set small CPU requests (250m each) with no container
limits so they dynamically share whatever headroom remains inside the Pod's
limits. Both `ide` and `build-helper` also configure CPU `resizePolicy` rules,
which we will use in the next section:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dev-workspace
spec:
  resources:
    requests:
      cpu: "2"
      memory: "1Gi"
    limits:
      cpu: "4"
      memory: "2Gi"
  initContainers:
  - name: shell
    image: my-shell:v1
    restartPolicy: Always
    command: ["/usr/local/bin/shell-daemon"]
    resources:
      requests:
        cpu: "250m"
  - name: build-helper
    image: my-build-helper:v1
    restartPolicy: Always
    command: ["/usr/local/bin/build-helper"]
    resources:
      requests:
        cpu: "250m"
    resizePolicy:
    - resourceName: cpu
      restartPolicy: RestartContainer
  containers:
  - name: ide
    image: my-ide:v1
    resources:
      requests:
        cpu: "1"
        memory: "512Mi"
    resizePolicy:
    - resourceName: cpu
      restartPolicy: NotRequired
```

Here, Kubernetes schedules the Pod using its Pod-level requests (2 CPUs and
1 GiB of memory) and enforces the Pod-level limits (4 CPUs and 2 GiB of memory)
as a hard ceiling across all containers combined. Under CPU contention, `ide`
receives 4x the CPU weight of each sidecar, while its 512 MiB memory request is
factored into its out-of-memory protection; meanwhile, all three containers can
burst into unused Pod headroom without hitting rigid per-container caps.

Note why `shell` and `build-helper` specify small CPU requests here: in a Pod
with a Pod-level CPU limit, any container that omits `requests.cpu` gets its
CPU weight derived from the Pod-level CPU limit (4 CPUs here). Leaving CPU
requests unset on the sidecars while setting a smaller 1 CPU request on `ide`
would cause the unset sidecars to outweigh `ide` under CPU contention — so set
CPU requests on all containers when you want explicit CPU prioritization, or
omit container CPU requests on all of them to share equally.

## Resizing Pod-level resources in place

Using the same `/resize` subresource as container-level
[in-place Pod resize](/docs/concepts/configuration/manage-resources-containers/#pod-resize-inplace),
you can adjust `dev-workspace`'s Pod-level CPU or memory allocation without
deleting and recreating the Pod:

```shell
kubectl patch pod dev-workspace --subresource resize --patch \
  '{"spec":{"resources":{"requests":{"cpu":"3"},"limits":{"cpu":"6"}}}}'
```

Key behaviors to know when resizing Pod-level resources:

* **Container `resizePolicy` and inherited limits:** There is no Pod-level
  `resizePolicy` — updating the Pod cgroup never forces a Pod-wide restart. In
  the example above, `ide` (`NotRequired`) and `shell` expand in place with
  zero restarts. Because `build-helper` omitted an explicit container CPU limit,
  it inherited the Pod-level CPU limit as its effective ceiling, so the
  `kubelet` honors `build-helper`'s `RestartContainer` policy and restarts only
  `build-helper`.
* **Safe sequencing and status reporting:** When scaling up, the `kubelet`
  expands the Pod cgroup before updating containers; when scaling down, it
  shrinks containers before tightening the Pod cgroup. Progress is reported via
  `status.allocatedResources`, `status.resources`, and the existing
  `PodResizePending` and `PodResizeInProgress` conditions.
* **Adopting Pod-level resources on running Pods:** You can add CPU and memory
  in `spec.resources` to a running Pod that previously only specified
  container-level resources, provided the Pod's QoS class stays unchanged and
  container requests and limits fit within the new Pod-level values.
* **Runtime integration and boundaries:** Both containerd (v2.3.0 or later) and
  CRI-O (v1.33.0 or later) implement the CRI `UpdatePodSandboxResources` API so
  the `kubelet` keeps the runtime and NRI plugins in sync during a resize. Only
  CPU and memory can be resized in place, and once `spec.resources` (or an
  individual Pod-level request or limit) is set, it cannot be removed. See
  [Resize CPU and Memory Resources assigned to Pods](/docs/tasks/configure-pod-container/resize-pod-resources/#limitations)
  for the full set of limitations and walkthrough steps.

## OOM protection for Burstable Pods

When a Linux node runs out of memory, the kernel's out-of-memory (OOM) killer
uses each container's `oom_score_adj` value to decide which processes to
terminate first (a lower score provides stronger protection). For `Guaranteed`
and `BestEffort` Pods, the `kubelet` assigns fixed scores of -997 and 1000,
respectively. For `Burstable` Pods — such as `dev-workspace` above — the
`kubelet` computes each container's `oom_score_adj` from both its
container-level memory request and an equal share of any unallocated Pod-level
memory request:

```math
\text{remainingPerContainer} = \frac{\max(\text{podMemoryRequest} - \text{aggregateContainerMemoryRequests},\, 0)}{\text{containerCount}}
```

```math
\text{oom\_score\_adj} = 1000 - \frac{1000 \times (\text{containerMemoryRequest} + \text{remainingPerContainer})}{\text{nodeMemoryCapacity}}
```

This ensures that containers without explicit memory requests still benefit
from the Pod-level memory request rather than being targeted like `BestEffort`
workloads under node memory pressure, while regular containers with explicit
memory requests keep stronger protection than regular containers without them.
For native sidecar containers (`initContainers` with `restartPolicy: Always`),
the `kubelet` also caps `oom_score_adj` so it never exceeds the score of the
regular container with the smallest memory request.

## What's new since Beta?

Between Pod-level resources reaching Beta in v1.34 and both features graduating
to GA in v1.38, the community closed the major Beta gaps and hardened
integrations across the stack:

* **[In-place Pod-level resize](/docs/concepts/configuration/manage-resources-containers/#pod-resize-inplace)
  closed v1.34 Beta's biggest gap:** All four feature gates required in Beta —
  `PodLevelResources`, `InPlacePodLevelResourcesVerticalScaling`,
  `NodeDeclaredFeatures` (locked in v1.37), and `InPlacePodVerticalScaling`
  (permanently enabled, gate removed in v1.38) — are now stable with no feature
  flags required.
* **Predictable defaulting and validation hardening:** When `spec.resources` is
  set, Kubernetes now defaults omitted Pod-level requests and limits from
  container aggregates at Pod creation, falls back cleanly to container QoS
  when no QoS-relevant Pod-level compute resources are specified, validates
  init container limits against Pod-level limits, integrates with Dynamic
  Resource Allocation (DRA), and resolves partial-spec edge cases across
  LimitRanges, ResourceQuotas, HorizontalPodAutoscalers, and *Pod overhead*.
* **Node swap and Memory QoS support:** On Linux nodes using cgroup v2,
  Pod-level resources now integrates with
  [swap behaviors](/docs/concepts/cluster-administration/swap-memory-management/#swap-behaviors)
  (`LimitedSwap` applies a shared Pod-level swap limit rather than forcing
  per-container memory sizing) and `MemoryQoS` (`memory.high` throttling at the
  Pod cgroup level).
* **Linux conformance test coverage:** Kubernetes Linux conformance tests now
  verify core Pod-level resource specification and QoS behavior.

Although this post focuses on Linux cgroup enforcement, Pod-level resource
envelopes and in-place Pod-level resize are also a natural fit for virtual
kubelets and hypervisor-based container runtimes (for example, microVMs using
memory ballooning or vCPU hot-plug), where resources are managed at the sandbox
or guest boundary rather than purely through Linux cgroups.

## What cluster operators and tooling maintainers should know

* **Upgrade impact:** Upgrading to v1.38 does not change behavior for Pods that
  only specify container-level resources. Workloads already using Pod-level
  resources in Beta (default-on since v1.34) pick up the v1.38 defaulting,
  init-container limit validation (ratcheted for existing Pods), and
  `LimitedSwap` updates.
* **Update custom tooling that reads Pod specs:** Third-party schedulers,
  admission webhooks, or monitoring tools that previously summed
  `spec.containers[].resources` should account for `spec.resources` (Go tools
  can use `PodRequests` and `PodLimits` in
  `k8s.io/component-helpers/resource`).
* **Tracking adoption and resizes:** The `kubelet` exposes a temporary Alpha
  counter, `kubelet_pod_level_resources_admission_total`, so cluster operators
  can observe workload adoption of Pod-level versus container-level specs. For
  in-place resizes, the `kubelet` exposes `kubelet_pod_requested_resizes_total`
  and adds `container_resources` and `pod_resources` labels to
  `kubelet_pod_infeasible_resizes_total` and
  `kubelet_pod_resize_duration_milliseconds`.
* **Platform scope and admission rules:** Pod-level resources and in-place
  Pod-level resize are Linux-only features. The API server rejects Pods that
  specify `spec.resources` during admission when `spec.os.name` is set to
  `windows`; if a Pod omits `spec.os` and schedules onto a Windows node, the
  `kubelet` on that Windows node rejects it at admission. Cluster policies that
  enforce platform constraints may therefore want to require or automatically
  infer `spec.os` at admission time.

## The growing Pod-level ecosystem

With `spec.resources` and in-place Pod-level resize now stable for CPU and memory
(and `spec.resources` stable for `hugepages-<size>`), several capabilities are
building directly on top of this foundation:

* **[Pod-Level Resource Managers](/docs/concepts/resource-management/pod-level-resource-managers/)
  (Beta, opt-in):** Extends the `kubelet`'s Topology, CPU, and Memory Managers
  so latency-sensitive containers can get exclusive NUMA-aligned resources
  while sidecars share a Pod-isolated pool (see the
  [v1.37 Beta announcement](/blog/2026/09/15/kubernetes-v1-37-pod-level-resource-managers-beta/)).
* **[Per-Pod PID limits](/docs/concepts/policy/pid-limiting/)
  (`PerPodPIDLimit`, Alpha in v1.38,
  [KEP-6063](https://www.kubernetes.dev/resources/keps/6063/)):** Enforces a
  shared process ID limit across all containers in a Pod.
* **[Workload-controlled swap limits](/docs/concepts/cluster-administration/swap-memory-management/#workload-controlled-swap-limits)
  (`WorkloadControlledSwap`, Alpha in v1.38,
  [KEP-5359](https://www.kubernetes.dev/resources/keps/5359/)):** Lets
  workloads declare explicit `limits.swap`, including at the Pod level.
* **Looking ahead:** The community is also working on Pod-level
  `ephemeral-storage`
  ([KEP-6386](https://www.kubernetes.dev/resources/keps/6386/)) and
  [Vertical Pod Autoscaler (VPA) support](https://github.com/kubernetes/autoscaler/issues/7571)
  for Pod-level recommendations and in-place resizing.

## Getting started and learning more

Pod-level resources and in-place Pod-level resize are enabled by default in
Kubernetes v1.38 on Linux nodes. Explore the documentation to try them out or
dive into the details:

* [Resource Management for Pods and Containers: Pod-level resource specification](/docs/concepts/configuration/manage-resources-containers/#pod-level-resource-specification)
* [Assign Pod-level CPU and memory resources](/docs/tasks/configure-pod-container/assign-pod-level-resources/)
* [Resize CPU and Memory Resources assigned to Pods](/docs/tasks/configure-pod-container/resize-pod-resources/)
* [Swap memory management: LimitedSwap with Pod-level resources](/docs/concepts/cluster-administration/swap-memory-management/#limitedswap-pod-level-resources)
* [KEP-2837: Pod Level Resource Specifications](https://www.kubernetes.dev/resources/keps/2837/)
* [KEP-5419: In-Place Pod-Level Resources Vertical Scaling](https://www.kubernetes.dev/resources/keps/5419/)

## Acknowledgments

Graduating Pod-level resources and in-place Pod-level resize to GA was a
multi-release effort across SIG Node, SIG Scheduling, SIG Autoscaling, SIG API
Machinery, SIG Apps, and the containerd and CRI-O communities. Thank you to
everyone who contributed designs, code, runtime support, reviews, conformance
tests, and production feedback along the way.

Have questions or want to get involved in what's next? Join us in
[#sig-node](https://kubernetes.slack.com/messages/sig-node) on Kubernetes Slack
or on the
[SIG Node mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-node).
