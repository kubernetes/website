---
title: ReplicationController
id: replication-controller
full_link: 
short_description: >
  レプリカ化されたアプリケーションを管理する、（非推奨の）APIオブジェクト。

aka: 
tags:
- workload
- core-object
---
レプリカ化されたアプリケーションを管理するワークロード管理{{< glossary_tooltip text="オブジェクト" term_id="object" >}}で、特定の数の{{< glossary_tooltip text="Pod" term_id="pod" >}}インスタンスが実行されていることを保証します。

<!--more-->

一部のPodが失敗したり、Podを手動で削除したり、誤って多すぎるPodが起動したりしても、コントロールプレーンが定義された数のPodが実行されていることを保証します。

{{< note >}}
ReplicationControllerは非推奨です。類似の{{< glossary_tooltip text="Deployment" term_id="deployment" >}}を参照してください。
{{< /note >}}
