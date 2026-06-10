<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# SPECIFICATION — Modern System

## Premissas desta versão

- Fonte de regras: `01-arqueologia/business-rules-catalog.md`
- Critério de inclusão: somente regras classificadas como Confirmed/Confirmada
- Regras inferred e mistérios: excluídos dos requisitos, tratados em Open Questions
- Idioma: pt-BR

## Regras confirmed carregadas

1. BR-001 a BR-015 (seção canônica de regras por categoria)
2. BATCHREL Regra #6 (Confirmed)
3. CALCDSCT Regra #1 e #2 (Confirmada)
4. RELPGT Regra #1, #2, #3 e #4 (Confirmed)

## Bounded Context: Beneficiary

### REQ-001: Validar CPF na inclusão de beneficiário

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CADBENEF.NSN#L109-L255`
- Source Rule: BR-002, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given CPF inválido, when a inclusão for solicitada, then o sistema rejeita a operação com erro de validação.
  - [ ] Given CPF válido, when a inclusão for solicitada, then o sistema permite prosseguir com o cadastro.

### REQ-002: Bloquear inclusão de dependente para status C ou D

- EARS Pattern: State-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L44-L48`
- Source Rule: BR-004, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given beneficiário com status C, when houver tentativa de inclusão de dependente, then o sistema rejeita a operação.
  - [ ] Given beneficiário com status D, when houver tentativa de inclusão de dependente, then o sistema rejeita a operação.

### REQ-003: Garantir unicidade de CPF de dependente por titular

- EARS Pattern: Unwanted
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L65-L75`
- Source Rule: BR-005, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given titular com dependente CPF X já vinculado, when tentar incluir novo dependente CPF X, then o sistema rejeita a inclusão.
  - [ ] Given titular sem dependente CPF Y, when incluir dependente CPF Y, then o sistema aceita a inclusão.

### REQ-004: Limitar quantidade de dependentes a 5

- EARS Pattern: Unwanted
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L37-L41`
- Source Rule: BR-006, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given titular com 5 dependentes, when tentar incluir o 6º, then o sistema rejeita a operação.
  - [ ] Given titular com 4 dependentes, when incluir mais 1, then o sistema aceita e totaliza 5.

### REQ-005: Atribuir status S automaticamente para idade superior a 75 anos

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CADBENEF.NSN#L170-L175`
- Source Rule: BR-015, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given candidato com idade 76 anos, when a inclusão for concluída, then o status final é S.
  - [ ] Given candidato com idade 75 anos, when a inclusão for concluída, then esta regra não força status S.

## Bounded Context: Program Catalog

### REQ-006: Impedir duplicidade de código de programa social

- EARS Pattern: Unwanted
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CADPROG.NSN#L72-L76`
- Source Rule: BR-007, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given código de programa já existente, when tentar cadastrar novo programa com o mesmo código, then o sistema rejeita com conflito.
  - [ ] Given código inédito, when cadastrar programa, then o sistema aceita o cadastro.

## Bounded Context: Payment Calculation

### REQ-007: Aplicar teto de 30% para descontos não judiciais

- EARS Pattern: Unwanted
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148`
- Source Rule: BR-001, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given desconto tipo diferente de J e desconto total acima de 30%, when calcular valor final, then o sistema limita o total a 30% do valor bruto.
  - [ ] Given desconto tipo J, when calcular valor final, then a limitação de 30% não é aplicada por esta regra.

### REQ-008: Aplicar alíquota progressiva de contribuição por faixa de renda

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L45-L53`
- Source Rule: BR-003, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given valor bruto na faixa inicial, when calcular contribuição social, then o sistema aplica a alíquota correspondente da faixa.
  - [ ] Given valor bruto na faixa superior, when calcular contribuição social, then o sistema aplica a alíquota correspondente da faixa.

### REQ-009: Ignorar desconto vencido

- EARS Pattern: Optional
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L107-L120`
- Source Rule: BR-008, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given desconto com data fim anterior à data atual, when calcular pagamento, then o desconto não é aplicado.
  - [ ] Given desconto com data fim igual a 0, when calcular pagamento, then o desconto permanece elegível.

### REQ-010: Calcular 13º salário apenas em dezembro

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L243-L260`
- Source Rule: BR-009, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given competência de dezembro, when calcular benefício, then o sistema preenche valor de 13º salário.
  - [ ] Given competência diferente de dezembro, when calcular benefício, then o sistema não aplica cálculo de 13º por esta regra.

### REQ-011: Aplicar abono natalino de 15% para programa assistencial em dezembro

- EARS Pattern: Complex
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L254-L260`
- Source Rule: BR-010, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given competência de dezembro e programa tipo A, when calcular pagamento, then o sistema aplica abono natalino de 15%.
  - [ ] Given competência de dezembro e programa não A, when calcular pagamento, then o sistema não aplica o abono desta regra.

### REQ-012: Aplicar fator regional conforme código de região

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L55-L82`
- Source Rule: BR-011, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given beneficiário com código de região válido, when calcular benefício, then o sistema aplica o fator regional mapeado para o código.
  - [ ] Given código de região 99, when calcular benefício, then o sistema aplica o fator especial previsto.

### REQ-013: Aplicar fator etário no cálculo do benefício

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L204-L220`
- Source Rule: BR-012, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given beneficiário com 65 anos ou mais, when calcular benefício, then o sistema aplica fator 1.1500.
  - [ ] Given beneficiário com menos de 30 anos, when calcular benefício, then o sistema aplica o fator da faixa etária jovem.

### REQ-014: Aplicar fator familiar progressivo por dependente

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L190-L198`
- Source Rule: BR-013, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given beneficiário sem dependentes, when calcular benefício, then o sistema aplica o fator base sem incremento familiar.
  - [ ] Given beneficiário com 5 dependentes, when calcular benefício, then o sistema aplica o limite máximo do fator familiar.

### REQ-015: Não aplicar teto de 30% para desconto judicial

- EARS Pattern: State-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148`
- Source Rule: CALCDSCT Regra #2, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given tipo de desconto J, when executar rotina de cálculo de descontos, then o sistema não executa limitação de 30% desse bloco.
  - [ ] Given tipo de desconto diferente de J, when executar rotina de cálculo de descontos, then a rotina de teto pode ser aplicada conforme regra específica.

## Bounded Context: Payment Cycle

### REQ-016: Excluir do ciclo corrente beneficiário que ficou ACTIVE após data de corte

- EARS Pattern: Complex
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/BATCHPGT.NSN#L157-L175`
- Source Rule: BR-014, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given beneficiário ativado antes da data de corte, when gerar ciclo mensal, then o sistema inclui o beneficiário no ciclo.
  - [ ] Given beneficiário ativado após a data de corte, when gerar ciclo mensal, then o sistema não inclui o beneficiário no ciclo corrente.

## Bounded Context: Reporting and Audit

### REQ-017: Gerar relatório totalizador no pós-processamento batch mensal

- EARS Pattern: Ubiquitous
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/BATCHREL.NSN#L1-L10`
- Source Rule: BATCHREL Regra #6, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given ciclo batch mensal finalizado, when iniciar etapa de pós-processamento, then o sistema gera relatório totalizador.
  - [ ] Given execução regular do fechamento mensal, when consultar saída de processamento, then existe artefato de relatório totalizador correspondente ao ciclo.

### REQ-018: Restringir relatório de pagamentos ao intervalo de competência informado

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/RELPGT.NSN#L84-L91`
- Source Rule: RELPGT Regra #1, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given competência inicial e final, when executar relatório analítico, then o sistema retorna apenas pagamentos dentro do intervalo.
  - [ ] Given leitura com competência acima da final informada, when processar registros, then o sistema encerra a leitura desse fluxo.

### REQ-019: Aplicar filtro opcional de programa no relatório analítico

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/RELPGT.NSN#L93-L96`
- Source Rule: RELPGT Regra #2, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given filtro de programa diferente de 0, when executar relatório, then o sistema ignora pagamentos de outros programas.
  - [ ] Given filtro de programa igual a 0, when executar relatório, then o sistema considera pagamentos de todos os programas.

### REQ-020: Mascarar CPF na impressão de detalhe de relatório

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/RELPGT.NSN#L120-L124`
- Source Rule: RELPGT Regra #3, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given linha de detalhe de relatório, when exibir CPF do beneficiário, then o sistema mascara os três primeiros dígitos no formato ***.NNN.NNN-NN.
  - [ ] Given tentativa de exibição de CPF completo no relatório, when renderizar linha de detalhe, then o sistema não revela os dígitos iniciais do documento.

### REQ-021: Emitir subtotal por programa em mudança de código (control-break)

- EARS Pattern: Event-driven
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/RELPGT.NSN#L98-L106`
- Source Rule: RELPGT Regra #4, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given sequência de pagamentos com mudança de código de programa, when processar a transição, then o sistema imprime subtotal do programa anterior antes de continuar.
  - [ ] Given término de agrupamento de um programa, when fechar bloco corrente, then o subtotal contém quantidade, valor bruto e valor líquido do grupo.

### REQ-022: Truncar desconto não judicial ao teto quando ultrapassar 30%

- EARS Pattern: Unwanted
- source_legacy: `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148`
- Source Rule: CALCDSCT Regra #1, `01-arqueologia/business-rules-catalog.md`
- Critérios de Aceite:
  - [ ] Given tipo de desconto não judicial e total acima de 30%, when concluir cálculo de descontos, then o sistema truncará o valor para o teto de 30%.
  - [ ] Given tipo de desconto não judicial e total abaixo ou igual a 30%, when concluir cálculo de descontos, then o sistema manterá o valor calculado sem truncamento adicional.

## Open Questions (Not Requirements Yet)

Não há, na versão atual de `01-arqueologia/mysteries-found.md`, itens explicitamente classificados como blocks-stage-2.

Perguntas abertas identificadas a partir de notas de mistério no catálogo de regras:

1. Qual o racional oficial das faixas de código de região usadas em BATCHREL para macro-região?
2. O fallback para status não mapeado em BATCHREL deve continuar no bucket padrão ou precisa erro explícito?
3. Existe tabela de domínio formal para todos os códigos de tipo de desconto além de J?
4. O padrão de arredondamento em relatórios deve ser unificado entre programas com divergência histórica?

## Traceability Matrix

| REQ-ID  | EARS Pattern | source_legacy                                                       | Source Rule #     | Source File                              | Bounded Context     |
| ------- | ------------ | ------------------------------------------------------------------- | ----------------- | ---------------------------------------- | ------------------- |
| REQ-001 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/CADBENEF.NSN#L109-L255 | BR-002            | 01-arqueologia/business-rules-catalog.md | Beneficiary         |
| REQ-002 | State-driven | 01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L44-L48  | BR-004            | 01-arqueologia/business-rules-catalog.md | Beneficiary         |
| REQ-003 | Unwanted     | 01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L65-L75  | BR-005            | 01-arqueologia/business-rules-catalog.md | Beneficiary         |
| REQ-004 | Unwanted     | 01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L37-L41  | BR-006            | 01-arqueologia/business-rules-catalog.md | Beneficiary         |
| REQ-005 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/CADBENEF.NSN#L170-L175 | BR-015            | 01-arqueologia/business-rules-catalog.md | Beneficiary         |
| REQ-006 | Unwanted     | 01-arqueologia/legado-sifap/natural-programs/CADPROG.NSN#L72-L76    | BR-007            | 01-arqueologia/business-rules-catalog.md | Program Catalog     |
| REQ-007 | Unwanted     | 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148 | BR-001            | 01-arqueologia/business-rules-catalog.md | Payment Calculation |
| REQ-008 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L45-L53   | BR-003            | 01-arqueologia/business-rules-catalog.md | Payment Calculation |
| REQ-009 | Optional     | 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L107-L120 | BR-008            | 01-arqueologia/business-rules-catalog.md | Payment Calculation |
| REQ-010 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L243-L260 | BR-009            | 01-arqueologia/business-rules-catalog.md | Payment Calculation |
| REQ-011 | Complex      | 01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L254-L260 | BR-010            | 01-arqueologia/business-rules-catalog.md | Payment Calculation |
| REQ-012 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L55-L82   | BR-011            | 01-arqueologia/business-rules-catalog.md | Payment Calculation |
| REQ-013 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L204-L220 | BR-012            | 01-arqueologia/business-rules-catalog.md | Payment Calculation |
| REQ-014 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L190-L198 | BR-013            | 01-arqueologia/business-rules-catalog.md | Payment Calculation |
| REQ-015 | State-driven | 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148 | CALCDSCT Regra #2 | 01-arqueologia/business-rules-catalog.md | Payment Calculation |
| REQ-016 | Complex      | 01-arqueologia/legado-sifap/natural-programs/BATCHPGT.NSN#L157-L175 | BR-014            | 01-arqueologia/business-rules-catalog.md | Payment Cycle       |
| REQ-017 | Ubiquitous   | 01-arqueologia/legado-sifap/natural-programs/BATCHREL.NSN#L1-L10    | BATCHREL Regra #6 | 01-arqueologia/business-rules-catalog.md | Reporting and Audit |
| REQ-018 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/RELPGT.NSN#L84-L91     | RELPGT Regra #1   | 01-arqueologia/business-rules-catalog.md | Reporting and Audit |
| REQ-019 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/RELPGT.NSN#L93-L96     | RELPGT Regra #2   | 01-arqueologia/business-rules-catalog.md | Reporting and Audit |
| REQ-020 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/RELPGT.NSN#L120-L124   | RELPGT Regra #3   | 01-arqueologia/business-rules-catalog.md | Reporting and Audit |
| REQ-021 | Event-driven | 01-arqueologia/legado-sifap/natural-programs/RELPGT.NSN#L98-L106    | RELPGT Regra #4   | 01-arqueologia/business-rules-catalog.md | Reporting and Audit |
| REQ-022 | Unwanted     | 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148 | CALCDSCT Regra #1 | 01-arqueologia/business-rules-catalog.md | Reporting and Audit |
