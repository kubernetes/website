---
layout: blog
title: "Kubernetes v1.38: NUMA Utilization-Aware Topology Manager Policy Options"
draft: true
math: true # for formulae
slug: kubernetes-v1-38-topology-manager-numa-utilization
author: >
  Swati Sehgal (Red Hat)
---

Kubernetes v1.38 adds two Alpha _topology manager_ policy options,
`numa-allocation-strategy` and `numa-score-weights`, which let the kubelet take
NUMA node *utilization* into account when it decides where a pod's CPUs, memory
and devices should come from.

Until the v1.38 release, the Topology Manager chose between equally good NUMA
nodes with a tiebreak that had nothing to do with the state of the machine. This
post explains what that tiebreak costs you, what the new options do, and how to
try them out.

## The tiebreak nobody chose

The Topology Manager is the kubelet component that keeps resource allocation
NUMA-aligned. It collects *topology hints* from the CPU Manager, the Memory
Manager and the Device Manager, merges them, and settles on one NUMA affinity
for the pod or container being admitted.

When it merges those hints, it ranks the candidates on structural properties
only:

1. Does the candidate satisfy the policy's topology constraint (is it
   *preferred*)?
2. How many NUMA nodes does the affinity span (*narrowest*), and, if you enabled
   [`prefer-closest-numa-nodes`](/docs/tasks/administer-cluster/topology-manager/#policy-option-prefer-closest-numa-nodes),
   how far apart are they (*closest*)?

Those two rules are often not enough to separate the candidates. On a two-socket
machine, a pod that fits comfortably on either NUMA node produces two hints that
are the same width and the same distance. Something still has to pick one, and
by default that something is "the mask with the lower-numbered bits set".

That fallback is arbitrary with respect to the machine. The NUMA node it picks
may be nearly full while its sibling sits empty. Repeated over a sequence of
admissions, it concentrates workloads on the low-numbered NUMA nodes until they
are exhausted, no matter what the operator actually wants.

Consider a node with two NUMA nodes of four CPUs each, where CPU 0 is reserved
for system daemons:

{{< figure
  src="numa-baseline.svg"
  alt="Two NUMA nodes of four CPUs each, with cpu 0 reserved for system daemons and every other CPU free"
  caption="A node with two NUMA nodes, before any pods are admitted"
  class="diagram-large"
>}}

Admit a Guaranteed pod asking for 2 exclusive CPUs, then a second asking for 1.
Both land on NUMA node 0:

{{< figure
  src="numa-default-tiebreak.svg"
  alt="Both pods allocated on NUMA node 0, which is now fully allocated, while NUMA node 1 is empty"
  caption="The lowest-ID tiebreak places both pods on NUMA node 0"
  class="diagram-large"
>}}

This *looks* like a packing policy, and for operators who want packing it is the
right answer. The problem is that it is not a policy at all: it is a side effect
of the lowest-ID tiebreak. Operators who wanted the opposite have had no way to ask
for it, and operators who want packing have had no guarantee they will keep
getting it.

This gap was reported in
[kubernetes/kubernetes#125453](https://github.com/kubernetes/kubernetes/issues/125453).
It bites hardest on modern multi-die CPUs that expose several NUMA domains per
socket (for example with sub-NUMA clustering enabled), where piling every pod
onto one compute die leaves the others idle and causes uneven turbo behavior and
thermal throttling for latency-sensitive workloads.

## Two strategies, and the one that changes nothing

`numa-allocation-strategy` turns that fallback into a decision you control. It
accepts three values:

* **`none`** (the default). Scores are ignored and NUMA node selection behaves
  exactly as it does today. Setting this explicitly is the same as leaving the
  option out.
* **`most-allocated`**. Prefer the NUMA nodes that are already the most heavily
  allocated. This packs workloads together, so whole NUMA nodes stay free for
  later pods that need them, and unused nodes can drop into deeper power-saving
  states.
* **`least-allocated`**. Prefer the NUMA nodes that are the least heavily
  allocated. This spreads workloads out, which is what you want on multi-die
  processors where concentrating pods on one die leaves the rest unused.

`none` being the default is the important part: if you do not opt in, nothing
about your cluster changes.

## Seeing it work

Here is the same two-NUMA-node machine, driven by two Guaranteed pods.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-test-1
spec:
  containers:
  - name: test-1
    image: registry.k8s.io/pause:3.10
    resources:
      requests:
        memory: "200Mi"
        cpu: 2
      limits:
        memory: "200Mi"
        cpu: 2
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-test-2
spec:
  containers:
  - name: test-2
    image: registry.k8s.io/pause:3.10
    resources:
      requests:
        memory: "200Mi"
        cpu: 1
      limits:
        memory: "200Mi"
        cpu: 1
```

### Packing, on purpose

```yaml
# This is a fragment of a kubelet configuration file
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
topologyManagerPolicy: single-numa-node
topologyManagerScope: pod
topologyManagerPolicyOptions:
  numa-allocation-strategy: most-allocated
  numa-score-weights: cpu=1,memory=0
```

`cpu-test-1` takes two CPUs on NUMA node 0. When `cpu-test-2` is admitted,
NUMA node 0 now scores higher than NUMA node 1, so `most-allocated` sends it to
NUMA node 0 as well:

{{< figure
  src="numa-most-allocated.svg"
  alt="Both pods allocated on NUMA node 0, packed together, leaving NUMA node 1 entirely free"
  caption="With most-allocated, pods are packed onto the busiest NUMA node"
  class="diagram-large"
>}}

The placement matches what the lowest-ID tiebreak produced earlier, but now it is
the outcome of a policy you asked for rather than a coincidence.

### Spreading

Change one line:

```yaml
# This is a fragment of a kubelet configuration file
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
topologyManagerPolicy: single-numa-node
topologyManagerScope: pod
topologyManagerPolicyOptions:
  numa-allocation-strategy: least-allocated
  numa-score-weights: cpu=1,memory=0
```

`cpu-test-1` still takes two CPUs on NUMA node 0, because at that point both
nodes are equally empty and the structural tiebreak decides. `cpu-test-2` now
sees NUMA node 0 scoring higher than NUMA node 1 and goes the other way:

{{< figure
  src="numa-least-allocated.svg"
  alt="pod-1 on NUMA node 0 and pod-2 on NUMA node 1, spreading the two pods across both nodes"
  caption="With least-allocated, the second pod goes to the emptier NUMA node"
  class="diagram-large"
>}}

Each pod still gets all of its CPUs from a single NUMA node: `single-numa-node`
alignment is untouched. Only the choice *between* two acceptable NUMA nodes
changed.

The `numa-score-weights: cpu=1,memory=0` line in both configurations is
deliberate, and the next two sections explain why.

## How a NUMA node gets a score

When `numa-allocation-strategy` is set to `most-allocated` or `least-allocated`,
each Hint Provider reports a utilization score alongside every hint it generates.
All three use the same formula, so the numbers are comparable:

```math
score = \max\left(1, \frac{assigned \times 100}{allocatable}\right)
```

It is simply the percentage of that NUMA node set which is already handed out,
read from each manager's own allocation state: exclusively assigned CPUs for the
CPU Manager, reserved memory for the Memory Manager, allocated device count for
the Device Manager. Higher means busier. A score of `0` is reserved to mean
_unscored_ which is not the same as _empty_; hints carrying that score are left to
the structural comparison.

A couple of implementation details shape what you will actually observe:

* Only the **`static`** policies score. A Memory Manager running its default
  `none` policy produces no hints and therefore no memory score, and the CPU
  Manager scores only under its `static` policy. The CPU score also excludes
  reserved CPUs from the denominator, so system-reserved capacity does not make
  a NUMA node look busy. The Device Manager counts only healthy devices.
* A multi-NUMA-node candidate is scored as a span, not as the average of the
  individual nodes it covers.

The Topology Manager then reduces the per-resource scores of a candidate to a
single number, as a weighted average.

Two things about that score are easy to miss.

**The score is only a tiebreak.** The comparison order is: preferred flag first,
then the structural narrowest/closest rules, and only then the score, for
candidates the structural rules consider equally good. If either candidate is
unscored, or the two scores are equal, the structural answer stands. Setting
`numa-allocation-strategy` cannot change which pods are admitted or rejected, and
it cannot weaken the alignment your Topology Manager policy guarantees. It only
changes which of several equally valid NUMA nodes is picked.

**The score reflects allocation, not usage.** A NUMA node whose CPUs are
exclusively assigned but completely idle still counts as heavily allocated. This
is a deliberate choice: allocation state is already in the kubelet, so no
monitoring pipeline is needed, and it is the state that determines whether the
*next* pod can be placed.

## Choosing what counts: `numa-score-weights`

Not every resource deserves an equal vote. For an ML node, GPU locality may be
the only thing that matters; for an NFV node it may be SR-IOV virtual functions.
`numa-score-weights` sets how much each resource's score contributes, as a
comma-separated list of `resource=weight` pairs with integer weights in the range
0 to 100:

```yaml
# This is a fragment of a kubelet configuration file
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
topologyManagerPolicy: single-numa-node
topologyManagerScope: pod
topologyManagerPolicyOptions:
  numa-allocation-strategy: most-allocated
  numa-score-weights: example.com/gpu=6,cpu=3,memory=1
```

The option follows the opt-in pattern that kube-scheduler's `NodeResourcesFit`
plugin uses, which has two consequences worth reading carefully:

* **Left unset or empty, it defaults to `cpu=1,memory=1`.** CPU and memory count
  equally and every other resource, including every device, is excluded.
* **Set explicitly, only the resources you name participate.** Anything you do
  not list is excluded, not defaulted. `example.com/gpu=10` on its own means the
  GPU decides and CPU and memory have no say.

Only the ratios between weights matter, because the aggregation divides by the
total applicable weight. `cpu=3,memory=1` and `cpu=30,memory=10` behave
identically. A weight of `0` is valid and drops that resource from scoring
entirely, which is useful for trimming the defaults: `cpu=1,memory=0` scores on
CPU alone, and `cpu=0,memory=1` scores on memory alone.

That is the form used in the example earlier in this post. On a node where the
Memory Manager runs its default `none` policy, memory reports no hints and
therefore no score, so `cpu=1,memory=0` behaves identically to leaving the
option unset. Writing it out makes the intent explicit: CPU utilization is the
signal that drives placement, and nothing else gets a vote.

A worked GPU example makes the difference concrete. Take a two-NUMA-node machine
where each node has 64 allocatable CPUs, 128Gi of memory and 4 GPUs:

| NUMA node | CPU score | Memory score | GPU score |
|-----------|-----------|--------------|-----------|
| numa0     | 75        | 50           | 25        |
| numa1     | 25        | 25           | 75        |

A pod requests CPUs, memory and one GPU, and the operator runs `most-allocated`
to consolidate GPU usage, so that numa0's block of three free GPUs stays intact
for a later multi-GPU pod:

| `numa-score-weights` | numa0 | numa1 | Selected | Why |
|----------------------|-------|-------|----------|-----|
| (unset) | \\( (75 + 50) \div 2 = 62 \\) | \\( (25 + 25) \div 2 = 25 \\) | numa0 | Defaults to `cpu=1,memory=1`; the GPU is excluded and CPU pressure decides. The free GPU block gets broken up. |
| `example.com/gpu=10` | 25 | 75 | numa1 | Only the GPU participates, so the nearly-full GPU node wins. |
| `example.com/gpu=6,cpu=3,memory=1` | \\( (25 \times 6 + 75 \times 3 + 50 \times 1) \div 10 = 42 \\) | \\( (75 \times 6 + 25 \times 3 + 25 \times 1) \div 10 = 55 \\) | numa1 | The GPU leads, CPU moderates it. |

Note the first row: because devices are excluded by default, a GPU-aware setup
has to name the GPU. That is the opt-in pattern doing its job; it keeps device
plugins from quietly steering placement on nodes where the operator only cares
about CPU and memory balance, but it does mean you must be explicit.

Finally, if a pod requests none of the resources that still carry a non-zero
weight, there is no score to compare and placement falls back to the usual
structural tiebreak for that pod.

Weights are validated when the kubelet parses its configuration. A malformed
string, a non-integer weight, or a weight outside 0 to 100 stops the kubelet from
starting, as does an unrecognized `numa-allocation-strategy` value.

## Scope changes what "spreading" means

`numa-allocation-strategy` interacts with
[`topologyManagerScope`](/docs/tasks/administer-cluster/topology-manager/#topology-manager-scopes),
and the interaction is easy to miss:

* With **`topologyManagerScope: pod`**, hints are merged once for the whole pod.
  The strategy is applied a single time and all containers share the resulting
  affinity.
* With **`topologyManagerScope: container`** (the default), hints are merged per
  container, against allocation state that already includes the containers
  admitted before it. Under `least-allocated` this makes containers of the same
  pod more likely to land on *different* NUMA nodes; under `most-allocated` it
  makes them more likely to be co-located.

Container scope has never promised a common NUMA node across containers, so this
is not a guarantee being removed, but it is a visible behavior change for
multi-container pods. If you need all containers of a pod on one NUMA node, use
pod scope, keeping in mind that pod scope admits a Pod only when all of that Pod's
containers can reach a **common alignment**, so some pods admitted under container
scope today would be rejected.

## Confirming it is actually doing something

K8s v1.38 also adds an Alpha metric,
`kubelet_topology_manager_numa_score_selection_total`. It counts the NUMA node
elections whose outcome the strategy changed, labeled by the strategy in effect.
See the [Kubernetes Metrics Reference](/docs/reference/instrumentation/metrics/)
for the metrics the kubelet exports.

A rising counter is direct evidence that the option is steering placement on that
node. A counter that stays at zero while the option is configured is not
necessarily a bug: it may simply mean every admission so far was already decided
structurally, or that no scored candidates tied.

For per-pod confirmation, read the concrete assignments from the
[PodResources API](/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/#monitoring-device-plugin-resources),
which reports the CPUs, memory regions and devices assigned to each container
along with their NUMA topology, or check `taskset -cp 1` and `numactl -H` inside
a container.

## Try it out

Both options are Alpha in v1.38 and hidden by default. To use them:

1. Run kubelet v1.38 or later on a node with more than one NUMA node.
2. Enable both the `TopologyManagerPolicyOptions` and
   `TopologyManagerPolicyAlphaOptions`
   [feature gates](/docs/reference/command-line-tools-reference/feature-gates/).
   The first is on by default; the second is not. These gates are read by the
   kubelet, but set them consistently across your whole cluster rather than on
   individual nodes: the Kubernetes project recommends that a feature gate is
   either enabled or disabled everywhere, so that component behavior stays
   predictable and you avoid surprises when workloads move between nodes.
3. Set a Topology Manager policy other than `none` (`best-effort`, `restricted`
   or `single-numa-node`), and add `numa-allocation-strategy` to
   `topologyManagerPolicyOptions`.
4. Add `numa-score-weights` if the default of CPU and memory at equal weight is
   not the signal you want, in particular if devices should count.
5. Restart the kubelet, then watch
   `kubelet_topology_manager_numa_score_selection_total`.

Rolling back is just as simple: set the strategy to `none`, remove the options,
or disable the feature gate, and restart the kubelet. Pods already placed stay
where they are; only new admissions revert to the structural tiebreak.

Because this is an Alpha feature, please try it on test clusters rather than
production. If you see problems, or actually even if you don't and it works
really well, let the Kubernetes project know what you find.

## What is next

The work tracked for beta is:

* A score-aware merge optimization, which explores preferred hints in score order
  instead of enumerating every permutation. This matters on machines with many
  NUMA nodes and several hint providers.
* `kubelet_topology_manager_numa_container_count`, a gauge of how containers are
  distributed across NUMA nodes, so operators can see the balance rather than
  infer it.
* Feedback from real deployments, which is what will decide whether the defaults
  and the weighting model are right.

## How can I learn more?

- Read [KEP-6007: NUMA utilization-aware Topology Manager policy options](https://www.kubernetes.dev/resources/keps/6007/)
- Read [Control Topology Management Policies on a node](/docs/tasks/administer-cluster/topology-manager/),
  and the reference pages for
  [`numa-allocation-strategy`](/docs/tasks/administer-cluster/topology-manager/#policy-option-numa-allocation-strategy)
  and
  [`numa-score-weights`](/docs/tasks/administer-cluster/topology-manager/#policy-option-numa-score-weights)
- Read about how to [control CPU management policies on the node](/docs/tasks/administer-cluster/cpu-management-policies/)
- Read the Kubernetes documentation for the [Memory Manager](/docs/tasks/administer-cluster/memory-manager/)
- Take a look at [kubernetes/kubernetes#125453](https://github.com/kubernetes/kubernetes/issues/125453),
  the issue that motivated this work

## Getting involved

This feature is driven by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).
Thanks to everyone who reviewed the KEP and the implementation, and to the
operators who described the NUMA imbalance they were seeing in enough detail to
turn it into a design.

If you want to contribute or share how this behaves on your hardware, reach out
through:

- Slack: [#sig-node](https://kubernetes.slack.com/messages/sig-node)
- [Mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-node)
- [SIG Node meetings](https://www.kubernetes.dev/community/community-groups/sigs/node/#meetings)
