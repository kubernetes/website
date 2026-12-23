---
layout: blog
title: "不止于 CPU 利用率：用 PSI 诊断 Kubernetes 资源争用"
slug: using-psi-to-diagnose-kubernetes-resource-contention
date: 2026-12-01T10:00:00-08:00
author: >
  [Nitin Ware](https://github.com/nitinware)
translator: >
  [Michael Yao](https://github.com/windsonsea) (DaoCloud)
---
<!--
layout: blog
title: "Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention"
slug: using-psi-to-diagnose-kubernetes-resource-contention
date: 2026-12-01T10:00:00-08:00
author: >
  [Nitin Ware](https://github.com/nitinware)
-->

<!--
I work on latency-sensitive AI inference services, where understanding why
requests slow down matters. CPU utilization is one of the first things I check
when investigating performance issues. But it doesn't tell me whether workloads
are waiting for CPU time.
-->
我从事对延迟敏感的 AI 推理服务开发，弄清请求为什么变慢对我很重要。
调查性能问题时，CPU 利用率是我最先查看的指标之一。
但它无法告诉我工作负载是否在等待 CPU 时间。

<!--
That distinction made me interested in Linux Pressure Stall Information (PSI).
A node can be fully utilized with two tasks running on two CPUs, or with six
tasks competing for those same CPUs. CPU utilization looks similar in both
cases, but the amount of waiting can be very different.
-->
正是这一区别让我对 Linux 的压力阻塞信息（PSI）产生了兴趣。
一个节点在有两个任务分别跑在两个 CPU 上时可以满负荷，
在六个任务争抢这两个 CPU 时同样可以满负荷。
两种情况下 CPU 利用率看起来差不多，但等待的量可能天差地别。

<!--
PSI measures that waiting. Kubernetes exposes PSI through the kubelet, and the
metrics are
[stable from Kubernetes v1.36](/blog/2026/05/12/kubernetes-v1-36-psi-metrics-ga/).
-->
PSI 度量的正是这种等待。Kubernetes 通过 kubelet 暴露 PSI 指标，
这些指标[自 Kubernetes v1.36 起已经稳定](/zh-cn/blog/2026/05/12/kubernetes-v1-36-psi-metrics-ga/)。

<!--
I wanted to see the difference for myself, so I ran the same workload in two
configurations on a Kubernetes node restricted to two CPUs. In both runs,
`kubectl top` showed the node using 2001m of CPU, meaning both CPUs were fully
busy. But CPU pressure was 0.33% in the first run and 99.63% in the second.
-->
我想亲眼看看这种差别，于是在一个被限制为两个 CPU 的 Kubernetes 节点上，
用两种配置运行了同样的工作负载。两次运行中，`kubectl top` 都显示节点使用了 2001m 的 CPU，
也就是两个 CPU 都满负荷。但第一次运行的 CPU 压力是 0.33%，第二次是 99.63%。

<!--
## What CPU pressure means

CPU PSI measures how much of the time at least one task was ready to run but
waiting for CPU. This is reported as `some`. An `avg10` of 25% means that, over
roughly the last 10 seconds, at least one task was waiting about a quarter of
the time.
-->
## CPU 压力的含义 {#what-cpu-pressure-means}

CPU PSI 度量的是：至少有一个任务已就绪、却在等待 CPU 的时间占比。
这个值以 `some` 报告。`avg10` 为 25% 意味着，在最近约 10 秒内，
至少有一个任务在约四分之一的时间里处于等待状态。

<!--
The kernel reports `some` as averages over the last 10, 60, and 300 seconds
(`avg10`, `avg60`, `avg300`). I use `avg10`, because it reacts quickly when the
workload changes. PSI also reports `full`, the share of time when all tasks
were waiting at once; I don't use it here.
-->
内核按最近 10、60、300 秒的滑动平均报告 `some`（`avg10`、`avg60`、`avg300`）。
我用 `avg10`，因为工作负载变化时它的反应很快。
PSI 还会报告 `full`，即所有任务同时等待的时间占比；本文不使用它。

<!--
The kubelet Summary API shows CPU usage and PSI together, for the node and for
each pod and container:
-->
kubelet 的 Summary API 将 CPU 用量和 PSI 放在一起展示，既覆盖节点，也覆盖每个 Pod 和容器：

```shell
kubectl get --raw "/api/v1/nodes/<node-name>/proxy/stats/summary" \
  | jq '{cores: (.node.cpu.usageNanoCores / 1e9), psi: .node.cpu.psi}'
```

<!--
Per-pod values are under `.pods[].cpu.psi`. If you use Prometheus, the
kubelet's `/metrics/cadvisor` endpoint has the same signal per container, as
`container_pressure_cpu_waiting_seconds_total`.
-->
每个 Pod 的值位于 `.pods[].cpu.psi` 下。如果你使用 Prometheus，kubelet 的
`/metrics/cadvisor` 端点按容器提供相同的信号，
名为 `container_pressure_cpu_waiting_seconds_total`。

<!--
## Same utilization, different pressure

For the test, I used a [kind](https://kind.sigs.k8s.io/) cluster on a machine
with four CPUs. I gave the worker node two of them and put the control plane on
the other two, so the control plane didn't compete with the test workload. The
workload is a small pod that runs busy loops. Each loop keeps one CPU fully
busy whenever it gets one. The [appendix](#appendix-reproducing-the-runs) has
the full setup.
-->
## 相同的利用率，不同的压力 {#same-utilization-different-pressure}

测试中，我在一台四核机器上使用了一个 [kind](https://kind.sigs.k8s.io/) 集群。
我把其中两个 CPU 分给工作节点，另外两个放控制平面，这样控制平面就不会与测试工作负载争抢。
工作负载是一个运行忙循环的小 Pod。每个循环一旦拿到 CPU，就会让一个 CPU 满负荷运转。
完整配置见[附录](#appendix-reproducing-the-runs)。

<!--
In each run, I waited 60 seconds for things to settle, then read the node's CPU
pressure 12 times, 10 seconds apart. The numbers below are the average of those
12 readings.

**Run A: one pod, two loops.** Two loops on two CPUs, so each loop has a CPU to
itself.
-->
每次运行，我都先等 60 秒让系统稳定，然后每隔 10 秒读取一次节点的 CPU 压力，共读 12 次。
下面的数字是这 12 次读数的平均值。

**运行 A：一个 Pod，两个循环。** 两个循环跑在两个 CPU 上，因此每个循环独占一个 CPU。

```console
$ kubectl top nodes
NAME                     CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
psi-demo-control-plane   53m          1%       593Mi           7%
psi-demo-worker          2001m        50%      166Mi           2%
```

<!--
The worker is using 2001m, so both of its CPUs are fully busy. CPU pressure was
**0.33%**. The loops almost never had to wait.

**Run B: three pods, six loops.** Six loops now compete for the same two CPUs.
Only two can run at once, so the others have to wait.
-->
工作节点使用了 2001m，说明它的两个 CPU 都满负荷。CPU 压力为 **0.33%**。
这些循环几乎从不需要等待。

**运行 B：三个 Pod，六个循环。** 现在有六个循环争抢同样的两个 CPU。
一次只能运行两个，其余的必须等待。

```console
$ kubectl top nodes
NAME                     CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
psi-demo-control-plane   43m          1%       602Mi           7%
psi-demo-worker          2001m        50%      183Mi           2%
```

<!--
CPU usage is unchanged at 2001m. But CPU pressure was **99.63%**: almost all
the time, some loop was waiting for a CPU.

Both runs show `CPU(%)` as 50% because Kubernetes counts all four of the
machine's CPUs as the node's capacity; it doesn't know about the two-CPU
restriction.
-->
CPU 用量不变，仍是 2001m。但 CPU 压力为 **99.63%**：
几乎所有时间里，都有某个循环在等待 CPU。

两次运行的 `CPU(%)` 都显示 50%，因为 Kubernetes 把这台机器的四个 CPU 全部算作节点容量，
它并不知道有两个 CPU 的限制。

{{< figure src="psi-utilization-vs-pressure.svg" caption="运行 A 和运行 B 在工作节点上使用同样的 2 个核，但 CPU 压力从不足 1% 升到 99.6%。运行 C 只用到节点的四分之一，却仍有 75.2% 的压力。" alt="两张柱状图。左图是 CPU 用量（核）：运行 A 为 2.00，运行 B 为 2.00，运行 C 为 0.51，节点容量为 2 个 CPU。右图是 CPU 压力 some.avg10：运行 A 不足 1%，运行 B 为 99.6%，运行 C 为 75.2%。" >}}

<!--
Looking at CPU usage for the individual pods showed another part of the
problem:
-->
查看各个 Pod 的 CPU 用量，又暴露了问题的另一面：

```console
$ kubectl top pods
NAME                        CPU(cores)   MEMORY(bytes)
spinners-849c6d64c8-g2s9x   616m         0Mi
spinners-849c6d64c8-ggtqh   667m         0Mi
spinners-849c6d64c8-q9bvj   708m         0Mi
```

<!--
In run A, the one pod used 1991m. In run B, each pod uses only 616m to 708m,
even though each still runs two busy loops. The lower numbers don't mean the
pods need less CPU. They're sharing two CPUs. Nothing in `kubectl top` shows the
waiting, but pod-level PSI does: the three pods' CPU pressure was 69%, 99.73%,
and 99.79% in the last reading.
-->
运行 A 中，那个 Pod 用了 1991m。运行 B 中，每个 Pod 只用了 616m 到 708m，
尽管每个 Pod 仍运行两个忙循环。数字变小并不意味着 Pod 需要的 CPU 变少，
它们是在共用两个 CPU。`kubectl top` 里没有任何迹象显示等待，但 Pod 级 PSI 会显示：
最后一次读数中，三个 Pod 的 CPU 压力分别为 69%、99.73% 和 99.79%。

<!--
## Low utilization, high pressure

I also tested what happens when a workload has a CPU limit and the node has
spare capacity. For **run C**, I went back to one pod with two loops and set its
CPU limit to 500m.
-->
## 低利用率，高压力 {#low-utilization-high-pressure}

我还测试了工作负载设有 CPU 限制、而节点仍有空闲容量的情况。
对于**运行 C**，我回到一个 Pod、两个循环的配置，并把它的 CPU 限制设为 500m。

```console
$ kubectl top nodes
NAME                     CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
psi-demo-control-plane   55m          1%       608Mi           7%
psi-demo-worker          517m         12%      168Mi           2%
```

<!--
The worker used about 0.51 of its two CPUs, leaving three quarters idle;
`kubectl top` shows 12% because Kubernetes counts four CPUs of capacity. Even
so, the node's `some.avg10` averaged **75.23%**. The 500m limit capped the pod's
CPU usage even though the worker had spare capacity. The two loops used up
their CPU quota and were throttled. The container's throttling counter shows
it was throttled in 1905 CFS periods since it started:
-->
工作节点用了两个 CPU 中的约 0.51 个，四分之三处于空闲；
`kubectl top` 显示 12%，因为 Kubernetes 按四个 CPU 的容量计算。
即便如此，节点的 `some.avg10` 平均仍有 **75.23%**。
尽管工作节点还有空闲容量，500m 的限制却给这个 Pod 的 CPU 用量封了顶。
两个循环用尽了它们的 CPU 配额并被节流。容器的节流计数器显示，
自启动以来它在 1905 个 CFS 周期中被节流：

```text
container_cpu_cfs_throttled_periods_total{container="spin",...}  1905
```

<!--
The [PSI documentation](/docs/reference/instrumentation/understand-psi-metrics/)
uses a CPU-limited pod as its example. Here, the throttling counter points to
the pod's limit rather than competition with other workloads, so adding node
capacity wouldn't reduce this pressure while the pod's CPU limit stays at 500m.
-->
[PSI 文档](/zh-cn/docs/reference/instrumentation/understand-psi-metrics/)正是以设有
CPU 限制的 Pod 为例。在这里，节流计数器指向的是 Pod 自身的限制，
而不是与其他工作负载的竞争，所以只要 Pod 的 CPU 限制仍是 500m，
增加节点容量也不会降低这种压力。

<!--
## Using PSI during an investigation

The three runs show why I'd look at CPU pressure alongside utilization when
investigating a performance problem:
-->
## 在排查过程中使用 PSI {#using-psi-during-an-investigation}

这三次运行说明了，在调查性能问题时，我为什么要同时查看 CPU 压力和利用率：

<!--
- High utilization, low pressure (run A): the CPUs are busy, but the work fits.
  Utilization alone isn't a problem.
- High utilization, high pressure (run B): there's more runnable work than CPU.
  Look at what else is scheduled on the node, at CPU requests, and at placement.
- Pressure on a pod with spare CPU on the node (run C): the pod is probably
  held back by its own CPU limit. Check the throttling counters.
-->
- 高利用率、低压力（运行 A）：CPU 很忙，但现有工作刚好装得下。单看利用率并不构成问题。
- 高利用率、高压力（运行 B）：可运行的工作多于 CPU。要看看节点上还调度了什么、
  CPU 请求是多少、以及 Pod 被放在了哪里。
- 节点还有空闲 CPU、但 Pod 却有压力（运行 C）：这个 Pod 很可能被自身的 CPU 限制拖住了。
  检查节流计数器。

<!--
I wouldn't pick a universal PSI threshold. A level that's normal for a batch
job could be a problem for a latency-sensitive API, so I'd compare pressure
against the workload's own baseline and check whether it rose with latency or
queue depth.
-->
我不会设定一个通用的 PSI 阈值。对批处理任务来说正常的水平，对延迟敏感的 API 可能就是问题，
所以我倾向于将压力与该工作负载自身的基线相比较，
并检查它是否随延迟或队列深度一起上升。

<!--
For the inference services I work on, latency can increase for different
reasons: more processing within the service, waiting for CPU, or a slow call to
another service.
-->
对于我所从事的推理服务，延迟上升的原因各不相同：
服务内部处理变多、等待 CPU，或者调用其他服务变慢。

<!--
These experiments helped me understand what PSI adds. If I saw latency
increasing without a clear explanation from CPU utilization, I'd check
pod-level CPU pressure to see whether contention or throttling might be
contributing. I'd compare that with application metrics and traces before
drawing a conclusion.
-->
这些实验帮助我理解了 PSI 能补充什么。如果我看到延迟上升，
而 CPU 利用率并不能给出清楚的解释，我会检查 Pod 级 CPU 压力，
看是否是争用或节流在起作用。在得出结论之前，我会把它与应用指标和链路追踪做对比。

<!--
## Appendix: reproducing the runs

I ran this on kind v0.33.0 with Kubernetes v1.36.1, the release in which PSI
metrics became stable.
-->
## 附录：复现这些运行 {#appendix-reproducing-the-runs}

我在 kind v0.33.0 和 Kubernetes v1.36.1 上完成了这些实验，
PSI 指标正是在这个版本中转为稳定。

<!--
**Requirements:** a Linux host with cgroup v2, a kernel with PSI enabled,
Docker, kind, kubectl, and jq, with at least 4 CPUs. Check cgroup v2 and PSI on
the host:
-->
**前提条件：** 一台 Linux 主机，使用 cgroup v2、内核已启用 PSI，
装有 Docker、kind、kubectl 和 jq，至少有 4 个 CPU。在主机上检查 cgroup v2 和 PSI：

<!--
```shell
stat -fc %T /sys/fs/cgroup     # expect: cgroup2fs
cat /proc/pressure/cpu         # expect: some and full lines
```
-->
```shell
stat -fc %T /sys/fs/cgroup     # 预期输出：cgroup2fs
cat /proc/pressure/cpu         # 预期输出：some 和 full 两行
```

<!--
On macOS, I used [Colima](https://github.com/abiosoft/colima), an open source
tool that runs Docker Engine in a Linux VM (installable with Homebrew):
`colima start --profile psi-demo --runtime docker --cpu 4 --memory 8`, then run
the two checks inside the VM with `colima ssh --profile psi-demo -- <command>`.
-->
在 macOS 上，我使用了 [Colima](https://github.com/abiosoft/colima)，
这是一个在 Linux 虚拟机中运行 Docker Engine 的开源工具（可通过 Homebrew 安装）：
`colima start --profile psi-demo --runtime docker --cpu 4 --memory 8`，
然后用 `colima ssh --profile psi-demo -- <command>` 在虚拟机内执行上述两项检查。

<!--
**Create a two-node cluster** with this `kind-config.yaml`:
-->
使用如下 `kind-config.yaml` **创建双节点集群**：

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
```

```shell
kind create cluster --name psi-demo --image kindest/node:v1.36.1 \
  --config kind-config.yaml --wait 180s
```

<!--
**Pin the nodes to separate CPUs.** Each kind node is a Docker container, so
Docker can restrict which CPUs it runs on:
-->
**把节点固定到不同的 CPU 上。** 每个 kind 节点都是一个 Docker 容器，
因此 Docker 可以限制它运行在哪些 CPU 上：

<!--
```shell
docker update --cpuset-cpus="0,1" psi-demo-control-plane
docker update --cpuset-cpus="2,3" psi-demo-worker
docker exec psi-demo-worker nproc     # expect: 2
```
-->
```shell
docker update --cpuset-cpus="0,1" psi-demo-control-plane
docker update --cpuset-cpus="2,3" psi-demo-worker
docker exec psi-demo-worker nproc     # 预期输出：2
```

<!--
Because the kind worker is a container, its node-level PSI comes from that
container's cgroup rather than from the host's `/proc/pressure/cpu`. That's why
node-level CPU `full` can be nonzero here; the system-wide CPU `full` line in
`/proc/pressure/cpu` is always zero.
-->
由于 kind 工作节点是一个容器，它的节点级 PSI 来自该容器的 cgroup，
而不是主机的 `/proc/pressure/cpu`。这也是此处节点级 CPU `full` 可能不为零的原因；
而 `/proc/pressure/cpu` 中系统范围的 CPU `full` 行始终为零。

<!--
**Install metrics-server** for `kubectl top`. The `--kubelet-insecure-tls`
flag is needed because kind's kubelet serving certificates are self-signed;
don't use it outside a local test cluster.
-->
**安装 metrics-server** 以使用 `kubectl top`。由于 kind 的 kubelet 服务证书是自签名的，
需要加上 `--kubelet-insecure-tls` 标志；请勿在本地测试集群之外使用它。

<!--
```shell
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.8.0/components.yaml
# See the previous warning about the --kubelet-insecure-tls flag!
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n kube-system rollout status deployment/metrics-server
```
-->
```shell
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.8.0/components.yaml
# 参见上文关于 --kubelet-insecure-tls 标志的警告！
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n kube-system rollout status deployment/metrics-server
```

<!--
**The workload**, `spinners.yaml`. Each pod starts `WORKERS` busy loops on the
worker node:
-->
**工作负载**，`spinners.yaml`。每个 Pod 都在工作节点上启动 `WORKERS` 个忙循环：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spinners
spec:
  replicas: 1
  selector:
    matchLabels:
      app: spinners
  template:
    metadata:
      labels:
        app: spinners
    spec:
      nodeSelector:
        kubernetes.io/hostname: psi-demo-worker
      containers:
      - name: spin
        image: busybox:1.36
        env:
        - name: WORKERS
          value: "2"
        command: ["sh", "-c", "for i in $(seq $WORKERS); do (while :; do :; done) & done; wait"]
```

<!--
**Run the three cases.** After each change, wait for the rollout to finish,
then about 60 seconds more, before reading `kubectl top` and the Summary API
command from earlier, using `psi-demo-worker` as the node name.
-->
**运行三个用例。** 每次改动后，等 rollout 完成，再等约 60 秒，
然后读取 `kubectl top` 和前面介绍过的 Summary API 命令，节点名使用 `psi-demo-worker`。

<!--
```shell
# Run A: 2 loops on 2 CPUs
kubectl apply -f spinners.yaml
kubectl rollout status deployment/spinners

# Run B: 6 loops on 2 CPUs
kubectl scale deployment spinners --replicas=3
kubectl rollout status deployment/spinners

# Run C: 2 loops with a 500m limit. Scale to zero and wait 5 minutes first,
# so avg10 and avg60 are back near zero after run B.
kubectl scale deployment spinners --replicas=0
sleep 300
kubectl set resources deployment spinners --limits=cpu=500m
kubectl scale deployment spinners --replicas=1
kubectl rollout status deployment/spinners
```
-->
```shell
# 运行 A：2 个循环跑在 2 个 CPU 上
kubectl apply -f spinners.yaml
kubectl rollout status deployment/spinners

# 运行 B：6 个循环跑在 2 个 CPU 上
kubectl scale deployment spinners --replicas=3
kubectl rollout status deployment/spinners

# 运行 C：2 个循环加 500m 限制。先把副本数缩到 0 并等 5 分钟，
# 让 avg10 和 avg60 在运行 B 之后回到接近 0。
kubectl scale deployment spinners --replicas=0
sleep 300
kubectl set resources deployment spinners --limits=cpu=500m
kubectl scale deployment spinners --replicas=1
kubectl rollout status deployment/spinners
```

<!--
To get the averaged pressure for a run:
-->
要得到某次运行的平均压力：

```shell
for i in $(seq 12); do
  kubectl get --raw /api/v1/nodes/psi-demo-worker/proxy/stats/summary \
    | jq '.node.cpu.psi.some.avg10'
  sleep 10
done | jq -s 'add / length'
```

<!--
This prints the mean of 12 `some.avg10` readings taken about 10 seconds apart,
the method used for the results above.

For run C, read the throttling counters with:
-->
这会输出 12 次 `some.avg10` 读数（间隔约 10 秒）的平均值，
也就是上面得出结果所用的方法。

对于运行 C，用以下命令读取节流计数器：

```shell
kubectl get --raw /api/v1/nodes/psi-demo-worker/proxy/metrics/cadvisor \
  | grep -E 'container_cpu_cfs_throttled_(periods|seconds)_total' | grep 'container="spin"'
```

<!--
**Clean up:**
-->
**清理：**

<!--
```shell
kind delete cluster --name psi-demo
colima stop --profile psi-demo     # macOS only
```
-->
```shell
kind delete cluster --name psi-demo
colima stop --profile psi-demo     # 仅 macOS
```
