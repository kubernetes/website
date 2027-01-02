---
reviewers:
- lmktfy
title: Seguridad para nodos Linux
content_type: concept
weight: 40
---

<!-- overview -->

Esta página describe consideraciones de seguridad y buenas prácticas específicas del sistema operativo Linux.

<!-- body -->

## Protección de datos de Secret en los nodos

En los nodos Linux, los volúmenes respaldados en memoria (como los montajes de volúmenes
[`secret`](/docs/concepts/configuration/secret/) o los volúmenes
[`emptyDir`](/docs/reference/storage/volume-types/#emptydir) con `medium: Memory`)
se implementan con un sistema de archivos `tmpfs`.

Si tienes swap configurado y usas un kernel de Linux antiguo (o un kernel actual con una configuración de Kubernetes no compatible),
los datos de los volúmenes respaldados en **memoria** pueden escribirse en el almacenamiento persistente.

El kernel de Linux admite oficialmente la opción `noswap` desde la versión 6.3,
por lo que, si el nodo tiene swap habilitado, se recomienda usar un kernel 6.3 o posterior,
o uno que admita la opción `noswap` mediante un backport.

Consulta [gestión de la memoria swap](/docs/concepts/cluster-administration/swap-memory-management/#memory-backed-volumes)
para más información.
