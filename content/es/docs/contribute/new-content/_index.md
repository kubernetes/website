---
title: Contribuir con contenido nuevo
content_type: concept
main_menu: true
weight: 25
simple_list: true # for whatsnext section
---



<!-- overview -->

Esta sección contiene información que deberías saber antes de contribuir con contenido
nuevo.

También hay páginas dedicadas a enviar [casos de estudio](/docs/contribute/new-content/case-studies)
y [artículos de blog](/docs/contribute/blog/).

<!-- body -->

## Flujo de trabajo para contenido nuevo

<!-- See https://github.com/kubernetes/website/issues/28808 for live-editor URL to this figure -->
<!-- You can also cut/paste the mermaid code into the live editor at https://mermaid-js.github.io/mermaid-live-editor to play around with it -->
{{< mermaid >}}
flowchart LR
    subgraph second[Antes de empezar]
    direction TB
    S[ ] -.-
    A[Firma el CLA de la CNCF] --> B[Elige una rama de Git]
    B --> C[Un idioma por PR]
    C --> F[Revisa las herramientas<br>para contribuidores]
    end
    subgraph first[Conceptos básicos para contribuir]
    direction TB
       T[ ] -.-
       D[Escribe la documentación en Markdown<br>y compila el sitio con Hugo] --- E[Código fuente en GitHub]
       E --- G[El directorio '/content/../docs' contiene la documentación<br>para múltiples idiomas]
       G --- H[Revisa los tipos de contenido de página<br>y los shortcodes de Hugo]
    end


    first ----> second


classDef grey fill:#dddddd,stroke:#ffffff,stroke-width:px,color:#000000, font-size:15px;
classDef white fill:#ffffff,stroke:#000,stroke-width:px,color:#000,font-weight:bold
classDef spacewhite fill:#ffffff,stroke:#fff,stroke-width:0px,color:#000
class A,B,C,D,E,F,G,H grey
class S,T spacewhite
class first,second white
{{</ mermaid >}}

***Figura - Preparación para contribuir con contenido nuevo***

La figura de arriba muestra la información que deberías saber
antes de enviar contenido nuevo. A continuación, se detalla la información.



<!-- body -->

## Conceptos básicos para contribuir

- Escribe la documentación de Kubernetes en Markdown y compila el sitio de Kubernetes
  utilizando [Hugo](https://gohugo.io/).
- La documentación de Kubernetes utiliza [CommonMark](https://commonmark.org/) como variante de Markdown.
- El código fuente está en [GitHub](https://github.com/kubernetes/website). Puedes encontrar
  la documentación de Kubernetes en `/content/en/docs/`. Parte de la documentación de referencia
  se genera con herramientas del repositorio
  [kubernetes-sigs/reference-docs](https://github.com/kubernetes-sigs/reference-docs).
  Consulta la
  [sección de documentación de referencia](/es/docs/contribute/generate-ref-docs/)
  para ver las guías de generación disponibles.
- Los [tipos de contenido de página](/docs/contribute/style/page-content-types/) describen
  la presentación del contenido de la documentación en Hugo.
- Puedes utilizar [shortcodes de Docsy](https://www.docsy.dev/docs/adding-content/shortcodes/) o [shortcodes personalizados de Hugo](/docs/contribute/style/hugo-shortcodes/) para contribuir a la documentación de Kubernetes.
- Además de los shortcodes estándar de Hugo, utilizamos varios
  [shortcodes personalizados de Hugo](/docs/contribute/style/hugo-shortcodes/) en nuestra
  documentación para controlar la presentación del contenido.
- El código fuente de la documentación está disponible en varios idiomas en `/content/`. Cada
  idioma tiene su propia carpeta con un código de dos letras determinado por el
  [estándar ISO 639-1](https://www.loc.gov/standards/iso639-2/php/code_list.php).
  Por ejemplo, el código fuente de la documentación en inglés se almacena en `/content/en/docs/`.
- Para más información sobre cómo contribuir a la documentación en varios idiomas
  o comenzar una nueva traducción,
  consulta [localización](/docs/contribute/localization).

## Antes de empezar {#before-you-begin}

### Firma el CLA de la CNCF {#sign-the-cla}

Todos los contribuidores de Kubernetes **deben** leer
la [guía del contribuidor](https://github.com/kubernetes/community/blob/main/contributors/guide/README.md)
y [firmar el `Contributor License Agreement` (CLA)](https://github.com/kubernetes/community/blob/main/CLA.md)
.

Las pull requests de contribuidores que no hayan firmado el CLA fallan las pruebas
automatizadas. El nombre y el correo electrónico que proporciones deben coincidir con los que se
encuentran en tu `git config`, y tu nombre y correo electrónico de Git deben coincidir con los
utilizados para el CLA de la CNCF.

### Elegir qué rama de Git utilizar

Cuando abres una pull request, necesitas saber de antemano en qué rama basar
tu trabajo.

Escenario | Rama
:---------|:------------
Contenido existente o nuevo en inglés para la versión actual | `main`
Contenido para una versión con cambios de funcionalidad | La rama que corresponde a la versión mayor y menor en la que se introduce el cambio de funcionalidad, usando el patrón `dev-<version>`. Por ejemplo, si una funcionalidad cambia en la versión `v{{< skew nextMinorVersion >}}`, añade los cambios de documentación a la rama ``dev-{{< skew nextMinorVersion >}}``.
Contenido en otros idiomas (localizaciones) | Utiliza la convención de la localización. Consulta la [estrategia de ramas de localización](/docs/contribute/localization/#branch-strategy) para más información.

Si todavía no estás seguro de qué rama elegir, pregunta en `#sig-docs` en Slack.

{{< note >}} Si ya enviaste tu pull request y sabes que
la rama base era incorrecta, tú (y solo tú, quien la envió) puedes cambiarla. {{<
/note >}}

### Idiomas por PR

Limita las pull requests a un idioma por PR. Si necesitas hacer un cambio idéntico
al mismo ejemplo de código en múltiples idiomas, abre una PR separada para
cada idioma.

## Herramientas para contribuidores

El directorio [doc contributors tools](https://github.com/kubernetes/website/tree/main/content/en/docs/doc-contributor-tools)
en el repositorio `kubernetes/website` contiene herramientas para facilitar tu
proceso de contribución.

## {{% heading "whatsnext" %}}

<!-- relies on simple_list: true in front matter for remaining links -->
* Lee sobre cómo enviar [artículos de blog](/docs/contribute/blog/article-submission/).