---
title: Запуск нескольких экземпляров приложения
weight: 10
description: Как изменить число реплик приложения с помощью kubectl и проверить балансировку нагрузки.
---

## {{% heading "objectives" %}}

* Научиться вручную масштабировать приложение с помощью `kubectl`.

## {{% heading "prerequisites" %}}

Команды в этом уроке используют синтаксис POSIX. В Linux и macOS их можно выполнять
в привычной командной оболочке, например bash, zsh или sh. Если вы работаете в Windows,
запустите такую оболочку в
[Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/ru-ru/windows/wsl/install)
или используйте [Git Bash](https://gitforwindows.org/). Команды с `export`, `$()` и другими
конструкциями POSIX в таком виде не выполняются в PowerShell и командной строке Windows (cmd).

## Масштабирование приложения

{{% alert %}}
_Чтобы сразу создать Deployment с несколькими репликами, укажите параметр `--replicas`
в команде `kubectl create deployment`._
{{% /alert %}}

В предыдущих модулях вы создали [Deployment](/docs/concepts/workloads/controllers/deployment/)
и открыли доступ к приложению извне через [сервис](/docs/concepts/services-networking/service/).
Deployment создал один под. Когда трафик растёт, приложению могут понадобиться
дополнительные экземпляры для обработки запросов.

Если вы ещё не прошли предыдущие модули, начните с урока
[«Использование Minikube для создания кластера»](/docs/tutorials/kubernetes-basics/create-cluster/cluster-intro/).

Чтобы _масштабировать_ приложение, измените число реплик в Deployment.

{{< alert color="info" title="Примечание" >}}
В [предыдущем модуле](/docs/tutorials/kubernetes-basics/expose/expose-intro/) вы создали сервис
типа `NodePort` и, возможно, уже удалили его. Для этого урока понадобится сервис типа
`LoadBalancer`, который направляет трафик к подам Deployment `kubernetes-bootcamp`.

Если прежний сервис ещё существует, сначала удалите его. Затем создайте новый сервис командой:

```shell
kubectl expose deployment/kubernetes-bootcamp --type="LoadBalancer" --port 8080
```
{{< /alert >}}

## Как работает масштабирование

<!-- animation -->
{{< tutorials/carousel id="myCarousel" interval="3000" >}}
  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_05_scaling1.svg"
      active="true" >}}

  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_05_scaling2.svg" >}}
{{< /tutorials/carousel >}}

{{% alert %}}
_Число реплик в Deployment определяет, сколько экземпляров приложения должно работать._
{{% /alert %}}

Когда вы увеличиваете число реплик, Kubernetes создаёт дополнительные поды и размещает
их на узлах, где достаточно ресурсов. Можно уменьшить число реплик до нуля — тогда
Kubernetes завершит все поды этого Deployment. Kubernetes также поддерживает
[автоматическое масштабирование](/docs/concepts/workloads/autoscaling/) подов.
В этом уроке вы будете менять число реплик вручную.

Сервис распределяет входящий трафик между экземплярами приложения. Kubernetes отслеживает
готовность подов и обновляет список конечных точек сервиса, чтобы запросы поступали
только на поды, готовые их принимать.

Несколько экземпляров позволяют обновлять приложение постепенно, без простоя.
Этому посвящён следующий модуль. Сейчас перейдите в терминал и измените число реплик.

### Масштабирование Deployment

Посмотрите список объектов Deployment:

```shell
kubectl get deployments
```

Пример вывода:

```
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
kubernetes-bootcamp   1/1     1            1           11m
```

Дождитесь, пока в столбце `READY` появится `1/1`. Если под ещё не готов, повторите команду.
Столбцы показывают:

* `NAME` — имя Deployment.
* `READY` — число готовых реплик и их желаемое число.
* `UP-TO-DATE` — сколько реплик соответствует текущему шаблону пода.
* `AVAILABLE` — сколько реплик приложения доступно для обслуживания запросов.
* `AGE` — сколько времени прошло с момента создания Deployment.

Посмотрите, какой ReplicaSet создал Deployment:

```shell
kubectl get rs
```

Имя ReplicaSet состоит из имени Deployment и суффикса, вычисленного по хешу шаблона пода.
Обратите внимание на два столбца:

* `DESIRED` — желаемое число реплик приложения, заданное в Deployment.
* `CURRENT` — текущее число реплик.

Увеличьте число реплик до четырёх. В команде `kubectl scale` укажите тип ресурса,
имя Deployment и желаемое число реплик:

```shell
kubectl scale deployments/kubernetes-bootcamp --replicas=4
```

Снова выведите список объектов Deployment:

```shell
kubectl get deployments
```

Когда все четыре реплики будут готовы, в столбце `READY` появится `4/4`.
Посмотрите список подов и их IP-адреса:

```shell
kubectl get pods -o wide
```

Теперь у приложения четыре пода, у каждого свой IP-адрес. Изменение числа реплик
также отражено в событиях Deployment. Посмотрите их с помощью команды:

```shell
kubectl describe deployments/kubernetes-bootcamp
```

В выводе команды также видно, что число реплик увеличилось до четырёх.

### Балансировка нагрузки

Проверьте, как сервис распределяет запросы. Как и в предыдущем модуле, посмотрите
его IP-адрес и порты с помощью команды:

```shell
kubectl describe services/kubernetes-bootcamp
```

Сохраните порт, открытый на узле, в переменной окружения `NODE_PORT` и выведите её значение:

```shell
export NODE_PORT="$(kubectl get services/kubernetes-bootcamp -o go-template='{{(index .spec.ports 0).nodePort}}')"
echo NODE_PORT=$NODE_PORT
```

Выполните следующую команду несколько раз, чтобы отправить запросы на IP-адрес и порт узла:

```shell
curl http://"$(minikube ip):$NODE_PORT"
```

В каждом ответе приложение указывает имя пода, который обработал запрос.
В примере ниже встречаются разные имена — сервис распределяет трафик между репликами:

```
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-644c5687f4-wp67j | v=1
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-644c5687f4-hs9dj | v=1
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-644c5687f4-4hjvf | v=1
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-644c5687f4-wp67j | v=1
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-644c5687f4-4hjvf | v=1
```

{{< alert color="info" title="Примечание" >}}
Если minikube использует драйвер Docker в Docker Desktop, для доступа к сервису
понадобится туннель: контейнеры Docker Desktop изолированы от хоста.
Откройте отдельное окно терминала и выполните:

```shell
minikube service kubernetes-bootcamp --url
```

Пример вывода:

```
http://127.0.0.1:51082
!  Because you are using a Docker driver on darwin, the terminal needs to be open to run it.
```

Оставьте это окно открытым. В другом терминале обратитесь к приложению по адресу,
который вывела команда. Для адреса из примера запрос выглядит так:

```shell
curl 127.0.0.1:51082
```
{{< /alert >}}

### Уменьшение числа реплик

Уменьшите число реплик до двух:

```shell
kubectl scale deployments/kubernetes-bootcamp --replicas=2
```

Проверьте состояние Deployment:

```shell
kubectl get deployments
```

Когда число реплик уменьшится до двух, выведите список подов:

```shell
kubectl get pods -o wide
```

Kubernetes завершит два пода. В списке останутся два работающих пода приложения.

## {{% heading "whatsnext" %}}

* Перейдите к следующему модулю — [обновлению приложения без простоя](/docs/tutorials/kubernetes-basics/update/update-intro/).
* Подробнее о [ReplicaSet](/docs/concepts/workloads/controllers/replicaset/).
* Подробнее об [автоматическом масштабировании](/docs/concepts/workloads/autoscaling/).
