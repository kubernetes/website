---
title: デバイス
id: device
short_description: >
  GPUや回路基板など、クラスターのノードに直接または間接的に接続された
  あらゆるリソースです。

tags:
- extension
- fundamental
---
クラスターの{{< glossary_tooltip text="ノード" term_id="node" >}}に直接または
間接的に接続された、1つ以上の
{{< glossary_tooltip text="インフラストラクチャリソース" term_id="infrastructure-resource" >}}
です。

<!--more-->

デバイスには、GPUのような市販製品もあれば、
[ASICボード](https://ja.wikipedia.org/wiki/ASIC)
のようなカスタムハードウェアもあります。接続されたデバイスは通常、
Kubernetesの{{< glossary_tooltip text="Pod" term_id="pod" >}}がデバイスに
アクセスできるようにするデバイスドライバーを必要とします。
