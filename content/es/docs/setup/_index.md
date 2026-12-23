---
reviewers:
- brendandburns
- erictune
- mikedanese
title: Primeros pasos
main_menu: true
weight: 20
content_type: concept
no_list: true
card:
  name: setup
  weight: 20
  anchors:
  - anchor: "#entorno-de-aprendizaje"
    title: Entorno de aprendizaje
  - anchor: "#entorno-de-produccion"
    title: Entorno de producción
---

<!-- overview -->

En esta sección se describen las distintas formas de instalar y ejecutar Kubernetes.
Para elegir el tipo de instalación, ten en cuenta la facilidad de mantenimiento, la seguridad,
el control, los recursos disponibles y los conocimientos necesarios para operar y gestionar un clúster.

Puedes [descargar Kubernetes](/releases/download/) para desplegar un clúster
en tu máquina local, la nube o tu propio centro de datos.

Varios [componentes de Kubernetes](/docs/concepts/overview/components/), como {{< glossary_tooltip text="kube-apiserver" term_id="kube-apiserver" >}} o {{< glossary_tooltip text="kube-proxy" term_id="kube-proxy" >}}, también se pueden
desplegar como [imágenes de contenedor](/releases/download/#container-images) dentro del clúster.

Se **recomienda** ejecutar los componentes de Kubernetes como imágenes de contenedor siempre
que sea posible, y dejar que Kubernetes gestione esos componentes.
Los componentes que ejecutan contenedores, en particular el kubelet, no se incluyen en esta categoría.

Si prefieres no gestionar el clúster tú mismo, puedes optar por un servicio gestionado, por ejemplo, una de las
[plataformas certificadas](/docs/setup/production-environment/turnkey-solutions/).
También existen otras soluciones, estándar o personalizadas, para todo tipo de entornos en la nube
y en servidores físicos (bare metal).

<!-- body -->

## Entorno de aprendizaje

Si estás aprendiendo Kubernetes, puedes crear un clúster en tu máquina local con las herramientas
respaldadas por la comunidad de Kubernetes o con otras del ecosistema.
Consulta [Entorno de aprendizaje](/docs/setup/learning-environment/).

## Entorno de producción {#entorno-de-produccion}

Al elegir una solución para un
[entorno de producción](/docs/setup/production-environment/), decide qué partes de la
operación del clúster (o qué _abstracciones_) quieres gestionar tú y cuáles
prefieres delegar en un proveedor.

Si vas a administrar el clúster tú mismo, la herramienta con soporte oficial
para desplegar Kubernetes es [kubeadm](/docs/setup/production-environment/tools/kubeadm/).

## {{% heading "whatsnext" %}}

- [Descarga Kubernetes](/releases/download/)
- Descarga e [instala las herramientas](/docs/tasks/tools/), incluido `kubectl`
- Elige un [motor de ejecución de contenedores](/docs/setup/production-environment/container-runtimes/) para tu nuevo clúster
- Consulta las [mejores prácticas](/docs/setup/best-practices/) para configurar un clúster

Kubernetes está diseñado para que tu {{< glossary_tooltip term_id="control-plane" text="plano de control" >}}
se ejecute en Linux. En el clúster, tus aplicaciones pueden ejecutarse en Linux o en otros sistemas operativos,
como Windows.

- Aprende a [configurar clústeres con nodos Windows](/docs/concepts/windows/)
