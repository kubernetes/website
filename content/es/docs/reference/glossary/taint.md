---
title: Taint
id: taint
full_link: /docs/concepts/scheduling-eviction/taint-and-toleration/
short_description: >
  Un objeto principal que consta de tres propiedades obligatorias: clave, valor y efecto. Los taints impiden que se asignen pods a nodos o grupos de nodos.

aka:
tags:
- fundamental
---
 Un objeto principal que consta de tres propiedades obligatorias: clave, valor y efecto. Los taints impiden que se asignen {{< glossary_tooltip text="Pods" term_id="pod" >}} a {{< glossary_tooltip text="nodos" term_id="node" >}} o grupos de nodos.

<!--more-->

Los taints y las {{< glossary_tooltip text="tolerations" term_id="toleration" >}} funcionan en conjunto para asegurar que los pods no se asignen a nodos inapropiados. Se aplican uno o más taints a un nodo. Un nodo solo debería aceptar un Pod que tenga las tolerations correspondientes a los taints configurados.
