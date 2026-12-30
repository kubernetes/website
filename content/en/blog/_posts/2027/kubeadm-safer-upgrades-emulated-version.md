---
layout: blog
title: "kubeadm: Safer Control Plane Upgrades with Emulated Versions"
draft: true # will be changed to date: YYYY-MM-DD before publication
slug: kubeadm-safer-upgrades-emulated-version
author: >
  Paco Xu (DaoCloud)
---

You have been able to downgrade a Kubernetes control plane to the previous minor release
for some time, but the further you get past the upgrade, the harder that becomes. Once the
new kube-apiserver starts, it serves the new APIs and enables the new features, and clients
begin to use them. If you hit a problem a few hours later, the cluster may already depend on
behavior or hold data that the previous minor release does not understand, so rolling back
takes care and carries risk.

[KEP-4330: Compatibility Versions](https://www.kubernetes.dev/resources/keps/4330/)
makes this safer. With `--emulated-version`, control plane components can behave like an earlier
release, which splits a minor upgrade into two steps: upgrade the binaries, then turn on
the new behavior.

This article shows how to do that with [kubeadm](/docs/reference/setup-tools/kubeadm/).
The example upgrades a cluster from v1.37 to v1.38.

## What is an emulated version?

kube-apiserver, kube-controller-manager, and kube-scheduler have accepted
[`--emulated-version`](/docs/concepts/cluster-administration/compatibility-version/)
since Kubernetes v1.32. The value can't be newer than the binary, and each binary prints
the supported range in its `--help` output; kube-scheduler v1.37, for example,
accepts `1.34` to `1.37`.

A component that runs with an _emulated version_:

- does not offer capabilities introduced after that version;
- still offers capabilities removed after that version;
- uses that version's feature gate defaults.

Each component also has a minimum compatibility version (`--min-compatibility-version`,
since v1.35), which determines, among other things, the storage versions written to etcd.
It defaults to one minor version below the emulated version. This article relies on
that default.

So a v1.38 kube-apiserver that emulates v1.37 serves no v1.38-only APIs, enables no
v1.38-only features, and writes data that v1.37 can read. While the emulated version
stays at 1.37, you can still move the binaries back to v1.37.

| Stage | Control plane binaries | Emulated version | kube-proxy and kubelets | Roll back the binaries? |
| ----- | ---------------------- | ---------------- | ----------------------- | ----------------------- |
| Before the upgrade | v1.37 | 1.37 | v1.37 | Not applicable |
| Validation window (after step 2) | v1.38 | 1.37 | v1.37 | Possible |
| Finalized (after step 4) | v1.38 | 1.38 | Upgraded to v1.38 in step 5 | **Not recommended** |

## How kubeadm fits in

The discussion in [kubeadm#3263](https://github.com/kubernetes/kubeadm/issues/3263)
concluded that kubeadm should not wrap settings that `extraArgs` or component configuration
already cover. For compatibility versions, they cover the whole flow. `extraArgs` in the
[v1beta4 `ClusterConfiguration`](/docs/reference/config-api/kubeadm-config.v1beta4/)
passes `--emulated-version` (and `--min-compatibility-version`, if you need it) to the
three components, and `kubeadm upgrade` renders the static Pod manifests from that
configuration, so the argument carries over to the new binaries. The steps below add only
two things to a regular upgrade: `--skip-phases` holds CoreDNS and kube-proxy at their
current version during the validation window, and the documented reconfiguration procedure
raises the emulated version at the end.

kubeadm does not track the emulated version for you. The kubelet and kube-proxy don't
support `--emulated-version`, and KEP-4330 restates the
[version skew policy](/releases/version-skew-policy/) in terms of the API server's emulated
version: neither may be newer than the version kube-apiserver emulates.
Keep both at v1.37 until you finalize the upgrade.

## Before you begin

- You need a kubeadm cluster running v1.37.
- Read the v1.38 release notes and the
  [kubeadm upgrade guide](/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/).
  The guide still applies; this article only reorders some steps. If you use `--patches`,
  pass the same directory to every kubeadm command below.
- Back up etcd and `/etc/kubernetes` on every control plane node.
- Rehearse the procedure, including the rollback, on a test cluster.

## Step 1: Pin the emulated version in the ClusterConfiguration

Edit the kubeadm ClusterConfiguration stored in the cluster:

```shell
kubectl edit configmap kubeadm-config -n kube-system
```

Under `data.ClusterConfiguration`, add an `emulated-version` entry for each of the three
components. Append it to the `extraArgs` list that is already there; don't replace the
list, or the existing arguments are lost:

```yaml
apiServer:
  extraArgs:
  # ...keep the existing entries...
  - name: emulated-version
    value: "1.37"
controllerManager:
  extraArgs:
  # ...keep the existing entries...
  - name: emulated-version
    value: "1.37"
scheduler:
  extraArgs:
  # ...keep the existing entries...
  - name: emulated-version
    value: "1.37"
```

Quote the value so that YAML reads `1.37` as a string, and check the indentation:
the configuration is a YAML string inside the ConfigMap and is not validated on save.

This doesn't trigger any immediate change, because kubeadm only acts on your cluster
when you (or some automation) run the tool. kubeadm picks up the argument when it next
writes the static Pod manifests, in step 2.

## Step 2: Upgrade the control plane binaries

Follow the [kubeadm upgrade guide](/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
for the control plane nodes, with two differences: skip the `addon` phase and don't upgrade
the kubelet.

On the first control plane node, after upgrading the kubeadm package to v1.38:

```shell
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.38.x --skip-phases=addon
```

On each of the other control plane nodes, one at a time:

```shell
sudo kubeadm upgrade node --skip-phases=addon
```

With an UpgradeConfiguration file, use `apply.skipPhases` and `node.skipPhases` instead.

kubeadm writes static Pod manifests with the v1.38 images, and every component starts with
`--emulated-version=1.37`. Skipping the `addon` phase leaves CoreDNS and kube-proxy alone
until step 5.

Check the result. The API server reports its binary, emulated, and minimum compatibility
versions:

```shell
kubectl get --raw /version
```

The output is similar to this:

```
{
  "major": "1",
  "minor": "38",
  "emulationMajor": "1",
  "emulationMinor": "37",
  "minCompatibilityMajor": "1",
  "minCompatibilityMinor": "36",
  "gitVersion": "v1.38.x",
  ...
}
```

You can also check the argument on each control plane node:

```shell
sudo grep -- '--emulated-version' /etc/kubernetes/manifests/*.yaml
```

## Step 3: Validate the new binaries

The control plane now runs v1.38 binaries but behaves like v1.37. Use this window to look
for problems that test environments tend to miss: performance regressions, behavior changes
that aren't behind a feature gate, and issues with webhooks, operators, or other clients.
Run your smoke tests and watch your control plane metrics and SLOs.

You decide how long the window lasts, but it is a temporary state. Plan to either finalize
or roll back.

## If something goes wrong

While the emulated version is still 1.37, you can return to the v1.37 binaries.
The kubeadm tool has no `downgrade` or `rollback` subcommand, but its version checks allow moving the control plane
down by one minor version, so use the v1.37 kubeadm:

1. On each control plane node, reinstall the kubeadm v1.37 package.
1. On the first control plane node, run a downgrade to v1.37: `sudo kubeadm upgrade apply v1.37.x`.
1. On each of the other control plane nodes, one at a time, run `sudo kubeadm upgrade node`.

kubeadm writes manifests with the v1.37 images again. You can leave `emulated-version` in
the ClusterConfiguration; it matches the binary version and will pin the emulated version
on your next attempt. CoreDNS, kube-proxy, and the kubelets were never upgraded, so there
is nothing else to revert.

The regular upgrade guide does not cover downgrades.

## Step 4: Finalize the upgrade

Edit the `kubeadm-config` ConfigMap again and either remove the three `emulated-version`
entries or set them to `"1.38"`. For kubeadm 1.38, both give the same result: removing them falls back
to the default, which is the binary version, while `"1.38"` leaves the version pinned for
your next upgrade to v1.39.

Then apply the change to the static Pod manifests, following
[Reconfiguring a kubeadm cluster](/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure/).
Save the updated ClusterConfiguration to a file and copy it to every control plane node:

```shell
kubectl get configmap kubeadm-config -n kube-system \
  -o jsonpath='{.data.ClusterConfiguration}' > clusterconfig.yaml
# Now copy "clusterconfig.yaml" to other control plane nodes
# (for example, using `scp`)
```

Update kube-apiserver first, one control plane node at a time, and wait for each API server
to become healthy before moving on:

```shell
sudo kubeadm init phase control-plane apiserver --config clusterconfig.yaml
```

Then update kube-controller-manager and kube-scheduler on every control plane node:

```shell
sudo kubeadm init phase control-plane controller-manager --config clusterconfig.yaml
sudo kubeadm init phase control-plane scheduler --config clusterconfig.yaml
```

In this order, kube-controller-manager and kube-scheduler never emulate a newer version
than the API servers they talk to.

The kube-apiserver manifest contains node-specific settings such as the advertise address.
If a node does not use the address kubeadm detects by default, add an InitConfiguration
with that node's `localAPIEndpoint` to the file before running the command there.
Back up `/etc/kubernetes/manifests` first and compare the new manifests with the old ones.

Afterwards, `kubectl get --raw /version` reports `"emulationMinor": "38"`.

### Rolling back the emulated version

If a problem shows up only after this step, you can lower the emulated version again and
keep the v1.38 binaries, as described in
[Story 2](https://www.kubernetes.dev/resources/keps/4330/#story-2) of KEP-4330.
Do this before step 5: once the kubelets and kube-proxy run v1.38, they are newer than the
emulated version, which the version skew policy does not allow.

1. Remove any feature gates that are new in v1.38 from the ClusterConfiguration.
   With the emulated version at 1.37, the components reject them.
1. Set the three `emulated-version` entries in the `kubeadm-config` ConfigMap back to
   `"1.37"` and export `clusterconfig.yaml` again.
1. Apply the change in the reverse order of the finalization: update
   kube-controller-manager and kube-scheduler on every control plane node first, then
   kube-apiserver, one node at a time. That way, kube-controller-manager and kube-scheduler
   again never emulate a newer version than the API servers.
1. Check that `kubectl get --raw /version` reports `"emulationMinor": "37"`.

When the problem is fixed, repeat step 4.

## Step 5: Upgrade the add-ons and the nodes

Upgrade CoreDNS and kube-proxy from any control plane node:

```shell
sudo kubeadm upgrade node phase addon all
```

Then upgrade the kubelet on all nodes as described in the
[kubeadm upgrade guide](/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/):
[drain the node](/docs/tasks/administer-cluster/safely-drain-node/), upgrade the kubelet and kubectl packages,
restart the kubelet, and uncordon the node.
On worker nodes, run `sudo kubeadm upgrade node` first, as usual.

## Things to keep in mind

- **Emulation does _not_ cover Alpha features or Alpha APIs.**
  Don't expect them to behave like the emulated version. This restriction doesn't cover
  emulated versions being Alpha, though - emulating an older version is something you
  can try out!
- **Feature gates follow the emulated version.** A gate that doesn't exist in the emulated
  version is rejected, so add gates that are new in v1.38 only after you finalize.
- **Beta APIs that are off by default need extra care.** If you enable one, read about
  kube-apiserver's
  [`--emulation-forward-compatible`](/docs/reference/command-line-tools-reference/kube-apiserver/#options)
  argument first.
- **The kubeadm tool only upgrades one minor version at a time.** Kubernetes itself allows skip-version
  upgrades of the binaries, but kubeadm doesn't support them.
- **KEP-4330 is Alpha** (at the time of writing). Check the KEP and the `--help` output of
  your binaries before using this workflow in production.

## What's next?

Whether kubeadm should do more, such as an upgrade option that pins the emulated version
for you, depends on user feedback. If you try this workflow, please report how it went in
[kubeadm#3263](https://github.com/kubernetes/kubeadm/issues/3263).

## Acknowledgments

Thanks to the kubeadm maintainers and KEP-4330 contributors:

- Alexander Zielenski ([alexzielenski](https://github.com/alexzielenski))
- Baofa Fan ([carlory](https://github.com/carlory))
- Davanum Srinivas ([dims](https://github.com/dims))
- David Eads ([deads2k](https://github.com/deads2k))
- Han Kang ([logicalhan](https://github.com/logicalhan))
- HirazawaUi ([HirazawaUi](https://github.com/HirazawaUi))
- Joe Betz ([jpbetz](https://github.com/jpbetz))
- John Belamaric ([johnbelamaric](https://github.com/johnbelamaric))
- Jordan Liggitt ([liggitt](https://github.com/liggitt))
- Lubomir I. Ivanov ([neolit123](https://github.com/neolit123))
- Sata Qiu ([SataQiu](https://github.com/SataQiu))
- Siyuan Zhang ([siyuanfoundation](https://github.com/siyuanfoundation))
- Tim Hockin ([thockin](https://github.com/thockin))
- Wojciech Tyczyński ([wojtek-t](https://github.com/wojtek-t))
- Yongrui Lin ([yongruilin](https://github.com/yongruilin))

## How do I get involved?

kubeadm is developed by
[SIG Cluster Lifecycle](https://www.kubernetes.dev/community/community-groups/sigs/cluster-lifecycle/).
Join the discussion:

- Slack: [#kubeadm](https://kubernetes.slack.com/messages/kubeadm) or [#sig-cluster-lifecycle](https://kubernetes.slack.com/messages/sig-cluster-lifecycle)
- [Mailing list](https://groups.google.com/g/kubernetes-sig-cluster-lifecycle)
