<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-005: Estratégia de Autenticação e Autorização do SIFAP 2.0

**Data**: 2026-06-10
**Status**: Aceita
**Decisores**: Enterprise Architect, Software Architect

## Contexto

O SIFAP legado usa o monitor de teleprocessamento Com*plete da Software AG com
perfis hardcoded no Natural (`ADM`, `OPR`, `CON`, `AUD`, `SUP`). O controle de
acesso é feito nos próprios programas Natural via variável de sessão `#PERFIL`.

O sistema moderno precisa de uma estratégia de autenticação e autorização que:

1. Substitua o modelo de sessão Natural por um mecanismo stateless compatível com
   a API REST do Spring Boot 3.3.
2. Preserve os perfis legados (`ADM`, `OPR`, `CON`, `AUD`, `SUP`) como roles no
   novo sistema — eles são referenciados no DDM AUDITORIA (`COD-PERFIL`) e em
   regras de acesso implícitas nos programas Natural.
3. Atenda ao requisito da constituição: "Autenticação via OAuth2/JWT (Spring
   Security); CORS explícito — sem `*` em produção".
4. Seja demonstrável com Docker Compose local durante o workshop (sem dependência
   de Azure AD ou Keycloak externo na demo).

Perfis legados e seus equivalentes modernos:

| Código Natural | Descrição                   | Role Spring       |
| -------------- | --------------------------- | ----------------- |
| `ADM`          | Administrador do sistema    | `ROLE_ADMIN`      |
| `OPR`          | Operador de cadastro        | `ROLE_OPERATOR`   |
| `CON`          | Consultor (somente leitura) | `ROLE_CONSULTANT` |
| `AUD`          | Auditor interno             | `ROLE_AUDITOR`    |
| `SUP`          | Suporte técnico             | `ROLE_SUPPORT`    |

## Opções Consideradas

### Opção 1: JWT com usuários locais (Spring Security + tabela `users`)

- **Descrição**: Spring Security emite JWTs assinados com chave HMAC-SHA256
  configurada em variável de ambiente. Usuários e roles armazenados na tabela
  `users` do próprio PostgreSQL. Endpoint `POST /api/v1/auth/login` retorna
  `access_token` (15 min) + `refresh_token` (8 h).
- **Prós**:
  - Zero dependência externa — funciona 100% no Docker Compose local do workshop.
  - Configuração completa via `SecurityConfig.java` e `JwtTokenProvider.java`; sem
    servidor de autorização separado.
  - Roles mapeados diretamente para `GrantedAuthority` do Spring Security;
    `@PreAuthorize("hasRole('AUDITOR')")` funciona nativamente.
  - Stateless: sem sessão no servidor; compatível com API REST.
  - CPF e dados sensíveis do beneficiário nunca entram no payload do JWT.
- **Contras**:
  - Rotação de chave exige redeploy (sem JWKS endpoint dinâmico).
  - Sem SSO com sistemas do governo (Gov.br) — necessário em produção futura.
  - Revogação de token exige blocklist em Redis ou TTL curto.
- **Risco**: Chave JWT exposta em variável de ambiente em desenvolvimento.
  **Mitigação**: `.env.example` sem valor real; produção usa Azure Key Vault
  (conforme ADR-003 stack e constituição).
- **Esforço relativo**: Menor.

### Opção 2: OAuth2 com Authorization Server externo (Keycloak / Azure AD)

- **Descrição**: Keycloak ou Azure AD B2C emite tokens OAuth2/OIDC. Spring Boot
  configurado como Resource Server validando JWT via JWKS. Frontend Next.js usa
  `next-auth` com provider OIDC.
- **Prós**:
  - SSO pronto; integração com Gov.br (OAuth2) para produção.
  - Administração de usuários e roles via console Keycloak/Azure AD.
  - Revogação nativa de tokens via token introspection.
  - Padrão enterprise adequado para o ambiente de produção real.
- **Contras**:
  - Requer container Keycloak adicional no Docker Compose (300+ MB RAM) ou conta
    Azure AD — fora das restrições de ambiente local do workshop.
  - Configuração de realm, client, roles e mappers de claims consome tempo que
    ultrapassa o prazo do workshop.
  - Sem conectividade com Gov.br no ambiente local — demo bloqueada se dependente
    de autenticação externa.
- **Risco**: Inviável de demonstrar localmente no prazo. **Mitigação para produção**:
  substituir pela Opção 2 via ADR de atualização após o workshop, com Opção 1
  como stepping stone.
- **Esforço relativo**: Muito maior no workshop; correto para produção.

### Opção 3: Basic Auth ou API Key (sem JWT)

- **Descrição**: Spring Security configurado com `HttpBasic` ou header
  `X-API-Key` por role. Sem token.
- **Prós**: Configuração trivial; zero infraestrutura adicional.
- **Contras**:
  - Stateful (sessão no servidor) ou credencial em cada request.
  - Incompatível com o frontend Next.js App Router (server actions não preservam
    Basic Auth entre requests).
  - Viola o requisito explícito da constituição: "Autenticação via OAuth2/JWT".
  - Sem suporte a expiração, refresh ou revogação de acesso.
- **Risco**: Rejeito imediato por violar constituição do projeto.
- **Esforço relativo**: Menor — mas descartada por violação de governança.

## Decisão

**Decidimos usar JWT com usuários locais (Opção 1) como estratégia de
autenticação e autorização para o workshop, com design explicitamente preparado
para migração para OAuth2/Keycloak ou Azure AD em produção.**

## Justificativa

A Opção 2 é a solução correta para produção, mas inviável no prazo e ambiente
do workshop. A Opção 3 viola a constituição. A Opção 1 entrega autenticação
JWT stateless, roles compatíveis com os perfis legados e demonstração local
completa. O design modular de `SecurityConfig` e `JwtTokenProvider` permite
substituir o emissor de token por um Authorization Server externo sem alterar os
`@PreAuthorize` nas controllers — aplicando Strangler Fig na camada de segurança.

## Consequências

### Positivas

- Demo local completa sem dependência de serviços externos.
- Roles `ROLE_ADMIN`, `ROLE_OPERATOR`, `ROLE_CONSULTANT`, `ROLE_AUDITOR`,
  `ROLE_SUPPORT` mapeados 1:1 para os perfis legados do Natural.
- `SecurityConfig` estruturado para ser substituído por Resource Server OIDC
  em produção alterando apenas a configuração, não os endpoints.
- CPF mascarado em todas as respostas de auditoria (REQ-020); nunca no JWT.

### Negativas

- Sem SSO Gov.br no workshop — mitigação: documentar como dívida técnica no
  backlog; ADR-005 atualizado quando integração Gov.br for priorizada.
- Revogação de token requer TTL curto (15 min) como controle compensatório —
  mitigação: `refresh_token` de 8 horas com endpoint `/api/v1/auth/refresh`.

### Riscos

- Chave de assinatura JWT em variável de ambiente pode vazar em logs.
  **Plano de contingência**: `JwtTokenProvider` carrega a chave via
  `@Value("${jwt.secret}")` sem log; `application.yml` não contém valor real
  (usa placeholder `${JWT_SECRET}`); produção injeta via Azure Key Vault
  conforme constituição Princípio IV.

## Referências

- source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
  (campo `COD-PERFIL` — ADM/OPR/CON/AUD/SUP)
- Constituição do projeto: `.specify/memory/constitution.md` Princípio IV
  (Secure by Default)
- Instrução relacionada: `.github/instructions/security.instructions.md`
- Requisitos EARS relacionados: REQ-007, REQ-020 (mascaramento CPF em auditoria)
- ADR relacionado: ADR-003 (arquitetura Monolito Modular — Spring Boot 3.3)
