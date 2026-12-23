---
title: "Автодополнение kubectl в Zsh"
description: "Как настроить автодополнение команд kubectl в Zsh."
headless: true
_build:
  list: never
  render: never
  publishResources: false
---

Команда `kubectl completion zsh` генерирует скрипт автодополнения для Zsh.
Чтобы загружать его в каждом сеансе Zsh, добавьте следующую строку в `~/.zshrc`:

```zsh
source <(kubectl completion zsh)
```

Если у вас есть псевдоним для kubectl, автодополнение будет работать и для него.
Перезапустите оболочку, чтобы применить изменения.

При ошибке `2: command not found: compdef` добавьте следующие строки в начало `~/.zshrc`:

```zsh
autoload -Uz compinit
compinit
```
