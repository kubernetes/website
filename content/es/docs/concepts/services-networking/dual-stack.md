---
title: Doble pila IPv4/IPv6
description: >-
  Kubernetes te permite configurar redes de pila única IPv4,
  redes de pila única IPv6 o redes de doble pila con
  ambas familias de red activas. Esta página explica cómo hacerlo.
feature:
  title: Doble pila IPv4/IPv6
  description: >
    Asignación de direcciones IPv4 e IPv6 a Pods y Services
content_type: concept
reviewers:
  - lachie83
  - khenidak
  - aramase
  - bridgetkromhout
weight: 90
---

<!-- overview -->

{{< feature-state for_k8s_version="v1.23" state="stable" >}}

La red de doble pila IPv4/IPv6 permite asignar direcciones IPv4 e IPv6 tanto a
{{< glossary_tooltip text="Pods" term_id="pod" >}} como a {{< glossary_tooltip text="Services" term_id="service" >}}.

La red de doble pila IPv4/IPv6 está habilitada de forma predeterminada en tu clúster de Kubernetes a partir de la versión
1.21, lo que permite asignar simultáneamente direcciones IPv4 e IPv6.

<!-- body -->

## Funcionalidades admitidas

La doble pila IPv4/IPv6 en tu clúster de Kubernetes proporciona las siguientes funcionalidades:

* Red de Pods de doble pila (asignación de una única dirección IPv4 y una IPv6 por Pod)
* Services con IPv4 e IPv6 habilitados
* Enrutamiento del tráfico de salida de los Pods hacia fuera del clúster (por ejemplo, internet) a través de interfaces IPv4 e IPv6

## Requisitos previos

Para utilizar clústeres de Kubernetes de doble pila IPv4/IPv6 se necesitan los siguientes requisitos previos:

* Kubernetes 1.20 o posterior

  Para obtener información sobre el uso de Services de doble pila con versiones
  anteriores de Kubernetes, consulta la documentación de esa versión
  de Kubernetes.

* Compatibilidad del proveedor con redes de doble pila (el proveedor de nube, o el que corresponda, debe poder proporcionar
  a los nodos de Kubernetes interfaces de red IPv4/IPv6 enrutables)
* Un [plugin de red](/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/) que
  admita redes de doble pila.

## Configurar la doble pila IPv4/IPv6

Para configurar la doble pila IPv4/IPv6, establece asignaciones de red de doble pila para el clúster:

* kube-apiserver:
  * `--service-cluster-ip-range=<IPv4 CIDR>,<IPv6 CIDR>`
* kube-controller-manager:
  * `--cluster-cidr=<IPv4 CIDR>,<IPv6 CIDR>`
  * `--service-cluster-ip-range=<IPv4 CIDR>,<IPv6 CIDR>`
  * `--node-cidr-mask-size-ipv4|--node-cidr-mask-size-ipv6` tiene como valor predeterminado /24 para IPv4 y /64 para IPv6
* kube-proxy:
  * `--cluster-cidr=<IPv4 CIDR>,<IPv6 CIDR>`
* kubelet:
  * `--node-ip=<IPv4 IP>,<IPv6 IP>`
    * Esta opción es obligatoria para los nodos de doble pila en servidores físicos (_bare metal_), es decir, nodos que no definen un
      proveedor de nube con el flag `--cloud-provider`. Si usas un proveedor de nube
      y decides sobrescribir las IP de nodo elegidas por el proveedor de nube, establece la
      opción `--node-ip`.
    * (Los proveedores de nube heredados incorporados no admiten `--node-ip` de doble pila).

{{< note >}}
Un ejemplo de CIDR IPv4: `10.244.0.0/16` (aunque tendrías que proporcionar tu propio rango de direcciones)

Un ejemplo de CIDR IPv6: `fdXY:IJKL:MNOP:15::/64` (esto muestra el formato, pero no es una dirección
válida; consulta el [RFC 4193](https://tools.ietf.org/html/rfc4193))
{{< /note >}}

## Services

Puedes crear {{< glossary_tooltip text="Services" term_id="service" >}} que pueden usar IPv4, IPv6 o ambas.

La familia de direcciones de un Service tiene como valor predeterminado la familia de direcciones del primer rango
de IP de clúster de Services (configurado mediante el flag `--service-cluster-ip-range` de kube-apiserver).

Cuando defines un Service, puedes configurarlo opcionalmente como de doble pila. Para especificar el comportamiento que quieres,
establece el campo `.spec.ipFamilyPolicy` en uno de los siguientes valores:

* `SingleStack`: Service de pila única. El plano de control asigna una IP de clúster al Service
  usando el primer rango de IP de clúster de Services configurado.
* `PreferDualStack`: Asigna al Service IP de clúster IPv4 e IPv6 cuando la doble pila está habilitada. Si la doble pila no está habilitada o no es compatible, vuelve al comportamiento de pila única.
* `RequireDualStack`: Asigna las `.spec.clusterIPs` del Service a partir de los rangos de direcciones IPv4 e IPv6 cuando la doble pila está habilitada. Si la doble pila no está habilitada o no es compatible, la creación del objeto Service en la API falla.
  * Selecciona `.spec.clusterIP` de la lista `.spec.clusterIPs` en función de la familia de direcciones
    del primer elemento del array `.spec.ipFamilies`.

Si quieres definir qué familia de IP usar para una pila única, o definir el orden de las familias
de IP para la doble pila, puedes elegir las familias de direcciones estableciendo un campo opcional,
`.spec.ipFamilies`, en el Service.

{{< note >}}
El campo `.spec.ipFamilies` es mutable de forma condicional: puedes añadir o eliminar una familia
de direcciones IP secundaria, pero no puedes cambiar la familia de direcciones IP principal de un Service existente.
{{< /note >}}

Puedes establecer `.spec.ipFamilies` en cualquiera de los siguientes valores de array:

- `["IPv4"]`
- `["IPv6"]`
- `["IPv4","IPv6"]` (doble pila)
- `["IPv6","IPv4"]` (doble pila)

La primera familia que indiques se usa para el campo heredado `.spec.clusterIP`.

### Escenarios de configuración de Services de doble pila

Estos ejemplos muestran el comportamiento de varios escenarios de configuración de Services de doble pila.

#### Opciones de doble pila en Services nuevos

1. Esta especificación de Service no define explícitamente `.spec.ipFamilyPolicy`. Cuando creas
   este Service, Kubernetes le asigna una IP de clúster del primer
   `service-cluster-ip-range` configurado y establece `.spec.ipFamilyPolicy` en `SingleStack`. (Los [Services
   sin selectores](/docs/concepts/services-networking/service/#services-sin-selectores) y los
   [Services headless](/docs/concepts/services-networking/service/#servicios-headless) con selectores
   se comportan de la misma manera).

   {{% code_sample file="service/networking/dual-stack-default-svc.yaml" %}}

1. Esta especificación de Service define explícitamente `PreferDualStack` en `.spec.ipFamilyPolicy`. Cuando
   creas este Service en un clúster de doble pila, Kubernetes asigna al Service direcciones IPv4 e
   IPv6. El plano de control actualiza el `.spec` del Service para registrar las direcciones
   IP asignadas. El campo `.spec.clusterIPs` es el campo principal y contiene ambas direcciones
   IP asignadas; `.spec.clusterIP` es un campo secundario cuyo valor se calcula a partir de
   `.spec.clusterIPs`.

   * Para el campo `.spec.clusterIP`, el plano de control registra la dirección IP que pertenece a la
     misma familia de direcciones que el primer rango de IP de clúster de Services.
   * En un clúster de pila única, los campos `.spec.clusterIPs` y `.spec.clusterIP` contienen
     una sola dirección.
   * En un clúster con la doble pila habilitada, especificar `RequireDualStack` en `.spec.ipFamilyPolicy`
     se comporta igual que `PreferDualStack`.

   {{% code_sample file="service/networking/dual-stack-preferred-svc.yaml" %}}

1. Esta especificación de Service define explícitamente `IPv6` e `IPv4` en `.spec.ipFamilies`, además
   de definir `PreferDualStack` en `.spec.ipFamilyPolicy`. Cuando Kubernetes asigna una dirección IPv6 y otra
   IPv4 en `.spec.clusterIPs`, `.spec.clusterIP` se establece en la dirección IPv6 porque es
   el primer elemento del array `.spec.clusterIPs`, lo que sobrescribe el valor predeterminado.

   {{% code_sample file="service/networking/dual-stack-preferred-ipfamilies-svc.yaml" %}}

#### Valores predeterminados de doble pila en Services existentes

Estos ejemplos muestran el comportamiento predeterminado cuando se habilita la doble pila en un clúster
en el que ya existen Services. (Actualizar un clúster existente a la versión 1.21 o posterior habilita
la doble pila).

1. Cuando se habilita la doble pila en un clúster, el plano de control configura los Services existentes (ya sean `IPv4` o `IPv6`)
   estableciendo `.spec.ipFamilyPolicy` en `SingleStack` y
   `.spec.ipFamilies` en la familia de direcciones del Service existente. La IP de clúster del Service existente
   se almacena en `.spec.clusterIPs`.

   {{% code_sample file="service/networking/dual-stack-default-svc.yaml" %}}

   Puedes comprobar este comportamiento usando kubectl para inspeccionar un Service existente.

   ```shell
   kubectl get svc my-service -o yaml
   ```

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     labels:
       app.kubernetes.io/name: MyApp
     name: my-service
   spec:
     clusterIP: 10.0.197.123
     clusterIPs:
     - 10.0.197.123
     ipFamilies:
     - IPv4
     ipFamilyPolicy: SingleStack
     ports:
     - port: 80
       protocol: TCP
       targetPort: 80
     selector:
       app.kubernetes.io/name: MyApp
     type: ClusterIP
   status:
     loadBalancer: {}
   ```

1. Cuando se habilita la doble pila en un clúster, el plano de control configura los
   [Services headless](/docs/concepts/services-networking/service/#servicios-headless) existentes con selectores
   estableciendo `.spec.ipFamilyPolicy` en `SingleStack` y
   `.spec.ipFamilies` en la familia de direcciones del primer rango de IP de clúster de Services (configurado mediante el
   flag `--service-cluster-ip-range` de kube-apiserver), aunque `.spec.clusterIP` esté establecido en
   `None`.

   {{% code_sample file="service/networking/dual-stack-default-svc.yaml" %}}

   Puedes comprobar este comportamiento usando kubectl para inspeccionar un Service headless existente con selectores.

   ```shell
   kubectl get svc my-service -o yaml
   ```

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     labels:
       app.kubernetes.io/name: MyApp
     name: my-service
   spec:
     clusterIP: None
     clusterIPs:
     - None
     ipFamilies:
     - IPv4
     ipFamilyPolicy: SingleStack
     ports:
     - port: 80
       protocol: TCP
       targetPort: 80
     selector:
       app.kubernetes.io/name: MyApp
   ```

#### Cambiar Services entre pila única y doble pila

Los Services pueden cambiarse de pila única a doble pila y de doble pila a pila única.

1. Para cambiar un Service de pila única a doble pila, cambia `.spec.ipFamilyPolicy` de
   `SingleStack` a `PreferDualStack` o `RequireDualStack`, según prefieras. Cuando cambias este
   Service de pila única a doble pila, Kubernetes asigna la familia de direcciones que falta, de modo que el
   Service pasa a tener direcciones IPv4 e IPv6.

   Edita la especificación del Service actualizando `.spec.ipFamilyPolicy` de `SingleStack` a `PreferDualStack`.

   Antes:

   ```yaml
   spec:
     ipFamilyPolicy: SingleStack
   ```

   Después:

   ```yaml
   spec:
     ipFamilyPolicy: PreferDualStack
   ```

1. Para cambiar un Service de doble pila a pila única, cambia `.spec.ipFamilyPolicy` de
   `PreferDualStack` o `RequireDualStack` a `SingleStack`. Cuando cambias este Service de
   doble pila a pila única, Kubernetes conserva solo el primer elemento del array `.spec.clusterIPs`,
   establece `.spec.clusterIP` en esa dirección IP y establece `.spec.ipFamilies` en la familia
   de direcciones de `.spec.clusterIPs`.

### Services headless sin selector

Para los [Services headless sin selectores](/docs/concepts/services-networking/service/#sin-selectores)
que no tienen `.spec.ipFamilyPolicy` establecido explícitamente, el campo `.spec.ipFamilyPolicy` tiene como valor predeterminado
`RequireDualStack`.

### Service de tipo LoadBalancer

Para aprovisionar un balanceador de carga de doble pila para tu Service:

* Establece el campo `.spec.type` en `LoadBalancer`
* Establece el campo `.spec.ipFamilyPolicy` en `PreferDualStack` o `RequireDualStack`

{{< note >}}
Para usar un Service de tipo `LoadBalancer` de doble pila, tu proveedor de nube debe admitir balanceadores
de carga IPv4 e IPv6.
{{< /note >}}

## Tráfico de salida

Si quieres habilitar el tráfico de salida para llegar a destinos fuera del clúster (por ejemplo, la
internet pública) desde un Pod que usa direcciones IPv6 que no son enrutables públicamente, necesitas permitir que el Pod
use una dirección IPv6 enrutada públicamente mediante un mecanismo como el proxy transparente o el
enmascaramiento de IP. El proyecto [ip-masq-agent](https://github.com/kubernetes-sigs/ip-masq-agent)
admite el enmascaramiento de IP en clústeres de doble pila.

{{< note >}}
Asegúrate de que tu proveedor de [CNI](/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/) admita IPv6.
{{< /note >}}

## Compatibilidad con Windows

Kubernetes en Windows no admite redes de pila única "solo IPv6". Sin embargo,
sí se admite la red de doble pila IPv4/IPv6 para Pods y nodos con Services
de una sola familia.

Puedes usar la red de doble pila IPv4/IPv6 con redes `l2bridge`.

{{< note >}}
Las redes superpuestas (VXLAN) en Windows **no** admiten redes de doble pila.
{{< /note >}}

Puedes leer más sobre los diferentes modos de red de Windows en el tema
[Redes en Windows](/docs/concepts/services-networking/windows-networking#network-modes).

## {{% heading "whatsnext" %}}

* [Validar la red de doble pila IPv4/IPv6](/docs/tasks/network/validate-dual-stack)
* [Habilitar la red de doble pila con kubeadm](/docs/setup/production-environment/tools/kubeadm/dual-stack-support/)
