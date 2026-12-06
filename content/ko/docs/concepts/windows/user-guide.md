---
# reviewers:
# - jayunit100
# - jsturtevant
# - marosset
title: 쿠버네티스에서 윈도우 컨테이너 실행을 위한 가이드
content_type: tutorial
weight: 75
---

<!-- overview -->

이 페이지에서는 쿠버네티스를 사용해 윈도우 컨테이너를 실행하는 몇 가지 단계를
차례로 안내한다.
또한 쿠버네티스의 일부 윈도우 관련 기능을 중점적으로 설명한다.

쿠버네티스에서 서비스와 워크로드를 생성하고 배포하는 방식은
리눅스 컨테이너와 윈도우 컨테이너에서 거의 동일하다는 점에 유의한다.
클러스터와 상호 작용하는 [kubectl 명령](/docs/reference/kubectl/)도 동일하다.
이 페이지의 예시는 윈도우 컨테이너를 빠르게 시작할 수 있도록 돕는다.


<!-- body -->

## 목표

윈도우 노드에서 윈도우 컨테이너를 실행하는 예시 디플로이먼트(Deployment)를 구성한다.

## {{% heading "prerequisites" %}}

윈도우 서버를 실행하는 워커 노드가 포함된 쿠버네티스 클러스터에
이미 접근할 수 있어야 한다.


## 시작하기: 윈도우 워크로드 배포하기

아래 예시 YAML 파일은 윈도우 컨테이너 안에서 실행되는 간단한 웹서버 애플리케이션을 배포한다.

아래 내용으로 `win-webserver.yaml`이라는 매니페스트를 생성한다.

```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: win-webserver
  labels:
    app: win-webserver
spec:
  ports:
    # 이 서비스가 서비스를 제공할 포트
    - port: 80
      targetPort: 80
  selector:
    app: win-webserver
  type: NodePort
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: win-webserver
  name: win-webserver
spec:
  replicas: 2
  selector:
    matchLabels:
      app: win-webserver
  template:
    metadata:
      labels:
        app: win-webserver
      name: win-webserver
    spec:
     containers:
      - name: windowswebserver
        image: mcr.microsoft.com/windows/servercore:ltsc2019
        command:
        - powershell.exe
        - -command
        - "<#code used from https://gist.github.com/19WAS85/5424431#> ; $$listener = New-Object System.Net.HttpListener ; $$listener.Prefixes.Add('http://*:80/') ; $$listener.Start() ; $$callerCounts = @{} ; Write-Host('Listening at http://*:80/') ; while ($$listener.IsListening) { ;$$context = $$listener.GetContext() ;$$requestUrl = $$context.Request.Url ;$$clientIP = $$context.Request.RemoteEndPoint.Address ;$$response = $$context.Response ;Write-Host '' ;Write-Host('> {0}' -f $$requestUrl) ;  ;$$count = 1 ;$$k=$$callerCounts.Get_Item($$clientIP) ;if ($$k -ne $$null) { $$count += $$k } ;$$callerCounts.Set_Item($$clientIP, $$count) ;$$ip=(Get-NetAdapter | Get-NetIpAddress); $$header='<html><body><H1>Windows Container Web Server</H1>' ;$$callerCountsString='' ;$$callerCounts.Keys | % { $$callerCountsString+='<p>IP {0} callerCount {1} ' -f $$ip[1].IPAddress,$$callerCounts.Item($$_) } ;$$footer='</body></html>' ;$$content='{0}{1}{2}' -f $$header,$$callerCountsString,$$footer ;Write-Output $$content ;$$buffer = [System.Text.Encoding]::UTF8.GetBytes($$content) ;$$response.ContentLength64 = $$buffer.Length ;$$response.OutputStream.Write($$buffer, 0, $$buffer.Length) ;$$response.Close() ;$$responseStatus = $$response.StatusCode ;Write-Host('< {0}' -f $$responseStatus)  } ; "
     nodeSelector:
      kubernetes.io/os: windows
```

{{< note >}}
포트 매핑도 지원하지만, 이 예시에서는 간결성을 위해
컨테이너 포트 80을 서비스로 직접 노출한다.
{{< /note >}}

1. 모든 노드가 건강한지 확인한다.

    ```bash
    kubectl get nodes
    ```

1. 서비스를 배포하고 파드 갱신을 지켜보자.

    ```bash
    kubectl apply -f win-webserver.yaml
    kubectl get pods -o wide -w
    ```

    서비스가 정상적으로 배포되면 두 파드 모두 Ready 상태로 표시된다. 상태 확인을 마치려면 Ctrl+C를 누른다.

1. 이 디플로이먼트가 성공적인지 확인한다. 다음을 검토하자.

    * 리눅스 컨트롤 플레인 노드에서 `kubectl get pods`를 실행해 여러 파드가 조회되는지 확인한다.
    * 네트워크를 통한 노드에서 파드로의 통신이 되는지 확인하려면, 리눅스 컨트롤 플레인 노드에서 `curl`을
      파드 IP 주소의 80 포트로 실행하여 웹 서버 응답을 확인한다.
    * `kubectl exec`로 파드 간에 `ping`을 실행하고,
      윈도우 노드가 둘 이상이면 서로 다른 노드의 파드 간 통신도 확인한다.
    * 서비스에서 파드로의 통신은 리눅스 컨트롤 플레인 노드와 각 파드에서
      `kubectl get services`로 확인한 서비스의 가상 IP 주소에 `curl` 요청을 보내 확인한다.
    * 서비스 검색(discovery)이 되는지 확인하려면, 쿠버네티스 [기본 DNS 접미사](/docs/concepts/services-networking/dns-pod-service/#서비스)와 서비스 이름으로 `curl`을 실행한다.
    * 인바운드 연결이 되는지 확인하려면, 클러스터 외부 장비나 리눅스 컨트롤 플레인 노드에서 NodePort로 `curl`을 실행한다.
    * 아웃바운드 연결이 되는지 확인하려면, `kubectl exec`를 이용해서 파드에서 외부 IP 주소로 `curl`을 실행한다.

{{< note >}}
윈도우 컨테이너 호스트는 현재 윈도우 네트워킹 스택의 플랫폼 제한으로 인해, 그 안에서 스케줄링하는 서비스의 IP 주소로 접근할 수 없다.
윈도우 파드만 서비스 IP 주소로 접근할 수 있다.
{{< /note >}}

## 옵저버빌리티(observability) {#가시성}

### 워크로드 로그 수집하기 {#워크로드에서-로그-캡쳐하기}

로그는 옵저버빌리티의 중요한 요소로, 워크로드가 어떻게 동작하는지 파악하고
문제의 원인을 찾는 데 도움이 된다.
윈도우 컨테이너, 그리고 윈도우 컨테이너 내의 워크로드는 리눅스 컨테이너와는 다르게 동작하기 때문에,
사용자가 로그를 수집하기 어려웠고 이로 인해 운영 가시성이 제한되어 왔다.
예를 들어 윈도우 워크로드는 일반적으로 ETW(Event Tracing for Windows)에 로그를 기록하거나
애플리케이션 이벤트 로그에 항목을 남기도록 구성한다.
윈도우 컨테이너에 구성된 로그 소스를 모니터링할 때는 Microsoft의 오픈 소스 도구인
[LogMonitor](https://github.com/microsoft/windows-container-tools/tree/master/LogMonitor) 사용을 권장한다.
LogMonitor는 이벤트 로그, ETW 공급자, 사용자 정의 애플리케이션 로그를 모니터링하고
로그를 표준 출력(STDOUT)으로 보내 `kubectl logs <pod>`로 확인할 수 있게 한다.

LogMonitor GitHub 페이지의 안내에 따라 LogMonitor의 바이너리와 구성 파일을 모든 컨테이너에 복사하고,
LogMonitor가 로그를 표준 출력으로 보낼 수 있도록 필요한 엔트리포인트를 추가한다.

## 컨테이너 사용자 구성하기

### 설정 가능한 컨테이너 username 사용하기

윈도우 컨테이너는 이미지 기본값과는 다른 username으로
엔트리포인트와 프로세스를 실행하도록 설정할 수 있다.
[여기](/docs/tasks/configure-pod-container/configure-runasusername/)에서 이에 대해 추가적으로 배울 수 있다.

### 그룹 매니지드 서비스 어카운트를 이용하여 워크로드 신원 관리하기

윈도우 컨테이너 워크로드는 그룹 매니지드 서비스 어카운트(GMSA, Group Managed Service Account)를 이용하여 구성할 수 있다.
그룹 매니지드 서비스 어카운트는 액티브 디렉터리 계정의 한 종류로, 암호를 자동으로 관리하고
서비스 주체 이름(SPN) 관리를 간소화하며 여러 서버에 걸쳐 관리 작업을 다른 관리자에게 위임할 수 있다.
GMSA를 사용하도록 구성한 컨테이너는 해당 계정의 자격으로 외부 액티브 디렉터리 도메인의 리소스에 접근할 수 있다.
윈도우 컨테이너를 위한 GMSA를 이용하고 구성하는 방법은 [여기](/docs/tasks/configure-pod-container/configure-gmsa/)에서 알아보자.

## 테인트(Taint)와 톨러레이션(Toleration)

사용자는 리눅스와 윈도우 워크로드를 각각의 운영 체제에 맞는 노드에 스케줄링하기 위해
{{< glossary_tooltip text="테인트" term_id="taint" >}}와 노드 셀렉터(nodeSelector)의 조합을 이용해야 한다.
아래는 권장되는 방식의 개요인데,
이 방식의 주요 목표 중 하나는 기존 리눅스 워크로드와의 호환성을 유지하는 것이다.

각 파드의 컨테이너가 어떤 운영 체제에서 실행되도록 설계되었는지 나타내려면
`.spec.os.name`을 설정할 수 있으며, 설정하는 것이 좋다. 리눅스 컨테이너를 실행하는 파드는
`.spec.os.name`을 `linux`로 설정한다. 윈도우 컨테이너를 실행하는 파드는 `.spec.os.name`을
`windows`로 설정한다.

스케줄러는 파드를 노드에 할당할 때 `.spec.os.name` 필드의 값을 사용하지 않는다. 클러스터의 컨트롤 플레인이
파드를 적절한 운영 체제가 실행되는 노드에 배치하도록 하려면
[파드를 노드에 할당](/docs/concepts/scheduling-eviction/assign-pod-node/)할 때
쿠버네티스에서 일반적으로 사용하는
스케줄링 방법을 따른다.

`.spec.os.name` 값은 윈도우 파드의 스케줄링에 영향을 미치지 않으므로,
윈도우 파드가 적절한 윈도우 노드에 배치되도록 하려면 여전히
테인트와 톨러레이션(또는 노드 셀렉터)이 필요하다.

### 특정 OS 워크로드를 적절한 컨테이너 호스트에서 처리하도록 보장하기

사용자는 테인트와 톨러레이션을 이용하여 윈도우 컨테이너가 적절한 호스트에서 스케줄링되기를 보장할 수 있다.
쿠버네티스 {{< skew currentVersion >}} 버전을 실행하는 모든 노드에는 다음 기본 레이블이 있다.

* kubernetes.io/os = [windows|linux]
* kubernetes.io/arch = [amd64|arm64|...]

파드 사양에 `"kubernetes.io/os": windows`와 같은 `nodeSelector`를 지정하지 않았다면,
그 파드는 리눅스나 윈도우, 아무 호스트에나 스케줄링될 수 있다.
윈도우 컨테이너는 윈도우에서만 운영될 수 있고 리눅스 컨테이너는 리눅스에서만 운영될 수 있기 때문에 이는 문제를 일으킬 수 있다.
쿠버네티스 {{< skew currentVersion >}} 버전에서 가장 좋은 방법은 `nodeSelector`를 사용하는 것이다.

그러나 리눅스 컨테이너용 디플로이먼트를 이미 다수 운영하는 환경에서는
커뮤니티 헬름(Helm) 차트처럼 바로 쓸 수 있는 구성을 제공하는 생태계를 활용하고, 오퍼레이터로 파드를 자동 생성하기도 한다.
이런 상황에서는 모든 파드와 파드 템플릿에 `nodeSelector` 필드를 추가하는 구성 변경을 망설일 수 있다.
이에 대한 대안은 테인트를 사용하는 것이다. Kubelet은 노드를 등록할 때 테인트를 설정할 수 있으므로,
윈도우에서 실행될 때만 테인트를 자동으로 추가하도록 구성할 수 있다.

예를 들면,  `--register-with-taints='os=windows:NoSchedule'`

모든 윈도우 노드에 테인트를 추가하여 아무 것도 거기에 스케줄링하지 않게 될 것이다(존재하는 리눅스 파드를 포함하여).
윈도우 파드를 윈도우 노드에 스케줄링하려면,
윈도우 노드를 선택하는 `nodeSelector`와 해당 노드의 테인트에 맞는 톨러레이션이 모두 필요하다.

```yaml
nodeSelector:
    kubernetes.io/os: windows
    node.kubernetes.io/windows-build: '10.0.20348'
tolerations:
    - key: "os"
      operator: "Equal"
      value: "windows"
      effect: "NoSchedule"
```

### 같은 클러스터에서 여러 윈도우 버전 관리하기 {#동일-클러스터에서-여러-윈도우-버전을-조작하는-방법}

파드에서 사용하는 윈도우 서버 버전은 노드의 윈도우 서버 버전과 일치해야 한다. 만약 동일한 클러스터에서 여러 윈도우
서버 버전을 사용하려면, 추가로 노드 레이블과 `nodeSelector` 필드를 설정해야 한다.

쿠버네티스는 이를 단순화하기 위해
[`node.kubernetes.io/windows-build`](/docs/reference/labels-annotations-taints/#nodekubernetesiowindows-build)
레이블을 자동으로 추가한다.

이 레이블은 호환성을 위해 일치시켜야 하는 윈도우 메이저, 마이너 및 빌드 번호를 나타낸다.
각 윈도우 서버 버전에 사용하는 값은 다음과 같다.

| 제품 이름                   | 버전                   |
|-------------------------|------------------------|
| Windows Server 2022     | 10.0.20348             |
| Windows Server 2025     | 10.0.26100             |

### RuntimeClass로 단순화

[런타임클래스(RuntimeClass)](/docs/concepts/containers/runtime-class/)를 사용해서 테인트(taint)와 톨러레이션(toleration)을 사용하는 프로세스를 간소화할 수 있다.
클러스터 관리자는 이 테인트와 톨러레이션을 캡슐화하는 데 사용되는 `RuntimeClass` 오브젝트를 생성할 수 있다.

1. 이 파일을 `runtimeClasses.yml`로 저장한다. 여기에는 윈도우 OS,
   아키텍처 및 버전에 적합한 `nodeSelector`가 포함되어 있다.

   ```yaml
   ---
   apiVersion: node.k8s.io/v1
   kind: RuntimeClass
   metadata:
     name: windows-2019
   handler: example-container-runtime-handler
   scheduling:
     nodeSelector:
       kubernetes.io/os: 'windows'
       kubernetes.io/arch: 'amd64'
       node.kubernetes.io/windows-build: '10.0.20348'
     tolerations:
     - effect: NoSchedule
       key: os
       operator: Equal
       value: "windows"
   ```

1. 클러스터 관리자로 `kubectl create -f runtimeClasses.yml`를 실행해서 사용한다.
1. 파드 사양에 적합한 `runtimeClassName: windows-2019`를 추가한다.

   예시:

   ```yaml
   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: iis-2019
     labels:
       app: iis-2019
   spec:
     replicas: 1
     template:
       metadata:
         name: iis-2019
         labels:
           app: iis-2019
       spec:
         runtimeClassName: windows-2019
         containers:
         - name: iis
           image: mcr.microsoft.com/windows/servercore/iis:windowsservercore-ltsc2019
           resources:
             limits:
               cpu: 1
               memory: 800Mi
             requests:
               cpu: 100m
               memory: 300Mi
           ports:
             - containerPort: 80
     selector:
       matchLabels:
         app: iis-2019
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: iis
   spec:
     type: LoadBalancer
     ports:
     - protocol: TCP
       port: 80
     selector:
       app: iis-2019
   ```

[RuntimeClass]: /docs/concepts/containers/runtime-class/
