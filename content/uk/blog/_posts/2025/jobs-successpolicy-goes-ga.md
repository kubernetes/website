---
layout: blog
title: "Kubernetes 1.33: політика успішного виконання Job переходить у загальну доступність"
date: 2025-05-15T10:30:00-08:00
slug: kubernetes-1-33-jobs-success-policy-goes-ga
authors: >
  [Yuki Iwai](https://github.com/tenzen-y) (CyberAgent, Inc)
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

Від імені проєкту Kubernetes радий повідомити, що в межах випуску v1.33 політика _success policy_ для Job перейшла до стану загальної доступності (GA).

## Про політику успішного виконання Job {#about-job-s-success-policy}

У пакетних робочих навантаженнях може знадобитися шаблон «лідер — послідовники», наприклад [MPI](https://uk.wikipedia.org/wiki/Message_Passing_Interface), де лідер керує виконанням, зокрема життєвим циклом послідовників.

У такому разі може знадобитися позначити Job як успішно виконане, навіть якщо деякі індекси завершилися помилкою. На жаль, для Job Kubernetes із шаблоном «лідер — послідовники» без політики успішного виконання зазвичай потрібно, щоб **усі** Podʼи завершилися успішно, перш ніж Job отримає загальний статус успішного виконання.

Для Job Kubernetes API дає змогу визначити критерії дострокового завершення за допомогою поля `.spec.successPolicy` (його можна використовувати лише для [індексованих Job](/docs/concepts/workloads/controllers/job/#completion-mode)). Це поле описує набір правил: перелік успішних індексів Job або мінімальну кількість успішних індексів.

Це поле, що тепер має стабільний статус, особливо корисне для пакетних робочих навантажень наукового моделювання, ШІ/машинного навчання та високопродуктивних обчислень (HPC). Користувачі в цих сферах часто запускають численні експерименти, і для них може бути достатньо успішного виконання певної кількості завдань, а не всіх. У такому разі єдиним важливим критерієм виходу Job є помилка індексу лідера, а результати окремих Podʼів-послідовників враховуються лише опосередковано через стан індексу лідера. Крім того, послідовники не знають, коли їм можна завершити роботу.

Коли Job відповідає будь-якому правилу **Success Policy**, його позначають як успішно виконаний, а всі Podʼи, зокрема запущені, завершуються.

## Як це працює {#how-it-works}

Нижче наведено фрагмент маніфесту Job, у якому використовується `.successPolicy.rules[0].succeededCount` і показано приклад власної політики успішного виконання:

```yaml
  parallelism: 10
  completions: 10
  completionMode: Indexed
  successPolicy:
    rules:
    - succeededCount: 1
```

У цьому прикладі Job позначається як успішно виконаний після успішного завершення одного індексу незалежно від його номера. Крім того, можна обмежити номери індексів, які враховуються в `.successPolicy.rules[0].succeededCount`, за допомогою `succeededIndexes`:

```yaml
parallelism: 10
completions: 10
completionMode: Indexed
successPolicy:
  rules:
  - succeededIndexes: 0 # індекс Podʼа-лідера
    succeededCount: 1
```

Цей приклад показує, що Job буде позначено як успішно виконаний, щойно успішно завершиться Pod із певним індексом (індекс Podʼа 0).

Коли Job відповідає одному з правил `successPolicy` або досягає критеріїв `Complete`, визначених у `.spec.completions`, контролер Job у kube-controller-manager додає до статусу Job стан `SuccessCriteriaMet`. Після цього контролер Job запускає очищення та завершення Podʼів для Job зі станом `SuccessCriteriaMet`. Зрештою, Job отримує стан `Complete`, коли контролер Job завершує очищення й завершення Podʼів.

## Дізнатися більше {#learn-more}

- Прочитайте документацію про [політику успішного виконання](/docs/concepts/workloads/controllers/job/#success-policy).
- Прочитайте KEP про [політику успішного виконання/завершення Job](https://github.com/kubernetes/enhancements/tree/master/keps/sig-apps/3998-job-success-completion-policy).

## Долучайтеся {#get-involved}

Цю роботу очолила [робоча група пакетної обробки](https://github.com/kubernetes/community/tree/master/wg-batch) Kubernetes у тісній співпраці зі спільнотою [SIG Apps](https://github.com/kubernetes/community/tree/master/sig-apps).

Якщо вам цікаво працювати над новими функціями в цій сфері, підпишіться на наш канал [Slack](https://kubernetes.slack.com/messages/wg-batch) і долучайтеся до регулярних зустрічей спільноти.
