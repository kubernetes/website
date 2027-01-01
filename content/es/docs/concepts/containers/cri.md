---
title: Container Runtime Interface (CRI)
content_type: concept
weight: 60
---

<!-- overview -->

La CRI es una interfaz de plugin que permite al kubelet utilizar una amplia variedad de
motores de ejecución de contenedores, sin necesidad de recompilar los componentes del clúster.

Necesitas un
{{<glossary_tooltip text="motor de ejecución de contenedores" term_id="container-runtime">}} funcional en
cada nodo de tu clúster, para que el
{{< glossary_tooltip text="kubelet" term_id="kubelet" >}} pueda iniciar
{{< glossary_tooltip text="Pods" term_id="pod" >}} y sus contenedores.

{{< glossary_definition prepend="La Container Runtime Interface (CRI) es" term_id="container-runtime-interface" length="all" >}}

<!-- body -->

## La API {#api}

{{< feature-state for_k8s_version="v1.23" state="stable" >}}

El kubelet actúa como cliente cuando se conecta al motor de ejecución de contenedores mediante gRPC.
Los endpoints del servicio de motor de ejecución y del servicio de imágenes deben estar disponibles en el motor de ejecución de
contenedores, que se puede configurar por separado dentro del kubelet usando la
[flag de línea de comandos](/docs/reference/command-line-tools-reference/kubelet/)
`--container-runtime-endpoint`.

Para Kubernetes v1.26 y posteriores, el kubelet requiere que el motor de ejecución de contenedores
soporte la API `v1` de CRI. Si un motor de ejecución de contenedores no soporta la API `v1`,
el kubelet no registrará el nodo.

## Actualización

Al actualizar la versión de Kubernetes en un nodo, el kubelet se reinicia. Si el
motor de ejecución de contenedores no soporta la API `v1` de CRI, el kubelet no podrá
registrarse y notificará un error. Si se requiere una reconexión gRPC porque el motor
de ejecución de contenedores se actualizó, este debe soportar la API `v1` de CRI para que la
conexión se realice correctamente. Esto podría requerir reiniciar el kubelet después de
configurar correctamente el motor de ejecución de contenedores.

## Listado en streaming {#list-streaming}

{{< feature-state feature_gate_name="CRIListStreaming" >}}

Los RPC de listado estándar de CRI (`ListContainers`, `ListPodSandbox`, `ListImages`) devuelven
todos los resultados en una sola respuesta unaria. En nodos con una gran cantidad de contenedores
(por ejemplo, más de unos 10.000, incluidos los que están en ejecución y los detenidos), estas
respuestas pueden superar el límite predeterminado de gRPC de 16 MiB por mensaje, lo que hace que el kubelet
falle al reconciliar el estado con el motor de ejecución de contenedores.

Con el feature gate `CRIListStreaming` habilitado, el kubelet utiliza RPC de streaming
del lado del servidor (como `StreamContainers`, `StreamPodSandboxes`,
`StreamImages`) que permiten al motor de ejecución de contenedores dividir los resultados
en varios mensajes de respuesta, evitando el límite de tamaño por mensaje. Esto es
especialmente útil para:

- Entornos con alta rotación de contenedores (sistemas de CI/CD)
- Cargas de trabajo de procesamiento por lotes a gran escala

Si el motor de ejecución de contenedores no soporta RPC de streaming, el kubelet
recurre automáticamente a los RPC unarios estándar para mantener la compatibilidad
con versiones anteriores.

## {{% heading "whatsnext" %}}

- Aprende más sobre la [definición del protocolo](https://github.com/kubernetes/cri-api/blob/v0.33.1/pkg/apis/runtime/v1/api.proto) de CRI.
