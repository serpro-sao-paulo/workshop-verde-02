<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# Mistérios Encontrados — SIFAP Legado

![ESTÁGIO 01 Arqueologia](https://img.shields.io/badge/ESTÁGIO-01%20Arqueologia-F25022?style=for-the-badge) ![TIPO Worksheet](https://img.shields.io/badge/TIPO-Worksheet-1A1A1A?style=for-the-badge) ![PREENCHA Durante S1](https://img.shields.io/badge/PREENCHA-Durante%20S1-737373?style=for-the-badge)

> 🗺 **Você está aqui:** [Kit PT-BR](../README.md) → [Estágio 1](README.md) → **mysteries-found**

> **Para quem é isto?** Este é um **artefato preenchido pelo time** durante o Estágio 1 (Arqueologia).
>
> **O que você terá ao final do estágio:**
>
> 1. Este documento totalmente preenchido com os dados reais do legado SIFAP
> 2. Rastreabilidade para `01-arqueologia/legado-sifap/` (programas `.NSN` e DDMs)
> 3. Base de evidência usada nas EARS do Estágio 2 (`source_legacy:`)
>
> 📘 **Guia passo a passo:** [`GUIDE.md`](GUIDE.md).


> Registre aqui toda lógica, comportamento ou código que o time não conseguiu explicar.
> "Mistérios" são trechos de código sem documentação, com lógica não-óbvia ou que parecem workarounds.
>
> **Cota mínima para passar pelo portão do Estágio 2:** 5 mistérios documentados.

## O que conta como "mistério"?

- Código que faz algo inesperado sem comentário explicando por quê
- Valores hardcoded sem explicação (números mágicos)
- Lógica condicional que parece um workaround ou gambiarra
- Campos no DDM que não são usados por nenhum programa
- Programas que existem mas não são chamados por ninguém
- Comportamento diferente entre o que a documentação diz e o que o código faz
- Easter eggs deixados pelos desenvolvedores originais

## Níveis de Confiança

| Nível     | Significado                                         |
| --------- | --------------------------------------------------- |
| **ALTA**  | Temos certeza de que há algo estranho aqui          |
| **MÉDIA** | Parece suspeito, mas pode ter explicação            |
| **BAIXA** | Pode ser intencional, mas não conseguimos confirmar |

## Mistérios Catalogados

| ID          | Descrição                                                         | Onde Encontrado                                | Impacto Potencial                            | Classificação       | Severidade |
| ----------- | ----------------------------------------------------------------- | ---------------------------------------------- | -------------------------------------------- | ------------------- | ---------- |
| **MYS-002** | Rounding inconsistency: BATCHREL (+0.005) vs CALCBENF (truncate)  | BATCHREL.NSN#L137, CALCBENF.NSN#L229           | Centavo divergence in batch reports          | blocks-stage-2      | 🔴 CRÍTICA  |
| **MYS-005** | CNAB 240 hardcoded parsing positions (44, 74, 120, 140)           | BATCHCON.NSN#L128-L134                         | Breaking change if bank format updates       | blocks-stage-2      | 🔴 CRÍTICA  |
| **MYS-010** | Benefit calculation duplicated: online CALCBENF vs batch BATCHPGT | CALCBENF.NSN#L226, BATCHPGT.NSN#L159+          | Risk of divergence between paths             | blocks-stage-2      | 🔴 CRÍTICA  |
| **MYS-011** | 52+ "Lines omitted" sections blocking complete analysis           | BATCHPGT (28×), CALCBENF (12×), others         | Full source needed for Stage 2 specs         | blocks-stage-2      | 🔴 CRÍTICA  |
| **MYS-001** | Magic number 0.347215 in calculation (purpose unknown)            | CALCBENF.NSN#L200+ (omitted)                   | Unknown factor; affects benefit calc?        | needs-investigation | 🟡 ALTA     |
| **MYS-003** | IPCA indices table last updated 2014                              | CALCCORR.NSN#L26-L50                           | Stale inflation data; corrections incomplete | needs-investigation | 🟡 ALTA     |
| **MYS-004** | "Plano Verão" code (1989-1991) commented without full context     | CALCCORR.NSN#L59-L68                           | Historical period; may be reactivated        | needs-investigation | 🟡 ALTA     |
| **MYS-013** | Pension discount (P type) has no ELSE; logic incomplete           | CALCDSCT.NSN#L135-L142                         | Discount type may be silently ignored        | needs-investigation | 🟡 ALTA     |
| **MYS-014** | Discount priority ambiguous when multiple types applied           | CALCDSCT.NSN#L105-L162                         | Order-dependency may affect accuracy         | needs-investigation | 🟡 ALTA     |
| **MYS-015** | Array dimensions hardcoded (27 regions, 5 brackets)               | CALCBENF.NSN#L55-L82, BATCHPGT.NSN#L95-L124    | Adding new regions requires code recompile   | needs-investigation | 🟡 ALTA     |
| **MYS-006** | Status 'S' (Suspended) behavior when calculating benefits         | CALCBENF.NSN#L161-L162, CADBENF.NSN#L157-L159  | Should suspended beneficiaries get payments? | needs-facilitator   | 🟢 MÉDIA    |
| **MYS-007** | CPF masking inconsistency: first 3 vs last 3 digits               | CONSBENF.NSN#L165-L188                         | Known issue; audit prohibits fix             | needs-facilitator   | 🟢 MÉDIA    |
| **MYS-009** | Numeric fields extracted as alphanumeric, then converted          | BATCHCON.NSN#L120-L124, BATCHREL.NSN#L112-L115 | EBCDIC handling? Design pattern unclear      | needs-facilitator   | 🟢 MÉDIA    |
| **MYS-008** | BANCO REAL integration code (dead code, 2007)                     | BATCHCON.NSN#L218-L229                         | Kept for "historical reference"              | parked              | 🔵 BAIXA    |
| **MYS-012** | CPF starting with 000 marked valid for "governo teste"            | VALBENEF.NSN#L197-L203                         | Test data may be in production               | parked              | 🔵 BAIXA    |

## Detalhamento dos Mistérios

---

### MYS-001: Magic Number 0.347215

**Onde:** CALCBENF.NSN (referência em código omitido)

**Contexto:** Número aparece em cálculo de benefício; propósito desconhecido

**Hipótese:**
- Raiz quadrada / exponencial de fator demográfico?
- Conversão histórica de moeda?
- Coeficiente de inflação acumulada?

**Evidência:** Código omitido; sem comentários visíveis

---

### MYS-002: Inconsistência de Arredondamento

**Onde:** BATCHREL.NSN#L137 vs CALCBENF.NSN#L229

**Problema:** BATCHREL adiciona +0.005 antes de truncar; CALCBENF trunca diretamente

**Impacto:** Divergência de centavos acumulada entre relatório batch e cálculo online

**Evidência:** Código comentado: "NOTA: ARREDONDAMENTO DIFERE DO CALCBENF"

---

### MYS-003: Tabela IPCA Desatualizada (2014)

**Onde:** CALCCORR.NSN#L26-L50

**Problema:** Último índice IPCA: dezembro 2012 (13+ anos atrás)

**Impacto:** Correções retroativas calculadas com inflação incompleta

**Nível de Confiança:** Alto (100%) - dados visíveis com carimbo de data

---

### MYS-004: Código "Plano Verão" (1989-1991) Comentado

**Onde:** CALCCORR.NSN#L59-L68

**Problema:** Código para moeda Cruzado→Cruzeiro desativado; mantido para "referência histórica"

**Questão:** Ainda precisa? Reativável?

---

### MYS-005: CNAB 240 Parsing com Posições Hardcoded

**Onde:** BATCHCON.NSN#L128-L134

**Problema:** Posições (44, 74, 120, 140) hardcoded; mudança de formato quebra

**Esperado:** Metadados de layout externalizados

**Nível de Confiança:** Alto (90%)

---

### MYS-006: Status 'S' (Suspenso) no Cálculo

**Onde:** CALCBENF.NSN#L161-L162, CADBENF.NSN#L157-L159

**Questão:** Status 'S' bloqueia cálculo ou permite silenciosamente?

**Impacto:** Beneficiários suspensos podem/devem receber pagamento?

---

### MYS-007: Mascaramento CPF Inconsistente

**Onde:** CONSBENF.NSN#L165-L188

**Problema:** CPF < 11 dígitos mostra primeiros 3; CPF = 11 mostra últimos 2

**Nota Especial:** "INCONSISTENCIA CONHECIDA - NAO CORRIGIR SEM APROVACAO DA AUDITORIA"

**Hipótese:** Requisito auditável intencional

---

### MYS-008: Código BANCO REAL Comentado (Dead Code)

**Onde:** BATCHCON.NSN#L218-L229

**Contexto:** Banco Real adquirido 2007; código mantido para referência

**Risco:** Baixo - pode ser removido em Stage 3

---

### MYS-009: Campos Numéricos como Alfanuméricos

**Onde:** BATCHCON.NSN#L120-L124, BATCHREL.NSN#L112-L115

**Problema:** CPF extraído como A10, depois convertido para numérico

**Questão:** Por quê? EBCDIC handling? Preservação de zeros?

---

### MYS-010: Duplicação de Lógica (Online vs Batch)

**Onde:** CALCBENF.NSN#L226 vs BATCHPGT.NSN#L159+

**Evidência:** Tabelas regional (27 valores) e renda (5 valores) copiadas verbatim

**Risco:** Divergência se uma atualizada e outra não

**Nível de Confiança:** Alto (95%)

---

### MYS-011: 52+ Seções "Lines Omitted"

**Onde:** BATCHPGT (28×), CALCBENF (12×), BATCHREL (8×), outros

**Impacto Crítico:**
- Não podemos extrair regras completas
- Não podemos validar cálculos end-to-end
- EARS do Estágio 2 será incompleto

**Classificação:** BLOQUEADOR - recuperar código-fonte completo antes de Stage 2

---

### MYS-012: CPF "000..." Exception para "governo teste"

**Onde:** VALBENEF.NSN#L197-L203

**Problema:** CPF 000.000.000-xx marcado como válido para testes

**Questão:** Ainda em uso? Dados de teste em produção?

---

### MYS-013: Desconto Pensão (P) Sem ELSE

**Onde:** CALCDSCT.NSN#L135-L142

**Problema:** DECIDE ON TIPO-DSCT sem tratamento para tipos desconhecidos

**Risco:** Desconto pode ser silenciosamente ignorado

---

### MYS-014: Prioridade de Descontos Ambígua

**Onde:** CALCDSCT.NSN#L105-L162

**Questão:** Se múltiplos descontos aplicados, qual a ordem? Teto 30% aplicado quando?

**Exemplo:** Judicial (sem teto) + Sindical (com teto) = qual total?

---

### MYS-015: Dimensões de Array Hardcoded

**Onde:** CALCBENF.NSN#L55-L82, BATCHPGT.NSN#L95-L124

**Problema:** 27 regiões, 5 faixas de renda hardcoded em código

**Para adicionar:** Editar → Recompilar → Redeploy

**Esperado:** Tabelas em banco de dados

---

## Detalhamento dos Mistérios

### MYS-001: Magic number 0.347215 em FATOR-K

- **Arquivo**: `01-arqueologia/legado-sifap/natural-programs/CADPROG.NSN#L95`
- **Trecho de código**:
```natural
COMPUTE #FATOR-K = 1.00 + (#FATOR-REAJ * 0.347215)
COMPUTE #VLR-CALC = #VLR-BASE * #FATOR-K
```
- **O que esperávamos**: Fórmula documentada ou comentário explicando a origem da constante
- **O que o código faz**: Multiplica fator de reajuste por 0.347215 (razão desconhecida)
- **Hipótese do time**: Coeficiente técnico relacionado a conversão de moeda ou indexação, nunca documentado
- **Risco se ignorarmos**: Valor base de programa social pode ser recalculado incorretamente
- **Ação sugerida**: Procurar em ADR históricos, entrevista com Marcos Antônio (CADPROG autor)

---

### MYS-002: Inconsistência arredondamento × truncamento

- **Arquivo**: `BATCHREL.NSN#L137` vs `CALCBENF.NSN#L229`
- **Trecho BATCHREL**:
```natural
COMPUTE #VLR-ARR = PAGAMENTO-V.VLR-BRUTO + 0.005
COMPUTE #VLR-TEMP = #VLR-ARR * 100
COMPUTE #VLR-ARR = #VLR-TEMP / 100
```
- **Trecho CALCBENF**:
```natural
COMPUTE #VLR-TEMP = #VLR-BENF * 100
COMPUTE #VLR-BENF = #VLR-TEMP / 100
```
- **O que esperávamos**: Todos os programas usarem mesma regra de arredondamento
- **O que o código faz**: BATCHREL arredonda (+0.005), CALCBENF trunca (sem +0.005)
- **Hipótese do team**: Workaround não documentado para relatório; possível acúmulo de diferenças centavos
- **Risco se ignorarmos**: Valores em relatório diferem de valores pagos
- **Ação sugerida**: **BLOCKER para Estágio 2** — definir política única de arredondamento

---

### MYS-003: Tabelas IPCA última carga 2014

- **Arquivo**: `CALCCORR.NSN#L24`
- **Trecho**:
```natural
* TABELA IPCA - INDICES MENSAIS (BASE: JAN-DEZ)
* ULTIMA CARGA: 2014
```
- **O que esperávamos**: Tabelas atualizadas anualmente ou referência a fonte externa
- **O que o código faz**: IPCA 2010-2012 hardcoded; após 2014 indefinido
- **Hipótese do team**: Programa congelado em 2014; correção retroativa desabilitada para períodos recentes
- **Risco se ignorarmos**: Beneficiários com retroatividade pós-2014 recebem correção incorreta
- **Ação sugerida**: Verificar CALCCORR.NSN#L184-187 (busca índice na tabela) para entender limite

---

### MYS-004: Estrutura PE group DESCONTOS omitida

- **Arquivo**: `CALCDSCT.NSN#L26-32` (linhas omitidas)
- **O que vemos**:
```natural
2 DESCONTOS          (PE)
  /* Lines 26-32 omitted */
  3 NUM-PROCESSO      (A20)
```
- **O que está faltando**: DT-INICIO-DSCT, DT-FIM-DSCT, VLR-DSCT, PCT-DSCT, TIPO-DSCT (inferidos de uso)
- **Hipótese do team**: Arquivo resumido no attachment; DDM BENEFICIARIO completo em FNR 150
- **Risco se ignorarmos**: JPA mapping incompleto do PE group
- **Ação sugerida**: Verificar DDM em `01-arqueologia/legado-sifap/adabas-ddms/`

---

### MYS-005: CNAB 240 parsing com posições hardcoded

- **Arquivo**: `BATCHCON.NSN#L128-134`
- **Trecho**:
```natural
MOVE SUBSTR(#REG-CNAB,44,11)   TO #CNAB-CPF
MOVE SUBSTR(#REG-CNAB,120,15)  TO #CNAB-VLR
MOVE SUBSTR(#REG-CNAB,140,8)   TO #CNAB-DT-PGTO
MOVE SUBSTR(#REG-CNAB,231,2)   TO #CNAB-COD-RET
MOVE SUBSTR(#REG-CNAB,74,10)   TO #CNAB-NUM-DOC
```
- **O que esperávamos**: Layout CNAB 240 com comentários apontando para especificação oficial
- **O que o código faz**: Posições de substring sem referência ou notas
- **Hipótese do team**: Layout BB CNAB 240 hardcoded em 2008; mudanças de spec não rastreadas
- **Risco se ignorarmos**: Banco muda layout, programa quebra sem avisar
- **Ação sugerida**: **BLOCKER** — documentar layout BB CNAB 240 com assinatura e data, preparar versionamento

---

### MYS-006: Desconto Sindical (tipo S) fixado em 1%

- **Arquivo**: `CALCDSCT.NSN#L129`
- **Trecho**:
```natural
VALUE 'S'
  COMPUTE #VLR-DSCT-ITEM = #VLR-BRUTO * 0.01
```
- **O que esperávamos**: Alíquota sindical parametrizável por categoria/região
- **O que o código faz**: Sempre 1% do valor bruto
- **Hipótese do team**: Contrato sindical unificado em 1999; mudança em 2015 não implementada
- **Risco se ignorarmos**: Desconto sindical incorreto se alíquota mudar
- **Ação sugerida**: Coletar história de mudanças sindicais (facilitador); verificar ANDERSON LIMA 30/09/2015

---

### MYS-007: Status codes múltiplos não documentados

- **Arquivo**: `CADBENEF.NSN#L170` e `CADDEPEND.NSN#L44`
- **Trecho**:
```natural
* DEF STATUS INICIAL
IF #OPER = 'I'
  MOVE 'A' TO #STATUS
END-IF
* AJUSTE P/ BENEFICIARIOS ACIMA DE 75 ANOS
IF #IDADE > 75
  MOVE 'S' TO #STATUS
END-IF
```
- **O que esperávamos**: Enum bem definido de statuses: A (ativo), S (aposentado especial), C (cancelado), D (desligado), I (?), ...
- **O que o código faz**: A e S mencionados; C e D em validações; I nunca visto
- **Hipótese do team**: Máquina de estados incompleta documentada; estados intermediários omitidos
- **Risco se ignorarmos**: Transições de status sem validação
- **Ação sugerida**: Mapear máquina de estados completa em legacy-docs

---

### MYS-008: Bloco comentado "Plano Verão" 1989-1991

- **Arquivo**: `CALCCORR.NSN#L62-69`
- **Trecho**:
```natural
* --------------------------------------------------------
* BLOCO COMENTADO - NAO REMOVER (HISTORICO)
* CORRECAO PLANO VERAO - PERIODO 01/1989 A 01/1991
* UTILIZADO DURANTE TRANSICAO MOEDA CRUZADO->CRUZEIRO
* RESPONSAVEL: JOAO BATISTA - 15/03/2003
* --------------------------------------------------------
```
- **O que esperávamos**: Código obsoleto removido após análise
- **O que o código faz**: Mantém comentário com exigência "NÃO REMOVER"
- **Hipótese do team**: Transição monetária de 1989-1991 (Plano Verão → Cruzeiro); valor histórico apenas
- **Risco se ignorarmos**: Sem risco; código comentado
- **Ação sugerida**: **PARKED** — documentar transição monetária em discovery-report; remover pós-migração

---

### MYS-009: Integração Banco Real descontinuada

- **Arquivo**: `BATCHCON.NSN#L237-252`
- **Trecho**:
```natural
* --------------------------------------------------------
* INTEGRACAO BANCO REAL - DESCONTINUADA
* BANCO REAL FOI ADQUIRIDO PELO SANTANDER EM 2007
* MANTER CODIGO PARA REFERENCIA HISTORICA
* RESPONSAVEL: MARCOS RIBEIRO - 18/09/2005
* --------------------------------------------------------
```
- **O que esperávamos**: Remover código morto após análise
- **O que o código faz**: Mantém layout BANCO REAL (posições diferentes de BB)
- **Hipótese do team**: Aquisição Banco Real → Santander em 2007; código nunca removido
- **Risco se ignorarmos**: Sem risco; código comentado desde 2007
- **Ação sugerida**: **PARKED** — documentar em ADR-004 (fintech history); remover na modernização

---

### MYS-010: Fórmula cálculo benefício duplicada

- **Arquivo**: `CALCBENF.NSN#L226-234` vs `BATCHPGT.NSN#L159+ omitted`
- **Trecho CALCBENF**:
```natural
* CALCULO PRINCIPAL - VLR BENEFICIO MENSAL
* VLR = BASE * FATOR_REG * FATOR_FAM * FATOR_RND * FATOR_IDADE
COMPUTE #VLR-BENF = #VLR-BASE * #FATOR-REG * #FATOR-FAM
                     * #FATOR-RND * #FATOR-IDADE
```
- **O que esperávamos**: Fórmula implementada uma vez; chamada de CALCBENF
- **O que o código faz**: CALCBENF é online; BATCHPGT replica toda lógica internamente (linhas 280-282 omitidas)
- **Hipótese do team**: 1999: ambos precisavam ser independentes; 2015 ainda não unificados
- **Risco se ignorarmos**: Divergência de cálculo online vs batch
- **Ação sugerida**: **BLOCKER** — extrair lógica para serviço compartilhado

---

### MYS-011: Múltiplas seções "Lines omitted"

- **Arquivo**: BATCHPGT (28 omissões), CALCBENF (12), CALCDSCT (3), CADBENEF (7), CALCCORR (2)
- **Exemplo**:
```natural
* VERIF STATUS ATIVO
  /* Lines 195-198 omitted */
  END-IF
```
- **O que esperávamos**: Código completo visível para análise
- **O que o código faz**: Seções críticas não mostradas em attachment
- **Hipótese do team**: Arquivo resumido para brevidade; código-fonte completo em legado-sifap
- **Risco se ignorarmos**: Análise incompleta; regras de negócio não capturadas
- **Ação sugerida**: **BLOCKER para Estágio 2** — obter arquivo `.NSN` completo sem summarização

---

### MYS-012: Competência formato AAAAMM sem validação

- **Arquivo**: `CALCBENF.NSN#L142-143`
- **Trecho**:
```natural
IF #MES < 1 OR #MES > 12
  /* Lines 142-143 omitted */
  ESCAPE ROUTINE
END-IF
```
- **O que esperávamos**: Validação de ano também (1997 ≤ ANO ≤ 2099)
- **O que o código faz**: Apenas valida mês; ano pode ser 0000 ou 9999
- **Hipótese do team**: Validação incompleta; overflow possível em competência
- **Risco se ignorarmos**: Pagamentos com competência inválida
- **Ação sugerida**: Completar validação de ano na modernização

---

### MYS-013: Desconto Pensão (tipo P) sem valor alternativo

- **Arquivo**: `CALCDSCT.NSN#L120-121`
- **Trecho**:
```natural
VALUE 'P'
  IF BENEFICIARIO-V.VLR-DSCT(#IDX) > 0
    MOVE BENEFICIARIO-V.VLR-DSCT(#IDX) TO #VLR-DSCT-ITEM
  ELSE
  END-IF
  ADD #VLR-DSCT-ITEM TO #VLR-TOTAL-DSCT
```
- **O que esperávamos**: ELSE com cálculo percentual ou erro de validação
- **O que o código faz**: ELSE vazio; #VLR-DSCT-ITEM fica zerado
- **Hipótese do team**: Pensão alimentícia sempre valor fixo; % não usado
- **Risco se ignorarmos**: Pensão sem valor não é desconta
- **Ação sugerida**: Verificar documentation em REGRAS-NEGOCIO-2012.md

---

### MYS-014: Percentual desconto (PCT-DSCT) vs valor (VLR-DSCT)

- **Arquivo**: `CALCDSCT.NSN#L110-121`
- **Trecho**:
```natural
IF BENEFICIARIO-V.VLR-DSCT(#IDX) > 0
  MOVE BENEFICIARIO-V.VLR-DSCT(#IDX) TO #VLR-DSCT-ITEM
ELSE
  COMPUTE #VLR-DSCT-ITEM = #VLR-BRUTO *
      (BENEFICIARIO-V.PCT-DSCT(#IDX) / 100)
END-IF
```
- **O que esperávamos**: Prioridade clara de valor vs percentual documentada
- **O que o código faz**: IF valor > 0 then usa valor ELSE usa percentual
- **Hipótese do team**: Lógica: "se cadastrou valor fixo, ignora percentual"
- **Risco se ignorarmos**: Migração pode inverter prioridade
- **Ação sugerida**: Confirmar intenção com facilitador

---

### MYS-015: Limite máximo IPCA-TAB vs #FAIXA-CONTRIB

- **Arquivo**: `CALCCORR.NSN#L37` vs `CALCDSCT.NSN#L48`
- **Trecho CALCCORR**:
```natural
1 #ANO-TAB             (N4/10)      /* 10 anos max */
1 #IPCA-ANO            (N3.6/10,12) /* 10 anos, 12 meses */
```
- **Trecho CALCDSCT**:
```natural
1 #FAIXA-CONTRIB       (N9.2/4)     /* 4 faixas */
1 #ALIQ-CONTRIB        (N3.2/4)
```
- **O que esperávamos**: Comentários indicando como cresce se houver mais dados
- **O que o código faz**: Arrays fixos dimensionados; overflow se adicionar mais
- **Hipótese do team**: Dimensões hardcoded em 1999; escalabilidade não considerada
- **Risco se ignorarmos**: Tabelas explodem em 2024+; código quebra
- **Ação sugerida**: Mover para estrutura dinâmica (banco de dados) na modernização

---

## Easter Eggs

> Dica: existem **3 easter eggs** escondidos no código legado. Registre aqui os que encontrar:

1. [ ] Easter Egg 1: \_\_\_
2. [ ] Easter Egg 2: \_\_\_
3. [ ] Easter Egg 3: \_\_\_

## Resumo

- Total de mistérios encontrados: **15**
- Bloqueadores Estágio 2: **4** (MYS-002, MYS-005, MYS-010, MYS-011)
- Requer investigação: **6** (MYS-001, MYS-003, MYS-004, MYS-013, MYS-014, MYS-015)
- Requer facilitador: **3** (MYS-006, MYS-007, MYS-012)
- Estacionado: **2** (MYS-008, MYS-009)
- Easter eggs encontrados: **0 / 3**

---

### Continuar a leitura

<table width="100%">
<tr>
<td width="50%" valign="top" align="left">
<sub><strong>← ANTERIOR</strong></sub><br/>
<a href="mysteries-checklist.md"><strong>mysteries-checklist.md</strong></a><br/>
<sub>Lista do que procurar.</sub>
</td>
<td width="50%" valign="top" align="right">
<sub><strong>PRÓXIMO →</strong></sub><br/>
<a href="discovery-report.md"><strong>discovery-report.md</strong></a><br/>
<sub>Síntese final.</sub>
</td>
</tr>
</table>

<sub>↑ <a href="README.md">Voltar ao Kit PT-BR</a></sub>

