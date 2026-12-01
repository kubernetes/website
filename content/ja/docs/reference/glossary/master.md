---
title: マスター
id: master
short_description: >
  コントロールプレーンを実行するノードの同義語として使われる、レガシーな用語。

aka:
tags:
- fundamental
---
 コントロールプレーンをホストする{{< glossary_tooltip text="ノード" term_id="node" >}}の同義語として使われる、レガシーな用語です。

<!--more-->
この用語は、{{< glossary_tooltip text="kubeadm" term_id="kubeadm" >}}などの一部のプロビジョニングツールやマネージドサービスで今も使われており、{{< glossary_tooltip text="ノード" term_id="node" >}}に `kubernetes.io/role` で{{< glossary_tooltip text="ラベル" term_id="label" >}}を付けたり、{{< glossary_tooltip text="コントロールプレーン" term_id="control-plane" >}}の{{< glossary_tooltip text="Pod" term_id="pod" >}}の配置を制御したりします。
