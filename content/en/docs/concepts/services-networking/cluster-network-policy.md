---
title: Cluster Network Policy
content_type: concept
weight: 71
description: >-
  ClusterNetworkPolicy lets cluster administrators set cluster-scoped traffic rules
  at the IP address or port level (OSI layer 3 or 4) that apply across namespaces,
  including rules that application developers cannot override.
  Your cluster must use a network plugin that supports ClusterNetworkPolicy enforcement.
---

<!-- overview -->

{{< glossary_tooltip text="NetworkPolicy" term_id="network-policy" >}} was the first
Kubernetes networking API introduced for controlling pod traffic. It is a namespace-scoped
API built for application developers. A NetworkPolicy selects pods within its own
{{< glossary_tooltip text="namespace" term_id="namespace" >}}, then controls the traffic
allowed to and from those pods. The peers in its rules can be in other namespaces or
external destinations, but the policy itself, and the pods it applies to, always belong
to one namespace.

Because it was built for application developers, NetworkPolicy does not cover the use cases
of a cluster administrator. It is under the control of potentially untrusted application
developers. It cannot express a rule that applies across the whole cluster, and it cannot
set a rule that a developer is not allowed to change.

ClusterNetworkPolicy was added later as a cluster-scoped API to cover admin use cases.
With it you can set traffic rules that apply across the whole cluster,
including guardrails that developers cannot override and cluster-wide defaults that they
can override. Like NetworkPolicy, it controls traffic at the IP address or port level
(OSI layer 3 or 4) for the TCP, UDP, and SCTP protocols.
[ClusterNetworkPolicy](https://network-policy-api.sigs.k8s.io/) is an
{{< glossary_tooltip text="add-on" term_id="addons" >}}, delivered as
{{< glossary_tooltip text="custom resources" term_id="CustomResourceDefinition" >}} in the
`policy.networking.k8s.io` API group.

<!-- body -->

## Prerequisites

Since ClusterNetworkPolicy is not built into core Kubernetes, your cluster needs a
[network plugin](/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
that implements ClusterNetworkPolicy. See the list of
[ClusterNetworkPolicy implementations](https://network-policy-api.sigs.k8s.io/implementations/).
Some implementations install the ClusterNetworkPolicy custom resource definition for you.
For others, you install it yourself, as shown in the example below.

### Example: a kind cluster with ClusterNetworkPolicy support

You can try ClusterNetworkPolicy on a local [kind](https://kind.sigs.k8s.io/) cluster with
[kube-network-policies](https://github.com/kubernetes-sigs/kube-network-policies), the
reference implementation.

Create the cluster:

```shell
kind create cluster
```

Install the ClusterNetworkPolicy custom resource definition:

```shell
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/network-policy-api/refs/tags/v0.3.1/config/crd/standard/policy.networking.k8s.io_clusternetworkpolicies.yaml
```

Deploy kube-network-policies with ClusterNetworkPolicy support:

```shell
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/kube-network-policies/main/install-cnp.yaml
```

Check that the pods are running:

```shell
kubectl get pods -n kube-system -l app=kube-network-policies
```

{{< note >}}
ClusterNetworkPolicy is a beta API (`policy.networking.k8s.io/v1beta1`) and is under
active development. This page covers the standard parts of the API. Implementations may
support additional features, standard or experimental, that are not described here. Check
the documentation of your chosen implementation for details.
{{< /note >}}

## How ClusterNetworkPolicy relates to NetworkPolicy

Traffic is evaluated in a fixed order of tiers. ClusterNetworkPolicy uses the first and
last of these tiers, with developer-owned NetworkPolicy in the middle:

1. Admin tier (ClusterNetworkPolicy)
1. NetworkPolicy
1. Baseline tier (ClusterNetworkPolicy)

A rule in the Admin tier is applied before any NetworkPolicy, so it cannot be overridden
by a developer. If an Admin tier rule matches with an `Accept` or `Deny` action, that
decision is final and the connection never reaches NetworkPolicy. Traffic that matches a
`Pass` rule, or that no Admin tier rule matches, moves on to the NetworkPolicy tier.
A rule in the Baseline tier is applied only after NetworkPolicy, so it
acts as a default that a developer can override with their own NetworkPolicy. Rules in the
Baseline tier apply only to traffic that is not matched by any NetworkPolicy. If a
NetworkPolicy selects the pod, the NetworkPolicy tier makes the final decision: it allows
the connection if a rule permits it and drops it otherwise, so the connection never reaches
the Baseline tier. If nothing matches in any tier, the connection is allowed.

{{< figure src="/docs/images/cluster-network-policy-tiers.svg" alt="A diagram showing a connection being evaluated through the Admin tier, then NetworkPolicy, then the Baseline tier, with Accept, Deny, and Pass outcomes" class="diagram-large" >}}

A cluster administrator typically uses the Admin tier for hard requirements, such as
always allowing egress traffic to cluster DNS from all namespaces, always allowing ingress
traffic from a monitoring service to all namespaces, or always denying ingress traffic to a
sensitive namespace from other namespaces. The Baseline tier is useful for setting the cluster's default
posture, for example denying all traffic unless a developer opts in with a NetworkPolicy.

## The ClusterNetworkPolicy object

A ClusterNetworkPolicy selects a set of pods and defines rules for traffic coming into or
going out of them. The following sections describe each part of the object.

### Subject

The `subject` is the set of pods the policy applies to. You select it either by namespace,
using the `namespaces` field, or by pod, using the `pods` field. Exactly one of these must
be set. Host-networked pods are never included in a subject.

```yaml
spec:
  subject:
    namespaces:
      matchLabels:
        kubernetes.io/metadata.name: sensitive-app
```

This example selects all pods in the namespace named `sensitive-app`. The API server sets
the [`kubernetes.io/metadata.name`](/docs/reference/labels-annotations-taints/#kubernetes-io-metadata-name)
label on every namespace to the namespace's name, so you can use it to select a namespace
by name.

### Tier

The `tier` field places the policy in either the `Admin` tier or the `Baseline` tier,
which decides whether its rules can be overridden by developer NetworkPolicy, as described
above.

```yaml
spec:
  tier: Admin
```

### Priority

Within a tier you can have more than one ClusterNetworkPolicy. The `priority` field, an
integer from 0 to 1000, sets the order between them. A lower value has higher precedence
and is checked first.

```yaml
spec:
  priority: 10
```

### Ingress and egress rules

A ClusterNetworkPolicy defines at least one `ingress` rule (for incoming traffic) or
`egress` rule (for outgoing traffic). Each rule needs an `action` and at least one peer
that it matches against. A rule can also set `protocols` to narrow the match to specific
protocols and ports, and it can carry a `name`.

All rules in a ClusterNetworkPolicy share the policy's priority. Within a policy, rules are
checked in the order they are written, and the first rule that matches decides the outcome.
This ordering applies separately to the `ingress` list and the `egress` list. Ingress rules
only apply to incoming traffic and egress rules only apply to outgoing traffic, so the two
lists are independent of each other: an ingress rule never affects how egress rules are
evaluated, and the other way around.

Peers describe the other end of the connection from the subject. For `ingress` rules the
peer is written under `from`, and for `egress` rules under `to`:

* Ingress peers can be `namespaces` or `pods`.
* Egress peers can be `namespaces`, `pods`, or `networks` (a list of CIDRs).

The following ingress rule denies traffic from any namespace with the `category: untrusted`
label:

```yaml
spec:
  subject:
    namespaces:
      matchLabels:
        kubernetes.io/metadata.name: sensitive-app
  ingress:
  - action: Deny
    from:
    - namespaces:
        matchLabels:
          category: untrusted
```

The following egress rules allow the selected pods to reach the external network
`203.0.113.0/24` on TCP port 443, and deny all other IPv4 and IPv6 egress. The `Accept` rule
comes first, so it takes precedence over the `Deny` rule. The `Deny` rule also blocks traffic
to other pods in the cluster, including cluster DNS:

```yaml
spec:
  subject:
    namespaces:
      matchLabels:
        kubernetes.io/metadata.name: sensitive-app
  egress:
  - action: Accept
    to:
    - networks:
      - 203.0.113.0/24
    protocols:
    - tcp:
        destinationPort:
          number: 443
  - action: Deny
    to:
    - networks:
      - 0.0.0.0/0
      - ::/0
```

### Actions

In NetworkPolicy, every rule describes allowed traffic, with all remaining unmatched traffic
being denied. In ClusterNetworkPolicy, each rule states its own action:

* `Accept`: accept the traffic and stop evaluating further rules for this connection.
* `Deny`: drop the traffic and stop evaluating further rules for this connection.
* `Pass`: stop evaluating the remaining ClusterNetworkPolicy rules in the current tier and
  hand the connection to the next tier.

`Pass` in the Admin tier is how an administrator delegates a decision to developers:
instead of allowing or denying the traffic outright, the connection moves on to be judged
by NetworkPolicy, and then by the Baseline tier if still unmatched.

## Example

The following Admin tier policy always allows pods in namespaces whose `tenant` label is
`blue`, `green`, or `red` to reach the cluster DNS service, a rule that developers cannot
override:

```yaml
apiVersion: policy.networking.k8s.io/v1beta1
kind: ClusterNetworkPolicy
metadata:
  name: allow-dns
spec:
  tier: Admin
  priority: 10
  subject:
    namespaces:
      matchExpressions:
      - key: tenant
        operator: In
        values: ["blue", "green", "red"]
  egress:
  - action: Accept
    to:
    - namespaces:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
    protocols:
    - udp:
        destinationPort:
          number: 53
    - tcp:
        destinationPort:
          number: 53
```

## Things to know

* An empty selector matches everything. `namespaces: {}`, or an empty `namespaceSelector`
  or `podSelector`, selects every namespace or pod, including system namespaces such as
  `kube-system`. A broad selector combined with a `Deny` rule in the Admin tier can lock up
  the cluster, and developers cannot override an Admin tier rule. Scope your policies with
  labels, and take extra care with `Deny` in the Admin tier.

* Give policies in the same tier distinct priorities. If two ClusterNetworkPolicy objects in
  the same tier share a priority and both match a connection, the implementation may apply
  either one and you cannot rely on which. Use unique priorities where the order matters.

* Host-networked pods are not covered. They are not selected by a `subject`, and they are
  not matched by `pods` or `namespaces` peers. To control egress traffic to host-networked
  pods, use a `networks` peer that covers the node IP addresses. `networks` is an egress-only
  peer, so there is no peer for ingress traffic from host-networked pods. Support for
  controlling traffic to and from host-networked pods may improve in future versions of the
  API.

* A `networks` peer also matches traffic inside the cluster. For example, an egress rule
  that denies `0.0.0.0/0` also denies all IPv4 traffic to other pods, including traffic to
  cluster DNS. If you only want to match traffic leaving the cluster, add a rule that passes
  pod traffic before the `networks` rule. Each CIDR also covers a single IP family:
  `0.0.0.0/0` matches IPv4 traffic, and `::/0` matches IPv6 traffic.

## {{% heading "whatsnext" %}}

* Read the [API overview](https://network-policy-api.sigs.k8s.io/api-overview/) for the
  full resource model.
* See the [reference specification](https://network-policy-api.sigs.k8s.io/reference/spec/)
  for every field.
* Follow the [getting started guide](https://network-policy-api.sigs.k8s.io/getting-started/)
  to add the custom resource definitions and pick an implementation.
* Review [Network Policies](/docs/concepts/services-networking/network-policies/) for the
  developer-facing API that ClusterNetworkPolicy works alongside.
