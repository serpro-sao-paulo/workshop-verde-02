<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# SPECIFICATION — SIFAP 2.0 (Sistema Moderno)

![ESTÁGIO 02 Spec Moderna](https://img.shields.io/badge/ESTÁGIO-02%20Spec%20Moderna-00A4EF?style=for-the-badge) ![NOTAÇÃO EARS](https://img.shields.io/badge/NOTAÇÃO-EARS-1A1A1A?style=for-the-badge) ![RASTREABILIDADE source_legacy](https://img.shields.io/badge/RASTREABILIDADE-source__legacy-737373?style=for-the-badge)

> 🗺 **Você está aqui:** [Kit PT-BR](../README.md) → [Estágio 2](README.md) → **SPECIFICATION**

**Time:** Workshop Verde 02
**Data:** 2026-06-10
**Inputs:** [`01-arqueologia/business-rules-catalog.md`](../01-arqueologia/business-rules-catalog.md) · [`02-spec-moderna/bounded-contexts.md`](bounded-contexts.md) · [`01-arqueologia/mysteries-found.md`](../01-arqueologia/mysteries-found.md)

---

## 0. Como ler esta spec

- Todo requisito carrega **`source_legacy:`** — obrigatório (CI rejeita PRs sem isso). Aponta para `.NSN`/`.ddm` ou `[GREENFIELD] + justificativa`.
- **Source Rule** cita a regra confirmada do catálogo do Estágio 1 que originou o requisito.
- Requisitos estão agrupados por **bounded context** (ver [bounded-contexts.md](bounded-contexts.md)).
- **Somente regras `confirmed` viram requisito.** Mistérios e regras `inferred` ficam em [§7 Open Questions](#7-open-questions-ainda-não-são-requisitos) — nunca como REQ.
- Cada requisito tem `acceptance:` testável em `Given/When/Then`.

> ⚠️ **Portão financeiro herdado do Estágio 2.** Os requisitos do contexto *Benefit & Payment Calculation* dependem da resolução de **MYS-016** (semântica do `VLR-BASE`/`FATOR-K`), **MYS-010** (fórmula canônica online×batch) e **MYS-002** (arredondamento). Onde um requisito toca uma área ainda em aberto, há uma nota `⛔ depende de:` ligando à [§7](#7-open-questions-ainda-não-são-requisitos). Esses pontos **não devem ser implementados** antes do ADR correspondente.

---

## 1. Bounded Context: Beneficiary Registry

> Dono de `BENEFICIARIO` (FNR 150). Identidade da pessoa, dependentes e estado cadastral.

### REQ-001: Validação de CPF por módulo 11 no cadastro de beneficiário

- **EARS Pattern:** Event-driven
- **Declaração:** Quando um beneficiário é cadastrado, o sistema deverá validar o CPF pelo algoritmo módulo 11 (dois dígitos verificadores) antes de persistir o registro.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CADBENEF.NSN#L109-L255`
- **Source Rule:** BR-002 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Beneficiary Registry
- **Critérios de Aceite:**
  - [ ] Given um CPF com dígitos verificadores inválidos, when o cadastro é submetido, then o sistema rejeita com erro de validação e não persiste o beneficiário.
  - [ ] Given um CPF válido por módulo 11, when o cadastro é submetido, then o beneficiário é persistido.
  - [ ] Given um CPF já existente, when o cadastro é submetido, then o sistema rejeita por duplicidade.

### REQ-002: Bloqueio de inclusão de dependente para beneficiário inativo

- **EARS Pattern:** Unwanted behavior
- **Declaração:** Se o beneficiário titular estiver com status 'C' (cancelado) ou 'D' (desligado), então o sistema não deverá permitir a inclusão de novos dependentes.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L44-L48`
- **Source Rule:** BR-004 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Beneficiary Registry
- **Critérios de Aceite:**
  - [ ] Given um titular com status 'C', when uma inclusão de dependente é submetida, then o sistema rejeita a inclusão.
  - [ ] Given um titular com status 'A' (ativo), when uma inclusão de dependente é submetida, then a inclusão é aceita (se as demais regras permitirem).

### REQ-003: Unicidade de CPF de dependente dentro do mesmo titular

- **EARS Pattern:** Unwanted behavior
- **Declaração:** Se um CPF de dependente já existir entre os dependentes do mesmo beneficiário titular, então o sistema não deverá permitir a inclusão duplicada.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L65-L75`
- **Source Rule:** BR-005 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Beneficiary Registry
- **Critérios de Aceite:**
  - [ ] Given um titular que já possui um dependente com CPF X, when outra inclusão com CPF X é submetida, then o sistema rejeita por duplicidade.
  - [ ] Given um titular sem o CPF X entre os dependentes, when a inclusão com CPF X é submetida, then a inclusão é aceita.

### REQ-004: Limite máximo de 5 dependentes por titular

- **EARS Pattern:** Unwanted behavior
- **Declaração:** Se o beneficiário titular já possuir 5 dependentes, então o sistema não deverá permitir a inclusão de um sexto dependente.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L37-L41`
- **Source Rule:** BR-006 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Beneficiary Registry
- **Critérios de Aceite:**
  - [ ] Given um titular com 5 dependentes, when uma nova inclusão é submetida, then o sistema rejeita por limite atingido.
  - [ ] Given um titular com 4 dependentes, when uma nova inclusão é submetida, then a inclusão é aceita.
- **Nota:** O DDM suporta até 10 ocorrências, mas a regra de negócio limita a 5 (divergência registrada no Estágio 1). Limite de domínio prevalece sobre capacidade física.

### REQ-005: Auto-suspensão de beneficiário com mais de 75 anos

- **EARS Pattern:** Complex (state + event)
- **Declaração:** Enquanto a idade calculada do beneficiário for maior que 75 anos, quando o registro for incluído ou alterado, o sistema deverá forçar o status para 'S' (aposentado especial).
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CADBENEF.NSN#L170-L175`
- **Source Rule:** BR-015 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Beneficiary Registry
- **Critérios de Aceite:**
  - [ ] Given um beneficiário com 76 anos, when o cadastro é salvo, then o status persistido é 'S'.
  - [ ] Given um beneficiário com 70 anos, when o cadastro é salvo, then o status não é alterado para 'S' por esta regra.
  - [ ] Given a auto-suspensão aplicada, when o registro é salvo, then um evento `BeneficiarySuspended` é publicado para auditoria.
- **⛔ depende de:** [OQ-017](#oq-017-mys-017--auto-suspensão-75-sem-rastro) — hoje a suspensão ocorre sem log/notificação; o critério de evento de auditoria é greenfield e precisa de decisão.

---

## 2. Bounded Context: Social Program Eligibility

> Dono de `PROGRAMA-SOCIAL` (FNR 155). Definição de programas e elegibilidade.

### REQ-006: Unicidade de código de programa social

- **EARS Pattern:** Unwanted behavior
- **Declaração:** Se já existir um programa social com o mesmo código, então o sistema não deverá permitir a inclusão de um programa duplicado.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CADPROG.NSN#L72-L76`
- **Source Rule:** BR-007 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Social Program Eligibility
- **Critérios de Aceite:**
  - [ ] Given um código de programa X já cadastrado, when um novo programa com código X é submetido, then o sistema rejeita por duplicidade.
  - [ ] Given um código de programa Y inexistente, when um programa com código Y é submetido, then a inclusão é aceita.
- **Nota:** O cálculo do valor base do programa (`VLR-BASE × FATOR-K`) **não** é especificado aqui — está bloqueado por [OQ-016](#oq-016-mys-016--vlr-base-e-fator-k-risco-de-reajuste-dobrado).

---

## 3. Bounded Context: Benefit & Payment Calculation

> Dono de `PAGAMENTO` (FNR 160). Núcleo financeiro: apuração de benefício, descontos, correção e geração de pagamentos.

### REQ-007: Teto de 30% para descontos não judiciais

- **EARS Pattern:** Unwanted behavior
- **Declaração:** O sistema não deverá permitir que o total de descontos não judiciais (tipo ≠ 'J') exceda 30% do valor bruto do pagamento; descontos judiciais (tipo 'J') não estão sujeitos a esse teto.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148`
- **Source Rule:** BR-001 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Benefit & Payment Calculation
- **Critérios de Aceite:**
  - [ ] Given descontos não judiciais somando 35% do bruto, when o cálculo é executado, then o total é truncado para 30%.
  - [ ] Given um desconto judicial de 50% do bruto, when o cálculo é executado, then o desconto é aplicado integralmente.
  - [ ] Given judicial 20% + não judicial 25%, when o cálculo é executado, then o teto de 30% incide apenas sobre a parcela não judicial.
- **⛔ depende de:** [OQ-014](#oq-014-mys-014--prioridade-e-ordem-de-descontos) — a ordem de aplicação entre múltiplos descontos é ambígua no legado.

### REQ-008: Faixas progressivas de contribuição social

- **EARS Pattern:** Event-driven
- **Declaração:** Quando o desconto de contribuição social é calculado, o sistema deverá aplicar a alíquota da faixa correspondente ao valor bruto (3% até R$500, 5% até R$1.000, 7% até R$2.000, 9% acima).
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L45-L53`
- **Source Rule:** BR-003 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Benefit & Payment Calculation
- **Critérios de Aceite:**
  - [ ] Given um valor bruto de R$400, when a contribuição é calculada, then a alíquota aplicada é 3%.
  - [ ] Given um valor bruto de R$1.500, when a contribuição é calculada, then a alíquota aplicada é 7%.
  - [ ] Given um valor bruto de R$3.000, when a contribuição é calculada, then a alíquota aplicada é 9%.

### REQ-009: Vigência de desconto por data fim

- **EARS Pattern:** Unwanted behavior
- **Declaração:** Se a data fim de vigência de um desconto for anterior à data corrente (e diferente de 0/indeterminado), então o sistema não deverá aplicar esse desconto no cálculo.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L107-L120`
- **Source Rule:** BR-008 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Benefit & Payment Calculation
- **Critérios de Aceite:**
  - [ ] Given um desconto com data fim no passado, when o cálculo é executado, then o desconto é ignorado.
  - [ ] Given um desconto com data fim 0 (indeterminado), when o cálculo é executado, then o desconto é aplicado.
  - [ ] Given um desconto com data fim futura, when o cálculo é executado, then o desconto é aplicado.

### REQ-010: Cálculo de 13º salário exclusivo em dezembro

- **EARS Pattern:** Event-driven
- **Declaração:** Quando a competência do pagamento for dezembro (mês = 12), o sistema deverá calcular o 13º salário como base × fator regional × fator idade.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L243-L260`
- **Source Rule:** BR-009 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Benefit & Payment Calculation
- **Critérios de Aceite:**
  - [ ] Given competência 202612, when o benefício é calculado, then o 13º é incluído no pagamento.
  - [ ] Given competência 202606, when o benefício é calculado, then o 13º não é incluído.
- **⛔ depende de:** [OQ-002](#oq-002-mys-002--arredondamento-vs-truncamento) e [OQ-010](#oq-010-mys-010--fórmula-duplicada-online--batch).

### REQ-011: Abono natalino de 15% para programas assistenciais em dezembro

- **EARS Pattern:** Complex (state + event)
- **Declaração:** Enquanto o programa for do tipo 'A' (Assistencial), quando a competência for dezembro, o sistema deverá adicionar abono natalino de 15% sobre o valor do benefício.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L254-L260`
- **Source Rule:** BR-010 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Benefit & Payment Calculation
- **Critérios de Aceite:**
  - [ ] Given programa tipo 'A' e competência dezembro, when o benefício é calculado, then o abono de 15% é adicionado.
  - [ ] Given programa tipo 'P' (Previdenciário) e competência dezembro, when o benefício é calculado, then o abono não é adicionado.
  - [ ] Given programa tipo 'A' e competência junho, when o benefício é calculado, then o abono não é adicionado.

### REQ-012: Fator regional por estado no cálculo do benefício

- **EARS Pattern:** Event-driven
- **Declaração:** Quando o benefício é calculado, o sistema deverá multiplicar o valor base pelo fator regional (1,0000–1,4000) correspondente ao código de região do beneficiário.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L55-L82`
- **Source Rule:** BR-011 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Benefit & Payment Calculation
- **Critérios de Aceite:**
  - [ ] Given um beneficiário da região Nordeste, when o benefício é calculado, then o fator regional correspondente é aplicado ao valor base.
  - [ ] Given dois beneficiários idênticos em regiões diferentes, when o benefício é calculado, then os valores diferem apenas pelo fator regional.
- **⛔ depende de:** [OQ-022](#oq-022-mys-022--tabelas-paramétricas-do-ddm-ignoradas) (origem dos fatores: hardcode × tabela) e [OQ-016](#oq-016-mys-016--vlr-base-e-fator-k-risco-de-reajuste-dobrado) (semântica do valor base). A região 99 está em [OQ-018](#oq-018-bypass-da-região-99).

### REQ-013: Fator idade no cálculo do benefício

- **EARS Pattern:** Event-driven
- **Declaração:** Quando o benefício é calculado, o sistema deverá multiplicar o valor base pelo fator idade (1,1500 para ≥65 anos; progressivamente menor até 1,0000 para faixas inferiores).
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L204-L220`
- **Source Rule:** BR-012 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Benefit & Payment Calculation
- **Critérios de Aceite:**
  - [ ] Given um beneficiário de 66 anos, when o benefício é calculado, then o fator idade aplicado é 1,1500.
  - [ ] Given um beneficiário de 40 anos, when o benefício é calculado, then o fator idade aplicado é 1,0000.

### REQ-014: Fator familiar progressivo por dependente

- **EARS Pattern:** Optional
- **Declaração:** Onde o beneficiário possuir dependentes (até o limite de 5), o sistema deverá aplicar o fator familiar progressivo ao valor base do benefício.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L190-L198`
- **Source Rule:** BR-013 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Benefit & Payment Calculation
- **Critérios de Aceite:**
  - [ ] Given um beneficiário sem dependentes, when o benefício é calculado, then o fator familiar é 1,0.
  - [ ] Given um beneficiário com 2 dependentes, when o benefício é calculado, then o fator familiar progressivo correspondente é aplicado.

### REQ-015: Corte de elegibilidade no ciclo de pagamento mensal

- **EARS Pattern:** Event-driven
- **Declaração:** Quando o ciclo de pagamento mensal é gerado no 1º dia útil, o sistema deverá incluir apenas beneficiários que estavam com status 'A' (ativo) na data de corte.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/BATCHPGT.NSN#L157-L175`
- **Source Rule:** BR-014 ([business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Benefit & Payment Calculation
- **Critérios de Aceite:**
  - [ ] Given 10 beneficiários ativos e 2 suspensos na data de corte, when o ciclo é gerado, then 10 pagamentos são criados.
  - [ ] Given um beneficiário que ficou ativo após a data de corte, when o ciclo é gerado, then ele não entra no ciclo do mês.
- **⛔ depende de:** [OQ-010](#oq-010-mys-010--fórmula-duplicada-online--batch) — a fórmula usada no batch deve ser a mesma do online.

---

## 4. Bounded Context: Bank Reconciliation

> Conciliação CNAB 240 entre SIFAP e banco. Sem requisito derivado de regra **confirmed** no catálogo atual.

> ⚠️ **Lacuna de rastreabilidade.** A regra de tolerância de R$0,01 da conciliação (citada no discovery-report como BR-013/`BATCHCON`) **não está confirmada** na tabela populada de [business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md). Por isso **nenhum REQ é escrito aqui** — o programa `BATCHCON` ainda não foi extraído com `Programa Fonte`. Ver [OQ-BC](#oq-bc-conciliação-bancária-sem-regra-confirmada).

---

## 5. Bounded Context: Reporting & Audit

> Dono de `AUDITORIA` (FNR 170). Relatórios de saída e trilha de auditoria imutável.

### REQ-016: Geração de relatório totalizador pós-processamento

- **EARS Pattern:** Ubiquitous
- **Declaração:** O sistema deverá gerar relatórios totalizadores pós-processamento ao final do ciclo batch mensal.
- **source_legacy:** `01-arqueologia/legado-sifap/natural-programs/BATCHREL.NSN#L1-L10`
- **Source Rule:** REQ-BATCHREL-001 (regra `Confirmed`, corresponde ao Manual Técnico §3.5.2 — [business-rules-catalog.md](../01-arqueologia/business-rules-catalog.md))
- **Bounded Context:** Reporting & Audit
- **Critérios de Aceite:**
  - [ ] Given um ciclo batch concluído, when o processamento termina, then um relatório totalizador é gerado.
  - [ ] Given o relatório gerado, when os totais são conferidos, then a soma por macrorregião e o total geral são apresentados.
- **⛔ depende de:** [OQ-002](#oq-002-mys-002--arredondamento-vs-truncamento) — `BATCHREL` usa arredondamento +0,005 divergente do truncamento do cálculo.

---

## 6. Atributos de Qualidade (NFRs)

> NFRs não são regras de negócio do legado, mas restrições de plataforma. Marcados como greenfield.

| ID | Requisito não funcional | source_legacy |
| --- | --- | --- |
| NFR-001 | Toda consulta SQL deve usar JPA/JPQL — sem concatenação de strings (OWASP A03). | `[GREENFIELD] segurança de plataforma; terminal 3270 não tinha SQL injection.` |
| NFR-002 | Dados sensíveis (CPF, valores de benefício) devem ser mascarados em logs. | `[GREENFIELD] LGPD; legado registrava em SYSOUT mainframe sem mascaramento.` |
| NFR-003 | Autenticação via OAuth2/JWT; sem CORS wildcard em produção. | `[GREENFIELD] OAuth2 não existia em terminal 3270.` ([ADR-006](ADRs/adr-006-autenticacao-autorizacao.md)) |
| NFR-004 | Registros de `AUDITORIA` são append-only (proibido UPDATE/DELETE). | `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm` |

---

## 7. Open Questions (Ainda NÃO são requisitos)

> Mistérios `blocks-stage-2` e regras ambíguas. **Não viram REQ** até serem resolvidos (idealmente via ADR). Fonte: [mysteries-found.md](../01-arqueologia/mysteries-found.md).

### OQ-016: MYS-016 — VLR-BASE e FATOR-K (risco de reajuste dobrado)

- **Bloqueia:** REQ-006 (cálculo do valor base), REQ-012 (fator regional sobre o valor base).
- **Pergunta:** O `VLR-BASE` gravado em `PROGRAMA-SOCIAL` já está multiplicado por `FATOR-K = 1 + (FATOR-REAJ × 0.347215)`, ou é o valor puro? Se o cálculo reaplicar o reajuste, o valor dobra.
- **Info necessária:** Confirmação da SENARC sobre o valor real armazenado no DDM. Origem: `CADPROG.NSN#L95`.
- **Encaminhamento:** [ADR-001](ADRs/adr-001-vlr-base-fator-k-semantica.md) (Accepted — modelo-alvo: VLR-BASE puro + FATOR-K único; premissa pós-ajuste; confirmação SENARC é validação, não bloqueio).

### OQ-010: MYS-010 — Fórmula duplicada online × batch

- **Bloqueia:** REQ-010, REQ-015 (e demais cálculos de benefício).
- **Pergunta:** Qual trajetória é canônica? A fórmula está duplicada verbatim em `CALCBENF` (online) e `BATCHPGT` (batch).
- **Info necessária:** Decisão de equipe por uma rotina canônica única + recuperação do código completo (depende de OQ-011).
- **Encaminhamento:** [ADR-002](ADRs/adr-002-formula-canonica-calculo-beneficio.md) (Accepted — rotina canônica única; valida contra OQ-011).

### OQ-002: MYS-002 — Arredondamento vs. truncamento

- **Bloqueia:** REQ-010, REQ-016 (totalizadores).
- **Pergunta:** Política única de arredondamento — `BATCHREL` soma +0,005; cálculo trunca. Os totais divergem.
- **Info necessária:** Definição de uma política única como requisito EARS explícito.
- **Encaminhamento:** [ADR-003](ADRs/adr-003-politica-arredondamento.md) (Accepted — HALF_UP a 2 casas; validação contra amostra de produção como passo pós-decisão).

### OQ-011: MYS-011 — Seções "Lines Omitted" no código-fonte

- **Bloqueia:** Validação end-to-end de OQ-010 e dos cálculos.
- **Pergunta:** 52+ trechos omitidos em `BATCHPGT`, `CALCBENF`, `BATCHREL` impedem extrair a fórmula completa.
- **Info necessária:** Recuperar o código-fonte completo antes de fechar os REQs financeiros.

### OQ-014: MYS-014 — Prioridade e ordem de descontos

- **Bloqueia:** REQ-007 (ordem de aplicação do teto entre múltiplos descontos).
- **Pergunta:** Com judicial (sem teto) + sindical (com teto), qual a ordem de aplicação e quando o teto de 30% incide?
- **Info necessária:** Regra de ordenação confirmada com a área de negócio.

### OQ-017: MYS-017 — Auto-suspensão >75 sem rastro

- **Relacionada a:** REQ-005 (critério de evento de auditoria).
- **Pergunta:** A auto-suspensão de maiores de 75 anos ocorre hoje sem log, notificação ou auditoria. É intencional? Deve gerar evento/notificação no sistema novo?
- **Info necessária:** Confirmação da SENARC sobre a regra e decisão greenfield de auditoria.

### OQ-018: Bypass da região 99

- **Relacionada a:** REQ-012 (fator regional).
- **Pergunta:** Código de região 99 faz bypass total das verificações (adicionado em 2013 sem justificativa). Beneficiários "diplomáticos" sem verificação?
- **Info necessária:** Base legal/decisão de negócio antes de reimplementar o comportamento.

### OQ-019: MYS-019 — Filtro 'EX' esconde exclusões na auditoria

- **Relacionada a:** Reporting & Audit (relatório de auditoria).
- **Pergunta:** `RELAUDIT` filtra hardcoded 'EX', tornando exclusões invisíveis no relatório — risco IN-TCU 63/2010.
- **Info necessária:** Decisão jurídica/compliance; greenfield exige transparência.

### OQ-022: MYS-022 — Tabelas paramétricas do DDM ignoradas

- **Relacionada a:** REQ-012 (origem dos fatores regionais).
- **Pergunta:** `GRP-FAIXA-CALCULO`/`GRP-PARAM-REGIONAL` existem no DDM mas nunca foram usadas (valores hardcoded). Migrar para PostgreSQL ou manter hardcode?
- **Info necessária:** Decisão de arquitetura sobre parametrização.

### OQ-023: MYS-023 — Vocabulário ambíguo de códigos de ação

- **Relacionada a:** Reporting & Audit / Bank Reconciliation.
- **Pergunta:** 'CO' = CONSULTA no DDM, mas = CONCILIAÇÃO no código.
- **Info necessária:** Mapeamento correto dos códigos de ação na migração.

### OQ-BC: Conciliação Bancária sem regra confirmada

- **Relacionada a:** §4 Bank Reconciliation.
- **Pergunta:** A tolerância de R$0,01 da conciliação CNAB 240 (`BATCHCON`) não está extraída como regra `confirmed` no catálogo; falta `Programa Fonte`.
- **Info necessária:** Extrair `BATCHCON.NSN` no Estágio 1 antes de escrever REQs deste contexto.

---

## 8. Matriz de Rastreabilidade

| REQ-ID | EARS Pattern | source_legacy | Source Rule | Source File | Bounded Context |
| --- | --- | --- | --- | --- | --- |
| REQ-001 | Event-driven | `CADBENEF.NSN#L109-L255` | BR-002 | CADBENEF.NSN | Beneficiary Registry |
| REQ-002 | Unwanted | `CADDEPEND.NSN#L44-L48` | BR-004 | CADDEPEND.NSN | Beneficiary Registry |
| REQ-003 | Unwanted | `CADDEPEND.NSN#L65-L75` | BR-005 | CADDEPEND.NSN | Beneficiary Registry |
| REQ-004 | Unwanted | `CADDEPEND.NSN#L37-L41` | BR-006 | CADDEPEND.NSN | Beneficiary Registry |
| REQ-005 | Complex | `CADBENEF.NSN#L170-L175` | BR-015 | CADBENEF.NSN | Beneficiary Registry |
| REQ-006 | Unwanted | `CADPROG.NSN#L72-L76` | BR-007 | CADPROG.NSN | Social Program Eligibility |
| REQ-007 | Unwanted | `CALCDSCT.NSN#L142-L148` | BR-001 | CALCDSCT.NSN | Benefit & Payment Calculation |
| REQ-008 | Event-driven | `CALCDSCT.NSN#L45-L53` | BR-003 | CALCDSCT.NSN | Benefit & Payment Calculation |
| REQ-009 | Unwanted | `CALCDSCT.NSN#L107-L120` | BR-008 | CALCDSCT.NSN | Benefit & Payment Calculation |
| REQ-010 | Event-driven | `CALCBENF.NSN#L243-L260` | BR-009 | CALCBENF.NSN | Benefit & Payment Calculation |
| REQ-011 | Complex | `CALCBENF.NSN#L254-L260` | BR-010 | CALCBENF.NSN | Benefit & Payment Calculation |
| REQ-012 | Event-driven | `CALCBENF.NSN#L55-L82` | BR-011 | CALCBENF.NSN | Benefit & Payment Calculation |
| REQ-013 | Event-driven | `CALCBENF.NSN#L204-L220` | BR-012 | CALCBENF.NSN | Benefit & Payment Calculation |
| REQ-014 | Optional | `CALCBENF.NSN#L190-L198` | BR-013 | CALCBENF.NSN | Benefit & Payment Calculation |
| REQ-015 | Event-driven | `BATCHPGT.NSN#L157-L175` | BR-014 | BATCHPGT.NSN | Benefit & Payment Calculation |
| REQ-016 | Ubiquitous | `BATCHREL.NSN#L1-L10` | REQ-BATCHREL-001 | BATCHREL.NSN | Reporting & Audit |

---

## 9. Definição de Pronto

- [x] ≥10 requisitos EARS com REQ-IDs únicos (16 REQs)
- [x] Todo requisito tem `source_legacy:` (`.NSN`/`.ddm` ou `[GREENFIELD]`)
- [x] Todo requisito cita regra-fonte e arquivo legado
- [x] Todo requisito tem ≥2 critérios de aceitação testáveis
- [x] Requisitos agrupados por bounded context
- [x] Mistérios apenas em Open Questions, nunca como requisito
- [x] Matriz de rastreabilidade conecta REQ → regra-fonte
- [x] **Resolvido:** OQ-016, OQ-010, OQ-002 encaminhados com decisão em [ADR-001](ADRs/adr-001-vlr-base-fator-k-semantica.md), [ADR-002](ADRs/adr-002-formula-canonica-calculo-beneficio.md), [ADR-003](ADRs/adr-003-politica-arredondamento.md) (todos Accepted; ADR-001/003 com validação externa como passo pós-decisão, não bloqueante)
- [ ] **Pendente:** sign-off do Product Owner no escopo (Passagem #2)

---

### Continuar a leitura

<table width="100%">
<tr>
<td width="50%" valign="top" align="left">
<sub><strong>← ANTERIOR</strong></sub><br/>
<a href="bounded-contexts.md"><strong>bounded-contexts.md</strong></a><br/>
<sub>Mapa de contextos.</sub>
</td>
<td width="50%" valign="top" align="right">
<sub><strong>PRÓXIMO →</strong></sub><br/>
<a href="GUIDE.md"><strong>GUIDE do Estágio 2</strong></a><br/>
<sub>ADRs e C4.</sub>
</td>
</tr>
</table>

<sub>↑ <a href="../README.md">Voltar ao Kit PT-BR</a></sub>
