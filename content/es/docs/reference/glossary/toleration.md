---
title: Toleration
id: toleration
full_link: /docs/concepts/scheduling-eviction/taint-and-toleration/
short_description: >
  Un objeto principal que consta de tres propiedades obligatorias: clave, valor y efecto. Las tolerations permiten asignar pods a nodos o grupos de nodos que tienen un taint correspondiente.

aka:
tags:
- core-object
- fundamental
---
 Un objeto principal que consta de tres propiedades obligatorias: clave, valor y efecto. Las tolerations permiten asignar pods a nodos o grupos de nodos que tienen {{< glossary_tooltip text="taints" term_id="taint" >}} correspondientes.

<!--more-->

Las tolerations y los {{< glossary_tooltip text="taints" term_id="taint" >}} funcionan en conjunto para asegurar que los pods no se asignen a nodos inapropiados. Se aplican una o más tolerations a un {{< glossary_tooltip text="pod" term_id="pod" >}}. Una toleration indica que el {{< glossary_tooltip text="pod" term_id="pod" >}} puede (pero no está obligado a) asignarse a nodos o grupos de nodos con {{< glossary_tooltip text="taints" term_id="taint" >}} correspondientes.
