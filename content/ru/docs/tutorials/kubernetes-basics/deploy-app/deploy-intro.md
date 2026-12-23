---
title: Использование kubectl для развёртывания приложения
weight: 10
description: Создайте свой первый Deployment в Kubernetes и проверьте работу приложения через kubectl.
---

## {{% heading "objectives" %}}

* Узнать, как работает Deployment.
* Развернуть первое приложение в Kubernetes с помощью kubectl.

## {{% heading "prerequisites" %}}

Команды в этом уроке используют синтаксис POSIX. В Linux и macOS их можно выполнять
в привычной командной оболочке, например bash, zsh или sh. Если вы работаете в Windows,
запустите такую оболочку в
[Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/ru-ru/windows/wsl/install)
или используйте [Git Bash](https://gitforwindows.org/). Команды с `export`, `$()` и другими
конструкциями POSIX в таком виде не выполняются в PowerShell и командной строке Windows (cmd).

## Deployment в Kubernetes

{{% alert %}}
_Deployment отвечает за создание и обновление экземпляров приложения._
{{% /alert %}}

{{< alert color="info" title="Примечание" >}}
Образ приложения в этом уроке требует архитектуру AMD64. Если вы используете minikube
на компьютере с другой архитектурой процессора, попробуйте драйвер с поддержкой
эмуляции AMD64, например Docker Desktop.
{{< /alert >}}

После того как вы [запустили кластер Kubernetes](/docs/tutorials/kubernetes-basics/create-cluster/cluster-intro/),
можно развернуть в нём контейнеризированные приложения. Для этого создайте объект
**Deployment**. Он описывает, как Kubernetes должен создавать и обновлять экземпляры
приложения. Управляющий слой Kubernetes распределяет эти экземпляры по узлам кластера.

Контроллер Deployment следит за запущенными экземплярами. Если узел с экземпляром
выходит из строя или удаляется из кластера, контроллер создаёт экземпляр взамен,
а Kubernetes размещает его на другом узле. **Так приложение восстанавливается после
сбоев и обслуживания узлов.**

До появления оркестрации приложения часто запускали установочными скриптами,
которые не могли восстановить работу после сбоя машины. Deployment создаёт
экземпляры приложения и поддерживает их работу на узлах кластера.

## Развёртывание первого приложения в Kubernetes

{{% alert %}}
_Для запуска в Kubernetes приложение нужно упаковать в один из поддерживаемых форматов контейнеров._
{{% /alert %}}

{{< figure src="/docs/tutorials/kubernetes-basics/public/images/module_02_first_app.svg" alt="kubectl обращается через API Kubernetes к Deployment приложения" class="diagram-medium" >}}

Чтобы создать Deployment и управлять им, используйте
[kubectl](/docs/reference/kubectl/). Эта утилита взаимодействует с кластером через API
Kubernetes. В этом модуле вы познакомитесь с основными командами, которые понадобятся
для развёртывания приложений.

При создании Deployment укажите образ контейнера приложения и число реплик.
Эти параметры можно изменить позже. [Модуль 5](/docs/tutorials/kubernetes-basics/scale/scale-intro/)
посвящён масштабированию Deployment, а [модуль 6](/docs/tutorials/kubernetes-basics/update/update-intro/) — обновлению.

В первом Deployment мы запустим приложение на Node.js из готового образа `kubernetes-bootcamp`.
Если хотите сначала попробовать развернуть приложение hello-node из контейнера,
пройдите руководство [«Привет, Minikube»](/docs/tutorials/hello-minikube/).

Для урока нужен kubectl. При необходимости [установите и настройте kubectl](/docs/tasks/tools/install-kubectl/).

### Основы kubectl

Обычный формат команды — `kubectl действие ресурс`. Укажите действие, например
`create`, `describe` или `delete`, и ресурс, например `node` или `deployment`.
Чтобы посмотреть параметры подкоманды, добавьте `--help`, например `kubectl get nodes --help`.

Выполните `kubectl version` и убедитесь, что команда показывает версии и клиента,
и сервера. Это означает, что kubectl установлен и подключается к кластеру.

Чтобы вывести список узлов, выполните `kubectl get nodes`. При размещении приложения
Kubernetes учтёт ресурсы, доступные на этих узлах.

### Развёртывание приложения {#deploy-an-app}

Чтобы развернуть приложение, выполните `kubectl create deployment` с именем Deployment
и адресом образа. Для образов за пределами Docker Hub укажите полный адрес репозитория.

```shell
kubectl create deployment kubernetes-bootcamp --image=gcr.io/google-samples/kubernetes-bootcamp:v1
```

Kubernetes выбирает подходящий узел и запускает на нём экземпляр приложения.
В кластере из предыдущего модуля доступен один узел. В дальнейшем Deployment будет
поддерживать заданное число реплик и при необходимости заменять экземпляры.

Выведите список объектов Deployment:

```shell
kubectl get deployments
```

Вы увидите один Deployment с одним экземпляром приложения. Экземпляр работает
в контейнере на узле кластера.

### Проверка работы приложения

[Поды](/docs/concepts/workloads/pods/) работают во внутренней сети Kubernetes.
По умолчанию к ним могут обращаться другие поды и сервисы в кластере. Снаружи
обратимся к приложению через API Kubernetes. Другие способы открыть доступ
к приложению за пределами кластера описаны в [модуле 4](/docs/tutorials/kubernetes-basics/expose/).

Команда `kubectl proxy` запускает локальный прокси к API кластера. Чтобы остановить
его, нажмите Ctrl+C.

**Откройте второе окно терминала и запустите в нём прокси:**

```shell
kubectl proxy
```

Оставьте прокси запущенным во втором окне. Следующие команды выполняйте в первом.
Например, через прокси можно запросить версию Kubernetes у API-сервера:

```shell
curl http://localhost:8001/version
```

{{< alert color="info" title="Примечание" >}}
Если порт 8001 недоступен, убедитесь, что `kubectl proxy` продолжает работать
во втором окне терминала.
{{< /alert >}}

API-сервер позволяет обращаться через прокси к отдельному поду по его имени.
Получите имя пода и сохраните его в переменной окружения `POD_NAME`:

```shell
export POD_NAME=$(kubectl get pods -o go-template --template '{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}')
echo Name of the Pod: $POD_NAME
```

Отправьте запрос к поду через прокси:

```shell
curl http://localhost:8001/api/v1/namespaces/default/pods/$POD_NAME:8080/proxy/
```

Чтобы обращаться к приложению без этого прокси, понадобится сервис.
Создание сервиса описано в [модуле 4](/docs/tutorials/kubernetes-basics/expose/).

## {{% heading "whatsnext" %}}

* Перейдите к уроку [«Просмотр подов и узлов»](/docs/tutorials/kubernetes-basics/explore/explore-intro/).
* Подробнее об объектах [Deployment](/docs/concepts/workloads/controllers/deployment/).
