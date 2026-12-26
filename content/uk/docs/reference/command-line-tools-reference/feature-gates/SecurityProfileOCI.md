---
title: SecurityProfileOCI
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє задавати `type: OCI` у `seccompProfile` Podʼа або контейнера, що завантажує профіль seccomp з реєстру OCI. Середовище виконання контейнера обʼєднує завантажений профіль із базовим, тому завантажений профіль може лише посилювати обмеження для робочого навантаження.
<!--more-->
Докладніше див. [Профілі seccomp із реєстрів OCI](/docs/concepts/security/linux-kernel-security-constraints/#seccomp-oci).
