---
title: "Установка инструментов"
description: Установите инструменты Kubernetes на свой компьютер.
weight: 10
no_list: true
card:
  name: tasks
  weight: 20
  anchors:
  - anchor: "#kubectl"
    title: Установка kubectl
---

{{< note >}}
Чтобы подготовить кластер для практики, см. [руководство по настройке среды обучения](/docs/setup/learning-environment/).
{{< /note >}}

## kubectl

<!-- overview -->

Инструмент командной строки [kubectl](/docs/reference/kubectl/kubectl/) позволяет
выполнять команды в кластере Kubernetes, развёртывать приложения, просматривать
ресурсы кластера и управлять ими, а также читать логи.
Полный список команд приведён в [справочнике kubectl](/docs/reference/kubectl/).

Выберите инструкцию для вашей операционной системы:

- [Установка kubectl в Linux](/docs/tasks/tools/install-kubectl-linux/)
- [Установка kubectl в macOS](/docs/tasks/tools/install-kubectl-macos/)
- [Установка kubectl в Windows](/docs/tasks/tools/install-kubectl-windows/)

## Minikube

Чтобы запустить Kubernetes на своём компьютере, см.
[руководство по установке Minikube](/docs/tasks/tools/install-minikube/).
