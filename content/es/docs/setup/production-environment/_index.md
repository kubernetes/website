---
title: "Entorno de producción"
description: Crea un clúster de Kubernetes con calidad de producción
weight: 30
no_list: true
---
<!-- overview -->

Un clúster de Kubernetes con calidad de producción requiere planificación y preparación.
Si tu clúster de Kubernetes va a ejecutar cargas de trabajo críticas, debe configurarse para ser resiliente.
Esta página explica los pasos que puedes seguir para configurar un clúster listo para producción,
o para preparar un clúster existente para su uso en producción.
Si ya conoces la configuración para producción y solo quieres los enlaces, ve directamente a
[¿Qué sigue?](#qué-sigue).

<!-- body -->

## Consideraciones para producción

Por lo general, un entorno de clúster de Kubernetes de producción tiene más requisitos que un
entorno de Kubernetes personal de aprendizaje, desarrollo o pruebas. Un entorno de producción puede requerir
acceso seguro para muchos usuarios, disponibilidad constante y los recursos necesarios para adaptarse
a demandas cambiantes.

Mientras decides dónde quieres alojar tu entorno de Kubernetes de producción
(en tus propias instalaciones o en la nube) y cuánta gestión quieres asumir
o delegar en otros, considera cómo influyen los siguientes aspectos
en tus requisitos para un clúster de Kubernetes:

- *Disponibilidad*: Un [entorno de aprendizaje](/docs/setup/#soluciones-para-la-máquina-en-local) de Kubernetes
  en una sola máquina tiene un único punto de fallo. Crear un clúster de alta disponibilidad implica considerar:
  - Separar el plano de control de los nodos de trabajo.
  - Replicar los componentes del plano de control en varios nodos.
  - Balancear la carga del tráfico hacia el {{< glossary_tooltip term_id="kube-apiserver" text="servidor de API" >}} del clúster.
  - Tener suficientes nodos de trabajo disponibles, o que puedan estar disponibles rápidamente, según lo requieran los cambios en las cargas de trabajo.

- *Escala*: Si esperas que tu entorno de Kubernetes de producción reciba una cantidad
  estable de demanda, es posible que puedas configurarlo con la capacidad que necesitas y no hacer nada más. Sin embargo,
  si esperas que la demanda crezca con el tiempo o cambie drásticamente en función de factores como
  la temporada o eventos especiales, debes planificar cómo escalar para aliviar el aumento de
  presión que generan más solicitudes al plano de control y a los nodos de trabajo, o cómo reducir la escala para disminuir
  los recursos sin utilizar.

- *Seguridad y gestión de accesos*: Tienes privilegios completos de administrador en tu propio
  clúster de Kubernetes de aprendizaje. Pero los clústeres compartidos con cargas de trabajo importantes, y
  con más de uno o dos usuarios, requieren un enfoque más cuidadoso sobre quién y qué puede
  acceder a los recursos del clúster. Puedes usar el control de acceso basado en roles
  ([RBAC](/docs/reference/access-authn-authz/rbac/)) y otros
  mecanismos de seguridad para asegurarte de que los usuarios y las cargas de trabajo puedan acceder a los
  recursos que necesitan, manteniendo seguras las cargas de trabajo y el propio clúster.
  Puedes establecer límites sobre los recursos a los que pueden acceder los usuarios y las cargas de trabajo
  gestionando [políticas](/docs/concepts/policy/) y
  [recursos de contenedores](/docs/concepts/configuration/manage-resources-containers/).

Antes de construir por tu cuenta un entorno de producción de Kubernetes, considera
delegar parte o la totalidad de este trabajo en proveedores de
[soluciones en la nube llave en mano](/docs/setup/production-environment/turnkey-solutions/)
o en otros [socios de Kubernetes](/partners/).
Algunas opciones son:

- *Serverless*: Simplemente ejecuta cargas de trabajo en equipos de terceros sin gestionar
  ningún clúster. Se te cobrará por conceptos como el uso de CPU, la memoria y
  las solicitudes de disco.
- *Plano de control gestionado*: Deja que el proveedor gestione la escala y la disponibilidad
  del plano de control del clúster, así como los parches y las actualizaciones.
- *Nodos de trabajo gestionados*: Configura grupos de nodos que se ajusten a tus necesidades,
  y el proveedor se asegura de que esos nodos estén disponibles y listos para aplicar
  actualizaciones cuando sea necesario.
- *Integración*: Hay proveedores que integran Kubernetes con otros
  servicios que puedes necesitar, como almacenamiento, registros de contenedores, métodos
  de autenticación y herramientas de desarrollo.

Tanto si construyes tú mismo un clúster de Kubernetes de producción como si trabajas con
socios, revisa las siguientes secciones para evaluar tus necesidades en relación
con el *plano de control*, los *nodos de trabajo*, el *acceso de usuarios* y los
*recursos de las cargas de trabajo* de tu clúster.

## Configuración de un clúster de producción

En un clúster de Kubernetes con calidad de producción, el plano de control gestiona el
clúster mediante servicios que pueden distribuirse entre varios equipos
de diferentes maneras. Sin embargo, cada nodo de trabajo representa una única entidad
configurada para ejecutar Pods de Kubernetes.

### Plano de control de producción

El clúster de Kubernetes más sencillo tiene todo el plano de control y los servicios del
nodo de trabajo ejecutándose en la misma máquina. Puedes ampliar ese entorno añadiendo
nodos de trabajo, como se refleja en el diagrama que se muestra en
[Componentes de Kubernetes](/docs/concepts/overview/components/).
Si el clúster va a estar disponible durante un periodo corto de tiempo, o puede
descartarse si algo sale gravemente mal, esto podría satisfacer tus necesidades.

Sin embargo, si necesitas un clúster más permanente y de alta disponibilidad, deberías
considerar formas de ampliar el plano de control. Por diseño, los servicios del plano de control
que se ejecutan en una sola máquina no son de alta disponibilidad.
Si es importante mantener el clúster en funcionamiento
y asegurarte de que pueda repararse si algo sale mal,
considera estos pasos:

- *Elige herramientas de despliegue*: Puedes desplegar un plano de control usando herramientas como
  kubeadm, kops y kubespray. Consulta
  [Instalar Kubernetes con herramientas de despliegue](/docs/setup/production-environment/tools/)
  para conocer consejos sobre despliegues con calidad de producción usando cada uno de esos
  métodos de despliegue. Hay diferentes [motores de ejecución de contenedores](/docs/setup/production-environment/container-runtimes/)
  disponibles para usar con tus despliegues.
- *Gestiona los certificados*: Las comunicaciones seguras entre los servicios del plano de control
  se implementan mediante certificados. Los certificados se generan automáticamente
  durante el despliegue, o puedes generarlos usando tu propia autoridad de certificación.
  Consulta [Certificados PKI y requisitos](/docs/setup/best-practices/certificates/) para más detalles.
- *Configura un balanceador de carga para el apiserver*: Configura un balanceador de carga
  para distribuir las solicitudes externas a la API entre las instancias del servicio apiserver que se ejecutan en diferentes nodos. Consulta
  [Crear un balanceador de carga externo](/docs/tasks/access-application-cluster/create-external-load-balancer/)
  para más detalles.
- *Separa etcd y haz copias de seguridad*: Los servicios de etcd pueden ejecutarse en las
  mismas máquinas que otros servicios del plano de control o en máquinas separadas, para
  obtener mayor seguridad y disponibilidad. Como etcd almacena los datos de configuración del clúster,
  se deben hacer copias de seguridad de la base de datos de etcd con regularidad para asegurarte de que puedes
  reparar esa base de datos si es necesario.
  Consulta las [preguntas frecuentes de etcd](https://etcd.io/docs/v3.5/faq/) para más detalles sobre cómo configurar y usar etcd.
  Consulta [Operar clústeres de etcd para Kubernetes](/docs/tasks/administer-cluster/configure-upgrade-etcd/)
  y [Configurar un clúster de etcd de alta disponibilidad con kubeadm](/docs/setup/production-environment/tools/kubeadm/setup-ha-etcd-with-kubeadm/)
  para más detalles.
- *Crea varios sistemas de plano de control*: Para obtener alta disponibilidad, el
  plano de control no debería limitarse a una sola máquina. Si los servicios del plano de control
  se ejecutan mediante un servicio de inicio (como systemd), cada servicio debería ejecutarse en al
  menos tres máquinas. Sin embargo, ejecutar los servicios del plano de control como Pods en
  Kubernetes garantiza que el número de réplicas de servicios que solicites
  esté siempre disponible.
  El planificador debería ser tolerante a fallos,
  pero no de alta disponibilidad. Algunas herramientas de despliegue configuran el algoritmo de consenso
  [Raft](https://raft.github.io/) para realizar la elección de líder de los servicios de Kubernetes. Si el
  servicio principal desaparece, otro servicio se elige a sí mismo y toma el control.
- *Abarca varias zonas*: Si es fundamental mantener tu clúster disponible en todo momento,
  considera crear un clúster que se ejecute en varios centros de datos,
  denominados zonas en los entornos de nube. Los grupos de zonas se denominan regiones.
  Distribuir un clúster entre
  varias zonas de la misma región puede aumentar las probabilidades de que tu
  clúster siga funcionando incluso si una zona deja de estar disponible.
  Consulta [Ejecutar en varias zonas](/docs/setup/best-practices/multiple-zones/) para más detalles.
- *Gestiona las tareas continuas*: Si planeas mantener tu clúster a lo largo del tiempo,
  hay tareas que debes realizar para mantener su salud y su seguridad. Por ejemplo,
  si lo instalaste con kubeadm, hay instrucciones que te ayudan con la
  [gestión de certificados](/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)
  y la [actualización de clústeres de kubeadm](/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/).
  Consulta [Administrar un clúster](/docs/tasks/administer-cluster/)
  para ver una lista más amplia de tareas administrativas de Kubernetes.

Para conocer las opciones disponibles al ejecutar los servicios del plano de control, consulta las páginas de los componentes
[kube-apiserver](/docs/reference/command-line-tools-reference/kube-apiserver/),
[kube-controller-manager](/docs/reference/command-line-tools-reference/kube-controller-manager/)
y [kube-scheduler](/docs/reference/command-line-tools-reference/kube-scheduler/).
Para ver ejemplos de planos de control de alta disponibilidad, consulta
[Opciones para una topología de alta disponibilidad](/docs/setup/production-environment/tools/kubeadm/ha-topology/),
[Crear clústeres de alta disponibilidad con kubeadm](/docs/setup/production-environment/tools/kubeadm/high-availability/)
y [Operar clústeres de etcd para Kubernetes](/docs/tasks/administer-cluster/configure-upgrade-etcd/).
Consulta [Hacer una copia de seguridad de un clúster de etcd](/docs/tasks/administer-cluster/configure-upgrade-etcd/#backing-up-an-etcd-cluster)
para obtener información sobre cómo elaborar un plan de copias de seguridad de etcd.

### Nodos de trabajo de producción

Las cargas de trabajo con calidad de producción deben ser resilientes, y todo aquello de lo que
dependen también debe serlo (como CoreDNS). Tanto si gestionas tu propio
plano de control como si lo hace un proveedor de nube por ti, debes
considerar cómo quieres gestionar tus nodos de trabajo (también denominados
simplemente *nodos*).

- *Configura los nodos*: Los nodos pueden ser máquinas físicas o virtuales. Si quieres
  crear y gestionar tus propios nodos, puedes instalar un sistema operativo compatible
  y luego añadir y ejecutar los
  [servicios del nodo](/docs/concepts/overview/components/#componentes-de-nodo) adecuados. Considera:
  - Las demandas de tus cargas de trabajo al configurar los nodos, disponiendo de la memoria, la CPU, la velocidad de disco y la capacidad de almacenamiento adecuadas.
  - Si te sirven los sistemas informáticos genéricos o si tienes cargas de trabajo que necesitan procesadores GPU, nodos Windows o aislamiento mediante máquinas virtuales.
- *Valida los nodos*: Consulta [Configuración válida de nodos](/docs/setup/best-practices/node-conformance/)
  para obtener información sobre cómo asegurarte de que un nodo cumple los requisitos para unirse
  a un clúster de Kubernetes.
- *Añade nodos al clúster*: Si gestionas tu propio clúster, puedes
  añadir nodos configurando tus propias máquinas y añadiéndolas manualmente o
  haciendo que se registren por sí mismas en el apiserver del clúster. Consulta la sección
  [Nodos](/docs/concepts/architecture/nodes/) para obtener información sobre cómo configurar Kubernetes para añadir nodos de estas formas.
- *Escala los nodos*: Ten un plan para ampliar la capacidad que tu clúster
  acabará necesitando. Consulta [Consideraciones para clústeres grandes](/docs/setup/best-practices/cluster-large/)
  para ayudarte a determinar cuántos nodos necesitas, en función del número de Pods y
  contenedores que necesitas ejecutar. Si gestionas los nodos por tu cuenta, esto puede implicar
  comprar e instalar tu propio equipamiento físico.
- *Escala automáticamente los nodos*: Lee [Escalado automático de nodos](/docs/concepts/cluster-administration/node-autoscaling) para conocer las
  herramientas disponibles para gestionar automáticamente tus nodos y la capacidad que
  proporcionan.
- *Configura comprobaciones de salud de los nodos*: Para las cargas de trabajo importantes, debes asegurarte
  de que los nodos y los Pods que se ejecutan en ellos estén operativos. Usando el
  daemon [Node Problem Detector](/docs/tasks/debug/debug-cluster/monitor-node-health/),
  puedes asegurarte de que tus nodos estén operativos.

## Gestión de usuarios en producción

En producción, es posible que pases de un modelo en el que tú o un pequeño grupo de
personas acceden al clúster a otro en el que potencialmente puede haber decenas o
cientos de personas. En un entorno de aprendizaje o en un prototipo de plataforma, puede que tengas una única
cuenta de administrador para todo lo que haces. En producción, querrás
tener más cuentas con diferentes niveles de acceso a diferentes espacios de nombres.

Asumir un clúster con calidad de producción implica decidir cómo
quieres permitir de forma selectiva el acceso de otros usuarios. En particular, debes
elegir estrategias para validar la identidad de quienes intentan acceder a tu
clúster (autenticación) y para decidir si tienen permisos para hacer lo que
solicitan (autorización):

- *Autenticación*: El apiserver puede autenticar a los usuarios mediante certificados
  de cliente, bearer tokens, un proxy de autenticación o autenticación básica HTTP.
  Puedes elegir qué métodos de autenticación quieres usar.
  Mediante plugins, el apiserver puede aprovechar los métodos de autenticación existentes
  de tu organización, como LDAP o Kerberos. Consulta
  [Autenticación](/docs/reference/access-authn-authz/authentication/)
  para ver una descripción de estos diferentes métodos de autenticación de usuarios de Kubernetes.
- *Autorización*: Cuando te dispongas a autorizar a tus usuarios habituales, probablemente elegirás
  entre la autorización RBAC y ABAC. Consulta [Descripción general de la autorización](/docs/reference/access-authn-authz/authorization/)
  para revisar los diferentes modos de autorizar cuentas de usuario (así como el acceso de las cuentas de servicio a
  tu clúster):
  - *Control de acceso basado en roles* ([RBAC](/docs/reference/access-authn-authz/rbac/)): Te permite
    asignar acceso a tu clúster otorgando conjuntos específicos de permisos a usuarios autenticados.
    Los permisos pueden asignarse para un espacio de nombres específico (Role) o para todo el clúster
    (ClusterRole). Después, mediante RoleBindings y ClusterRoleBindings, esos permisos pueden asociarse
    a usuarios concretos.
  - *Control de acceso basado en atributos* ([ABAC](/docs/reference/access-authn-authz/abac/)): Te permite
    crear políticas basadas en los atributos de los recursos del clúster, que permitirán o denegarán el acceso
    en función de esos atributos. Cada línea de un archivo de políticas identifica las propiedades de versionado (apiVersion
    y kind) y un mapa de propiedades de especificación para coincidir con el sujeto (usuario o grupo), la propiedad del recurso,
    la propiedad que no es de recurso (/version o /apis) y readonly. Consulta
    [Ejemplos](/docs/reference/access-authn-authz/abac/#examples) para más detalles.

Como responsable de configurar la autenticación y la autorización en tu clúster de Kubernetes de producción, estos son algunos aspectos a considerar:

- *Establece el modo de autorización*: Cuando el servidor de API de Kubernetes
  ([kube-apiserver](/docs/reference/command-line-tools-reference/kube-apiserver/))
  se inicia, los modos de autorización admitidos deben establecerse mediante un archivo *--authorization-config* o el
  flag *--authorization-mode*. Por ejemplo, ese flag en el archivo *kube-adminserver.yaml* (en */etc/kubernetes/manifests*)
  podría establecerse en Node,RBAC. Esto permitiría la autorización Node y RBAC para las solicitudes autenticadas.
- *Crea certificados de usuario y role bindings (RBAC)*: Si usas la autorización
  RBAC, los usuarios pueden crear una CertificateSigningRequest (CSR) que puede
  ser firmada por la CA del clúster. Después, puedes asociar Roles y ClusterRoles a cada usuario.
  Consulta [Solicitudes de firma de certificados](/docs/reference/access-authn-authz/certificate-signing-requests/)
  para más detalles.
- *Crea políticas que combinen atributos (ABAC)*: Si usas la autorización
  ABAC, puedes asignar combinaciones de atributos para formar políticas que
  autoricen a determinados usuarios o grupos a acceder a recursos concretos (como un
  Pod), espacios de nombres o apiGroups. Para más información, consulta
  [Ejemplos](/docs/reference/access-authn-authz/abac/#examples).
- *Considera los controladores de admisión*: Otras formas de autorización para
  las solicitudes que pueden llegar a través del servidor de API incluyen la
  [autenticación mediante tokens de webhook](/docs/reference/access-authn-authz/authentication/#webhook-token-authentication).
  Los webhooks y otros tipos especiales de autorización deben habilitarse añadiendo
  [controladores de admisión](/docs/reference/access-authn-authz/admission-controllers/)
  al servidor de API.

## Establecer límites en los recursos de las cargas de trabajo

Las demandas de las cargas de trabajo de producción pueden generar presión tanto dentro como fuera
del plano de control de Kubernetes. Considera estos aspectos al prepararte para las
necesidades de las cargas de trabajo de tu clúster:

- *Establece límites por espacio de nombres*: Establece cuotas por espacio de nombres para recursos como la memoria y la CPU. Consulta
  [Gestionar memoria, CPU y recursos de la API](/docs/tasks/administer-cluster/manage-resources/)
  para más detalles.
- *Prepárate para la demanda de DNS*: Si esperas que las cargas de trabajo escalen masivamente,
  tu servicio de DNS también debe estar preparado para escalar. Consulta
  [Escalar automáticamente el servicio de DNS en un clúster](/docs/tasks/administer-cluster/dns-horizontal-autoscaling/).
- *Crea cuentas de servicio adicionales*: Las cuentas de usuario determinan lo que los usuarios pueden
  hacer en un clúster, mientras que una cuenta de servicio define el acceso de los Pods dentro de un
  espacio de nombres concreto. De forma predeterminada, un Pod usa la cuenta de servicio predeterminada de su espacio de nombres.
  Consulta [Gestionar cuentas de servicio](/docs/reference/access-authn-authz/service-accounts-admin/)
  para obtener información sobre cómo crear una nueva cuenta de servicio. Por ejemplo, podrías querer:
  - Añadir Secrets que un Pod pueda usar para descargar imágenes de un registro de contenedores concreto. Consulta
    [Configurar cuentas de servicio para Pods](/docs/tasks/configure-pod-container/configure-service-account/)
    para ver un ejemplo.
  - Asignar permisos RBAC a una cuenta de servicio. Consulta
    [Permisos de ServiceAccount](/docs/reference/access-authn-authz/rbac/#service-account-permissions)
    para más detalles.

## {{% heading "whatsnext" %}}

- Decide si quieres construir tu propio entorno de Kubernetes de producción u obtener uno de
  las [soluciones en la nube llave en mano](/docs/setup/production-environment/turnkey-solutions/)
  disponibles o de los [socios de Kubernetes](/partners/).
- Si decides construir tu propio clúster, planifica cómo quieres
  gestionar los [certificados](/docs/setup/best-practices/certificates/)
  y configurar la alta disponibilidad para componentes como
  [etcd](/docs/setup/production-environment/tools/kubeadm/setup-ha-etcd-with-kubeadm/)
  y el
  [servidor de API](/docs/setup/production-environment/tools/kubeadm/ha-topology/).
- Elige entre los métodos de despliegue [kubeadm](/docs/setup/production-environment/tools/kubeadm/),
  [kops](https://kops.sigs.k8s.io/) o
  [Kubespray](https://kubespray.io/).
- Configura la gestión de usuarios determinando tus métodos de
  [autenticación](/docs/reference/access-authn-authz/authentication/) y
  [autorización](/docs/reference/access-authn-authz/authorization/).
- Prepárate para las cargas de trabajo de las aplicaciones configurando
  [límites de recursos](/docs/tasks/administer-cluster/manage-resources/),
  el [escalado automático de DNS](/docs/tasks/administer-cluster/dns-horizontal-autoscaling/)
  y las [cuentas de servicio](/docs/reference/access-authn-authz/service-accounts-admin/).
