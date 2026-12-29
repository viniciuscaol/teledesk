# TeleDesk

**TeleDesk** é um projeto de acesso e suporte remoto em desenvolvimento para a Telemedicina da Bahia. A base técnica é derivada do projeto open source [RustDesk](https://github.com/rustdesk/rustdesk), com a proposta de construir uma solução própria, identidade visual própria e integração com um plano de gerenciamento de clientes e dispositivos.

> [!IMPORTANT]
> **Status: desenvolvimento.** Este repositório ainda não representa uma versão pronta para uso em produção. Não há instaladores TeleDesk Cliente ou TeleDesk Técnico publicados neste momento. Não utilize este projeto para atendimento crítico até que os builds, a segurança e os procedimentos operacionais sejam validados.

## Objetivos do projeto

O produto está sendo planejado em duas aplicações:

- **TeleDesk Cliente** — aplicativo instalado nos computadores das organizações atendidas. A experiência desejada é simples: identificação da organização e configuração automática da infraestrutura TeleDesk.
- **TeleDesk Técnico** — aplicativo de uso interno da equipe de suporte, com autenticação individual, consulta dinâmica de organizações e dispositivos e registro de auditoria.

O plano de gerenciamento será desenvolvido separadamente do protocolo de conexão remota. O cadastro de uma organização, por si só, nunca deverá conceder permissão para acessar um computador. Autenticação, autorização e controles de consentimento continuarão obrigatórios.

## Situação atual

O repositório está na fase de auditoria e preparação da base de código. As próximas etapas incluem:

1. Mapear a configuração de servidor, relay e chave pública.
2. Revisar submódulos, dependências e obrigações de licenciamento.
3. Preparar a identidade visual e os metadados do aplicativo.
4. Desenvolver o plano de gerenciamento (API, organizações, dispositivos e auditoria).
5. Criar os instaladores Cliente e Técnico para Windows e Linux.
6. Validar builds, testes, segurança, atualização e distribuição antes de qualquer lançamento.

Acompanhe o planejamento em:
- [Arquitetura inicial](docs/TELEDESK-ARCHITECTURE.md)
- [Auditoria inicial do repositório](docs/REPOSITORY-AUDIT.md)

## Código-fonte

Clone este repositório incluindo seus submódulos:

```bash
git clone --recurse-submodules https://github.com/viniciuscaol/teledesk.git
cd teledesk
```

Se o repositório já tiver sido clonado sem os submódulos:

```bash
git submodule update --init --recursive
```

**Importante:** os procedimentos de compilação e empacotamento ainda estão sendo revisados para o fluxo de desenvolvimento do TeleDesk. Não considere instruções, binários ou serviços do projeto original como distribuição oficial do TeleDesk.

## Contribuição e desenvolvimento

O desenvolvimento é organizado por branches e pull requests. A branch principal não deve receber alterações diretas; mudanças precisam passar por revisão e pelas verificações automatizadas disponíveis.

Antes de contribuir, consulte a documentação do projeto e observe os avisos de licença e atribuição presentes no código e em seus componentes.

## Origem e licença

O TeleDesk é um projeto derivado do [RustDesk](https://github.com/rustdesk/rustdesk). A base original é distribuída sob a licença **GNU Affero General Public License v3.0 (AGPL-3.0)**. As alterações e distribuições do TeleDesk devem respeitar essa licença, preservar os avisos de autoria e cumprir as obrigações aplicáveis também aos submódulos e dependências.

O TeleDesk é um projeto independente da equipe oficial do RustDesk e não é afiliado, patrocinado ou endossado por ela. Os créditos e avisos dos componentes originais devem ser mantidos.

---

<sub>TeleDesk — projeto de desenvolvimento da Telemedicina da Bahia.</sub>
