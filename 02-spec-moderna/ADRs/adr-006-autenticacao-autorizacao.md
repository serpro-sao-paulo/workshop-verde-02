<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-006: Autenticação via Gov.br (OAuth2/OIDC) e autorização por papel com Spring Security

- **Status:** Accepted
- **Data:** 2026-06-10
- **Aprovadores:** Software Architect, Security Engineer, Enterprise Architect, Technical Lead
- **Resolve:** Como usuários (Operador, Auditor, Admin) se autenticam e o que cada papel pode fazer
- **REQs vinculados:** NFR-003 (OAuth2/JWT, sem CORS wildcard); apoia NFR-002 (mascaramento) e NFR-004 (auditoria)
- **ADRs vinculados:** ADR-004 (Modular Monolith — um único ponto de segurança)
- **Substitui:** —

---

## 1. Contexto

O SIFAP legado autenticava por terminal 3270 (sem OAuth2/SSO). O sistema novo é web, exposto a três perfis com privilégios distintos: **Operador SENARC** (cadastra/calcula), **Auditor/TCU** (só leitura de auditoria/relatórios) e **Administrador** (parâmetros/usuários). Manipula dados sensíveis (CPF, valores de benefício) sob LGPD e fiscalização (IN-TCU 63/2010).

O C4 L1/L2 já prevê **Gov.br como IdP externo**. É preciso decidir o mecanismo de autenticação e o modelo de autorização.

Restrições: Java 21 + Spring Boot 3.3 (Spring Security); greenfield (NFR-003); recursos Azure usam Managed Identity para auth serviço-a-serviço.

## 2. Opções Consideradas

### Opção A — Gov.br OIDC + JWT stateless + RBAC com Spring Security (escolhida)

- **Descrição:** Login federado via Gov.br (OAuth2/OIDC). O backend valida o JWT (resource server), mapeia claims para papéis (`OPERATOR`, `AUDITOR`, `ADMIN`) e aplica autorização por papel/método. CORS explícito; sem sessão no servidor.
- **Prós:**
  - SSO governamental padrão — sem gerenciar senhas; alinha NFR-003.
  - JWT stateless casa com o deploy único e réplicas do Modular Monolith.
  - RBAC simples cobre os 3 perfis reais sem over-engineering.
- **Contras:**
  - Dependência de disponibilidade do Gov.br.
  - Revogação de JWT exige expiração curta + refresh.
- **Risco:** Configuração incorreta de validação de token; mitigado por testes de segurança.
- **Esforço:** Medium.

### Opção B — Usuários/senhas locais + sessão no servidor

- **Descrição:** Tabela de usuários própria, senha com hash, sessão server-side.
- **Prós:** Sem dependência externa; controle total.
- **Contras:**
  - Reintroduz gestão de senhas (risco LGPD/OWASP) que o Gov.br elimina.
  - Sessão server-side complica escala horizontal.
  - Contraria a direção de SSO governamental.
- **Risco:** Vazamento de credenciais; superfície de ataque maior.
- **Esforço:** Medium, com mais risco de segurança.

### Opção C — ABAC/políticas finas desde o início (ex.: OPA)

- **Descrição:** Autorização baseada em atributos com motor de políticas externo.
- **Prós:** Políticas muito granulares e centralizadas.
- **Contras:**
  - Over-engineering para 3 papéis bem definidos.
  - Mais um componente para operar na janela do workshop.
- **Risco:** Complexidade sem benefício proporcional agora.
- **Esforço:** Higher.

## 3. Decisão

Adotamos a **Opção A**: autenticação federada **Gov.br (OAuth2/OIDC)**, backend como **resource server validando JWT**, e **autorização RBAC** (`OPERATOR`, `AUDITOR`, `ADMIN`) via Spring Security com regras por método nos controllers `api/`. CORS configurado explicitamente; auth serviço-a-serviço no Azure via Managed Identity.

## 4. Justificativa

Gov.br + JWT stateless + RBAC é o menor desenho que satisfaz NFR-003, elimina gestão de senhas (reduz risco LGPD/OWASP) e cobre exatamente os 3 perfis reais. ABAC seria over-engineering; senhas locais andariam na contramão do SSO governamental.

## 5. Consequências

### Positivas

- Sem senhas no SIFAP — menor superfície de ataque.
- Stateless escala com o Modular Monolith.
- Papéis mapeiam direto para Operador/Auditor/Admin do C4.

### Negativas

- Acoplamento à disponibilidade e ao contrato do Gov.br.
- Necessita estratégia de expiração/refresh de token.

### Riscos

- Indisponibilidade do IdP bloqueia login — considerar janela de manutenção.
- Má validação de token → acesso indevido; ver Validação.

## 6. Validação

- **Teste de autorização:** Auditor recebe 403 ao tentar `POST /beneficiaries`; Operador recebe 200.
- **Teste de token:** requisição sem JWT válido recebe 401; token expirado recebe 401.
- **CORS:** origem não autorizada é rejeitada (sem wildcard em produção · NFR-003).
- **Auditoria de acesso:** ações sensíveis geram entrada de auditoria (liga NFR-004).

---

<sub>↑ <a href="../bounded-contexts.md">bounded-contexts</a> · <a href="../SPECIFICATION.md">SPECIFICATION</a></sub>
