---
layout: blog
title: "Kubernetes v1.38：更优的卷文件属主配置方式"
slug: kubernetes-v1-38-atomic-write-volume-user-fields-beta
draft: true
author: >
  [Gavin Lam](https://github.com/gavinkflam)
translator: >
  [Paco Xu](https://github.com/pacoxu) (DaoCloud)
---
<!--
layout: blog
title: "Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files"
slug: kubernetes-v1-38-atomic-write-volume-user-fields-beta
draft: true
author: >
  [Gavin Lam](https://github.com/gavinkflam)
-->

<!--
With the recent release Kubernetes v1.38, file user ownership (UID) fields for `configMap`, `secret`, `downwardAPI`
and `projected` volumes were promoted to beta.

This feature is enabled by default via the `AtomicWriteVolumeUserFields` feature gate.
-->
随着 Kubernetes v1.38 的发布，`configMap`、`secret`、`downwardAPI`
和 `projected` 卷的文件属主（UID）字段已进阶至 Beta。

该特性通过 `AtomicWriteVolumeUserFields` 特性门控默认启用。

<!--
## The problem
-->
## 问题

<!--
Many popular software requires strict file ownerships, such as MongoDB replica set
[key files][mongodb-key-files] and SSHD [host keys][sshd-host-keys]. The existing implementation
creates files owned by root and therefore not satisfying such ownership requirements.
A known workaround involves running `initContainers` as root to perform `chown`.
-->
许多常用软件对文件属主有严格要求，
例如 MongoDB 副本集[密钥文件][mongodb-key-files]以及 SSHD [主机密钥][sshd-host-keys]。
现有实现会以 root 作为文件属主创建文件，因此无法满足这些属主要求。
已知的一种变通做法是以 root 身份运行 `initContainers` 来执行 `chown`。

<!--
However, this workaround is not feasible in clusters that enforce Pods to meet the [_restricted_][pss-restricted] Pod Security Standard.
Requiring that Pods meet the restricted standard means that all of their containers, even init containers and sidecars,
must run as non-root and drop all capabilities, therefore rendering the workaround impossible.

Even in less hardened clusters, this init containers workaround still adds unnecessary friction and maintenance overhead.
-->
然而，在强制 Pod 符合 [_restricted_][pss-restricted] Pod 安全性标准的集群中，这种变通做法并不可行。
要求 Pod 符合 restricted 标准意味着其所有容器（甚至包括 init 容器和边车容器）
都必须以非 root 身份运行，并丢弃全部权能，因此该变通做法无法使用。

即便在防护加固程度较低的集群中，这种 init 容器变通做法仍会带来不必要的麻烦和维护开销。

[mongodb-key-files]: https://www.mongodb.com/docs/manual/tutorial/enforce-keyfile-access-control-in-existing-replica-set/#enforce-keyfile-access-control-on-existing-replica-set
[sshd-host-keys]: https://man.openbsd.org/sshd_config#HostKey
[pss-restricted]: /zh-cn/docs/concepts/security/pod-security-standards/#restricted

<!--
## How it works
-->
## 工作原理

<!--
When `defaultUser` is specified at the volume level, it sets the owner UID for all its data files at creation time.
At the item level, the `user` field controls owner UID of an individual file and takes precedence over `defaultUser`.

The following example demonstrates how the file owner UIDs are determined by the new user fields.
-->
在卷级别指定 `defaultUser` 时，会在文件创建时为该卷的所有数据文件设置属主 UID。
在条目（item）级别，`user` 字段控制单个文件的属主 UID，并且优先于 `defaultUser`。

下面的示例展示了新的用户字段如何决定文件属主 UID。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-user-fields-example
spec:
  containers:
  - name: test
    image: busybox:1.28
    command: ['sh', '-c', 'echo "The app is running!" && tail -f /dev/null']
    volumeMounts:
    - name: vol-a
      mountPath: /mnt/volA
    - name: vol-b
      mountPath: /mnt/volB
    - name: vol-c
      mountPath: /mnt/volC
  volumes:
  - name: vol-a
    configMap:
      defaultUser: 1000
      name: cm1
      items:
      - key: foo # 属主为 defaultUser
        path: foo
      - key: bar # 属主为 user
        path: bar
        user: 1001
  - name: vol-b
    secret: # 属主为 defaultUser
      defaultUser: 1000
      secretName: secret1
  - name: vol-c
    projected:
      sources:
      - secret:
          name: secret2
          items:
          - key: moo # 属主为 root
            path: moo
          - key: baa # 属主为 user
            path: baa
            user: 1000
```

<!--
## How can I learn more?
-->
## 如何了解更多？

<!--
Please refer to the [User ownership (UID)](/docs/concepts/storage/volumes/#user-ownership-uid)
section of the Volumes documentation.

You can also read the enhancement proposal, [KEP-5936](https://www.kubernetes.dev/resources/keps/5936/).
-->
请参阅卷文档中的[属主（UID）](/zh-cn/docs/concepts/storage/volumes/#user-ownership-uid)小节。

你也可以阅读增强提案 [KEP-5936](https://www.kubernetes.dev/resources/keps/5936/)。
