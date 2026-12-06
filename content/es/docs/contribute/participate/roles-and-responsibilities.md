---
title: Roles y responsabilidades
content_type: concept
weight: 10
---

<!-- overview -->

Cualquier persona puede contribuir a Kubernetes. A medida que crecen tus contribuciones a SIG Docs,
puedes solicitar distintos niveles de membresía en la comunidad.
Estos roles te permiten asumir más responsabilidades dentro de la comunidad.
Cada rol requiere más tiempo y compromiso. Los roles son:

- Cualquier persona: colaboradores habituales de la documentación de Kubernetes
- Miembros: pueden asignar y clasificar issues, y proporcionar revisiones no vinculantes en pull requests
- Revisores: pueden dirigir revisiones de pull requests de documentación y respaldar la calidad de un cambio
- Aprobadores: pueden dirigir revisiones de documentación y fusionar cambios

<!-- body -->

## Cualquier persona

Cualquier persona con una cuenta de GitHub puede contribuir a Kubernetes. ¡SIG Docs da la bienvenida a todos los colaboradores nuevos!

Cualquier persona puede:

- Abrir un issue en cualquier repositorio de [Kubernetes](https://github.com/kubernetes/), incluido
  [`kubernetes/website`](https://github.com/kubernetes/website)
- Proporcionar comentarios no vinculantes sobre una pull request
- Contribuir a una localización
- Sugerir mejoras en [Slack](https://slack.k8s.io/) o en la
  [lista de correo de SIG Docs](https://groups.google.com/forum/#!forum/kubernetes-sig-docs).

Después de [firmar el CLA](https://github.com/kubernetes/community/blob/main/CLA.md), cualquier persona también puede:

- Abrir una pull request para mejorar el contenido existente, añadir contenido nuevo o escribir una publicación de blog o un estudio de caso
- Crear diagramas, recursos gráficos y screencasts y vídeos incrustables

Para obtener más información, consulta [contribuir con contenido nuevo](/docs/contribute/new-content/).

## Miembros

Un miembro es alguien que ha enviado varias pull requests a
`kubernetes/website`. Los miembros forman parte de la
[organización de Kubernetes en GitHub](https://github.com/kubernetes).

Los miembros pueden:

- Hacer todo lo indicado en [Cualquier persona](#cualquier-persona)
- Usar el comentario `/lgtm` para añadir la etiqueta LGTM (se ve bien) a una pull request

  {{< note >}}
  Usar `/lgtm` activa la automatización. Si quieres proporcionar una aprobación no vinculante, ¡también funciona comentar "LGTM"!
  {{< /note >}}

- Usar el comentario `/hold` para impedir la fusión de una pull request
- Usar el comentario `/assign` para asignar un revisor a una pull request
- Proporcionar revisiones no vinculantes en pull requests
- Usar la automatización para clasificar y categorizar issues
- Documentar funcionalidades nuevas

### Convertirse en miembro

Después de enviar al menos 5 pull requests sustanciales y cumplir los demás
[requisitos](https://github.com/kubernetes/community/blob/main/community-membership.md#member):

1. Encuentra dos [revisores](#revisores) o [aprobadores](#aprobadores) que
   [patrocinen](/docs/contribute/advanced#sponsor-a-new-contributor) tu
   membresía.

   Solicita patrocinio en el [canal #sig-docs de Slack](https://kubernetes.slack.com) o en la
   [lista de correo de SIG Docs](https://groups.google.com/forum/#!forum/kubernetes-sig-docs).

   {{< note >}}
   No envíes un correo electrónico directo ni un mensaje directo de Slack a un miembro individual de SIG Docs. Debes solicitar el patrocinio antes de enviar tu solicitud.
   {{< /note >}}

1. Abre un issue de GitHub en el repositorio
   [`kubernetes/org`](https://github.com/kubernetes/org/). Usa la plantilla de issue
   **Organization Membership Request**.

1. Informa a tus patrocinadores sobre el issue de GitHub. Puedes:
   - Mencionar su nombre de usuario de GitHub en un issue (`@<GitHub-username>`)
   - Enviarles el enlace del issue por Slack o correo electrónico.

     Los patrocinadores aprobarán tu solicitud con un voto `+1`. Cuando tus patrocinadores
     aprueben la solicitud, un administrador de GitHub de Kubernetes te añadirá como miembro.
     ¡Enhorabuena!

     Si no se acepta tu solicitud de membresía, recibirás comentarios.
     Después de responder a esos comentarios, vuelve a solicitarla.

1. Acepta la invitación a la organización de Kubernetes en tu cuenta de correo electrónico.

   {{< note >}}
   GitHub envía la invitación a la dirección de correo electrónico predeterminada de tu cuenta.
   {{< /note >}}

## Revisores

Los revisores son responsables de revisar las pull requests abiertas. A diferencia de los
comentarios de los miembros, el autor de la PR debe responder a los comentarios de los revisores.
Los revisores forman parte del equipo de GitHub
[@kubernetes/sig-docs-{language}-reviews](https://github.com/orgs/kubernetes/teams?query=sig-docs).

Los revisores pueden:

- Hacer todo lo indicado en [Cualquier persona](#cualquier-persona) y [Miembros](#miembros)
- Revisar pull requests y proporcionar comentarios vinculantes

  {{< note >}}
  Para proporcionar comentarios no vinculantes, antepón a tus comentarios una frase como "Opcionalmente: ".
  {{< /note >}}

- Editar cadenas visibles para el usuario en el código
- Mejorar los comentarios del código

Puedes ser revisor de SIG Docs o revisor de documentación en un área temática específica.

### Asignar revisores a pull requests

La automatización asigna revisores a todas las pull requests. Puedes solicitar una
revisión de una persona específica comentando: `/assign
[@_github_handle]`.

Si el revisor asignado no ha comentado en la PR, otro revisor puede intervenir.
También puedes asignar revisores técnicos según sea necesario.

### Usar `/lgtm`

LGTM significa "Looks good to me" (me parece bien) e indica que una pull request es
técnicamente correcta y está lista para fusionarse. Todas las PRs necesitan un comentario
`/lgtm` de un revisor y un comentario `/approve` de un aprobador para fusionarse.

Un comentario `/lgtm` de un revisor es vinculante y activa la automatización que añade la etiqueta `lgtm`.

### Convertirse en revisor

Cuando cumplas los
[requisitos](https://github.com/kubernetes/community/blob/main/community-membership.md#reviewer),
puedes convertirte en revisor de SIG Docs. Los revisores de otros SIG deben solicitar
por separado el estado de revisor en SIG Docs.

Para solicitarlo:

1. Abre una pull request que añada tu nombre de usuario de GitHub a una sección del archivo
   [OWNERS_ALIASES](https://github.com/kubernetes/website/blob/main/OWNERS_ALIASES) en el repositorio
   `kubernetes/website`.

   {{< note >}}
   Si no sabes dónde añadirte, añádete a `sig-docs-en-reviews`.
   {{< /note >}}

1. Asigna la PR a uno o más aprobadores de SIG Docs (nombres de usuario incluidos en `sig-docs-{language}-owners`).

Si se aprueba, un responsable de SIG Docs te añadirá al equipo de GitHub correspondiente. Una vez añadido,
[K8s-ci-robot](https://github.com/kubernetes/test-infra/tree/master/prow#bots-home)
te asignará y sugerirá como revisor en las nuevas pull requests.

## Aprobadores

Los aprobadores revisan y aprueban pull requests para su fusión. Los aprobadores son miembros de los equipos de GitHub
[@kubernetes/sig-docs-{language}-owners](https://github.com/orgs/kubernetes/teams/?query=sig-docs).

Los aprobadores pueden hacer lo siguiente:

- Todo lo indicado en [Cualquier persona](#cualquier-persona), [Miembros](#miembros) y [Revisores](#revisores)
- Publicar contenido de colaboradores aprobando y fusionando pull requests mediante el comentario `/approve`
- Proponer mejoras para la guía de estilo
- Proponer mejoras para las pruebas de documentación
- Proponer mejoras para el sitio web de Kubernetes u otras herramientas

Si la PR ya tiene un `/lgtm`, o si el aprobador también comenta con `/lgtm`, la PR se fusiona automáticamente.
Un aprobador de SIG Docs solo debe dejar un `/lgtm` en un cambio que no necesite revisión técnica adicional.

### Aprobar pull requests

Los aprobadores y responsables de SIG Docs son las únicas personas que pueden fusionar pull requests
en el repositorio del sitio web. Esto conlleva ciertas responsabilidades.

- Los aprobadores pueden usar el comando `/approve`, que fusiona las PRs en el repositorio.

  {{< warning >}}
  Una fusión descuidada puede romper el sitio, así que asegúrate de que cuando fusiones algo sea porque realmente lo deseas.
  {{< /warning >}}

- Asegúrate de que los cambios propuestos cumplan la
  [guía de contenido de la documentación](/docs/contribute/style/content-guide/).

  Si alguna vez tienes una pregunta o no estás seguro de algo, solicita una revisión adicional.

- Verifica que las pruebas de Netlify pasen antes de usar `/approve` en una PR.

    <img src="/images/docs/contribute/netlify-pass.png" width="75%" alt="Las pruebas de Netlify deben pasar antes de aprobar" />

- Visita la vista previa de Netlify de la PR para asegurarte de que todo se ve bien antes de aprobarla.

- Participa en el
  [calendario de rotación de coordinadores de PR](https://github.com/kubernetes/website/wiki/PR-Wranglers)
  para las rotaciones semanales. SIG Docs espera que todos los aprobadores participen en esta
  rotación. Consulta [coordinadores de PR](/docs/contribute/participate/pr-wranglers/)
  para obtener más información.

### Convertirse en aprobador

Cuando cumplas los
[requisitos](https://github.com/kubernetes/community/blob/main/community-membership.md#approver),
puedes convertirte en aprobador de SIG Docs. Los aprobadores de otros SIG deben solicitar
por separado el estado de aprobador en SIG Docs.

Para solicitarlo:

1. Abre una pull request para añadirte a una sección del archivo
   [OWNERS_ALIASES](https://github.com/kubernetes/website/blob/main/OWNERS_ALIASES)
   en el repositorio `kubernetes/website`.

   {{< note >}}
   Si no sabes dónde añadirte, añádete a `sig-docs-en-owners`.
   {{< /note >}}

2. Asigna la PR a uno o más aprobadores actuales de SIG Docs.

Si se aprueba, un responsable de SIG Docs te añadirá al equipo de GitHub correspondiente. Una vez añadido,
[@k8s-ci-robot](https://github.com/kubernetes/test-infra/tree/master/prow#bots-home)
te asignará y sugerirá como revisor en las nuevas pull requests.

## {{% heading "whatsnext" %}}

- Lee sobre [la coordinación de PRs](/docs/contribute/participate/pr-wranglers/), un rol que todos los aprobadores desempeñan por turnos.
