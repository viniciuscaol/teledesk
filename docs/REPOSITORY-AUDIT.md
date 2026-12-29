# Auditoria inicial do repositório TeleDesk

> Levantamento estático preliminar em 2026-12-29. Não representa build executado nem auditoria completa de segurança/licenças.

## Estado observado

- Repositório independente: `viniciuscaol/teledesk`.
- Branch principal consultada: `main`.
- Base declarada no `Cargo.toml`: pacote/binário `rustdesk`, versão `1.5.5`, Rust edition 2021 e MSRV declarado 1.75.
- Flutter em `flutter/pubspec.yaml`: pacote `flutter_hbb`, versão `1.5.5+73`.
- O README ainda se apresenta como RustDesk, aponta para documentação e downloads oficiais e contém instruções de clone do repositório upstream.
- O `Cargo.toml` ainda define ProductName/FileDescription como RustDesk e bundle identifier `com.carriez.rustdesk`.
- O pubspec ainda usa nome/descrição do aplicativo Flutter original.
- O arquivo `.gitmodules` declara `libs/hbb_common` como submódulo em `https://github.com/rustdesk/hbb_common`.
- O workflow `.github/workflows/flutter-build.yml` é reutilizável (`workflow_call`), mantém nomes e variáveis RustDesk e inclui matriz extensa de builds multiplataforma.
- `build.rs` chama `hbb_common::gen_version()`; portanto, versão/build depende também do submódulo.
- A documentação `docs/TELEDESK-ARCHITECTURE.md` já registra a direção de produto e a separação Cliente/Técnico.

## Pontos de atenção

1. **Identidade visual e metadados:** ainda não há rebranding consistente. Alterar apenas o nome visível não basta; existem metadados de binário, bundle, Flutter, instaladores, recursos e textos.
2. **Configuração de servidor:** a base usa a configuração nativa do RustDesk. Antes de fixar ID server, relay e chave pública, mapear todos os pontos de configuração, precedência de variáveis/arquivos e comportamento de atualização.
3. **Submódulos e dependências Git:** inicialização recursiva é necessária. Registrar revisões efetivas e avaliar como manter atualizações controladas.
4. **CI/CD:** o workflow Flutter consultado é chamado por outros workflows; confirmar os workflows de entrada, triggers, permissões, secrets e quais plataformas realmente executam em PR.
5. **Licenças:** não foi possível confirmar a presença de um arquivo de licença na raiz usando a leitura direta dos caminhos `LICENSE` e `LICENSE.txt`. Isso não prova ausência de licença no repositório. Antes de distribuir, localizar os avisos/licenças do código, submódulos, assets e dependências, e definir a publicação do código-fonte correspondente.
6. **Segurança e produto:** cadastro automático de organização, heartbeat, autorização de técnicos e auditoria pertencem ao plano de gerenciamento separado; não devem ser simulados por um nome de empresa nem por configurações estáticas do cliente.

## Próximas verificações técnicas

- O Flutter possui `ServerModel` e uma tela de servidor (`server_page.dart`), além da opção `hide-server-settings`; isso indica que a configuração de servidor é parte da UI atual. Ainda é necessário rastrear a persistência e o caminho nativo até `hbb_common::config` antes de definir uma configuração corporativa fixa.
- As constantes Flutter incluem opções para ocultar configurações de servidor, proxy e WebSocket. Elas são opções de interface/comportamento e não devem ser tratadas, isoladamente, como mecanismo de segurança.
- A leitura direta do caminho `libs/hbb_common/src/config.rs` no repositório principal não foi possível via API do GitHub; o `.gitmodules` confirma que `libs/hbb_common` é um submódulo, então sua revisão deve ser feita na revisão efetiva do gitlink/submódulo.
- Mapear as constantes e a tela de configuração de ID server, relay, API e chave pública.
- Identificar os pontos de branding: nome de processo/serviço, ícones, instaladores, bundle IDs, strings e URLs.
- Enumerar workflows de entrada e validar os checks em PR.
- Inspecionar a árvore de submódulos e licenças dos componentes.
- Executar build/testes em runner apropriado antes de qualquer mudança funcional.
- Só então propor uma PR pequena para configuração de endpoints TeleDesk, sem alterar ainda a infraestrutura de produção.

## Limites desta auditoria

Não foram executados compilação Rust/Flutter, testes, análise dinâmica, testes de penetração nem validação dos instaladores. Nenhum segredo, chave privada ou credencial foi adicionado ao repositório. Nenhum servidor, DNS ou container de produção foi alterado.
