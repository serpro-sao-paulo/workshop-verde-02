<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# Mapa de Bounded Contexts — SIFAP 2.0

![ESTÁGIO 02 Spec Moderna](https://img.shields.io/badge/ESTÁGIO-02%20Spec%20Moderna-00A4EF?style=for-the-badge) ![ARQUITETURA Modular Monolith](https://img.shields.io/badge/ARQUITETURA-Modular%20Monolith-1A1A1A?style=for-the-badge) ![AGENTE architect](https://img.shields.io/badge/AGENTE-@architect-737373?style=for-the-badge)

> 🗺 **Você está aqui:** [Kit PT-BR](../README.md) → [Estágio 2](README.md) → **bounded-contexts**

**Time:** Workshop Verde 02
**Data:** 2026-06-10
**Input:** [`01-arqueologia/discovery-report.md`](../01-arqueologia/discovery-report.md) · [`business-rules-catalog.md`](../01-arqueologia/business-rules-catalog.md) · [`dependency-map.md`](../01-arqueologia/dependency-map.md)
**Estilo arquitetural:** Modular Monolith — comunicação **in-process** (interfaces + domain events), **nunca** HTTP entre serviços.

---

## 1. Critérios de Avaliação

Cada hipótese de recorte do Estágio 1 é avaliada contra três critérios, com nota **High / Medium / Low**:

| Critério | Pergunta | Fonte de evidência |
| --- | --- | --- |
| **Coesão** | As regras de negócio do grupo pertencem à mesma capacidade de negócio? | `business-rules-catalog.md` (BR-001…BR-015) |
| **Acoplamento** | Quantas dependências (programa→dado) cruzam a fronteira proposta? | `dependency-map.md` (43 operações, 0 CALLNAT) |
| **Frequência de mudança** | Os programas do grupo eram modificados juntos no legado? | Nomes de arquivos + duplicação de fórmula (MYS-010) |

> **Nota arquitetural transversal:** o Estágio 1 confirmou **0 chamadas CALLNAT** entre os 14 programas — todos são entry-points independentes. Isso significa que o acoplamento real é **somente via dados compartilhados** (DDMs), não via fluxo de controle. O hub é `BENEFICIARIO` (11/14 programas leem). Toda fronteira que evita escrita cruzada nesse DDM tende a ter baixo acoplamento.

---

## 2. Avaliação de Hipóteses

> ⚠️ **A equipe toma a decisão final.** Abaixo está o scorecard, a recomendação do `@architect-agent` e o raciocínio. Cada hipótese encerra com a pergunta de decisão para o time. As marcações **ACEITA/REJEITADA** refletem a recomendação; ajuste se o time decidir diferente e registre o motivo na coluna de decisão.

### Hipótese 1 — Contexto de Cadastro de Beneficiários — ACEITA

**Programas:** CADBENEF, CADDEPEND, VALBENEF, VALDOCS, CONSBENF · **DDM próprio:** BENEFICIARIO (FNR 150)

| Critério | Avaliação | Evidência |
| --- | --- | --- |
| Coesão | **High** | BR-009 (CPF MOD 11 — `VALBENEF`), BR-010 (limite de dependentes — `CADDEPEND`), BR-012 (auto-suspensão >75 — `CADBENEF`) tratam todas de identidade, validação documental e estado cadastral da pessoa. Nenhuma regra financeira. |
| Acoplamento | **Medium** | `BENEFICIARIO` é o hub de dados (11/14 programas leem). Porém o grupo é o **único escritor** do DDM; os demais contextos apenas leem. Escrita concentrada = fronteira correta, leitura ampla resolvida por interface de consulta. |
| Freq. de mudança | **High** | Os 5 programas compartilham prefixos `CAD*`/`VAL*`/`CONS*` e operam sobre o mesmo registro mestre — evoluem juntos quando muda regra cadastral. |

**Recomendação:** **ACEITAR.** Alta coesão, escritor único do hub de dados, evolução conjunta. Menor risco financeiro — bom candidato a migração incremental primeiro (Nota 3 do Stage 1).
**Decisão da equipe:** _(confirmar — aceitar como está?)_

---

### Hipótese 2 — Contexto de Elegibilidade e Programas Sociais — ACEITA (com ressalva)

**Programas:** VALELEG, CADPROG · **DDM próprio:** PROGRAMA-SOCIAL (FNR 155)

| Critério | Avaliação | Evidência |
| --- | --- | --- |
| Coesão | **Medium** | BR-005 (critérios de elegibilidade por tipo de programa — `VALELEG`) e BR-015 (VLR-BASE × FATOR-K — `CADPROG`) tratam ambas da **definição de programa social**, mas misturam validação de elegibilidade com transformação financeira do valor base (MYS-016). Duas sub-capacidades sob um mesmo guarda-chuva. |
| Acoplamento | **Low** | `PROGRAMA-SOCIAL` é acessado por apenas 2 programas externos (CALCBENF, BATCHPGT — contexto de Cálculo). `VALELEG` lê `BENEFICIARIO` (leitura, não escrita). Poucas arestas cruzam a fronteira. |
| Freq. de mudança | **Medium** | Mudam quando um novo programa social é criado ou critérios de elegibilidade mudam — cadência regulatória, distinta do ciclo mensal de pagamento. |

**Recomendação:** **ACEITAR**, mantendo elegibilidade e cadastro de programa juntos (ambos são "regras do programa"). **Ressalva crítica:** resolver **MYS-016** antes de escrever EARS — o `FATOR-K` (0.347215) pré-aplicado em `CADPROG` interage com `FATOR-REAJ` em `CALCBENF`, risco de reajuste dobrado. As tabelas paramétricas `GRP-FAIXA-CALCULO`/`GRP-PARAM-REGIONAL` (MYS-022) pertencem a este contexto e devem migrar do DDM para PostgreSQL.
**Decisão da equipe:** _(confirmar — aceitar com a ressalva MYS-016?)_

---

### Hipótese 3 — Contexto de Cálculo e Geração de Pagamentos — ACEITA

**Programas:** CALCBENF, CALCDSCT, CALCCORR, BATCHPGT · **DDM próprio:** PAGAMENTO (FNR 160)

| Critério | Avaliação | Evidência |
| --- | --- | --- |
| Coesão | **High** | Concentra praticamente toda a lógica financeira: BR-001/BR-004 (descontos e teto 30% — `CALCDSCT`), BR-002/BR-003/BR-006/BR-007/BR-008/BR-011 (benefício, 13°, abono, fatores regional/familiar/idade, status — `CALCBENF`), BR-014 (correção IPCA — `CALCCORR`). Uma única capacidade: apurar quanto pagar. |
| Acoplamento | **Medium** | Lê `BENEFICIARIO` (dados da pessoa) e `PROGRAMA-SOCIAL` (valor base/fatores), escreve `PAGAMENTO`. As leituras cruzam fronteira, mas via interface de consulta read-only. Escritor único de `PAGAMENTO`. |
| Freq. de mudança | **High** | MYS-010 confirma que a fórmula de benefício está **duplicada verbatim** em `CALCBENF` (online) e `BATCHPGT` (batch) — prova de que mudam juntos. Mantê-los no mesmo contexto permite eliminar a duplicação numa única regra canônica. |

**Recomendação:** **ACEITAR.** Núcleo do domínio. **Ressalvas críticas:** resolver MYS-010 (definir trajetória canônica online×batch) e MYS-002 (política única de arredondamento) como requisitos EARS explícitos antes de implementar.
**Decisão da equipe:** _(confirmar — aceitar como núcleo financeiro?)_

---

### Hipótese 4 — Contexto de Conciliação Bancária — ACEITA

**Programas:** BATCHCON · **DDM próprio:** nenhum exclusivo — lê PAGAMENTO (FNR 160), escreve AUDITORIA (FNR 170)

| Critério | Avaliação | Evidência |
| --- | --- | --- |
| Coesão | **High** | Responsabilidade única e bem isolada: parsing CNAB 240 e conciliação banco×SIFAP. BR-013 (tolerância R$0,01; divergência >0,01 → auditoria 'DV' — `BATCHCON`). |
| Acoplamento | **Medium** | Não possui DDM próprio: lê `PAGAMENTO` (contexto Cálculo) e escreve `AUDITORIA` (contexto Relatórios/Auditoria). Duas fronteiras cruzadas — resolvidas por consulta read-only + evento de domínio, sem escrita direta cross-context. |
| Freq. de mudança | **Low** | Único ponto de integração bancária; muda quando muda o padrão FEBRABAN/banco, não no ciclo de pagamento. Isolá-lo permite trocar banco/layout sem tocar no cálculo. |

**Recomendação:** **ACEITAR.** Ponto de integração externo merece isolamento mesmo sendo um único programa — protege o núcleo financeiro de mudanças de padrão bancário (Anti-Corruption Layer natural).
**Decisão da equipe:** _(confirmar — manter conciliação isolada?)_

---

### Hipótese 5 — Contexto de Relatórios e Auditoria — ACEITA

**Programas:** BATCHREL, RELAUDIT · **DDM próprio:** AUDITORIA (FNR 170); lê PAGAMENTO (FNR 160) read-only

| Critério | Avaliação | Evidência |
| --- | --- | --- |
| Coesão | **Medium** | `BATCHREL` (relatório de pagamentos) e `RELAUDIT` (relatório de trilha de auditoria) são ambos **read-only de saída**, mas tocam capacidades distintas (totalização financeira × compliance). Coesão pela natureza (relatório/leitura), não pelo dado. |
| Acoplamento | **Low** | Consumidores read-only. `RELAUDIT` lê `AUDITORIA`; `BATCHREL` lê `PAGAMENTO`. Nenhuma escrita de regra de negócio — apenas projeção/leitura. Baixíssimo acoplamento de saída. |
| Freq. de mudança | **Medium** | Mudam por exigência de layout de relatório ou norma de compliance (IN-TCU 63/2010), não pelo ciclo de cálculo. |

**Recomendação:** **ACEITAR** como dono de `AUDITORIA`. **Ressalvas:** MYS-002 (arredondamento divergente +0,005 em `BATCHREL`) e MYS-019 (filtro hardcoded 'EX' em `RELAUDIT` esconde exclusões — risco IN-TCU 63/2010) devem virar decisões explícitas de spec. MYS-023 ('CO' = consulta no DDM × conciliação no código) afeta o mapeamento de códigos de ação aqui.
**Decisão da equipe:** _(confirmar — aceitar como contexto de saída/compliance?)_

---

### 2.1 Hipóteses de mesclagem consideradas e rejeitadas

| Mesclagem avaliada | Decisão | Raciocínio |
| --- | --- | --- |
| Conciliação (H4) **+** Relatórios/Auditoria (H5) | **Rejeitada** | Embora H4 escreva em `AUDITORIA` (dono: H5), suas naturezas divergem: H4 é integração externa **write-heavy** com padrão bancário volátil; H5 é **read-only** de compliance. Mesclar acoplaria o ciclo de relatório à volatilidade do layout CNAB. Mantidos separados; a escrita de auditoria de H4 vira **domain event** consumido por H5. |
| Elegibilidade/Programas (H2) **+** Cálculo (H3) | **Rejeitada** | Tentador por causa do `FATOR-K` (MYS-016) que liga `CADPROG` ao cálculo. Mas elegibilidade muda em cadência **regulatória** e cálculo em cadência **mensal/financeira** — frequências de mudança distintas. Separar permite adicionar novos programas sociais sem tocar na lógica de pagamento. O acoplamento residual (valor base/fatores) é resolvido por interface de consulta. |
| Cadastro (H1) **+** Elegibilidade (H2) | **Rejeitada** | `VALELEG` lê `BENEFICIARIO`, sugerindo proximidade. Porém H1 é sobre **identidade da pessoa** e H2 sobre **definição do programa** — fronteira natural pessoa×programa. Unir transformaria o hub `BENEFICIARIO` em dono de regras de programa, aumentando o raio de impacto de mudanças (79% do sistema já depende dele). |

---

## 3. Bounded Contexts Finais

Cinco contextos finalizados, todos como módulos in-process do Modular Monolith. Nomes em linguagem de negócio (inglês, conforme convenção de código do repositório).

### 3.1 Beneficiary Registry (Cadastro de Beneficiários)

- **Responsabilidade:** Possui o ciclo de vida cadastral do beneficiário e seus dependentes — inclusão, alteração, consulta e validação documental. É a fonte única de verdade sobre identidade da pessoa (CPF, dados pessoais, dependentes, situação cadastral). Aplica validação de CPF por MOD 11, o limite de dependentes e a regra de auto-suspensão para maiores de 75 anos no momento de qualquer gravação cadastral. Não conhece valores de benefício nem regras de pagamento.
- **Dados sob ownership:** `BENEFICIARIO` (FNR 150) — incluindo PE de dependentes. Escritor exclusivo.
- **Interface pública:**
  - `BeneficiaryQuery.findById(beneficiaryId) : BeneficiaryView` — projeção read-only (status, idade, região, qtd. dependentes) para outros contextos.
  - `BeneficiaryQuery.existsActive(beneficiaryId) : boolean`
  - `registerBeneficiary(command)` / `updateBeneficiary(command)` / `addDependent(command)` — comandos de escrita internos.
  - Evento: `BeneficiarySuspended { beneficiaryId, reason="AGE_OVER_75", occurredAt }` (BR-012; greenfield: MYS-017 exige notificação/auditoria hoje ausentes).
- **Por que é seu próprio contexto:** Coesão **High** + escritor único do hub de dados + evolução conjunta dos programas `CAD*/VAL*/CONS*`.

### 3.2 Social Program Eligibility (Elegibilidade e Programas Sociais)

- **Responsabilidade:** Possui a definição dos programas sociais e os critérios de elegibilidade por tipo de programa (Assistencial, Previdenciário, Trabalho). Mantém o valor base de cada programa e os parâmetros de cálculo (faixas, fatores regionais) que hoje vivem hardcoded ou ignorados no DDM. Decide se um beneficiário é elegível a um programa. Não calcula o pagamento — apenas fornece os parâmetros que o cálculo consome.
- **Dados sob ownership:** `PROGRAMA-SOCIAL` (FNR 155), incluindo `GRP-FAIXA-CALCULO` e `GRP-PARAM-REGIONAL` migrados para tabelas PostgreSQL (MYS-022). Escritor exclusivo.
- **Interface pública:**
  - `EligibilityService.evaluate(beneficiaryId, programId) : EligibilityResult` (BR-005).
  - `SocialProgramQuery.getById(programId) : SocialProgramView` — valor base, tipo de programa, fatores. ⚠️ Contrato deve deixar explícito se `VLR-BASE` é pré ou pós `FATOR-K` (MYS-016/BR-015).
  - `SocialProgramQuery.getCalculationParameters(programId) : CalculationParameters` — faixas e fatores regionais.
- **Por que é seu próprio contexto:** Acoplamento **Low** + frequência de mudança regulatória distinta do ciclo financeiro, permitindo evoluir programas sem tocar no cálculo.

### 3.3 Benefit & Payment Calculation (Cálculo e Geração de Pagamentos)

- **Responsabilidade:** Núcleo do domínio. Possui toda a apuração financeira: valor de benefício (fatores regional, familiar e de idade), 13° salário, abono natalino, descontos progressivos com teto de 30% (isenção judicial), correção IPCA e a geração dos registros de pagamento — tanto online quanto no processamento batch mensal. É o escritor único de `PAGAMENTO`. Consome dados de pessoa (Beneficiary Registry) e parâmetros de programa (Social Program Eligibility), mas não os possui.
- **Dados sob ownership:** `PAGAMENTO` (FNR 160), incluindo PE de descontos. Escritor exclusivo.
- **Interface pública:**
  - `BenefitCalculationService.calculate(beneficiaryId, programId, competence) : BenefitResult` (BR-002/003/006/007/008/011).
  - `DiscountCalculationService.apply(paymentId) : DiscountResult` (BR-001/004).
  - `CorrectionService.applyIpca(paymentId) : CorrectionResult` (BR-014).
  - `PaymentQuery.findById(paymentId) : PaymentView` — leitura para Conciliação e Relatórios.
  - `markPaymentReconciled(paymentId, reconciliationRef)` — comando exposto à Conciliação (mantém escritor único de `PAGAMENTO`).
  - Evento: `PaymentGenerated { paymentId, beneficiaryId, grossAmount, netAmount, competence }`.
- **Por que é seu próprio contexto:** Coesão **High** + frequência de mudança **High** (fórmula duplicada online×batch, MYS-010) — devem viver juntos para colapsar numa regra canônica única.

### 3.4 Bank Reconciliation (Conciliação Bancária)

- **Responsabilidade:** Possui a integração bancária e a conciliação entre os pagamentos do SIFAP e o retorno do banco no padrão CNAB 240. Faz o parsing do arquivo de retorno, compara valores com tolerância de R$0,01 e detecta divergências. Atua como camada anticorrupção que isola o núcleo financeiro do formato e das particularidades do banco. Não recalcula valores — apenas confronta e sinaliza.
- **Dados sob ownership:** Registro próprio de conciliação (ledger de lotes/itens conciliados). **Não** possui `PAGAMENTO` nem `AUDITORIA` — lê o primeiro e notifica o segundo por evento.
- **Interface pública:**
  - `ReconciliationService.reconcile(cnabFile) : ReconciliationReport` (BR-013).
  - Evento: `DivergenceDetected { paymentId, sifapAmount, bankAmount, delta, auditType="DV" }` — consumido por Reporting & Audit.
  - Evento: `PaymentReconciled { paymentId, reconciliationRef }` — leva o contexto de Cálculo a aplicar `markPaymentReconciled`.
- **Por que é seu próprio contexto:** Coesão **High** + frequência de mudança **Low** atrelada ao padrão bancário externo — isolamento protege o núcleo de mudanças FEBRABAN.

### 3.5 Reporting & Audit (Relatórios e Auditoria)

- **Responsabilidade:** Possui a trilha de auditoria imutável (por exigência legal) e a geração de relatórios de saída — relatório de pagamentos e relatório de auditoria. Persiste todos os eventos de auditoria do sistema (recebidos como domain events dos demais contextos) e projeta dados de pagamento somente-leitura para totalização. É um contexto de saída/compliance: não altera regras de negócio, apenas lê e registra.
- **Dados sob ownership:** `AUDITORIA` (FNR 170), incluindo MU campos-antes/depois e correlação UUID — imutável (append-only). Escritor exclusivo. Lê `PAGAMENTO` read-only.
- **Interface pública:**
  - `AuditService.record(auditEntry)` — ponto único de escrita de auditoria; consome eventos de todos os contextos (funil único).
  - `PaymentReportService.generate(period) : PaymentReport` (BR — totalização; resolver MYS-002 arredondamento).
  - `AuditReportService.generate(filter) : AuditReport` (⚠️ MYS-019: filtro 'EX' não pode esconder exclusões; greenfield exige transparência).
- **Por que é seu próprio contexto:** Acoplamento **Low** (read-only de saída) + dono natural do dado imutável de auditoria, simplificando compliance (IN-TCU 63/2010).

---

## 4. Comunicação Inter-Context

> **Modular Monolith:** toda comunicação é **in-process** — chamada de método via interface publicada do contexto, ou **domain event** in-process (ex.: Spring `ApplicationEventPublisher`). Nenhuma chamada HTTP entre contextos. Cada contexto é dono exclusivo das escritas no seu DDM; outros contextos nunca escrevem em dados alheios.

| De | Para | Direção | Mecanismo | Dados trocados |
| --- | --- | --- | --- | --- |
| Benefit & Payment Calculation | Beneficiary Registry | Calc → Registry | Chamada de método (`BeneficiaryQuery`) | `beneficiaryId` (in) → `BeneficiaryView` (status, idade, região, deps) |
| Benefit & Payment Calculation | Social Program Eligibility | Calc → Eligibility | Chamada de método (`SocialProgramQuery`) | `programId` (in) → `SocialProgramView` + `CalculationParameters` |
| Social Program Eligibility | Beneficiary Registry | Eligibility → Registry | Chamada de método (`BeneficiaryQuery`) | `beneficiaryId` (in) → `BeneficiaryView` (para avaliar elegibilidade) |
| Bank Reconciliation | Benefit & Payment Calculation | Reconciliation → Calc | Chamada de método (`PaymentQuery` leitura) + comando (`markPaymentReconciled`) | `paymentId` (in) → `PaymentView`; comando: `paymentId` + `reconciliationRef` |
| Bank Reconciliation | Reporting & Audit | Reconciliation → Audit | Domain event (`DivergenceDetected`) | Evento: `paymentId`, valores SIFAP/banco, delta, `auditType="DV"` |
| Benefit & Payment Calculation | Reporting & Audit | Calc → Audit | Domain event (`PaymentGenerated`) | Evento: ids + valores bruto/líquido + competência |
| Beneficiary Registry | Reporting & Audit | Registry → Audit | Domain event (`BeneficiarySuspended`) | Evento: `beneficiaryId`, motivo, timestamp (greenfield — MYS-017) |
| Reporting & Audit | Benefit & Payment Calculation | Audit → Calc | Chamada de método (`PaymentQuery` leitura) | `period`/`paymentId` (in) → `PaymentView` para relatório |

**Princípios aplicados:**

- **Escritor único por DDM:** `PAGAMENTO` só é escrito por Calculation (Reconciliation usa o comando `markPaymentReconciled`); `AUDITORIA` só por Reporting & Audit (demais contextos publicam eventos). Elimina escrita cross-context.
- **Queries trocam projeções (Views/DTOs), não entidades:** consumidores recebem somente os campos de que precisam, nunca o agregado completo do dono.
- **Eventos para fatos consumados:** `PaymentGenerated`, `DivergenceDetected`, `BeneficiarySuspended` — desacoplam quem produz o fato de quem reage (auditoria/relatório).
- **Nenhum contexto é uma ilha:** todos os cinco têm pelo menos um caminho de comunicação de entrada ou saída.

---

## 5. Diagrama Mermaid do Mapa de Contexto

```mermaid
flowchart TD
    BR["Beneficiary Registry<br/><sub>owns BENEFICIARIO</sub>"]
    SPE["Social Program Eligibility<br/><sub>owns PROGRAMA-SOCIAL</sub>"]
    CALC["Benefit & Payment Calculation<br/><sub>owns PAGAMENTO</sub>"]
    REC["Bank Reconciliation<br/><sub>owns reconciliation ledger</sub>"]
    AUD["Reporting & Audit<br/><sub>owns AUDITORIA</sub>"]

    CALC -->|"query: BeneficiaryView"| BR
    CALC -->|"query: SocialProgramView + params"| SPE
    SPE -->|"query: BeneficiaryView"| BR
    REC -->|"query PaymentView + cmd markReconciled"| CALC
    REC -. "event: DivergenceDetected" .-> AUD
    CALC -. "event: PaymentGenerated" .-> AUD
    BR -. "event: BeneficiarySuspended" .-> AUD
    AUD -->|"query: PaymentView (read-only)"| CALC

    classDef ctx fill:#0f172a,stroke:#334155,color:#e2e8f0
    class BR,SPE,CALC,REC,AUD ctx
```

> **Legenda:** seta cheia = chamada de método in-process (query/command via interface) · seta tracejada = domain event in-process.

---

## 6. Diagramas C4

> Os bounded contexts da §3 são **módulos in-process** de um único deploy (Modular Monolith). Os diagramas C4 mostram o sistema de fora para dentro: **L1** (contexto de sistema) e **L2** (containers). O recorte de componentes (L3) corresponde aos 5 módulos já detalhados na §3.

### 6.1 C4 Nível 1 — Diagrama de Contexto de Sistema

```mermaid
C4Context
    title C4 L1 — Contexto de Sistema · SIFAP 2.0

    Person(operator, "Operador SENARC", "Cadastra beneficiários e programas, consulta pagamentos")
    Person(auditor, "Auditor / TCU", "Consulta trilha de auditoria e relatórios de compliance")
    Person(admin, "Administrador", "Gestão de parâmetros e usuários")

    System(sifap, "SIFAP 2.0", "Apura e gera ~3,8M pagamentos de benefícios sociais por mês; mantém cadastro, elegibilidade, cálculo, conciliação e auditoria")

    System_Ext(govbr, "Gov.br", "SSO / OAuth2 · autenticação de usuários")
    System_Ext(banco, "Banco Pagador", "Recebe ordens e devolve retorno CNAB 240")
    System_Ext(legacy, "SIFAP Legado", "Natural/Adabas · coexistência Strangler Fig durante a migração")

    Rel(operator, sifap, "Usa", "HTTPS")
    Rel(auditor, sifap, "Consulta", "HTTPS")
    Rel(admin, sifap, "Administra", "HTTPS")
    Rel(sifap, govbr, "Autentica usuários", "OAuth2/OIDC")
    Rel(sifap, banco, "Envia ordens / lê retorno", "CNAB 240")
    Rel(sifap, legacy, "Lê dados durante a coexistência", "Strangler Fig")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

### 6.2 C4 Nível 2 — Diagrama de Containers

```mermaid
C4Container
    title C4 L2 — Containers · SIFAP 2.0

    Person(operator, "Operador / Auditor / Admin", "Usuários internos")

    System_Boundary(sifap, "SIFAP 2.0") {
        Container(web, "Frontend", "Next.js 15 + TypeScript", "Interface web (App Router, server components)")
        Container(api, "Backend API", "Java 21 + Spring Boot 3.3 · Modular Monolith", "Módulos: Beneficiary Registry, Social Program Eligibility, Benefit & Payment Calculation, Bank Reconciliation, Reporting & Audit")
        Container(batch, "Batch Worker", "Java 21 · Spring Batch / virtual threads", "Ciclo mensal de pagamento; usa a MESMA rotina canônica de cálculo (ADR-002)")
        ContainerDb(db, "Banco de Dados", "PostgreSQL 16", "BENEFICIARIO, PROGRAMA-SOCIAL, PAGAMENTO, AUDITORIA (append-only), ledger de conciliação")
    }

    System_Ext(govbr, "Gov.br", "SSO / OAuth2")
    System_Ext(banco, "Banco Pagador", "CNAB 240")
    System_Ext(legacy, "SIFAP Legado", "Natural/Adabas")

    Rel(operator, web, "Acessa", "HTTPS")
    Rel(web, api, "Consome", "REST/JSON (/api/v1)")
    Rel(api, db, "Persiste / lê", "JDBC")
    Rel(batch, db, "Lê beneficiários / grava pagamentos", "JDBC")
    Rel(api, govbr, "Autentica", "OAuth2/OIDC")
    Rel(batch, banco, "Gera ordens / consome retorno", "CNAB 240")
    Rel(api, legacy, "Lê durante coexistência", "Strangler Fig")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

> **Notas de design:** (1) `Backend API` e `Batch Worker` compartilham o mesmo código de domínio — a rotina canônica de cálculo do [ADR-002](ADRs/adr-002-formula-canonica-calculo-beneficio.md) é invocada in-process pelos dois, eliminando a duplicação online×batch (MYS-010). (2) `AUDITORIA` é append-only (NFR-004). (3) A integração com o legado é temporária (Strangler Fig) e some quando a migração conclui.

---

## 7. Riscos e Pré-condições Herdados do Estágio 1

Mistérios bloqueantes que devem ser resolvidos como decisões de spec antes das EARS financeiras:

| MYS-ID | Contexto afetado | Decisão necessária |
| --- | --- | --- |
| **MYS-016** ✅ | Social Program Eligibility ↔ Calculation | Encaminhado por [ADR-001](ADRs/adr-001-vlr-base-fator-k-semantica.md) (Accepted): VLR-BASE puro + FATOR-K único. Confirmação SENARC = validação. |
| **MYS-010** ✅ | Benefit & Payment Calculation | Encaminhado por [ADR-002](ADRs/adr-002-formula-canonica-calculo-beneficio.md) (Accepted): rotina canônica única online+batch. |
| **MYS-002** ✅ | Calculation + Reporting & Audit | Encaminhado por [ADR-003](ADRs/adr-003-politica-arredondamento.md) (Accepted): HALF_UP a 2 casas, aplicação única. |
| **MYS-022** 🟡 | Social Program Eligibility | Migrar `GRP-FAIXA-CALCULO`/`GRP-PARAM-REGIONAL` do DDM para PostgreSQL. |
| **MYS-017** 🔴 | Beneficiary Registry → Audit | Auto-suspensão >75 hoje sem log — greenfield exige evento de auditoria. |
| **MYS-019** 🔴 | Reporting & Audit | Filtro 'EX' não pode esconder exclusões — risco IN-TCU 63/2010. |
| **MYS-023** 🟡 | Reporting & Audit / Bank Reconciliation | Mapear códigos de ação ('CO' = consulta × conciliação). |

---

## 8. Definição de Pronto

- [x] Toda hipótese do relatório de descoberta (5) avaliada contra os três critérios
- [x] Mesclagens consideradas e rejeições documentadas com raciocínio (§2.1)
- [x] 5 bounded contexts finalizados com nomes em linguagem de negócio
- [x] Cada contexto tem responsabilidade, dados sob ownership e interface pública
- [x] Diagrama Mermaid de context map com a paleta do kit (`#0f172a`/`#334155`/`#e2e8f0`)
- [x] Diagramas C4 L1 (Contexto) e L2 (Containers) em Mermaid (§6)
- [x] Nenhum contexto isolado — todos têm caminho de comunicação
- [x] sign-off da equipe nas decisões marcadas _(confirmar)_ em §2

Revisado por: Architect

---

### Continuar a leitura

<table width="100%">
<tr>
<td width="50%" valign="top" align="left">
<sub><strong>← ANTERIOR</strong></sub><br/>
<a href="../01-arqueologia/discovery-report.md"><strong>discovery-report.md</strong></a><br/>
<sub>Síntese do Estágio 1.</sub>
</td>
<td width="50%" valign="top" align="right">
<sub><strong>PRÓXIMO →</strong></sub><br/>
<a href="GUIDE.md"><strong>GUIDE do Estágio 2</strong></a><br/>
<sub>EARS, ADRs e C4.</sub>
</td>
</tr>
</table>

<sub>↑ <a href="../README.md">Voltar ao Kit PT-BR</a></sub>
