---
layout: blog
title: "Kubernetes v1.38: The Lotus of the Heart"
draft: false
date: 2026-12-16
evergreen: true
slug: kubernetes-v1-38-release
author: >
  [Kubernetes v1.38 Release Team](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)
release_announcement:
  minor_version: "1.38"
  themes:
    - "The Lotus of the Heart"
---
**Editors:** Aaron Braundmeier, Arsh Sharma, Kirti Goyal, Omar Nasser, Sayan Chowdhury, Urvashi
Choubey

Similar to previous releases, the release of [Kubernetes v1.38](/releases/1.38/) introduces new
Stable, Beta, and Alpha features. The consistent delivery of high-quality releases underscores the
strength of our development cycle and the vibrant support from our community.

This release consists of 69 enhancements. Of those enhancements, 12 have graduated to Stable, 28
have graduated to Beta, and 29 are entering Alpha.

## Release theme and logo

{{< figure src="k8s-v1.38.svg" alt="Kubernetes v1.38 Lotus of the Heart release logo: a pink kolam drawn as a single unbroken looping line forms lotus petals around a yellow dot, inside the green heptagon outline of the Kubernetes logo" class="release-logo" >}}

2026 dawned under the clear spring skies of ハル (Haru) (v1.36) and wound its way up the Himalayan trails of Garhwal (v1.37). Now, as the year comes to a close, we come down from the peaks to still water, where the Hridaya Kamalam, the Lotus of the Heart, blooms.

Inspired by the South Indian tradition of [Kolam](https://en.wikipedia.org/wiki/Kolam)<sup>1</sup>, the geometric art drawn at the doorsteps of homes, the Lotus of the Heart reimagines the Kubernetes logo we all know and love. The Hridaya Kamalam kolam is drawn in a single unbroken line that loops around every dot and closes back where it began, much like our community, which carries each release straight into the next without ever breaking the streak.

Kubernetes v1.38 also arrives on the first day of Margazhi (மார்கழி), the winter month of the Tamil calendar<sup>2</sup>. For the next thirty days, people across South India will wake before dawn to draw their biggest, most elaborate kolams of the year, with each house greeting the sunrise with a pattern at its door. We think that's a fitting season for a release to bloom.

Kubernetes v1.38 is our Margazhi kolam. One unbroken line drawn by thousands of hands that keep the community going. Thank you to everyone who helped draw it!

<sub>1. Kolam (கோலம்) in Tamil is also called Kolam (കോലം) in Malayalam, Muggu (ముగ్గు) in Telugu, and Rangoli (ರಂಗೋಲಿ) in Kannada.</sub>\
<sub>2. Also called Dhanu (ധനു) in Malayalam, Dhanurmasam (ధనుర్మాసం) in Telugu, and Dhanurmasa (ಧನುರ್ಮಾಸ) in Kannada.</sub>

## Spotlight on key updates

Kubernetes v1.38 is packed with new features and improvements. Here are a few select updates the
[Release Team](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)
would like to highlight!

### Stable: Pod-level resources and in-place Pod-level resize

Instead of specifying resource requests and limits for every container in a Pod, you can now define
a shared budget for CPU, memory and hugepages using `spec.resources`. Containers within the Pod can
even share these resources. If the resource requirements of your workload change you can also adjust
the Pod's CPU and memory requests and limits without recreating it.

Both Pod-level resources and in-place Pod-level resize graduate to Stable in Kubernetes v1.38 and
are enabled by default on Linux nodes. If your nodes use `LimitedSwap`, make sure to read about the
[change in swap behavior](#pod-level-resources-swap) before upgrading.

This work was done as part of [KEP #2837](https://www.kubernetes.dev/resources/keps/2837/) and
[KEP #5419](https://www.kubernetes.dev/resources/keps/5419/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).

### Stable: DRA partitionable devices

A lot of the times a workload needs a GPU but it doesn't really need the entire GPU. With support
for partitionable devices in Dynamic Resource Allocation (DRA), device drivers can advertise
different ways of partitioning a physical device. Workloads can request a whole device or a smaller
partition and the scheduler ensures that conflicting partitions are not allocated at the same time.

This feature graduates to Stable in Kubernetes v1.38, and the `DRAPartitionableDevices` feature gate
is now locked on.

This work was done as part of [KEP #4815](https://www.kubernetes.dev/resources/keps/4815/), led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/).

### Stable: WebSocket streaming in kubectl

Commands like `kubectl exec`, `attach`, `cp` and `port-forward` stream data between the client and a
Pod. Kubernetes has been moving these connections from SPDY to WebSockets to improve compatibility
with modern proxies and load balancers.

`kubectl` has preferred WebSockets over SPDY by default for `exec`, `attach` and `cp` since v1.30,
and for `port-forward` since v1.31. With the feature graduating to Stable in v1.38, the
corresponding API server and kubelet feature gates can no longer be disabled.

This work was done as part of [KEP #4006](https://www.kubernetes.dev/resources/keps/4006/), led by
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/).

### Beta: Workload-aware scheduling

Scheduling Pods independently isn't always sufficient for distributed workloads such as machine
learning training jobs. This is because a workload might need a minimum number of Pods to be
scheduled together or it might need those Pods to run within the same network topology domain to
reduce communication latency.

Workload-aware scheduling (WAS) lets Kubernetes take these requirements into account when making
scheduling and preemption decisions.

Gang scheduling and workload-aware preemption graduated to Beta in v1.37. This release builds on
that work by graduating topology-aware scheduling, the CompositePodGroup API, reusable scheduling
APIs for workload controllers, and Job integration to Beta. You can now express scheduling
requirements for a Job directly through its `spec.scheduling` field.

Workload-aware scheduling remains opt-in in v1.38.

This work was done as part of several KEPs, including
[KEP #4671](https://www.kubernetes.dev/resources/keps/4671/),
[KEP #5710](https://www.kubernetes.dev/resources/keps/5710/),
[KEP #5732](https://www.kubernetes.dev/resources/keps/5732/),
[KEP #6012](https://www.kubernetes.dev/resources/keps/6012/),
[KEP #6089](https://www.kubernetes.dev/resources/keps/6089/) and
[KEP #5547](https://www.kubernetes.dev/resources/keps/5547/), led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/) and
[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/).

### Alpha: Dynamic Pods

Once a Pod is created most of its spec can't change. This can be limiting for workloads such as AI
agents that frequently need to start new containers for short-lived tasks. Rather than creating and
initializing a new Pod for every task, these workloads could benefit from reusing an existing Pod.

Kubernetes v1.38 introduces two Alpha features that make this possible through the new
`pods/dynamic` subresource.

In clusters with the `DynamicContainers` feature gate enabled, Kubernetes allows you to add and
remove regular containers in eligible running Linux Pods. The `DynamicNodeLocalEphemeralVolumes`
feature gate extends this functionality to node-local ephemeral volumes such as `emptyDir`,
`configMap` and `secret`.

This work was done as part of [KEP #5972](https://www.kubernetes.dev/resources/keps/5972/) and
[KEP #6395](https://www.kubernetes.dev/resources/keps/6395/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) and
[SIG Storage](https://www.kubernetes.dev/community/community-groups/sigs/storage/).

## Features graduating to Stable

Here are some of the enhancements that graduated to Stable (also known as _General Availability_).
This release includes a total of _12 enhancements_ promoted to Stable. For a full list, see the
[Graduations to Stable](#graduations-to-stable).

### Streaming list for informers

Listing a large collection has long been a good way to push kube-apiserver into using a lot of
memory. In big clusters, a handful of **list** requests is enough to cause trouble. With this
feature, informers no longer page through the data from etcd. They open a **watch** that is
fulfilled from the API server's watch cache and receive the existing objects as a stream. The stream
ends with a bookmark event, which tells the informer it is in sync.

Introduced as Alpha in v1.27 and Beta in v1.32, it graduates to Stable in v1.38. The `WatchList` and
`WatchListClient` feature gates are now locked on. In a 5000-node scale test with compression
enabled, the P99 latency of the streamed pod list dropped from 60 seconds (the highest value the
histogram can record) to about 30 seconds.

This work was done as part of [KEP #3157](https://www.kubernetes.dev/resources/keps/3157/) led by
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/).

### Transition from SPDY to WebSockets

`kubectl exec`, `attach`, `cp` and `port-forward` need a connection that streams data in both
directions, and for years that has meant SPDY/3.1. SPDY has been deprecated since 2015, and many
proxies and load balancers don't support it. These commands now try a WebSocket connection first and
fall back to SPDY when the server can't handle it. The API server translates or tunnels the stream,
using the new `v5.channel.k8s.io` and `v2.portforward.k8s.io` subprotocols.

Introduced as Alpha in v1.29, with remote command streaming reaching Beta in v1.30 and port-forward
in v1.31, the feature graduates to Stable in v1.38. The API server and kubelet feature gates are
locked on, and the two `kubectl` environment variables that let users opt out of WebSockets are
removed.

This work was done as part of [KEP #4006](https://www.kubernetes.dev/resources/keps/4006/) led by
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/).

### kuberc is now Stable

Your kubeconfig holds cluster addresses and credentials, which is not the best place for personal
habits. The optional `kuberc` file keeps user preferences separate. It lets you define your own
command aliases and default flag values. Flags typed on the command line still take precedence over
the defaults. It also lets you set a policy for which credential plugins kubectl may run, including
an allowlist. The `kubectl kuberc` command can view and edit the file.

Introduced as Alpha in v1.33 and Beta in v1.34, kuberc graduates to Stable in v1.38. Stable kuberc
files use the `kubectl.config.k8s.io/v1` API version. kubectl still reads files that use `v1alpha1`
or `v1beta1`, but those versions are deprecated.

This work was done as part of [KEP #3104](https://www.kubernetes.dev/resources/keps/3104/) led by
[SIG CLI](https://www.kubernetes.dev/community/community-groups/sigs/cli/).

### Pod-level resources and in-place resize

Pod-level resources and in-place resizing of those values, covered in the
[spotlight](#stable-pod-level-resources-and-in-place-pod-level-resize) above, both graduate to
Stable in v1.38. Pod-level resources was introduced as Alpha in v1.32 and reached Beta in v1.34, and
in-place resize was introduced as Alpha in v1.35 and reached Beta in v1.36. Resizing needs a
container runtime that implements `UpdatePodSandboxResources`, which containerd and CRI-O do.

This work was done as part of [KEP #2837](https://www.kubernetes.dev/resources/keps/2837/) and
[KEP #5419](https://www.kubernetes.dev/resources/keps/5419/) led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).

### DRA features graduating to Stable

#### DRA: partitionable devices

_Partitionable devices_, covered in the [spotlight](#stable-dra-partitionable-devices) above, lets a
DRA driver advertise a device together with its possible partitions, even when those partitions
overlap, and the scheduler makes sure it never hands out two that conflict. The KEP's two main use
cases are creating NVIDIA MIG partitions on demand and scheduling multi-host TPUs.

Introduced as Alpha in v1.33 and Beta in v1.36, it graduates to Stable in v1.38.

This work was done as part of [KEP #4815](https://www.kubernetes.dev/resources/keps/4815/) led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/).

#### DRA: consumable capacity

_Consumable capacity_ lets independent ResourceClaims, even from unrelated Pods or different
namespaces, each take a share of the same device. Before, sharing meant several Pods referencing one
claim that already held the allocation. A claim now states how much capacity it needs. The scheduler
keeps the total across claims within what the device offers and applies any `requestPolicy` the
driver defines, such as a minimum amount per claim. A distinct attribute constraint stops a single
claim from getting the same shareable device twice when that isn't wanted.

Introduced as Alpha in v1.34 and Beta in v1.36, it graduates to Stable in v1.38.

This work was done as part of [KEP #5075](https://www.kubernetes.dev/resources/keps/5075/) led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/).

#### DRA: device binding conditions

_Device binding conditions_ lets the scheduler hold off binding a Pod until an external
infrastructure resource reports that it is ready. This helps with devices that need time to prepare,
such as fabric-attached GPUs or FPGAs that must be reprogrammed. Devices declare `BindingConditions`
and `BindingFailureConditions`, and the scheduler checks them in the PreBind phase. If preparation
fails, the allocation can be cleared and the Pod scheduled again.

Introduced as Alpha in v1.34 and Beta in v1.36, it graduates to Stable in v1.38.

This work was done as part of [KEP #5007](https://www.kubernetes.dev/resources/keps/5007/) led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/).

## Features graduating to Beta

### Support for TLS credentials in gRPC probes

The gRPC health probe in Kubernetes supported sending health probes to gRPC in plaintext. When users
wanted to use TLS, they needed workarounds. This feature introduces the support for TLS connection
mode to the gRPC probe to use TLS without certificate verification. You can configure this behavior
by setting `mode: TLS` in your probe's `grpc` configuration alongside `port` and `service`.

In v1.38, this feature graduates from Alpha to Beta.

This work was done as part of [KEP #4939](https://www.kubernetes.dev/resources/keps/4939/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).

### CRI `List` streaming

CRI's List* RPCs return results in a single response. On nodes running a very large pool of
containers and pods, responses can exceed the gRPC message limit. This feature adds new streaming
RPCs (such as StreamContainers and StreamPodSandboxes) that stream results one item at a time to
avoid hitting the gRPC message size limits while maintaining backward compatibility.

In v1.38, this feature graduates from Alpha to Beta.

This work was done as part of [KEP #5825](https://www.kubernetes.dev/resources/keps/5825/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).

### Container Stop Signals

Before this feature, you could only define STOPSIGNAL in container image files, which your container
runtime uses to stop your container. This comes with a limitation for pre-built images where you
can't define or introduce a change to it. This feature adds support for setting a custom stop signal
for containers in the Pod specification.

In v1.38, this feature graduates from Alpha to Beta.

This work was done as part of [KEP #4960](https://www.kubernetes.dev/resources/keps/4960/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).

### Windows CPU and memory affinity

Kubernetes v1.38 brings CPU, Memory and Topology Manager support for Windows nodes to Beta. This
allows Windows workloads to make use of CPU and memory affinity, particularly when multiple
workloads are sharing a node.

With this enhancement, kubelet can assign CPU affinity to Windows containers and use it to influence
memory locality. The Topology Manager coordinates these allocations based on node’s hardware
topology. Memory locality is best effort, since Windows does not guarantee NUMA-local memory
allocation.

The `WindowsCPUAndMemoryAffinity` feature gate is enabled by default in v1.38. CPU and memory
affinity are applied only when administrators configure the corresponding manager policies.

This work was done as part of [KEP #4885](https://www.kubernetes.dev/resources/keps/4885/), led by
[SIG Windows](https://www.kubernetes.dev/community/community-groups/sigs/windows/).

### API server write throughput improvements

Kubernetes v1.38 includes newly Beta changes to improve API server write throughput, with the
`ConsistentGetFromCache` feature gate enabled by default.

The enhancement reduces memory allocations in kube-apiserver when handling write requests.
Consistent **get** requests and retries after transaction conflicts can be served from the watch
cache instead of fetching objects directly from etcd. This means kube-apiserver can reuse objects
that are already decoded in memory, instead of fetching and decoding them again.

These changes help reduce the work kube-apiserver and etcd need to do when handling write traffic,
especially during traffic spikes or disruptions.

This work was done as part of [KEP #6404](https://www.kubernetes.dev/resources/keps/6404/), led by
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/).

## New features in Alpha

### Per-container ulimits configuration

Ulimits are inherited from the container runtime, which in turn inherits them from the host
operating system or systemd configuration, so users cannot configure them for individual containers.

Workloads with specific resource requirements often need finer control. For instance,
high-concurrency servers may require higher limits for open files or processes than the runtime
defaults. Without native support, users rely on workarounds that lack portability, security, and
scalability in multi-tenant clusters.

Kubernetes v1.38 adds a `ulimits` field to the Container SecurityContext, letting users set POSIX
resource limits (rlimits) such as `nofile` (open files), `nproc` (process count), and `memlock` per
container.

This work was done as part of [KEP #5758](https://www.kubernetes.dev/resources/keps/5758/) led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).

### API server authentication to admission webhooks

By default, kube-apiserver does not authenticate itself to admission webhooks, so any entity with
service network access can send requests to a webhook endpoint and impersonate kube-apiserver.
[CVE-2025-1974](https://nvd.nist.gov/vuln/detail/cve-2025-1974) in the ingress-nginx admission
controller demonstrated real-world consequences of this class of vulnerability. Existing options
such as client certificates or bearer tokens require manual credential management and an API server
restart to change.

Kubernetes v1.38 lets kube-apiserver and aggregated API servers authenticate themselves to admission
webhooks, without requiring manual credential configuration. They present a short-lived service
account token bound to the webhook configuration, which webhooks can verify using a new token
verification library for client-go and controller-runtime. Existing kubeconfig-based webhook
authentication setups continue to work without modification.

This work was done as part of [KEP #6060](https://www.kubernetes.dev/resources/keps/6060/) led by
[SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/).

### Workload-aware scheduling for Deployments

Long-running inference services, such as multi-GPU model servers and disaggregated prefill/decode
pipelines, commonly run as Deployments and require all replicas to be placed atomically to avoid
wasting accelerator capacity on partially placed groups. Previously, the only native path to
gang-schedule a Deployment was to manually create a PodGroup and inject its name into the Pod
template. This approach is fragile: a Pod created before its referenced PodGroup exists hangs
silently in `Pending` with no event or error.

Kubernetes v1.38 integrates _workload-aware scheduling_ into Deployments through a user-facing
`spec.scheduling` field (gated behind `WorkloadWithDeployment`, which requires `GenericWorkload`),
allowing users to express scheduling intent such as gang scheduling, topology placement, disruption
handling, and DRA resource claims. The Deployment and ReplicaSet controllers now manage Workload and
PodGroup lifecycles automatically. In this alpha release, gang scheduling requires the `Recreate`
strategy (`RollingUpdate` with gang scheduling is rejected at admission).

This work was done as part of [KEP #6276](https://www.kubernetes.dev/resources/keps/6276/), led by
[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/).

### Named rules for Job pod failure policies

Higher-level APIs such as [JobSet](https://jobset.sigs.k8s.io/) use Jobs as building blocks and need
to distinguish different types of Job failures. Before this change, different pod failure policy
rules targeting different failure modes all used the same generic `PodFailurePolicy` condition
reason, so users could not identify which rule caused a Job failure.

Kubernetes v1.38 adds an optional `name` field to `PodFailurePolicyRule` in the Job API. When a rule
with `action: FailJob` matches a failed Pod, the Job controller includes the rule name in the Job
failure condition message. The `PodFailurePolicy` condition reason and the existing matching and
action semantics are preserved.

This work was done as part of [KEP #4443](https://www.kubernetes.dev/resources/keps/4443/) led by
[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/).

### EvictionRequest API

Evicting a Pod isn't always as simple as terminating it. Applications may be in the middle of
important work, such as data migration or cleanup, and tools like kubectl drain rely on
API-initiated eviction, which is application-agnostic.

Kubernetes v1.38 introduces new declarative APIs called EvictionRequest and Eviction behind the
`EvictionRequestAPI` feature gate, whose purpose is to coordinate the eviction of a Pod from a node.
They create a contract between the eviction requester, the Pod, and the responder.

Pods carry a new `.spec.evictionResponders` field, which allows multiple actors to take an action
before the Pod is terminated, such as migrating data or waiting for important computations to
complete. The responder with the highest priority is executed first.

If there is no responder, or responders stop making progress, the eviction falls back to the
existing API-initiated eviction, taking PodDisruptionBudgets into consideration.

This work was done as part of [KEP #4563](https://www.kubernetes.dev/resources/keps/4563/) led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).

## Other notable changes

### Stable: IP/CIDR validation improvements

Kubernetes has accepted any string that Go's `net.ParseIP` and `net.ParseCIDR` would parse,
including some that different parsers read differently. Go versions before 1.17 read
`012.000.001.002` as `12.0.1.2`, while libc-based code reads it as octal `10.0.1.2`. That gap is
behind [CVE-2021-29923](https://nvd.nist.gov/vuln/detail/cve-2021-29923). Stricter validation now
rejects IPv4 addresses with leading zeros, IPv4-mapped IPv6 addresses such as `::ffff:1.2.3.4`, and
ambiguous CIDRs such as `192.12.2.8/24` where a network address is expected.

Introduced as Alpha in v1.33 and Beta in v1.36, it graduates to Stable in v1.38. The
`StrictIPCIDRValidation` feature gate has been on by default since Beta, and the API server has
warned about such values for several releases.

Since this can reject values that used to be accepted, check before upgrading:
- Look for API server warnings saying a value "will be considered invalid in a future Kubernetes
  release".
- Search manifests, Helm charts and automation for leading-zero or `::ffff:` addresses, for example
  in `dnsConfig.nameservers`, `hostAliases`, `loadBalancerSourceRanges` and `clusterIPs`.
- Check templates that recreate Pods, such as DaemonSets, and third-party controllers that write
  IPs. A Pod whose template holds an invalid value can't be recreated.

Existing objects keep working. Invalid values already stored can stay as long as an update doesn't
touch them, but new or changed values must be valid. Endpoints and EndpointSlices are stricter:
invalid addresses stay only if the whole `subsets` or `endpoints` list is unchanged. To fix a value,
write it in canonical form, such as `5.6.7.8` instead of `05.06.07.08`.

This work was done as part of [KEP #4858](https://www.kubernetes.dev/resources/keps/4858/) led by
[SIG Network](https://www.kubernetes.dev/community/community-groups/sigs/network/).

### Beta: HTTP/2 cleartext (h2c) container probes

Kubernetes v1.38 graduates support for HTTP/2 cleartext (h2c) in container probes to Beta. This is
useful for applications that use HTTP/2 without TLS inside the cluster, such as gRPC-based services.

Before this feature, kubelet’s HTTP probes could only use HTTP/1.1 for cleartext requests. This
meant that applications had to run a separate HTTP/1.1 port for probes or use a TCP probe, which
only checks if the port is open.

With this enhancement, users can set `protocol: HTTP2` in their existing `httpGet` probe
configuration. The kubelet can then perform the probe over h2c, without requiring a separate port or
changes to how the application serves traffic.

This work was done as part of [KEP #5999](https://www.kubernetes.dev/resources/keps/5999/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) and
[SIG Network](https://www.kubernetes.dev/community/community-groups/sigs/network/).

### Beta: Workload-aware preemption now uses the `GenericWorkload` feature gate

With _workload-aware preemption_, Kubernetes can preempt a whole PodGroup together instead of
treating each Pod individually. This is useful for workloads like AI training jobs, where Pods need
to run together. With Pod-based preemption, preempting a single Pod could leave the rest of the
workload running without making any progress.

Workload-aware preemption lets users set the priority of a PodGroup and define how it can be
disrupted. Then the scheduler can make room for higher-priority workloads while avoiding unnecessary
disruptions.

In v1.38 the `PodGroupPreemptionPolicy` feature gate is merged into `GenericWorkload`, so both
capabilities are now managed under the same feature gate.

This work was done as part of [KEP #5710](https://www.kubernetes.dev/resources/keps/5710/), led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/).

### Alpha: Leader election recovery for controller managers

Kubernetes controller managers use Lease-based leader election to provide mutual exclusion. When
Lease renewal fails for longer than the configured `RenewDeadline`, the controller manager exits. As
a consequence, temporary kube-apiserver or etcd unavailability amplifies into larger interruptions,
forcing every controller to rebuild its caches and restart its reconciliation.

Kubernetes v1.38 introduces an opt-in recovery mode, behind the `LeaderElectionRecovery` feature
gate, built around a write gate that is only open when the controller manager is the leader. The
write gate is a transport wrapper that the controller manager applies to the clients its controllers
use. While the gate is closed, only safe HTTP methods (GET, HEAD, OPTIONS, TRACE) pass, every other
request is rejected, and any in-flight write requests are cancelled. Losing the lease no longer
forces the process to exit. Instead, the election loop keeps running with the same identity, and if
a later renewal succeeds, the controller manager reopens the gate. The controllers never stopped, so
reconciliation simply resumes with the existing caches.

This work was done as part of [KEP #6361](https://www.kubernetes.dev/resources/keps/6361/) led by
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/).

### Choose the key algorithm for kubelet certificates

The kubelet configuration file has two new fields, `clientCertificateKeyAlgorithm` and
`serverCertificateKeyAlgorithm`, that set the key algorithm for the kubelet's client and serving
certificates. You can choose ECDSA P-256 or P-384, RSA, or the post-quantum ML-DSA algorithms. The
default stays ECDSA P-256. The fields only take effect when `rotateCertificates` and
`serverTLSBootstrap` are enabled, respectively.

A [December 2026 NSA advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
lists elliptic curves other than P-384 and P-521 among the cryptography to replace, so consider
setting both fields to `ECDSA-P384`. ML-DSA needs the API server's `CertificateSigningRequestMLDSA`
feature gate, which is on by default in v1.38, as well as TLS 1.3 and clients that support it.
Before you switch, check that any external signer, CSR approver, or proxy in front of the API server
accepts the new key type.

This work was done as part of
[kubernetes/kubernetes#142046](https://github.com/kubernetes/kubernetes/pull/142046), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) and
[SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/).

## Graduations, deprecations, and removals in v1.38

### Graduations to Stable

This lists all the features that graduated to Stable (also known as general availability). For a
full list of updates including new features and graduations from Alpha to Beta, see the
[release notes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md).

This release includes a total of 12 enhancements promoted to Stable:
- [Allow informers for getting a stream of data instead of chunking](https://www.kubernetes.dev/resources/keps/3157/)
- [Introduce kuberc](https://www.kubernetes.dev/resources/keps/3104/)
- [In-Place Pod-Level Resources Resize](https://www.kubernetes.dev/resources/keps/5419/)
- [IP/CIDR Validation Improvements](https://www.kubernetes.dev/resources/keps/4858/)
- [Explicitly Indicating Future Conformance Tests](https://www.kubernetes.dev/resources/keps/5922/)
- [Migrate kubernetes-mixin from kubernetes-monitoring to kubernetes-sigs organization](https://www.kubernetes.dev/resources/keps/5905/)
- [DRA Consumable Capacity](https://www.kubernetes.dev/resources/keps/5075/)
- [Pod Level Resource Specifications](https://www.kubernetes.dev/resources/keps/2837/)
- [Transition from SPDY to WebSockets](https://www.kubernetes.dev/resources/keps/4006/)
- [DRA Device Binding Conditions](https://www.kubernetes.dev/resources/keps/5007/)
- [Publishing ktesting](https://www.kubernetes.dev/resources/keps/6356/)
- [DRA Partitionable Devices](https://www.kubernetes.dev/resources/keps/4815/)

## Deprecations, removals and community updates

As Kubernetes develops and matures, features may be deprecated, removed, or replaced with better
ones for the project's overall health.

See the Kubernetes [deprecation and removal policy](/docs/reference/using-api/deprecation-policy/)
for more details on this process.

Many of these deprecations and removals were announced in the
[Kubernetes v1.38 Sneak Peek](/blog/2026/11/23/kubernetes-v1-38-sneak-peek/) blog post.

### `kubectl`: WebSocket opt-out environment variables removed

`kubectl` has used WebSockets instead of SPDY by default for `exec`, `attach` and `cp` since v1.30,
and for `port-forward` since v1.31. If you needed to, you could switch that off with the
`KUBECTL_REMOTE_COMMAND_WEBSOCKETS` and `KUBECTL_PORT_FORWARD_WEBSOCKETS` environment variables. Now
that the move to WebSockets is Stable in v1.38, both variables are gone. `kubectl` always tries
WebSockets first and only falls back to SPDY when it has to.

If your scripts or CI pipelines still set either variable, you can safely delete them. They don't do
anything anymore.

To learn more, refer to [KEP #4006](https://www.kubernetes.dev/resources/keps/4006/).

### `kubectl`: `name` removed from kuberc credential plugin allowlist entries

`kuberc` is Stable in v1.38, and it comes with a new `kubectl.config.k8s.io/v1` API. In that API, a
credential plugin allowlist entry only takes `command`. The old `name` alias (deprecated since
v1.36) didn't make the cut. If any of your allowlist entries still use `name`, switch them to
`command`.

To learn more, read [kubectl user preferences (kuberc)](/docs/reference/kubectl/kuberc/) or refer to
[KEP #3104](https://www.kubernetes.dev/resources/keps/3104/).

### `kubectl` stops using the `/openapi/v2` schema

`kubectl` no longer downloads the deprecated `/openapi/v2` document. `kubectl apply`, `create`,
`replace` and `diff` use `/openapi/v3` and server-side validation instead, and `kubectl explain` no
longer falls back to v2 when v3 isn't available. The `kubectl explain --output=plaintext-openapiv2`
option is now deprecated and will be removed in a future release, so if you use it, now is a good
time to switch to the default output.

See [kubernetes/kubernetes#143396](https://github.com/kubernetes/kubernetes/pull/143396) and
[kubernetes/kubernetes#143328](https://github.com/kubernetes/kubernetes/pull/143328) for details.

### Removal of the `metrics.k8s.io/v1alpha1` and `apidiscovery.k8s.io/v2beta1` APIs

Two old API versions are gone in v1.38. The `metrics.k8s.io/v1alpha1` API was deprecated and unused,
so it's been removed. If anything still calls it, move it to `metrics.k8s.io/v1`, which went Stable
in v1.37. The `apidiscovery.k8s.io/v2beta1` aggregated discovery types (and the
`AggregatedDiscoveryRemoveBetaType` feature gate) have also been removed. Clients should use
`apidiscovery.k8s.io/v2`.

See [kubernetes/kubernetes#140862](https://github.com/kubernetes/kubernetes/pull/140862) and
[kubernetes/kubernetes#141208](https://github.com/kubernetes/kubernetes/pull/141208) for details.

### Pod-level resources: swap behavior changes on `LimitedSwap` nodes {#pod-level-resources-swap}

This one is easy to miss. On Linux nodes running cgroup v2 with `swapBehavior: LimitedSwap`, the
kubelet now works out swap limits for Pods that use pod-level resources from the Pod's pod-level
memory settings. In practice, that means a Pod whose pod-level memory request equals its memory
limit gets no swap at all, for the Pod or any of its containers, even if a container sets a memory
request lower than its limit. If you have workloads that rely on swap, check them before you
upgrade.

To learn more, refer to [KEP #2837](https://www.kubernetes.dev/resources/keps/2837/).

### Feature gates removed for long-stable features

A batch of feature gates for features that have been Stable and locked on for several releases were
removed in v1.38, including `DynamicResourceAllocation`, `NodeSwap`,
`SeparateTaintEvictionController`, `PodSchedulingReadiness`, `MatchLabelKeysInPodAffinity`,
`RelaxedEnvironmentVariableValidation`, `CustomResourceFieldSelectors`, `CRDValidationRatcheting`,
`ExecProbeTimeout`, `SystemdWatchdog`, `KubeletTracing` and `SupplementalGroupsPolicy`. The features
themselves aren't going anywhere. Only the switches are gone. If you still set any of these in
`--feature-gates` or a component config file, take them out before you upgrade. The full list is in
the
[release notes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md).

### Release notes
Check out the full details of the Kubernetes v1.38 release in our
[release notes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md).

### Availability

Kubernetes v1.38 is available for download on
[GitHub](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0) or on the
[Kubernetes download page](/releases/download/).

To get started with Kubernetes, check out these [interactive tutorials](/docs/tutorials/) or run
local Kubernetes clusters using [minikube](https://minikube.sigs.k8s.io/).

You can also easily install v1.38 using [kubeadm](/docs/setup/independent/create-cluster-kubeadm/).

### Release team

Kubernetes is only possible with the support, commitment, and hard work of its community. Each
release team is made up of dedicated community volunteers who work together to build the many pieces
that make up the Kubernetes releases you rely on.

This requires the specialized skills of people from all corners of our community, from the code
itself to its documentation and project management.

We would like to thank the entire
[release team](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)
for the hours spent hard at work to deliver the Kubernetes v1.38 release to our community.

The Release Team's membership ranges from first-time shadows to returning team leads with experience
forged over several release cycles.

A very special thanks goes out to our release lead,
[Sreeram Venkitesh](https://github.com/sreeram-venkitesh), for supporting us through a successful
release cycle, advocating for us, making sure that we could all contribute in the best way possible,
and challenging us to improve the release process.

### Project velocity

The CNCF K8s
[DevStats](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&var-period=m&var-repogroup_name=All)
project aggregates a number of interesting data points related to the velocity of Kubernetes and
various sub-projects.

This includes everything from individual contributions to the number of companies that are
contributing and is an illustration of the depth and breadth of effort that goes into evolving this
ecosystem.

In the v1.38 release cycle, which ran for 15 weeks from August 31st, 2026, to December 16th, 2026,
contributions to Kubernetes reached a maximum of 328 different companies and 2762 individuals.

Source for this data:

- [Companies contributing to Kubernetes](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&from=1788114600000&to=1797359400000&var-period=m&var-repogroup_name=Kubernetes&var-repo_name=kubernetes%2Fkubernetes)
- [Overall ecosystem contributions](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&from=1788114600000&to=1797359400000&var-period=m&var-repogroup_name=All&var-repo_name=kubernetes%2Fkubernetes)

By contribution we mean when someone makes a commit, code review, comment, creates an issue or PR,
reviews a PR (including blogs and documentation), or comments on issues and PRs.

If you are interested in contributing, see our
[getting started](https://www.kubernetes.dev/docs/guide/#getting-started) page.

### Event updates

Explore the upcoming KubeCons worldwide:

- [KubeCon + CloudNativeCon Europe](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/):
  March 15–18, 2027, in Barcelona, Spain
- [KubeCon + CloudNativeCon China](https://www.lfopensource.cn/open-nexus-china/): May 12–13, 2027,
  in Shanghai, China
- [KubeCon + CloudNativeCon Japan](https://events.linuxfoundation.org/kubecon-cloudnativecon-japan/):
  August 25–26, 2027, in Yokohama, Japan
- [KubeCon + CloudNativeCon India](https://events.linuxfoundation.org/kubecon-cloudnativecon-india/):
  September 9–10, 2027, in Bengaluru, India
- [KubeCon + CloudNativeCon North America](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/):
  November 8–11, 2027, in New Orleans, United States

Explore the upcoming Kubernetes Community Days (KCDs) taking place in the first half of 2027:

#### January 2027

- [KCD Panama](https://community2.cncf.io/events/details/cncf-kcd-panama-presents-kcd-panama/):
  January 22, 2027, in Panama City, Panama

#### February 2027

- [KCD Florida – Miami](https://community2.cncf.io/events/details/cncf-kcd-florida-presents-kcd-florida-2026-miami/):
  February 19, 2027, in Miami, United States

#### March 2027

- [KCD Beijing](https://ocgroups.dev/cncf/group/kcd-beijing/event/emqx6ph): March 20, 2027, in
  Beijing, China
- [KCD Bangkok](https://sessionize.com/kcd-bangkok-2027/): March 25, 2027, in Bangkok, Thailand

#### April 2027

- [KCD Washington DC](https://community2.cncf.io/events/details/cncf-kcd-washington-dc-presents-kcd-washington-dc-1/):
  April 13, 2027, in Washington, DC, United States
- [KCD Cairo](https://kcdcairo.com): April 16, 2027, in Cairo, Egypt

You can find the latest event details at the [CNCF Events Page](https://www.cncf.io/events/).

### Upcoming release webinar

Join members of the Kubernetes v1.38 Release Team on Wednesday, January 13th, 2027 at 5:00 PM
(UTC) to learn about the release highlights of this release. For more information and registration,
visit the [event page on the CNCF Online Programs site](https://community2.cncf.io/j/wfjrg6s3mp3c2/).

## Get involved

The simplest way to get involved with Kubernetes is by joining one of the many
[Special Interest Groups](https://kubernetes.dev/community/community-groups/sigs/) (SIGs) that align
with your interests.

If you don't know where to start, join our monthly
[New Contributor Orientations](https://www.kubernetes.dev/docs/orientation/) where we teach the
community how the project is structured, and we'll guide you on how to make your first contribution
to the project.

- Read more on how to become a [Kubernetes Contributor](https://www.kubernetes.dev/docs/guide/)
- Read more about what’s happening with Kubernetes on our [blog](https://kubernetes.io/blog/)
- Join us on [Slack](https://slack.k8s.io/)
- Follow us on [X](https://x.com/kubernetesio)
- Follow us on [LinkedIn](https://www.linkedin.com/company/kubernetes/)
- Follow us on [Bluesky](https://bsky.app/profile/kubernetes.io) for the latest updates
- Join the community discussion on [Discuss](https://discuss.kubernetes.io/)
- Post questions (or answer questions) on
  [Stack Overflow](https://stackoverflow.com/questions/tagged/kubernetes)
- Share your [Kubernetes End User Story](https://www.cncf.io/case-studies/)
- Learn more about the
  [Kubernetes Release Team](https://github.com/kubernetes/sig-release/tree/master/release-team)
