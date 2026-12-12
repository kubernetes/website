---
reviewers:
- erictune
- thockin
title: Imágenes
content_type: concept
weight: 10
hide_summary: true # Se lista por separado en el índice de la sección
---

<!-- overview -->

Una imagen de contenedor representa datos binarios que encapsulan una aplicación y todas sus
dependencias de software. Las imágenes de contenedor son paquetes de software ejecutables que pueden ejecutarse
de forma independiente y que hacen suposiciones muy bien definidas sobre su entorno de ejecución.

Normalmente creas una imagen de contenedor de tu aplicación y la subes a un registro
antes de hacer referencia a ella en un {{< glossary_tooltip text="Pod" term_id="pod" >}}.

Esta página ofrece una descripción general del concepto de imagen de contenedor.

{{< note >}}
Si buscas las imágenes de contenedor de una versión de Kubernetes
(como la v{{< skew latestVersion >}}, la última versión menor),
visita [Descargar Kubernetes](https://kubernetes.io/releases/download/).
{{< /note >}}

<!-- body -->

## Nombres de imágenes {#image-names}

Las imágenes de contenedor suelen recibir un nombre como `pause`, `example/mycontainer` o `kube-apiserver`.
Las imágenes también pueden incluir el nombre de host de un registro, por ejemplo: `fictional.registry.example/imagename`,
y posiblemente también un número de puerto, por ejemplo: `fictional.registry.example:10443/imagename`.

Si no especificas el nombre de host de un registro, Kubernetes asume que te refieres al [registro público de Docker](https://hub.docker.com/).
Puedes cambiar este comportamiento estableciendo un registro de imágenes predeterminado en la configuración del
[motor de ejecución de contenedores](/docs/setup/production-environment/container-runtimes/).

Después de la parte del nombre de la imagen, puedes añadir una _etiqueta_ (_tag_) o un _digest_ (de la misma forma que lo harías al usar comandos
como `docker` o `podman`). Las etiquetas te permiten identificar diferentes versiones de la misma serie de imágenes.
Los digests son un identificador único de una versión específica de una imagen. Los digests son hashes del contenido de la imagen
y son inmutables. Las etiquetas pueden moverse para apuntar a imágenes diferentes, pero los digests son fijos.

Las etiquetas de imagen están formadas por letras minúsculas y mayúsculas, dígitos, guiones bajos (`_`),
puntos (`.`) y guiones (`-`). Una etiqueta puede tener hasta 128 caracteres y debe
cumplir el siguiente patrón de expresión regular: `[a-zA-Z0-9_][a-zA-Z0-9._-]{0,127}`.
Puedes leer más al respecto y encontrar la expresión regular de validación en la
[especificación OCI Distribution](https://github.com/opencontainers/distribution-spec/blob/master/spec.md#workflow-categories).
Si no especificas una etiqueta, Kubernetes asume que te refieres a la etiqueta `latest`.

Los digests de imagen están formados por un algoritmo de hash (como `sha256`) y un valor de hash. Por ejemplo:
`sha256:1ff6c18fbef2045af6b9c16bf034cc421a29027b800e4f9b68ae9b1cb3e9ae07`.
Puedes encontrar más información sobre el formato de los digests en la
[especificación OCI Image](https://github.com/opencontainers/image-spec/blob/master/descriptor.md#digests).

Algunos ejemplos de nombres de imagen que Kubernetes puede usar son:

- `busybox` &mdash; Solo el nombre de la imagen, sin etiqueta ni digest. Kubernetes usará el registro
    público de Docker y la etiqueta latest. Equivale a `docker.io/library/busybox:latest`.
- `busybox:1.32.0` &mdash; Nombre de imagen con etiqueta. Kubernetes usará el registro
    público de Docker. Equivale a `docker.io/library/busybox:1.32.0`.
- `registry.k8s.io/pause:latest` &mdash; Nombre de imagen con un registro personalizado y la etiqueta latest.
- `registry.k8s.io/pause:3.5` &mdash; Nombre de imagen con un registro personalizado y una etiqueta distinta de latest.
- `registry.k8s.io/pause@sha256:1ff6c18fbef2045af6b9c16bf034cc421a29027b800e4f9b68ae9b1cb3e9ae07` &mdash;
    Nombre de imagen con digest.
- `registry.k8s.io/pause:3.5@sha256:1ff6c18fbef2045af6b9c16bf034cc421a29027b800e4f9b68ae9b1cb3e9ae07` &mdash;
    Nombre de imagen con etiqueta y digest. Solo se usará el digest para descargar la imagen.

## Actualizar imágenes {#updating-images}

Cuando creas por primera vez un {{< glossary_tooltip text="Deployment" term_id="deployment" >}},
un {{< glossary_tooltip text="StatefulSet" term_id="statefulset" >}}, un Pod u otro
objeto que incluya un PodTemplate, y no se especificó explícitamente una política de descarga,
de forma predeterminada la política de descarga de todos los contenedores de ese Pod se establece en
`IfNotPresent`. Esta política hace que el
{{< glossary_tooltip text="kubelet" term_id="kubelet" >}} omita la descarga de una
imagen si ya existe.

### Política de descarga de imágenes {#image-pull-policy}

La `imagePullPolicy` de un contenedor y la etiqueta de la imagen afectan a _cuándo_ el
[kubelet](/docs/reference/command-line-tools-reference/kubelet/) intenta descargar
la imagen especificada.

Esta es una lista de los valores que puedes establecer para `imagePullPolicy` y los efectos
que tienen:

`IfNotPresent`
: la imagen se descarga solo si no está ya presente localmente.

`Always`
: cada vez que el kubelet inicia un contenedor, el kubelet solicita al
  {{< glossary_tooltip text="motor de ejecución de contenedores" term_id="container-runtime" >}}
  que descargue la imagen. El motor de ejecución de contenedores contacta con el registro, resuelve
  la etiqueta o el nombre de la imagen a un
  [digest](https://docs.docker.com/engine/reference/commandline/pull/#pull-an-image-by-digest-immutable-identifier)
  y descarga las capas que no estén ya almacenadas en la caché local.
  Si todas las capas ya están presentes, el motor de ejecución de contenedores usa la imagen
  almacenada en caché sin volver a descargarla. El propio kubelet no comprueba
  si la imagen está almacenada localmente en caché; siempre delega esa tarea en el
  motor de ejecución de contenedores.

`Never`
: el kubelet no intenta obtener la imagen. Si la imagen ya está presente localmente
  de alguna forma, el kubelet intenta iniciar el contenedor; de lo contrario, el inicio falla.
  Consulta [imágenes descargadas previamente](#pre-pulled-images) para más detalles.

La semántica de caché del motor de ejecución de contenedores hace que incluso
`imagePullPolicy: Always` sea eficiente, siempre que el registro sea accesible de forma fiable.
El motor de ejecución de contenedores puede detectar que las capas de la imagen ya existen en el nodo,
de modo que no necesitan descargarse de nuevo.

{{< note >}}
Deberías evitar usar la etiqueta `:latest` al desplegar contenedores en producción, ya que
es más difícil saber qué versión de la imagen se está ejecutando y más complicado
revertir los cambios correctamente.

En su lugar, especifica una etiqueta significativa, como `v1.42.0`, o un digest, o ambos.
{{< /note >}}

Para asegurarte de que el Pod siempre usa la misma versión de una imagen de contenedor, puedes especificar
el digest de la imagen;
sustituye `<image-name>:<tag>` por `<image-name>@<digest>`
(por ejemplo, `image@sha256:45b23dee08af5e43a7fea6c4cf9c25ccf269ee113168c19722f87876677c5cb2`).

Al usar etiquetas de imagen, si el registro de imágenes cambiara el código que representa la etiqueta
de esa imagen, podrías acabar con una mezcla de Pods que ejecutan el código antiguo y el nuevo. Un digest de imagen
identifica de forma única una versión específica de la imagen, por lo que Kubernetes ejecuta el mismo código cada vez
que inicia un contenedor con ese nombre de imagen y ese digest especificados. Especificar una imagen mediante un digest
fija el código que ejecutas, de modo que un cambio en el registro no puede provocar esa mezcla de versiones.

Existen [controladores de admisión](/docs/reference/access-authn-authz/admission-controllers/) de terceros
que modifican los Pods (y los PodTemplates) cuando se crean, de modo que la
carga de trabajo en ejecución se define a partir de un digest de imagen en lugar de una etiqueta.
Esto puede resultar útil si quieres asegurarte de que toda tu carga de trabajo
ejecuta el mismo código, independientemente de los cambios de etiquetas que se produzcan en el registro.

#### Política de descarga de imágenes predeterminada {#imagepullpolicy-defaulting}

Cuando tú (o un controlador) envías un nuevo Pod al servidor de API, tu clúster establece el
campo `imagePullPolicy` cuando se cumplen determinadas condiciones:

- si omites el campo `imagePullPolicy` y especificas el digest de la
  imagen de contenedor, `imagePullPolicy` se establece automáticamente en `IfNotPresent`.
- si omites el campo `imagePullPolicy` y la etiqueta de la imagen de contenedor es
  `:latest`, `imagePullPolicy` se establece automáticamente en `Always`.
- si omites el campo `imagePullPolicy` y no especificas la etiqueta de la
  imagen de contenedor, `imagePullPolicy` se establece automáticamente en `Always`.
- si omites el campo `imagePullPolicy` y especificas una etiqueta para la imagen
  de contenedor que no es `:latest`, `imagePullPolicy` se establece automáticamente en
  `IfNotPresent`.

{{< note >}}
El valor de `imagePullPolicy` del contenedor siempre se establece cuando el objeto se
_crea_ por primera vez, y no se actualiza si la etiqueta o el digest de la imagen cambian más adelante.

Por ejemplo, si creas un Deployment con una imagen cuya etiqueta _no_ es
`:latest`, y más tarde actualizas la imagen de ese Deployment a una etiqueta `:latest`, el
campo `imagePullPolicy` _no_ cambiará a `Always`. Debes cambiar manualmente
la política de descarga de cualquier objeto después de su creación inicial.
{{< /note >}}

#### Forzar la descarga de imágenes {#required-image-pull}

Si quieres forzar siempre la descarga, puedes hacer una de las siguientes acciones:

- Establecer la `imagePullPolicy` del contenedor en `Always`.
- Omitir `imagePullPolicy` y usar `:latest` como etiqueta de la imagen;
  Kubernetes establecerá la política en `Always` cuando envíes el Pod.
- Omitir `imagePullPolicy` y la etiqueta de la imagen;
  Kubernetes establecerá la política en `Always` cuando envíes el Pod.
- Habilitar el controlador de admisión
  [AlwaysPullImages](/docs/reference/access-authn-authz/admission-controllers/#alwayspullimages).

### ImagePullBackOff {#imagepullbackoff}

Cuando un kubelet empieza a crear contenedores para un Pod usando un motor de ejecución de contenedores,
es posible que el contenedor esté en estado [Waiting](/docs/concepts/workloads/pods/pod-lifecycle/#container-state-waiting)
debido a `ImagePullBackOff`.

El estado `ImagePullBackOff` significa que un contenedor no pudo iniciarse porque Kubernetes
no pudo descargar una imagen de contenedor (por motivos como un nombre de imagen no válido, o una descarga
desde un registro privado sin `imagePullSecret`). La parte `BackOff` indica
que Kubernetes seguirá intentando descargar la imagen, con un tiempo de espera cada vez mayor entre intentos.

Kubernetes aumenta el tiempo de espera entre cada intento hasta alcanzar un límite predefinido,
que es de 300 segundos (5 minutos).

### Descarga de imágenes por RuntimeClass {#image-pull-per-runtime-class}

{{< feature-state feature_gate_name="RuntimeClassInImageCriApi" >}}
Kubernetes incluye soporte alfa para descargar imágenes en función de la RuntimeClass de un Pod.

Si habilitas la [feature gate](/docs/reference/command-line-tools-reference/feature-gates/) `RuntimeClassInImageCriApi`,
el kubelet hace referencia a las imágenes de contenedor mediante una tupla formada por el nombre de la imagen y el manejador del motor de ejecución (_runtime handler_),
en lugar de solo mediante el nombre o el digest de la imagen. Tu
{{< glossary_tooltip text="motor de ejecución de contenedores" term_id="container-runtime" >}}
puede adaptar su comportamiento en función del manejador seleccionado.
Descargar imágenes en función de la RuntimeClass es útil para contenedores basados en máquinas virtuales, como
los contenedores Hyper-V de Windows.

## Descargas de imágenes en serie y en paralelo {#serial-and-parallel-image-pulls}

De forma predeterminada, el kubelet descarga las imágenes en serie. Es decir, el kubelet envía
solo una solicitud de descarga de imagen al servicio de imágenes a la vez. Las demás solicitudes
de descarga tienen que esperar hasta que se complete la que se está procesando.

Los nodos toman las decisiones de descarga de imágenes de forma aislada. Incluso cuando usas descargas
de imágenes en serie, dos nodos diferentes pueden descargar la misma imagen en paralelo.

Si quieres habilitar las descargas de imágenes en paralelo, puedes establecer el campo
`serializeImagePulls` en false en la [configuración del kubelet](/docs/reference/config-api/kubelet-config.v1beta1/).
Con `serializeImagePulls` establecido en false, las solicitudes de descarga de imágenes se envían inmediatamente al servicio de imágenes,
y se descargan varias imágenes al mismo tiempo.

Al habilitar las descargas de imágenes en paralelo, asegúrate de que el servicio de imágenes de tu motor de ejecución
de contenedores pueda gestionar descargas en paralelo.

El kubelet nunca descarga varias imágenes en paralelo para un mismo Pod. Por ejemplo,
si tienes un Pod con un contenedor de inicialización y un contenedor de aplicación, las descargas
de las imágenes de los dos contenedores no se harán en paralelo. Sin embargo, si tienes dos
Pods que usan imágenes diferentes y la funcionalidad de descarga en paralelo está habilitada,
el kubelet descargará las imágenes en paralelo para los dos Pods diferentes.

### Número máximo de descargas de imágenes en paralelo {#maximum-parallel-image-pulls}

{{< feature-state for_k8s_version="v1.35" state="stable" >}}

Cuando `serializeImagePulls` se establece en false, el kubelet no impone de forma predeterminada ningún límite
al número máximo de imágenes que se descargan al mismo tiempo. Si quieres
limitar el número de descargas de imágenes en paralelo, puedes establecer el campo `maxParallelImagePulls`
en la configuración del kubelet. Con `maxParallelImagePulls` establecido en _n_, solo se pueden descargar
_n_ imágenes al mismo tiempo, y cualquier descarga de imagen que supere _n_ tendrá que
esperar hasta que se complete al menos una de las descargas en curso.

Limitar el número de descargas de imágenes en paralelo evita que la descarga de imágenes consuma
demasiado ancho de banda de red o E/S de disco cuando la descarga en paralelo está habilitada.

Puedes establecer `maxParallelImagePulls` en un número positivo mayor o
igual que 1. Si estableces `maxParallelImagePulls` en un valor mayor o igual que 2,
debes establecer `serializeImagePulls` en false. El kubelet no se iniciará
si el valor de `maxParallelImagePulls` no es válido.

## Imágenes multiarquitectura con índices de imágenes {#multi-architecture-images-with-image-indexes}

Además de proporcionar imágenes binarias, un registro de contenedores también puede servir un
[índice de imágenes de contenedor](https://github.com/opencontainers/image-spec/blob/master/image-index.md).
Un índice de imágenes puede apuntar a varios [manifiestos de imagen](https://github.com/opencontainers/image-spec/blob/master/manifest.md)
para las versiones específicas de cada arquitectura de un contenedor. La idea es que puedas tener
un nombre para una imagen (por ejemplo: `pause`, `example/mycontainer`, `kube-apiserver`)
y permitir que distintos sistemas obtengan la imagen binaria adecuada para la arquitectura
de la máquina que usan.

El proyecto Kubernetes suele crear imágenes de contenedor para sus versiones con
nombres que incluyen el sufijo `-$(ARCH)`. Por compatibilidad con versiones anteriores, genera
las imágenes antiguas con sufijos. Por ejemplo, una imagen llamada `pause` sería una
imagen multiarquitectura que contiene manifiestos para todas las arquitecturas compatibles,
mientras que `pause-amd64` sería una versión compatible con configuraciones anteriores,
o con archivos YAML que tienen nombres de imagen con sufijos escritos directamente en el código.

## Usar un registro privado {#using-a-private-registry}

Los registros privados pueden requerir autenticación para poder descubrir o descargar
imágenes de ellos.
Las credenciales pueden proporcionarse de varias formas:

- [Especificar `imagePullSecrets` al definir un Pod](#specifying-imagepullsecrets-on-a-pod)

  Solo los Pods que proporcionan sus propias claves pueden acceder al registro privado.

- [Configurar los nodos para autenticarse en un registro privado](#configuring-nodes-to-authenticate-to-a-private-registry)
  - Todos los Pods pueden leer cualquier registro privado configurado.
  - Requiere que el administrador del clúster configure los nodos.
- Usar un plugin _proveedor de credenciales del kubelet_ para [obtener dinámicamente credenciales para registros privados](#kubelet-credential-provider)

  El kubelet puede configurarse para usar un plugin exec de proveedor de credenciales para el
  registro privado correspondiente.

- [Imágenes descargadas previamente](#pre-pulled-images)
  - Todos los Pods pueden usar cualquier imagen almacenada en caché en un nodo.
  - Requiere acceso root a todos los nodos para configurarlo.
- Extensiones específicas del proveedor o locales

  Si usas una configuración de nodos personalizada, tú (o tu proveedor de nube) puedes
  implementar tu propio mecanismo para autenticar el nodo en el registro de contenedores.

Estas opciones se explican con más detalle a continuación.

### Especificar `imagePullSecrets` en un Pod {#specifying-imagepullsecrets-on-a-pod}

{{< note >}}
Este es el enfoque recomendado para ejecutar contenedores basados en imágenes
de registros privados.
{{< /note >}}

Kubernetes admite especificar claves de registros de imágenes de contenedor en un Pod.
Todos los `imagePullSecrets` deben ser Secrets que existan en el mismo
{{< glossary_tooltip term_id="namespace" >}} que el
Pod. Estos Secrets deben ser de tipo `kubernetes.io/dockercfg` o `kubernetes.io/dockerconfigjson`.

### Configurar los nodos para autenticarse en un registro privado {#configuring-nodes-to-authenticate-to-a-private-registry}

Las instrucciones específicas para establecer las credenciales dependen del motor de ejecución de contenedores y del registro
que hayas elegido. Deberías consultar la documentación de tu solución para obtener la información más precisa.

Para ver un ejemplo de configuración de un registro privado de imágenes de contenedor, consulta la tarea
[Descargar una imagen de un registro privado](/docs/tasks/configure-pod-container/pull-image-private-registry).
Ese ejemplo usa un registro privado en Docker Hub.

### Proveedor de credenciales del kubelet para descargas de imágenes autenticadas {#kubelet-credential-provider}

Puedes configurar el kubelet para que invoque un binario de plugin que obtenga dinámicamente
las credenciales del registro para una imagen de contenedor. Esta es la forma más robusta y versátil
de obtener credenciales para registros privados, pero también requiere configuración a nivel del kubelet
para habilitarla.

Esta técnica puede ser especialmente útil para ejecutar [Pods estáticos](/docs/tasks/configure-pod-container/static-pod/)
que requieren imágenes de contenedor alojadas en un registro privado.
No es posible usar una [ServiceAccount](/docs/concepts/security/service-accounts/) o un
{{< glossary_tooltip term_id="secret" >}} para proporcionar credenciales de un registro privado
en la especificación de un Pod estático, porque esta _no puede_
contener referencias a otros recursos de la API.

Consulta [Configurar un proveedor de credenciales de imágenes del kubelet](/docs/tasks/administer-cluster/kubelet-credential-provider/) para más detalles.

### Interpretación de config.json {#config-json}

La interpretación de `config.json` varía entre la implementación original de Docker
y la interpretación de Kubernetes. En Docker, las claves de `auths`
solo pueden especificar URL raíz, mientras que Kubernetes también admite URL con comodines (_glob_)
y rutas que coinciden por prefijo. La única limitación es que los patrones glob (`*`) deben
incluir el punto (`.`) de cada subdominio. El número de subdominios que coinciden tiene
que ser igual al número de patrones glob (`*.`), por ejemplo:

- `*.kubernetes.io` *no* coincidirá con `kubernetes.io`, pero sí con
    `abc.kubernetes.io`.
- `*.*.kubernetes.io` *no* coincidirá con `abc.kubernetes.io`, pero sí con
    `abc.def.kubernetes.io`.
- `prefix.*.io` coincidirá con `prefix.kubernetes.io`.
- `*-good.kubernetes.io` coincidirá con `prefix-good.kubernetes.io`.

Esto significa que un `config.json` como este es válido:

```json
{
    "auths": {
        "my-registry.example/images": { "auth": "…" },
        "*.my-registry.example/images": { "auth": "…" }
    }
}
```

Las operaciones de descarga de imágenes pasan las credenciales al motor de ejecución de contenedores CRI para cada
patrón válido. Por ejemplo, los siguientes nombres de imagen de contenedor
coincidirían correctamente:

- `my-registry.example/images`
- `my-registry.example/images/my-image`
- `my-registry.example/images/another-image`
- `sub.my-registry.example/images/my-image`

Sin embargo, estos nombres de imagen de contenedor *no* coincidirían:

- `a.sub.my-registry.example/images/my-image`
- `a.b.sub.my-registry.example/images/my-image`

El kubelet realiza las descargas de imágenes de forma secuencial para cada credencial encontrada. Esto
significa que también es posible tener varias entradas en `config.json` para rutas diferentes:

```json
{
    "auths": {
        "my-registry.example/images": {
            "auth": "…"
        },
        "my-registry.example/images/subpath": {
            "auth": "…"
        }
    }
}
```

Si ahora un contenedor especifica que se descargue la imagen `my-registry.example/images/subpath/my-image`,
el kubelet intentará descargarla usando ambas fuentes de autenticación
si una de ellas falla.

### Imágenes descargadas previamente {#pre-pulled-images}

{{< note >}}
Este enfoque es adecuado si puedes controlar la configuración de los nodos. No
funcionará de forma fiable si tu proveedor de nube gestiona los nodos y los reemplaza
automáticamente.
{{< /note >}}

De forma predeterminada, el kubelet intenta descargar cada imagen del registro especificado.
Sin embargo, si la propiedad `imagePullPolicy` del contenedor se establece en `IfNotPresent` o `Never`,
se usa una imagen local (de forma preferente o exclusiva, respectivamente).

Si quieres basarte en imágenes descargadas previamente como sustituto de la autenticación en el registro,
debes asegurarte de que todos los nodos del clúster tengan las mismas imágenes descargadas previamente.

Esto puede usarse para precargar determinadas imágenes por velocidad o como alternativa a
la autenticación en un registro privado.

De forma similar al uso del [proveedor de credenciales del kubelet](#kubelet-credential-provider),
las imágenes descargadas previamente también son adecuadas para iniciar
[Pods estáticos](/docs/tasks/configure-pod-container/static-pod/) que dependen
de imágenes alojadas en un registro privado.

{{< note >}}
{{< feature-state feature_gate_name="KubeletEnsureSecretPulledImages" >}}
El acceso a las imágenes descargadas previamente puede autorizarse según la [verificación de credenciales de descarga de imágenes](#ensureimagepullcredentialverification).
{{< /note >}}

### Asegurar la verificación de credenciales de descarga de imágenes {#ensureimagepullcredentialverification}

{{< feature-state feature_gate_name="KubeletEnsureSecretPulledImages" >}}

Si la feature gate `KubeletEnsureSecretPulledImages` está habilitada en tu clúster,
Kubernetes validará las credenciales de cada imagen que requiera credenciales
para descargarse, incluso si esa imagen ya está presente en el nodo. Esta validación
garantiza que las imágenes de la solicitud de un Pod que no se hayan descargado correctamente
con las credenciales proporcionadas deban volver a descargarse del registro.
Además, las descargas de imágenes que reutilizan las mismas credenciales
que anteriormente dieron lugar a una descarga correcta no necesitarán volver a descargarse
del registro, sino que se validan localmente sin acceder al registro
(siempre que la imagen esté disponible localmente).
Esto se controla mediante el campo `imagePullCredentialsVerificationPolicy` de la
[configuración del kubelet](/docs/reference/config-api/kubelet-config.v1beta1/#kubelet-config-k8s-io-v1beta1-ImagePullCredentialsVerificationPolicy).

Esta configuración controla cuándo deben verificarse las credenciales de descarga de una imagen
si la imagen ya está presente en el nodo:

 * `NeverVerify`: Imita el comportamiento de tener esta feature gate deshabilitada.
   Si la imagen está presente localmente, no se verifican las credenciales de descarga.
 * `NeverVerifyPreloadedImages`: Las imágenes descargadas fuera del kubelet no se verifican,
   pero se verificarán las credenciales de todas las demás imágenes. Este es el comportamiento predeterminado.
 * `NeverVerifyAllowListedImages`: Las imágenes descargadas fuera del kubelet y mencionadas en la lista
   `preloadedImagesVerificationAllowlist` especificada en la configuración del kubelet no se verifican.
 * `AlwaysVerify`: Se verificarán las credenciales de todas las imágenes
   antes de que puedan usarse.

Esta verificación se aplica a las [imágenes descargadas previamente](#pre-pulled-images),
a las imágenes descargadas mediante Secrets a nivel de nodo y a las imágenes descargadas mediante Secrets a nivel de Pod.

{{< note >}}
En caso de rotación de credenciales, las credenciales usadas anteriormente para descargar la imagen
seguirán verificándose sin necesidad de acceder al registro. Las credenciales nuevas o rotadas
requerirán que la imagen se vuelva a descargar del registro.
{{< /note >}}

#### Habilitar `KubeletEnsureSecretPulledImages` por primera vez {#enabling-kubeletensuresecretpulledimages-for-the-first-time}

Cuando `KubeletEnsureSecretPulledImages` se habilita por primera vez, ya sea
mediante una actualización del kubelet o habilitando explícitamente la funcionalidad, si un kubelet puede
acceder a alguna imagen en ese momento, todas ellas se considerarán descargadas previamente. Esto ocurre
porque, en este caso, el kubelet no tiene ningún registro de la descarga de esas imágenes.
El kubelet solo podrá empezar a crear registros de descarga de imágenes a medida que cada imagen
se descargue por primera vez.

Si esto te preocupa, se recomienda eliminar de los nodos todas las imágenes que no deban
considerarse descargadas previamente antes de habilitar la funcionalidad.

Ten en cuenta que eliminar el directorio que contiene los registros de imágenes descargadas tendrá el mismo
efecto al reiniciar el kubelet; en particular, todas las imágenes que el motor de ejecución de contenedores tenga almacenadas
en ese momento en la caché de los nodos se considerarán descargadas previamente.

### Crear un Secret con una configuración de Docker {#creating-a-secret-with-a-docker-config}

Necesitas conocer el nombre de usuario, la contraseña del registro y la dirección de correo electrónico del cliente para autenticarte
en el registro, así como su nombre de host.
Ejecuta el siguiente comando, sustituyendo los marcadores de posición por los valores adecuados:

```shell
kubectl create secret docker-registry <name> \
  --docker-server=<docker-registry-server> \
  --docker-username=<docker-user> \
  --docker-password=<docker-password> \
  --docker-email=<docker-email>
```

Si ya tienes un archivo de credenciales de Docker, en lugar de usar el comando
anterior, puedes importar el archivo de credenciales como un
{{< glossary_tooltip text="Secret" term_id="secret" >}} de Kubernetes.
[Crear un Secret a partir de credenciales de Docker existentes](/docs/tasks/configure-pod-container/pull-image-private-registry/#registry-secret-existing-credentials)
explica cómo configurarlo.

Esto es especialmente útil si usas varios registros de contenedores
privados, ya que `kubectl create secret docker-registry` crea un Secret que
solo funciona con un único registro privado.

{{< note >}}
Los Pods solo pueden hacer referencia a Secrets de descarga de imágenes de su propio espacio de nombres,
por lo que este proceso debe realizarse una vez por cada espacio de nombres.
{{< /note >}}

#### Hacer referencia a `imagePullSecrets` en un Pod {#referring-to-imagepullsecrets-on-a-pod}

Ahora puedes crear Pods que hagan referencia a ese Secret añadiendo la sección `imagePullSecrets`
a la definición de un Pod. Cada elemento del array `imagePullSecrets` solo puede
hacer referencia a un Secret del mismo espacio de nombres.

Por ejemplo:

```shell
cat <<EOF > pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: foo
  namespace: awesomeapps
spec:
  containers:
    - name: foo
      image: janedoe/awesomeapp:v1
  imagePullSecrets:
    - name: myregistrykey
EOF

cat <<EOF >> ./kustomization.yaml
resources:
- pod.yaml
EOF
```

Esto debe hacerse para cada Pod que use un registro privado.

Sin embargo, puedes automatizar este proceso especificando la sección `imagePullSecrets`
en un recurso [ServiceAccount](/docs/tasks/configure-pod-container/configure-service-account/).
Consulta [Añadir ImagePullSecrets a una cuenta de servicio](/docs/tasks/configure-pod-container/configure-service-account/#add-imagepullsecrets-to-a-service-account)
para ver instrucciones detalladas.

Puedes usar esto junto con un archivo `.docker/config.json` por nodo. Las credenciales
se combinarán.

### Casos de uso {#use-cases}

Existen varias soluciones para configurar registros privados. Estos son algunos
casos de uso habituales y las soluciones sugeridas.

1. Clúster que ejecuta solo imágenes no propietarias (por ejemplo, de código abierto). No es necesario ocultar las imágenes.
   - Usa imágenes públicas de un registro público
     - No requiere configuración.
     - Algunos proveedores de nube almacenan en caché o replican automáticamente las imágenes públicas, lo que mejora
       la disponibilidad y reduce el tiempo de descarga de las imágenes.
1. Clúster que ejecuta algunas imágenes propietarias que deben ocultarse a quienes no pertenecen a la empresa, pero
   que deben ser visibles para todos los usuarios del clúster.
   - Usa un registro privado alojado
     - Puede ser necesaria una configuración manual en los nodos que necesitan acceder al registro privado.
   - O bien, ejecuta un registro privado interno detrás de tu cortafuegos con acceso de lectura abierto.
     - No se requiere ninguna configuración de Kubernetes.
   - Usa un servicio de registro de imágenes de contenedor alojado que controle el acceso a las imágenes
     - Funcionará mejor con el escalado automático de nodos que la configuración manual de los nodos.
   - O bien, en un clúster en el que cambiar la configuración de los nodos no resulte práctico, usa `imagePullSecrets`.
1. Clúster con imágenes propietarias, algunas de las cuales requieren un control de acceso más estricto.
   - Asegúrate de que el [controlador de admisión AlwaysPullImages](/docs/reference/access-authn-authz/admission-controllers/#alwayspullimages)
     esté activo. De lo contrario, todos los Pods podrían tener acceso a todas las imágenes.
   - Traslada los datos sensibles a un recurso Secret, en lugar de empaquetarlos en una imagen.
1. Un clúster multiinquilino en el que cada inquilino necesita su propio registro privado.
   - Asegúrate de que el [controlador de admisión AlwaysPullImages](/docs/reference/access-authn-authz/admission-controllers/#alwayspullimages)
     esté activo. De lo contrario, todos los Pods de todos los inquilinos podrían tener acceso a todas las imágenes.
   - Ejecuta un registro privado que requiera autorización.
   - Genera credenciales del registro para cada inquilino, guárdalas en un Secret y propaga
     el Secret a cada espacio de nombres de los inquilinos.
   - Después, el inquilino añade ese Secret a los `imagePullSecrets` de cada espacio de nombres.

Si necesitas acceder a varios registros, puedes crear un Secret por registro.

## Proveedor de credenciales del kubelet heredado incorporado {#legacy-built-in-kubelet-credential-provider}

En versiones anteriores de Kubernetes, el kubelet tenía una integración directa con las credenciales
de los proveedores de nube. Esto proporcionaba la capacidad de obtener dinámicamente credenciales
para los registros de imágenes.

Había tres implementaciones incorporadas de la integración del proveedor de credenciales
del kubelet: ACR (Azure Container Registry), ECR (Elastic Container Registry)
y GCR (Google Container Registry).

A partir de la versión 1.26 de Kubernetes, el mecanismo heredado se ha eliminado,
por lo que tendrías que:
- configurar un proveedor de credenciales de imágenes del kubelet en cada nodo; o
- especificar las credenciales de descarga de imágenes mediante `imagePullSecrets` y al menos un Secret.

## {{% heading "whatsnext" %}}

* Lee la [especificación OCI Image Manifest](https://github.com/opencontainers/image-spec/blob/main/manifest.md).
* Obtén más información sobre la [recolección de basura de imágenes de contenedor](/docs/concepts/architecture/garbage-collection/#container-image-garbage-collection).
* Obtén más información sobre cómo [descargar una imagen de un registro privado](/docs/tasks/configure-pod-container/pull-image-private-registry).
