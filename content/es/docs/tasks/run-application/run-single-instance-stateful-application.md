---
title: Ejecutar una aplicación con estado de una sola instancia
content_type: tutorial
weight: 20
---

<!-- overview -->

Esta página muestra cómo ejecutar una aplicación con estado de una sola instancia
en Kubernetes utilizando un PersistentVolume y un Deployment. La aplicación
es MySQL.

## {{% heading "objectives" %}}

- Crear un PersistentVolume que haga referencia a un disco de tu entorno.
- Crear un Deployment de MySQL.
- Exponer MySQL a otros Pods del clúster mediante un nombre DNS conocido.

## {{% heading "prerequisites" %}}

- {{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

- {{< include "default-storage-class-prereqs.md" >}}

<!-- lessoncontent -->

## Desplegar MySQL

Puedes ejecutar una aplicación con estado creando un Deployment de Kubernetes
y conectándolo a un PersistentVolume existente mediante un
PersistentVolumeClaim. Por ejemplo, este archivo YAML describe un
Deployment que ejecuta MySQL y hace referencia al PersistentVolumeClaim. El archivo
define un montaje de volumen para `/var/lib/mysql` y, a continuación, crea un
PersistentVolumeClaim que busca un volumen de 20G. Esta solicitud se
satisface con cualquier volumen existente que cumpla los requisitos,
o mediante un aprovisionador dinámico.

Nota: la contraseña está definida en el YAML de configuración, lo cual es inseguro. Consulta
[Secretos de Kubernetes](/docs/concepts/configuration/secret/)
para obtener una solución segura.

{{% code_sample file="application/mysql/mysql-deployment.yaml" %}}
{{% code_sample file="application/mysql/mysql-pv.yaml" %}}

1. Despliega el PV y el PVC del archivo YAML:

   ```shell
   kubectl apply -f https://k8s.io/examples/application/mysql/mysql-pv.yaml
   ```

1. Despliega el contenido del archivo YAML:

   ```shell
   kubectl apply -f https://k8s.io/examples/application/mysql/mysql-deployment.yaml
   ```

1. Muestra información sobre el Deployment:

   ```shell
   kubectl describe deployment mysql
   ```

   El resultado es similar a este:

   ```
   Name:                 mysql
   Namespace:            default
   CreationTimestamp:    Tue, 01 Nov 2016 11:18:45 -0700
   Labels:               app=mysql
   Annotations:          deployment.kubernetes.io/revision=1
   Selector:             app=mysql
   Replicas:             1 desired | 1 updated | 1 total | 0 available | 1 unavailable
   StrategyType:         Recreate
   MinReadySeconds:      0
   Pod Template:
     Labels:       app=mysql
     Containers:
       mysql:
       Image:      mysql:9
       Port:       3306/TCP
       Environment:
         MYSQL_ROOT_PASSWORD:      password
       Mounts:
         /var/lib/mysql from mysql-persistent-storage (rw)
     Volumes:
       mysql-persistent-storage:
       Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
       ClaimName:  mysql-pv-claim
       ReadOnly:   false
   Conditions:
     Type          Status  Reason
     ----          ------  ------
     Available     False   MinimumReplicasUnavailable
     Progressing   True    ReplicaSetUpdated
   OldReplicaSets:       <none>
   NewReplicaSet:        mysql-63082529 (1/1 replicas created)
   Events:
     FirstSeen    LastSeen    Count    From                SubobjectPath    Type        Reason            Message
     ---------    --------    -------  ------------------  ---------------  --------  ----------------  ---------
     33s          33s         1        {deployment-controller }             Normal      ScalingReplicaSet Scaled up replica set mysql-63082529 to 1
   ```

1. Enumera los Pods creados por el Deployment:

   ```shell
   kubectl get pods -l app=mysql
   ```

   El resultado es similar a este:

   ```
   NAME                   READY     STATUS    RESTARTS   AGE
   mysql-63082529-2z3ki   1/1       Running   0          3m
   ```

1. Inspecciona el PersistentVolumeClaim:

   ```shell
   kubectl describe pvc mysql-pv-claim
   ```

   El resultado es similar a este:

   ```
   Name:         mysql-pv-claim
   Namespace:    default
   StorageClass:
   Status:       Bound
   Volume:       mysql-pv-volume
   Labels:       <none>
   Annotations:    pv.kubernetes.io/bind-completed=yes
                   pv.kubernetes.io/bound-by-controller=yes
   Capacity:     20Gi
   Access Modes: RWO
   Events:       <none>
   ```

## Acceder a la instancia de MySQL

El archivo YAML anterior crea un Service que
permite a otros Pods del clúster acceder a la base de datos. La opción del Service
`clusterIP: None` permite que el nombre DNS del Service se resuelva directamente a la
dirección IP del Pod. Esto es óptimo cuando solo tienes un Pod
detrás de un Service y no tienes previsto aumentar el número de Pods.

Ejecuta un cliente de MySQL para conectarte al servidor:

```shell
kubectl run -it --rm --image=mysql:9 --restart=Never mysql-client -- mysql -h mysql -ppassword
```

Este comando crea un Pod nuevo en el clúster que ejecuta un cliente de MySQL
y lo conecta al servidor a través del Service. Si se conecta, sabrás que tu
base de datos MySQL con estado está activa y funcionando.

```
Waiting for pod default/mysql-client-274442439-zyp6i to be running, status is Pending, pod ready: false
If you don't see a command prompt, try pressing enter.

mysql>
```

## Actualizar

La imagen o cualquier otra parte del Deployment se puede actualizar como de costumbre
con el comando `kubectl apply`. Estas son algunas precauciones específicas de las aplicaciones con estado:

- No escales la aplicación. Esta configuración es solo para aplicaciones de una sola instancia.
  El PersistentVolume subyacente solo se puede montar en un Pod.
  Para aplicaciones con estado en clúster, consulta la
  [documentación de StatefulSet](/docs/concepts/workloads/controllers/statefulset/).
- Usa `strategy:` `type: Recreate` en el archivo YAML de configuración del Deployment.
  Esto indica a Kubernetes que _no_ use actualizaciones graduales. Las actualizaciones graduales
  no funcionarán, ya que no puedes tener más de un Pod ejecutándose a la vez.
  La estrategia `Recreate` detendrá el primer Pod antes de crear uno nuevo con la configuración actualizada.

## Eliminar un Deployment

Elimina los objetos desplegados por nombre:

```shell
kubectl delete deployment,svc mysql
kubectl delete pvc mysql-pv-claim
kubectl delete pv mysql-pv-volume
```

Si aprovisionaste manualmente un PersistentVolume, también debes eliminarlo manualmente,
así como liberar el recurso subyacente.
Si utilizaste un aprovisionador dinámico, este elimina automáticamente el
PersistentVolume cuando detecta que eliminaste el PersistentVolumeClaim.
Algunos aprovisionadores dinámicos (como los de EBS y PD) también liberan el
recurso subyacente al eliminar el PersistentVolume.

## {{% heading "whatsnext" %}}

- Obtén más información sobre los [objetos Deployment](/docs/concepts/workloads/controllers/deployment/).

- Obtén más información sobre [desplegar aplicaciones](/docs/tasks/run-application/run-stateless-application-deployment/)

- [Documentación de kubectl run](/docs/reference/generated/kubectl/kubectl-commands/#run)

- [Volúmenes](/docs/concepts/storage/volumes/) y [Persistent Volumes](/docs/concepts/storage/persistent-volumes/)
