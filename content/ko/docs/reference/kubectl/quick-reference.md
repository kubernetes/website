---
title: kubectl 빠른 참조
# reviewers:
# - erictune
# - krousey
# - clove
content_type: concept
weight: 10 # highlight it
card:
  name: tasks
  weight: 10
---

<!-- overview -->

자주 사용하는 `kubectl` 명령어와 플래그를 정리한 문서다.

{{< note >}}
이 문서는 쿠버네티스 v{{< skew currentVersion >}}를 기준으로 한다. 버전은 `kubectl version` 명령어로 확인한다.
{{< /note >}}
<!-- body -->

## kubectl 자동 완성

### BASH

```bash
source <(kubectl completion bash) # 현재 bash 셸에서 자동 완성을 설정한다. 먼저 bash-completion 패키지를 설치해야 한다.
echo "source <(kubectl completion bash)" >> ~/.bashrc # 새 bash 셸을 열 때마다 자동 완성을 사용하도록 설정한다.
```

`kubectl`의 약칭을 설정할 수 있고, 약칭으로 자동 완성을 사용할 수도 있다.

```bash
alias k=kubectl
complete -o default -F __start_kubectl k
```

### ZSH

```bash
source <(kubectl completion zsh)  # 현재 zsh 셸에서 자동 완성을 설정한다.
echo '[[ $commands[kubectl] ]] && source <(kubectl completion zsh)' >> ~/.zshrc # 새 zsh 셸을 열 때마다 자동 완성을 사용하도록 설정한다.
```

### FISH

{{< note >}}
kubectl 1.23 이상이 필요하다.
{{< /note >}}

```bash
echo 'kubectl completion fish | source' > ~/.config/fish/completions/kubectl.fish && source ~/.config/fish/completions/kubectl.fish
```

### `--all-namespaces`의 참고 사항

`--all-namespaces`을 추가하는 경우가 자주 발생하므로, `--all-namespaces` 의 단축형인 `-A`을 알아두는 것이 좋습니다.

```kubectl -A```

## kubectl 컨텍스트와 설정

`kubectl`이 통신하고 설정 정보를 수정할 쿠버네티스 클러스터를 지정하다.
설정 파일에 대한 자세한 내용은 [다중 클러스터 접근 구성](/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)
문서를 참고한다.

```bash
kubectl config view # 병합한 kubeconfig 설정을 표시한다.

# 여러 kubeconfig 파일을 함께 사용하고 병합한 설정을 확인한다.
KUBECONFIG=~/.kube/config:~/.kube/kubconfig2

kubectl config view

# 병합한 kubeconfig 설정과 함께 인증서 원본 데이터와 가리지 않은 자격 증명을 표시한다.
kubectl config view --raw

# e2e 사용자의 비밀번호를 조회한다.
kubectl config view -o jsonpath='{.users[?(@.name == "e2e")].user.password}'

# e2e 사용자의 인증서를 조회한다.
kubectl config view --raw -o jsonpath='{.users[?(.name == "e2e")].user.client-certificate-data}' | base64 -d

kubectl config view -o jsonpath='{.users[].name}'    # 첫 번째 사용자의 이름을 표시한다.
kubectl config view -o jsonpath='{.users[*].name}'   # 사용자 이름 목록을 조회한다.
kubectl config get-contexts                          # 컨텍스트 목록을 표시한다.
kubectl config get-contexts -o name                  # 모든 컨텍스트의 이름을 조회한다.
kubectl config current-context                       # current-context를 표시한다.
kubectl config use-context my-cluster-name           # my-cluster-name을 기본 컨텍스트로 설정한다.

kubectl config set-cluster my-cluster-name           # kubeconfig에 클러스터 항목을 설정한다.

# 이 클라이언트가 요청을 보낼 때 사용할 프록시 서버의 URL을 kubeconfig에 설정한다.
kubectl config set-cluster my-cluster-name --proxy-url=my-proxy-url

# kubeconfig에 기본 인증을 사용할 새 사용자를 추가한다.
kubectl config set-credentials kubeuser/foo.kubernetes.com --username=kubeuser --password=kubepassword

# 이후 이 컨텍스트에서 kubectl 명령어를 실행할 때 사용할 네임스페이스(Namespace)를 저장한다.
kubectl config set-context --current --namespace=ggckad-s2

# 특정 사용자와 네임스페이스를 사용하는 컨텍스트를 설정한다.
kubectl config set-context gce --user=cluster-admin --namespace=foo \
  && kubectl config use-context gce

kubectl config unset users.foo                       # foo 사용자를 삭제한다.

# 컨텍스트와 네임스페이스를 설정하거나 조회하는 단축 별칭이다. bash와 bash 호환 셸에서만 동작하며, kn으로 네임스페이스를 지정하려면 먼저 현재 컨텍스트를 설정해야 한다.
alias kx='f() { [ "$1" ] && kubectl config use-context $1 || kubectl config current-context ; } ; f'
alias kn='f() { [ "$1" ] && kubectl config set-context --current --namespace $1 || kubectl config view --minify | grep namespace | cut -d" " -f6 ; } ; f'
```

## kubectl apply

`apply`는 쿠버네티스 리소스를 정의한 파일로 애플리케이션을 관리한다. `kubectl apply`를 실행하면 클러스터에 리소스를 생성하거나 업데이트한다. 이것은 프로덕션 환경에서 쿠버네티스 애플리케이션을 관리할 때 권장하는 방법이다. 자세한 내용은 [Kubectl Book](https://kubectl.docs.kubernetes.io)을 참고한다.

## 오브젝트 생성

쿠버네티스 매니페스트는 YAML이나 JSON으로 정의할 수 있다. 파일 확장자는`.yaml`,
`.yml`, `.json`을 사용할 수 있다.

```bash
kubectl apply -f ./my-manifest.yaml                 # 리소스를 생성한다.
kubectl apply -f ./my1.yaml -f ./my2.yaml           # 여러 파일을 사용하여 생성한다.
kubectl apply -f ./dir                              # dir 디렉터리의 모든 매니페스트 파일에 정의한 리소스를 생성한다.
kubectl apply -f https://example.com/manifest.yaml  # URL에 있는 매니페스트로 리소스를 생성한다. (주의: 이 URL은 예시이며 실제 매니페스트는 없다.)
kubectl create deployment nginx --image=nginx       # nginx 인스턴스 하나를 시작한다.

# "Hello World"를 출력하는 잡(Job)을 생성한다.
kubectl create job hello --image=busybox:1.28 -- echo "Hello World"

# 1분마다 "Hello World"를 출력하는 크론잡(CronJob)을 생성한다.
kubectl create cronjob hello --image=busybox:1.28   --schedule="*/1 * * * *" -- echo "Hello World"

kubectl explain pods                           # 파드 매니페스트의 설명을 조회한다.

# 표준 입력으로 전달받은 여러 개의 YAML 오브젝트를 생성한다.
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: busybox-sleep
spec:
  containers:
  - name: busybox
    image: busybox:1.28
    args:
    - sleep
    - "1000000"
---
apiVersion: v1
kind: Pod
metadata:
  name: busybox-sleep-less
spec:
  containers:
  - name: busybox
    image: busybox:1.28
    args:
    - sleep
    - "1000"
EOF

# 키가 여러 개인 시크릿(Secret)을 생성한다.
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
data:
  password: $(echo -n "s33msi4" | base64 -w0)
  username: $(echo -n "jane" | base64 -w0)
EOF

```

## 리소스 조회와 검색

```bash
# get 명령어로 기본 정보를 조회한다.
kubectl get services                          # 현재 네임스페이스의 모든 서비스를 나열한다.
kubectl get pods --all-namespaces             # 모든 네임스페이스의 모든 파드를 나열한다.
kubectl get pods -o wide                      # 현재 네임스페이스의 모든 파드를 추가 정보와 함께 나열한다.
kubectl get deployment my-dep                 # 특정 디플로이먼트(Deployment)를 조회한다.
kubectl get pods                              # 현재 네임스페이스의 모든 파드를 나열한다.
kubectl get pod my-pod -o yaml                # 파드 정보를 YAML 형식으로 조회한다.

# describe 명령어로 상세 정보를 조회한다.
kubectl describe nodes my-node
kubectl describe pods my-pod

# 서비스를 이름순으로 나열한다.
kubectl get services --sort-by=.metadata.name

# 파드를 재시작 횟수순으로 나열한다.
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'

# 퍼시스턴트볼륨(PersistentVolume)을 용량순으로 나열한다.
kubectl get pv --sort-by=.spec.capacity.storage

# app=cassandra 레이블이 있는 모든 파드에서 version 레이블을 조회한다.
kubectl get pods --selector=app=cassandra -o \
  jsonpath='{.items[*].metadata.labels.version}'

# 'ca.crt'처럼 이름에 점이 들어간 키의 값을 조회한다.
kubectl get configmap myconfig \
  -o jsonpath='{.data.ca\.crt}'

# 밑줄 대신 대시가 들어간 키에서 base64로 인코딩한 값을 조회한다.
kubectl get secret my-secret --template='{{index .data "key-name-with-dashes"}}'

# 모든 워커 노드(Node)를 조회한다.(셀렉터를 사용해
# 'node-role.kubernetes.io/control-plane' 레이블이 있는 노드를 제외한다.)
kubectl get node --selector='!node-role.kubernetes.io/control-plane'

# 현재 네임스페이스에서 Running 상태인 모든 파드를 조회한다.
kubectl get pods --field-selector=status.phase=Running

# 모든 노드의 외부 IP 주소를 조회한다.
kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="ExternalIP")].address}'

# 특정 레플리케이션컨트롤러(ReplicationController)에 속한 파드의 이름을 나열한다.
# JSONPath로 처리하기 어려운 변환에는 jq 명령어가 유용하다. 자세한 내용은 https://jqlang.github.io/jq/ 에서 확인할 수 있다.
sel=${$(kubectl get rc my-rc --output=json | jq -j '.spec.selector | to_entries | .[] | "\(.key)=\(.value),"')%?}
echo $(kubectl get pods --selector=$sel --output=jsonpath={.items..metadata.name})

# 모든 파드의 레이블을 표시한다.(레이블을 지원하는 다른 쿠버네티스 오브젝트에도 사용할 수 있다.)
kubectl get pods --show-labels

# 어떤 노드가 Ready 상태인지 확인한다.
JSONPATH='{range .items[*]}{@.metadata.name}:{range @.status.conditions[*]}{@.type}={@.status};{end}{end}' \
 && kubectl get nodes -o jsonpath="$JSONPATH" | grep "Ready=True"

# custom-columns로 어떤 노드가 Ready 상태인지 확인한다.
kubectl get node -o custom-columns='NODE_NAME:.metadata.name,STATUS:.status.conditions[?(@.type=="Ready")].status'

# 외부 도구 없이 시크릿을 디코딩해 출력한다.
kubectl get secret my-secret -o go-template='{{range $k,$v := .data}}{{"### "}}{{$k}}{{"\n"}}{{$v|base64decode}}{{"\n\n"}}{{end}}'

# 파드가 현재 사용하는 모든 시크릿을 나열한다.
kubectl get pods -o json | jq '.items[].spec.containers[].env[]?.valueFrom.secretKeyRef.name' | grep -v null | sort | uniq

# 모든 파드에서 초기화 컨테이너의 컨테이너ID를 나열한다.
# 중지된 컨테이너를 정리할 때 초기화 컨테이너를 삭제하지 않도록 구분하는 데 유용하다.
kubectl get pods --all-namespaces -o jsonpath='{range .items[*].status.initContainerStatuses[*]}{.containerID}{"\n"}{end}' | cut -d/ -f3

# 이벤트(Event)를 타임스탬프순으로 나열한다.
kubectl get events --sort-by=.metadata.creationTimestamp

# 모든 경고 이벤트를 나열한다.
kubectl events --types=Warning

# 클러스터의 현재 상태와 매니페스트를 적용했을 때의 변경될 상태를 비교한다.
kubectl diff -f ./my-manifest.yaml

# 노드 조회 결과의 모든 키를 점으로 구분한 트리 형태로 출력한다.
# 복잡하게 중첩된 JSON 구조에서 키의 위치를 찾을 때 유용하다.
kubectl get nodes -o json | jq -c 'paths|join(".")'

# 파드 등 다른 리소스의 조회 결과도 모든 키를 점으로 구분한 트리 형태로 출력한다.
kubectl get pods -o json | jq -c 'paths|join(".")'

# 기본 네임스페이스의 모든 파드에서 환경 변수를 출력한다. 각 파드에 기본 컨테이너가 있고 그 컨테이너에서 env 명령어를 사용할 수 있어야 한다.
# 이 방법은 env 외에 컨테이너가 지원하는 다른 명령어를 모든 파드에서 실행할 때도 유용하다.
for pod in $(kubectl get po --output=jsonpath={.items..metadata.name}); do echo $pod && kubectl exec -it $pod -- env; done

# 디플로이먼트의 status 하위 리소스를 조회한다.
kubectl get deployment nginx-deployment --subresource=status
```

## 리소스 업데이트

```bash
kubectl set image deployment/frontend www=image:v2               # "frontend" 디플로이먼트의 "www" 컨테이너 이미지를 롤링 업데이트한다.
kubectl rollout history deployment/frontend                      # 디플로이먼트의 리비전을 포함한 이력을 확인한다.
kubectl rollout undo deployment/frontend                         # 디플로이먼트를 이전 리비전으로 롤백한다.
kubectl rollout undo deployment/frontend --to-revision=2         # 특정 리비전으로 롤백한다.
kubectl rollout status -w deployment/frontend                    # "frontend" 디플로이먼트의 롤링 업데이트가 끝날 때까지 진행 상태를 표시한다.
kubectl rollout restart deployment/frontend                      # "frontend" 디플로이먼트의 파드를 순차적으로 재시작한다.


cat pod.json | kubectl replace -f -                              # 표준 입력으로 받은 JSON을 사용해 파드를 교체한다.

# 리소스를 강제로 교체한다. 기존 리소스를 삭제한 후 다시 생성하므로 서비스가 중단된다.
kubectl replace --force -f ./pod.json

# 복제된 nginx를 위한 서비스를 생성한다. 서비스는 80번 포트로 요청을 받아 컨테이너의 8000번 포트로 전달한다.
kubectl expose rc nginx --port=80 --target-port=8000

# 컨테이너가 하나인 파드에서 이미지 버전(태그)을 v4로 변경한다.
kubectl get pod mypod -o yaml | sed 's/\(image: myimage\):.*$/\1:v4/' | kubectl replace -f -

kubectl label pods my-pod new-label=awesome                      # 레이블을 추가한다.
kubectl label pods my-pod new-label-                             # 레이블을 제거한다.
kubectl label pods my-pod new-label=new-value --overwrite        # 기존 레이블 값을 덮어쓴다.
kubectl annotate pods my-pod icon-url=http://goo.gl/XXBTWq       # 어노테이션을 추가한다.
kubectl annotate pods my-pod icon-url-                           # 어노테이션을 제거한다.
kubectl autoscale deployment foo --min=2 --max=10                # "foo" 디플로이먼트를 자동 스케일링한다.
```

## 리소스 패치

```bash
# 노드를 일부 업데이트한다.
kubectl patch node k8s-node-1 -p '{"spec":{"unschedulable":true}}'

# 컨테이너 이미지를 업데이트한다. spec.containers[*].name은 병합 키이므로 반드시 지정해야 한다.
kubectl patch pod valid-pod -p '{"spec":{"containers":[{"name":"kubernetes-serve-hostname","image":"new image"}]}}'

# JSON 패치에서 배열 인덱스로 컨테이너를 지정해 이미지를 업데이트한다.
kubectl patch pod valid-pod --type='json' -p='[{"op": "replace", "path": "/spec/containers/0/image", "value":"new image"}]'

# JSON 패치에서 배열 인덱스로 컨테이너를 지정하고, 디플로이먼트의 해당 컨테이너에서 livenessProbe를 제거한다.
kubectl patch deployment valid-deployment  --type json   -p='[{"op": "remove", "path": "/spec/template/spec/containers/0/livenessProbe"}]'

# 배열 인덱스로 지정한 위치에 새 요소를 추가한다.
kubectl patch sa default --type='json' -p='[{"op": "add", "path": "/secrets/1", "value": {"name": "whatever" } }]'

# 디플로이먼트의 scale 하위 리소스를 패치해서 레플리카 수를 변경한다.
kubectl patch deployment nginx-deployment --subresource='scale' --type='merge' -p '{"spec":{"replicas":2}}'
```

## 리소스 편집

원하는 편집기로 API 리소스를 편집한다.

```bash
kubectl edit svc/docker-registry                      # 이름이 docker-registry인 서비스를 편집한다.
KUBE_EDITOR="nano" kubectl edit svc/docker-registry   # 다른 편집기를 사용한다.
```

## 리소스 스케일 조정

```bash
kubectl scale --replicas=3 rs/foo                                 # foo라는 레플리카셋(ReplicaSet)의 레플리카 수를 3개로 조정한다.
kubectl scale --replicas=3 -f foo.yaml                            # foo.yaml에 지정된 리소스의 레플리카 수를 3개로 조정한다.
kubectl scale --current-replicas=2 --replicas=3 deployment/mysql  # mysql 디플로이먼트의 현재 레플리카 수가 2개일 때만 3개로 조정한다.
kubectl scale --replicas=5 rc/foo rc/bar rc/baz                   # 여러 레플리케이션컨트롤러를 조정한다.
```

## 리소스 삭제

```bash
kubectl delete -f ./pod.json                                      # pod.json에서 지정한 타입과 이름으로 파드를 삭제한다.
kubectl delete pod unwanted --now                                 # 유예 기간 없이 파드를 삭제한다.
kubectl delete pod,service baz foo                                # baz와 foo라는 이름을 가진 파드와 서비스를 삭제한다.
kubectl delete pods,services -l name=myLabel                      # name=myLabel 레이블이 있는 파드와 서비스를 삭제한다.
kubectl -n my-ns delete pod,svc --all                             # my-ns 네임스페이스의 모든 파드와 서비스를 삭제한다.
# awk로 패턴 pattern1 또는 pattern2와 일치하는 파드를 모두 삭제한다.
kubectl get pods  -n mynamespace --no-headers=true | awk '/pattern1|pattern2/{print $1}' | xargs  kubectl delete -n mynamespace pod
```

## 실행 중인 파드와 상호 작용

```bash
kubectl logs my-pod                                 # 파드의 로그를 표준 출력으로 내보낸다.
kubectl logs -l name=myLabel                        # name=myLabel 레이블이 있는 파드의 로그를 표준 출력으로 내보낸다.
kubectl logs my-pod --previous                      # 컨테이너의 이전 인스턴스가 남긴 로그를 표준 출력으로 내보낸다.
kubectl logs my-pod -c my-container                 # 멀티 컨테이너 파드에서 my-container의 로그를 표준 출력으로 내보낸다.
kubectl logs -l name=myLabel -c my-container        # name=myLabel 레이블이 있는 파드에서 my-container의 로그를 표준 출력으로 내보낸다.
kubectl logs my-pod -c my-container --previous      # 멀티 컨테이너 파드에서 my-container의 이전 인스턴스가 남긴 로그를 표준 출력으로 내보낸다.
kubectl logs -f my-pod                              # 파드 로그를 표준 출력으로 스트리밍한다.
kubectl logs -f my-pod -c my-container              # 멀티 컨테이너 파드에서 my-container의 로그를 표준 출력으로 스트리밍한다.
kubectl logs -f -l name=myLabel --all-containers    # name=myLabel 레이블이 있는 모든 파드의 모든 컨테이너 로그를 표준 출력으로 스트리밍한다.
kubectl run -i --tty busybox --image=busybox:1.28 -- sh  # 파드를 실행하고 대화형 셸을 연다.
kubectl run nginx --image=nginx -n mynamespace      # mynamespace 네임스페이스에서 nginx 파드를 하나 실행한다.
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
                                                    # nginx 파드를 실행할 명세를 생성하여 pod.yaml이라는 파일에 저장한다.
kubectl attach my-pod -i                            # 실행 중인 컨테이너에 연결한다.
kubectl port-forward my-pod 5000:6000               # 로컬 머신의 5000번 포트로 들어오는 연결을 대기했다가  my-pod의 6000번 포트로 전달한다.
kubectl exec my-pod -- ls /                         # 컨테이너가 하나인 기존 파드에서 명령어를 실행한다.
kubectl exec --stdin --tty my-pod -- /bin/sh        # 컨테이너가 하나인 실행 중인 파드에 대화형 셸로 접속한다.
kubectl exec my-pod -c my-container -- ls /         # 컨테이너가 여러 개인 기존 파드에서 명령어를 실행한다.
kubectl debug my-pod -it --image=busybox:1.28       # 기존 파드 안에 대화형 디버깅 세션을 만들고 바로 연결한다.
kubectl debug node/my-node -it --image=busybox:1.28 # 노드에 대화형 디버깅 세션을 만들고 바로 연결한다.
kubectl top pod                                     # default 네임스페이스의 모든 파드에 대한 메트릭을 표시한다.
kubectl top pod POD_NAME --containers               # 지정한 파드와 해당 컨테이너의 메트릭을 표시한다.
kubectl top pod POD_NAME --sort-by=cpu              # 지정한 파드의 메트릭을 표시하고, 'cpu' 또는 'memory' 기준으로 정렬한다.
```
## 로컬과 컨테이너 간 파일 및 디렉터리 복사

```bash
kubectl cp /tmp/foo_dir my-pod:/tmp/bar_dir            # 로컬 디렉터리 /tmp/foo_dir을 현재 네임스페이스에 있는 원격 파드의 /tmp/bar_dir로 복사한다.
kubectl cp /tmp/foo my-pod:/tmp/bar -c my-container    # 로컬 파일 /tmp/foo를 원격 파드의 my-container 컨테이너 안에 있는 /tmp/bar로 복사한다.
kubectl cp /tmp/foo my-namespace/my-pod:/tmp/bar       # 로컬 파일 /tmp/foo를 my-namespace 네임스페이스에 있는 원격 파드의 /tmp/bar로 복사한다.
kubectl cp my-namespace/my-pod:/tmp/foo /tmp/bar       # 원격 파드의 /tmp/foo를 로컬 경로 /tmp/bar로 복사한다.
```
{{< note >}}
`kubectl cp`를 사용하려면 컨테이너 이미지에 `tar` 실행 파일이 있어야 한다. `tar`가 없으면 `kubectl cp` 명령이 실패한다.
심볼릭 링크나 와일드카드를 사용하거나 파일의 권한 비트를 유지해야 한다면 `kubectl exec`를 사용할 수 있다.
{{< /note >}}

```bash
tar cf - /tmp/foo | kubectl exec -i -n my-namespace my-pod -- tar xf - -C /tmp/bar           # 로컬 파일 /tmp/foo를 my-namespace 네임스페이스에 있는 원격 파드의 /tmp/bar 디렉터리로 복사한다.
kubectl exec -n my-namespace my-pod -- tar cf - /tmp/foo | tar xf - -C /tmp/bar    # 원격 파드의 /tmp/foo를 로컬 디렉터리 /tmp/bar로 복사한다.
```


## 디플로이먼트 및 서비스와 상호 작용
```bash
kubectl logs deploy/my-deployment                         # 디플로이먼트에 속한 파드의 로그를 출력한다.(싱글컨테이너의 경우)
kubectl logs deploy/my-deployment -c my-container         # 디플로이먼트에 속한 파드의 로그를 출력한다.(멀티컨테이너의 경우)

kubectl port-forward svc/my-service 5000                  # 로컬 5000번 포트로 들어오는 연결을 서비스 백엔드의 5000번 포트로 전달한다.
kubectl port-forward svc/my-service 5000:my-service-port  # 로컬 5000번 포트로 들어오는 연결을 서비스의 my-service-port라는 이름의 대상 포트로 전달한다.

kubectl port-forward deploy/my-deployment 5000:6000       # 로컬 5000번 포트로 들어오는 연결을 my-deployment가 생성한 파드의 6000번 포트로 전달한다.
kubectl exec deploy/my-deployment -- ls                   # 디플로이먼트의 첫 번째 파드의 첫 번째 컨테이너에서 명령어를 실행한다.(싱글컨테이너  혹은 멀티컨테이너의 경우)
```

## 노드 및 클러스터와 상호 작용

```bash
kubectl cordon my-node                                                # my-node를 스케줄링할 수 없도록 표시한다.
kubectl drain my-node                                                 # 유지보수를 위해 my-node를 비운다.
kubectl uncordon my-node                                              # my-node에 다시 스케줄링할 수 있도록 표시한다.
kubectl top node                                                      # 모든 노드의 메트릭을 표시한다.
kubectl top node my-node                                              # 지정한 노드의 메트릭을 표시한다.
kubectl cluster-info                                                  # 마스터와 서비스의 주소를 표시한다.
kubectl cluster-info dump                                             # 현재 클러스터 상태를 표준 출력으로 내보낸다.
kubectl cluster-info dump --output-directory=/path/to/cluster-state   # 현재 클러스터 상태를 /path/to/cluster-state 에 저장한다.

# 현재 노드에 설정된 테인트(taint)를 확인한다.
kubectl get nodes -o='custom-columns=NodeName:.metadata.name,TaintKey:.spec.taints[*].key,TaintValue:.spec.taints[*].value,TaintEffect:.spec.taints[*].effect'

# 키와 효과가 같은 테인트가 이미 있으면 해당 값을 지정한 값으로 바꾼다.
kubectl taint nodes foo dedicated=special-user:NoSchedule
```

### 리소스 타입

지원하는 모든 리소스 타입에 대해 단축 이름, [API 그룹](/docs/concepts/overview/kubernetes-api/#api-그룹과-버전-규칙), [네임스페이스](/docs/concepts/overview/working-with-objects/namespaces) 소속 여부, [kind](/docs/concepts/overview/working-with-objects/)를 열거한다.

```bash
kubectl api-resources
```

API 리소스를 조회할 때 다음 옵션도 사용할 수 있다.

```bash
kubectl api-resources --namespaced=true      # 네임스페이스에 속하는 모든 리소스
kubectl api-resources --namespaced=false     # 네임스페이스에 속하지 않는 모든 리소스
kubectl api-resources -o name                # 모든 리소스의 이름만 단순하게 출력
kubectl api-resources -o wide                # 모든 리소스를 확장된 wide 형식으로 출력
kubectl api-resources --verbs=list,get       # list와 get 요청 동사를 모두 지원하는 리소스
kubectl api-resources --api-group=extensions # extensions API 그룹의 모든 리소스
```

### 출력 서식화

터미널에 특정 형식으로 정보를 출력하려면 해당 옵션을 지원하는 `kubectl` 명령어에 `-o`(또는 `--output`) 플래그를 추가한다.

출력 형식 | 설명
--------------| -----------
`-o=custom-columns=<spec>` | 쉼표로 구분한 사용자 정의 열 목록으로 표를 출력한다.
`-o=custom-columns-file=<filename>` | `<filename>` 파일에 있는 사용자 정의 열 템플릿으로 표를 출력한다.
`-o=go-template=<template>`     | [golang 템플릿](https://pkg.go.dev/text/template)에 정의한 필드를 출력한다.
`-o=go-template-file=<filename>` | `<filename>` 파일의 [golang 템플릿](https://pkg.go.dev/text/template)에 정의한 필드를 출력한다.
`-o=json`     | API 오브젝트를 JSON 형식으로 출력한다.
`-o=jsonpath=<template>` | [jsonpath](/docs/reference/kubectl/jsonpath) 표현식으로 지정한 필드를 출력한다.
`-o=jsonpath-file=<filename>` | `<filename>` 파일의 [jsonpath](/docs/reference/kubectl/jsonpath) 표현식으로 지정한 필드를 출력한다.
`-o=kyaml`    | API 오브젝트를 [KYAML](/docs/reference/encodings/kyaml) 형식으로 출력한다. KYAML은 쿠버네티스에 특화된 YAML 방언으로, YAML로 파싱할 수 있다.
`-o=name`     | 리소스 이름만 출력한다.
`-o=wide`     | 추가 정보를 포함해 일반 텍스트 형식으로 출력한다. 파드의 경우 노드 이름도 포함한다.
`-o=yaml`     | API 오브젝트를 YAML 형식으로 출력한다.

`-o=custom-columns`를 사용하는 예시는 다음과 같다.

```bash
# 클러스터에서 실행 중인 모든 이미지
kubectl get pods -A -o=custom-columns='DATA:spec.containers[*].image'

# default 네임스페이스에서 파드별로 실행 중인 모든 이미지
kubectl get pods --namespace default --output=custom-columns="NAME:.metadata.name,IMAGE:.spec.containers[*].image"

 # registry.k8s.io/coredns:1.6.2를 제외한 모든 이미지
kubectl get pods -A -o=custom-columns='DATA:spec.containers[?(@.image!="registry.k8s.io/coredns:1.6.2")].image'

# 이름에 관계없이 metadata 아래의 모든 필드
kubectl get pods -A -o=custom-columns='DATA:metadata.*'
```

다른 예시는 kubectl [레퍼런스 문서](/docs/reference/kubectl/#custom-columns)을 참고한다.

### Kubectl 로그 상세 레벨(verbosity)과 디버깅

Kubectl의 로그 상세 레벨은 `-v` 또는 `--v` 플래그 뒤에 정수를 지정해 조정한다. 일반적인 쿠버네티스의 로깅 규칙과 각 로그 레벨의 의미는 [여기](https://github.com/kubernetes/community/blob/main/contributors/devel/sig-instrumentation/logging.md)를 참고한다.

로그 상세 레벨 | 설명
--------------| -----------
`--v=0` | 일반적으로 클러스터 운영자가 *항상* 볼 수 있어야 유용하다.
`--v=1` | 상세 로그가 필요하지 않을 때 쓰기 적합한 기본 레벨이다.
`--v=2` | 서비스의 정상 상태 정보와 시스템의 주요 변경 사항에 관련이 있을 수 있는 중요한 로그 메시지를 표시한다. 대부분의 시스템에서 권장하는 기본 로그 레벨이다.
`--v=3` | 변경 사항에 대한 추가 정보를 표시한다.
`--v=4` | 디버그 수준의 로그를 표시한다.
`--v=5` | 추적 수준의 로그를 표시한다.
`--v=6` | 요청한 리소스를 표시한다.
`--v=7` | HTTP 요청 헤더를 표시한다.
`--v=8` | HTTP 요청 내용을 표시한다.
`--v=9` | HTTP 요청 내용을 생략하지 않고 모두 표시한다.

## {{% heading "whatsnext" %}}

* [kubectl 개요](/docs/concepts/overview/kubectl/)에서 kubectl이 쿠버네티스 생태계에서 어떤 역할을 하는지 알아보자.
* [kubectl 레퍼런스](/docs/reference/kubectl/)를 읽고 [JsonPath](/docs/reference/kubectl/jsonpath) 사용법을 알아보자.

* [kubectl](/docs/reference/kubectl/kubectl/) 옵션을 확인하자.

* [kuberc](/docs/reference/kubectl/kuberc) 옵션을 확인하자.

* 재사용할 수 있는 스크립트에서 kubectl을 사용하는 방법은 [kubectl 사용 규칙](/docs/reference/kubectl/conventions/)을 참고하자.

* 커뮤니티에서 제공하는 [kubectl 치트 시트](https://github.com/dennyzhang/cheatsheet-kubernetes-A4)에서 더 많은 예시를 확인할 수 있다.