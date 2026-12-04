---
title: "Автодополнение kubectl в Fish"
description: "Как настроить автодополнение команд kubectl в Fish."
headless: true
_build:
  list: never
  render: never
  publishResources: false
---

{{< note >}}
Для автодополнения в Fish нужен kubectl версии 1.23 или новее.
{{< /note >}}

Команда `kubectl completion fish` генерирует скрипт автодополнения для Fish.
Чтобы загружать скрипт в каждом сеансе Fish, добавьте следующую строку в `~/.config/fish/config.fish`:

```shell
kubectl completion fish | source
```

Автодополнение будет доступно после перезапуска оболочки.
