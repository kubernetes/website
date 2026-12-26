---
# reviewers:
# - sig-cluster-lifecycle
title: kubeadm 클러스터 업그레이드
content_type: task
weight: 30
---

<!-- overview -->

이 페이지는 kubeadm으로 생성된 쿠버네티스 클러스터를 {{< skew currentVersionAddMinor -1 >}}.x 버전에서 {{< skew currentVersion >}}.x 버전으로, 
{{< skew currentVersion >}}.x 버전에서 {{< skew currentVersion >}}.y(여기서 `y > x`) 버전으로 업그레이드하는 방법을 설명한다. 
업그레이드가 지원되지 않는 경우 마이너 버전을 건너뛴다. 
더 자세한 정보는 [버전 차이(skew) 정책](/releases/version-skew-policy/)을 참고한다.

이전 버전의 kubeadm을 사용하여 생성된 클러스터 업그레이드에 대한 정보를 보려면,
이 페이지 대신 다음의 페이지들을 참고한다.

- [kubeadm 클러스터를 {{< skew currentVersionAddMinor -2 >}}에서 {{< skew currentVersionAddMinor -1 >}}로 업그레이드](https://v{{< skew currentVersionAddMinor -1 "-" >}}.docs.kubernetes.io/ko/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [kubeadm 클러스터를 {{< skew currentVersionAddMinor -3 >}}에서 {{< skew currentVersionAddMinor -2 >}}로 업그레이드](https://v{{< skew currentVersionAddMinor -2 "-" >}}.docs.kubernetes.io/ko/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [kubeadm 클러스터를 {{< skew currentVersionAddMinor -4 >}}에서 {{< skew currentVersionAddMinor -3 >}}로 업그레이드](https://v{{< skew currentVersionAddMinor -3 "-" >}}.docs.kubernetes.io/ko/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [kubeadm 클러스터를 {{< skew currentVersionAddMinor -5 >}}에서 {{< skew currentVersionAddMinor -4 >}}으로 업그레이드](https://v{{< skew currentVersionAddMinor -4 "-" >}}.docs.kubernetes.io/ko/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)

쿠버네티스 프로젝트는 최신 패치 릴리스로 신속하게 업그레이드하고,
현재 사용 중인 쿠버네티스 마이너 릴리스가 지원 대상 범위 내에 있는지 확인할 것을 권고한다.
이러한 권장 사항을 따르면 보안을 유지하는 데 도움이 된다.

추상적인 업그레이드 작업 절차는 다음과 같다.

1. 기본 컨트롤 플레인 노드를 업그레이드한다.
1. 추가 컨트롤 플레인 노드를 업그레이드한다.
1. 워커(worker) 노드를 업그레이드한다.

## {{% heading "prerequisites" %}}

- [릴리스 노트](https://git.k8s.io/kubernetes/CHANGELOG)를 주의 깊게 읽어야 한다.
- 클러스터는 정적 컨트롤 플레인 및 etcd 파드 또는 외부 etcd를 사용해야 한다.
- 데이터베이스에 저장된 앱-레벨 상태와 같은 중요한 컴포넌트를 반드시 백업한다.
  `kubeadm upgrade` 는 워크로드에 영향을 미치지 않고, 쿠버네티스 내부의 컴포넌트만 다루지만, 백업은 항상 모범 사례일 정도로 중요하다.
- [스왑을 비활성화해야 한다](https://serverfault.com/questions/684771/best-way-to-disable-swap-in-linux).

### 추가 정보

- 아래의 지침은 업그레이드 과정 중 언제 각 노드를 드레인해야 하는지를 제시한다. 
  kubelet에 대해 **마이너** 버전 업그레이드를 하는 경우, 
  먼저 업그레이드할 노드(들)을 드레인**해야 한다**. 
  컨트롤 플레인 노드의 경우, CoreDNS 파드 또는 다른 중요한 워크로드를 실행 중일 수 있다. 
  더 많은 정보는 [노드 드레인하기](/docs/tasks/administer-cluster/safely-drain-node/)를 참조한다.
- 쿠버네티스 프로젝트는 kubelet과 kubeadm의 버전을 일치시킬 것을 권장한다.
  kubeadm보다 이전 버전의 kubelet을 대신 사용할 수 있다. 단, 
  해당 버전이 지원되는 버전 범위 내에 있어야 한다.
  자세한 내용은 [kubeadm과 kubelet 간의 차이](/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/#kubeadm-s-skew-against-the-kubelet)를 참조한다.
- 컨테이너 사양 해시 값이 변경되므로, 업그레이드 후 모든 컨테이너가 다시 시작된다.
- kubelet이 업그레이드된 이후 kubelet 서비스가 성공적으로 재시작되었는지 확인하려면, 
  `systemctl status kubelet` 명령을 실행하거나, `journalctl -xeu kubelet` 명령을 실행하여 서비스 로그를 확인할 수 있다.
- `kubeadm upgrade` 는 `--config` 옵션을 통해 
  [`UpgradeConfiguration` API 타입](/docs/reference/config-api/kubeadm-config.v1beta4)을 지원하며, 
  이를 통해 업그레이드 프로세스를 구성할 수 있다.
- `kubeadm upgrade` 는 기존 클러스터의 재구성을 지원하지 않는다.
  대신 [kubeadm 클러스터 재구성하기](/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure)를 참조한다.

### etcd 업그레이드 시 고려 사항

`kube-apiserver` 스태틱(static) 파드는 항상 실행 중이기 때문에 (노드를 드레인한 상태일지라도),
etcd 업그레이드를 포함하는 kubeadm 업그레이드를 수행할 경우,
새로운 etcd 스태틱 파드가 재시작되는 동안, 서버로 향하는 요청들은 일시 중단된다.
임시 해결책으로, `kubeadm upgrade apply` 명령을 실행하기 몇 초 전에
`kube-apiserver` 프로세스를 적극적으로 중지할 수 있다. 이를 통해 진행 중인 요청을 완료하고 
기존 연결을 종료할 수 있으며,
etcd 중단으로 인한 영향을 최소화할 수 있다. 
컨트롤 플레인 노드에서 다음과 같은 방식으로 이를 수행할 수 있다:

```shell
killall -s SIGTERM kube-apiserver # kube-apiserver 정상적인 종료를 유도
sleep 20 # 진행 중인 요청들이 완료될 수 있도록 잠시 대기
kubeadm upgrade ... # kubeadm 업그레이드 명령 실행
```

<!-- steps -->

## 패키지 리포지터리 변경하기

커뮤니티가 운영하는 패키지 리포지터리(`pkgs.k8s.io`)를 사용하는 경우, 
원하는 쿠버네티스 마이너 릴리스에 해당하는 패키지 리포지터리를 활성화해야 한다. 이에 대해서는 
[쿠버네티스 패키지 리포지터리 변경하기](/docs/tasks/administer-cluster/kubeadm/change-package-repository/)
문서에서 설명하고 있다.

{{% legacy-repos-deprecation %}}

## 업그레이드할 버전 결정

OS 패키지 관리자를 사용하여 쿠버네티스의 최신 패치 릴리스 버전({{< skew currentVersion >}})을 찾는다.

{{< tabs name="k8s_install_versions" >}}
{{% tab name="Ubuntu, Debian 또는 HypriotOS" %}}

```shell
# 목록에서 최신 {{< skew currentVersion >}} 버전을 찾는다.
# {{< skew currentVersion >}}.x-* 과 같아야 한다. 여기서 x는 최신 패치이다.
sudo apt update
sudo apt-cache madison kubeadm
```

{{% /tab %}}
{{% tab name="CentOS, RHEL 또는 Fedora" %}}

DNF4를 사용하는 시스템(Fedora < 41, RHEL/CentOS < 10)의 경우:
```shell
# 목록에서 최신 {{< skew currentVersion >}} 버전을 찾는다.
# {{< skew currentVersion >}}.x-* 과 같아야 한다. 여기서 x는 최신 패치이다.
sudo dnf list --showduplicates kubeadm --disableexcludes=kubernetes
```
DNF5를 사용하는 시스템의 경우:
```shell
# 목록에서 최신 {{< skew currentVersion >}} 버전을 찾는다.
# {{< skew currentVersion >}}.x-* 과 같아야 한다. 여기서 x는 최신 패치이다.
sudo dnf list --showduplicates kubeadm --setopt=disable_excludes=kubernetes
```

{{% /tab %}}
{{< /tabs >}}

업그레이드하려는 버전이 보이지 않는다면, [쿠버네티스 패키지 리포지터리가 사용되고 있는지 확인한다.](/docs/tasks/administer-cluster/kubeadm/change-package-repository/#verifying-if-the-kubernetes-package-repositories-are-used)

## 컨트롤 플레인 노드 업그레이드

컨트롤 플레인 노드의 업그레이드 절차는 한 번에 한 노드씩 실행해야 한다.
먼저 업그레이드할 컨트롤 플레인 노드를 선택한다. `/etc/kubernetes/admin.conf` 파일이 있어야 한다.

### "kubeadm upgrade" 호출

**첫 번째 컨트롤 플레인 노드의 경우**

1. kubeadm 업그레이드:

   {{< tabs name="k8s_install_kubeadm_first_cp" >}}
   {{% tab name="Ubuntu, Debian 또는 HypriotOS" %}}
  
   ```shell
   # {{< skew currentVersion >}}.x-*에서 x를 최신 패치 버전으로 바꾼다.
   sudo apt-mark unhold kubeadm && \
   sudo apt-get update && sudo apt-get install -y kubeadm='{{< skew currentVersion >}}.x-*' && \
   sudo apt-mark hold kubeadm
   ```

   {{% /tab %}}
   {{% tab name="CentOS, RHEL 또는 Fedora" %}}

   DNF4를 사용하는 시스템(Fedora < 41, RHEL/CentOS < 10)의 경우:
   ```shell
   # {{< skew currentVersion >}}.x-*에서 x를 최신 패치 버전으로 바꾼다.
   sudo dnf install -y kubeadm-'{{< skew currentVersion >}}.x-*' --disableexcludes=kubernetes
   ```
   DNF5를 사용하는 시스템의 경우:
   ```shell
   # {{< skew currentVersion >}}.x-*에서 x를 최신 패치 버전으로 바꾼다.
   sudo dnf install -y kubeadm-'{{< skew currentVersion >}}.x-*' --setopt=disable_excludes=kubernetes
   ```

   {{% /tab %}}
   {{< /tabs >}}

1. 다운로드하려는 버전이 잘 받아졌는지 확인한다.

   ```shell
   kubeadm version
   ```

1. 업그레이드 계획을 확인한다.

   ```shell
   sudo kubeadm upgrade plan
   ```

   이 명령은 클러스터를 업그레이드할 수 있는지를 확인하고, 업그레이드할 수 있는 버전을 가져온다.
   또한 컴포넌트 구성 버전 상태가 있는 표를 보여준다.

   {{< note >}}
   또한 `kubeadm upgrade` 는 이 노드에서 관리하는 인증서를 자동으로 갱신한다.
   인증서 갱신을 하지 않으려면 `--certificate-renewal=false` 플래그를 사용할 수 있다.
   자세한 내용은 [인증서 관리 가이드](/docs/tasks/administer-cluster/kubeadm/kubeadm-certs)를 참고한다.
   {{</ note >}}

1. 업그레이드할 버전을 선택하고, 적절한 명령을 실행한다. 예를 들면 다음과 같다.

   ```shell
   # 이 업그레이드를 위해 선택한 패치 버전으로 x를 바꾼다.
   sudo kubeadm upgrade apply v{{< skew currentVersion >}}.x
   ```

   명령이 완료되면 다음을 확인해야 한다.

   ```
   [upgrade/successful] SUCCESS! Your cluster was upgraded to "v{{< skew currentVersion >}}.x". Enjoy!

   [upgrade/kubelet] Now that your control plane is upgraded, please proceed with upgrading your kubelets if you haven't already done so.
   ```

   {{< note >}}
   v1.28 이전 버전의 kubeadm은 기본적으로 `kubeadm upgrade apply`를 실행할 때 업그레이드되지 않은 다른 컨트롤 플레인 인스턴스가 존재하는지 여부와 관계없이,
   애드온(CoreDNS 및 kube-proxy 포함)을 즉시 업그레이드하는 모드로 설정되어 있었다.
   이로 인해 호환성 문제가 발생할 수 있다. v1.28부터는 kubeadm은 애드온 업그레이드를 시작하기 전에
   모든 컨트롤 플레인 인스턴스가 업그레이드되었는지 확인하는 모드를 기본값으로 사용한다.
   컨트롤 플레인 인스턴스 업그레이드는 순차적으로 수행해야 한다. 최소한 다른 모든 컨트롤 플레인 인스턴스의 업그레이드가 완전히 완료되기 전까지는
   마지막 컨트롤 플레인 인스턴스의 업그레이드를 시작하지 않도록 보장해야 한다.
   애드온 업그레이드는 마지막 컨트롤 플레인 인스턴스까지 업그레이드된 후에 수행된다.
   {{</ note >}}

1. CNI 제공자 플러그인을 수동으로 업그레이드한다.

   CNI(컨테이너 네트워크 인터페이스) 제공자는 자체 업그레이드 지침을 따를 수 있다.
   [애드온](/docs/concepts/cluster-administration/addons/) 페이지에서
   사용하는 CNI 제공자를 찾고 추가 업그레이드 단계가 필요한지 여부를 확인한다.

   CNI 제공자가 데몬셋(DaemonSet)으로 실행되는 경우 추가 컨트롤 플레인 노드에는 이 단계가 필요하지 않다.

**다른 컨트롤 플레인 노드의 경우**

첫 번째 컨트롤 플레인 노드와 동일하지만 다음을 사용한다.

```shell
sudo kubeadm upgrade node
```

아래 명령 대신 위의 명령을 사용한다.

```shell
sudo kubeadm upgrade apply
```

또한 `kubeadm upgrade plan`을 호출하거나 CNI 제공자 플러그인을 업그레이드할 필요가 없다.

### 노드 드레인

노드를 스케줄 불가능(unschedulable)으로 표시하고 워크로드를 축출하여 유지 보수할 노드를 준비한다:

```shell
# <node-to-drain>을 드레인할 노드의 이름으로 바꾼다.
kubectl drain <node-to-drain> --ignore-daemonsets
```

### kubelet과 kubectl 업그레이드

{{< note >}}
리눅스 노드에서 kubelet은 기본적으로 cgroups v2만 지원한다.
쿠버네티스 {{< skew currentVersion >}} 버전의 경우, `FailCgroupV1` kubelet 구성 옵션이 기본적으로 `true` 로 설정되어 있다.

자세한 내용은 [쿠버네티스 cgroup v1 사용 중단](/docs/concepts/architecture/cgroups/#deprecation-of-cgroup-v1)를 참고한다.
{{</ note >}}

1. kubelet 및 kubectl을 업그레이드:

   {{< tabs name="k8s_install_kubelet" >}}
   {{% tab name="Ubuntu, Debian 또는 HypriotOS" %}}

   ```shell
   # {{< skew currentVersion >}}.x-*에서 x를 최신 패치 버전으로 바꾼다.
   sudo apt-mark unhold kubelet kubectl && \
   sudo apt-get update && sudo apt-get install -y kubelet='{{< skew currentVersion >}}.x-*' kubectl='{{< skew currentVersion >}}.x-*' && \
   sudo apt-mark hold kubelet kubectl
   ```

   {{% /tab %}}
   {{% tab name="CentOS, RHEL 또는 Fedora" %}}

   DNF4를 사용하는 시스템(Fedora < 41, RHEL/CentOS < 10)의 경우:
   ```shell
   # {{< skew currentVersion >}}.x-*에서 x를 최신 패치 버전으로 바꾼다.
   sudo dnf install -y kubelet-'{{< skew currentVersion >}}.x-*' kubectl-'{{< skew currentVersion >}}.x-*' --disableexcludes=kubernetes
   ```
   DNF5를 사용하는 시스템의 경우:   
   ```shell
   # {{< skew currentVersion >}}.x-*에서 x를 최신 패치 버전으로 바꾼다.
   sudo dnf install -y kubelet-'{{< skew currentVersion >}}.x-*' kubectl-'{{< skew currentVersion >}}.x-*' --setopt=disable_excludes=kubernetes
   ```

   {{% /tab %}}
   {{< /tabs >}}

1. kubelet을 다시 시작한다.

   ```shell
   sudo systemctl daemon-reload
   sudo systemctl restart kubelet
   ```

### 노드 uncordon

노드를 스케줄 가능(schedulable)으로 표시하여 노드를 다시 온라인 상태로 전환한다.

```shell
# <node-to-uncordon>을 노드의 이름으로 바꾼다.
kubectl uncordon <node-to-uncordon>
```

## 워커 노드 업그레이드

워커 노드의 업그레이드 절차는 워크로드를 실행하는 데 필요한 최소 용량을 보장하면서,
한 번에 하나의 노드 또는 한 번에 몇 개의 노드로 실행해야 한다.

다음 페이지는 리눅스와 윈도우 워커 노드를 업그레이드하는 방법을 설명한다.

* [리눅스 노드 업그레이드](/docs/tasks/administer-cluster/kubeadm/upgrading-linux-nodes/)
* [윈도우 노드 업그레이드](/docs/tasks/administer-cluster/kubeadm/upgrading-windows-nodes/)

## 클러스터 상태 확인

모든 노드에서 kubelet을 업그레이드한 후 kubectl이 클러스터에 접근할 수 있는 곳에서 다음의 명령을 실행하여
모든 노드를 다시 사용할 수 있는지 확인한다.

```shell
kubectl get nodes
```

모든 노드에 대해 `STATUS` 열에 `Ready` 가 표시되어야 하고, 버전 번호가 업데이트되어 있어야 한다.

## 장애 상태에서의 복구

예를 들어 `kubeadm upgrade` 를 실행하는 중에 예기치 못한 종료로 인해 업그레이드가 실패하고 롤백하지 않는다면, `kubeadm upgrade` 를 다시 실행할 수 있다.
이 명령은 멱등성을 보장하며 결국 실제 상태가 선언한 의도한 상태인지 확인한다.

잘못된 상태에서 복구하기 위해, 클러스터가 실행 중인 버전을 변경하지 않고 `sudo kubeadm upgrade apply --force` 를 실행할 수도 있다.

업그레이드하는 동안 kubeadm은 `/etc/kubernetes/tmp` 아래에 다음과 같은 백업 폴더를 작성한다.

- `kubeadm-backup-etcd-<date>-<time>`
- `kubeadm-backup-manifests-<date>-<time>`

`kubeadm-backup-etcd` 는 컨트롤 플레인 노드에 대한 로컬 etcd 멤버 데이터의 백업을 포함한다.
etcd 업그레이드가 실패하고 자동 롤백이 작동하지 않으면, 이 폴더의 내용을
`/var/lib/etcd` 에서 수동으로 복원할 수 있다. 외부 etcd를 사용하는 경우 이 백업 폴더는 비어있다.

`kubeadm-backup-manifests` 는 컨트롤 플레인 노드에 대한 정적 파드 매니페스트 파일의 백업을 포함한다.
업그레이드가 실패하고 자동 롤백이 작동하지 않으면, 이 폴더의 내용을
`/etc/kubernetes/manifests` 에서 수동으로 복원할 수 있다. 어떤 이유로 특정 컴포넌트의 업그레이드 전
매니페스트 파일과 업그레이드 후 매니페스트 파일 간에 차이가 없는 경우, 백업 파일은 기록되지 않는다.

{{< note >}}
kubeadm을 사용하여 클러스터를 업그레이드한 후에도 백업 디렉터리인 `/etc/kubernetes/tmp` 가 그대로 남게 되며,
이러한 백업 파일들은 수동으로 삭제해야 한다.
{{</ note >}}

## 작동 원리

`kubeadm upgrade apply` 는 다음을 수행한다.

- 클러스터가 업그레이드 가능한 상태인지 확인한다.
  - API 서버에 접근할 수 있다
  - 모든 노드가 `Ready` 상태에 있다
  - 컨트롤 플레인이 정상적으로 동작한다
- 버전 차이(skew) 정책을 적용한다.
- 컨트롤 플레인 이미지가 사용 가능한지 또는 머신으로 가져올 수 있는지 확인한다.
- 컴포넌트 구성에 버전 업그레이드가 필요한 경우 대체 구성을 생성하거나 사용자가 제공한 것으로 덮어쓰기한다.
- 컨트롤 플레인 컴포넌트를 업그레이드하며, 컴포넌트 중 하나라도 정상적으로 기동되지 않으면 롤백한다.
- 새로운 `CoreDNS` 와 `kube-proxy` 매니페스트를 적용하고 필요한 모든 RBAC 규칙이 생성되도록 한다.
- 로컬 CA 인증서와 키를 사용하여 업그레이드되는 컨트롤 플레인 컴포넌트가 사용하는 kubeadm 관리 인증서를 갱신한다. 인증서 갱신은 기본적으로 활성화되어 있으며, 비활성화하려면 `--certificate-renewal=false` 를 사용한다.

`kubeadm upgrade node` 는 추가 컨트롤 플레인 노드에서 다음을 수행한다.

- 클러스터에서 kubeadm `ClusterConfiguration` 을 가져온다.
- 로컬 CA 인증서와 키를 사용하여 업그레이드되는 컨트롤 플레인 컴포넌트가 사용하는 kubeadm 관리 인증서를 갱신한다. 인증서 갱신은 기본적으로 활성화되어 있으며, 비활성화하려면 `--certificate-renewal=false` 를 사용한다.
- 컨트롤 플레인 컴포넌트에 대한 정적 파드 매니페스트를 업그레이드한다.
- 이 노드의 kubelet 구성을 업그레이드한다.

`kubeadm upgrade node` 는 워커 노드에서 다음을 수행한다.

- 클러스터에서 kubeadm `ClusterConfiguration` 을 가져온다.
- 이 노드의 kubelet 구성을 업그레이드한다.
