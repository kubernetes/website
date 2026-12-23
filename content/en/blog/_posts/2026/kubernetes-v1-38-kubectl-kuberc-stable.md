---
layout: blog
title: "Kubernetes v1.38: kubectl user preferences (kuberc) are now stable"
date: 2026-12-21T10:30:00-08:00
slug: kubernetes-v1-38-kubectl-kuberc-stable
author: >
  [Maciej Szulik](https://github.com/soltysh) (Defense Unicorns, Inc.)
---

Kubernetes has always been rather strict when it comes to backwards compatibility.
You can read about it in the [version skew policy](https://kubernetes.io/releases/version-skew-policy/#kubectl)
or in the [deprecation policy](https://kubernetes.io/docs/reference/deprecation-policy/#deprecating-a-flag-or-cli).
On the one hand, this strong guarantee ensures that our users can always rely on
kubectl's behavior to be consistent across versions. At the same time, this puts
a lot of pressure on the kubectl maintainers to ensure that this statement remains
true. Unfortunately, sometimes this means not being able to introduce breaking
changes, even when they would protect users from unintentional deletions.
`kuberc` solves this by letting each user opt into safer behavior, without breaking
anyone else's scripts. That's why, on behalf of Kubernetes SIG CLI, I'm excited
to announce that kubectl user preferences (`kuberc`) are graduating to stable
in the 1.38 release.

The functionality of `kuberc` can be divided into three main categories:
1. _Aliases_ let you create shorter alternatives to built-in kubectl commands,
   optionally with preset flags and arguments.
2. _Defaults_ let you set default values for kubectl flags.
3. _Credential plugin policy_ controls which credential plugins kubectl may execute.

## How it works

A full description of this functionality is available [in our official documentation](/docs/reference/kubectl/kuberc/),
but this blog post should give you a quick introduction into the land of customizing
kubectl.

`kuberc` is a configuration file like any other one you may be familiar with.
By default, it is located in `~/.kube/kuberc` and is loaded by `kubectl` during
every command invocation. You don't need to create it by hand, run `kubectl kuberc view`
and if the file doesn't exist, `kubectl` offers to generate one:

{{< note >}}
Make sure to use kubectl v1.38 or later.
{{< /note >}}

```
$ kubectl kuberc view
kuberc file not found at /home/user/.kube/kuberc
Would you like to generate a default kuberc file with recommended options? (y/N): y
Updated /home/user/.kube/kuberc
```

Answering `y` will create the file with the Kubernetes [recommended default options](/docs/reference/kubectl/kuberc/#suggested-defaults):
- `apply` commands will use `--server-side` by default
- `delete` commands will use `--interactive` by default

The `kuberc` entry for the above two options is shown below:

```yaml
apiVersion: kubectl.config.k8s.io/v1
kind: Preference
defaults:
- command: apply
  options:
  - default: "true"
    name: server-side
- command: delete
  options:
  - default: "true"
    name: interactive
```

You can manage the file either by editing it directly or with the `kubectl kuberc`
command, which has two subcommands: `view` shown earlier, which displays the current
file, and `set` which sets values in its sections.

## Aliases

Aliases are meant to provide a shorthand for frequently used commands, or allow
you to customize the behavior of `kubectl` commands. For example, you can define
a shorthand for an extended `kubectl get` command like so:

```bash
kubectl kuberc set --section aliases --name gj --command get --option output=json
```

which will result in the following section being added to your `kuberc` file:

```yaml
aliases:
- command: get
  name: gj
  options:
  - default: json
    name: output
```

Now, running `kubectl gj` will execute `kubectl get` with `output=json` as the default.

## Defaults

The defaults section was populated earlier when I showed an example of running
`kubectl kuberc view`. It currently contains two default values: `--server-side=true`
for `kubectl apply` and `--interactive=true` for `kubectl delete`. As before, you
can adjust other commands by running `kubectl kuberc set`. Equivalent `kubectl kuberc set`
commands for setting these two defaults would look like:

```bash
kubectl kuberc set --section defaults --command apply --option server-side=true
```

```bash
kubectl kuberc set --section defaults --command delete --option interactive=true
```

## Credential Plugin Policy

[Credential Plugins](/docs/reference/access-authn-authz/authentication/#client-go-credential-plugins)
allow users to execute binaries responsible for acquiring credentials to authenticate
the client to the cluster. Unfortunately, this mechanism provides no way to restrict
which binaries can be executed. That is why [SIG CLI](https://www.kubernetes.dev/community/community-groups/sigs/cli/)
in cooperation with [SIG Auth](https://git.k8s.io/community/sig-auth) decided to
let users restrict which binaries can run as credential plugins.

The simplest option, and [recommended](/docs/reference/kubectl/kuberc/#credential-plugin-policy),
is the `DenyAll` policy, which prevents all exec plugins from running:

```bash
kubectl kuberc set --section credentialplugin --policy DenyAll
```

is equivalent to the following `kuberc` entry:

```yaml
credentialPluginPolicy: DenyAll
```

Users can pick one of the three available policies:
- `AllowAll` - no restrictions on which binaries are allowed to run. This is the
  default, for backwards compatibility.
- `DenyAll` - no binaries may run as credential plugins.
- `Allowlist` - only binaries on an explicit list may run as credential plugins.

All the information you need to get going is available in [our official documentation](/docs/reference/kubectl/kuberc/#credential-plugin-policy).

## Debugging

Whenever you're in doubt, feel free to run `kubectl` with increased verbosity.
At `-v=5`, you should get all the debugging information this feature provides,
which will be crucial when reporting issues.

## What's next

I hope that `kubectl` user preferences will open up new possibilities for Kubernetes
and its users. There are many more tweaks and options to customize your `kubectl`
experience, but we couldn't cover all of them in this short post. You can learn
more about them in the official [kuberc documentation](/docs/reference/kubectl/kuberc/).

## Get involved

Kubectl user preferences have graduated as a stable feature, but that doesn't mean
we are done. We'd love to hear what other problems you would like to see solved.
Feel free to join the [SIG CLI slack channel](https://kubernetes.slack.com/archives/C2GL57FJ4),
or open an issue in the [kubectl repository](https://git.k8s.io/kubectl/).
You can also join our [community meetings](https://www.kubernetes.dev/community/community-groups/sigs/cli/#meetings),
held every other Wednesday, and share your stories with us.
