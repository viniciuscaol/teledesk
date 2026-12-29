# Auditoria de provisionamento de servidor por plataforma

## Objetivo

Registrar como o cliente RustDesk/TeleDesk recebe os parâmetros de servidor no código atual e identificar o que falta para oferecer instaladores TeleDesk Cliente consistentes em Windows, Linux e macOS.

Esta é uma auditoria estática do código na branch `main`. Não implementa provisionamento, não altera os valores de servidor e não representa validação por compilação ou teste em cada sistema operacional.

## Resumo

| Plataforma | Provisionamento automático pelo nome/caminho do executável | Aplicação de host, chave, API e relay |
|---|---|---|
| Windows | Identificado | Identificado no fluxo de instalação do Windows |
| Linux | Não identificado nos módulos auditados | Não identificado |
| macOS | Não identificado nos módulos auditados | Não identificado |

A ausência desse mecanismo não significa que Linux ou macOS não possam usar servidores personalizados. As opções normais de configuração do aplicativo continuam existindo; o que não foi encontrado foi o equivalente ao fluxo de bootstrap por nome do executável usado no Windows.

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

Foram examinados `src/platform/linux.rs` e `src/platform/macos.rs`. Não foram encontrados nesses módulos equivalentes a `get_license_from_exe_name()`, chamadas ao parser `get_custom_server_from_string()` ou um fluxo de instalação que aplique os quatro campos extraídos do nome do executável.

Em `src/common.rs`, os pontos encontrados que consultam `get_license_from_exe_name()` ou os valores extraídos estão protegidos por `#[cfg(windows)]`. Portanto, não constituem um fluxo equivalente para Linux ou macOS.

Conclusão limitada ao escopo auditado: o provisionamento automático por parâmetros no nome do executável está implementado para Windows, mas não foi identificado para Linux e macOS.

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

## Próxima etapa técnica recomendada

Antes de desenvolver o instalador multiplataforma, definir uma interface única de provisionamento e sua política de precedência em relação às opções já existentes. Em seguida, implementar e testar por plataforma, começando pelo Windows já existente e adicionando Linux/macOS sem quebrar a configuração manual.

A validação deverá cobrir pelo menos: host, chave pública, API opcional, relay opcional, campos ausentes, entradas inválidas, reinstalação e atualização de uma instalação existente.

## Limitações

- Auditoria estática; não foram executados builds ou testes Windows/macOS/Linux específicos para este documento.
- O submódulo `libs/hbb_common` é uma dependência separada. A leitura de `libs/hbb_common/src/config.rs` não foi disponibilizada pelo conteúdo do repositório principal nesta consulta; portanto, este documento não atribui comportamento interno adicional a esse arquivo.
- A existência de opções manuais de servidor não deve ser confundida com provisionamento automático e seguro do instalador.
