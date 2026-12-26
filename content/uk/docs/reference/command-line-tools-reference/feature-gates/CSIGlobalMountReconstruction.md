---
title: CSIGlobalMountReconstruction
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє kubelet знаходити томи [CSI](/docs/concepts/storage/volumes/#csi), які після перезапуску kubelet або вузла залишилися підготовленими на вузлі, щоб Kubernetes не відʼєднував їх до того, як kubelet зніме їх із підготовки. Підготовлений том — це том, який драйвер CSI налаштував на вузлі (`NodeStageVolume`) і ще не звільнив (`NodeUnstageVolume`). Без цієї функціональної можливості kubelet може втратити відомості про такий том. Тоді Kubernetes може відʼєднати том (`ControllerUnpublishVolume` у термінології CSI), не знявши його попередньо з підготовки, що може пошкодити дані на томі або залишити бекенд сховища в неузгодженому стані. Ця функціональна можливість впливає лише на драйвери CSI, які оголошують вузлову можливість `STAGE_UNSTAGE_VOLUME`.
