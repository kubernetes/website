---
reviewers:
- verb
- yujuhong
title: Ephemeral Containers
content_type: concept
weight: 60
---

<!-- overview -->

{{< feature-state state="stable" for_k8s_version="v1.25" >}}

This page provides an overview of ephemeral containers: a special type of container
that runs temporarily in an existing {{< glossary_tooltip term_id="pod" >}} to
accomplish user-initiated actions such as troubleshooting. You use ephemeral
containers to inspect services rather than to build applications.

<!-- body -->

## Understanding ephemeral containers

{{< glossary_tooltip text="Pods" term_id="pod" >}} are the fundamental building
block of Kubernetes applications. Since Pods are intended to be disposable and
replaceable, you cannot add a container to a Pod once it has been created.
Instead, you usually delete and replace Pods in a controlled fashion using
{{< glossary_tooltip text="deployments" term_id="deployment" >}}.

Sometimes it's necessary to inspect the state of an existing Pod, however, for
example to troubleshoot a hard-to-reproduce bug. In these cases you can run
an ephemeral container in an existing Pod to inspect its state and run
arbitrary commands.

### What is an ephemeral container?

Ephemeral containers differ from other containers in that they lack guarantees
for resources or execution, and they will never be automatically restarted, so
they are not appropriate for building applications.  Ephemeral containers are
described using the same `ContainerSpec` as regular containers, but many fields
are incompatible and disallowed for ephemeral containers.

- Ephemeral containers may not have ports, so fields such as `ports`,
  `livenessProbe`, `readinessProbe` are disallowed.
- Pod resource allocations are immutable, so setting `resources` is disallowed.
- Setting container-level namespace options such as `hostCgroupNamespace` is also disallowed.
- For a complete list of allowed fields, see the [EphemeralContainer reference
  documentation](/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#ephemeralcontainer-v1-core).

Ephemeral containers are created using a special `ephemeralcontainers` handler
in the API rather than by adding them directly to `pod.spec`, so it's not
possible to add an ephemeral container using `kubectl edit`.

Like regular containers, you may not change or remove an ephemeral container
after you have added it to a Pod.

To add or remove app containers in a running Pod, see
[Dynamic Containers](/docs/concepts/workloads/pods/dynamic-containers/).

{{< note >}}
Ephemeral containers are not supported by [static pods](/docs/tasks/configure-pod-container/static-pod/).
{{< /note >}}

## Uses for ephemeral containers

Ephemeral containers are useful for interactive troubleshooting when `kubectl
exec` is insufficient because a container has crashed or a container image
doesn't include debugging utilities.

In particular, [distroless images](https://github.com/GoogleContainerTools/distroless)
enable you to deploy minimal container images that reduce attack surface
and exposure to bugs and vulnerabilities. Since distroless images do not include a
shell or any debugging utilities, it's difficult to troubleshoot distroless
images using `kubectl exec` alone.

When using ephemeral containers, it's helpful to enable [process namespace
sharing](/docs/tasks/configure-pod-container/share-process-namespace/) so
you can view processes in other containers.

## Access control {#access-control}

Adding an ephemeral container to a running Pod uses the Pod's
`ephemeralcontainers` subresource rather than being writable via `pod.spec`.
This is a deliberate design choice. Some admission plugins and security policies don't recognize ephemeral containers, and treating
ephemeral container creation as a distinct API surface lets cluster
administrators make an explicit decision about who may add containers to
already-running Pods.

For the same reason, the `pods/ephemeralcontainers` subresource is **not**
included in the default `admin` and `edit`
[user-facing ClusterRoles](/docs/reference/access-authn-authz/rbac/#user-facing-roles).
To allow users to add ephemeral containers (for example, by running
[`kubectl debug`](/docs/reference/kubectl/generated/kubectl_debug/)),
cluster administrators must grant the `patch` (and typically `update`) verb
on `pods/ephemeralcontainers` explicitly. See
[Debug Running Pods: Permissions for ephemeral containers](/docs/tasks/debug/debug-application/debug-running-pod/#ephemeral-container-permissions)
for recommended approaches.

## {{% heading "whatsnext" %}}

* Learn how to [debug pods using ephemeral containers](/docs/tasks/debug/debug-application/debug-running-pod/#ephemeral-container).

