# Auditoria de provisionamento de servidor por plataforma

## Objetivo

Registrar como o cliente RustDesk/TeleDesk recebe os parâmetros de servidor no código atual e identificar o que falta para oferecer instaladores TeleDesk Cliente consistentes em Windows, Linux e macOS.

Este documento registra a auditoria inicial e a implementação proposta na PR #9. A implementação compartilha a resolução do nome do executável e aplica os parâmetros no início do cliente Linux/macOS; a validação de build por plataforma continua dependente dos workflows disponíveis.

## Resumo

| Plataforma | Provisionamento automático pelo nome/caminho do executável | Aplicação de host, chave, API e relay |
|---|---|---|
| Windows | Identificado | Identificado no fluxo de instalação do Windows |
| Linux | Implementado em `core_main` com o parser compartilhado | Host, chave pública, API e relay não vazios |
| macOS | Implementado em `core_main`, usando o nome do bundle `.app` | Host, chave pública, API e relay não vazios |

As opções normais de configuração manual continuam existindo em todas as plataformas. A PR #9 acrescenta o provisionamento automático por nome do pacote/executável ao fluxo já existente no Windows.

## Mecanismo compartilhado

O arquivo `src/custom_server.rs` define `CustomServer`, com os campos:

- `host`: servidor rendezvous/ID;
- `key`: chave pública do servidor;
- `api`: endereço da API;
- `relay`: endereço do relay.

A função `get_custom_server_from_string()` interpreta parâmetros no nome do executável, incluindo `host=`, `key=`, `api=` e `relay=`. O módulo também contém um caminho de configuração codificada em Base64, com suporte a verificação de assinatura, e testes unitários para o parser.

Esse parser, por si só, não configura o cliente. A plataforma precisa chamá-lo e aplicar os valores às opções locais.

## Windows

No módulo `src/platform/windows.rs` foi identificado o fluxo:

1. `get_license_from_exe_name()` lê o nome/caminho do executável e chama `get_custom_server_from_string()`.
2. `bootstrap()` atribui o host a `config::EXE_RENDEZVOUS_SERVER`.
3. O fluxo de instalação aplica as opções:
   - `key`;
   - `custom-rendezvous-server`;
   - `api-server`;
   - `relay-server`, quando o valor não está vazio.

O módulo `src/common.rs` também possui verificações condicionadas a Windows para consultar os valores extraídos do executável ao resolver rendezvous, API e chave.

A aplicação explícita de `relay-server` foi incluída no ajuste documentado na PR #6.

## Linux e macOS

A PR #9 adiciona `get_custom_server_from_exe_name()` em `src/custom_server.rs`, reutilizado pelo Windows e pela inicialização multiplataforma. No Linux, o caminho atual do executável é analisado; quando executado como AppImage, a variável padrão `APPIMAGE` é preferida para recuperar o nome do pacote original. No macOS, a resolução procura o diretório `.app` ancestral, pois o binário executado fica dentro do bundle e o nome distribuível é o nome do bundle.

Depois de `global_init()` e do carregamento do cliente customizado, `src/core_main.rs` aplica no Linux/macOS os valores não vazios de `key`, `custom-rendezvous-server`, `api-server` e `relay-server` por `Config::set_option`. O host é obrigatório para ativar o provisionamento; campos opcionais vazios não apagam valores já existentes. O Windows mantém seu fluxo de instalação e passa a reutilizar o resolvedor compartilhado.

O parser também reconhece sufixos `.app` e `.AppImage`, além de `.exe`. Isso permite que o delimitador por vírgula encerre os campos antes da extensão do pacote.

## Implicações para o TeleDesk

A estratégia de instaladores deve evitar depender exclusivamente do nome do executável como mecanismo multiplataforma. Para o produto TeleDesk, recomenda-se avaliar uma camada explícita de provisionamento que:

1. Receba host, chave pública, API e relay como configuração de instalação.
2. Valide os campos antes de gravar a configuração.
3. Use somente a chave pública do servidor no cliente; nunca inclua a chave privada em instaladores.
4. Seja idempotente: reinstalar ou executar novamente não deve criar configurações conflitantes.
5. Não sobrescreva silenciosamente uma configuração já existente sem uma regra de precedência documentada.
6. Permita configurar Windows, Linux e macOS por caminhos nativos de cada plataforma.
7. Mantenha credenciais administrativas e segredos de backend fora do pacote cliente.
8. Tenha testes automatizados para parsing, validação, precedência e aplicação da configuração.

## Política de precedência

O provisionamento por nome do executável é aplicado na inicialização e tem precedência sobre as opções locais existentes quando o campo correspondente está presente e não vazio. Campos omitidos/vazios são preservados. A aplicação exige um `host` não vazio para evitar que um nome sem configuração altere o cliente. A chave configurada é a chave pública do servidor; nenhuma chave privada é lida ou incorporada.

A validação deverá cobrir pelo menos: host, chave pública, API opcional, relay opcional, campos ausentes, entradas inválidas, reinstalação e atualização de uma instalação existente.

## Limitações

- A implementação ainda precisa passar pelo CI da PR. O workflow Rust atualmente observado valida Linux; não equivale a build/teste nativo Windows ou macOS.
- O submódulo `libs/hbb_common` é uma dependência separada. A leitura de `libs/hbb_common/src/config.rs` não foi disponibilizada pelo conteúdo do repositório principal nesta consulta; portanto, este documento não atribui comportamento interno adicional a esse arquivo.
- A existência de opções manuais de servidor não deve ser confundida com provisionamento automático e seguro do instalador.
