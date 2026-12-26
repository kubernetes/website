---
title: EvictionRequestAPI
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Вмикає API `EvictionRequest` і `Eviction` у групі API `lifecycle.k8s.io` та поле `.spec.evictionResponders` у Podʼі. Також вмикає контролери `evictionrequest-controller` і `imperative-eviction-responder-controller` у `kube-controller-manager`, які обробляють запити на виселення. Ініціатори запитів створюють `EvictionRequest`, щоб запросити коректне виселення Podʼа. Відповідачі, зареєстровані в Podʼі, можуть виконувати власну логіку, наприклад запускати заміну або переносити дані, перш ніж Pod буде завершено. Якщо жоден інший відповідач не виселить Pod, це зробить типовий відповідач за допомогою [виселення, ініційованого API](/docs/concepts/scheduling-eviction/api-eviction/).
