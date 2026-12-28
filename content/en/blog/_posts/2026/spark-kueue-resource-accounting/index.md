---
layout: blog
title: "How Much CPU Does My Spark Job Really Need? Understanding Kueue Resource Accounting"
draft: true
slug: spark-kueue-resource-accounting
author: >
  [Rishabh Raj](https://github.com/rishabhraj1572)
---

While working on Kueue's integration with the Kubeflow Spark Operator, I came across a bug that allowed Kueue to admit a Spark application requesting 7 CPUs when the queue had only 4 CPUs of quota available.

The application had one driver and two executors. Each Spark container requested 1 CPU. The driver Pod also had an init container that requested 3 CPUs to fetch the JARs, and each executor Pod had an init container that requested 2 CPUs. I had specified these init containers in the inline Pod templates of the `SparkApplication`. Kueue missed those entries and counted only the 3 CPUs requested by the Spark containers.

## Calculating the CPU request for a Spark application

Take the driver Pod first. By the time the Spark container starts, the init container has already finished fetching the JARs. Since the two containers run one after the other, the effective CPU request for the driver Pod is 3 CPUs.

Even if you add another ordinary init container to unpack the JARs, it has to wait for the first one to finish. Say this second init container requests 2 CPUs. The driver Pod still needs 3 CPUs.

For a Pod with ordinary, non-restartable init containers, you can work out the effective CPU request as follows. For now, let's leave out native sidecars, Pod overhead, and Pod-level resources.

```text
Effective Pod CPU request = max(sum of CPU requests of all regular containers,
                                largest CPU request of any one init container)
```

For our Spark application, this calculation runs once for the driver and once for **each** executor.

| Pod | Spark container | Init container | Effective CPU request per Pod | Number of Pods | Total CPU request |
| --- | ---: | ---: | ---: | ---: | ---: |
| Driver | 1 CPU | 3 CPUs | 3 CPUs | 1 | 3 CPUs |
| Executor | 1 CPU | 2 CPUs | 2 CPUs | 2 | 4 CPUs |
| **Total** | | | | **3** | **7 CPUs** |

The two executors alone account for all 4 CPUs available in the queue. We still need another 3 CPUs for the driver. Assuming the queue cannot borrow any more quota, the application has to wait.

Even if fetching the JARs takes only a few seconds, kube-scheduler still counts 3 CPUs for the driver Pod when placing other Pods on that node. The driver may be using less than 1 CPU by then. Finishing the init container does not reduce the Pod's [resource request](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/). Kubernetes works out the request separately for each resource, so the container with the highest CPU request need not be the one with the highest memory or ephemeral storage request.

Now suppose you also have a [native sidecar](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) to ship the driver's logs. This is an init container with `restartPolicy: Always`. Unlike the container fetching the JARs, it keeps running along with the driver. A sidecar requesting `100m` of CPU raises the Pod's effective request to `3100m` if it starts before the JAR download, but the request stays at `3000m` if it starts after the download finishes. A `RuntimeClass` can add [Pod overhead](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-overhead/) to the resulting request as well.

## How Kueue missed init containers in inline Pod templates

When Kueue has to account for those 7 CPUs, there is no driver Pod to look at. In fact, the driver itself requests the executor Pods once it starts.

This example uses the Kubeflow Spark Operator with [Kueue's SparkApplication integration](https://kueue.sigs.k8s.io/docs/tasks/run/kubeflow/sparkapplications/). This is an alpha feature, disabled by default, and requires Spark Operator v2.4.0 or later.

When you submit a `SparkApplication` in cluster mode through a Kueue `LocalQueue`, Kueue creates a `Workload`. For our example, it has two PodSets. One describes the driver Pod and the other describes an executor Pod with a count of two. The `LocalQueue` in your namespace points to a cluster-wide `ClusterQueue` that provides the quota.

Kueue keeps the application suspended (`spec.suspend: true`) while it waits for quota for both PodSets and for any configured admission checks to be ready. Once Kueue admits the Workload and unsuspends the application, the Kubeflow Spark Operator runs `spark-submit` to start the driver. As the Pods are created, kube-scheduler finds a node for each of them.

In a `SparkApplication`, you can specify init containers directly under `spec.driver.initContainers` or inside the driver's inline Pod template under `spec.driver.template.spec.initContainers`. The same holds for the executor.

Have a look at this part of the driver spec. I have deliberately put `fetch-jars` in both places.

```yaml
spec:
  sparkVersion: "3.5.0"
  driver:
    coreRequest: "1"
    template:
      spec:
        initContainers:
          - name: fetch-jars
            image: busybox:1.36
            resources:
              requests:
                cpu: "3"
    initContainers:
      - name: fetch-jars
        image: busybox:1.36
```

Only the entry in the inline Pod template has a CPU request.

For Spark 3.0.0 and later, Spark starts with the Pod template. When the Spark Operator's mutating webhook adds the driver-level init containers, it finds that `fetch-jars` with the same image is already present. It skips the duplicate. So the driver Pod gets the entry requesting 3 CPUs. If you add a separate init container called `configure` at the driver level, it runs after `fetch-jars`.

Earlier, Kueue looked only at `spec.driver.initContainers`. In the snippet above, it could see an init container named `fetch-jars`, but the entry it was looking at had no CPU request. It missed the 3 CPUs mentioned in the template. The same problem existed for `spec.executor.template.spec.initContainers`.

With the init container requests in the inline templates, Kueue counted just 1 CPU for the driver and 1 CPU each for the two executors. Moving those requests into the role-level fields could change Kueue's calculation even though the Pods that Spark created had the same requests.

In [Kueue PR #19838](https://github.com/kubernetes-sigs/kueue/pull/19838), I changed how Kueue builds both PodSets. It now takes the init containers from the inline template first and then adds the role-level entries, skipping duplicates by name and image.

In the [integration test](https://github.com/kubernetes-sigs/kueue/pull/19838/files), I checked the CPU reservation for each PodSet separately. The driver gets `3000m` and the executor PodSet gets `4000m`. That second value is for **both** executors together. If you try the same example with 50 executors, missing just 1 CPU per executor would leave 50 CPUs unaccounted for on the executor side alone.

If you are upgrading to a release with this fix, an application that used to start with 4 CPUs of quota may now wait when you submit it again. An application already running can keep its earlier reservation.

## Troubleshooting a Spark application that is still waiting

I would first check whether Kueue has admitted the Workload. Run these commands in the namespace where you submitted the application.

```shell
kubectl get workloads.kueue.x-k8s.io
kubectl describe workloads.kueue.x-k8s.io <workload-name>
```

If the application is suspended, look for `QuotaReserved` and `Admitted` under `status.conditions`. If `QuotaReserved` is false, read the condition message and check the requests in `spec.podSets` against the available ClusterQueue quota. If quota is already reserved but the Workload is waiting for an admission check, look at `status.admissionChecks`. Increasing the CPU quota won't help with a pending admission check.

If `Admitted` is true and the driver is running but only one executor has started, check whether Spark has requested the second executor Pod. If the Pod exists and is `Pending`, have a look at its events.

```shell
kubectl get pods
kubectl describe pod <executor-pod-name>
```

Say you see a `FailedScheduling` event reporting insufficient CPU. Even if two nodes have 1 CPU each available for new requests, neither can take our 2-CPU executor Pod. Kueue could have reserved all 7 CPUs correctly and you would still see this Pod waiting.

You can also compare the init containers in the actual Pod with those in the corresponding Workload PodSet. Keep in mind that this fix only covers inline templates; Kueue still cannot read an external file you pass through `spark.kubernetes.driver.podTemplateFile` or `spark.kubernetes.executor.podTemplateFile`. [Issue #19863](https://github.com/kubernetes-sigs/kueue/issues/19863) covers other differences involving additional containers, resource claims and volumes in inline templates.

For the example we started with, you can check the fix without waiting for a single Spark Pod to start. Leave the queue at 4 CPUs and submit the application again. Look at `spec.podSets` in the Workload. You should see the init container requesting 3 CPUs for the driver and the one requesting 2 CPUs for each of the two executors. That accounts for all 7 CPUs.
