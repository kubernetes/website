---
title: Versão de Compatibilidade dos Componentes da Camada de Gerenciamento do Kubernetes
content_type: concept
weight: 70
---

<!-- overview -->

A partir do Kubernetes v1.32, você pode configurar a compatibilidade entre
versões e a emulação nos componentes da camada de gerenciamento. Essas opções
tornam as atualizações mais seguras, pois permitem que os administradores de
cluster dividam o processo em etapas menores e tenham mais controle sobre cada
uma delas.

<!-- body -->


## Versão emulada {#emulated-version}

Use a flag `--emulated-version` de um componente da camada de gerenciamento
para emular o comportamento de uma versão anterior do Kubernetes, incluindo
suas APIs e funcionalidades.

Com a emulação ativada, as funcionalidades disponíveis correspondem às da versão
emulada.

* As funcionalidades introduzidas após a versão emulada ficam indisponíveis,
  mesmo que estejam presentes na versão do binário.
* As funcionalidades removidas após a versão emulada voltam a ficar disponíveis.

Assim, o binário de uma versão do Kubernetes pode reproduzir com fidelidade o
comportamento de uma versão anterior. Isso permite definir a interoperabilidade
com outros componentes do sistema com base na versão emulada.

O valor de `--emulated-version` deve ser menor ou igual a `binaryVersion`.
Consulte a mensagem de ajuda da flag `--emulated-version` para saber qual
intervalo de versões o componente pode emular.
