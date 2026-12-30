---
title: Referencia rápida de kubectl
content_type: concept
weight: 10 # highlight it
card:
  name: tasks
  weight: 10
---

<!-- overview -->

Esta página contiene una lista de comandos y flags de `kubectl` de uso común.

{{< note >}}
Estas instrucciones son para Kubernetes v{{< skew currentVersion >}}. Para comprobar la versión, usa el comando `kubectl version`.
{{< /note >}}
<!-- body -->

## Autocompletado de kubectl

### BASH

```bash
source <(kubectl completion bash) # configura el autocompletado de bash en la shell actual; primero hay que instalar el paquete bash-completion.
echo "source <(kubectl completion bash)" >> ~/.bashrc # añade el autocompletado de forma permanente a tu shell de bash.
```

También puedes usar un alias abreviado para `kubectl` que también funciona con el autocompletado:

```bash
alias k=kubectl
complete -o default -F __start_kubectl k
```

### ZSH

```bash
source <(kubectl completion zsh)  # configura el autocompletado de zsh en la shell actual
echo '[[ $commands[kubectl] ]] && source <(kubectl completion zsh)' >> ~/.zshrc # añade el autocompletado de forma permanente a tu shell de zsh
```

### FISH

{{< note >}}
Requiere la versión 1.23 o superior de kubectl.
{{< /note >}}

```bash
echo 'kubectl completion fish | source' > ~/.config/fish/completions/kubectl.fish && source ~/.config/fish/completions/kubectl.fish
```

### Una nota sobre `--all-namespaces`

Añadir `--all-namespaces` es algo tan frecuente que conviene conocer la forma abreviada de `--all-namespaces`:

```kubectl -A```

## Contexto y configuración de kubectl

Define con qué clúster de Kubernetes se comunica `kubectl` y modifica la información
de configuración. Consulta la documentación [Autenticación entre clústeres con kubeconfig](/docs/tasks/access-application-cluster/configure-access-multiple-clusters/) para
obtener información detallada sobre el archivo de configuración.

```bash
kubectl config view # Muestra la configuración combinada de kubeconfig.

# usa varios archivos kubeconfig al mismo tiempo y muestra la configuración combinada
KUBECONFIG=~/.kube/config:~/.kube/kubconfig2

kubectl config view

# Muestra la configuración combinada de kubeconfig, los datos de los certificados en bruto y los secretos expuestos
kubectl config view --raw

# obtiene la contraseña del usuario e2e
kubectl config view -o jsonpath='{.users[?(@.name == "e2e")].user.password}'

# obtiene el certificado del usuario e2e
kubectl config view --raw -o jsonpath='{.users[?(.name == "e2e")].user.client-certificate-data}' | base64 -d

kubectl config view -o jsonpath='{.users[].name}'    # muestra el primer usuario
kubectl config view -o jsonpath='{.users[*].name}'   # obtiene una lista de usuarios
kubectl config get-contexts                          # muestra la lista de contextos
kubectl config get-contexts -o name                  # obtiene los nombres de todos los contextos
kubectl config current-context                       # muestra el contexto actual
kubectl config use-context my-cluster-name           # establece my-cluster-name como contexto predeterminado

kubectl config set-cluster my-cluster-name           # define una entrada de clúster en el kubeconfig

# configura en el kubeconfig la URL del servidor proxy que usará este cliente para sus peticiones
kubectl config set-cluster my-cluster-name --proxy-url=my-proxy-url

# añade a tu kubeconfig un nuevo usuario que admite autenticación básica
kubectl config set-credentials kubeuser/foo.kubernetes.com --username=kubeuser --password=kubepassword

# guarda de forma permanente el espacio de nombres para todos los comandos de kubectl posteriores en ese contexto.
kubectl config set-context --current --namespace=ggckad-s2

# define un contexto con un nombre de usuario y un espacio de nombres específicos.
kubectl config set-context gce --user=cluster-admin --namespace=foo \
  && kubectl config use-context gce

kubectl config unset users.foo                       # elimina el usuario foo

# alias corto para establecer o mostrar el contexto o el espacio de nombres (solo funciona en bash y shells compatibles con bash; hay que establecer el contexto actual antes de usar kn para definir el espacio de nombres)
alias kx='f() { [ "$1" ] && kubectl config use-context $1 || kubectl config current-context ; } ; f'
alias kn='f() { [ "$1" ] && kubectl config set-context --current --namespace $1 || kubectl config view --minify | grep namespace | cut -d" " -f6 ; } ; f'
```

## kubectl apply

`apply` gestiona aplicaciones mediante archivos que definen recursos de Kubernetes. Crea y actualiza recursos en un clúster al ejecutar `kubectl apply`. Esta es la forma recomendada de gestionar aplicaciones de Kubernetes en producción. Consulta el [libro de Kubectl](https://kubectl.docs.kubernetes.io).

## Creación de objetos

Los manifiestos de Kubernetes se pueden definir en YAML o JSON. Se pueden usar las extensiones de archivo `.yaml`,
`.yml` y `.json`.

```bash
kubectl apply -f ./my-manifest.yaml                 # crea uno o varios recursos
kubectl apply -f ./my1.yaml -f ./my2.yaml           # crea recursos a partir de varios archivos
kubectl apply -f ./dir                              # crea los recursos de todos los archivos de manifiesto del directorio dir
kubectl apply -f https://example.com/manifest.yaml  # crea recursos a partir de una URL (nota: este es un dominio de ejemplo y no contiene un manifiesto válido)
kubectl create deployment nginx --image=nginx       # inicia una sola instancia de nginx

# crea un Job que imprime "Hello World"
kubectl create job hello --image=busybox:1.28 -- echo "Hello World"

# crea un CronJob que imprime "Hello World" cada minuto
kubectl create cronjob hello --image=busybox:1.28   --schedule="*/1 * * * *" -- echo "Hello World"

kubectl explain pods                           # obtiene la documentación de los manifiestos de Pod

# Crea varios objetos YAML desde la entrada estándar (stdin)
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: busybox-sleep
spec:
  containers:
  - name: busybox
    image: busybox:1.28
    args:
    - sleep
    - "1000000"
---
apiVersion: v1
kind: Pod
metadata:
  name: busybox-sleep-less
spec:
  containers:
  - name: busybox
    image: busybox:1.28
    args:
    - sleep
    - "1000"
EOF

# Crea un Secret con varias claves
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
data:
  password: $(echo -n "s33msi4" | base64 -w0)
  username: $(echo -n "jane" | base64 -w0)
EOF

```

## Visualización y búsqueda de recursos

```bash
# Comandos get con salida básica
kubectl get services                          # Lista todos los Services del espacio de nombres
kubectl get pods --all-namespaces             # Lista todos los Pods de todos los espacios de nombres
kubectl get pods -o wide                      # Lista todos los Pods del espacio de nombres actual, con más detalles
kubectl get deployment my-dep                 # Lista un Deployment concreto
kubectl get pods                              # Lista todos los Pods del espacio de nombres
kubectl get pod my-pod -o yaml                # Obtiene el YAML de un Pod

# Comandos describe con salida detallada
kubectl describe nodes my-node
kubectl describe pods my-pod

# Lista los Services ordenados por nombre
kubectl get services --sort-by=.metadata.name

# Lista los Pods ordenados por número de reinicios
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'

# Lista los PersistentVolumes ordenados por capacidad
kubectl get pv --sort-by=.spec.capacity.storage

# Obtiene la etiqueta de versión de todos los Pods con la etiqueta app=cassandra
kubectl get pods --selector=app=cassandra -o \
  jsonpath='{.items[*].metadata.labels.version}'

# Obtiene el valor de una clave que contiene puntos, p. ej., 'ca.crt'
kubectl get configmap myconfig \
  -o jsonpath='{.data.ca\.crt}'

# Obtiene un valor codificado en base64 cuya clave usa guiones en lugar de guiones bajos.
kubectl get secret my-secret --template='{{index .data "key-name-with-dashes"}}'

# Obtiene todos los nodos de trabajo (usa un selector para excluir los resultados que tengan una etiqueta
# llamada 'node-role.kubernetes.io/control-plane')
kubectl get node --selector='!node-role.kubernetes.io/control-plane'

# Obtiene todos los Pods en ejecución del espacio de nombres
kubectl get pods --field-selector=status.phase=Running

# Obtiene las ExternalIP de todos los nodos
kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="ExternalIP")].address}'

# Lista los nombres de los Pods que pertenecen a un RC concreto
# El comando "jq" es útil para transformaciones demasiado complejas para jsonpath; se puede encontrar en https://jqlang.github.io/jq/
sel=${$(kubectl get rc my-rc --output=json | jq -j '.spec.selector | to_entries | .[] | "\(.key)=\(.value),"')%?}
echo $(kubectl get pods --selector=$sel --output=jsonpath={.items..metadata.name})

# Muestra las etiquetas de todos los Pods (o de cualquier otro objeto de Kubernetes que admita etiquetas)
kubectl get pods --show-labels

# Comprueba qué nodos están listos
JSONPATH='{range .items[*]}{@.metadata.name}:{range @.status.conditions[*]}{@.type}={@.status};{end}{end}' \
 && kubectl get nodes -o jsonpath="$JSONPATH" | grep "Ready=True"

# Comprueba qué nodos están listos usando custom-columns
kubectl get node -o custom-columns='NODE_NAME:.metadata.name,STATUS:.status.conditions[?(@.type=="Ready")].status'

# Muestra los Secrets decodificados sin herramientas externas
kubectl get secret my-secret -o go-template='{{range $k,$v := .data}}{{"### "}}{{$k}}{{"\n"}}{{$v|base64decode}}{{"\n\n"}}{{end}}'

# Lista todos los Secrets que usa actualmente un Pod
kubectl get pods -o json | jq '.items[].spec.containers[].env[]?.valueFrom.secretKeyRef.name' | grep -v null | sort | uniq

# Lista todos los ID de contenedor de los init containers de todos los Pods
# Útil para limpiar contenedores detenidos sin eliminar los init containers.
kubectl get pods --all-namespaces -o jsonpath='{range .items[*].status.initContainerStatuses[*]}{.containerID}{"\n"}{end}' | cut -d/ -f3

# Lista los Events ordenados por marca de tiempo
kubectl get events --sort-by=.metadata.creationTimestamp

# Lista todos los eventos de advertencia
kubectl events --types=Warning

# Compara el estado actual del clúster con el estado que tendría el clúster si se aplicara el manifiesto.
kubectl diff -f ./my-manifest.yaml

# Genera un árbol, separado por puntos, de todas las claves devueltas para los nodos
# Útil para localizar una clave dentro de una estructura JSON anidada y compleja
kubectl get nodes -o json | jq -c 'paths|join(".")'

# Genera un árbol, separado por puntos, de todas las claves devueltas para los Pods, etc.
kubectl get pods -o json | jq -c 'paths|join(".")'

# Muestra las variables de entorno de todos los Pods, suponiendo que los Pods tienen un contenedor predeterminado, que se usa el espacio de nombres predeterminado y que se admite el comando `env`.
# Útil para ejecutar cualquier comando admitido en todos los Pods, no solo `env`
for pod in $(kubectl get po --output=jsonpath={.items..metadata.name}); do echo $pod && kubectl exec -it $pod -- env; done

# Obtiene el subrecurso status de un Deployment
kubectl get deployment nginx-deployment --subresource=status
```

## Actualización de recursos

```bash
kubectl set image deployment/frontend www=image:v2               # Actualización progresiva (rolling update) de los contenedores "www" del Deployment "frontend", actualizando la imagen
kubectl rollout history deployment/frontend                      # Consulta el historial de despliegues, incluida la revisión
kubectl rollout undo deployment/frontend                         # Revierte al despliegue anterior
kubectl rollout undo deployment/frontend --to-revision=2         # Revierte a una revisión específica
kubectl rollout status -w deployment/frontend                    # Observa el estado de la actualización progresiva (rolling update) del Deployment "frontend" hasta que termine
kubectl rollout restart deployment/frontend                      # Reinicio progresivo (rolling restart) del Deployment "frontend"


cat pod.json | kubectl replace -f -                              # Reemplaza un Pod a partir del JSON recibido por la entrada estándar (stdin)

# Reemplazo forzado: elimina el recurso y luego lo vuelve a crear. Provocará una interrupción del servicio.
kubectl replace --force -f ./pod.json

# Crea un Service para un nginx replicado, que atiende en el puerto 80 y se conecta a los contenedores en el puerto 8000
kubectl expose rc nginx --port=80 --target-port=8000

# Actualiza a v4 la versión (tag) de la imagen de un Pod con un solo contenedor
kubectl get pod mypod -o yaml | sed 's/\(image: myimage\):.*$/\1:v4/' | kubectl replace -f -

kubectl label pods my-pod new-label=awesome                      # Añade una etiqueta
kubectl label pods my-pod new-label-                             # Elimina una etiqueta
kubectl label pods my-pod new-label=new-value --overwrite        # Sobrescribe un valor existente
kubectl annotate pods my-pod icon-url=http://goo.gl/XXBTWq       # Añade una anotación
kubectl annotate pods my-pod icon-url-                           # Elimina una anotación
kubectl autoscale deployment foo --min=2 --max=10                # Escala automáticamente el Deployment "foo"
```

## Aplicación de parches a recursos

```bash
# Actualiza parcialmente un nodo
kubectl patch node k8s-node-1 -p '{"spec":{"unschedulable":true}}'

# Actualiza la imagen de un contenedor; spec.containers[*].name es obligatorio porque es una clave de fusión (merge key)
kubectl patch pod valid-pod -p '{"spec":{"containers":[{"name":"kubernetes-serve-hostname","image":"new image"}]}}'

# Actualiza la imagen de un contenedor usando un parche JSON con arrays posicionales
kubectl patch pod valid-pod --type='json' -p='[{"op": "replace", "path": "/spec/containers/0/image", "value":"new image"}]'

# Desactiva el livenessProbe de un Deployment usando un parche JSON con arrays posicionales
kubectl patch deployment valid-deployment  --type json   -p='[{"op": "remove", "path": "/spec/template/spec/containers/0/livenessProbe"}]'

# Añade un nuevo elemento a un array posicional
kubectl patch sa default --type='json' -p='[{"op": "add", "path": "/secrets/1", "value": {"name": "whatever" } }]'

# Actualiza el número de réplicas de un Deployment aplicando un parche a su subrecurso scale
kubectl patch deployment nginx-deployment --subresource='scale' --type='merge' -p '{"spec":{"replicas":2}}'
```

## Edición de recursos

Edita cualquier recurso de la API en tu editor preferido.

```bash
kubectl edit svc/docker-registry                      # Edita el Service llamado docker-registry
KUBE_EDITOR="nano" kubectl edit svc/docker-registry   # Usa un editor alternativo
```

## Escalado de recursos

```bash
kubectl scale --replicas=3 rs/foo                                 # Escala a 3 el ReplicaSet llamado 'foo'
kubectl scale --replicas=3 -f foo.yaml                            # Escala a 3 el recurso especificado en "foo.yaml"
kubectl scale --current-replicas=2 --replicas=3 deployment/mysql  # Si el tamaño actual del Deployment llamado mysql es 2, escala mysql a 3
kubectl scale --replicas=5 rc/foo rc/bar rc/baz                   # Escala varios controladores de replicación
```

## Eliminación de recursos

```bash
kubectl delete -f ./pod.json                                      # Elimina un Pod usando el tipo y el nombre especificados en pod.json
kubectl delete pod unwanted --now                                 # Elimina un Pod sin periodo de gracia
kubectl delete pod,service baz foo                                # Elimina los Pods y Services que se llaman "baz" y "foo"
kubectl delete pods,services -l name=myLabel                      # Elimina los Pods y Services con la etiqueta name=myLabel
kubectl -n my-ns delete pod,svc --all                             # Elimina todos los Pods y Services del espacio de nombres my-ns
# Elimina todos los Pods que coinciden con el patrón pattern1 o pattern2 de awk
kubectl get pods  -n mynamespace --no-headers=true | awk '/pattern1|pattern2/{print $1}' | xargs  kubectl delete -n mynamespace pod
```

## Interacción con Pods en ejecución

```bash
kubectl logs my-pod                                 # muestra los logs del Pod (stdout)
kubectl logs -l name=myLabel                        # muestra los logs de los Pods con la etiqueta name=myLabel (stdout)
kubectl logs my-pod --previous                      # muestra los logs del Pod (stdout) de una ejecución anterior de un contenedor
kubectl logs my-pod -c my-container                 # muestra los logs de un contenedor del Pod (stdout, caso de varios contenedores)
kubectl logs -l name=myLabel -c my-container        # muestra los logs de un contenedor de los Pods con la etiqueta name=myLabel (stdout)
kubectl logs my-pod -c my-container --previous      # muestra los logs de un contenedor del Pod (stdout, caso de varios contenedores) de una ejecución anterior de un contenedor
kubectl logs -f my-pod                              # muestra en tiempo real los logs del Pod (stdout)
kubectl logs -f my-pod -c my-container              # muestra en tiempo real los logs de un contenedor del Pod (stdout, caso de varios contenedores)
kubectl logs -f -l name=myLabel --all-containers    # muestra en tiempo real los logs de todos los Pods con la etiqueta name=myLabel (stdout)
kubectl run -i --tty busybox --image=busybox:1.28 -- sh  # Ejecuta un Pod como shell interactiva
kubectl run nginx --image=nginx -n mynamespace      # Inicia una sola instancia de un Pod de nginx en el espacio de nombres mynamespace
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
                                                    # Genera la especificación para ejecutar el Pod nginx y la escribe en un archivo llamado pod.yaml
kubectl attach my-pod -i                            # Se conecta a un contenedor en ejecución
kubectl port-forward my-pod 5000:6000               # Escucha en el puerto 5000 de la máquina local y reenvía al puerto 6000 de my-pod
kubectl exec my-pod -- ls /                         # Ejecuta un comando en un Pod existente (caso de 1 contenedor)
kubectl exec --stdin --tty my-pod -- /bin/sh        # Acceso mediante shell interactiva a un Pod en ejecución (caso de 1 contenedor)
kubectl exec my-pod -c my-container -- ls /         # Ejecuta un comando en un Pod existente (caso de varios contenedores)
kubectl debug my-pod -it --image=busybox:1.28       # Crea una sesión de depuración interactiva dentro de un Pod existente y se conecta a ella de inmediato
kubectl debug node/my-node -it --image=busybox:1.28 # Crea una sesión de depuración interactiva en un nodo y se conecta a ella de inmediato
kubectl top pod                                     # Muestra las métricas de todos los Pods del espacio de nombres predeterminado
kubectl top pod POD_NAME --containers               # Muestra las métricas de un Pod determinado y de sus contenedores
kubectl top pod POD_NAME --sort-by=cpu              # Muestra las métricas de un Pod determinado y las ordena por 'cpu' o 'memory'
```
## Copia de archivos y directorios hacia y desde contenedores

```bash
kubectl cp /tmp/foo_dir my-pod:/tmp/bar_dir            # Copia el directorio local /tmp/foo_dir en /tmp/bar_dir de un Pod remoto del espacio de nombres actual
kubectl cp /tmp/foo my-pod:/tmp/bar -c my-container    # Copia el archivo local /tmp/foo en /tmp/bar de un contenedor específico de un Pod remoto
kubectl cp /tmp/foo my-namespace/my-pod:/tmp/bar       # Copia el archivo local /tmp/foo en /tmp/bar de un Pod remoto del espacio de nombres my-namespace
kubectl cp my-namespace/my-pod:/tmp/foo /tmp/bar       # Copia /tmp/foo de un Pod remoto en /tmp/bar de la máquina local
```
{{< note >}}
`kubectl cp` requiere que el binario 'tar' esté presente en la imagen de tu contenedor. Si 'tar' no está presente, `kubectl cp` fallará.
Para casos de uso avanzados, como enlaces simbólicos, expansión de comodines o conservación de los permisos de los archivos, considera usar `kubectl exec`.
{{< /note >}}

```bash
tar cf - /tmp/foo | kubectl exec -i -n my-namespace my-pod -- tar xf - -C /tmp/bar           # Copia el archivo local /tmp/foo en /tmp/bar de un Pod remoto del espacio de nombres my-namespace
kubectl exec -n my-namespace my-pod -- tar cf - /tmp/foo | tar xf - -C /tmp/bar    # Copia /tmp/foo de un Pod remoto en /tmp/bar de la máquina local
```


## Interacción con Deployments y Services
```bash
kubectl logs deploy/my-deployment                         # muestra los logs de los Pods de un Deployment (caso de un solo contenedor)
kubectl logs deploy/my-deployment -c my-container         # muestra los logs de los Pods de un Deployment (caso de varios contenedores)

kubectl port-forward svc/my-service 5000                  # escucha en el puerto local 5000 y reenvía al puerto 5000 del backend del Service
kubectl port-forward svc/my-service 5000:my-service-port  # escucha en el puerto local 5000 y reenvía al puerto de destino del Service llamado <my-service-port>

kubectl port-forward deploy/my-deployment 5000:6000       # escucha en el puerto local 5000 y reenvía al puerto 6000 de un Pod creado por <my-deployment>
kubectl exec deploy/my-deployment -- ls                   # ejecuta un comando en el primer Pod y el primer contenedor del Deployment (casos de uno o varios contenedores)
```

## Interacción con nodos y el clúster

```bash
kubectl cordon my-node                                                # Marca my-node como no programable
kubectl drain my-node                                                 # Drena my-node como preparación para el mantenimiento
kubectl uncordon my-node                                              # Marca my-node como programable
kubectl top node                                                      # Muestra las métricas de todos los nodos
kubectl top node my-node                                              # Muestra las métricas de un nodo determinado
kubectl cluster-info                                                  # Muestra las direcciones del nodo maestro (master) y de los servicios
kubectl cluster-info dump                                             # Vuelca el estado actual del clúster en stdout
kubectl cluster-info dump --output-directory=/path/to/cluster-state   # Vuelca el estado actual del clúster en /path/to/cluster-state

# Muestra los taints que existen en los nodos actuales.
kubectl get nodes -o='custom-columns=NodeName:.metadata.name,TaintKey:.spec.taints[*].key,TaintValue:.spec.taints[*].value,TaintEffect:.spec.taints[*].effect'

# Si ya existe un taint con esa clave y ese efecto, su valor se reemplaza por el especificado.
kubectl taint nodes foo dedicated=special-user:NoSchedule
```

### Tipos de recursos

Lista todos los tipos de recursos admitidos junto con sus nombres abreviados, su [grupo de API](/docs/concepts/overview/kubernetes-api/#api-groups-and-versioning), si pertenecen a un [espacio de nombres](/docs/concepts/overview/working-with-objects/namespaces) y su [kind](/docs/concepts/overview/working-with-objects/):

```bash
kubectl api-resources
```

Otras operaciones para explorar los recursos de la API:

```bash
kubectl api-resources --namespaced=true      # Todos los recursos que pertenecen a un espacio de nombres
kubectl api-resources --namespaced=false     # Todos los recursos que no pertenecen a un espacio de nombres
kubectl api-resources -o name                # Todos los recursos con salida simple (solo el nombre del recurso)
kubectl api-resources -o wide                # Todos los recursos con salida ampliada (también llamada "wide")
kubectl api-resources --verbs=list,get       # Todos los recursos que admiten los verbos de petición "list" y "get"
kubectl api-resources --api-group=extensions # Todos los recursos del grupo de API "extensions"
```

### Formato de la salida

Para mostrar los detalles en tu terminal con un formato específico, añade el flag `-o` (o `--output`) a un comando de `kubectl` que lo admita.

Formato de salida | Descripción
--------------| -----------
`-o=custom-columns=<spec>` | Imprime una tabla usando una lista de columnas personalizadas separadas por comas
`-o=custom-columns-file=<filename>` | Imprime una tabla usando la plantilla de columnas personalizadas del archivo `<filename>`
`-o=go-template=<template>`     | Imprime los campos definidos en una [plantilla de Go](https://pkg.go.dev/text/template)
`-o=go-template-file=<filename>` | Imprime los campos definidos por la [plantilla de Go](https://pkg.go.dev/text/template) del archivo `<filename>`
`-o=json`     | Muestra un objeto de la API en formato JSON
`-o=jsonpath=<template>` | Imprime los campos definidos en una expresión [jsonpath](/docs/reference/kubectl/jsonpath)
`-o=jsonpath-file=<filename>` | Imprime los campos definidos por la expresión [jsonpath](/docs/reference/kubectl/jsonpath) del archivo `<filename>`
`-o=kyaml`    | Muestra un objeto de la API en formato [KYAML](/docs/reference/encodings/kyaml). KYAML es un dialecto de YAML específico de Kubernetes y se puede analizar como YAML.
`-o=name`     | Imprime solo el nombre del recurso y nada más
`-o=wide`     | Muestra la salida en formato de texto plano con información adicional; en el caso de los pods, se incluye el nombre del nodo
`-o=yaml`     | Muestra un objeto de la API en formato YAML

Ejemplos de uso de `-o=custom-columns`:

```bash
# Todas las imágenes en ejecución en un clúster
kubectl get pods -A -o=custom-columns='DATA:spec.containers[*].image'

# Todas las imágenes en ejecución en el espacio de nombres default, agrupadas por Pod
kubectl get pods --namespace default --output=custom-columns="NAME:.metadata.name,IMAGE:.spec.containers[*].image"

 # Todas las imágenes excepto "registry.k8s.io/coredns:1.6.2"
kubectl get pods -A -o=custom-columns='DATA:spec.containers[?(@.image!="registry.k8s.io/coredns:1.6.2")].image'

# Todos los campos dentro de metadata, sea cual sea su nombre
kubectl get pods -A -o=custom-columns='DATA:metadata.*'
```

Hay más ejemplos en la [documentación de referencia](/docs/reference/kubectl/#custom-columns) de kubectl.

### Nivel de detalle de la salida de kubectl y depuración

El nivel de detalle de kubectl se controla con los flags `-v` o `--v`, seguidos de un número entero que representa el nivel de log. Las convenciones generales de registro de logs de Kubernetes y los niveles de log asociados se describen [aquí](https://github.com/kubernetes/community/blob/main/contributors/devel/sig-instrumentation/logging.md).

Nivel de detalle | Descripción
--------------| -----------
`--v=0` | Por lo general, es útil que esto sea *siempre* visible para quien opera el clúster.
`--v=1` | Un nivel de log predeterminado razonable si no quieres mucho detalle.
`--v=2` | Información útil sobre el estado estable del servicio y mensajes de log importantes que pueden relacionarse con cambios significativos en el sistema. Es el nivel de log predeterminado recomendado para la mayoría de los sistemas.
`--v=3` | Información ampliada sobre los cambios.
`--v=4` | Nivel de detalle de depuración.
`--v=5` | Nivel de detalle de trazas.
`--v=6` | Muestra los recursos solicitados.
`--v=7` | Muestra las cabeceras de las peticiones HTTP (en inglés).
`--v=8` | Muestra el contenido de las peticiones HTTP.
`--v=9` | Muestra el contenido de las peticiones HTTP sin truncarlo.

## {{% heading "whatsnext" %}}

* Conoce la [introducción a kubectl](/docs/concepts/overview/kubectl/) y su papel en el ecosistema de Kubernetes.
* Lee la [referencia de kubectl](/docs/reference/kubectl/) y aprende sobre [JsonPath](/docs/reference/kubectl/jsonpath).

* Consulta las opciones de [kubectl](/docs/reference/kubectl/kubectl/).

* Consulta las opciones de [kuberc](/docs/reference/kubectl/kuberc).

* Lee también las [convenciones de uso de kubectl](/docs/reference/kubectl/conventions/) para entender cómo usar kubectl en scripts reutilizables.

* Consulta más [hojas de referencia rápida (cheatsheets) de kubectl](https://github.com/dennyzhang/cheatsheet-kubernetes-A4) de la comunidad.
