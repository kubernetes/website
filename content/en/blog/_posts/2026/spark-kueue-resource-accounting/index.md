---

layout: blog

title: "How Much CPU Does My Spark Job Really Need? Understanding Kueue Resource Accounting"

draft: true

slug: spark-kueue-resource-accounting

author: >
  [Rishabh Raj](https://github.com/rishabhraj1572)

---

## How Much CPU Does My Spark Job Really Need? Understanding Kueue Resource Accounting

If you have a Spark application running in Kubernetes with one driver requesting 1 CPU and two executors each requesting 1 CPU, what is the cluster wide CPU request of the application? If your answer is 3, the job will fail to execute with 4 CPU resource request in some clusters.

To calculate resource requirements of Spark jobs on Kubernetes, resource requests of driver, executor and init pods should be added up. On multi-tenant Kubernetes clusters Kueue evaluates the resource request first to make admission decision. Kueue also allows the users of the cluster to verify if the users of Spark job are actually requesting more resources than required or the job is waiting in the queue as there are other jobs running on the cluster.

## Running Spark workloads with Kueue

Usually, on a Kubernetes cluster, a Spark application is composed of one driver Pod to submit the job and executor Pods to execute tasks in parallel. The Kubeflow Spark Operator utilizes a custom resource, SparkApplication, to submit and manage a Spark job. When a SparkApplication is submitted, the Operator uses a mutating webhook to add executor Pods in the cluster.

In Spark Operator v2.4.0+, as a part of their alpha release of Kueue, the SparkApplication is represented as a Workload consisting of a driver PodSet (size 1) and an executor PodSet (size of executors). These Pods are scheduled into a LocalQueue associated with the ClusterQueue.

Until the executor and driver Pods are created, the SparkApplication will remain suspended (spec.suspend: true) in Kueue. Once Kueue verifies that adequate resources exist in the ClusterQueue for driver and executor PodSets, Kueue admits the Workload by changing the status to Admitted=True, releases suspension of the SparkApplication and uses the Kubernetes API to create executor and driver pods to run the spark job. Kueue handles Workload admission and kube-scheduler is responsible for allocating admitted pods to a node in the cluster.

![Kueue performs workload-level quota evaluation and admission before the Kubeflow Spark Operator creates Spark Pods and kube-scheduler places them onto nodes.](./spark-kueue-architecture.png)

*Figure 1: Kueue performs workload-level quota evaluation and admission before the Kubeflow Spark Operator creates Spark Pods and `kube-scheduler` places them onto nodes.*

## Understanding effective Pod resource requests

Like the Kubernetes scheduler, Kueue determines available capacity of cluster nodes by calculating resource requests. Pods with init containers increase the complexity of the calculation above and beyond addition.

Say there’s a driver Pod with a main container requesting 1 CPU, and an init container that requests 3 CPUs to fetch JAR files and then terminates. Will Kubernetes request 4 CPUs? No, Kubernetes requests 3 CPUs. Because init containers run sequentially, resources allocated to them do not run in parallel with main containers. Therefore, standard, non-terminating init containers are not accounted for in Pod resource requests.

| Effective Pod CPU request = max(sum of regular container CPU requests, maximum individual init-container CPU request) |
| :---- |

This pod will be scheduled only if kube-scheduler can find a node with 3 free CPUs. While the pod is active, the node will hold 3 CPU reservations even though the init container terminates after a few seconds. This applies to memory and other types of resources as well. This is especially true if you are using an init container to pull and untar a large file into memory.

What if the pod uses a Native Sidecar Container (with restartPolicy: Always) for logging and metric purposes? Since native sidecar containers run alongside main containers, in this case Spark container, resource requests of the sidecar container along with the other init containers will be summed up by Kubernetes and additional Pod Overhead defined in RuntimeClass will also be included in the total resource request. In all these cases Kueue uses resource requests to calculate resource usage of a workload during quota assessment.

## How much CPU does a Spark application really need?

With this in mind let’s analyze our driver Pod which has a main Spark container with 1 CPU request and 1 init container with 3 CPU request, and two executor Pods with main Spark containers with 1 CPU request and init containers with 2 CPU requests each.

Here is how the illustrative quota reservation adds up:

| Component | Pod count | Regular CPU per Pod | Init CPU per Pod | Effective CPU reservation |
| :---- | :---- | :---- | :---- | :---- |
| Driver | 1 | 1 | 3 | 3 |
| Executors | 2 | 1 | 2 | 4 |
| **Total** | **3** | — | — | **7** |

Spark containers in each of the three Pods request 3 CPUs total. However, the driver Pod will request max(1,3) i.e. 3 CPUs, while the executor Pods will request max(1,2) i.e. 2 CPUs. So, in total, Kueue will require 7 CPUs of ClusterQueue quota before admitting the Workload. This explains why the Workload with 4 CPUs available will not be executed.

![Illustrative CPU accounting for a three-Pod SparkApplication. Higher init-container requests raise the workload's effective quota reservation from 3 CPUs to 7 CPUs.](./spark-cpu-resource-accounting.png)

*Figure 2: Illustrative CPU accounting for a three-Pod SparkApplication. Higher init-container requests raise the workload's effective quota reservation from 3 CPUs to 7 CPUs.*

In a cluster with 20 or 50 executors, discrepancies between an executor container and its init container would raise the total reservation of ClusterQueue more significantly, potentially by many tens of CPUs.

## Accounting for Spark Pod templates

Spark users can use inline Pod templates (spec.driver.template and spec.executor.template) and role level fields (spec.driver.initContainers and spec.executor.initContainers) to modify both the driver and executor Pods. Starting with Spark 3.0.0 spark-submit loads the inline template first. Once loaded, the Spark Operator webhook can inject init containers in to each of the Pod roles. If there are duplicate init containers (with the same name and image), the following occurs:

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
      - name: fetch-jars      # Same name and image: deduplicated
        image: busybox:1.36
```

In the case where the template contains an init container with the name ‘fetch-jars’ and the executor has an init container with the same name and image, then the init container of the template is used and the other one is ignored. If the executor’s init container has a different name or image, both run and Kubernetes requests resources equal to the larger of the two requests, to run on the pod.

Kueue reviews the initContainers per role when the manifest is submitted. Consider a 3-pod Spark job for this analysis with a driver pod requesting 3 CPUs and two executor pods requesting 2 CPUs each with inline templates containing initContainers. Kueue only detects normal containers on driver and executor pods and sums the requests for 3 CPUs on each of them. Kueue will admit the job to the queue, because 4 of 7 CPUs have already been allocated. In contrast, kube-scheduler will not be able to schedule the pods because there are no nodes in the cluster with at least 7 CPUs available.

This was fixed in #19838. Kueue reads Spark pod template files like Spark Operator does, in Spark 3.0.0 and above.

Also it evaluates inline templates for init containers, and has template files for executor roles. Kueue will request 7 CPUs based on the configuration in the manifest.

There is still more work to do to fully integrate these two projects. Kueue ignores files specified by `spark.kubernetes.driver.podTemplateFile` and `spark.kubernetes.executor.podTemplateFile`. Kueue also currently ignores volume resources or sidecar containers in inline templates if present (see issue #19863). We want Kueue to consider executor podsets too for multiple executor Spark jobs to have a full picture of total resource usage.

## Identifying waiting Spark jobs

Look into both Kueue and Kubernetes scheduler for reasons of pending jobs.

| What you see | Where the job is waiting | What to check first |
| :---- | :---- | :---- |
| SparkApplication is suspended (spec.suspend: true) and Workload Admitted is False (eg QuotaReserved is False or an AdmissionCheck is still pending) | Kueue LocalQueue / ClusterQueue (or AdmissionCheck) | Check Workload conditions (QuotaReserved, Admitted, and admissionChecks) and PodSet CPU/memory requests. An init container could be pushing the effective request beyond the free queue quota. |
| Workload is admitted (Admitted: True) but driver or executor Pods remain Pending | kube-scheduler | Check Kueue's reserved PodSet requests and actual Pod specs; check for unmodeled entries in an external podTemplateFile, sidecars or cluster node fragmentation. |
| Driver Pod starts but only some executor Pods start | kube-scheduler or elastic quota scaling | Check the per-executor effective requests (including init containers) and ensure the ClusterQueue quota matches the node capacity available. |

This is quick to do and will save time in the long run. If the job is paused, Kueue is waiting for other tasks to finish on the cluster queue allocated to your job. If Kueue has started the job, but pods are still in Pending status, Kueue may have built the Spark job incorrectly.

## The importance of accurate resource accounting

In multi tenant Kubernetes with quotas, pods will be accepted to the cluster, if they are below the limit assigned to the ClusterQueue. This makes it very easy to debug Pods that are in Pending state and it lets other teams use the same ClusterQueue.

In the future, when running "How much CPU does my Spark job actually need?", please pay attention to driver and executor pods as well as pods containing other types of containers such as native sidecars, inline and role level init containers as well as pod overhead. Pod templates can be very different. Evaluate pod templates to avoid variation of the Spark job in Kueue. This way, jobs will be more comparable between Kueue and the Kube scheduler.
