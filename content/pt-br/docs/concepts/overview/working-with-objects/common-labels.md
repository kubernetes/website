---
title: Labels Recomendadas
content_type: concept
weight: 100
---

<!-- overview -->
Você pode visualizar e gerenciar objetos do Kubernetes com outras ferramentas
além do kubectl e do painel. Um conjunto comum de labels permite que as
ferramentas funcionem de forma interoperável, descrevendo os objetos de uma
maneira comum que todas as ferramentas conseguem entender.

Além de dar suporte às ferramentas, as labels recomendadas descrevem as
aplicações de uma forma que permite consultá-las.


<!-- body -->
Os metadados são organizados em torno do conceito de uma _aplicação_. O
Kubernetes não é uma plataforma como serviço (PaaS) e não possui nem impõe uma
noção formal de aplicação. Em vez disso, as aplicações são informais e
descritas por meio de metadados. A definição do que uma aplicação contém é
flexível.

{{< note >}}
Estas são labels recomendadas. Elas facilitam o gerenciamento de aplicações,
mas não são obrigatórias para nenhuma das ferramentas principais.
{{< /note >}}

Labels e anotações compartilhadas usam um prefixo comum: `app.kubernetes.io`.
Labels sem prefixo são privadas para os usuários. O prefixo compartilhado
garante que as labels compartilhadas não interfiram nas labels personalizadas
dos usuários.

## Labels {#labels}

Para aproveitar ao máximo o uso dessas labels, elas devem ser aplicadas em
todos os objetos de recurso.

| Chave                               | Descrição             | Exemplo  | Tipo |
| ----------------------------------- | --------------------- | -------- | ---- |
| `app.kubernetes.io/name`            | O nome da aplicação | `mysql` | string |
| `app.kubernetes.io/instance`        | Um nome único que identifica a instância de uma aplicação | `mysql-abcxyz` | string |
| `app.kubernetes.io/version`         | A versão atual da aplicação (por exemplo, uma [SemVer 1.0](https://semver.org/spec/v1.0.0.html), hash de revisão etc.) | `5.7.21` | string |
| `app.kubernetes.io/component`       | O componente dentro da arquitetura | `database` | string |
| `app.kubernetes.io/part-of`         | O nome de uma aplicação de nível mais alto da qual esta faz parte | `wordpress` | string |
| `app.kubernetes.io/managed-by`      | A ferramenta usada para gerenciar a operação de uma aplicação | `Helm` | string |

Para ilustrar essas labels em ação, considere o seguinte objeto {{< glossary_tooltip text="StatefulSet" term_id="statefulset" >}}:

```yaml
# Isto é um trecho
apiVersion: apps/v1
kind: StatefulSet
metadata:
  labels:
    app.kubernetes.io/name: mysql
    app.kubernetes.io/instance: mysql-abcxyz
    app.kubernetes.io/version: "5.7.21"
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: wordpress
    app.kubernetes.io/managed-by: Helm
```

## Aplicações e instâncias de aplicações {#applications-and-instances-of-applications}

Uma aplicação pode ser instalada uma ou mais vezes em um cluster Kubernetes e,
em alguns casos, no mesmo namespace. Por exemplo, o WordPress pode ser
instalado mais de uma vez, sendo que sites diferentes são instalações
diferentes do WordPress.

O nome de uma aplicação e o nome da instância são registrados separadamente.
Por exemplo, o WordPress tem `wordpress` como valor de `app.kubernetes.io/name`,
enquanto tem um nome de instância, representado por `app.kubernetes.io/instance`,
com o valor `wordpress-abcxyz`. Isso permite que a aplicação e a instância da
aplicação sejam identificáveis. Cada instância de uma aplicação deve ter um
nome único.

## Exemplos {#examples}

Para ilustrar diferentes formas de usar essas labels, os exemplos a seguir
têm níveis de complexidade variados.

### Um serviço simples sem estado {#a-simple-stateless-service}

Considere o caso de um serviço simples sem estado, implantado usando objetos `Deployment` e `Service`. Os dois trechos a seguir mostram como as labels podem ser usadas em sua forma mais simples.

O `Deployment` é usado para supervisionar os Pods que executam a própria aplicação.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/name: myservice
    app.kubernetes.io/instance: myservice-abcxyz
...
```

O `Service` é usado para expor a aplicação.
```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/name: myservice
    app.kubernetes.io/instance: myservice-abcxyz
...
```

### Aplicação web com um banco de dados {#web-application-with-a-database}

Considere uma aplicação um pouco mais complexa: uma aplicação web (WordPress)
que usa um banco de dados (MySQL), instalada usando o Helm. Os trechos a seguir
ilustram o início dos objetos usados para implantar essa aplicação.

O início do `Deployment` a seguir é usado para o WordPress:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/name: wordpress
    app.kubernetes.io/instance: wordpress-abcxyz
    app.kubernetes.io/version: "4.9.4"
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/component: server
    app.kubernetes.io/part-of: wordpress
...
```

O `Service` é usado para expor o WordPress:

```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/name: wordpress
    app.kubernetes.io/instance: wordpress-abcxyz
    app.kubernetes.io/version: "4.9.4"
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/component: server
    app.kubernetes.io/part-of: wordpress
...
```

O MySQL é exposto como um `StatefulSet`, com metadados tanto dele quanto da aplicação maior à qual pertence:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  labels:
    app.kubernetes.io/name: mysql
    app.kubernetes.io/instance: mysql-abcxyz
    app.kubernetes.io/version: "5.7.21"
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: wordpress
...
```

O `Service` é usado para expor o MySQL como parte do WordPress:

```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/name: mysql
    app.kubernetes.io/instance: mysql-abcxyz
    app.kubernetes.io/version: "5.7.21"
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: wordpress
...
```

Com o `StatefulSet` e o `Service` do MySQL, você notará que estão incluídas informações tanto sobre o MySQL quanto sobre o WordPress, a aplicação mais ampla.
