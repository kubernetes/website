---
layout: blog
title: "Kubernetes v1.38: Updates to Container Lifecycle"
draft: true
slug: kubernetes-v1-38-updates-to-container-lifecycle
author: >
  [Sreeram Venkitesh](https://github.com/sreeram-venkitesh) (DigitalOcean)
---

The `StopSignal` lifecycle that lets you customize a container's stop signal, first introduced in Kubernetes v1.33, is being promoted to beta in Kubernetes v1.38. 

This blog post goes into the details of this new feature and how you can use it.

## Container stop signals

Container runtimes like containerd and CRI-O honor a `StopSignal` instruction in the container image definition. This instruction can be used to configure a custom stop signal that the container runtime will use to terminate the container. This signal was not originally part of the Kubernetes API. Until Kubernetes v1.33, the only way to override it was by rebuilding your container image with a custom stop signal instruction.

This new functionality, available under the `ContainerStopSignals` feature gate, is on by default starting in Kubernetes v1.38. In order to use it, the user has to specify the Pod's operating system through `.spec.os.name`. This enforcement allows us to cross-validate the stop signal against the operating system to ensure the containers in the Pod can be terminated with the defined stop signal on the operating system of the node the Pod is being scheduled to. 

For example, the `SIGUSR1` signal, which is supported on Linux nodes, can only be used if the Pod is scheduled to run on a Linux node. This is the reason we need to specify `spec.os.name` as `linux` to be able to use the signal. If a Pod is being scheduled to a Windows node, you will only have `SIGTERM` and `SIGKILL` as valid signals. You cannot specify a `containers[*].lifecycle.stopSignal` if the `spec.os.name` field is nil or unset.

Overriding stop signals is supported for both containerd and CRI-O container runtimes. For the full list of signals supported on Linux nodes, see the [`Signal` type in the Kubernetes API source](https://github.com/kubernetes/kubernetes/blob/ce9710e510979a14cdbe27f70fd695cf5a703db7/staging/src/k8s.io/api/core/v1/types.go#L3509-L3575).

## Default behavior

If a container has a stop signal defined in its lifecycle, the runtime uses the signal you define to kill the container. If there is no custom stop signal defined in the container lifecycle, the runtime falls back to the stop signal defined in the container image. If there is no stop signal defined in the container image either, the default stop signal of the container runtime is used. The default signal is `SIGTERM` for both containerd and CRI-O.

## How to use container stop signals?

To override the default stop signal of a container running on Kubernetes v1.38, you can define the `stopSignal` lifecycle in the container spec like so:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  os:
    name: linux
  containers:
    - name: nginx
      image: nginx:latest
      lifecycle:
        stopSignal: SIGUSR1
```

The above example creates a Pod whose container will be terminated using the `SIGUSR1` signal.

## How do I get involved?

This feature is driven by the [SIG Node](https://github.com/Kubernetes/community/blob/master/sig-node/README.md). If you are interested in helping develop this feature, sharing feedback, or participating in any other ongoing SIG Node projects, please reach out to us!

You can reach SIG Node by several means:
- Slack: [#sig-node](https://kubernetes.slack.com/messages/sig-node)
- [Mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-node)
- [Open Community Issues/PRs](https://github.com/kubernetes/community/labels/sig%2Fnode)

You can also contact me directly:
- GitHub: @sreeram-venkitesh
- Slack: @sreeram.venkitesh
