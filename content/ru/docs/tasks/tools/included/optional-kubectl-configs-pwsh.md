---
title: "Автодополнение kubectl в PowerShell"
description: "Как настроить автодополнение команд kubectl в PowerShell."
headless: true
_build:
  list: never
  render: never
  publishResources: false
---

Команда `kubectl completion powershell` генерирует скрипт автодополнения для PowerShell.

Чтобы включить автодополнение во всех сеансах, добавьте следующую строку в файл профиля `$PROFILE`:

```powershell
kubectl completion powershell | Out-String | Invoke-Expression
```

Эта команда будет заново генерировать скрипт автодополнения при каждом запуске PowerShell.
Если вы хотите один раз сгенерировать скрипт и сохранить его прямо в профиле,
выполните в PowerShell:

```powershell
kubectl completion powershell >> $PROFILE
```

Автодополнение будет доступно в новом сеансе PowerShell.
