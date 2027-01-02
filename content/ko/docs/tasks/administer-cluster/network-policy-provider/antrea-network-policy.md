---
title: 네트워크폴리시(NetworkPolicy)로 Antrea 사용하기
content_type: task
weight: 10
---

<!-- overview -->
이 페이지는 쿠버네티스에 Antrea CNI 플러그인을 설치하고 사용하는 방법을 살펴본다.
Antrea 프로젝트의 배경에 대해서는 [Antrea 소개](https://antrea.io/docs/)를 읽어보자.

## {{% heading "prerequisites" %}}

쿠버네티스 클러스터가 필요하다. 클러스터를 부트스트랩하려면
[kubeadm 시작하기 가이드](/docs/reference/setup-tools/kubeadm/)를 따른다.

<!-- steps -->

## kubeadm으로 Antrea 배포하기

kubeadm 환경에 Antrea를 배포하려면 [시작하기](https://github.com/vmware-tanzu/antrea/blob/main/docs/getting-started.md) 가이드를 따른다.

## {{% heading "whatsnext" %}}

클러스터가 동작하면, [네트워크 폴리시 선언하기](/docs/tasks/administer-cluster/declare-network-policy/)를 따라 쿠버네티스 네트워크폴리시를 시도해 볼 수 있다.
