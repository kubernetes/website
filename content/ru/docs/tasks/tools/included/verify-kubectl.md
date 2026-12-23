---
title: "Проверка конфигурации kubectl"
description: "Как проверить подключение kubectl к кластеру."
headless: true
_build:
  list: never
  render: never
  publishResources: false
---

Для подключения к кластеру Kubernetes kubectl нужен [файл kubeconfig](/docs/concepts/configuration/organize-cluster-access-kubeconfig/).
Он создаётся автоматически при создании кластера с помощью
[kube-up.sh](https://github.com/kubernetes/kubernetes/blob/master/cluster/kube-up.sh)
или после успешного запуска кластера Minikube.
По умолчанию kubectl ищет этот файл по пути `~/.kube/config`.

Чтобы проверить подключение, запросите сведения о кластере:

```shell
kubectl cluster-info
```

Если команда выводит URL кластера, kubectl подключается к нему.

Сообщение вида приведённого ниже означает, что kubectl настроен неверно или не может подключиться к кластеру:

```
The connection to the server <server-name:port> was refused - did you specify the right host or port?
```

Например, если вы хотите запустить кластер на своём компьютере, сначала
установите и запустите [Minikube](https://minikube.sigs.k8s.io/docs/start/), а затем повторите проверку.

Если `kubectl cluster-info` выводит URL, но доступ к кластеру всё равно не работает,
соберите диагностические сведения:

```shell
kubectl cluster-info dump
```

### Ошибка «No Auth Provider Found» {#no-auth-provider-found}

В kubectl 1.26 убрали встроенную поддержку аутентификации для управляемых кластеров Azure и Google Cloud.
Эти поставщики выпустили плагины kubectl для аутентификации. Инструкции по установке:

* Azure AKS — [плагин kubelogin](https://azure.github.io/kubelogin/).
* Google Kubernetes Engine — [плагин gke-gcloud-auth-plugin](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl#install_plugin).

У этой ошибки могут быть и другие причины.
