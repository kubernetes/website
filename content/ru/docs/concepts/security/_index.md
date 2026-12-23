---
title: "Безопасность"
weight: 85
description: >
  Концепции, которые помогают обеспечить безопасность облачных (cloud-native) рабочих нагрузок.
simple_list: true
---

Этот раздел документации Kubernetes поможет вам научиться запускать рабочие
нагрузки более безопасно, а также познакомит с ключевыми аспектами обеспечения
безопасности кластера Kubernetes.

Kubernetes основан на облачной (cloud-native) архитектуре и опирается на
рекомендации {{< glossary_tooltip text="CNCF" term_id="cncf" >}} по
информационной безопасности облачных систем.

Более широкий контекст о том, как защитить кластер и запущенные в нём приложения,
приведён на странице [Облачная безопасность и Kubernetes](/docs/concepts/security/cloud-native-security/).

## Механизмы безопасности Kubernetes {#security-mechanisms}

Kubernetes включает несколько API и средств контроля безопасности, а также
способы задавать [политики](#policies), которые могут стать частью вашей системы
управления информационной безопасностью.

### Защита управляющего слоя {#control-plane-protection}

Ключевой механизм безопасности любого кластера Kubernetes — это
[управление доступом к API Kubernetes](/docs/concepts/security/controlling-access).

Kubernetes ожидает, что вы настроите и будете использовать TLS для
[шифрования передаваемых данных](/docs/tasks/tls/managing-tls-in-a-cluster/)
внутри управляющего слоя, а также между управляющим слоем и его клиентами.
Вы также можете включить [шифрование хранимых данных](/docs/tasks/administer-cluster/encrypt-data/)
для данных, хранящихся в управляющем слое Kubernetes. Это не то же самое, что
шифрование хранимых данных ваших собственных рабочих нагрузок, которое тоже
может быть полезно.

### Секреты {#secrets}

API [Secret](/docs/concepts/configuration/secret/) обеспечивает базовую защиту
конфигурационных значений, которые требуют конфиденциальности.

### Защита рабочих нагрузок {#workload-protection}

Применяйте [стандарты безопасности подов](/docs/concepts/security/pod-security-standards/),
чтобы поды и их контейнеры были надлежащим образом изолированы. При необходимости
вы также можете задать собственную изоляцию с помощью
[RuntimeClass](/docs/concepts/containers/runtime-class).

[Сетевые политики](/docs/concepts/services-networking/network-policies/) позволяют
управлять сетевым трафиком между подами, а также между подами и сетью за
пределами кластера.

Вы можете развернуть средства контроля безопасности из более широкой экосистемы,
чтобы реализовать меры предотвращения и обнаружения угроз для подов, их
контейнеров и запускаемых в них образов.

### Контроль допуска {#admission-control}

[Контроллеры допуска](/docs/reference/access-authn-authz/admission-controllers/)
(admission controllers) — это плагины, которые перехватывают запросы к API Kubernetes и могут проверять
или изменять их на основе определённых полей запроса. Продуманная архитектура
таких контроллеров помогает избежать непредвиденных сбоев, когда API Kubernetes
меняются при обновлении версий. Рекомендации по проектированию приведены на
странице [Admission Webhook Good Practices](/docs/concepts/cluster-administration/admission-webhooks-good-practices/).

### Аудит {#auditing}

[Журналы аудита](/docs/tasks/debug/debug-cluster/audit/) Kubernetes содержат
важный для безопасности хронологический набор записей, которые документируют
последовательность действий в кластере. Кластер фиксирует действия, которые
выполняют пользователи, приложения, работающие с API Kubernetes, и сам
управляющий слой.

## Безопасность облачных провайдеров {#cloud-provider-security}

{{% thirdparty-content vendor="true" %}}

Если вы запускаете кластер Kubernetes на собственном оборудовании или у другого
облачного провайдера, обратитесь к соответствующей документации за рекомендациями
по безопасности.
Ниже приведены ссылки на документацию по безопасности некоторых популярных
облачных провайдеров:

{{< table caption="Безопасность облачных провайдеров" >}}

IaaS-провайдер        | Ссылка |
-------------------- | ------------ |
Alibaba Cloud | https://www.alibabacloud.com/trust-center |
Amazon Web Services | https://aws.amazon.com/security |
Google Cloud Platform | https://cloud.google.com/security |
Huawei Cloud | https://www.huaweicloud.com/intl/en-us/securecenter/overallsafety |
IBM Cloud | https://www.ibm.com/cloud/security |
Microsoft Azure | https://docs.microsoft.com/en-us/azure/security/azure-security |
Oracle Cloud Infrastructure | https://www.oracle.com/security |
Tencent Cloud | https://www.tencentcloud.com/solutions/data-security-and-information-protection |
VMware vSphere | https://www.vmware.com/solutions/security/hardening-guides |

{{< /table >}}

## Политики {#policies}

Вы можете задавать политики безопасности с помощью встроенных механизмов
Kubernetes, например [NetworkPolicy](/docs/concepts/services-networking/network-policies/)
(декларативное управление фильтрацией сетевых пакетов) или
[ValidatingAdmissionPolicy](/docs/reference/access-authn-authz/validating-admission-policy/)
(декларативные ограничения на изменения, которые можно вносить через API
Kubernetes).

Кроме того, можно использовать реализации политик из более широкой экосистемы
Kubernetes. Kubernetes предоставляет механизмы расширения, с помощью которых
проекты экосистемы реализуют собственные средства контроля: проверку исходного
кода, одобрение образов контейнеров, управление доступом к API, работу с сетью и
многое другое.

Подробнее о механизмах политик в Kubernetes читайте на странице
[Политики](/docs/concepts/policy/).

## {{% heading "whatsnext" %}}

Связанные темы безопасности Kubernetes:

* [Защита кластера](/docs/tasks/administer-cluster/securing-a-cluster/)
* [Известные уязвимости](/docs/reference/issues-security/official-cve-feed/)
  в Kubernetes (и ссылки на дополнительную информацию)
* [Шифрование передаваемых данных](/docs/tasks/tls/managing-tls-in-a-cluster/) для управляющего слоя
* [Шифрование хранимых данных](/docs/tasks/administer-cluster/encrypt-data/)
* [Управление доступом к API Kubernetes](/docs/concepts/security/controlling-access)
* [Сетевые политики](/docs/concepts/services-networking/network-policies/) для подов
* [Секреты в Kubernetes](/docs/concepts/configuration/secret/)
* [Стандарты безопасности подов](/docs/concepts/security/pod-security-standards/)
* [RuntimeClass](/docs/concepts/containers/runtime-class)

Контекст:

<!-- if changing this, also edit the front matter of content/en/docs/concepts/security/cloud-native-security.md to match; check the no_list setting -->
* [Облачная безопасность и Kubernetes](/docs/concepts/security/cloud-native-security/)

Сертификация:

* Сертификация [Certified Kubernetes Security Specialist](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/)
  и официальный учебный курс.

Другие страницы этого раздела:
