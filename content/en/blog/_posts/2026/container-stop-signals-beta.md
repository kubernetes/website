---
layout: blog
title: "Kubernetes v1.38: Updates to Container Lifecycle"
draft: true
slug: kubernetes-v1-38-updates-to-container-lifecycle
author: >
  Sreeram Venkitesh (DigitalOcean)
---

The `StopSignal` lifecycle hook that lets you customize a container's stop signal is graduating to beta starting Kubernetes v1.38. Kubernetes v1.33 had introduced the new `StopSignal` lifecycle in the Pod API which allowed you to override the stop signal sent to containers when they are being terminated.

This blog post goes into the details of this new feature and how you can use it.

## Container stop signals

Container runtimes like containerd and CRI-O honor a `StopSignal` instruction in the container image definition. This instruction can be used to configure a custom stop signal that the container runtime will use to terminate the container. This stop signal was not originally part of the Kubernetes API. Until Kubernetes v1.33, the only way to override the stop signal for containers was by rebuilding your container image with the new custom stop signal.

The `ContainerStopSignals` feature gate added in Kubernetes v1.33 adds stop signal to the Kubernetes API. This allowed users to specify a custom stop signal in the container spec. Starting Kubernetes v1.38, the `ContainerStopSignals` feature gate has graduated to beta and will be turned on by default. In order to use this feature, the Pod is expected to have its operating system specified with `spec.os.name`. This is enforced so that we can cross-validate the stop signal against the operating system and make sure that the containers in the Pod can be terminated with the defined stop signal on the operating system of the node the Pod is being scheduled to. For Pods running on Windows nodes, only `SIGTERM` and `SIGKILL` are allowed as valid signals. Find the full list of signals supported in Linux nodes [here](https://github.com/kubernetes/kubernetes/blob/ce9710e510979a14cdbe27f70fd695cf5a703db7/staging/src/k8s.io/api/core/v1/types.go#L3509-L3575).

## Default behavior

If a container has a stop signal defined in its lifecycle, the container runtime would use the signal defined in the lifecycle to kill the container, if the operating system also supports the specified signal. If there is no custom stop signal defined in the container lifecycle, the runtime will fallback to the stop signal defined in the container image. If there is no stop signal defined in the container image, the default stop signal of the container runtime would be used. The default signal is `SIGTERM` for both container and CRI-O

## How to use container stop signals?

To override the default stop signal of a container running on Kubernetes v1.38, yuo can define the StopSignal lifecycle in the container spec like so:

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

Note that the `SIGUSR1` signal can only be used if the container's Pod is scheduled to run on Linux node. This is the reason we need to specify `spec.os.name` as `linux` to be able to use the signal. If a Pod is being scheduled to a Windows node, you will only have `SIGTERM` and `SIGKILL` as valid signals. `spec.os.name` is a prerequisite to using `stopSignal` and you cannot specify a `containers[*].lifecycle.stopSignal` if the `spec.os.name` field is nil or unset. Overriding stop signals is supported for both containerd and CRI-O container runtimes. 

## How do I get involved?

This feature is driven by the [SIG Node](https://github.com/Kubernetes/community/blob/master/sig-node/README.md). If you are interested in helping develop this feature, sharing feedback, or participating in any other ongoing SIG Node projects, please reach out to us!

You can reach SIG Node by several means:
- Slack: [#sig-node](https://kubernetes.slack.com/messages/sig-node)
- [Mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-node)
- [Open Community Issues/PRs](https://github.com/kubernetes/community/labels/sig%2Fnode)

You can also contact me directly:
- GitHub: @sreeram-venkitesh
- Slack: @sreeram.venkitesh
