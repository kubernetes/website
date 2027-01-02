---
content_type: "reference"
title: Kubelet Systemd Watchdog
weight: 80
math: true # for a division by 2
---

{{< feature-state feature_gate_name="SystemdWatchdog" >}}

Linuxノードでは、Kubernetes {{< skew currentVersion >}}は、障害が発生したkubeletをオペレーティングシステムのスーパーバイザーが復旧できるように、[systemd](https://systemd.io/)との統合をサポートしています。
この統合は、デフォルトでは有効になっていません。
ヘルスチェックのためにkubeletの`/healthz`エンドポイントへ定期的にリクエストする方法の代わりとして使用できます。
kubeletがタイムアウト期間以内にwatchdogに応答しない場合、watchdogはkubeletを強制終了します。

systemdのwatchdogは、サービスに対して、*keep-alive*シグナルをsystemdプロセスへ定期的に送信するよう要求することで機能します。
指定されたタイムアウト期間以内にシグナルが受信されない場合、サービスは応答していないとみなされ、終了されます。
その後、サービスは設定に従って再起動できます。

## 設定 {#configuration}

systemdのwatchdogを使用するには、kubeletサービスのユニットファイルの`[Service]`セクションで、`WatchdogSec`パラメーターを設定する必要があります:
```
[Service]
WatchdogSec=30s
```

`WatchdogSec=30s`という設定は、サービスのwatchdogタイムアウトが30秒であることを表しています。
kubelet内では、`WATCHDOG=1`(keep-aliveメッセージ)を送信するために、`sd_notify()`関数が\\( WatchdogSec \div 2\\)の間隔で呼び出されます。
タイムアウト期間以内にwatchdogへシグナルが送信されない場合、kubeletは強制終了されます。
`Restart`を"always"、"on-failure"、"on-watchdog"、または"on-abnormal"に設定すると、サービスが確実に自動で再起動されるようになります。

systemdの設定に関するいくつかの詳細:

1. systemdの`WatchdogSec`の値を0に設定するか、設定を省略した場合、このユニットではsystemdのwatchdogは有効になりません。
2. kubeletがサポートするwatchdog期間の最小値は1.0秒です。
   これは、kubeletが予期せず強制終了されるのを防ぐためです。
   systemdのユニット定義では、`WatchdogSec`の値を1秒より短い期間に設定できますが、Kubernetesは1秒より短い間隔をサポートしていません。
   タイムアウトは、整数の秒数である必要はありません。
3. Kubernetesプロジェクトは、`WatchdogSec`を約15秒の期間に設定することを提案しています。
   10分より長い期間もサポートされていますが、明示的に**推奨されません**。

### 設定例 {#example-configuration}
```systemd
[Unit]
Description=kubelet: The Kubernetes Node Agent
Documentation=https://kubernetes.io/docs/home/
Wants=network-online.target
After=network-online.target

[Service]
ExecStart=/usr/bin/kubelet
# Configures the watchdog timeout
WatchdogSec=30s
Restart=on-failure
StartLimitInterval=0
RestartSec=10

[Install]
WantedBy=multi-user.target
```
## {{% heading "whatsnext" %}}
systemdの設定の詳細については、[systemdのドキュメント](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html#WatchdogSec=)を参照してください。
