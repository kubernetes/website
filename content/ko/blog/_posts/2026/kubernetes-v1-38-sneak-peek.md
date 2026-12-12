---
layout: blog
title: '쿠버네티스 v1.38 미리 보기'
date: 2026-11-23T08:00:00-08:00
slug: kubernetes-v1-38-sneak-peek
author: >
  Aaron Braundmeier,
  Arsh Sharma,
  Kirti Goyal,
  Omar Nasser,
  Sayan Chowdhury,
  Urvashi Choubey
translator: >
  [Jaehan Byun(Supergate)](https://github.com/jaehanbyun)
---

쿠버네티스 v1.38 릴리스 날짜가 가까워지면서, 프로젝트가 발전하고 성숙해짐에 따라,
프로젝트의 전반적인 건전성을 위해 일부 기능이 사용 중단(deprecated)되거나, 제거되거나, 더 나은 기능으로 대체될 수 있습니다.
이 블로그 글에서는 쿠버네티스 v1.38 릴리스에 계획된 변경 사항 가운데, 쿠버네티스 환경을
계속 유지 관리하고 최신 변경 사항을 따라가는 데 알아 두어야 한다고 릴리스 팀이
판단한 내용을 정리했습니다. 아래 정보는 v1.38 릴리스의 현재 상태를 기준으로 하며,
실제 릴리스 날짜 전에 변경될 수 있습니다.

## 쿠버네티스 v1.38에서 사용 중단 및 제거되는 기능

### kubectl: 웹소켓(WebSocket) 비활성화(opt-out) 환경 변수 제거

`kubectl`은 v1.30부터 `kubectl exec`, `attach`, `cp`에, v1.31부터 `kubectl port-forward`에
SPDY 대신 웹소켓을 기본으로 사용해 왔습니다. `KUBECTL_REMOTE_COMMAND_WEBSOCKETS`와
`KUBECTL_PORT_FORWARD_WEBSOCKETS` 환경 변수를 사용하면 이 동작을 끌 수 있습니다.
이러한 변수들은 v1.38에서 제거될 예정입니다. 이후 `kubectl`은 항상 웹소켓을 먼저 시도하고, 필요한 경우
SPDY로 폴백(fallback)합니다(현재 기본 동작과 같습니다). 스크립트나 CI 환경에서
이 환경 변수 중 하나라도 설정하고 있다면, 더 이상 아무런 효과가 없으므로
제거해도 됩니다.

자세한 내용은
[KEP-4006: SPDY에서 웹소켓으로 전환](https://kubernetes.dev/resources/keps/4006)을 참고합니다.

### kubectl: kuberc 자격 증명 플러그인 허용 목록 항목에서 `name` 제거

`kuberc` 파일은 kubectl 사용자 환경 설정을 kubeconfig의 클러스터 자격 증명과 분리해서 관리하며,
여기에는 `kubectl`이 실행할 수 있는 자격 증명 플러그인의 허용 목록(allowlist)도 포함됩니다.
베타 `kubectl.config.k8s.io/v1beta1` API에서는 허용 목록 항목에 `command`의 별칭으로
`name`을 사용할 수 있습니다. `command`가 아닌 `name` 필드는 v1.36부터 사용 중단되었습니다.

`kuberc`가 v1.38에서 스테이블(stable)로 승격될 것으로 예상됨에 따라, 새로운 `kubectl.config.k8s.io/v1` API에는
`name`이 포함되지 않습니다. 허용 목록 항목 중 `name`을 사용하는 것이 있다면, 지금 바로 `command`로 바꾸어야 합니다.

자세한 내용은
[KEP-3104: kubectl 사용자 환경 설정을 클러스터 구성과 분리](https://kubernetes.dev/resources/keps/3104)를 참고합니다.

## 진행 중인 주요 변경 사항

### 향후 cgroup v1 지원 제거 {#cgroup-v1-support}

cgroup v1 지원은 단계적으로 중단되고 있습니다. v1.35부터 kubelet 구성에서 `failCgroupV1: false`를 설정하지 않으면
cgroup v1을 사용하는 노드에서 kubelet이 시작되지 않습니다. 이 옵션은 v1.38에서도 계속 사용할 수 있지만,
cgroup v1 지원은 향후 릴리스에서 제거될 예정이므로 단기적인 해결책으로만 사용해야 합니다.
아직 준비하지 않았다면,
[cgroup v2](/docs/concepts/architecture/cgroups/)로 마이그레이션할 계획을 세우시기 바랍니다.

자세한 내용은
[KEP-5573: cgroup v1 지원 제거](https://kubernetes.dev/resources/keps/5573)를 참고합니다.

### 어드미션 웹훅이 더 이상 인증 및 인가 리뷰 요청을 받지 않음 {#webhook-virtual-resources}

v1.37부터 `ExcludeAdmissionWebhookVirtualResources` 기능 게이트(feature gate)가 기본적으로 활성화되어 있습니다.
이 기능 게이트가 켜져 있으면, 유효성 검사(validating) 및 변형(mutating) 어드미션 웹훅은 토큰리뷰(TokenReview),
셀프서브젝트리뷰(SelfSubjectReview), 서브젝트액세스리뷰(SubjectAccessReview), 셀프서브젝트액세스리뷰(SelfSubjectAccessReview),
로컬서브젝트액세스리뷰(LocalSubjectAccessReview), SelfSubjectRulesReview에 대한 (가상) 쓰기 요청을 더 이상 받지 않습니다.
규칙에 이 리소스 중 하나를 지정한 웹훅 구성을 생성하거나 업데이트하면 사용 중단 경고가 반환되며,
API 서버는 시작할 때 영향을 받는 기존 구성을 로그로 남깁니다.

이러한 요청을 웹훅으로 확인하고 있다면 당분간 이 기능 게이트를 끌 수 있지만,
이 기능이 스테이블로 승격되면 게이트가 활성화 상태로 고정될 예정이라는 점에 유의해야 합니다.

자세한 내용은
[KEP-5793: 매니페스트 기반 어드미션 제어 구성](https://kubernetes.dev/resources/keps/5793)을 참고합니다.

## 쿠버네티스 v1.38의 호환성을 깨는 변경 사항

### 컨테이너 런타임이 cgroup 드라이버를 보고해야 함 {#cgroup-driver-from-cri}

v1.37 및 지원되는 이전 릴리스의 kubelet은 cgroup 드라이버를 구성하는 레거시 메커니즘을
제공합니다. 최신 방식은 CRI `RuntimeConfig` RPC를 이용하는 것으로, 이 RPC는 컨테이너 런타임이 사용을 권장하는
cgroup 드라이버를 보고합니다. v1.38에서 kubelet은 기본적으로 레거시 구성 메커니즘을
허용하지 않습니다. 이 메커니즘은 사용 중단되며, 명시적으로 다시 활성화하지 않는 한 사용할 수 없습니다.
그 결과, v1.38 노드에서는 사실상 kubelet이 시작되기 **전에** 컨테이너 런타임이 실행 중이어야
합니다(예상되는 cgroup 드라이버를 조회해야 하기 때문입니다). kubelet이 재시도한 후에도
런타임에서 cgroup 드라이버를 가져오지 못하면, 노드를 등록하기도 전에
오류를 내며 종료됩니다.

다가오는 이번 릴리스에서는 kubelet 구성 파일의 `cgroupDriver` 필드가
사용 중단될 예정입니다. 단순히 이 필드의 사용이 중단되는 데 그치지 않고, (임시)
`LegacyCgroupDriverFallback` 기능 게이트를 켜서 레거시 메커니즘을 다시 활성화하지 않는 한, kubelet은
이 필드를 아예 거부합니다. kubeadm 도구도 더 이상 기본적으로 `cgroupDriver`를
`systemd`로 설정하지 않으며, 런타임이 해당 RPC를 지원하지 않으면 사전 검사(preflight check)에서 오류를
보고합니다. 노드 중 일부가 호환되지 않는 구버전 컨테이너 런타임을 실행하고 있다면,
공식 v1.38 릴리스 노트의 업그레이드 안내를 따라야 합니다.

자세한 내용은
[KEP-4033: CRI를 통한 cgroup 드라이버 탐색](https://kubernetes.dev/resources/keps/4033)과
[kubernetes/kubernetes#136731](https://github.com/kubernetes/kubernetes/pull/136731)을 참고합니다.

### 파드 수준 리소스: `LimitedSwap` 노드에서의 스왑 동작 변경 {#pod-level-resources-swap}

cgroup v2를 사용하고 `LimitedSwap`으로 구성된 리눅스 노드에서 파드 수준 리소스를 사용한다면,
v1.38의 kubelet은 파드 수준 메모리 설정을 기준으로 스왑 한도(limit)를 적용하기 시작합니다.
즉, 파드 수준 메모리 요청(request)이 메모리 한도와 같은 파드는, 컨테이너가 한도보다 낮은
메모리 요청을 설정하더라도 파드 자체는 물론 그 안의 모든 컨테이너가 스왑을 전혀 사용할 수 없습니다.
업그레이드하기 전에 스왑에 의존하는 워크로드가 있는지 확인하고,
자세한 권장 사항은 v1.38 공식 릴리스 노트를 꼭 읽어 보시기 바랍니다.

자세한 내용은
[KEP-2837: 파드 수준 리소스 명세](https://kubernetes.dev/resources/keps/2837)를 참고합니다.

## 쿠버네티스 v1.38의 주요 개선 사항

다음 개선 사항은 다가오는 v1.38 릴리스에 포함될 가능성이 높습니다. 다만
확정된 사항은 아니며, 릴리스 내용은 변경될 수 있습니다.

### kubectl 사용자 환경 설정(kuberc)의 스테이블 승격 {#kuberc}

별칭, 기본 옵션, 자격 증명 플러그인 정책과 같은 사용자 환경 설정을 위한 별도의 kubectl 구성 파일인
kuberc는 v1.38에서 스테이블로 승격될 것으로 예상됩니다.

자세한 내용은 [Kubectl 사용자 환경 설정(kuberc)](/docs/reference/kubectl/kuberc/)을 읽거나
[KEP-3104: kubectl 사용자 환경 설정을 클러스터 구성과 분리](https://kubernetes.dev/resources/keps/3104)를 참고합니다.

### 파드 수준 리소스의 스테이블 승격 {#pod-level-resources}

파드 전체에 대한 CPU, 메모리, hugepages 요청과 한도를 설정할 수 있게 해 주는
파드 수준 리소스는 v1.38에서 스테이블로 승격될 것으로 예상됩니다. `LimitedSwap`을 사용하는 리눅스 노드를 운영한다면,
업그레이드하기 전에 위의 [스왑 동작 변경](#pod-level-resources-swap) 내용을 확인하시기 바랍니다.

자세한 내용은
[파드 수준 CPU 및 메모리 리소스 할당](/docs/tasks/configure-pod-container/assign-pod-level-resources/)
문서를 읽거나
[KEP-2837: 파드 수준 리소스 명세](https://kubernetes.dev/resources/keps/2837)를 참고합니다.

### 분할 가능한 장치에 대한 DRA 지원의 스테이블 승격 {#dra-partitionable-devices}

분할 가능한 장치(partitionable device)를 사용하면
[동적 리소스 할당](/docs/concepts/resource-management/dynamic-resource-allocation/)(DRA)
드라이버가 GPU와 같은 장치를 장치 전체로도, 더 작은 파티션 단위로도 노출할 수 있으며, 스케줄러는
물리 장치에 들어맞는 조합만 할당합니다. 이 기능은 v1.38에서 스테이블로
승격될 것으로 예상되며, 그에 따라 `DRAPartitionableDevices` 기능 게이트는 활성화 상태로 고정됩니다.

자세한 내용은
[분할 가능한 장치](/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#partitionable-devices)
문서를 읽거나
[KEP-4815: DRA: 분할 가능한 장치 지원 추가](https://kubernetes.dev/resources/keps/4815)를 참고합니다.

### EvictionRequest API(알파) {#eviction-request-api}

파드를 축출(eviction)하는 일은 단순히 파드를 종료하는 것만큼 간단하지 않을 때가 있습니다. 일부 애플리케이션은
데이터 마이그레이션이나 정리와 같은 중요한 작업을 수행하는 중일 수 있으며, 준비할 시간을 주지 않고
종료하면 중단(disruption)이 발생할 수 있습니다.

EvictionRequest API는 파드를 좀 더 조율된 방식으로 축출할 수 있게 해 줍니다. 이 API를 사용하면 애플리케이션과
컨트롤러는 파드가 축출되기 전에 준비할 시간을 가질 수 있습니다. 예를 들어, 노드를 드레인해야 하거나
파드를 다른 노드로 옮겨야 할 때, 컨트롤러는 EvictionRequest를 생성하여
해당 파드를 축출해야 한다는 신호를 보낼 수 있습니다.

축출 요청 컨트롤러는 파드에 구성된 응답자(responder)와 함께 축출 과정을 조율합니다. 이러한
응답자는 파드가 종료되기 전에 진행 중인 작업 완료, 리소스 정리,
데이터 마이그레이션과 같은 애플리케이션별 작업을 수행할 수 있습니다.

사용자 정의 응답자가 없거나 응답자가 축출 과정을 끝내지 못하면, 쿠버네티스는
기존의 API를 이용한 축출(API-initiated eviction) 메커니즘으로 폴백할 수 있으며, 이 메커니즘은 여전히
PodDisruptionBudget(PDB)을 준수합니다. EvictionRequest API는 PDB를 대체하지 않습니다. 이 API는
애플리케이션이 축출 과정에 참여할 기회를 제공합니다.

이 기능은 알파 단계이므로, `EvictionRequestAPI` 기능 게이트와
관련 알파 API 그룹을 **모두** 활성화해야 합니다. 정확히 무엇이 필요한지는 v1.38 릴리스 노트와 문서가
공개되면 확인하시기 바랍니다.

자세한 내용은 [KEP-4563: EvictionRequest API](https://kubernetes.dev/resources/keps/4563)를 참고합니다.

## 더 알고 싶으신가요?

새로운 기능과 사용 중단 사항은 쿠버네티스 릴리스 노트에서도 발표됩니다.
[쿠버네티스 v1.38](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)의 새로운 기능은
해당 릴리스의 CHANGELOG를 통해 공식적으로 발표될 예정입니다.

쿠버네티스 v1.38 릴리스는 **2026년 12월 16일 수요일**로 예정되어 있습니다. 앞으로의 소식을 기대해 주세요!

각 릴리스의 변경 사항 발표는 다음 릴리스 노트에서 확인할 수 있습니다.

- [쿠버네티스 v1.37](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.37.md)
- [쿠버네티스 v1.36](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.36.md)
- [쿠버네티스 v1.35](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.35.md)

## 참여 방법

쿠버네티스에 참여하는 가장 쉬운 방법은 관심 분야에 맞는 여러
[특별 관심 그룹(Special Interest Group)](https://kubernetes.dev/community/community-groups/sigs/)(SIG) 중
하나에 가입하는 것입니다.

어디서부터 시작해야 할지 모르겠다면, 매월 열리는
[신규 기여자 오리엔테이션](https://www.kubernetes.dev/docs/orientation/)에 참여해 보세요. 이 오리엔테이션에서는
프로젝트가 어떻게 구성되어 있는지 소개하고, 프로젝트에 처음 기여하는 방법을
안내해 드립니다.

- [쿠버네티스 기여자](https://www.kubernetes.dev/docs/guide/)가 되는 방법을 자세히 알아봅니다.
- [블로그](https://kubernetes.io/blog/)에서 쿠버네티스 최신 소식을 읽습니다.
- [Slack](https://slack.k8s.io/)에 참여합니다.
- 쿠버네티스를 [X](https://x.com/kubernetesio)에서 팔로우합니다.
- 쿠버네티스를 [LinkedIn](https://www.linkedin.com/company/kubernetes/)에서 팔로우합니다.
- 쿠버네티스를 [Bluesky](https://bsky.app/profile/kubernetes.io)에서 팔로우하고 최신 소식을 확인합니다.
- [Discuss](https://discuss.kubernetes.io/)에서 커뮤니티 토론에 참여합니다.
- 질문을 올리거나 다른 사람의 질문에 답변하려면
  [Stack Overflow](https://stackoverflow.com/questions/tagged/kubernetes)를 이용합니다.
- 여러분의 [쿠버네티스 최종 사용자 사례](https://www.cncf.io/case-studies/)를 공유합니다.
- [쿠버네티스 릴리스 팀](https://github.com/kubernetes/sig-release/tree/master/release-team)에 대해 더 알아봅니다.
