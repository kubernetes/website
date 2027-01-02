---
# reviewers:
# - vishh
content_type: concept
title: GPU 스케줄링
description: 클러스터의 노드별로 리소스로 사용할 GPU를 구성하고 스케줄링한다.
---

<!-- overview -->

{{< feature-state state="stable" for_k8s_version="v1.26" >}}

쿠버네티스는 {{< glossary_tooltip text="디바이스 플러그인" term_id="device-plugin" >}}을 사용하여
AMD 및 NVIDIA GPU(그래픽 프로세싱 유닛)를 여러 노드들에 걸쳐 관리하기 위한
**안정적인** 지원을 포함한다.

이 페이지는 사용자가 GPU를 활용할 수 있는 방법과,
몇 가지 제한 사항에 대하여 설명한다.

<!-- body -->

## 디바이스 플러그인 사용하기

쿠버네티스는 디바이스 플러그인을 구현하여 파드가 GPU와 같이 특별한 하드웨어 기능에 접근할 수 있게 한다.

{{% thirdparty-content %}}

관리자는 해당하는 하드웨어 벤더의 GPU 드라이버를 노드에
설치해야 하며, GPU 벤더가 제공하는 디바이스 플러그인을
실행해야 한다. 다음은 몇몇 벤더의 지침에 대한 웹페이지이다.

* [AMD](https://github.com/ROCm/k8s-device-plugin#deployment)
* [Intel](https://intel.github.io/intel-device-plugins-for-kubernetes/cmd/gpu_plugin/README.html)
* [NVIDIA](https://github.com/NVIDIA/k8s-device-plugin#quick-start)

플러그인을 한 번 설치하고 나면, 클러스터는 `amd.com/gpu` 또는 `nvidia.com/gpu`를 스케줄 가능한 리소스로써 노출시킨다.

사용자는 이 GPU들을 `cpu`나 `memory`를 요청하는 방식과 동일하게
GPU 자원을 요청함으로써 컨테이너에서 활용할 수 있다.
그러나 리소스의 요구 사항을 명시하는 방식에
약간의 제약이 있다.

GPU는 `limits` 섹션에서만 명시되는 것을 가정한다. 그 의미는 다음과 같다.
* 쿠버네티스는 limits를 requests의 기본 값으로 사용하게 되므로
  사용자는 GPU `limits` 를 명시할 때 `requests` 명시하지 않아도 된다.
* 사용자는 `limits` 과 `requests` 를 모두 명시할 수 있지만, 두 값은
  동일해야 한다.
* 사용자는 `limits` 명시 없이는 GPU `requests` 를 명시할 수 없다.

다음은 GPU를 요청하는 파드에 대한 예제 매니페스트를 보여준다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example-vector-add
spec:
  restartPolicy: OnFailure
  containers:
    - name: example-vector-add
      image: "registry.example/example-vector-add:v42"
      resources:
        limits:
          gpu-vendor.example/example-gpu: 1 # GPU 1개 요청
```

## 다른 타입의 GPU들을 포함하는 클러스터

만약 클러스터의 노드들이 서로 다른 타입의 GPU를 가지고 있다면, 사용자는
파드를 적합한 노드에 스케줄 하기 위해서
[노드 레이블과 노드 셀렉터](/ko/docs/tasks/configure-pod-container/assign-pods-nodes/)를 사용할 수 있다.

예를 들면,

```shell
# 노드가 가진 가속기 타입에 따라 레이블을 단다.
kubectl label nodes node1 accelerator=example-gpu-x100
kubectl label nodes node2 accelerator=other-gpu-k915
```

여기서 `accelerator`는 레이블 키의 예시일 뿐이다.
필요에 따라 다른 레이블 키를 사용할 수 있다.

## 노드 레이블링 자동화 {#node-labeller}

관리자는 쿠버네티스 [Node Feature Discovery](https://github.com/kubernetes-sigs/node-feature-discovery)(NFD)를 배포하여
GPU가 있는 모든 노드를 자동으로 탐지하고 레이블을 추가할 수 있다.
NFD는 쿠버네티스 클러스터의 각 노드에서 사용 가능한 하드웨어 특성을 탐지한다.
일반적으로 NFD는 이러한 특성을 노드 레이블로 표시하도록 구성하지만, 확장 리소스, 어노테이션, 노드 테인트도 추가할 수 있다.
NFD는 쿠버네티스가 [지원하는 모든 버전](/ko/releases/version-skew-policy/#지원되는-버전)과 호환된다.
기본적으로 NFD는 탐지한 특성에 대한 [특성 레이블](https://kubernetes-sigs.github.io/node-feature-discovery/master/usage/features.html)을 생성한다.
관리자는 NFD를 사용하여 특정 특성이 있는 노드에 테인트를 추가함으로써 해당 특성을 요청하는 파드만 그 노드에 스케줄되도록 할 수도 있다.

노드에 적절한 레이블을 추가하는 NFD용 플러그인도 필요하다.
레이블은 범용일 수도 있고 특정 벤더에만 해당할 수도 있다.
GPU 벤더에서 NFD용 서드파티 플러그인을 제공하기도 하므로, 자세한 내용은 해당 벤더의 문서를 참고한다.

{{< highlight yaml "linenos=false,hl_lines=7-18" >}}
apiVersion: v1
kind: Pod
metadata:
  name: example-vector-add
spec:
  restartPolicy: OnFailure
  # 쿠버네티스의 노드 어피니티를 사용하면 컨테이너에 필요한 종류의 GPU를
  # 제공하는 노드에 이 파드를 스케줄할 수 있다.
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: "gpu.gpu-vendor.example/installed-memory"
            operator: Gt # 초과
            values: ["40535"]
          - key: "feature.node.kubernetes.io/pci-10.present" # NFD 특성 레이블
            values: ["true"] # (선택 사항) PCI 디바이스 10이 있는 노드에만 스케줄
  containers:
    - name: example-vector-add
      image: "registry.example/example-vector-add:v42"
      resources:
        limits:
          gpu-vendor.example/example-gpu: 1 # GPU 1개 요청
{{< /highlight >}}

#### GPU 벤더별 구현

- [Intel](https://intel.github.io/intel-device-plugins-for-kubernetes/cmd/gpu_plugin/README.html)
- [NVIDIA](https://github.com/NVIDIA/k8s-device-plugin)
