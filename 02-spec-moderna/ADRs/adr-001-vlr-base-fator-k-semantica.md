<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-001: Semântica do VLR-BASE e aplicação única do FATOR-K

- **Status:** Accepted (com premissa explícita — ver §3 e §6)
- **Data:** 2026-06-10
- **Aprovadores:** Software Architect, Enterprise Architect, Technical Lead, Product Owner; **validação externa pendente:** SENARC (não bloqueia a decisão; calibra o backfill)
- **Resolve:** [OQ-016 / MYS-016](../SPECIFICATION.md#7-open-questions-ainda-não-são-requisitos)
- **REQs vinculados:** REQ-006, REQ-010, REQ-011, REQ-012, REQ-013, REQ-014
- **ADRs vinculados:** ADR-002 (fórmula canônica) — consome o valor base definido aqui
- **Substitui:** —

---

## 1. Contexto

O programa legado `CADPROG.NSN#L95` grava o valor base do programa social assim:

```natural
COMPUTE #FATOR-K = 1.00 + (#FATOR-REAJ * 0.347215)
COMPUTE #VLR-CALC = #VLR-BASE * #FATOR-K
```

A constante `0.347215` nunca foi documentada (DDM marca como "NÃO DOCUMENTADO"; `REGRAS-2012` lista como pendente há 14 anos). O risco central, levantado em MYS-016, é que **`CADPROG` pré-aplica o `FATOR-K` ao valor armazenado em `PROGRAMA-SOCIAL`, enquanto `CALCBENF`/`BATCHPGT` aplicam o reajuste novamente no cálculo do benefício** — produzindo um **reajuste dobrado**. Como ~3,8 milhões de pagamentos/mês dependem desse valor base, qualquer ambiguidade invalida toda a spec financeira (REQ-006, REQ-010–014).

O contexto *Social Program Eligibility* é o dono de `PROGRAMA-SOCIAL` e expõe `SocialProgramQuery.getById(programId)` para o contexto de cálculo. O contrato dessa interface **não pode ser definido** sem decidir a semântica do valor retornado.

Restrições: Java 21 + Spring Boot 3.3 + PostgreSQL 16; Modular Monolith; valores monetários em `BigDecimal`; rastreabilidade `source_legacy` obrigatória.

## 2. Opções Consideradas

### Opção A — Armazenar VLR-BASE puro; FATOR-K aplicado uma única vez no cálculo (escolhida como alvo)

- **Descrição:** A tabela `social_program` em PostgreSQL guarda o **valor base puro** (sem reajuste). O `FATOR-K` vira um passo explícito, versionado e aplicado **uma única vez** pelo serviço de cálculo (ADR-002). A migração precisa **reverter** o pré-ajuste do legado (dividir o valor gravado por `FATOR-K`) se a SENARC confirmar que o DDM guarda valor pós-ajuste.
- **Prós:**
  - Elimina por construção o risco de reajuste dobrado — só existe um ponto de aplicação.
  - Torna o reajuste auditável e parametrizável (alinha com OQ-022: parâmetros saem do hardcode).
  - Contrato `SocialProgramQuery` fica explícito: retorna valor base puro.
- **Contras:**
  - Exige etapa de backfill na migração para "desfazer" o pré-ajuste legado.
  - Depende de a SENARC confirmar a semântica atual do DDM para calibrar o backfill.
- **Risco:** Se o backfill assumir a semântica errada, todos os valores base migram incorretos. Mitigado por validação contra amostra de produção.
- **Esforço:** Higher (requer backfill + validação), porém paga dívida técnica de 27 anos.

### Opção B — Manter VLR-BASE pós-ajuste; cálculo nunca reaplica FATOR-K

- **Descrição:** Replica o legado: a tabela guarda o valor já reajustado e o serviço de cálculo trata `FATOR-K` como **já incorporado**, jamais reaplicando o reajuste.
- **Prós:**
  - Migração trivial (copia o valor como está).
  - Menor risco de divergência imediata de valores na virada.
- **Contras:**
  - Perpetua um valor opaco — reajustes futuros exigem recálculo manual e regravação.
  - O significado de `0.347215` continua enterrado no dado, não no código.
  - Qualquer novo fluxo que precise do valor base "limpo" não tem como obtê-lo.
- **Risco:** Um desenvolvedor futuro reaplica o reajuste sem saber que já está embutido — o bug volta.
- **Esforço:** Lower.

### Opção C — Não decidir agora (status quo / adiar)

- **Descrição:** Escrever os REQs financeiros assumindo um comportamento qualquer e corrigir depois.
- **Prós:** Não bloqueia o cronograma do Estágio 2 no curto prazo.
- **Contras:** Viola o portão financeiro do Estágio 2; specs nascem com débito técnico; risco de implementar reajuste dobrado em produção.
- **Risco:** Erro financeiro em 3,8M pagamentos/mês.
- **Esforço:** Same agora, Higher depois (retrabalho + possível passivo).

## 3. Decisão

Adotamos a **Opção A**: o modelo-alvo armazena o **VLR-BASE puro** e o `FATOR-K` é um passo de cálculo **único e explícito** (executado pelo serviço canônico do ADR-002). O contrato `SocialProgramQuery.getById` retorna o valor base puro mais os parâmetros de reajuste separados.

A decisão é **aceita** para que o design arquitetural prossiga. Adotamos como **premissa de trabalho** que o `VLR-BASE` hoje gravado no DDM `PROGRAMA-SOCIAL` está **pós-`FATOR-K`** (coerente com a evidência de MYS-016 de que `CADPROG` pré-aplica o fator antes de gravar). Sob essa premissa, o backfill da migração **divide** o valor legado por `FATOR-K` para recuperar o valor puro. A confirmação da SENARC permanece como **passo de validação** (§6): se a premissa for refutada, apenas a regra de backfill muda — o modelo-alvo (valor puro + aplicação única) **não** muda.

## 4. Justificativa

A Opção A é a única que elimina o reajuste dobrado por construção, em vez de por convenção. Concentrar o `FATOR-K` em um único ponto de código testável é coerente com o ADR-002 (fórmula canônica) e com a decisão de tirar parâmetros do hardcode (OQ-022). O custo extra de backfill é justificado por pagar uma dívida de 27 anos e tornar o reajuste auditável — requisito implícito num sistema sob fiscalização (IN-TCU 63/2010).

## 5. Consequências

### Positivas

- Impossível, por construção, aplicar o reajuste duas vezes.
- `FATOR-K` passa a ser versionado e auditável no código/parâmetro, não no dado.
- Destrava REQ-006 e os REQs de cálculo que dependem do valor base (REQ-010–014).

### Negativas

- A migração ganha uma etapa de backfill com validação obrigatória.
- O fechamento da decisão depende de input externo (SENARC) — risco de cronograma.

### Riscos

- Backfill calibrado com a semântica errada corrompe todos os valores base — mitigado pela validação §6.
- Se a SENARC informar que o `0.347215` tem regra de incidência condicional (não linear), esta ADR precisa ser revisada por um novo ADR.

## 6. Validação

- **Confirmação da premissa (não bloqueante):** SENARC confirma por escrito se o `VLR-BASE` no DDM é pré ou pós `FATOR-K`. Se pós (premissa adotada), o backfill divide por `FATOR-K`; se puro, o backfill copia direto. Resultado refutaório → ajustar apenas a regra de backfill.
- **Teste de reconciliação:** para uma amostra de programas reais, `valor_base_puro × FATOR-K` reproduz exatamente o `VLR-CALC` legado (tolerância R$0,00 após política de arredondamento do ADR-003).
- **Teste de não-duplicação:** garantir, em teste automatizado, que o `FATOR-K` é aplicado exatamente uma vez no caminho de cálculo (online e batch).

---

<sub>↑ <a href="../bounded-contexts.md">bounded-contexts</a> · <a href="../SPECIFICATION.md">SPECIFICATION</a></sub>
