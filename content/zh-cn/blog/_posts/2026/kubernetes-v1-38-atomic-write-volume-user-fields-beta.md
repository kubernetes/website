---
layout: blog
title: "Kubernetes v1.38：为卷文件配置属主的一种更好方式"
slug: kubernetes-v1-38-atomic-write-volume-user-fields-beta
date: 2026-12-18T10:30:00-08:00
author: >
  [Gavin Lam](https://github.com/gavinkflam)
translator: >
  [Fan Baofa](https://github.com/carlory) (DaoCloud)
---

<!--
layout: blog
title: "Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files"
slug: kubernetes-v1-38-atomic-write-volume-user-fields-beta
date: 2026-12-18T10:30:00-08:00
author: >
  [Gavin Lam](https://github.com/gavinkflam)
-->

<!--
With the recent release Kubernetes v1.38, file user ownership (UID) fields for `configMap`, `secret`, `downwardAPI`
and `projected` volumes were promoted to beta.
-->
随着 Kubernetes v1.38 的最近发布，`configMap`、`secret`、`downwardAPI` 和 `projected`
卷的文件属主（UID）字段已进入 Beta 阶段。

<!--
This feature is enabled by default via the `AtomicWriteVolumeUserFields` feature gate.
-->
此特性通过 `AtomicWriteVolumeUserFields` 特性门控默认启用。

<!--
## The problem
-->
## 问题 {#the-problem}

<!--
Many popular software requires strict file ownerships, such as MongoDB replica set
[key files][mongodb-key-files] and SSHD [host keys][sshd-host-keys]. The existing implementation
creates files owned by root and therefore not satisfying such ownership requirements.
A known workaround involves running `initContainers` as root to perform `chown`.
-->
许多流行软件对文件属主有严格要求，例如 MongoDB 副本集的[密钥文件][mongodb-key-files]
和 SSHD 的[主机密钥][sshd-host-keys]。现有实现创建的文件属主是 root，因此无法满足这类属主要求。
一种已知的变通方法是以 root 身份运行 `initContainers` 来执行 `chown`。

<!--
However, this workaround is not feasible in clusters that enforce Pods to meet the [_restricted_][pss-restricted] Pod Security Standard.
Requiring that Pods meet the restricted standard means that all of their containers, even init containers and sidecars,
must run as non-root and drop all capabilities, therefore rendering the workaround impossible.
-->
然而，在要求 Pod 满足[**受限级**][pss-restricted] Pod 安全标准的集群中，这种变通方法并不可行。
要求 Pod 满足受限级标准意味着它们的所有容器（包括初始化容器和边车容器）都必须以非 root
身份运行并丢弃所有权能（capabilities），从而使这种变通方法无法实现。

<!--
Even in less hardened clusters, this init containers workaround still adds unnecessary friction and maintenance overhead.
-->
即使在防护要求较低的集群中，这种初始化容器的变通方法仍然会带来不必要的麻烦和维护开销。

[mongodb-key-files]: https://www.mongodb.com/docs/manual/tutorial/enforce-keyfile-access-control-in-existing-replica-set/#enforce-keyfile-access-control-on-existing-replica-set
[sshd-host-keys]: https://man.openbsd.org/sshd_config#HostKey
[pss-restricted]: /zh-cn/docs/concepts/security/pod-security-standards/#restricted

<!--
## How it works
-->
## 工作原理 {#how-it-works}

<!--
When `defaultUser` is specified at the volume level, it sets the owner UID for all its data files at creation time.
At the item level, the `user` field controls owner UID of an individual file and takes precedence over `defaultUser`.
-->
当在卷级别指定 `defaultUser` 时，它会在创建时为卷的所有数据文件设置属主 UID。
在条目（item）级别，`user` 字段控制单个文件的属主 UID，并且优先于 `defaultUser`。

<!--
The following example demonstrates how the file owner UIDs are determined by the new user fields.
-->
下面的示例展示了文件属主 UID 如何由新的 user 字段决定。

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
      - key: foo # Owner=defaultUser
        path: foo
      - key: bar # Owner=user
        path: bar
        user: 1001
  - name: vol-b
    secret: # Owner=defaultUser
      defaultUser: 1000
      secretName: secret1
  - name: vol-c
    projected:
      sources:
      - secret:
          name: secret2
          items:
          - key: moo # Owner=root
            path: moo
          - key: baa # Owner=user
            path: baa
            user: 1000
```

<!--
## How can I learn more?
-->
## 如何了解更多信息？ {#how-can-i-learn-more}

<!--
Please refer to the [User ownership (UID)](/docs/concepts/storage/volumes/#user-ownership-uid)
section of the Volumes documentation.
-->
请参阅卷（Volumes）文档中的[用户属主（UID）](/zh-cn/docs/concepts/storage/volumes/#user-ownership-uid)
章节。

<!--
You can also read the enhancement proposal, [KEP-5936](https://www.kubernetes.dev/resources/keps/5936/).
-->
你也可以阅读相关的增强提案 [KEP-5936](https://www.kubernetes.dev/resources/keps/5936/)。