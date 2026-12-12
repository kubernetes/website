---
title: Gestionar Secrets con kubectl
content_type: task
weight: 10
description: Crear objetos Secret con la herramienta de línea de comandos kubectl.
---

<!-- overview -->

Esta página te muestra cómo crear, editar, gestionar y eliminar
{{<glossary_tooltip text="Secrets" term_id="secret">}} de Kubernetes usando la herramienta
de línea de comandos `kubectl`.

## {{% heading "prerequisites" %}}

{{< include "task-tutorial-prereqs.md" >}}

<!-- steps -->

## Crear un Secret {#create-a-secret}

Un objeto `Secret` almacena datos confidenciales, como las credenciales
que usan los Pods para acceder a servicios. Por ejemplo, podrías necesitar un Secret para almacenar
el nombre de usuario y la contraseña necesarios para acceder a una base de datos.

Puedes crear el Secret pasando los datos sin procesar en el comando, o guardando
las credenciales en archivos que pasas en el comando. Los siguientes comandos
crean un Secret que almacena el nombre de usuario `admin` y la contraseña `S!B\*d$zDsb=`.

### Usar datos sin procesar {#use-raw-data}

Ejecuta el siguiente comando:

```shell
kubectl create secret generic db-user-pass \
    --from-literal=username=admin \
    --from-literal=password='S!B\*d$zDsb='
```
Debes usar comillas simples `''` para escapar caracteres especiales como `$`, `\`,
`*`, `=` y `!` en tus cadenas. Si no lo haces, tu terminal interpretará estos
caracteres.

{{< note >}}
El campo `stringData` de un Secret no funciona bien con server-side apply.
{{< /note >}}

### Usar archivos de origen {#use-source-files}

1. Guarda las credenciales en archivos:

   ```shell
   echo -n 'admin' > ./username.txt
   echo -n 'S!B\*d$zDsb=' > ./password.txt
   ```

   El flag `-n` garantiza que los archivos generados no tengan un carácter
   de nueva línea adicional al final del texto. Esto es importante porque, cuando `kubectl`
   lee un archivo y codifica su contenido en una cadena base64, el carácter de
   nueva línea adicional también se codifica. No necesitas escapar los caracteres
   especiales de las cadenas que incluyas en un archivo.

1. Pasa las rutas de los archivos en el comando `kubectl`:

   ```shell
   kubectl create secret generic db-user-pass \
       --from-file=./username.txt \
       --from-file=./password.txt
   ```

   El nombre de clave predeterminado es el nombre del archivo. Opcionalmente, puedes establecer el nombre de la clave
   usando `--from-file=[key=]source`. Por ejemplo:

   ```shell
   kubectl create secret generic db-user-pass \
       --from-file=username=./username.txt \
       --from-file=password=./password.txt
   ```

Con cualquiera de los dos métodos, la salida es similar a:

```
secret/db-user-pass created
```

### Verificar el Secret {#verify-the-secret}

Comprueba que el Secret se ha creado:

```shell
kubectl get secrets
```

La salida es similar a:

```
NAME              TYPE       DATA      AGE
db-user-pass      Opaque     2         51s
```

Consulta los detalles del Secret:

```shell
kubectl describe secret db-user-pass
```

La salida es similar a:

```
Name:            db-user-pass
Namespace:       default
Labels:          <none>
Annotations:     <none>

Type:            Opaque

Data
====
password:    12 bytes
username:    5 bytes
```

Los comandos `kubectl get` y `kubectl describe` evitan mostrar el contenido
de un `Secret` de forma predeterminada. Esto sirve para proteger el `Secret` de exponerse
accidentalmente o de quedar almacenado en el registro de una terminal.

### Decodificar el Secret {#decoding-secret}

1. Consulta el contenido del Secret que creaste:

   ```shell
   kubectl get secret db-user-pass -o jsonpath='{.data}'
   ```

   La salida es similar a:

   ```json
   { "password": "UyFCXCpkJHpEc2I9", "username": "YWRtaW4=" }
   ```

1. Decodifica el dato `password`:

   ```shell
   echo 'UyFCXCpkJHpEc2I9' | base64 --decode
   ```

   La salida es similar a:

   ```
   S!B\*d$zDsb=
   ```

   {{< caution >}}
   Este es un ejemplo con fines de documentación. En la práctica,
   este método podría hacer que el comando con los datos codificados se guarde en
   el historial de tu terminal. Cualquier persona con acceso a tu equipo podría encontrar el
   comando y decodificar el secreto. Un enfoque mejor es combinar los comandos para
   consultar y decodificar.
   {{< /caution >}}

   ```shell
   kubectl get secret db-user-pass -o jsonpath='{.data.password}' | base64 --decode
   ```

## Editar un Secret {#edit-secret}

Puedes editar un objeto `Secret` existente, a menos que sea
[inmutable](/docs/concepts/configuration/secret/). Para editar un
Secret, ejecuta el siguiente comando:

```shell
kubectl edit secrets <secret-name>
```

Esto abre tu editor predeterminado y te permite actualizar los valores del Secret
codificados en base64 en el campo `data`, como en el siguiente ejemplo:

```yaml
# Please edit the object below. Lines beginning with a '#' will be ignored,
# and an empty file will abort the edit. If an error occurs while saving this file, it will be
# reopened with the relevant failures.
#
apiVersion: v1
data:
  password: UyFCXCpkJHpEc2I9
  username: YWRtaW4=
kind: Secret
metadata:
  creationTimestamp: "2022-06-28T17:44:13Z"
  name: db-user-pass
  namespace: default
  resourceVersion: "12708504"
  uid: 91becd59-78fa-4c85-823f-6d44436242ac
type: Opaque
```

## Limpieza {#clean-up}

Para eliminar un Secret, ejecuta el siguiente comando:

```shell
kubectl delete secret db-user-pass
```

## {{% heading "whatsnext" %}}

- Lee más sobre el [concepto de Secret](/docs/concepts/configuration/secret/)
- Aprende a [gestionar Secrets usando un archivo de configuración](/docs/tasks/configmap-secret/managing-secret-using-config-file/)
- Aprende a [gestionar Secrets usando kustomize](/docs/tasks/configmap-secret/managing-secret-using-kustomize/)
