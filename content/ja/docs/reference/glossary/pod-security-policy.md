---
title: Pod Security Policy
id: pod-security-policy
full_link: /ja/docs/concepts/security/pod-security-policy/
short_description: >
  Podのセキュリティ制限を強制していた、削除済みのAPI。
aka: 
tags:
- security
---
{{< glossary_tooltip term_id="pod" >}}の作成と更新の際にセキュリティ制限を強制していた、かつてのKubernetes APIです。

<!--more--> 

PodSecurityPolicyはKubernetes v1.21で非推奨となり、v1.25で削除されました。
代替として、[Pod Security Admission](/ja/docs/concepts/security/pod-security-admission/)またはサードパーティのアドミッションプラグインを使ってください。
