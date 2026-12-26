---
title: Container Device Interface (CDI)
id: cdi
full_link: /docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/
short_description: >
  コンテナ作成時にコンテナランタイムが適用するデバイス構成を記述する
  ためのCNCFの仕様です。

aka:
tags:
- extension
---
Container Device Interface（CDI）は、コンテナ内のデバイスを構成する
方法の仕様です。KubernetesはCDIをデバイスプラグインや動的リソース
割り当てと組み合わせて使用し、ワークロードがバインドマウントや
環境変数などのデバイス設定をランタイムから受け取れるようにします。

<!--more-->

* [Device Plugins](/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/)
* [Container Device Interface](https://github.com/cncf-tags/container-device-interface)
  仕様リポジトリ
