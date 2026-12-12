---
title: Organización del contenido
content_type: concept
weight: 90
---

<!-- overview -->

Este sitio utiliza Hugo. En Hugo, la [organización del contenido](https://gohugo.io/content-management/organization/) es un concepto fundamental.

<!-- body -->

{{% note %}}
**Consejo de Hugo:** Inicia Hugo con `hugo server --navigateToChanged` para las sesiones de edición de contenido.
{{% /note %}}

## Listas de páginas

### Orden de las páginas

El menú lateral de la documentación, el navegador de páginas de la documentación, etc., se muestran usando
el orden de clasificación predeterminado de Hugo, que ordena por peso (a partir de 1), fecha (de más reciente a más antigua)
y, finalmente, por el título del enlace.

Por lo tanto, si quieres mover una página o una sección hacia arriba, establece un peso en el front matter de la página:

```yaml
title: Mi página
weight: 10
```

{{% note %}}
Para los pesos de las páginas, puede ser conveniente no usar 1, 2, 3..., sino algún otro intervalo,
por ejemplo 10, 20, 30... Esto te permite insertar páginas donde quieras más adelante.
Además, los pesos dentro del mismo directorio (sección) no deben solaparse con los demás pesos.
Esto garantiza que el contenido siempre esté organizado correctamente, especialmente en el contenido localizado.
{{% /note %}}

### Menú principal de la documentación

El menú principal de `Documentation` se crea a partir de las secciones debajo de `docs/`
que tienen establecida la opción `main_menu` en el front matter del archivo de contenido de la sección `_index.md`:

```yaml
main_menu: true
```

Ten en cuenta que el título del enlace se obtiene de `linkTitle` de la página. Si quieres
que sea diferente del título, cámbialo en el archivo de contenido:

```yaml
main_menu: true
title: Título de la página
linkTitle: Título utilizado en los enlaces
```

{{% note %}}
Lo anterior debe hacerse para cada idioma. Si no ves tu sección en el menú,
probablemente Hugo no la identifica como una sección. Crea un archivo de contenido
`_index.md` en la carpeta de la sección.
{{% /note %}}

### Menú lateral de la documentación

El menú lateral de la documentación se crea a partir del _árbol de secciones actual_ que comienza debajo de `docs/`.

Mostrará todas las secciones y sus páginas.

Si no quieres incluir una sección o página en la lista, establece la opción `toc_hide` en `true` en el front matter:

```yaml
toc_hide: true
```

Cuando navegas a una sección que tiene contenido, se muestra la sección o página específica
(por ejemplo, `_index.md`). De lo contrario, se muestra la primera página dentro de esa sección.

### Navegador de la documentación

El navegador de páginas de la página de inicio de la documentación se crea usando todas las secciones
y páginas que están directamente debajo de la `sección docs`.

Si no quieres incluir una sección o página en la lista, establece la opción `toc_hide` en `true` en el front matter:

```yaml
toc_hide: true
```

### El menú principal

Los enlaces del sitio en el menú superior derecho —y también en el pie de página— se crean mediante
búsquedas de páginas. Esto garantiza que la página realmente exista. Por lo tanto, si la sección
`case-studies` no existe en un sitio (idioma), no se incluirá ningún enlace a ella.

## Paquetes de páginas

Además de las páginas de contenido independientes (archivos Markdown), Hugo admite
[paquetes de páginas](https://gohugo.io/content-management/page-bundles/).

Un ejemplo son los [shortcodes personalizados de Hugo](/docs/contribute/style/hugo-shortcodes/).
Se considera un `leaf bundle`. Todo lo que se encuentra debajo del directorio, incluido `index.md`,
formará parte del paquete. Esto también incluye enlaces relativos a la página, imágenes que se pueden procesar, etc.:

```bash
en/docs/home/contribute/includes
├── example1.md
├── example2.md
├── index.md
└── podtemplate.json
```

Otro ejemplo muy utilizado es el paquete `includes`. Establece `headless: true` en
el front matter, lo que significa que no tiene su propia URL. Solo se utiliza en otras páginas.

```bash
en/includes
├── default-storage-class-prereqs.md
├── index.md
├── partner-script.js
├── partner-style.css
├── task-tutorial-prereqs.md
├── user-guide-content-moved.md
└── user-guide-migration-notice.md
```

Algunas notas importantes sobre los archivos de los paquetes:

* En los paquetes traducidos, cualquier archivo no relacionado con el contenido que falte se heredará
  de los idiomas superiores. Esto evita la duplicación.
* Hugo llama `Resources` a todos los archivos de un paquete, y puedes proporcionar metadatos por idioma,
  como parámetros y título, incluso si no admite front matter (archivos YAML, etc.).
  Consulta [Metadatos de recursos de página](https://gohugo.io/content-management/page-resources/#page-resources-metadata).
* El valor que obtienes de `.RelPermalink` de un `Resource` es relativo a la página.
  Consulta [Enlaces permanentes](https://gohugo.io/content-management/urls/#permalinks).

## Estilos

El código fuente [SASS](https://sass-lang.com/) de las hojas de estilo de este sitio se
almacena en `assets/sass` y Hugo lo compila automáticamente.

## {{% heading "whatsnext" %}}

* Aprende sobre [shortcodes personalizados de Hugo](/docs/contribute/style/hugo-shortcodes/)
* Aprende sobre la [guía de estilo](/docs/contribute/style/style-guide)
* Aprende sobre la [guía de contenido](/docs/contribute/style/content-guide)
