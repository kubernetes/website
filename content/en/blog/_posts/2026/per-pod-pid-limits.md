---
layout: blog
title: "Kubernetes v1.38: Per-Pod PID Limits in Alpha"
slug: kubernetes-v1-38-per-pod-pid-limits
draft: true
author: >
  [Bhargavi Gudi](https://github.com/BhargaviGudi) (Red Hat),
  [Peter Hunt](https://github.com/haircommander) (Red Hat)
---

Kubernetes v1.38 introduces an Alpha feature that lets individual Pods set their
own process ID (PID) limits. This builds on the node-level PID limiting that
has been available since Kubernetes 1.14, filling a gap that cluster operators
and application developers have felt as workloads have grown more diverse.

## The problem: one limit fits all

Kubernetes nodes have a finite number of process IDs to share among all Pods
and system daemons. Since Kubernetes 1.14, cluster administrators can set a
per-pod PID budget through the kubelet's `podPidsLimit` configuration, capping
how many PIDs any single Pod can consume on a node. This protects the node from
runaway processes and fork bombs.

The node-level cap works well as a safety ceiling, but it has a limitation: it
applies equally to every Pod on the node. Modern clusters often host a mix of
workloads with very different PID requirements:

- **Restricted workloads** such as AI agent sandboxes or single-purpose
  microservices that run untrusted code and should be tightly contained.
- **Infrastructure Pods** such as monitoring agents, log collectors, and service
  mesh proxies that legitimately need more headroom.

Raising the node's `podPidsLimit` to accommodate infrastructure Pods also
relaxes the limit for untrusted workloads. Lowering it to contain untrusted
Pods may starve legitimate infrastructure Pods. Without per-pod granularity,
the administrator must choose between safety and functionality.

## The solution: `spec.resources.limits.pids`

Kubernetes v1.38, with the `PerPodPIDLimit` feature gate enabled, lets you set
a PID limit directly on a Pod using `spec.resources.limits.pids`. Note that
`pids` is a **limit-only** resource — `spec.resources.requests.pids` is not
supported and will be rejected by the API server.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: agent-sandbox
spec:
  resources:
    limits:
      pids: "512"
  containers:
  - name: agent
    image: sandbox-agent:latest
```

The kubelet enforces the **lower** of the two limits: the Pod's requested limit
and the node's `podPidsLimit`. A Pod can only restrict its PID budget further,
never exceed the node administrator's ceiling.

For example, if `podPidsLimit` is 4096 and `limits.pids` is 512, the Pod's
cgroup gets `pids.max = 512`. If `limits.pids` is 8192 (higher than the node
limit), the kubelet caps the effective limit at 4096 and emits a
`PIDLimitCapped` warning event on the Pod:

```
Requested PID limit 8192 exceeds node podPidsLimit; capped to 4096
```

If the node's `podPidsLimit` is `-1` (no node-level cap), the Pod's limit is
applied directly.

If a Pod does not set `limits.pids`, the existing node-level behavior is
unchanged.

## Real-world use cases

Application developers and security engineers working together can use this feature to address critical isolation scenarios:

**Containing untrusted workloads:** An AI agent sandbox or a CI runner that executes user-submitted code is capped at a low PID budget (for example, 256). Even if the agent is compromised and spawns runaway processes, the fork bomb is contained to that Pod's cgroup and cannot exhaust PIDs on the node or affect neighbouring Pods.

**Protecting infrastructure Pods:** A Fluent Bit log collector or a service mesh proxy runs alongside the sandbox on the same node with no `limits.pids` set. It continues to use the full node budget. Without per-pod limits, the only way to protect the infrastructure Pod was to raise the node limit for everyone — including the untrusted workload.

**Multi-tenant clusters:** A platform team hosting multiple tenant workloads on shared nodes can assign per-team PID budgets. High-trust tenants get generous limits; low-trust tenants get tight limits. The node-level ceiling still protects the node overall.

**Note:** The feature is behind the Alpha `PerPodPIDLimit` feature gate in Kubernetes v1.38. Enable it on the kube-apiserver and the kubelet to use it.

## Requirements

- **Kubernetes v1.38 or later**
- The `PerPodPIDLimit`
  [feature gate](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/)
  must be enabled on both the kube-apiserver and the kubelet.
- The node must run **Linux** with **cgroup v2**. PID cgroup limits are
  Linux-specific; on cgroup v1 nodes the kubelet rejects Pods that set
  `limits.pids` at admission. On Windows nodes the kubelet rejects Pods that
  set `limits.pids` regardless of the feature gate state.

The feature also integrates with the
[Node Declared Features](https://kubernetes.io/docs/concepts/scheduling-eviction/node-declared-features/)
framework. When the feature gate is enabled, the kubelet declares
`PerPodPIDLimit` in `node.status.declaredFeatures`, and the scheduler places
Pods that set `limits.pids` only on nodes that support it. This avoids
scheduling a Pod to a node where the kubelet would reject it.

## `pids` as a resource: what it is and is not

`pids` is a **limit-only** resource, similar to `swap` introduced in
[KEP-5359](https://www.kubernetes.dev/resources/keps/5359/).
A few important properties:

- **Pod-level only**: set under `spec.resources.limits`. Container-level
  `resources.limits.pids` and `spec.resources.requests.pids` are both rejected.
- **All containers share the limit**: every container in the Pod draws from the
  same PID pool.
- **Does not affect QoS**: the Pod's QoS class is still derived from CPU and
  memory. A Pod with only `limits.pids` and Guaranteed container resources stays
  Guaranteed.
- **Not scheduled as a resource**: the scheduler does not use `limits.pids` in
  bin-packing decisions; PID limits do not consume schedulable capacity.
- **Immutable on resize**: you cannot change `limits.pids` on a running Pod with
  in-place resize. Other container resources (CPU, memory) can still be resized
  on such a Pod normally.
- **Compatible with `hostPID: true`**: the PID cgroup limit is enforced
  independently of the PID namespace. A Pod with `hostPID: true` and
  `limits.pids: 1024` is still capped at 1024 PIDs in its cgroup, regardless
  of which PID namespace its processes share.

## Getting started

Here is a fuller example showing a trusted infrastructure Pod alongside a
restricted agent Pod on the same node (node `podPidsLimit: 4096`).

Trusted infrastructure Pod — no `limits.pids` set, inherits the node's 4096:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: log-collector
spec:
  containers:
  - name: fluent-bit
    image: fluent/fluent-bit:latest
```

Untrusted agent Pod — capped at 512 PIDs regardless of the node budget:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: agent-sandbox
spec:
  resources:
    limits:
      pids: "512"
  containers:
  - name: agent
    image: sandbox-agent:latest
```

The log collector runs with the full node budget of 4096. The agent sandbox is
capped at 512 regardless of how many processes it tries to spawn.

### Valid values

The `pids` value must be an integer between **128** and **16384**. The minimum
of 128 is based on measured PID usage of multi-container Pods with exec probes
and PreStop hooks. The maximum of 16384 reflects the upper bound observed in
managed environments. If a workload requires more than 16384 PIDs, per-pod
limits cannot be used — rely on the node-level `podPidsLimit` instead.

## Verifying the limit

After the Pod is running, you can verify the cgroup limit directly on the node.
Get the Pod's UID:

```shell
kubectl get pod agent-sandbox \
  -o jsonpath='{.metadata.uid}{"\n"}{.spec.nodeName}{"\n"}'
```

Then, on that node, read `pids.max` from the Pod's cgroup:

```shell
# Replace <pod-uid> with the UID from the previous command
POD_UID=<pod-uid>
find /sys/fs/cgroup -type d \
  \( -name "*pod${POD_UID}*" -o -name "*pod${POD_UID//-/_}*" \) \
  -exec cat {}/pids.max \; -quit
```

Expected output for the agent-sandbox Pod with `limits.pids: 512`:

```none
512
```

The kernel enforces this limit. Any attempt by the Pod to exceed 512 concurrent
PIDs will result in `fork: retry: Resource temporarily unavailable`.

To check whether the kubelet capped a higher requested limit, look for the
`PIDLimitCapped` event:

```shell
kubectl get events \
  --field-selector involvedObject.name=agent-sandbox,reason=PIDLimitCapped
```

Expected output when `limits.pids` exceeds the node's `podPidsLimit`:

```none
LAST SEEN   TYPE      REASON          OBJECT              MESSAGE
1s          Warning   PIDLimitCapped  pod/agent-sandbox   Requested PID limit 8192 exceeds node podPidsLimit; capped to 4096
```

## Alpha limitations

As an Alpha feature, there are a few known limitations planned for Beta:

- **Linux + cgroup v2 required**: The feature is Linux-only. Pods that set
  `limits.pids` are rejected on cgroup v1 nodes (kubelet admission, gate must
  be on) and on Windows nodes (kubelet admission, regardless of gate state).
  In mixed clusters the scheduler does not check the cgroup version, only the
  feature gate declaration — so a Pod can still be scheduled to a cgroup v1
  Linux node with the gate enabled, where the kubelet then rejects it.
- **No LimitRange support**: you cannot use a
  [LimitRange](https://kubernetes.io/docs/concepts/policy/limit-range/) to set a default or maximum
  `pids` value for a namespace. Admission webhooks or
  [ValidatingAdmissionPolicies](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
  can fill this gap in the meantime. LimitRange support is a Beta target.
- **Status not reported**: `status.resources` does not reflect the enacted
  `pids` limit (which can differ from the requested value when the node's
  `podPidsLimit` caps it). Reporting the enacted value is also a Beta target.
- **`cgroupsPerQOS: false`**: if the kubelet runs with this option, Pod-level
  cgroups are not created and the PID limit is silently not enforced, though the
  Pod is still admitted. This matches the existing behavior for other pod-level
  resources.
- **Gate rollback impacts running Pods**: if `PerPodPIDLimit` is disabled
  (for example, by turning off `TechPreviewNoUpgrade`) and the kubelet is
  restarted, it re-admits all running Pods. Pods that have
  `spec.resources.limits.pids` set are **rejected and marked Failed** because
  the field is no longer recognized. Pods without `limits.pids` are unaffected.
  Plan for this before enabling the feature on clusters running production
  workloads.

## What's next

For Beta (targeting v1.39), the plan includes:

- Enabling the feature gate by default
- LimitRange support for `pids`
- Reporting the enacted PID limit in `status.resources`
- Evaluating whether cgroup v2 should be expressed as a Node Declared Features
  requirement so that incompatible nodes are filtered at scheduling time

## Learn more

- [PID Limiting concept page](https://kubernetes.io/docs/concepts/policy/pid-limiting/) — covers
  node-level PID limiting with background and configuration details.
- [KEP-6063 issue](https://github.com/kubernetes/enhancements/issues/6063) — the enhancement tracking issue.
- [KEP-6063 proposal](https://www.kubernetes.dev/resources/keps/6063/) — full design rationale, test plan, and graduation criteria.
- [Process ID Limiting for Stability Improvements in Kubernetes 1.14](https://kubernetes.io/blog/2019/04/15/process-id-limiting-for-stability-improvements-in-kubernetes-1.14/) — the original node-level PID limiting blog post.

## How do I get involved?

This feature is driven by [SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).
You can find more details in [KEP-6063](https://www.kubernetes.dev/resources/keps/6063/).

Your feedback on this Alpha feature is invaluable. Try it out and share your
experience:

- Slack: [#sig-node](https://kubernetes.slack.com/messages/sig-node)
- [SIG Node mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-node)
- [Open issues and PRs](https://github.com/kubernetes/kubernetes/issues?q=label%3Asig%2Fnode+label%3Akind%2Ffeature)
