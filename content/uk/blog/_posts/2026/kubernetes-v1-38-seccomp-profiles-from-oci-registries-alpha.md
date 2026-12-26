---
layout: blog
title: "Kubernetes v1.38: Профілі seccomp з реєстрів OCI (альфа-версія)"
date: 2026-12-22T10:30:00-08:00
slug: kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha
author: >
  [Sascha Grunert](https://github.com/saschagrunert) (Red Hat)
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

[Профіль seccomp](/docs/tutorials/security/seccomp/) обмежує системні виклики, які може виконувати контейнер. У Kubernetes v1.38 Pod може отримувати профіль seccomp із реєстру OCI так само, як він отримує образи контейнерів. Якщо ввімкнено функціональну альфа можливість [SecurityProfileOCI](/docs/reference/command-line-tools-reference/feature-gates/#SecurityProfileOCI), задайте для [`seccompProfile`](/docs/reference/kubernetes-api/core/pod-v1/#SeccompProfile) значення `type: OCI` і вкажіть у `oci.ref` профіль, опублікований у реєстрі. Середовище виконання контейнерів обʼєднує завантажений профіль із базовим профілем на вузлі, тому профіль із реєстру може зробити робоче навантаження суворішим, але ніколи не послаблює його обмеження.

Для цієї функції потрібна підтримка середовища виконання контейнерів. [CRI-O](https://cri-o.io/) підтримує її, починаючи з v1.38, а підтримку [containerd](https://containerd.io/) ще розробляють (див. [підтримка середовищ виконання контейнерів](#container-runtime-support)).

## Навіщо завантажувати профілі seccomp з реєстру? {#why-pull-seccomp-profiles-from-a-registry}

Профіль seccomp типу `Localhost` має бути файлом на кожному вузлі, де може працювати Pod. Щоб доставити файл на вузол, його можна вбудувати в образ вузла, скопіювати привілейованим DaemonSet або скористатися [Security Profiles Operator](https://github.com/kubernetes-sigs/security-profiles-operator) для синхронізації. У кожному випадку профіль зберігається окремо від робочого навантаження, якому він потрібен. Він постачається за іншим графіком, а на вузлі без цього файла контейнер не може запуститися.

Реєстри вже розвʼязують цю проблему для образів. Профіль у реєстрі зберігається поруч з образами програми, має версії, може підписуватися й дзеркалюватися тими самими інструментами та завантажується з тими самими обліковими даними. Оскільки посилання закріплене за дайджестом, специфікація Podʼа точно визначає один профіль, який зміниться лише після зміни посилання.

## Як це працює {#how-it-works}

Pod або контейнер посилається на профіль так:

```yaml
securityContext:
  seccompProfile:
    type: OCI
    oci:
      ref: registry.example.com/profiles/app@sha256:<digest>
```

Поле `oci.ref` має вказувати на реєстр і бути закріпленим за дайджестом `sha256`, `sha384` або `sha512`. API-сервер відхиляє теги й посилання без реєстру.

Перш ніж kubelet створить sandbox Podʼа, він просить середовище виконання контейнерів завантажити кожен профіль через новий виклик CRI `PullSecurityProfile`, використовуючи ті самі облікові дані, що й для образів Podʼа: секрети для завантаження образів, службовий обліковий запис та втулки постачальника облікових даних. Для завантаження профілів є окрема черга з власним обмеженням паралельних завантажень засобу отримання образів, тому перевірка профілю, який уже є на вузлі, не чекатиме за великим завантаженням образу. Щоразу, коли профіль фактично завантажено, kubelet створює подію `SecurityProfilePulled`. Гістограма `kubelet_security_profile_pull_duration_seconds`, позначена тим, чи середовище виконання надало профіль зі свого сховища та який результат отримано, показує для кожного вузла з увімкненою функцією частоту використання й причини помилок завантаження.

Якщо завантаження не вдається, Pod залишається в стані `Pending` із подією `SecurityProfilePullFailed`, а kubelet повторює спробу з затримкою, як і для образів. Якщо середовище виконання відхиляє артефакт (це не профіль seccomp, він завеликий або містить неприпустимі дані), повторна спроба не допоможе, і Pod завершується з причиною `SecurityProfileRejected`. Після запуску Pod kubelet повторно завантажує профіль контейнера безпосередньо перед його створенням, наприклад під час перезапуску. У разі помилки очікуватиме лише цей контейнер, а решта Podʼів продовжить працювати.

Середовище виконання не завантажує отриманий профіль безпосередньо. Воно перетинає профіль із базовим: операція дозволена, лише якщо її дозволяють обидва профілі. Базовий профіль — це типовий профіль seccomp середовища виконання або базовий профіль, налаштований адміністратором вузла в середовищі виконання. Також можна задати `oci.baseProfile` як профіль `Localhost` на вузлі, який замінить типовий, або як `RuntimeDefault`, щоб явно вибрати типовий профіль:

```yaml
securityContext:
  seccompProfile:
    type: OCI
    oci:
      ref: registry.example.com/profiles/app@sha256:<digest>
      baseProfile:
        type: Localhost
        localhostProfile: profiles/audit.json
```

Базовий профіль `Localhost` може бути менш обмежувальним за типовий профіль середовища виконання, але це файл, установлений адміністратором вузла. Тому він не надає нічого такого, чого вже не можна було б надати з `type: Localhost`. Щоб вимагати певний базовий профіль для окремих робочих навантажень, скористайтеся політикою допуску, наприклад [ValidatingAdmissionPolicy](/docs/reference/access-authn-authz/validating-admission-policy/).

CRI-O виконує обʼєднання за допомогою бібліотеки [security-profiles-merger](https://github.com/kubernetes-sigs/security-profiles-merger), яку також можуть використовувати інші середовища виконання, щоб однаково визначати ефективний профіль. Крім того, CRI-O реєструє попередження `SecurityProfileMergeConstrained`, у якому вказано, що саме базовий профіль вилучив із завантаженого, а також підраховує такі обʼєднання за метрикою `container_runtime_crio_security_profile_merges_constrained_total`.

Kubelet також очищає дані. Він вилучає завантажені профілі, на які не посилався жоден Pod на вузлі протягом часу, довшого за значення [`imageMaximumGCAge`](/docs/reference/config-api/kubelet-config.v1beta1/#kubelet-config-k8s-io-v1beta1-KubeletConfiguration) у конфігурації. Як і для образів, типове значення 0 вимикає цю функцію.

## Планування на вузлах із підтримкою {#scheduling-onto-capable-nodes}

Не кожен вузол може завантажувати профілі seccomp. Вузол оголошує підтримку функції `SecurityProfileOCI` через [можливості, оголошені вузлом](/docs/concepts/scheduling-eviction/node-declared-features/), лише якщо її ввімкнено в kubelet і середовище виконання контейнерів повідомляє про підтримку. Планувальник розміщує Pod із `type: OCI` лише на таких вузлах. Якщо немає відповідного вузла, Pod залишається в стані `Pending`.

Pod, привʼязаний до вузла безпосередньо через `nodeName`, оминає планувальник. Kubelet v1.38 відхиляє його, якщо вузол не може його запустити: з причиною `SecurityProfileOCIUnsupported`, якщо середовище виконання не підтримує функцію, або `PodFeatureUnsupported`, якщо на цьому kubelet вимкнено функціональну можливість. Старіші kubelet не відхиляють його (див. [обмеження альфа-версії](#limitations-of-the-alpha)).

## Спробуйте {#trying-it-out}

Потрібно ввімкнути функціональну можливість `SecurityProfileOCI` на API-сервері й kubelet, а також мати середовище виконання контейнерів із підтримкою цієї функції (див. [підтримка середовищ виконання контейнерів](#container-runtime-support)).

Security Profiles Operator публікує тестові профілі на `registry.k8s.io`. Один із них забороняє `chmod`, але дозволяє всі інші виклики:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: deny-chmod
spec:
  restartPolicy: Never
  securityContext:
    seccompProfile:
      type: OCI
      oci:
        ref: registry.k8s.io/security-profiles-operator/seccomp-test-profiles@sha256:9b9d6cb98e5c58448c341628db6b20e7c4866abc53fbd5e1f5a938739b26fbe6
  containers:
  - name: test
    image: registry.k8s.io/e2e-test-images/busybox:1.37.0-2
    command:
    - sh
    - -c
    - touch /tmp/file && if chmod 600 /tmp/file; then echo allowed; else echo denied; fi
```

Коли Pod завершиться, команда `kubectl logs deny-chmod` виведе `denied`. Якщо на вузлі ще не було профілю, `kubectl events --for pod/deny-chmod` також покаже подію `SecurityProfilePulled`.

Щоб опублікувати власний профіль, передайте його як артефакт OCI, єдиним шаром якого є профіль у форматі JSON із розділу `linux.seccomp` [специфікації середовища виконання OCI](https://github.com/opencontainers/runtime-spec/blob/main/config-linux.md#seccomp), а тип медіаданих конфігурації — `application/vnd.cncf.seccomp-profile.config.v1+json`. За допомогою [ORAS](https://oras.land/) це виглядає так:

```shell
oras push --image-spec v1.0 registry.example.com/profiles/app:v1 \
  --config /dev/null:application/vnd.cncf.seccomp-profile.config.v1+json \
  profile.json:application/json
```

ORAS виводить дайджест завантаженого артефакту, який потрібно вказати в `oci.ref`. Команда `spoc push` з Security Profiles Operator створює такий самий формат для профілю у форматі JSON.

## Обмеження альфа-версії {#limitations-of-the-alpha}

- Завантажувати можна лише профілі seccomp. Підтримка AppArmor зʼявиться пізніше.
- Посилання мають бути закріплені за дайджестом.
- Привілейовані контейнери не можуть використовувати `type: OCI`, оскільки середовища виконання контейнерів не застосовують до них профілі seccomp.
- Простори імен, які відповідають стандартам безпеки Podʼів `baseline` або `restricted` ([Стандарти безпеки Podʼів](/docs/concepts/security/pod-security-standards/)), відхиляють `type: OCI`.
- Не привʼязуйте Pod із `type: OCI` до вузла, де працює kubelet старішої за v1.38 версії, наприклад за допомогою `nodeName`. Такий kubelet не розпізнає тип і запускає контейнери без профілю seccomp, у режимі `Unconfined`. Планувальник ніколи не розміщує ці Podʼи на таких вузлах, оскільки вони не оголошують підтримку функції.
- Профіль, що вже є на вузлі, доступний усім Podʼам на цьому вузлі, які посилаються на той самий дайджест, без перевірки облікових даних Podʼа. Профілі seccomp не є секретами, а завантажений профіль може лише додатково обмежити робоче навантаження. Але памʼятайте про це, якщо покладаєтеся на дозволи реєстру для обмеження використання профілю.

## Підтримка середовищ виконання контейнерів {#container-runtime-support}

Для цієї функції потрібно, щоб середовище виконання контейнерів реалізувало нові виклики CRI й повідомляло про функцію середовища виконання `seccomp_profile_oci`:

- CRI-O підтримує її, починаючи з v1.38; реалізацію внесено в [cri-o/cri-o#10382](https://github.com/cri-o/cri-o/pull/10382).
- Підтримка containerd розробляється в [containerd/containerd#14517](https://github.com/containerd/containerd/pull/14517); за нею стежать у [containerd/containerd#13546](https://github.com/containerd/containerd/issues/13546).

## Що далі? {#what-s-next}

Найраніше функція може перейти до бета-версії у Kubernetes v1.41, оскільки лише починаючи з цієї версії всі підтримувані версії kubelet відхилятимуть невідомі типи профілів seccomp, замість того щоб запускати такі контейнери в режимі `Unconfined` (див. [обмеження альфа-версії](#limitations-of-the-alpha)). Для бета-версії SIG Node планує додати профілі AppArmor, перевіряти облікові дані кожного Podʼа, що використовує профіль, який уже є на вузлі, і дозволити стандартам безпеки Podʼів `baseline` та `restricted` приймати `type: OCI`. Розширення підтримки цієї функції іншими середовищами виконання контейнерів також допоможе досягти цієї мети.

## Як дізнатися більше? {#how-can-i-learn-more}

- [KEP-6061: розповсюдження профілів безпеки на основі артефактів OCI](https://www.kubernetes.dev/resources/keps/6061/)
- [Профілі seccomp з реєстрів OCI](/docs/concepts/security/linux-kernel-security-constraints/#seccomp-oci)
- [Навчальний посібник: створення Podʼа із профілем seccomp з реєстру OCI](/docs/tutorials/security/seccomp/#seccomp-oci)

## Долучайтеся {#getting-involved}

Цю функцію розробляє [SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/), яка буде рада почути про ваш досвід:

- Slack: [#sig-node](https://kubernetes.slack.com/messages/sig-node)
- [Список розсилки](https://groups.google.com/a/kubernetes.io/g/sig-node)
- [KEP-6061](https://www.kubernetes.dev/resources/keps/6061/)
