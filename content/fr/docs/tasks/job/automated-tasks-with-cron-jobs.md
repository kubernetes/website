---
title: Exécution de tâches automatisées avec un CronJob
min-kubernetes-server-version: v1.21
content_type: task
weight: 10
---

<!-- overview -->

Cette page montre comment exécuter des tâches automatisées à l'aide de l'objet {{< glossary_tooltip text="CronJob" term_id="cronjob" >}} de Kubernetes.

## {{% heading "prerequisites" %}}

* {{< include "task-tutorial-prereqs.md" >}}

<!-- steps -->

## Création d'un CronJob {#creating-a-cron-job}

Un CronJob nécessite un fichier de configuration.
Voici le manifeste d'un CronJob qui exécute une tâche de démonstration toutes les minutes :

{{% code_sample file="application/job/cronjob.yaml" %}}

Lancez l'exemple de CronJob avec la commande suivante :

```shell
kubectl create -f https://k8s.io/examples/application/job/cronjob.yaml
```
La sortie ressemble à ceci :

```
cronjob.batch/hello created
```

Une fois le CronJob créé, consultez son état avec la commande suivante :

```shell
kubectl get cronjob hello
```

La sortie ressemble à ceci :

```
NAME    SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
hello   */1 * * * *   False     0        <none>          10s
```

Comme le montre le résultat de la commande, le CronJob n'a encore planifié ni exécuté aucun Job.
{{< glossary_tooltip text="Surveillez" term_id="watch" >}} l'apparition du Job, qui doit être créé d'ici une minute environ :

```shell
kubectl get jobs --watch
```
La sortie ressemble à ceci :

```
NAME               COMPLETIONS   DURATION   AGE
hello-4111706356   0/1                      0s
hello-4111706356   0/1           0s         0s
hello-4111706356   1/1           5s         5s
```

Vous venez de voir s'exécuter un Job planifié par le CronJob « hello ».
Vous pouvez arrêter la surveillance et consulter de nouveau le CronJob pour vérifier qu'il a bien planifié le Job :

```shell
kubectl get cronjob hello
```

La sortie ressemble à ceci :

```
NAME    SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
hello   */1 * * * *   False     0        50s             75s
```

Vous devriez constater que le CronJob `hello` a bien planifié un Job au moment indiqué dans la colonne
`LAST SCHEDULE`. Il n'y a actuellement aucun Job actif, ce qui signifie que le Job s'est terminé ou a échoué.

Retrouvez maintenant les Pods créés par le dernier Job planifié, puis affichez la sortie standard de l'un d'eux.

{{< note >}}
Le nom du Job est différent de celui du Pod.
{{< /note >}}

```shell
# Remplacez "hello-4111706356" par le nom du Job sur votre système
pods=$(kubectl get pods --selector=job-name=hello-4111706356 --output=jsonpath={.items[*].metadata.name})
```
Affichez les journaux du Pod :

```shell
kubectl logs $pods
```
La sortie ressemble à ceci :

```
Fri Feb 22 11:02:09 UTC 2019
Hello from the Kubernetes cluster
```

## Suppression d'un CronJob {#deleting-a-cron-job}

Lorsque vous n'avez plus besoin d'un CronJob, supprimez-le avec `kubectl delete cronjob <cronjob name>` :

```shell
kubectl delete cronjob hello
```

En supprimant le CronJob, vous supprimez aussi tous les Jobs et Pods qu'il a créés, et il n'en crée plus de nouveaux.
Pour en savoir plus sur la suppression des Jobs, consultez la page sur la [collecte des déchets](/docs/concepts/architecture/garbage-collection/).
