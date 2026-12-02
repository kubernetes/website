---
reviewers:
- davidopp
- mml
- foxish
- kow3ns
title: Safely Drain a Node
content_type: task
weight: 310
---

<!-- overview -->
This page shows how to safely drain a {{< glossary_tooltip text="node" term_id="node" >}},
optionally respecting the PodDisruptionBudget you have defined.

## {{% heading "prerequisites" %}}

This task assumes that you have met the following prerequisites:
  1. You do not require your applications to be highly available during the
     node drain, or
  1. You have read about the [PodDisruptionBudget](/docs/concepts/workloads/pods/disruptions/) concept,
     and have [configured PodDisruptionBudgets](/docs/tasks/run-application/configure-pdb/) for
     applications that need them.
  1. If you use the EvictionRequest API to drain the node, you have also read about the
     [EvictionRequest API](/docs/concepts/scheduling-eviction/evictionrequest-api/), and you have
     encouraged application owners to register responders and create PodDisruptionBudgets for the
     applications that need them.
<!-- steps -->

## (Optional) Configure a disruption budget {#configure-poddisruptionbudget}

To ensure that your workloads remain available during maintenance, you can
configure a [PodDisruptionBudget](/docs/concepts/workloads/pods/disruptions/).

If availability is important for any applications that run or could run on the node(s)
that you are draining, [configure a PodDisruptionBudgets](/docs/tasks/run-application/configure-pdb/)
first and then continue following this guide.

It is recommended to set `AlwaysAllow` [Unhealthy Pod Eviction Policy](/docs/tasks/run-application/configure-pdb/#unhealthy-pod-eviction-policy)
to your PodDisruptionBudgets to support eviction of misbehaving applications during a node drain.
The default behavior is to wait for the application pods to become [healthy](/docs/tasks/run-application/configure-pdb/#healthiness-of-a-pod)
before the drain can proceed.

## Use `kubectl drain` to remove a node from service

You can use `kubectl drain` to safely evict all of your pods from a
node before you perform maintenance on the node (e.g. kernel upgrade,
hardware maintenance, etc.). Safe evictions allow the pod's containers
to [gracefully terminate](/docs/concepts/workloads/pods/pod-termination/)
and will respect the PodDisruptionBudgets you have specified.
`kubectl drain` uses [API-initiated eviction](/docs/concepts/scheduling-eviction/api-eviction/)
and does not respect the responders of the [EvictionRequest API](#evictionrequest-api).

{{< note >}}
By default `kubectl drain` ignores certain system pods on the node
that cannot be killed; see
the [kubectl drain](/docs/reference/generated/kubectl/kubectl-commands/#drain)
documentation for more details.
{{< /note >}}

When `kubectl drain` returns successfully, that indicates that all of
the pods (except the ones excluded as described in the previous paragraph)
have been safely evicted (respecting the desired graceful termination period,
and respecting the PodDisruptionBudget you have defined). It is then safe to
bring down the node by powering down its physical machine or, if running on a
cloud platform, deleting its virtual machine.

{{< note >}}
If any new Pods tolerate the `node.kubernetes.io/unschedulable` taint, then those Pods
might be scheduled to the node you have drained. Avoid tolerating that taint other than
for DaemonSets.

If you or another API user directly set the [`nodeName`](/docs/concepts/scheduling-eviction/assign-pod-node/#nodename)
field for a Pod (bypassing the scheduler), then the Pod is bound to the specified node
and will run there, even though you have drained that node and marked it unschedulable.
{{< /note >}}

First, identify the name of the node you wish to drain. You can list all of the nodes in your cluster with

```shell
kubectl get nodes
```

Next, tell Kubernetes to drain the node:

```shell
kubectl drain --ignore-daemonsets <node name>
```

If there are pods managed by a DaemonSet, you will need to specify
`--ignore-daemonsets` with `kubectl` to successfully drain the node. The `kubectl drain` subcommand on its own does not actually drain
a node of its DaemonSet pods:
the DaemonSet controller (part of the control plane) immediately replaces missing Pods with
new equivalent Pods. The DaemonSet controller also creates Pods that ignore unschedulable
taints, which allows the new Pods to launch onto a node that you are draining.

DaemonSet Pods are typically node-local services such as networking, storage, or
log collection that need to remain on the node for as long as the node itself is
running. Because the DaemonSet controller pins each Pod to a specific node and
ignores the unschedulable taint, evicting these Pods would only cause them to be
recreated on the same node. `--ignore-daemonsets` skips them so that drain can
complete; the Pods continue to run while you perform maintenance and are removed
when the node is removed from the cluster.

Once it returns (without giving an error), you can power down the node
(or equivalently, if on a cloud platform, delete the virtual machine backing the node).
If you leave the node in the cluster during the maintenance operation, you need to run

```shell
kubectl uncordon <node name>
```
afterwards to tell Kubernetes that it can resume scheduling new pods onto the node.

## Draining multiple nodes in parallel

The `kubectl drain` command should only be issued to a single node at a
time. However, you can run multiple `kubectl drain` commands for
different nodes in parallel, in different terminals or in the
background. Multiple drain commands running concurrently will still
respect the PodDisruptionBudget you specify.

For example, if you have a StatefulSet with three replicas and have
set a PodDisruptionBudget for that set specifying `minAvailable: 2`,
`kubectl drain` only evicts a pod from the StatefulSet if all three
replicas pods are [healthy](/docs/tasks/run-application/configure-pdb/#healthiness-of-a-pod);
if then you issue multiple drain commands in parallel,
Kubernetes respects the PodDisruptionBudget and ensures that
only 1 (calculated as `replicas - minAvailable`) Pod is unavailable
at any given time. Any drains that would cause the number of [healthy](/docs/tasks/run-application/configure-pdb/#healthiness-of-a-pod)
replicas to fall below the specified budget are blocked.

## The Eviction API {#eviction-api}

If you prefer not to use [kubectl drain](/docs/reference/generated/kubectl/kubectl-commands/#drain) (such as
to avoid calling to an external command, or to get finer control over the pod
eviction process), you can also programmatically cause evictions using the
eviction API.

For more information, see [API-initiated eviction](/docs/concepts/scheduling-eviction/api-eviction/).

## The EvictionRequest API {#evictionrequest-api}

{{< feature-state feature_gate_name="EvictionRequestAPI" >}}

The EvictionRequest API is intended to become the standard way to evict Pods when you drain a
node. It adds coordination between components, extensibility, and observability to the eviction
process.

You can use it as a replacement for API-initiated eviction without changing your applications.
Pods that have no custom responders are evicted using API-initiated eviction, and their
PodDisruptionBudgets are respected.

In addition, application owners can write responders that take part in the eviction of their
Pods. This makes the eviction process extensible and allows applications to behave better during
a disruption. For example, a responder can start a replacement Pod before the evicted Pod is
terminated, migrate its data to another node, or checkpoint a long-running computation.

More than one tool can request the eviction of the same Pod, for example node drain tooling and a
rescheduling component, without interfering with each other. The progress of every eviction is
visible in the API, including which responder is handling a Pod and when it expects to finish.

To drain a node this way, create an EvictionRequest for each Pod on the node and observe the result.

For more information, see [EvictionRequest API](/docs/concepts/scheduling-eviction/evictionrequest-api/).

## {{% heading "whatsnext" %}}

* Follow steps to protect your application by [configuring a Pod Disruption Budget](/docs/tasks/run-application/configure-pdb/).

