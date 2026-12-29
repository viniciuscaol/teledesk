# Auditoria de compilação e configuração de servidor

> Levantamento estático e inspeção do CI em 2026-12-29. Não representa validação funcional dos instaladores, teste de conexão com servidores reais, auditoria de segurança completa ou build multiplataforma.

## Escopo e revisão analisada

- Repositório: `viniciuscaol/teledesk`.
- Branch analisada: `main`.
- Commit-base: `dba3106f8ec754502a37256143f17ec4322adae3` (merge da PR #3).
- Submódulo `libs/hbb_common`: `4cf6fa7278ee15e72b404a5c2cbeac16dbb468a1`.
- Arquivos principais: `.gitmodules`, `Cargo.toml`, `Cargo.lock`, `build.rs`, `.github/workflows/ci.yml`, `.github/workflows/flutter-build.yml`, `build.py`, `src/custom_server.rs`, `src/common.rs`, `src/ipc.rs`, `src/platform/windows.rs`, plataformas Linux/macOS e arquivos Flutter de configuração.

## 1. Submódulo e evidência de compilação

- `.gitmodules` declara `libs/hbb_common` com URL `https://github.com/rustdesk/hbb_common`.
- A árvore da `main` registra o caminho como gitlink para o commit `4cf6fa7278ee15e72b404a5c2cbeac16dbb468a1`.
- O workflow CI usa `actions/checkout` com `submodules: recursive`.
- Os logs da execução [CI #52523883358](https://github.com/viniciuscaol/teledesk/actions/runs/52523883358) confirmam que o checkout clonou o submódulo e fez checkout explícito da revisão acima.
- Os mesmos logs mostram compilação de `hbb_common`, compilação do projeto e execução dos testes. O job terminou com sucesso.
- O job executado foi somente `x86_64-unknown-linux-gnu` em `ubuntu-24.04`. O log registra testes aprovados, incluindo 31 testes no alvo principal do crate e suites adicionais do workspace/dependências.
- Portanto, a PR #3 não passou apenas por ignorar o submódulo: o CI efetivamente baixou e compilou o `hbb_common` fixado.

## 2. Limites atuais do CI

- A matriz ativa em `.github/workflows/ci.yml` contém somente `x86_64-unknown-linux-gnu`.
- Entradas Windows, macOS, ARM e outros alvos aparecem comentadas; não são validações executadas.
- O evento `push` está configurado para a branch `master`, enquanto a branch padrão deste repositório é `main`. Assim, pushes na `main` não acionam esse gatilho de push como está escrito. O gatilho de pull request continua ativo, sujeito aos filtros `paths-ignore`.
- O workflow `flutter-build.yml` é reutilizável por `workflow_call`; sua existência não significa que o CI de PR atual execute os instaladores Flutter.
- O CI de PR atual executa build Rust e testes Linux, mas não comprova geração/instalação dos pacotes finais Windows ou Linux com Flutter.
- Antes de depender do CI para releases, ajustar o gatilho de push para `main` e criar uma matriz progressiva de alvos, começando pelos sistemas efetivamente suportados.

## 3. Como a configuração de servidor funciona hoje

### Opções internas

O código e o submódulo usam opções distintas para:
- `custom-rendezvous-server`: servidor ID/rendezvous.
- `relay-server`: servidor relay.
- `key`: chave pública usada na validação criptográfica do servidor.
- `api-server`: endpoint de API do serviço.

O `hbb_common::Config` resolve o rendezvous priorizando configuração do executável, opção `custom-rendezvous-server`, configuração de produção e, por fim, valores de configuração padrão. Quando o host não contém porta, o código acrescenta a porta padrão do rendezvous.

O `src/common.rs` obtém a chave configurada e usa a chave pública padrão do projeto como fallback quando a opção `key` está vazia. A troca de chaves valida a assinatura do servidor; portanto, a chave pública correta precisa acompanhar a configuração do cliente.

### Mecanismo de configuração por nome do executável

- `src/custom_server.rs` define `CustomServer` com campos `host`, `key`, `api` e `relay`.
- O parser aceita parâmetros textuais como `host=`, `key=`, `api=` e `relay=` no nome do executável. Também aceita um bloco codificado em Base64 reverso, com suporte a payload JSON e payload assinado pela chave pública embutida no código.
- Os testes unitários do parser cobrem diferentes formatos do nome do executável.
- Em Windows, `src/platform/windows.rs` consulta esse parser pelo caminho/nome do executável. Durante a instalação, grava `key`, `custom-rendezvous-server` e `api-server` nas opções.
- Embora o parser leia `relay`, o trecho de instalação analisado não grava `relay-server`. É necessário confirmar o caminho de aplicação do relay antes de considerar esse campo funcional no instalador.

### Diferenças entre plataformas

- A integração de leitura do nome do executável e aplicação automática das opções foi localizada no caminho Windows analisado.
- Nos arquivos de plataforma Linux e macOS inspecionados, não foi localizada integração equivalente com `get_custom_server_from_string`.
- Isso não prova que não exista outra forma de provisionamento nessas plataformas; significa que o mesmo mecanismo automático do Windows ainda não foi demonstrado para Linux/macOS.
- A configuração manual existe na interface Flutter, mas esconder a tela por opções como `hide-server-settings` é apenas ocultação da interface, não controle de segurança nem bloqueio de alteração por outros meios.

## 4. Implicações para o TeleDesk

1. Não assumir que renomear o executável resolve o provisionamento em todas as plataformas.
2. Para Windows, o mecanismo atual pode servir como referência inicial, mas precisa de testes de instalação limpa, reinstalação, atualização, caminho com espaços/caracteres especiais e validação das quatro opções.
3. Para Linux, precisamos definir e implementar um mecanismo de provisionamento próprio (por exemplo, configuração inicial gerada pelo pacote/instalador ou argumento de instalação), sem depender de uma interface escondida.
4. Para macOS, a mesma decisão precisa considerar o bundle e o ciclo de instalação/atualização.
5. A chave pública do servidor pode ser distribuída no cliente; a chave privada do servidor nunca deve ser embutida no aplicativo, instalador, repositório ou artefato.
6. Nome da organização/cliente não deve ser tratado como autorização. A autorização técnica deve permanecer separada e depender do backend/autenticação que ainda será projetado.
7. O campo relay deve ser explicitamente configurado e testado; não presumir que o parser por si só aplica o relay.
8. Os instaladores Cliente e Técnico devem ser artefatos distintos, com configurações e políticas próprias, sem credenciais administrativas compartilhadas.

## 5. Identidade e empacotamento ainda originais

A inspeção de `Cargo.toml`, `flutter/pubspec.yaml` e `build.py` confirma que o pipeline de empacotamento ainda contém identificadores e nomes RustDesk, por exemplo:
- pacote/binário Rust `rustdesk`, versão `1.5.5`;
- package Flutter `flutter_hbb`, versão `1.5.5+73`;
- metadados, nomes de pacotes, caminhos, ícones, serviços e bundles com nomes RustDesk em partes do empacotamento.

Isso deve ser tratado em uma etapa específica de branding/empacotamento, com cuidado para não quebrar serviços, atualizações, caminhos de configuração ou compatibilidade. Esta auditoria não altera esses identificadores.

## 6. Próximas etapas recomendadas

1. Definir a matriz oficial de plataformas para a primeira versão do TeleDesk (Windows e Linux como prioridade inicial, macOS somente se entrar no escopo).
2. Corrigir o gatilho de push do CI para `main` e acrescentar builds por plataforma de forma incremental.
3. Criar testes de integração para provisionamento de `host`, `relay`, `key` e `api`, verificando a persistência e o comportamento após reinício/atualização.
4. Implementar um mecanismo de provisionamento suportado em Linux e fechar a lacuna de aplicação do relay em Windows.
5. Só depois iniciar a troca de identidade visual, IDs de pacote, nomes de serviço e instaladores Cliente/Técnico.
6. Planejar o backend de organizações, dispositivos, técnicos, autorização e auditoria separadamente do protocolo de acesso remoto.

## Fora do escopo desta auditoria

- Nenhum código de produto, configuração de servidor, segredo ou instalador foi alterado.
- Não houve teste de conexão com o servidor de produção.
- Não houve build Windows, macOS, Android ou iOS nesta execução.
- Não houve teste manual de instalação, atualização, desinstalação ou sessão remota.
- Não houve auditoria completa de segurança, dependências ou conformidade de licenças.
