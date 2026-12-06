---
content_type: concept
title: Contribuir a la documentación de Kubernetes
weight: 09
card:
  name: contribute
  weight: 11
  title: Contribuir a la documentación
---


Este sitio web lo mantiene [SIG Docs de Kubernetes](/docs/contribute/participate/).
¡El proyecto Kubernetes agradece la ayuda de todos los contribuidores, tanto nuevos como experimentados!

Los contribuidores de la documentación de Kubernetes:

- Mejoran el contenido existente
- Crean contenido nuevo
- Traducen la documentación
- Gestionan y publican la parte de documentación del ciclo de versiones de Kubernetes

El equipo del blog, que forma parte de SIG Docs, ayuda a gestionar los blogs oficiales. Lee
[contribuir a los blogs de Kubernetes](/docs/contribute/blog/) para obtener más información.

---

{{< note >}}
Para obtener más información sobre cómo contribuir a Kubernetes en general, consulta el sitio de
[documentación para contribuidores](https://www.kubernetes.dev/docs/).
{{< /note >}}


<!-- body -->

## Primeros pasos {#getting-started}

Cualquier persona puede abrir un issue sobre la documentación o contribuir con un cambio mediante una
pull request (PR) en el
[repositorio de GitHub `kubernetes/website`](https://github.com/kubernetes/website).
Necesitas sentirte cómodo usando
[git](https://git-scm.com/) y
[GitHub](https://skills.github.com/)
para trabajar de forma eficaz en la comunidad de Kubernetes.

Para participar en la documentación:

1. Firma el [Acuerdo de Licencia de Contribuidor](https://github.com/kubernetes/community/blob/main/CLA.md) (CLA) de la CNCF.
2. Familiarízate con el [repositorio de la documentación](https://github.com/kubernetes/website)
   y con el [generador de sitios estáticos](https://gohugo.io) del sitio web.
3. Asegúrate de entender los procesos básicos para
   [abrir una pull request](/docs/contribute/new-content/open-a-pr/) y
   [revisar cambios](/docs/contribute/review/reviewing-prs/).

<!-- See https://github.com/kubernetes/website/issues/28808 for live-editor URL to this figure -->
<!-- You can also cut/paste the mermaid code into the live editor at https://mermaid-js.github.io/mermaid-live-editor to play around with it -->

{{< mermaid >}}
flowchart TB
subgraph third[Abrir una PR]
direction TB
U[ ] -.-
Q[Mejorar contenido] --- N[Crear contenido]
N --- O[Traducir la documentación]
O --- P[Gestionar y publicar la parte<br>de documentación del ciclo<br>de versiones de K8s]

end

subgraph second[Revisar]
direction TB
   T[ ] -.-
   D[Explorar el<br>repositorio<br>kubernetes/website] --- E[Conocer el<br>generador de sitios<br>estáticos Hugo]
   E --- F[Entender los comandos<br>básicos de GitHub]
   F --- G[Revisar las PR abiertas<br>y los procesos de<br>revisión de cambios]
end

subgraph first[Registrarse]
    direction TB
    S[ ] -.-
    B[Firmar el<br>Acuerdo de Licencia<br>de Contribuidor de la CNCF] --- C[Unirse al canal<br>de Slack sig-docs]
    C --- V[Unirse a la lista de correo<br>kubernetes-sig-docs]
    V --- M[Asistir a las llamadas<br>semanales de sig-docs<br>o a las reuniones en Slack]
end

A([fa:fa-user Nuevo<br>contribuidor]) --> first
A --> second
A --> third
A --> H[¡Haz preguntas!]


classDef grey fill:#dddddd,stroke:#ffffff,stroke-width:px,color:#000000, font-size:15px;
classDef white fill:#ffffff,stroke:#000,stroke-width:px,color:#000,font-weight:bold
classDef spacewhite fill:#ffffff,stroke:#fff,stroke-width:0px,color:#000
class A,B,C,D,E,F,G,H,M,Q,N,O,P,V grey
class S,T,U spacewhite
class first,second,third white
{{</ mermaid >}}
Figura 1. Primeros pasos para un nuevo contribuidor.

La figura 1 describe una hoja de ruta para los nuevos contribuidores. Puedes seguir algunos o todos
los pasos de `Registrarse` y `Revisar`. Después, estarás preparado para abrir PR que cumplan
tus objetivos de contribución, como algunos de los que aparecen en `Abrir una PR`. ¡Recuerda que las preguntas
siempre son bienvenidas!

Algunas tareas requieren más confianza y más acceso dentro de la organización de Kubernetes.
Consulta [Participar en SIG Docs](/docs/contribute/participate/) para obtener más detalles sobre
los roles y permisos.

## Tu primera contribución {#your-first-contribution}

Puedes prepararte para tu primera contribución revisando antes varios pasos.
La figura 2 describe los pasos, y a continuación se ofrecen los detalles.

<!-- See https://github.com/kubernetes/website/issues/28808 for live-editor URL to this figure -->
<!-- You can also cut/paste the mermaid code into the live editor at https://mermaid-js.github.io/mermaid-live-editor to play around with it -->

{{< mermaid >}}
flowchart LR
    subgraph second[Primera contribución]
    direction TB
    S[ ] -.-
    G[Revisar las PR de otros<br>miembros de K8s] -->
    A[Consultar la lista de issues<br>de kubernetes/website<br>para buscar buenas primeras PR] --> B[¡Abre una PR!]
    end
    subgraph first[Preparación sugerida]
    direction TB
       T[ ] -.-
       D[Leer la descripción general<br>de las contribuciones] -->E[Leer las guías de contenido<br>y de estilo de K8s]
       E --> F[Conocer los tipos de<br>contenido de las páginas<br>y los shortcodes de Hugo]
    end
    

    first ----> second
     

classDef grey fill:#dddddd,stroke:#ffffff,stroke-width:px,color:#000000, font-size:15px;
classDef white fill:#ffffff,stroke:#000,stroke-width:px,color:#000,font-weight:bold
classDef spacewhite fill:#ffffff,stroke:#fff,stroke-width:0px,color:#000
class A,B,D,E,F,G grey
class S,T spacewhite
class first,second white
{{</ mermaid >}}
Figura 2. Preparación para tu primera contribución.

- Lee la [descripción general de las contribuciones](/docs/contribute/new-content/) para
  conocer las diferentes formas en que puedes contribuir.
- Consulta la [lista de issues de `kubernetes/website`](https://github.com/kubernetes/website/issues/)
  para encontrar issues que sean buenos puntos de partida.
- [Abre una pull request usando GitHub](/docs/contribute/new-content/open-a-pr/#changes-using-github)
  sobre la documentación existente y aprende más sobre cómo crear issues en GitHub.
- [Revisa pull requests](/docs/contribute/review/reviewing-prs/) de otros
  miembros de la comunidad de Kubernetes para comprobar su precisión y redacción.
- Lee las guías de [contenido](/docs/contribute/style/content-guide/) y de
  [estilo](/docs/contribute/style/style-guide/) de Kubernetes para poder dejar comentarios fundamentados.
- Aprende sobre los [tipos de contenido de las páginas](/docs/contribute/style/page-content-types/)
  y los [shortcodes de Hugo](/docs/contribute/style/hugo-shortcodes/).

## Obtener ayuda al contribuir {#getting-help-when-contributing}

Hacer tu primera contribución puede resultar abrumador. Los
[New Contributor Ambassadors](https://github.com/kubernetes/website#new-contributor-ambassadors)
están ahí para guiarte en tus primeras contribuciones. Puedes contactar con ellos en el
[Slack de Kubernetes](https://slack.k8s.io/), preferiblemente en el canal `#sig-docs`. También existe la
[llamada de bienvenida para nuevos contribuidores (New Contributors Meet and Greet)](https://www.kubernetes.dev/resources/calendar/),
que se celebra el primer martes de cada mes. En ella puedes hablar con los New Contributor Ambassadors
y resolver tus dudas.

## Participar en SIG Docs {#get-involved-with-sig-docs}

[SIG Docs](/docs/contribute/participate/) es el grupo de contribuidores que
publica y mantiene la documentación y el sitio web de Kubernetes. Participar
en SIG Docs es una excelente forma de que los contribuidores de Kubernetes (ya sea en el
desarrollo de funcionalidades o en otras áreas) tengan un gran impacto en el proyecto Kubernetes.

SIG Docs se comunica por distintos medios:

- [Únete a `#sig-docs` en el Slack de Kubernetes](https://slack.k8s.io/). ¡No olvides
  presentarte!
- [Únete a la lista de correo `kubernetes-sig-docs`](https://groups.google.com/forum/#!forum/kubernetes-sig-docs),
  donde tienen lugar los debates más amplios y se registran las decisiones oficiales.
- Únete a la [reunión por videollamada de SIG Docs](https://github.com/kubernetes/community/tree/main/sig-docs),
  que se celebra cada dos semanas. Las reuniones siempre se anuncian en `#sig-docs` y se añaden al
  [calendario de reuniones de la comunidad de Kubernetes](https://calendar.google.com/calendar/embed?src=cgnt364vd8s86hr2phapfjc6uk%40group.calendar.google.com&ctz=America/Los_Angeles).
  Necesitarás descargar el [cliente de Zoom](https://zoom.us/download) o llamar por teléfono.
- Únete a la reunión asíncrona de SIG Docs en Slack (_standup_) las semanas en las que no se celebra
  la reunión por videollamada de Zoom. Las reuniones siempre se anuncian en `#sig-docs`.
  Puedes contribuir en cualquiera de los hilos hasta 24 horas después del anuncio de la reunión.

## Otras formas de contribuir {#other-ways-to-contribute}

- Visita el [sitio de la comunidad de Kubernetes](/community/). Participa en Twitter o Stack Overflow,
  infórmate sobre los meetups y eventos locales de Kubernetes, y mucho más.
- Lee la [guía rápida para contribuidores](https://www.kubernetes.dev/docs/contributor-cheatsheet/)
  para participar en el desarrollo de funcionalidades de Kubernetes.
- Visita el sitio para contribuidores para obtener más información sobre los [contribuidores de Kubernetes](https://www.kubernetes.dev/)
  y otros [recursos para contribuidores](https://www.kubernetes.dev/resources/).
- Aprende a [contribuir a los blogs oficiales](/docs/contribute/blog/)
- Envía un [caso de estudio](/docs/contribute/new-content/case-studies/)

## Próximos pasos {#next-steps}

- Aprende a [trabajar desde un clon local](/docs/contribute/new-content/open-a-pr/#fork-the-repo)
  del repositorio.
- Documenta [funcionalidades de una versión](/docs/contribute/new-content/new-features/).
- Participa en [SIG Docs](/docs/contribute/participate/) y conviértete en
  [miembro o revisor](/docs/contribute/participate/roles-and-responsibilities/).

- Inicia o ayuda con una [localización](/docs/contribute/localization/).
