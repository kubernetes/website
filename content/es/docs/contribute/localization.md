---
title: Localizar la documentación de Kubernetes
content_type: concept
approvers:
- remyleone
- rlenferink
weight: 50
card:
  name: contribute
  weight: 50
  title: Localizar la documentación
---

<!-- overview -->

Esta página te muestra cómo
[localizar](https://blog.mozilla.org/l10n/2011/12/14/i18n-vs-l10n-whats-the-diff/)
la documentación a otro idioma.

<!-- body -->

## Contribuir a una localización existente {#contribute-to-an-existing-localization}

Puedes ayudar a añadir o mejorar el contenido de una localización existente. En el
[Slack de Kubernetes](https://slack.k8s.io/) encontrarás un canal para cada
localización. También hay un
[canal de Slack general de localizaciones de SIG Docs](https://kubernetes.slack.com/messages/sig-docs-localizations)
donde puedes saludar.

{{< note >}}
Para obtener más detalles sobre cómo contribuir a una localización específica,
busca una versión localizada de esta página. Para la localización al español, consulta
[Contribuir a la documentación de Kubernetes en español](/es/docs/contribute/localization_es/).
{{< /note >}}

### Encuentra el código de dos letras de tu idioma {#find-your-two-letter-language-code}

Primero, consulta el
[estándar ISO 639-1](https://www.loc.gov/standards/iso639-2/php/code_list.php)
para encontrar el código de dos letras del idioma de tu localización. Por ejemplo, el código de dos letras
del coreano es `ko`.

Algunos idiomas usan, junto con su código de idioma, una versión en minúsculas del código de país
definido por la norma ISO-3166. Por ejemplo, el código del idioma portugués de Brasil
es `pt-br`.

### Haz un fork y clona el repositorio {#fork-and-clone-the-repo}

Primero, [crea tu propio fork](/docs/contribute/new-content/open-a-pr/#fork-the-repo) del
repositorio [kubernetes/website](https://github.com/kubernetes/website).

Después, clona tu fork y entra en él con `cd`:

```shell
git clone https://github.com/<username>/website
cd website
```

El directorio de contenido del sitio web incluye subdirectorios para cada idioma. La
localización en la que quieres ayudar está dentro de `content/<two-letter-code>`.

### Sugiere cambios {#suggest-changes}

Crea o actualiza la página localizada que elijas a partir del original en inglés. Consulta
[localizar el contenido](#localize-content) para más detalles.

Si detectas una imprecisión técnica u otro problema en la documentación original
(en inglés), primero debes corregir la documentación original y
después repetir la corrección equivalente actualizando la localización en la que estás trabajando.

Limita los cambios de una pull request a una sola localización. Revisar pull
requests que cambian contenido en varias localizaciones resulta problemático.

Sigue [Sugerir mejoras de contenido](/docs/contribute/suggesting-improvements/)
para proponer cambios en esa localización. El proceso es similar al de proponer
cambios en el contenido original (en inglés).

## Iniciar una nueva localización {#start-a-new-localization}

Si quieres que la documentación de Kubernetes se localice a un nuevo idioma, esto es
lo que tienes que hacer.

Como los contribuidores no pueden aprobar sus propias pull requests, necesitas _al menos
dos contribuidores_ para empezar una localización.

Todos los equipos de localización deben ser autosuficientes. El sitio web de Kubernetes aloja
con gusto el trabajo de cada equipo, pero corresponde al propio equipo traducirlo y mantener actualizado
el contenido localizado existente.

Necesitarás conocer el código de dos letras de tu idioma. Consulta el
[estándar ISO 639-1](https://www.loc.gov/standards/iso639-2/php/code_list.php)
para encontrar el código de dos letras del idioma de tu localización. Por ejemplo, el
código de dos letras del coreano es `ko`.

Si el idioma para el que vas a iniciar una localización se habla en varios lugares
con diferencias significativas entre sus variantes, puede tener sentido
combinar el código de país ISO-3166 en minúsculas con el código de dos letras del idioma.
Por ejemplo, el portugués de Brasil se localiza como `pt-br`.

Cuando inicias una nueva localización, debes localizar todo el
[contenido mínimo requerido](#minimum-required-content) antes de que
el proyecto Kubernetes pueda publicar tus cambios en el sitio web
en producción.

SIG Docs puede ayudarte a trabajar en una rama separada para que
puedas avanzar de forma incremental hacia ese objetivo.

### Encuentra a la comunidad {#find-community}

¡Haz saber a SIG Docs de Kubernetes que te interesa crear una localización! Únete
al [canal de Slack de SIG Docs](https://kubernetes.slack.com/messages/sig-docs) y
al [canal de Slack de localizaciones de SIG Docs](https://kubernetes.slack.com/messages/sig-docs-localizations).
Los demás equipos de localización estarán encantados de ayudarte a empezar y de responder a tus
preguntas.

Considera también participar en la
[reunión del subgrupo de localización de SIG Docs](https://github.com/kubernetes/community/tree/main/sig-docs).
La misión del subgrupo de localización de SIG Docs es trabajar con los distintos equipos
de localización de SIG Docs para colaborar en la definición y documentación de los procesos de
creación de guías de contribución localizadas. Además, el subgrupo de localización
de SIG Docs busca oportunidades para crear y compartir herramientas comunes entre
los equipos de localización e identificar nuevos requisitos para el equipo de liderazgo
de SIG Docs. Si tienes preguntas sobre esta reunión, consulta en el
[canal de Slack de localizaciones de SIG Docs](https://kubernetes.slack.com/messages/sig-docs-localizations).

También puedes crear un canal de Slack para tu localización en el
repositorio `kubernetes/community`. Para ver un ejemplo de cómo añadir un canal de Slack, consulta
la PR para [añadir un canal para el persa](https://github.com/kubernetes/community/pull/4980).

### Únete a la organización de Kubernetes en GitHub {#join-the-kubernetes-github-organization}

Cuando hayas abierto una PR de localización, los miembros del equipo pueden hacerse miembros de la organización
de Kubernetes en GitHub. Cada persona del equipo debe crear su propia
[solicitud de membresía en la organización](https://github.com/kubernetes/org/issues/new/choose)
en el repositorio `kubernetes/org`.

### Añade tu equipo de localización en GitHub {#add-your-localization-team-in-github}

A continuación, añade tu equipo de localización de Kubernetes a
[`sig-docs/teams.yaml`](https://github.com/kubernetes/org/blob/main/config/kubernetes/sig-docs/teams.yaml).
Para ver un ejemplo de cómo añadir un equipo de localización, consulta la PR para añadir el
[equipo de localización al español](https://github.com/kubernetes/org/pull/685).

Los miembros de `@kubernetes/sig-docs-**-owners` pueden aprobar PR que cambian contenido
dentro (y solo dentro) del directorio de tu localización: `/content/**/`. Para cada
localización, el equipo `@kubernetes/sig-docs-**-reviews` automatiza la asignación de revisiones
para las nuevas PR. Los miembros de `@kubernetes/website-maintainers` pueden crear
nuevas ramas de localización para coordinar los esfuerzos de traducción. Los miembros de
`@kubernetes/website-milestone-maintainers` pueden usar el
[comando de Prow](https://prow.k8s.io/command-help) `/milestone` para asignar un hito a issues o PR.

### Configura el flujo de trabajo {#configure-the-workflow}

A continuación, añade una etiqueta de GitHub para tu localización en el repositorio
`kubernetes/test-infra`. Una etiqueta te permite filtrar los issues y las pull requests de tu
idioma específico.

Para ver un ejemplo de cómo añadir una etiqueta, consulta la PR para añadir la
[etiqueta del idioma italiano](https://github.com/kubernetes/test-infra/pull/11316).

### Modifica la configuración del sitio {#modify-the-site-configuration}

El sitio web de Kubernetes usa Hugo como framework web. La configuración de Hugo
del sitio web se encuentra en el archivo
[`hugo.toml`](https://github.com/kubernetes/website/tree/main/hugo.toml).
Tendrás que modificar `hugo.toml` para admitir una nueva localización.

Añade un bloque de configuración para el nuevo idioma en `hugo.toml`, dentro del
bloque `[languages]` existente. El bloque del alemán, por ejemplo, tiene este aspecto:

```toml
[languages.de]
title = "Kubernetes"
languageName = "Deutsch (German)"
weight = 5
contentDir = "content/de"
languagedirection = "ltr"

[languages.de.params]
time_format_blog = "02.01.2006"
language_alternatives = ["en"]
description = "Produktionsreife Container-Orchestrierung"
languageNameLatinScript = "Deutsch"
```

La barra de selección de idioma muestra el valor de `languageName`. Asigna a `languageName`
"el nombre del idioma en su escritura nativa y el idioma (nombre del idioma en inglés en escritura latina)".
Por ejemplo, `languageName = "한국어 (Korean)"` o `languageName =
"Deutsch (German)"`.

`languageNameLatinScript` puede usarse para acceder al nombre del idioma en escritura
latina y usarlo en el tema. Asigna a `languageNameLatinScript` "el nombre del idioma en escritura latina".
Por ejemplo, `languageNameLatinScript ="Korean"` o
`languageNameLatinScript = "Deutsch"`.

El parámetro `weight` determina el orden de los idiomas en la barra de selección de idioma.
Un peso menor tiene prioridad, por lo que el idioma aparece antes.
Al asignar el parámetro `weight`, es importante revisar el bloque de idiomas
existente y ajustar sus pesos para asegurarse de que estén ordenados con respecto a todos los idiomas,
incluido cualquier idioma recién añadido.

Para obtener más información sobre la compatibilidad multilingüe de Hugo, consulta
"[Multilingual Mode](https://gohugo.io/content-management/multilingual/)".

### Añade un nuevo directorio de localización {#add-a-new-localization-directory}

Añade un subdirectorio específico del idioma a la carpeta
[`content`](https://github.com/kubernetes/website/tree/main/content) del
repositorio. Por ejemplo, el código de dos letras del alemán es `de`:

```shell
mkdir content/de
```

También necesitas crear un directorio dentro de `i18n` para las
[cadenas localizadas](#site-strings-in-i18n); consulta las localizaciones existentes
para ver un ejemplo.

Por ejemplo, para el alemán, las cadenas se encuentran en `i18n/de/de.toml`.

### Localiza el código de conducta de la comunidad {#localize-the-community-code-of-conduct}

Abre una PR en el repositorio
[`cncf/foundation`](https://github.com/cncf/foundation/tree/main/code-of-conduct-languages)
para añadir el código de conducta en tu idioma.

### Configura los archivos OWNERS {#set-up-the-owners-files}

Para establecer los roles de cada usuario que contribuye a la localización, crea un
archivo `OWNERS` dentro del subdirectorio específico del idioma con:

- **reviewers**: Una lista de equipos de Kubernetes con rol de revisor; en este caso,
- el equipo `sig-docs-**-reviews` creado en [Añade tu equipo de localización en GitHub](#add-your-localization-team-in-github).
- **approvers**: Una lista de equipos de Kubernetes con rol de aprobador; en este caso,
- el equipo `sig-docs-**-owners` creado en [Añade tu equipo de localización en GitHub](#add-your-localization-team-in-github).
- **labels**: Una lista de etiquetas de GitHub que se aplican automáticamente a una PR; en este
  caso, la etiqueta de idioma creada en [Configura el flujo de trabajo](#configure-the-workflow).

Puedes encontrar más información sobre el archivo `OWNERS` en
[go.k8s.io/owners](https://go.k8s.io/owners).

El [archivo OWNERS del español](https://git.k8s.io/website/content/es/OWNERS), con
código de idioma `es`, tiene este aspecto:

```yaml
# See the OWNERS docs at https://go.k8s.io/owners

# This is the localization project for Spanish.
# Teams and members are visible at https://github.com/orgs/kubernetes/teams.

reviewers:
- sig-docs-es-reviews

approvers:
- sig-docs-es-owners

labels:
- area/localization
- language/es
```

Después de añadir el archivo `OWNERS` específico del idioma, actualiza el archivo [`OWNERS_ALIASES`
raíz](https://git.k8s.io/website/OWNERS_ALIASES) con los nuevos
equipos de Kubernetes para la localización, `sig-docs-**-owners` y
`sig-docs-**-reviews`.

Para cada equipo, añade la lista de usuarios de GitHub solicitada en
[Añade tu equipo de localización en GitHub](#add-your-localization-team-in-github),
en orden alfabético.

```diff
--- a/OWNERS_ALIASES
+++ b/OWNERS_ALIASES
@@ -48,6 +48,14 @@ aliases:
     - stewart-yu
     - xiangpengzhao
     - zhangxiaoyu-zidif
+  sig-docs-es-owners: # Admins for Spanish content
+    - alexbrand
+    - raelga
+  sig-docs-es-reviews: # PR reviews for Spanish content
+    - alexbrand
+    - electrocucaracha
+    - glo-pena
+    - raelga
   sig-docs-fr-owners: # Admins for French content
     - perriea
     - remyleone
```

### Abre una pull request {#open-a-pull-request}

A continuación, [abre una pull request](/docs/contribute/new-content/open-a-pr/#open-a-pr)
(PR) para añadir una localización al repositorio `kubernetes/website`. La PR debe
incluir todo el [contenido mínimo requerido](#minimum-required-content) antes de que
pueda aprobarse.

Para ver un ejemplo de cómo añadir una nueva localización, consulta la PR para habilitar la
[documentación en francés](https://github.com/kubernetes/website/pull/12548).

### Añade un archivo README localizado {#add-a-localized-readme-file}

Para orientar a otros contribuidores de la localización, añade un nuevo
[`README-**.md`](https://help.github.com/articles/about-readmes/) en el nivel
superior de [kubernetes/website](https://github.com/kubernetes/website/), donde
`**` es el código de dos letras del idioma. Por ejemplo, un archivo README en alemán sería
`README-de.md`.

Orienta a los contribuidores de la localización en el archivo `README-**.md` localizado.
Incluye la misma información que contiene `README.md`, además de:

- Una persona de contacto para el proyecto de localización
- Cualquier información específica de la localización

Después de crear el README localizado, añade un enlace al archivo desde el `README.md`
principal en inglés e incluye la información de contacto en inglés. Puedes proporcionar
un ID de GitHub, una dirección de correo electrónico, un [canal de Slack](https://slack.com/) u otro
método de contacto. También debes proporcionar un enlace al código de conducta de la
comunidad localizado.

### Lanza tu nueva localización {#launch-your-new-localization}

Cuando una localización cumple los requisitos de flujo de trabajo y de contenido mínimo, SIG
Docs hace lo siguiente:

- Habilita la selección del idioma en el sitio web.
- Da a conocer la disponibilidad de la localización a través de los canales de la
  [Cloud Native Computing Foundation](https://www.cncf.io/about/) (CNCF),
  incluido el [blog de Kubernetes](/blog/).

## Localizar el contenido {#localize-content}

Localizar *toda* la documentación de Kubernetes es una tarea enorme. No pasa nada por
empezar con poco e ir ampliando con el tiempo.

### Contenido mínimo requerido {#minimum-required-content}

Como mínimo, todas las localizaciones deben incluir:

Descripción | URL
-----|-----
Inicio | [Todas las URL de encabezados y subencabezados](/docs/home/)
Instalación | [Todas las URL de encabezados y subencabezados](/docs/setup/)
Tutoriales | [Kubernetes Basics](/docs/tutorials/kubernetes-basics/), [Hello Minikube](/docs/tutorials/hello-minikube/)
Cadenas del sitio | [Todas las cadenas del sitio](#site-strings-in-i18n) en un nuevo archivo TOML localizado
Versiones | [Todas las URL de encabezados y subencabezados](/releases)

Los documentos traducidos deben estar en su propio subdirectorio `content/**/`, pero, por lo demás, deben seguir
la misma ruta de URL que el original en inglés. Por ejemplo, para preparar la traducción al alemán del
tutorial [Kubernetes Basics](/docs/tutorials/kubernetes-basics/),
crea un subdirectorio dentro del directorio `content/de/` y copia el archivo o directorio original en inglés:

```shell
mkdir -p content/de/docs/tutorials
cp -ra content/en/docs/tutorials/kubernetes-basics/ content/de/docs/tutorials/
```

Las herramientas de traducción pueden acelerar el proceso de traducción. Por ejemplo, algunos
editores ofrecen plugins para traducir texto rápidamente.

{{< caution >}}
La traducción automática no es suficiente por sí sola. La localización requiere
una revisión humana exhaustiva para cumplir unos estándares mínimos de calidad.
{{< /caution >}}

Para garantizar la precisión gramatical y de significado, los miembros de tu equipo de localización
deben revisar cuidadosamente todas las traducciones automáticas antes de publicarlas.

### Localizar imágenes SVG {#localize-svg-images}

El proyecto Kubernetes recomienda usar imágenes vectoriales (SVG) siempre que sea posible, ya que
son mucho más fáciles de editar para un equipo de localización. Si encuentras una imagen
rasterizada que necesita localizarse, considera primero volver a dibujar la versión en inglés como
imagen vectorial y, después, localizarla.

Al traducir texto dentro de imágenes SVG (Scalable Vector Graphics), es
fundamental seguir ciertas pautas para garantizar la precisión y mantener la
coherencia entre las distintas versiones de idioma. Las imágenes SVG se usan con frecuencia
en la documentación de Kubernetes para ilustrar conceptos, flujos de trabajo
y diagramas.

1. **Identificar el texto traducible**: Empieza por identificar los elementos de texto
   de la imagen SVG que deben traducirse. Estos elementos suelen
   incluir etiquetas, leyendas, anotaciones o cualquier texto que transmita información.

1. **Editar archivos SVG**: Los archivos SVG están basados en XML, lo que significa que pueden
   editarse con un editor de texto. Sin embargo, es importante tener en cuenta que en la mayoría de
   las imágenes de la documentación de Kubernetes el texto ya está convertido en curvas para evitar problemas
   de compatibilidad de fuentes. En esos casos, se recomienda usar software especializado en la
   edición de SVG, como Inkscape: abre el archivo SVG y localiza
   los elementos de texto que necesitan traducción.

1. **Traducir el texto**: Sustituye el texto original por la versión traducida
   en el idioma deseado. Asegúrate de que el texto traducido transmita con precisión
   el significado previsto y quepa en el espacio disponible de la imagen. Se debe usar la
   familia tipográfica Open Sans al trabajar con idiomas que usan el alfabeto
   latino. Puedes descargar la tipografía Open Sans desde aquí:
   [Open Sans Typeface](https://fonts.google.com/specimen/Open+Sans).

1. **Convertir el texto en curvas**: Como ya se ha mencionado, para evitar problemas de
   compatibilidad de fuentes, se recomienda convertir el texto traducido en
   curvas o trazados. Convertir el texto en curvas garantiza que la imagen final
   muestre correctamente el texto traducido, incluso si el sistema del usuario no
   tiene exactamente la misma fuente usada en el SVG original.

1. **Revisar y probar**: Después de hacer las traducciones necesarias y
   convertir el texto en curvas, guarda y revisa la imagen SVG actualizada para asegurarte de que
   el texto se muestra y se alinea correctamente. Consulta
   [Previsualizar los cambios localmente](/docs/contribute/new-content/open-a-pr/#preview-locally).

### Archivos de origen {#source-files}

Las localizaciones deben basarse en los archivos en inglés de una versión específica
elegida por el equipo de localización. Cada equipo de localización puede decidir qué
versión tomar como referencia; a continuación se denomina _versión objetivo_.

Para encontrar los archivos de origen de tu versión objetivo:

1. Ve al repositorio del sitio web de Kubernetes en
   https://github.com/kubernetes/website.

1. Selecciona una rama para tu versión objetivo en la siguiente tabla:

Versión objetivo | Rama
-----|-----
Versión más reciente | [`main`](https://github.com/kubernetes/website/tree/main)
Versión anterior | [`release-{{< skew prevMinorVersion >}}`](https://github.com/kubernetes/website/tree/release-{{< skew prevMinorVersion >}})
Próxima versión | [`dev-{{< skew nextMinorVersion >}}`](https://github.com/kubernetes/website/tree/dev-{{< skew nextMinorVersion >}})

La rama `main` contiene el contenido de la versión actual, `{{< latest-version >}}`.
El equipo de versiones crea una rama `{{< release-branch >}}` antes de la siguiente
versión: v{{< skew nextMinorVersion >}}.

### Cadenas del sitio en i18n {#site-strings-in-i18n}

Las localizaciones deben incluir el contenido de
[`i18n/en/en.toml`](https://github.com/kubernetes/website/blob/main/i18n/en/en.toml)
en un nuevo archivo específico del idioma. Usando el alemán como ejemplo:
`i18n/de/de.toml`.

Añade un nuevo directorio y un nuevo archivo de localización en `i18n/`. Por ejemplo, para el
alemán (`de`):

```bash
mkdir -p i18n/de
cp i18n/en/en.toml i18n/de/de.toml
```

Revisa los comentarios de la parte superior del archivo para adaptarlos a tu localización y, después,
traduce el valor de cada cadena. Por ejemplo, este es el texto de marcador de posición en alemán
del formulario de búsqueda:

```toml
[ui_search]
other = "Suchen"
```

Localizar las cadenas del sitio te permite personalizar el texto y las funcionalidades de todo el sitio: por
ejemplo, el texto legal de derechos de autor del pie de cada página.

### Guía de localización específica del idioma {#language-specific-localization-guide}

Como equipo de localización, es posible formalizar las buenas prácticas que sigue el equipo
creando una guía de localización específica del idioma.

Por ejemplo, consulta la
[guía de localización al coreano](/ko/docs/contribute/localization_ko/), que
incluye contenido sobre los siguientes temas:

- Cadencia de sprints y versiones
- Estrategia de ramas
- Flujo de trabajo de las pull requests
- Guía de estilo
- Glosario de términos localizados y no localizados
- Convenciones de Markdown
- Terminología de los objetos de la API de Kubernetes

### Reuniones de Zoom específicas del idioma {#language-specific-zoom-meetings}

Si el proyecto de localización necesita un horario de reunión propio, contacta con un copresidente
o un líder técnico de SIG Docs para crear una nueva reunión de Zoom periódica y su invitación
de calendario. Esto solo es necesario cuando el equipo es lo suficientemente grande como para mantener y necesitar
una reunión aparte.

Según la política de la CNCF, los equipos de localización deben subir sus reuniones a la lista de reproducción
de YouTube de SIG Docs. Un copresidente o un líder técnico de SIG Docs puede ayudar con el
proceso hasta que SIG Docs lo automatice.

## Estrategia de ramas {#branch-strategy}

Como los proyectos de localización son esfuerzos muy colaborativos,
animamos a los equipos a trabajar en ramas de localización compartidas, especialmente
al empezar y mientras la localización aún no está publicada.

Para colaborar en una rama de localización:

1. Un miembro del equipo
   [@kubernetes/website-maintainers](https://github.com/orgs/kubernetes/teams/website-maintainers)
   abre una rama de localización a partir de una rama de origen en
   https://github.com/kubernetes/website.

   Los aprobadores de tu equipo se unieron al equipo `@kubernetes/website-maintainers` cuando
   [añadiste tu equipo de localización](#add-your-localization-team-in-github) al
   repositorio [`kubernetes/org`](https://github.com/kubernetes/org).

   Recomendamos el siguiente esquema de nombres para las ramas:

   `dev-<source version>-<language code>.<team milestone>`

   Por ejemplo, un aprobador de un equipo de localización al alemán abre la rama de localización
   `dev-1.12-de.1` directamente en el repositorio `kubernetes/website`,
   a partir de la rama de origen de Kubernetes v1.12.

1. Los contribuidores individuales abren ramas de funcionalidad basadas en la rama de
   localización.

   Por ejemplo, un contribuidor alemán abre una pull request con cambios hacia
   `kubernetes:dev-1.12-de.1` desde `username:local-branch-name`.

1. Los aprobadores revisan y fusionan las ramas de funcionalidad en la rama de localización.

1. Periódicamente, un aprobador fusiona la rama de localización con su rama de
   origen abriendo y aprobando una nueva pull request. Asegúrate de combinar (_squash_) los
   commits antes de aprobar la pull request.

Repite los pasos del 1 al 4 según sea necesario hasta completar la localización. Por ejemplo,
las siguientes ramas de localización al alemán serían: `dev-1.12-de.2`,
`dev-1.12-de.3`, etc.

Los equipos deben fusionar el contenido localizado en la misma rama de la que se obtuvo
el contenido. Por ejemplo:

- Una rama de localización creada a partir de `main` debe fusionarse en `main`.
- Una rama de localización creada a partir de `release-{{% skew "prevMinorVersion" %}}`
  debe fusionarse en `release-{{% skew "prevMinorVersion" %}}`.

{{< note >}}
Si tu rama de localización se creó a partir de la rama `main`, pero no se fusiona
en `main` antes de que se cree la nueva rama de versión `{{< release-branch >}}`,
fusiónala tanto en `main` como en la nueva rama de versión `{{< release-branch >}}`. Para
fusionar tu rama de localización en la nueva rama de versión
`{{< release-branch >}}`, necesitas cambiar la rama upstream de tu
rama de localización a `{{< release-branch >}}`.
{{< /note >}}

Al comienzo de cada hito del equipo, resulta útil abrir un issue que
compare los cambios del original entre la rama de localización anterior y la
rama de localización actual. Hay dos scripts para comparar los cambios
del original.

- [`upstream_changes.py`](https://github.com/kubernetes/website/tree/main/scripts#upstream_changespy)
  es útil para comprobar los cambios realizados en un archivo específico.
- [`diff_l10n_branches.py`](https://github.com/kubernetes/website/tree/main/scripts#diff_l10n_branchespy)
  es útil para crear una lista de archivos desactualizados de una rama de
  localización específica.

Aunque solo los aprobadores pueden abrir una nueva rama de localización y fusionar pull requests,
cualquiera puede abrir una pull request hacia una nueva rama de localización. No se requieren
permisos especiales.

Para obtener más información sobre cómo trabajar desde forks o directamente desde el repositorio,
consulta ["Haz un fork y clona el repositorio"](#fork-and-clone-the-repo).

## Contribuciones al original {#upstream-contributions}

SIG Docs agradece las contribuciones y correcciones al original en inglés.
