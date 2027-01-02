---
# reviewers:
# - bowei
# - zihongz
# - sftim
title: 쿠버네티스 클러스터에서 NodeLocal DNSCache 사용하기
content_type: task
weight: 390
---
 
<!-- overview -->

{{< feature-state for_k8s_version="v1.18" state="stable" >}}

이 페이지는 쿠버네티스 NodeLocal DNSCache 기능의 개요를 제공한다.

## {{% heading "prerequisites" %}}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

 <!-- steps -->

## 소개

NodeLocal DNSCache는 클러스터 노드에서 DNS 캐싱 에이전트를 데몬셋(DaemonSet)으로 실행하여
클러스터 DNS 성능을 향상한다. 현재 아키텍처에서 'ClusterFirst' DNS 모드의 파드는
일반적으로 DNS 쿼리를 위해 CoreDNS `clusterIP`에 접근한다. kube-proxy가 이 주소를
CoreDNS 엔드포인트로 변환한다.
새로운 아키텍처에서는 파드가 같은 노드에서 실행 중인 DNS 캐싱 에이전트에 접근하므로
DNAT 규칙과 연결 추적(connection tracking)을 거치지 않는다.
로컬 캐싱 에이전트는 클러스터 호스트네임(기본값은 "`cluster.local`" 접미사)을 조회하다 캐시 미스가
발생하면 CoreDNS 서비스에 쿼리한다.

## 동기(motivation)

* 현재 DNS 아키텍처에서는 로컬 CoreDNS 인스턴스가 없으면 DNS QPS가 가장 높은 파드가
  다른 노드에 접근해야 할 수 있다.
  로컬 캐시를 두면 이러한 상황에서 지연 시간을 개선하는 데 도움이 된다.

* iptables DNAT와 연결 추적을 거치지 않으면
  [conntrack 경쟁 상태(race)](https://github.com/kubernetes/kubernetes/issues/56903)를 줄이고
  UDP DNS 항목이 conntrack 테이블을 가득 채우는 것을 방지하는 데 도움이 된다.

* 로컬 캐싱 에이전트에서 CoreDNS 서비스로 가는 연결을 TCP로 업그레이드할 수 있다.
  TCP conntrack 항목은 연결이 종료되면 제거되지만
  UDP 항목은 타임아웃될 때까지 남아 있어야 한다
  ([기본](https://www.kernel.org/doc/Documentation/networking/nf_conntrack-sysctl.txt)
  `nf_conntrack_udp_timeout` 값은 30초).

* DNS 쿼리를 UDP에서 TCP로 업그레이드하면 UDP 패킷 유실과 DNS 타임아웃(보통 최대 30초,
  3회 재시도 + 10초 타임아웃)으로 인한 꼬리 지연 시간(tail latency)을 줄일 수 있다.
  nodelocal 캐시는 UDP DNS 쿼리를 수신하므로 애플리케이션을 변경할 필요가 없다.

* 노드 수준에서 DNS 요청 메트릭과 가시성을 제공한다.

* 네거티브 캐싱(negative caching)을 다시 활성화할 수 있으므로 CoreDNS 서비스로 가는 쿼리 수를 줄일 수 있다.

## 아키텍처 다이어그램

다음은 NodeLocal DNSCache를 활성화한 후 DNS 쿼리가 거치는 경로이다.


{{< figure src="/images/docs/nodelocaldns.svg" alt="NodeLocal DNSCache 흐름" title="Nodelocal DNSCache 흐름" caption="이 이미지는 NodeLocal DNSCache가 DNS 쿼리를 처리하는 방법을 보여준다." class="diagram-medium" >}}

## 구성

{{< note >}}
NodeLocal DNSCache의 로컬 수신 IP 주소는 클러스터의 기존 IP와 충돌하지 않는다고
보장할 수 있는 주소라면 어떤 주소든 사용할 수 있다.
로컬 범위의 주소를 사용하는 것을 권장한다. 예를 들어 IPv4는
'link-local' 범위인 '169.254.0.0/16'에서 선택하고 IPv6는
'Unique Local Address' 범위인 'fd00::/8'에서 선택할 수 있다.
{{< /note >}}

이 기능은 다음 단계에 따라 활성화할 수 있다.

* 샘플
  [`nodelocaldns.yaml`](https://github.com/kubernetes/kubernetes/blob/master/cluster/addons/dns/nodelocaldns/nodelocaldns.yaml)과
  유사한 매니페스트를 준비하고 `nodelocaldns.yaml`로 저장한다.

* IPv6를 사용하는 경우 CoreDNS 구성 파일에서 'IP:Port' 형식으로 사용하는 모든 IPv6 주소를
  대괄호로 감싸야 한다.
  앞 단계의 샘플 매니페스트를 사용한다면
  [구성 라인 L70](https://github.com/kubernetes/kubernetes/blob/b2ecd1b3a3192fbbe2b9e348e095326f51dc43dd/cluster/addons/dns/nodelocaldns/nodelocaldns.yaml#L70)을
  "`health [__PILLAR__LOCAL__DNS__]:8080`"과 같이 수정해야 한다.

* 매니페스트의 변수를 올바른 값으로 치환한다.

  ```shell
  # 역사적인 이유로 CoreDNS의 서비스 이름은 "kube-dns"이다
  coredns=`kubectl get svc kube-dns -n kube-system -o jsonpath={.spec.clusterIP}`
  domain=<cluster-domain>
  localdns=<node-local-address>
  ```

  `<cluster-domain>`의 기본값은 "`cluster.local`"이다. `<node-local-address>`는
  NodeLocal DNSCache를 위해 선택한 로컬 수신 IP 주소이다.

  * kube-proxy가 IPTABLES 모드로 실행 중인 경우는 다음과 같다.

    ``` bash
    sed -i "s/__PILLAR__LOCAL__DNS__/$localdns/g; s/__PILLAR__DNS__DOMAIN__/$domain/g; s/__PILLAR__DNS__SERVER__/$coredns/g" nodelocaldns.yaml
    ```

    `__PILLAR__CLUSTER__DNS__`와 `__PILLAR__UPSTREAM__SERVERS__`는
    `node-local-dns` 파드가 채운다.
    이 모드에서 `node-local-dns` 파드는 CoreDNS 서비스 IP와 `<node-local-address>`
    모두에서 수신하므로 파드는 두 IP 주소 중 어느 것으로도 DNS 레코드를 조회할 수 있다.

  * kube-proxy가 IPVS 모드로 실행 중인 경우는 다음과 같다.

    ``` bash
    sed -i "s/__PILLAR__LOCAL__DNS__/$localdns/g; s/__PILLAR__DNS__DOMAIN__/$domain/g; s/,__PILLAR__DNS__SERVER__//g; s/__PILLAR__CLUSTER__DNS__/$coredns/g" nodelocaldns.yaml
    ```

    이 모드에서 `node-local-dns` 파드는 `<node-local-address>`에서만 수신한다.
    IPVS 로드 밸런싱에 사용하는 인터페이스가 이미 CoreDNS 클러스터 IP를 사용하므로
    `node-local-dns` 인터페이스는 이 주소에 바인딩할 수 없다.
    `__PILLAR__UPSTREAM__SERVERS__`는 node-local-dns 파드가 채운다.

* `kubectl create -f nodelocaldns.yaml`을 실행한다.

* kube-proxy를 IPVS 모드로 사용하는 경우 kubelet의 `--cluster-dns` 플래그가
  NodeLocal DNSCache가 수신 중인 `<node-local-address>`를 사용하도록 수정해야 한다.
  그 외의 경우에는 `--cluster-dns` 플래그 값을 수정할 필요가 없다.
  NodeLocal DNSCache가 CoreDNS 서비스 IP와
  `<node-local-address>` 모두에서 수신하기 때문이다.

활성화하면 `node-local-dns` 파드가 각 클러스터 노드의 `kube-system` 네임스페이스에서
실행된다. 이 파드는 [CoreDNS](https://github.com/coredns/coredns)를
캐시 모드로 실행하므로 여러 플러그인이 노출하는 모든 CoreDNS 메트릭을
노드 단위로 확인할 수 있다.

`kubectl delete -f <manifest>`로 데몬셋을 제거하여 이 기능을 비활성화할 수 있다.
kubelet 구성에 적용한 변경 사항도 되돌려야 한다.

## 스텁 도메인(stub domain) 구성

`node-local-dns` 컨피그맵(ConfigMap)의 Corefile은 stubDomain 구성으로
수정할 수 있다. 일부 클라우드 공급자는 `node-local-dns` 컨피그맵을 직접 수정하는 것을
허용하지 않을 수 있다. 이 경우에는 `kube-dns`가 전통적으로 사용하던 형식의
`kube-dns` 컨피그맵을 대신 사용할 수 있다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: kube-system
  name: kube-dns
data:
  stubDomains: |
    {"abc.com" : ["1.2.3.4"], "my.cluster.local" : ["2.3.4.5"]}
```

## 메모리 한도(limit) 설정

`node-local-dns` 파드는 캐시 항목을 저장하고 쿼리를 처리하는 데 메모리를 사용한다.
쿠버네티스 오브젝트를 감시(watch)하지 않으므로 클러스터 크기나 서비스/엔드포인트슬라이스(EndpointSlice) 수는 메모리 사용량에 직접 영향을 주지 않는다. 메모리 사용량은 DNS 쿼리 패턴의 영향을 받는다.
[CoreDNS 문서](https://github.com/coredns/deployment/blob/master/kubernetes/Scaling_CoreDNS.md)에 따르면 다음과 같다.
> 기본 캐시 크기는 10000개 항목이며 가득 차면 약 30MB를 사용한다.

이는 서버 블록별 메모리 사용량이다(캐시가 가득 찬 경우).
캐시 크기를 더 작게 지정하면 메모리 사용량을 줄일 수 있다.

동시 쿼리 수는 메모리 요구량과 관련이 있다. 쿼리 처리에 추가로 사용하는
고루틴(goroutine)마다 일정량의 메모리가 필요하기 때문이다. forward 플러그인의
`max_concurrent` 옵션을 사용하여 상한을 설정할 수 있다.

`node-local-dns` 파드가 사용 가능한 양보다 많은 메모리를 사용하려고 하면(전체 시스템
리소스 때문이든 구성된
[리소스 한도](/docs/concepts/configuration/manage-resources-containers/) 때문이든) 운영 체제가
해당 파드의 컨테이너를 종료할 수 있다.
이 경우 종료된(“OOMKilled”) 컨테이너는 시작 시 추가했던 사용자 정의
패킷 필터링 규칙을 정리하지 않는다.
`node-local-dns` 컨테이너는 (데몬셋의 일부로 관리되므로) 재시작되지만
컨테이너가 실패할 때마다 잠깐 동안 DNS 중단이 발생한다. 패킷 필터링 규칙이
DNS 쿼리를 비정상 상태인 로컬 파드로 보내기 때문이다.

한도 없이 node-local-dns 파드를 실행하고 최대 사용량을 측정하여
적절한 메모리 한도를 결정할 수 있다. 또한
[VerticalPodAutoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)를
*추천 모드*(recommender mode)로 설정해 사용한 뒤 그 권장 사항을 확인할 수도 있다.

