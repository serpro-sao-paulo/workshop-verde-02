<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-005: Estratégia de migração de dados Adabas → PostgreSQL (Strangler Fig + expand-contract)

- **Status:** Accepted
- **Data:** 2026-06-10
- **Aprovadores:** Software Architect, Enterprise Architect, Technical Lead, DBA
- **Resolve:** Como os ~4,2M beneficiários / ~180M pagamentos legados coexistem e migram para o modelo novo
- **REQs vinculados:** REQ-001–016 (todos dependem do modelo de dados-alvo); reforça [ADR-001](adr-001-vlr-base-fator-k-semantica.md) (backfill do VLR-BASE)
- **ADRs vinculados:** ADR-004 (Modular Monolith · Strangler Fig), ADR-001 (backfill FATOR-K)
- **Substitui:** —

---

## 1. Contexto

O legado tem **~4,2M registros de BENEFICIARIO** e **~180M de PAGAMENTO sem purge desde 1998**, além de estruturas Adabas não-relacionais (PE = grupos periódicos, MU = campos multivalorados) e tabelas paramétricas ignoradas no DDM `PROGRAMA-SOCIAL` (MYS-022). A migração não pode ter downtime do ciclo mensal de pagamento e precisa preservar a auditoria imutável por exigência legal.

Dois fatores complicam: (1) o backfill do `VLR-BASE` depende da semântica do FATOR-K (ADR-001); (2) o volume de PAGAMENTO exige estratégia de retenção/archival antes de migrar tudo.

Restrições: PostgreSQL 16; mapeamento Adabas→JPA (PE → `@OneToMany`/embedded, MU → `@ElementCollection`/JSONB); coexistência via Strangler Fig (ADR-004).

## 2. Opções Consideradas

### Opção A — Strangler Fig + expand-contract incremental por contexto (escolhida)

- **Descrição:** Migra um bounded context por vez (começando por Beneficiary — menor risco financeiro). Fase **expand**: novo schema convive com leitura do legado; fase **contract**: legado some quando o contexto novo assume. PAGAMENTO histórico vai para tabela particionada/arquivada; só o ativo migra primeiro.
- **Prós:**
  - Sem big-bang — cada contexto valida antes do próximo (0 CALLNAT favorece isso).
  - Rollback por contexto é viável; risco financeiro isolado.
  - Permite backfill calibrado do VLR-BASE (ADR-001) durante o expand.
- **Contras:**
  - Janela de coexistência exige sincronização de dados (dupla escrita ou CDC de leitura).
  - Mais etapas de migração para orquestrar.
- **Risco:** Drift entre legado e novo durante a coexistência; mitigado por reconciliação.
- **Esforço:** Medium.

### Opção B — Big-bang (ETL único, corte total)

- **Descrição:** Migrar tudo num único corte com janela de downtime.
- **Prós:** Sem período de coexistência; modelo único desde o dia 1.
- **Contras:**
  - Downtime do ciclo de pagamento é inaceitável.
  - 180M registros num único ETL = risco e janela enormes.
  - Rollback significa reverter tudo.
- **Risco:** Falha no corte para 3,8M beneficiários de uma vez.
- **Esforço:** Higher (e arriscado).

### Opção C — CDC contínuo Adabas→Postgres (replicação permanente)

- **Descrição:** Ferramenta de Change Data Capture replica o Adabas para o Postgres em tempo real; o legado continua dirigindo escritas.
- **Prós:** Superfície Postgres unificada sem reescrever escritas de imediato.
- **Contras:**
  - O legado continua sendo a fonte da verdade — não moderniza, só espelha.
  - Tooling CDC para Adabas é caro e pode não casar com a semântica PE/MU.
- **Risco:** Investimento alto sem aposentar o legado.
- **Esforço:** Higher.

## 3. Decisão

Adotamos a **Opção A — Strangler Fig + expand-contract incremental**, migrando **um bounded context por vez** na ordem de risco crescente (Beneficiary → Program → Payment → Reconciliation → Audit). PAGAMENTO histórico (pré-migração) vai para tabelas particionadas por competência com política de archival; o backfill do VLR-BASE segue o ADR-001.

## 4. Justificativa

A arquitetura de entry-points independentes (0 CALLNAT) torna a migração incremental natural e de baixo risco. Expand-contract evita downtime e permite validar cada contexto isoladamente — crítico num sistema que paga benefício social mensal. É a única opção que efetivamente aposenta o legado sem corte de risco único.

## 5. Consequências

### Positivas

- Migração sem downtime; rollback por contexto.
- Beneficiary primeiro = aprendizado com baixo risco financeiro.
- Mapeamento PE/MU definido por contexto, não tudo de uma vez.

### Negativas

- Período de coexistência exige sincronização e reconciliação de dados.
- Particionamento/archival de 180M registros é trabalho de DBA dedicado.

### Riscos

- Drift legado×novo na coexistência — ver Validação.
- Semântica errada do VLR-BASE corromperia o backfill (acoplado ao ADR-001).

## 6. Validação

- **Reconciliação por contexto:** contagem e soma de controle (ex.: total de benefício por competência) batem entre legado e Postgres antes do contract.
- **Teste de mapeamento PE/MU:** dependentes (PE) e campos multivalorados (MU) round-trip sem perda.
- **Ensaio de rollback:** cada contexto pode reverter para o legado durante a fase expand.
- **Backfill VLR-BASE:** validado conforme §6 do ADR-001.

---

<sub>↑ <a href="../bounded-contexts.md">bounded-contexts</a> · <a href="../modular-monolith-design.md">modular-monolith-design</a></sub>
