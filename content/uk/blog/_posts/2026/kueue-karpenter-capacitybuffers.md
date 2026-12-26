---
layout: blog
title: "Kueue тепер працює з Karpenter: допуск з урахуванням доступності через CapacityBuffer"
date: 2026-12-08T10:00:00-08:00
slug: kueue-karpenter-capacitybuffers
author: >
  [Jigisha Patil](https://github.com/jigisha620) (Amazon)
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

Багато команд запускають пакетні завдання та навантаження AI/ML у кластерах, які збільшуються або зменшуються відповідно до попиту. [Kueue](https://kueue.sigs.k8s.io/) визначає, коли ці навантаження можуть стартувати, а автомасштабувач, як-от [Karpenter](https://karpenter.sh/), додає потрібні вузли. Досі Kueue міг допустити завдання до запуску ще до того, як Karpenter створить для нього вузли, адже Kueue не мав способу запросити в Karpenter ресурси та дочекатися їхньої доступності.

У Kueue v0.21 зʼявилася [перевірка допуску CapacityBuffer](https://kueue.sigs.k8s.io/docs/concepts/admission_check/capacity_buffer/) — альфа-функція, що усуває цю проблему. Тепер Kueue запитує ресурси в автомасштабувача через API [CapacityBuffer](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler/apis/capacitybuffer), який підтримує Karpenter, і допускає навантаження лише після того, як Karpenter повідомить про наявність потрібної місткості.

## Квота — це не місткість {#quota-is-not-capacity}

Kueue допускає навантаження, коли в його ClusterQueue достатньо квоти. Квота — це бюджет: вона визначає, скільки CPU, GPU та інших ресурсів може використовувати команда, але не кількість вузлів, наявних саме зараз. У кластері, що масштабується відповідно до попиту, вузли для цієї квоти можуть бути ще не створені. Наприклад, команда може мати квоту на 16 GPU, хоча в кластері взагалі немає вузлів із GPU, адже їх додають лише за потреби.

Коли Kueue допускає таке навантаження, завдання запускається та створює Podʼи, але наразі їм ніде виконуватися. Podʼи залишаються в стані `Pending`, доки не будуть готові нові вузли. Увесь цей час навантаження утримує квоту, яку могли б використати інші навантаження в черзі. Для завдання розподіленого навчання, де всі робочі процеси просуваються лише разом, ситуація ще гірша: процеси, що стартували першими, простоюють на дорогих прискорювачах, чекаючи на вузли для решти процесів.

Kueue вже розвʼязує цю проблему для [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler) за допомогою [перевірки допуску ProvisioningRequest](https://kueue.sigs.k8s.io/docs/concepts/admission_check/provisioning_request/): Kueue запитує ресурси в Cluster Autoscaler і допускає навантаження після їх надання. Karpenter не реалізує ProvisioningRequest, тому кластери з Karpenter не мали змоги змусити Kueue чекати на доступність ресурсів. Перевірка допуску CapacityBuffer переносить той самий підхід на Karpenter.

## Як це працює {#how-it-works}

CapacityBuffer просить автомасштабувач залишити в кластері місце для певної кількості Podʼів із заданою конфігурацією. Перевірка допуску CapacityBuffer використовує його, щоб Kueue чекав на доступність ресурсів:

1. Kueue, як зазвичай, резервує квоту для навантаження.
2. Kueue створює CapacityBuffer для Podʼів цього навантаження.
3. Karpenter бачить [CapacityBuffer](https://karpenter.sh/docs/concepts/capacitybuffers/) і намагається звільнити місце для Podʼів, за потреби додаючи вузли.
4. Коли Karpenter повідомляє, що в буфері є місце, Kueue допускає навантаження, і завдання запускається на доступних ресурсах. Якщо ресурси не зʼявляться до завершення налаштованого часу очікування, Kueue звільнить квоту для інших навантажень, поверне це навантаження до черги й повторить спробу пізніше.

Документація [перевірки допуску CapacityBuffer](https://kueue.sigs.k8s.io/docs/concepts/admission_check/capacity_buffer/) містить подробиці, зокрема про те, які частини навантаження отримують CapacityBuffer та через які стани проходить перевірка.

## Початок роботи {#getting-started}

Потрібні Kueue v0.21 або новіша версія з установленими альфа-API та ввімкненим функціональним перемикачем `CapacityBufferACC` [за інструкцією](https://kueue.sigs.k8s.io/docs/concepts/admission_check/capacity_buffer/#enable-the-capacitybuffer-admission-check), а також Karpenter v1.14 або новіша версія з увімкненим альфа-функціональним перемикачем `CapacityBuffer` [за інструкцією](https://karpenter.sh/docs/reference/settings/#feature-gates).

Налаштування просте. Обʼєкт CapacityBufferConfig визначає, для яких ресурсів спочатку потрібно забезпечити місткість і скільки часу на це чекати:

```yaml
apiVersion: kueue.x-k8s.io/v1alpha1
kind: CapacityBufferConfig
metadata:
  name: capacity-buffer-config
spec:
  managedResources:
  - nvidia.com/gpu
  timeoutSeconds: 600
```

Поле `timeoutSeconds` необовʼязкове. Якщо його не задано, Kueue чекатиме на ресурси без обмеження часу. Встановіть достатньо довгий час очікування, щоб вузли встигли запуститися у вашому кластері.

Обʼєкт AdmissionCheck із контролером `kueue.x-k8s.io/capacity-buffer` посилається на цю конфігурацію, а ClusterQueue містить посилання на цей AdmissionCheck. Після цього Kueue чекатиме на ресурси від Karpenter, перш ніж допускати навантаження, що запитують GPU з цієї ClusterQueue. Повне налаштування та приклад Job наведено в [документації](https://kueue.sigs.k8s.io/docs/concepts/admission_check/capacity_buffer/).

## Що далі? {#whats-next}

Перевірка допуску CapacityBuffer має статус альфа, а в [документації](https://kueue.sigs.k8s.io/docs/concepts/admission_check/capacity_buffer/#limitations) наведено її поточні обмеження. Інтеграцію можна було б покращити завдяки подальшій роботі над CapacityBuffer:

- Зараз Kueue видаляє CapacityBuffer навантаження після створення Podʼів цього навантаження. [CapacityBuffer з обмеженням місткості](https://github.com/kubernetes/autoscaler/issues/9774) дозволив би автомасштабувачу враховувати власні Podʼи навантаження в буфері, тож Kueue міг би зберігати буфер протягом усього часу роботи навантаження.
- Наразі кожен автомасштабувач по-своєму повідомляє стан CapacityBuffer. Karpenter може повідомити, що в буфері є місце, хоча нові вузли ще запускаються. Спільна умова стану для всіх автомасштабувачів повідомляла б про ресурси лише на вузлах, готових запускати Podʼи, тож Kueue міг би отримувати однаковий сигнал від будь-якого автомасштабувача з підтримкою CapacityBuffer.
- Karpenter поки не повідомляє, чи недоступні ресурси тимчасово, чи їх узагалі неможливо надати. Тому Kueue не може вирішити, чи продовжувати очікування, чи відхилити навантаження, і чекає до завершення тайм-ауту. [Сигнал про неможливість надати ресурси](https://github.com/kubernetes-sigs/karpenter/issues/3223) дозволив би Kueue відхиляти такі навантаження, а не чекати.

## Долучайтеся {#get-involved}

Проєкт описано в [KEP-5133](https://github.com/kubernetes-sigs/kueue/tree/main/keps/5133-capacity-buffer-support). Будемо раді відгукам, якщо ви спробуєте цю функцію — як про успішне використання, так і про проблеми, з якими зіткнетеся. Відгуки можна залишати в репозиторіях [Kueue](https://github.com/kubernetes-sigs/kueue/issues) або [Karpenter](https://github.com/kubernetes-sigs/karpenter/issues), а також у каналах [#wg-batch](https://kubernetes.slack.com/messages/wg-batch) чи [#karpenter](https://kubernetes.slack.com/archives/C02SFFZSA2K) у Kubernetes Slack.
