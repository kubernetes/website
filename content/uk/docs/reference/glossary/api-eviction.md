---
title: Виселення, ініційоване API
id: api-eviction
full_link: /docs/concepts/scheduling-eviction/api-eviction/
short_description: >
  Виселення, ініційоване API, — це процес надсилання обʼєкта Eviction через Eviction API до субресурсу виселення Podʼа, що запускає коректне завершення роботи Podʼа.
aka:
- API-initiated eviction
tags:
- operation
---

Виселення, ініційоване API, — це процес, під час якого ви використовуєте [Eviction API](/docs/reference/generated/kubernetes-api/{{<param "version">}}/#create-eviction-pod-v1-core), щоб надіслати обʼєкт `Eviction` до субресурсу `pods/<name>/eviction`, що запускає коректне завершення роботи Podʼа.

<!--more-->

Ви можете запросити виселення, безпосередньо викликавши Eviction API за допомогою клієнта kube-apiserver, як-от команди `kubectl drain`. Якщо виселення дозволене, API-сервер завершує роботу Podʼа.

Виселення, ініційовані API, дотримуються налаштованих вами [`PodDisruptionBudgets`](/docs/tasks/run-application/configure-pdb/) і [`terminationGracePeriodSeconds`](/docs/concepts/workloads/pods/pod-termination/).

Виселення, ініційоване API, — це не те саме, що [виселення внаслідок тиску на вузол](/docs/concepts/scheduling-eviction/node-pressure-eviction/).

Альтернативним підходом є [API EvictionRequest](/docs/concepts/scheduling-eviction/evictionrequest-api/), за допомогою якого можна декларативно й асинхронно запитати виселення.

* Докладніше дивіться в розділі [Виселення, ініційоване API](/docs/concepts/scheduling-eviction/api-eviction/).
