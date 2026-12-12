---
# reviewers:
# - mml
# - wojtek-t
# - jpbetz
title: 쿠버네티스를 위한 etcd 클러스터 운영
content_type: task
weight: 270
---

<!-- overview -->

{{< glossary_definition term_id="etcd" length="all" prepend="etcd는 ">}}

## {{% heading "prerequisites" %}}

이 페이지의 단계에 따라 etcd를 배포, 관리, 백업 또는 복원하기 전에,
etcd 클러스터 운영에 대해 일반적으로 기대되는 사항을 이해해야 한다.
자세한 내용은 [etcd 문서](https://etcd.io/docs/)를 참고한다.

주요 내용은 다음과 같다.

* 프로덕션 환경에서 실행하기 위한 etcd의 최소 권장 버전은 `3.4.29+`와 `3.5.11+`이다.

* etcd는 리더 기반 분산 시스템이다. 클러스터를 안정적으로 유지하려면 리더가
  모든 팔로워에게 주기적으로 제시간에 하트비트를 보내도록
  한다.

* etcd는 홀수 개의 멤버로 구성된 클러스터로 실행해야 한다.

* 리소스 고갈이 발생하지 않도록 한다.

  클러스터의 성능과 안정성은 네트워크와 디스크
  I/O에 민감하다. 리소스가 고갈되면 하트비트 시간 초과가 발생하여 클러스터가 불안정해질 수
  있다. etcd가 불안정하다는 것은 리더가 선출되지 않았음을 의미한다. 이런
  상황에서는 클러스터가 현재 상태를 변경할 수 없으며,
  이는 새로운 파드를 스케줄링할 수 없음을 의미한다.

### etcd의 리소스 요구 사항

제한된 리소스로 etcd를 운영하는 것은 테스트 목적으로만 적합하다.
프로덕션 환경에 배포하려면 고급 하드웨어 구성이 필요하다.
etcd를 프로덕션 환경에 배포하기 전에
[리소스 요구 사항 레퍼런스](https://etcd.io/docs/current/op-guide/hardware/#example-hardware-configurations)를 참고한다.

etcd 클러스터를 안정적으로 유지하는 것은 쿠버네티스 클러스터의 안정성에 매우
중요하다. 따라서 etcd 클러스터는 전용 머신이나 격리된 환경에서 실행하여
[리소스 요구 사항이 보장](https://etcd.io/docs/current/op-guide/hardware/)되도록 한다.

### 도구

어떤 구체적인 결과를 목표로 하느냐에 따라 `etcdctl` 도구 또는
`etcdutl` 도구가 필요하다(둘 다 필요할 수도 있다).

<!-- steps -->

## etcdctl과 etcdutl 이해하기

`etcdctl`과 `etcdutl`은 etcd 클러스터와 상호 작용하는 데 사용하는 커맨드라인 도구이지만, 용도가 서로 다르다.

- `etcdctl`: 네트워크를 통해 etcd와 상호 작용하는 기본 커맨드라인 클라이언트이다.
키와 값 관리, 클러스터 관리, 상태 확인 등
일상적인 작업에 사용한다.

- `etcdutl`: etcd 데이터 파일을 직접 다루도록 설계된 관리 유틸리티로,
etcd 버전 간 데이터 마이그레이션, 데이터베이스 조각 모음,
스냅샷 복원, 데이터 일관성 검증 등에 사용한다. 네트워크 작업에는 `etcdctl`을
사용해야 한다.

`etcdutl`에 대한 자세한 내용은 [etcd 복구 문서](https://etcd.io/docs/v3.5/op-guide/recovery/)를 참고한다.


## etcd 클러스터 시작하기

이 섹션에서는 단일 노드 및 다중 노드 etcd 클러스터를 시작하는 방법을 다룬다.

이 가이드는 `etcd`가 이미 설치되어 있다고 가정한다.

### 단일 노드 etcd 클러스터

단일 노드 etcd 클러스터는 테스트 목적으로만 사용한다.

1. 다음 명령을 실행한다.

   ```sh
   etcd --listen-client-urls=http://$PRIVATE_IP:2379 \
      --advertise-client-urls=http://$PRIVATE_IP:2379
   ```

2. `--etcd-servers=$PRIVATE_IP:2379` 플래그를 사용하여
   쿠버네티스 API 서버를 시작한다.

   `PRIVATE_IP`가 etcd 클라이언트 IP로 설정되어 있는지 확인한다.

### 다중 노드 etcd 클러스터

내구성과 고가용성을 위해 프로덕션 환경에서는 etcd를 다중 노드 클러스터로
실행하고 주기적으로 백업한다. 프로덕션 환경에서는 5개의 멤버로 구성된 클러스터를
권장한다. 자세한 내용은
[FAQ 문서](https://etcd.io/docs/current/faq/#what-is-failure-tolerance)를 참고한다.

쿠버네티스를 사용하고 있으므로, etcd를 하나 이상의 파드 안에서 컨테이너로 실행할
수도 있다. `kubeadm` 도구는 기본적으로 etcd를
{{< glossary_tooltip text="스태틱(static) 파드" term_id="static-pod" >}}로 구성한다. 또는
[별도의 클러스터](/docs/setup/production-environment/tools/kubeadm/setup-ha-etcd-with-kubeadm/)를
배포하고, kubeadm이 그 etcd 클러스터를 컨트롤 플레인의 뒷단 저장소로 사용하도록
지정할 수도 있다.

etcd 클러스터는 정적 멤버 정보를 이용하거나 동적 디스커버리를 통해
구성한다. 클러스터링에 대한 자세한 내용은
[etcd 클러스터링 문서](https://etcd.io/docs/current/op-guide/clustering/)를 참고한다.

예를 들어, 다음과 같은 클라이언트 URL로 실행되는 5개 멤버의 etcd 클러스터를 가정하자.
`http://$IP1:2379`, `http://$IP2:2379`, `http://$IP3:2379`,
`http://$IP4:2379`, `http://$IP5:2379`. 쿠버네티스 API 서버를 시작하려면 다음을 수행한다.

1. 다음 명령을 실행한다.

   ```shell
   etcd --listen-client-urls=http://$IP1:2379,http://$IP2:2379,http://$IP3:2379,http://$IP4:2379,http://$IP5:2379 --advertise-client-urls=http://$IP1:2379,http://$IP2:2379,http://$IP3:2379,http://$IP4:2379,http://$IP5:2379
   ```

2. `--etcd-servers=$IP1:2379,$IP2:2379,$IP3:2379,$IP4:2379,$IP5:2379` 플래그를
   사용하여 쿠버네티스 API 서버를 시작한다.

   `IP<n>` 변수가 클라이언트 IP 주소로 설정되어 있는지 확인한다.

### 로드 밸런서를 사용하는 다중 노드 etcd 클러스터

로드 밸런싱되는 etcd 클러스터를 실행하려면 다음을 수행한다.

1. etcd 클러스터를 설정한다.
2. etcd 클러스터 앞에 로드 밸런서를 구성한다.
   예를 들어, 로드 밸런서의 주소를 `$LB`라고 하자.
3. `--etcd-servers=$LB:2379` 플래그를 사용하여 쿠버네티스 API 서버를 시작한다.

## etcd 클러스터 보안

etcd에 대한 접근은 클러스터의 루트 권한과 같으므로, 이상적으로는
API 서버만 etcd에 접근할 수 있어야 한다. 데이터의 민감도를 고려하여,
etcd 클러스터에 대한 접근이 필요한 노드에만 권한을 부여하는 것을
권장한다.

etcd를 보호하려면 방화벽 규칙을 설정하거나 etcd가 제공하는 보안 기능을
사용한다. etcd 보안 기능은 x509 공개 키 기반 구조
(PKI)를 기반으로 한다. 먼저 키와 인증서 쌍을 생성하여 보안 통신 채널을
구축한다. 예를 들어, etcd 멤버 간 통신을 보호하는 데는 `peer.key`와
`peer.cert` 키 쌍을 사용하고, etcd와 클라이언트 간 통신을 보호하는 데는
`client.key`와 `client.cert` 키 쌍을 사용한다. 클라이언트 인증을 위한 키 쌍과
CA 파일을 생성하려면 etcd 프로젝트에서 제공하는
[예제 스크립트](https://github.com/coreos/etcd/tree/master/hack/tls-setup)를
참고한다.

### 보안 통신

피어 간 보안 통신을 사용하도록 etcd를 구성하려면 `--peer-key-file=peer.key`와
`--peer-cert-file=peer.cert` 플래그를 지정하고, URL 스키마로 HTTPS를
사용한다.

마찬가지로, 클라이언트와의 보안 통신을 사용하도록 etcd를 구성하려면
`--key=k8sclient.key`와 `--cert=k8sclient.cert` 플래그를 지정하고, URL 스키마로 HTTPS를
사용한다. 다음은 보안 통신을 사용하는 클라이언트 명령의
예시이다.

```
ETCDCTL_API=3 etcdctl --endpoints 10.2.0.9:2379 \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  member list
```

### etcd 클러스터 접근 제한

보안 통신을 구성한 후에는, TLS 인증을 사용하여 etcd 클러스터에 대한 접근을
쿠버네티스 API 서버로만 제한한다.

예를 들어, CA `etcd.ca`가 신뢰하는 `k8sclient.key`와 `k8sclient.cert` 키 쌍이
있다고 하자. etcd가 TLS와 함께 `--client-cert-auth`로 구성되면,
시스템 CA 또는 `--trusted-ca-file` 플래그로 전달된 CA를 사용하여 클라이언트의 인증서를
검증한다. `--client-cert-auth=true`와 `--trusted-ca-file=etcd.ca` 플래그를
지정하면 `k8sclient.cert` 인증서를 가진 클라이언트로만
접근이 제한된다.

etcd가 올바르게 구성되면, 유효한 인증서를 가진 클라이언트만 etcd에
접근할 수 있다. 쿠버네티스 API 서버에 접근 권한을 부여하려면
`--etcd-certfile=k8sclient.cert`, `--etcd-keyfile=k8sclient.key`,
`--etcd-cafile=ca.cert` 플래그로 API 서버를 구성한다.

{{< note >}}
쿠버네티스에서는 etcd 인증을 지원할 계획이 없다.
{{< /note >}}

## 장애가 발생한 etcd 멤버 교체

etcd 클러스터는 일부 멤버의 장애를 허용하여 고가용성을 달성한다.
그러나 클러스터 전반의 상태를 개선하려면 장애가 발생한 멤버를 즉시
교체한다. 여러 멤버에 장애가 발생한 경우에는 하나씩 교체한다. 장애가 발생한
멤버를 교체하는 작업은 장애 멤버를 제거하는 단계와 새 멤버를 추가하는
단계, 두 단계로 이루어진다.

etcd는 내부적으로 고유한 멤버 ID를 사용하지만, 사람의 실수를 방지하기 위해
각 멤버에 고유한 이름을 사용하는 것을 권장한다. 예를 들어,
3개 멤버로 구성된 etcd 클러스터를 가정하자. URL은 `member1=http://10.0.0.1`,
`member2=http://10.0.0.2`, `member3=http://10.0.0.3`이다. `member1`에 장애가 발생하면,
`member4=http://10.0.0.4`로 교체한다.

1. 장애가 발생한 `member1`의 멤버 ID를 확인한다.

   ```shell
   etcdctl --endpoints=http://10.0.0.2,http://10.0.0.3 member list
   ```

   다음과 같은 메시지가 표시된다.

   ```console
   8211f1d0f64f3269, started, member1, http://10.0.0.1:2380, http://10.0.0.1:2379
   91bc3c398fb3c146, started, member2, http://10.0.0.2:2380, http://10.0.0.2:2379
   fd422379fda50e48, started, member3, http://10.0.0.3:2380, http://10.0.0.3:2379
   ```

1. 다음 중 하나를 수행한다.

   1. 각 쿠버네티스 API 서버가 모든 etcd 멤버와 통신하도록 구성된 경우,
      `--etcd-servers` 플래그에서 장애가 발생한 멤버를 제거한 다음
      각 쿠버네티스 API 서버를 재시작한다.
   1. 각 쿠버네티스 API 서버가 단일 etcd 멤버와 통신하는 경우,
      장애가 발생한 etcd와 통신하는 쿠버네티스 API 서버를
      중지한다.

1. 고장 난 노드의 etcd 서버를 중지한다. 쿠버네티스 API 서버 이외의
   다른 클라이언트가 etcd로 트래픽을 보내고 있을 수 있으므로,
   데이터 디렉터리에 쓰기가 일어나지 않도록 모든 트래픽을 중지하는 것이
   바람직하다.

1. 장애가 발생한 멤버를 제거한다.

   ```shell
   etcdctl member remove 8211f1d0f64f3269
   ```

   다음과 같은 메시지가 표시된다.

   ```console
   Removed member 8211f1d0f64f3269 from cluster
   ```

1. 새 멤버를 추가한다.

   ```shell
   etcdctl member add member4 --peer-urls=http://10.0.0.4:2380
   ```

   다음과 같은 메시지가 표시된다.

   ```console
   Member 2be1eb8f84b7f63e added to cluster ef37ad9dc622a7c4
   ```

1. IP가 `10.0.0.4`인 머신에서 새로 추가한 멤버를 시작한다.

   ```shell
   export ETCD_NAME="member4"
   export ETCD_INITIAL_CLUSTER="member2=http://10.0.0.2:2380,member3=http://10.0.0.3:2380,member4=http://10.0.0.4:2380"
   export ETCD_INITIAL_CLUSTER_STATE=existing
   etcd [flags]
   ```

1. 다음 중 하나를 수행한다.

   1. 각 쿠버네티스 API 서버가 모든 etcd 멤버와 통신하도록 구성된 경우,
      새로 추가한 멤버를 `--etcd-servers` 플래그에 추가한 다음
      각 쿠버네티스 API 서버를 재시작한다.
   1. 각 쿠버네티스 API 서버가 단일 etcd 멤버와 통신하는 경우,
      2단계에서 중지한 쿠버네티스 API 서버를 시작한다. 그런 다음
      중지했던 쿠버네티스 API 서버로 요청이 다시 라우팅되도록
      쿠버네티스 API 서버 클라이언트를 구성한다. 이 작업은 대개
      로드 밸런서를 구성하여 수행할 수 있다.

클러스터 재구성에 대한 자세한 내용은
[etcd 재구성 문서](https://etcd.io/docs/current/op-guide/runtime-configuration/#remove-a-member)를 참고한다.

## etcd 클러스터 백업 {#backing-up-an-etcd-cluster}

모든 쿠버네티스 오브젝트는 etcd에 저장된다. etcd 클러스터 데이터를 주기적으로
백업하는 것은 모든 컨트롤 플레인 노드가 손실되는 것과 같은 재해 상황에서
쿠버네티스 클러스터를 복구하는 데 중요하다. 스냅샷 파일에는
쿠버네티스의 모든 상태와 중요한 정보가 담겨 있다. 민감한 쿠버네티스
데이터를 안전하게 보호하려면 스냅샷 파일을 암호화한다.

etcd 클러스터는 etcd 자체 스냅샷과 볼륨 스냅샷, 두 가지 방법으로
백업할 수 있다.

### 자체(built-in) 스냅샷

etcd는 자체 스냅샷을 지원한다. 스냅샷은 실행 중인 멤버에서
`etcdctl snapshot save` 명령으로 만들거나, 현재 etcd 프로세스가
사용하지 않는 etcd
[데이터 디렉터리](https://etcd.io/docs/current/op-guide/configuration/#--data-dir)에서
`member/snap/db` 파일을 복사하여 만들 수 있다. 스냅샷을 생성해도
멤버의 성능에는 영향을 주지 않는다.

다음은 `$ENDPOINT`가 제공하는 키 공간의 스냅샷을 `snapshot.db` 파일로
만드는 예시이다.

```shell
ETCDCTL_API=3 etcdctl --endpoints $ENDPOINT snapshot save snapshot.db
```

스냅샷을 검증한다.

{{< tabs name="etcd_verify_snapshot" >}}
{{% tab name="etcdutl 사용" %}}
   다음은 `etcdutl` 도구를 사용하여 스냅샷을 검증하는 예시이다.

   ```shell
   etcdutl --write-out=table snapshot status snapshot.db 
   ```

   다음과 비슷한 출력이 생성된다.

   ```console
   +----------+----------+------------+------------+
   |   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
   +----------+----------+------------+------------+
   | fe01cf57 |       10 |          7 | 2.1 MB     |
   +----------+----------+------------+------------+
   ```

{{% /tab %}}
{{% tab name="etcdctl 사용(사용 중단됨)" %}}

   {{< note >}}
   `etcdctl snapshot status`는 etcd v3.5.x부터 **사용 중단**(deprecated)되었으며, etcd v3.6에서 제거될 예정이다.
   대신 [`etcdutl`](https://github.com/etcd-io/etcd/blob/main/etcdutl/README.md)을 사용하는 것을 권장한다.
   {{< /note >}}

   다음은 `etcdctl` 도구를 사용하여 스냅샷을 검증하는 예시이다.

   ```shell
   export ETCDCTL_API=3
   etcdctl --write-out=table snapshot status snapshot.db
   ```

   다음과 비슷한 출력이 생성된다.

   ```console
   Deprecated: Use `etcdutl snapshot status` instead.

   +----------+----------+------------+------------+
   |   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
   +----------+----------+------------+------------+
   | fe01cf57 |       10 |          7 | 2.1 MB     |
   +----------+----------+------------+------------+
   ```


{{% /tab %}}
{{< /tabs >}}

### 볼륨 스냅샷

Amazon Elastic Block Store와 같이 백업을 지원하는 스토리지 볼륨에서 etcd가
실행 중이라면, 스토리지 볼륨의 스냅샷을 생성하여 etcd 데이터를
백업한다.

### etcdctl 옵션을 사용한 스냅샷

etcdctl이 제공하는 다양한 옵션을 사용하여 스냅샷을 만들 수도 있다. 예를 들어, 다음 명령은

```shell
ETCDCTL_API=3 etcdctl -h 
``` 

etcdctl에서 사용할 수 있는 다양한 옵션을 나열한다. 예를 들어, 다음과 같이 엔드포인트, 인증서, 키를
지정하여 스냅샷을 만들 수 있다.

```shell
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=<trusted-ca-file> --cert=<cert-file> --key=<key-file> \
  snapshot save <backup-file-location>
```
여기서 `trusted-ca-file`, `cert-file`, `key-file`은 etcd 파드의 상세 정보(description)에서 확인할 수 있다.

## etcd 클러스터 스케일 아웃

etcd 클러스터를 스케일 아웃하면 성능을 희생하는 대신 가용성이 높아진다.
스케일링한다고 해서 클러스터의 성능이나 처리 능력이 높아지지는 않는다. 일반적인 규칙은
etcd 클러스터를 스케일 아웃하거나 스케일 인하지 않는 것이다. etcd 클러스터에
오토 스케일링 그룹을 구성하지 않는다. 공식적으로 지원하는 모든 규모의
프로덕션 쿠버네티스 클러스터에서는 항상 5개 멤버로 구성된 정적 etcd 클러스터를
실행할 것을 강력히 권장한다.

더 높은 안정성이 필요하다면, 3개 멤버 클러스터를 5개 멤버 클러스터로
업그레이드하는 것이 합리적인 스케일링이다. 기존 클러스터에 멤버를 추가하는 방법은
[etcd 재구성 문서](https://etcd.io/docs/current/op-guide/runtime-configuration/#remove-a-member)를
참고한다.

## etcd 클러스터 복원 {#restoring-an-etcd-cluster}

{{< caution >}}
클러스터에서 API 서버가 실행 중이라면, etcd 인스턴스 복원을 시도해서는
안 된다. 대신 다음 단계에 따라 etcd를 복원한다.

- *모든* API 서버 인스턴스 중지
- 모든 etcd 인스턴스의 상태 복원
- 모든 API 서버 인스턴스 재시작

또한 쿠버네티스 프로젝트는 쿠버네티스 컴포넌트(`kube-scheduler`,
`kube-controller-manager`, `kubelet`)가 오래된 데이터에 의존하지 않도록 이들을
재시작할 것을 권장한다. 실제로 복원에는 약간의 시간이 걸린다. 복원하는
동안 중요한 컴포넌트는 리더 락(lock)을 잃고 스스로 재시작한다.
{{< /caution >}}

etcd는 [주(major).부(minor)](https://semver.org/) 버전의 etcd 프로세스에서
만든 스냅샷으로부터의 복원을 지원한다. 패치 버전이 다른
etcd의 스냅샷으로 복원하는 것도 지원한다. 복원 작업은 장애가 발생한 클러스터의
데이터를 복구하는 데 사용한다.

복원 작업을 시작하기 전에 스냅샷 파일이 있어야 한다. 스냅샷 파일은
이전 백업 작업에서 만든 스냅샷 파일이거나, 남아 있는
[데이터 디렉터리](https://etcd.io/docs/current/op-guide/configuration/#--data-dir)의 스냅샷 파일일 수 있다.

{{< tabs name="etcd_restore" >}}
{{% tab name="etcdutl 사용" %}}
   [`etcdutl`](https://github.com/etcd-io/etcd/blob/main/etcdutl/README.md)을 사용하여 클러스터를 복원할 때는
   `--data-dir` 옵션으로 클러스터를 복원할 폴더를 지정한다.

   ```shell
   etcdutl --data-dir <data-dir-location> snapshot restore snapshot.db
   ```
   여기서 `<data-dir-location>`은 복원 과정에서 생성될 디렉터리이다.

{{% /tab %}}
{{% tab name="etcdctl 사용(사용 중단됨)" %}}

   {{< note >}}
   복원에 `etcdctl`을 사용하는 방식은 etcd v3.5.x부터 **사용 중단**(deprecated)되었으며, etcd v3.6에서 제거될 예정이다.
   대신 [`etcdutl`](https://github.com/etcd-io/etcd/blob/main/etcdutl/README.md)을 사용하는 것을 권장한다.
   {{< /note >}}

   다음은 `etcdctl` 도구를 사용하여 복원 작업을 수행하는 예시이다.

   ```shell
   export ETCDCTL_API=3
   etcdctl --data-dir <data-dir-location> snapshot restore snapshot.db
   ```

{{% /tab %}}
{{< /tabs >}}

`<data-dir-location>`이 이전과 같은 폴더라면, 클러스터를 복원하기 전에 해당 폴더를 삭제하고 etcd 프로세스를 중지한다.
그렇지 않다면, 복원 후 etcd가 새 데이터 디렉터리를 사용하도록 etcd 구성을 변경하고 etcd 프로세스를 재시작한다.
먼저 `/etc/kubernetes/manifests/etcd.yaml`에서 `name: etcd-data`의 `volumes.hostPath.path`를 `<data-dir-location>`으로 변경한 다음,
`kubectl -n kube-system delete pod <name-of-etcd-pod>` 또는 `systemctl restart kubelet.service`(또는 둘 다)를 실행한다.
kubeadm이 관리하는 클러스터에서는 `kubeadm-config` 컨피그맵(ConfigMap)의 `etcd.local.dataDir`도 `<data-dir-location>`으로 설정한다
([kubeadm 클러스터 재구성하기](/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure/#updating-the-clusterconfiguration) 참고).
이 값이 여전히 이전 디렉터리를 가리키면, 다음 `kubeadm upgrade` 실행 시 그 디렉터리를 사용하는 etcd 매니페스트가 작성된다.

스냅샷 파일에서 클러스터를 복원하는 방법에 대한 자세한 내용과 예시는
[etcd 재해 복구 문서](https://etcd.io/docs/current/op-guide/recovery/#restoring-a-cluster)를 참고한다.

복원된 클러스터의 접근 URL이 이전 클러스터와 달라졌다면, 쿠버네티스 API 서버도
그에 맞게 재구성해야 한다. 이 경우
`--etcd-servers=$OLD_ETCD_CLUSTER` 플래그 대신
`--etcd-servers=$NEW_ETCD_CLUSTER` 플래그를 사용하여 쿠버네티스 API 서버를 재시작한다.
`$NEW_ETCD_CLUSTER`와 `$OLD_ETCD_CLUSTER`는 각각의 IP 주소로
바꾼다. etcd 클러스터 앞에 로드 밸런서를
사용하는 경우에는 대신 로드 밸런서를 업데이트해야 할
수도 있다.

etcd 멤버의 과반수에 영구적인 장애가 발생하면, etcd 클러스터는 장애가 발생한
것으로 간주된다. 이 경우 쿠버네티스는 현재 상태를 변경할 수
없다. 이미 스케줄링된 파드는 계속 실행될 수 있지만, 새로운 파드는
스케줄링할 수 없다. 이런 경우에는 etcd 클러스터를 복구하고, 필요하다면
쿠버네티스 API 서버를 재구성하여 문제를 해결한다.


## etcd 클러스터 업그레이드

{{< caution >}}
업그레이드를 시작하기 전에 먼저 etcd 클러스터를 백업한다.
{{< /caution >}}

etcd 업그레이드에 대한 자세한 내용은 [etcd 업그레이드](https://etcd.io/docs/latest/upgrades/) 문서를 참고한다.

## etcd에서 스트리밍 읽기

{{< feature-state feature_gate_name="EtcdRangeStream" >}}

`EtcdRangeStream` 기능 게이트가 활성화되어 있고 etcd v3.7 이상을 사용하면, API 서버는
etcd에서 큰 컬렉션을 페이지 단위가 아닌 스트림으로 읽으므로, 양쪽의 최대
메모리 사용량이 줄어든다. 백엔드가 `RangeStream` RPC를 구현하지 않은 경우,
API 서버는 gRPC `Unimplemented` 응답을 감지하고 페이지 단위 읽기로 대체한다.
사용 중인 etcd 호환 백엔드나 프록시가 문제없이 대체되지 않는다면,
`--feature-gates=EtcdRangeStream=false`로 기능 게이트를 비활성화한다.

{{< note >}}
스트리밍 읽기는 `etcd_request_duration_seconds` 메트릭에
`operation="listStream"`으로 기록된다. `operation="list"`와 일치하는
대시보드나 알림이 있다면 업데이트한다.
{{< /note >}}

## etcd 클러스터 유지 관리

etcd 유지 관리에 대한 자세한 내용은 [etcd 유지 관리](https://etcd.io/docs/latest/op-guide/maintenance/) 문서를 참고한다.

### 클러스터 조각 모음

{{% thirdparty-content single="true" %}}

조각 모음은 비용이 많이 드는 작업이므로 가능한 한 드물게 실행해야
한다. 한편으로는 모든 etcd 멤버가
스토리지 쿼터를 초과하지 않도록 하는 것도 필요하다. 쿠버네티스 프로젝트는
조각 모음을 수행할 때 [etcd-defrag](https://github.com/ahrtr/etcd-defrag)와 같은 도구를 사용할 것을 권장한다.

조각 모음이 정기적으로 수행되도록 조각 모음 도구를 쿠버네티스 크론잡(CronJob)으로
실행할 수도 있다. 자세한 내용은 [`etcd-defrag-cronjob.yaml`](https://github.com/ahrtr/etcd-defrag/blob/main/doc/etcd-defrag-cronjob.yaml)을
참고한다.
