---
layout: blog
title: "Kubernetes v1.38: Dynamic Pods (Alpha)"
draft: true
slug: kubernetes-v1-38-dynamic-pods-alpha
author: >
  Natasha Sarkar (Google),
  Tim Allclair (Google)
---

The Kubernetes team is excited to introduce the **Dynamic Pods** effort to the community! For 
most of Kubernetes history, we have treated most of the fields in the Pod specification as static
configuration that could not be changed after the Pod was initially created. For traditional
Kubernetes workloads such as web applications and microservices  where deployment upgrade strategies govern every change, this model made sense. But in this
new era of AI agents, it is becoming crucial to relax that constraint.

## What are Dynamic Pods?

The *Dynamic Pods* effort is centered around making more fields in the Pod mutable at runtime so that
Pods become flexible, reusable execution environments. We started this work with the [In-Place Pod Resize](/blog/2025/12/19/kubernetes-v1-35-in-place-pod-resize-ga/) feature, which made container resource fields 
mutable. This paves the way for us to make more fields in the `PodSpec` mutable after pod creation. 

We are pleased to announce our first two complementary **alpha** features in Kubernetes 1.38 built
around a new **pods/dynamic** subresource:

### 1. Dynamic Containers ([KEP-5972](https://kep.k8s.io/5972)).

Behind the `DynamicContainers` feature gate, you can now *add*, *remove*, or *reorder* main containers in a running Pod without recreating it

Dynamic containers aims to transform the pod into an execution envelope that is
capable of meeting the demands of modern AI workloads including high-performance batch workloads 
leveraging special-purpose frameworks, and low-latency execution environments for agentic workloads.
Some common use cases include:

* *Hierarchical Scheduling*: With hierarchical scheduling, specialized control planes (like Ray or Slurm) are responsible for fine-grained resource management and container lifecycles, treating Kubernetes-allocated Pods as a resource envelope.

* *Decoupling Runtime Initialization*: Latency-critical workloads can take advantage of pods that
have been 'pre-warmed' so they are ready to leave worker containers without requiring the latency
of pod initialization. This startup latency includes scheduling, resource allocation, sandbox
startup, volume and device attachment, and more. 

### 2. Dynamic Volumes ([KEP-6395](https://kep.k8s.io/6395)). 

Kubernetes 1.38 introduces the first in a planned series of features to support the "Dynamic 
Volumes" effort. Behind the `DynamicNodeLocalEphemeralVolumes` feature gate, you can *add*, *remove* 
or *reorder* node-local ephemeral volumes (`emptyDir`, `configMap`, `secret`, `projected`, and OCI 
`image`) on a running Pod. 

In Kubernetes v1.38 alpha, `volumeMounts` on already-existing containers remain immutable. 
Dynamically added volumes can be mounted by newly added main containers (in the same or a subsequent 
`pods/dynamic` request) or by newly created ephemeral containers (via `pods/ephemeralcontainers`). A 
volume can be removed from `.spec.volumes` once no remaining container in the Pod spec references 
it—including in the same atomic `pods/dynamic` request that removes the container mounting it.

Future iterations of this feature as well as future features planned for 1.39 and beyond will expand
the Dynamic Volumes functionality to support both other volume types as well as mount newly added
volumes into preexisting containers.

Like Dynamic Containers, Dynamic volumes support the demands of modern AI workload architecture that 
treat either full pods or containers themselves as pre-warmed workers that can execute various 
tasks. Some use cases  include:

* *Heterogeneous Task Workers & Batch Runners*: Any workload architecture utilizing "worker" pods or containers that execute varying sequential tasks benefits from dynamic volume swapping. As different tasks arrive, each task demands its own configuration, credentials, or scratch datasets. Dynamic volumes allow worker pods to swap in the volumes required for each specific task without pod recreation.

* *Sandboxed Workload Runners & Agentic Sandboxes*: Modern sandboxed workload runners host long-running containers (e.g., sandboxed runners) that execute distinct jobs sequentially. Each job requires an isolated workspace volume (e.g., emptyDir scratch or projected tokens). 

* *Pre-Warmed Sandbox Pods*: Systems pre-warm pods on nodes with pre-pulled container images and 
initialized runtimes. When a tenant workload arrives, tenant-specific configuration (`configMap`, 
`secret`, `projected`) must be injected into the pre-warmed pod without destroying the warm sandbox.

* *Dynamic Containers Synergy*: Dynamic Containers introduces the /dynamic subresource to add and 
remove containers dynamically. However, Dynamic Containers alone explicitly constrains dynamic 
containers to only mount volumes already defined at pod creation. This proposal removes this 
limitation, allowing dynamic containers to bring their own volumes.

## Introducing the `pods/dynamic` subresource

Users familiar with the in-place Pod resize feature might recall that we introduced the `pods/resize`
subresource to allow container resource resizing in order to protect existing controllers,
cluster invariants, and RBAC roles. Using the same rationale, standard updates to both the main
`pods` endpoint (and `pods/resize`) continue to keep `.spec.containers` and `.spec.volumes` 
structurally immutable.

As part of the introduction of Dynamic Pods, we are introducing a new **`pods/dynamic`** subresource.
Enabling either `DynamicContainers` or `DynamicNodeLocalEphemeralVolumes` exposes this subresource.
Updates and patches sent through `pods/dynamic` permit everything allowed on `/pods` and `pods/resize`, 
plus the feature sets supported by `DynamicContainers` or `DynamicNodeLocalEphemeralVolumes`,
depending on which feature gates are enabled.

Though we have only made a subset of `PodSpec` fields immutable through `pods/dynamic` in this
release, future releases may relax more fields to be immutable. Users,
controller and webhook authors, and cluster administrators should treat the `pods/dynamic`
subresource as potentially permitting any field in the `PodSpec` as mutable.

As a Beta graduation requirement, the `pods/dynamic` subresource will fail closed 
without full admission coverage. This means that any admission webhook or policy that 
intercepts pod creation, update, or resize will also need to intercept the `pods/dynamic` subresource. 
If this condition is not met, requests to `pods/dynamic` will be 
automatically rejected. This feature was not implemented for alpha, but is planned 
for v1.39.

### Access control and safety switches

Because modifying a running Pod's containers volumes is a potentially destructive operation, it
is treated as requiring explicit persmission.

The default `admin`, `edit`, and `view` ClusterRoles do not grant access to `pods/dynamic`. Cluster administrators must explicitly grant `update` or `patch` permissions on `pods/dynamic` to authorized
users and controllers.

Additionally, Kubernetes v1.38 introduces the `--disable-pod-resources` flag on `kube-apiserver`
as a mechanism to allow operators to disable optional pod resources. This means that operators can
set `--disable-pod-subresources=dynamic` in order to disable these features cluster-wide.

## How it works under the hood

### Atomic two-stage allocation and actuation

In-place Pod resize introduced a two-stage model for the kubelet to to process a container resize request:
1. *Allocation*: During allocation, the Kubelet runs its own admission check for the update. If this succeeds, the Kubelet considers the update "allocated" and writes the "allocated" resources to an internal checkpoint.
2. *Actuation*: Once the resources are "allocated", the Kubelet reads the allocated `PodSpec` from the 
allocation checkpoint and *actuates* the updates by modifying the pod and container-level cgroup values.

The new `Pod` mutations allowed under `DynamicContainers` and `DynamicNodeLocalEphemeralVolumes` follow
the same allocation and actuation model. Allocation happens atomically, meaning that either the *entire* 
new `PodSpec` is allocated, or is rejected in an all-or-nothing manner. This means, for example, that if 
you dynamically add a volume and also increase container resources beyond the node's current capacity, the
entire update will be rejected and Kubelet will continue running the previously allocated `PodSpec`.

Once container or volume updates are successfully allocated, Kubelet *actuates* the updates by
starting/stopping containers and mounting/unmounting volumes as needed.

### The Kubelet `allocatedPods` endpoint

In Kubernetes v1.37, we introduced an `/allocatedPods` endpoint to the Kubelet, which functions similarly 
to `/pods` and `/runningPods`, and returns a list of all the allocated pods on the node. An allocated pod 
is represented as a `v1.Pod` object, but the status field is left blank. The subpath `/allocatedPods/<POD UID>` can be used to fetch an individual allocated pod.

### Admission, authorization, and version skew

Automatic fail-closed enforcement for third-party admission webhooks and policies is planned, but not yet 
implemented in v1.38. Before granting access to `pods/dynamic` on a cluster that enforces Pod policies 
through custom webhooks or admission policies, make sure those rules also match `UPDATE` requests on
`pods/dynamic`.

## Walkthrough: running a dynamic container with dynamic volumes

The following walkthrough demonstrates adding a task container together with a `configMap` volume and an `emptyDir` scratch volume to a running Pod, observing their status, and removing them cleanly—all while the Pod's original container keeps running untouched.

### Prerequisites and getting started

To experiment with these alpha features in Kubernetes v1.38:

1. **Enable the feature gates** on both `kube-apiserver` and `kubelet`:
   * `DynamicContainers=true` (requires `InPlacePodLevelResourcesVerticalScaling` and `NodeDeclaredFeatures`, both enabled by default in v1.38)
   * `DynamicNodeLocalEphemeralVolumes=true` (requires `NodeDeclaredFeatures`; can be enabled with or without `DynamicContainers`)

2. **Grant explicit RBAC permissions** to users or controllers that should mutate running Pods via `pods/dynamic`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-dynamic-editor
rules:
- apiGroups: [""]
  resources: ["pods/dynamic"]
  verbs: ["get", "update", "patch"]
```

### 1. Create a ConfigMap and a warm Pod

First, create a `ConfigMap` for the upcoming task and a running Pod. Note that the Pod's initial container specifies CPU and memory requests (giving the Pod `Burstable` QoS) so that dynamically added containers can also declare requests without changing the Pod's [QoS class](/docs/concepts/workloads/pods/pod-qos/).

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: task-1-config
data:
  prompt.txt: "Summarize quarterly metrics"
---
apiVersion: v1
kind: Pod
metadata:
  name: warm-worker
spec:
  terminationGracePeriodSeconds: 5
  containers:
  - name: runner
    image: busybox:1.36
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "100m"
        memory: "64Mi"
```

Apply the manifest and wait until the Pod is running and ready:

```shell
kubectl apply -f warm-worker.yaml
kubectl wait --for=condition=Ready pod/warm-worker
```

### 2. Atomically add a container and ephemeral volumes via `pods/dynamic`

Using `kubectl`, patch the `dynamic` subresource to add `task-config` (`configMap`), `task-scratch` (`emptyDir`), and a new main container `task-1` that mounts both:

```shell
kubectl patch pod warm-worker --subresource=dynamic --patch '{
  "spec": {
    "volumes": [
      {
        "name": "task-config",
        "configMap": {
          "name": "task-1-config"
        }
      },
      {
        "name": "task-scratch",
        "emptyDir": {}
      }
    ],
    "containers": [
      {
        "name": "task-1",
        "image": "busybox:1.36",
        "command": ["sh", "-c", "cat /mnt/config/prompt.txt && echo done > /mnt/scratch/out && sleep 3600"],
        "resources": {
          "requests": {
            "cpu": "100m",
            "memory": "64Mi"
          }
        },
        "volumeMounts": [
          {
            "name": "task-config",
            "mountPath": "/mnt/config"
          },
          {
            "name": "task-scratch",
            "mountPath": "/mnt/scratch"
          }
        ]
      }
    ]
  }
}'
```

### 3. Inspect container and volume status

Check the Pod's status with `kubectl get pod warm-worker -o yaml`. You will see:

* **`status.volumeStatuses`:** Each active node-local ephemeral volume reports its host preparation phase via `hostPhase` (`Pending`, `HostMounted`, or `Unmounting`). Once prepared on the node, both `task-config` and `task-scratch` report `hostPhase: HostMounted`.
* **`status.containerStatuses`:** `runner` continues running with `restartCount: 0`, while `task-1` is `Running` with its active `volumeMounts` populated.

```yaml
status:
  phase: Running
  volumeStatuses:
  - name: task-config
    hostPhase: HostMounted
  - name: task-scratch
    hostPhase: HostMounted
  containerStatuses:
  - name: runner
    ready: true
    restartCount: 0
    state:
      running:
        startedAt: "2026-12-01T10:00:05Z"
  - name: task-1
    ready: true
    restartCount: 0
    state:
      running:
        startedAt: "2026-12-01T10:02:11Z"
    volumeMounts:
    - name: task-config
      mountPath: /mnt/config
    - name: task-scratch
      mountPath: /mnt/scratch
```

### 4. Remove the container and its volumes together

When the task finishes, remove `task-1`, `task-config`, and `task-scratch` in one atomic Strategic Merge Patch against `pods/dynamic`:

```shell
kubectl patch pod warm-worker --subresource=dynamic --patch '{
  "spec": {
    "containers": [
      {"name": "task-1", "$patch": "delete"}
    ],
    "volumes": [
      {"name": "task-config", "$patch": "delete"},
      {"name": "task-scratch", "$patch": "delete"}
    ]
  }
}'
```

Once the kubelet allocates the update:

1. `task-1` is gracefully terminated, its `volumeMounts` status is cleared, and its status transitions to `Terminated`.
2. `task-config` and `task-scratch` report `hostPhase: Unmounting` while the kubelet waits for `task-1` to exit and tears down the host mount directories, then are pruned from `status.volumeStatuses` once host cleanup finishes.
3. `runner` remains uninterrupted throughout.

Even after `task-1` has been removed from `.spec.containers`, its `Terminated` status and logs remain available until pruned or garbage-collected:

```shell
kubectl logs warm-worker -c task-1
```

```console
Summarize quarterly metrics
```

## Current limitations (Alpha)

Both features are intentionally scoped for their initial alpha release in v1.38. When trying it out, keep the following constraints in mind (though some of these are
likely to be relaxed in future releases):

* **Pod lifecycle and platform:** Dynamic container and volume updates are only allowed while the Pod is in the `Running` phase, all init containers have completed, and is not terminating. Static Pods and Windows Pods are not supported.
* **Main containers only:** Only `.spec.containers` can be added, removed, or reordered. `initContainers` (including restartable sidecar containers) cannot be modified. A Pod must retain at least one main container.
* **Container security and resource constraints:**
  * Dynamically added containers cannot set `securityContext.privileged: true`, `securityContext.cgroupOptions`, or `ports[*].hostPort`.
  * Added and removed containers can only declare `cpu` and `memory` resources (matching the resources supported by in-place resize), and adding or removing containers cannot change the Pod's QoS class.
  * Adding or removing containers is rejected as `Infeasible` by the kubelet if swap is enabled for the container, or on `Guaranteed` Pods with exclusive CPU/memory allocation policies (including Pod-level exclusive resource managers).
* **Volume scope and mount mutability:**
  * Only `emptyDir`, `configMap`, `secret`, `projected`, and OCI `image` volumes are supported. `PersistentVolumeClaim`, CSI, and `hostPath` volumes are not supported in alpha.
  * `volumeMounts` on existing containers remain immutable in v1.38 alpha; dynamically added volumes can only be mounted by newly added dynamic containers or ephemeral containers. Live hot-plugging volumes into already-running containers without a container restart is out of scope for alpha.
* **Removal ordering:** A container cannot be removed until its status has been reported in `status.containerStatuses`, and a mounted volume cannot be removed until its status has been reported.
* **Ecosystem assumptions:** Third-party controllers, service meshes, logging agents, and custom admission webhooks may assume `.spec.containers` and `.spec.volumes` never change after Pod creation. Audit and test cluster add-ons before enabling these feature gates.

## What's next?

Dynamic Containers and Dynamic Node-Local Ephemeral Volumes are foundational building blocks, and substantial follow-up work is already planned across SIG Node and SIG Storage:

* **Hardening `pods/dynamic` for Beta:** Adding fail-closed admission enforcement so custom webhooks and policies matching `pods` cannot be silently bypassed via `pods/dynamic`, revisiting the removed-container retention limit (`10`) and pending condition reporting for non-resize updates, and exploring status update coalescing for high-churn workloads.
* **Expanding dynamic volume capabilities:** Supporting `volumeMounts` updates on existing containers (via container restart and exploring live hot-plug without restart), evaluating support for `initContainers` / sidecars and `hostPath` volumes, adding richer volume mount error reporting and metrics, and following up with separate KEPs for dynamic non-attachable PersistentVolumes (such as local PVs and FUSE/NFS CSI drivers) and cloud-attached PersistentVolumes.
* **Ecosystem integration:** Collaborating with framework authors (such as Ray, Slurm, and agent sandbox projects) and Kubernetes controller maintainers to gather real-world feedback on dynamic Pod workflows.

## Get involved and share feedback

Because both features are entering alpha in Kubernetes v1.38, early experimentation and feedback from cluster operators, platform builders, and controller authors are especially valuable!

* Read the full proposals:
  * [KEP-5972: Dynamic Containers](https://kep.k8s.io/5972)
  * [KEP-6395: Dynamic Node-Local Ephemeral Volumes](https://kep.k8s.io/6395)
* Explore related documentation:
  * [Pod Lifecycle](/docs/concepts/workloads/pods/pod-lifecycle/)
  * [Ephemeral Volumes](/docs/concepts/storage/ephemeral-volumes/)
  * [Node Declared Features](/docs/concepts/scheduling-eviction/node-declared-features/)
  * [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/)
  * [Feature Gates](/docs/reference/command-line-tools-reference/feature-gates/)
* Join the discussion with the owning SIGs:
  * **SIG Node:** Slack [`#sig-node`](https://kubernetes.slack.com/messages/sig-node) · [Mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-node) · [SIG Node community](https://github.com/kubernetes/community/tree/master/sig-node)
  * **SIG Storage:** Slack [`#sig-storage`](https://kubernetes.slack.com/messages/sig-storage) · [Mailing list](https://groups.google.com/a/kubernetes.io/g/kubernetes-sig-storage) · [SIG Storage community](https://github.com/kubernetes/community/tree/master/sig-storage)
