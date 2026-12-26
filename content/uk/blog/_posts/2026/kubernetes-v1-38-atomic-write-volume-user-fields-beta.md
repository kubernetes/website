---
layout: blog
title: "Kubernetes v1.38: Кращий спосіб налаштування власника файлів у томах"
slug: kubernetes-v1-38-atomic-write-volume-user-fields-beta
date: 2026-12-18T10:30:00-08:00
author: >
  [Gavin Lam](https://github.com/gavinkflam)
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

У нещодавньому випуску Kubernetes v1.38 поля власника файлів (UID) для томів `configMap`, `secret`, `downwardAPI` і `projected` перейшли до бета-версії.

Цю функцію типово ввімкнено за допомогою функціональної можливості `AtomicWriteVolumeUserFields`.

## Проблема {#the-problem}

Багатьом популярним програмам потрібен суворий контроль власників файлів, наприклад для [ключових файлів][mongodb-key-files] набору реплік MongoDB і [ключів вузла][sshd-host-keys] SSHD. Наявна реалізація створює файли, власником яких є root, що не відповідає таким вимогам. Відомий обхідний шлях — запускати `initContainers` від імені root, щоб виконати `chown`.

Однак цей обхідний шлях непридатний у кластерах, де Podʼи мають відповідати [_обмеженому_][pss-restricted] стандарту безпеки Podʼів. Вимога відповідності обмеженому стандарту означає, що всі контейнери, зокрема init-контейнери й sidecar-контейнери, мають запускатися не від root і відкидати всі можливості Linux (capabilities). Тому такий обхідний шлях неможливий.

Навіть у менш захищених кластерах цей спосіб із init-контейнерами створює зайві труднощі та витрати на обслуговування.

[mongodb-key-files]: https://www.mongodb.com/docs/manual/tutorial/enforce-keyfile-access-control-in-existing-replica-set/#enforce-keyfile-access-control-on-existing-replica-set
[sshd-host-keys]: https://man.openbsd.org/sshd_config#HostKey
[pss-restricted]: /uk/docs/concepts/security/pod-security-standards/#restricted

## Як це працює {#how-it-works}

Якщо на рівні тому вказано `defaultUser`, під час створення він задає UID власника для всіх файлів даних тому. На рівні окремого елемента поле `user` керує UID власника цього файлу та має пріоритет над `defaultUser`.

У наведеному нижче прикладі показано, як за новими полями користувача визначається UID власника файлу.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-user-fields-example
spec:
  containers:
  - name: test
    image: busybox:1.28
    command: ['sh', '-c', 'echo "The app is running!" && tail -f /dev/null']
    volumeMounts:
    - name: vol-a
      mountPath: /mnt/volA
    - name: vol-b
      mountPath: /mnt/volB
    - name: vol-c
      mountPath: /mnt/volC
  volumes:
  - name: vol-a
    configMap:
      defaultUser: 1000
      name: cm1
      items:
      - key: foo # Власник=defaultUser
        path: foo
      - key: bar # Власник=user
        path: bar
        user: 1001
  - name: vol-b
    secret: # Власник=defaultUser
      defaultUser: 1000
      secretName: secret1
  - name: vol-c
    projected:
      sources:
      - secret:
          name: secret2
          items:
          - key: moo # Власник=root
            path: moo
          - key: baa # Власник=user
            path: baa
            user: 1000
```

## Як дізнатися більше? {#how-can-i-learn-more}

Див. розділ [Власник файлів (UID)](/docs/concepts/storage/volumes/#user-ownership-uid) у документації про томи.

Також можна прочитати пропозицію щодо покращення — [KEP-5936](https://www.kubernetes.dev/resources/keps/5936/).
