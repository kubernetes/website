---
title: "verify kubectl install"
description: "How to verify kubectl."
headless: true
_build:
  list: never
  render: never
  publishResources: false
---

In order for kubectl to find and access a Kubernetes cluster, it needs a
[kubeconfig file](/docs/concepts/configuration/organize-cluster-access-kubeconfig/).
Installing kubectl does not create this file for you. How you get one depends
on how the cluster was set up:

* If someone else runs the cluster, for example your cluster administrator,
  ask them for a kubeconfig file.
* Local cluster tools such as [minikube](https://minikube.sigs.k8s.io/docs/start/)
  and [kind](https://kind.sigs.k8s.io/) write it to `~/.kube/config`
  automatically when they create a cluster.
* If you create a cluster with
  [kubeadm](/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/),
  `kubeadm init` writes it to `/etc/kubernetes/admin.conf`, and you copy it to
  `~/.kube/config` as described in the kubeadm output.
* If you use a managed Kubernetes service, your provider's command-line tool
  usually adds the cluster to `~/.kube/config` for you.

By default, kubectl looks for its configuration at `~/.kube/config`.
To use a different file, set the `KUBECONFIG` environment variable or pass the
`--kubeconfig` flag. In the following commands, replace `<path-to-kubeconfig>`
with the path to your kubeconfig file.

On Linux or macOS:

```shell
export KUBECONFIG=<path-to-kubeconfig>
```

On Windows, using PowerShell:

```powershell
$Env:KUBECONFIG = "<path-to-kubeconfig>"
```

To combine several kubeconfig files, see
[Configure Access to Multiple Clusters](/docs/tasks/access-application-cluster/configure-access-multiple-clusters/).

To see which configuration kubectl is currently using, run:

```shell
kubectl config view
```

Check that kubectl is properly configured by getting the cluster state:

```shell
kubectl cluster-info
```

If you see a URL response, kubectl is correctly configured to access your cluster.

If you see a message similar to the following, kubectl is not configured correctly
or is not able to connect to a Kubernetes cluster.

```
The connection to the server <server-name:port> was refused - did you specify the right host or port?
```

If you don't have a cluster yet, set one up first, and then re-run the commands
stated above. See [Getting started](/docs/setup/) for the different ways to
set up a cluster. For example, to run a cluster on your local machine, you can
use a tool such as [minikube](https://minikube.sigs.k8s.io/docs/start/) or
[kind](https://kind.sigs.k8s.io/).

If `kubectl cluster-info` returns the url response, but you can't access your cluster,
check whether it is configured properly using the following command:

```shell
kubectl cluster-info dump
```

### Troubleshooting the 'No Auth Provider Found' error message {#no-auth-provider-found}

In Kubernetes 1.26, kubectl removed the built-in authentication for the following cloud
providers' managed Kubernetes offerings. These providers have released kubectl plugins
to provide the cloud-specific authentication. For instructions, refer to the following provider documentation:

* Azure AKS: [kubelogin plugin](https://azure.github.io/kubelogin/)
* Google Kubernetes Engine: [gke-gcloud-auth-plugin](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl#install_plugin)

There could also be other causes for the same error message that are unrelated
to that change.
