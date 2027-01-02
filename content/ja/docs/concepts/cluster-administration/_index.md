---
title: "クラスターの管理"
weight: 100
content_type: concept
description: >
  Kubernetesクラスターの作成や管理に関する、より低レベルな詳細情報。
no_list: true
card:
  name: setup
  weight: 60
  anchors:
  - anchor: "#securing-a-cluster"
    title: クラスターをセキュアにする
---

<!-- overview -->

このクラスター管理の概要は、Kubernetesクラスターを作成または管理するすべての人を対象としています。
Kubernetesのコア[コンセプト](/docs/concepts/)についてある程度理解していることを前提とします。

<!-- body -->

## クラスターのプランニング {#planning-a-cluster}

Kubernetesクラスターの計画、セットアップ、設定の例については、[セットアップ](/docs/setup/)のガイドを参照してください。
この記事で列挙されているソリューションは*ディストリビューション*と呼ばれます。

{{< note >}}
すべてのディストリビューションがアクティブにメンテナンスされているわけではありません。
最近のバージョンのKubernetesでテストされたディストリビューションを選択してください。
{{< /note >}}

ガイドを選択する前に、いくつかの考慮事項を挙げます。

- 自分のコンピューター上でKubernetesを試したいですか、それとも高可用性のあるマルチノードクラスターを構築したいですか？
  ニーズに最も適したディストリビューションを選択してください。
- [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine/)のような**ホストされているKubernetesクラスター**を使用しますか、それとも**自分自身でクラスターをホスト**しますか？
- 使用するクラスターは**オンプレミス**ですか、それとも**クラウド**(IaaS)ですか？
  Kubernetesはハイブリッドクラスターを直接サポートしていません。
  その代わりに、複数のクラスターをセットアップできます。
- **オンプレミスでKubernetesを構成する場合**は、どの[ネットワークモデル](/docs/concepts/cluster-administration/networking/)が最適か検討してください。
- Kubernetesを**ベアメタルのハードウェア**上で稼働させますか、それとも**仮想マシン**(VM)上で稼働させますか？
- **クラスターを稼働させたい**だけですか、それとも**Kubernetesプロジェクトのコードの活発な開発**を行う予定ですか？
  後者の場合は、活発に開発されているディストリビューションを選択してください。
  一部のディストリビューションはバイナリリリースのみを使用しますが、より多くの選択肢を提供しています。
- クラスターを稼働させるのに必要な[コンポーネント](/docs/concepts/overview/components/)についてよく理解してください。

## クラスターの管理 {#managing-a-cluster}

* [ノードの管理](/docs/concepts/architecture/nodes/)方法について学ぶ。
  * [ノードの自動スケーリング](/docs/concepts/cluster-administration/node-autoscaling/)について読む。

* 共有クラスターにおける[リソースクォータ](/docs/concepts/policy/resource-quotas/)のセットアップと管理の方法について学ぶ。

## クラスターをセキュアにする {#securing-a-cluster}

* [証明書を手動で生成する](/docs/tasks/administer-cluster/certificates/)では、さまざまなツールチェインを使用して証明書を生成する手順を説明します。

* [コンテナ環境](/docs/concepts/containers/container-environment/)では、Kubernetesノード上でkubeletが管理するコンテナの環境について説明します。

* [Kubernetes APIへのアクセスコントロール](/docs/concepts/security/controlling-access)では、Kubernetesが自身のAPIに対するアクセスコントロールをどのように実装しているかを説明します。

* [認証](/docs/reference/access-authn-authz/authentication/)では、さまざまな認証オプションを含む、Kubernetesでの認証について説明します。

* [認可](/docs/reference/access-authn-authz/authorization/)は認証とは別のものであり、HTTPリクエストの処理方法を制御します。

* [アドミッションコントローラーの使用](/docs/reference/access-authn-authz/admission-controllers/)では、認証と認可の後にKubernetes APIサーバーへのリクエストをインターセプトするプラグインについて説明します。

* [Admission Webhookのグッドプラクティス](/docs/concepts/cluster-administration/admission-webhooks-good-practices/)では、Mutating Admission WebhookとValidating Admission Webhookを設計する際のグッドプラクティスと考慮事項を提供します。

* [Kubernetesクラスターでのsysctlの使用](/docs/tasks/administer-cluster/sysctl-cluster/)では、`sysctl`コマンドラインツールを使用してカーネルパラメーターを設定する方法を管理者向けに説明します。

* [監査](/docs/tasks/debug/debug-cluster/audit/)では、Kubernetesの監査ログの扱い方について説明します。

### kubeletをセキュアにする {#securing-the-kubelet}

* [ノードとコントロールプレーン間の通信](/docs/concepts/architecture/control-plane-node-communication/)
* [TLSブートストラップ](/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
* [kubeletの認証/認可](/docs/reference/access-authn-authz/kubelet-authn-authz/)

## オプションのクラスターサービス {#optional-cluster-services}

* [DNSのインテグレーション](/docs/concepts/services-networking/dns-pod-service/)では、DNS名をKubernetes Serviceに直接名前解決する方法を説明します。

* [クラスターアクティビティのロギングと監視](/docs/concepts/cluster-administration/logging/)では、Kubernetesにおけるロギングの仕組みと実装方法について説明します。
