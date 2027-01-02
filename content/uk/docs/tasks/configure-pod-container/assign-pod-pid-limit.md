---
title: Призначення обмеження PID для Podʼа
content_type: task
weight: 90
min-kubernetes-server-version: "1.38"
---

<!-- overview -->

{{< feature-state feature_gate_name="PerPodPIDLimit" >}}

На цій сторінці описано, як встановити обмеження ідентифікаторів процесів (PID) для {{< glossary_tooltip text="Podʼа" term_id="pod" >}}. Обмеження PID для окремого Podʼа визначає максимальну кількість процесів, які можуть спільно створити всі контейнери Podʼа. Це захищає вузол від форк-бомб і неконтрольованого створення процесів в одному Podʼі.

## {{% heading "prerequisites" %}} {#before-you-begin}

{{< include "task-tutorial-prereqs.md" >}}

{{< version-check >}}

Функціональну можливість [`PerPodPIDLimit`](/docs/reference/command-line-tools-reference/feature-gates/#PerPodPIDLimit) має бути ввімкнено на API-сервері та kubelet.

Вузли мають використовувати [cgroup v2](/docs/concepts/architecture/cgroups/). Kubelet відхиляє Podʼи, у яких встановлено обмеження PID, на вузлах із cgroup v1.

Якщо функціональну можливість увімкнено лише на деяких вузлах, наприклад під час поетапного оновлення, планувальник розміщує Podʼи з обмеженням PID лише на вузлах, де цю функціональну можливість увімкнено. Для цього використовується [можливість, оголошена вузлом](/docs/concepts/scheduling-eviction/node-declared-features/), яку типово ввімкнено. Планувальник не перевіряє версію cgroup.

{{< caution >}}
Якщо kubelet працює з `cgroupsPerQOS: false`, він не створює cgroups рівня Podʼа, і обмеження PID не застосовується, навіть якщо Pod допущено до роботи та він запускається.
{{< /caution >}}

{{< note >}}
Якщо на вузлі встановлено додатне значення `podPidsLimit`, фактичне обмеження дорівнює `min(node podPidsLimit, pod pids limit)`. Якщо значення `podPidsLimit` на вузлі нижче за встановлене для Podʼа, застосовується обмеження вузла. Якщо значення `podPidsLimit` на вузлі дорівнює `-1` (обмеження вузла відсутнє), безпосередньо застосовується обмеження Podʼа.
{{< /note >}}

<!-- steps -->

## Встановлення обмеження PID для Podʼа {#set-a-pid-limit-for-a-pod}

Щоб встановити обмеження PID для Podʼа, додайте `pids` у поле рівня Podʼа `spec.resources.limits`. Не можна встановлювати `pids` у полі `resources` контейнера або задавати `requests.pids`.

Нижче наведено маніфест Podʼа з обмеженням PID 1024:

{{% code_sample file="pods/resource/pod-level-pid-limit.yaml" %}}

Створіть Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/resource/pod-level-pid-limit.yaml
```

Переконайтеся, що Pod працює:

```shell
kubectl get pod pid-limit-demo
```

Перегляньте специфікацію Podʼа:

```shell
kubectl get pod pid-limit-demo --output=yaml
```

У виводі показано обмеження PID:

```yaml
spec:
  containers:
  - name: demo-container
    # ...
  resources:
    limits:
      pids: "1024"
```

## Перевірка застосування обмеження PID для Podʼа {#verify-the-pid-limit-is-enforced}

Kubelet встановлює обмеження у файлі `pids.max` групи cgroup Podʼа.

Отримайте UID Podʼа та назву вузла, на якому він працює:

```shell
kubectl get pod pid-limit-demo -o jsonpath='{.metadata.uid}{"\n"}{.spec.nodeName}{"\n"}'
```

Потім на цьому вузлі прочитайте `pids.max` із групи cgroup Podʼа. Назва cgroup містить UID Podʼа. У разі використання драйвера cgroup `systemd` дефіси в UID замінюються на символи підкреслення. Наведена команда знаходить cgroup для обох драйверів:

```shell
# Замініть <pod-uid> на UID із попередньої команди
POD_UID=<pod-uid>
find /sys/fs/cgroup -type d \( -name "*pod${POD_UID}*" -o -name "*pod${POD_UID//-/_}*" \) \
  -exec cat {}/pids.max \; -quit
```

У виводі показано фактичне обмеження:

```
1024
```

{{< note >}}
Обмеження PID встановлюється для групи cgroup рівня Podʼа, а не для cgroup кожного контейнера. Шлях залежить від класу QoS Podʼа та драйвера cgroup kubelet. Наприклад, для Podʼа класу `BestEffort`:

- з драйвером cgroup `systemd` (дефіси в UID замінено на символи підкреслення): `/sys/fs/cgroup/kubepods.slice/kubepods-besteffort.slice/kubepods-besteffort-pod<pod-uid>.slice/pids.max`
- з драйвером cgroup `cgroupfs`: `/sys/fs/cgroup/kubepods/besteffort/pod<pod-uid>/pids.max`
{{< /note >}}

## Перевірка, чи було зменшено обмеження {#check-whether-the-limit-was-capped}

Якщо обмеження Podʼа вище за `podPidsLimit` вузла, kubelet застосовує обмеження вузла та створює попереджувальну подію `PIDLimitCapped`. Щоб перевірити це:

```shell
kubectl get events --field-selector involvedObject.name=pid-limit-demo,reason=PIDLimitCapped
```

Якщо обмеження було зменшено, повідомлення події містить обидва значення, наприклад:

```
Requested PID limit 8192 exceeds node podPidsLimit; capped to 4096
```

## Очищення {#clean-up}

Видаліть Pod:

```shell
kubectl delete pod pid-limit-demo
```

## {{% heading "whatsnext" %}} {#what-s-next}

### Для розробників застосунків {#for-app-developers}

- Дізнайтеся про [ресурси рівня Podʼа](/docs/concepts/configuration/manage-resources-containers/#pod-level-resource-specification).
- Ознайомтеся з описом [обмеження PID](/docs/concepts/policy/pid-limiting/), щоб дізнатися більше.

### Для адміністраторів кластера {#for-cluster-administrators}

- Налаштуйте [обмеження PID для Podʼа](/docs/concepts/policy/pid-limiting/#pod-pid-limits) на вузлах за допомогою прапорця kubelet `--pod-max-pids` або поля конфігурації `podPidsLimit`.
- Налаштуйте [виселення на основі PID](/docs/concepts/policy/pid-limiting/#pid-based-eviction), щоб завершувати Podʼи, які використовують надто багато PID.
