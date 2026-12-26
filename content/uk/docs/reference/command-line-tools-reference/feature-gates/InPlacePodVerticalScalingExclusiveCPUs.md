---
title: InPlacePodVerticalScalingExclusiveCPUs
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.32"
---
Вмикає зміну розміру CPU на місці для контейнерів у Podʼах класу Guaranteed, які використовують ексклюзивні CPU, виділені статичною політикою CPU Manager. На вузлі має бути встановлено статичну політику CPU Manager. Функціональну можливість реалізовано починаючи з v1.38. У версіях від v1.32 до v1.37 ця функціональна можливість існувала, але її ще не було реалізовано.
