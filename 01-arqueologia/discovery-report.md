<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# Relatório de Descoberta — Estágio 1: Arqueologia Digital

![ESTÁGIO 01 Arqueologia](https://img.shields.io/badge/ESTÁGIO-01%20Arqueologia-F25022?style=for-the-badge) ![STATUS Completo](https://img.shields.io/badge/STATUS-Completo-22c55e?style=for-the-badge) ![PASSAGEM Stage 2](https://img.shields.io/badge/PASSAGEM-Stage%202-FFB900?style=for-the-badge)

> 🗺 **Você está aqui:** [Kit PT-BR](../README.md) → [Estágio 1](README.md) → **discovery-report**

**Time:** Workshop Verde 02
**Data:** 2026-06-10
**Versão:** 1.0 — Documento de Passagem Stage 1 → Stage 2

---



## 1. Resumo Executivo

O SIFAP é um sistema Natural/Adabas de 29 anos com **14 programas** e **4 DDMs** que processa mensalmente ~3,8 milhões de pagamentos de benefícios sociais — sem nenhuma documentação de regras de negócio completa e válida em nenhum dos três documentos legados encontrados. A arqueologia confirmou **21+ regras de negócio**, todas com rastreabilidade exata ao código-fonte, incluindo 5 regras críticas financeiras que nunca foram documentadas externamente (FATOR-K 0.347215, auto-suspensão de idosos >75 anos, isenção judicial do teto de 30%, região 99 bypass, arredondamento assimétrico). O sistema é arquiteturalmente desacoplado — **0 chamadas CALLNAT** entre programas, todos são entry-points independentes — o que favorece migração por contexto sem dependências transversais. O maior risco ao entrar no Stage 2 é a duplicação silenciosa da fórmula de cálculo de benefício entre CALCBENF (online) e BATCHPGT (batch), combinada com a transformação oculta de VLR-BASE em CADPROG, que invalidam qualquer especificação escrita sem verificação cruzada das duas trajetórias. O nível de confiança para modernização é **MÉDIO** — arquitetura favorável, mas a ausência de documentação válida e os 29 anos de modificações não rastreadas exigem atenção especial nas verificações matemáticas do Stage 3.

---

## 2. O Que Sabemos (Confirmado)

### 2.1 Regras de Negócio Confirmadas

Todas confirmadas com rastreabilidade exata ao código-fonte. Fonte: [business-rules-catalog.md](business-rules-catalog.md).

| ID     | Regra (resumo)                                                                                               | Código-Fonte             | EARS Candidata                                                                               |
| ------ | ------------------------------------------------------------------------------------------------------------ | ------------------------ | -------------------------------------------------------------------------------------------- |
| BR-001 | Teto de descontos = 30% do valor bruto; desconto judicial ('J') é o único tipo isento                        | `CALCDSCT.NSN#L131-L137` | WHEN desconto é tipo 'J' THE sistema SHALL ignorar o teto de 30%                             |
| BR-002 | 13° salário ativado exclusivamente no mês 12 (TIPO-PGTO='D')                                                 | `CALCBENF.NSN#L243-L260` | WHEN competência é dezembro THE sistema SHALL calcular 13° = BASE × FATOR-REG × FATOR-IDADE  |
| BR-003 | Abono natalino = 15% adicional apenas para programas tipo 'A' (Assistencial)                                 | `CALCBENF.NSN#L252-L256` | WHEN mês = 12 AND tipo-programa = 'A' THE sistema SHALL adicionar abono = VLR-BENF × 0.15    |
| BR-004 | Contribuição social progressiva: 3% (≤R$500), 5% (≤R$1.000), 7% (≤R$2.000), 9% (resto)                       | `CALCDSCT.NSN#L39-L47`   | WHEN calculando desconto THE sistema SHALL aplicar alíquota da faixa do VLR-BRUTO            |
| BR-005 | Elegibilidade: Assistencial = docs + renda ≤R$600 sem dep; Previdenciário = idade ≥60; Trabalho = 16-65 anos | `VALELEG.NSN#L110-L155`  | WHEN validando elegibilidade THE sistema SHALL verificar critérios do tipo do programa       |
| BR-006 | Fatores regionais hardcoded por estado (1.00–1.40); Norte e Nordeste recebem multiplicadores maiores         | `CALCBENF.NSN#L55-L82`   | WHEN calculando benefício THE sistema SHALL multiplicar pelo fator da região do beneficiário |
| BR-007 | Fator familiar progressivo: 0 dep=1.0; 1-2 dep += 5%; 3-4 dep += 3%; 5+ dep += 2%                            | `CALCBENF.NSN#L186-L200` | WHEN QTD-DEPENDENTES > 0 THE sistema SHALL aplicar fator familiar progressivo                |
| BR-008 | Fator idade: <18 = 1.05; 60-64 = 1.10; ≥65 = 1.15; demais = 1.00                                             | `CALCBENF.NSN#L203-L220` | WHEN calculando benefício THE sistema SHALL multiplicar pelo fator etário                    |
| BR-009 | CPF validado por algoritmo MOD 11 com dois dígitos verificadores                                             | `VALBENEF.NSN#L179-L238` | WHEN cadastrando beneficiário THE sistema SHALL validar CPF por módulo 11                    |
| BR-010 | Limite de dependentes = 5 (DDM suporta 10, docs legados dizem 3)                                             | `CADDEPEND.NSN#L56`      | WHEN QTD-DEPENDENTES ≥ 5 THE sistema SHALL rejeitar inclusão de dependente                   |
| BR-011 | Status ativo ('A') obrigatório para cálculo; qualquer outro status bloqueia processamento                    | `CALCBENF.NSN#L161-L164` | WHEN status ≠ 'A' THE sistema SHALL recusar cálculo de benefício                             |
| BR-012 | Auto-suspensão para beneficiários >75 anos em qualquer inclusão/alteração cadastral                          | `CADBENEF.NSN#L163-L165` | WHEN salvando beneficiário AND idade > 75 THE sistema SHALL forçar status = 'S'              |
| BR-013 | Conciliação CNAB 240: tolerância R$0,01; divergência >0.01 gera auditoria tipo 'DV'                          | `BATCHCON.NSN#L154-L158` | WHEN \|SIFAP - BANCO\| > 0.01 THE sistema SHALL registrar divergência em AUDITORIA           |
| BR-014 | Correção IPCA: aplica índice acumulado apenas se VLR-DIFF > 0 (deflação não corrigida)                       | `CALCCORR.NSN#L158-L166` | WHEN índice acumulado > 1 THE sistema SHALL atualizar VLR-CORRECAO do pagamento              |
| BR-015 | CADPROG armazena VLR-BASE já multiplicado por FATOR-K = 1 + (FATOR-REAJ × 0.347215)                          | `CADPROG.NSN#L67-L69`    | WHEN cadastrando programa THE sistema SHALL armazenar VLR-BASE = informado × FATOR-K         |

### 2.2 Dependências Verificadas

Fonte: [dependency-map.md](dependency-map.md).

**Arestas programa → programa:** **0** — todos 14 programas são entry-points independentes (zero CALLNAT)

**Arestas programa → dados (43 operações verificadas):**

| DDM                       | Acessos | Programas                                                                       |
| ------------------------- | ------- | ------------------------------------------------------------------------------- |
| BENEFICIARIO (FNR 150)    | 11      | CADBENEF, CADDEPEND, CALCBENF, CALCDSCT, CONSBENF, BATCHPGT, BATCHREL, VALBENEF |
| PAGAMENTO (FNR 160)       | 9       | CALCDSCT, CONSBENF, BATCHREL, BATCHCON, CALCCORR                                |
| PROGRAMA-SOCIAL (FNR 155) | 2       | CALCBENF, BATCHPGT                                                              |
| AUDITORIA (FNR 170)       | 3       | BATCHCON, RELAUDIT                                                              |

**Hub de dados:** BENEFICIARIO — 11/14 programas acessam este DDM. Mudança de schema impacta 79% do sistema.

### 2.3 Estruturas de Dados (DDMs)

| DDM             | Campos | Volumetria      | Estruturas Especiais                                                                         |
| --------------- | ------ | --------------- | -------------------------------------------------------------------------------------------- |
| BENEFICIARIO    | 52     | ~4,2M registros | PE dependentes (max 10); biometria SHA-256 (não implementada)                                |
| PAGAMENTO       | 50     | ~180M registros | PE descontos (max 8); SIAFI; hash SHA-256                                                    |
| PROGRAMA-SOCIAL | 42     | ~45 registros   | PE faixas cálculo (max 5) — **não usadas pelo código**; PE regional (max 6) — **não usadas** |
| AUDITORIA       | 34     | ~25M registros  | MU campos-antes/depois (max 20); correlação UUID; imutável por lei                           |

---

## 3. O Que Traz Risco

### 3.1 Mistérios que Bloqueiam o Stage 2

Fonte: [mysteries-found.md](mysteries-found.md). Estes 7 mistérios devem ser resolvidos **antes** de escrever EARS.

| MYS-ID        | Descrição                                                                                                    | Caminho de Resolução                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| **MYS-016** 🔴 | CADPROG pré-aplica FATOR-K ao VLR-BASE armazenado; CALCBENF aplica FATOR-REAJ de novo → **reajuste dobrado** | Confirmar com SENARC: VLR-BASE no DDM é pré ou pós-ajuste?      |
| **MYS-010** 🔴 | Fórmula de benefício duplicada verbatim em CALCBENF (online) e BATCHPGT (batch)                              | Definir qual trajetória é canônica; eliminar duplicação na spec |
| **MYS-002** 🔴 | BATCHREL usa arredondamento +0.005; CALCBENF/BATCHPGT truncam → totalizadores divergem                       | Definir política única de arredondamento na EARS                |
| **MYS-019** 🔴 | RELAUDIT filtra hardcoded 'EX' (exclusões) — nunca visíveis no relatório de auditoria                        | Verificar com time jurídico: risco IN-TCU 63/2010               |
| **MYS-017** 🔴 | Auto-suspensão >75 anos sem notificação, log ou auditoria                                                    | Confirmar com SENARC: regra de negócio intencional?             |
| **MYS-022** 🔴 | DDM PROGRAMA-SOCIAL tem tabelas paramétricas (faixas, fatores regionais) ignoradas há 27 anos                | Decidir: migrar dados do DDM para DB ou continuar hardcoded?    |
| **MYS-023** 🔴 | 'CO' = CONSULTA no DDM mas = CONCILIAÇÃO no código; inconsistência de vocabulário                            | Definir mapeamento correto dos códigos de ação na migração      |

### 3.2 Regras com Evidência Fraca (Inferidas)

Estas regras foram confirmadas no código mas **sem suporte documental** — validar com SENARC antes do Stage 2.

| Regra                            | Status                                                                  | Risco                                                 |
| -------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------- |
| Constante 0.347215 (FATOR-K)     | DDM diz "NÃO DOCUMENTADO"; REGRAS-2012 lista como "pendente" há 14 anos | 🔴 ALTO — afeta todos os valores base                  |
| Tolerância R$0,01 na conciliação | Hardcoded sem referência a norma FEBRABAN                               | 🟡 MÉDIO — pode ser requisito bancário                 |
| Bypass total para COD-REG=99     | Adicionado 2013 por Anderson Lima sem justificativa no comentário       | 🔴 ALTO — beneficiários "diplomáticos" sem verificação |
| Isenção judicial do teto 30%     | REGRAS-2012 menciona como "não confirmado" — agora confirmado no código | 🔴 ALTO — impacto financeiro; precisa base legal       |

---

## 4. Hipóteses de Recorte (Bounded Contexts)

> ⚠️ **Hipóteses, não decisões.** O @architect-agent avalia no Stage 2.

### Hipótese 1 — Contexto de Cadastro de Beneficiários
- **Programas:** CADBENEF, CADDEPEND, VALBENEF, VALDOCS, CONSBENF
- **DDM primário:** BENEFICIARIO (FNR 150)
- **Racional:** Todos operam sobre dados cadastrais sem dependência de regras de cálculo; fronteira natural pessoa × finanças.

### Hipótese 2 — Contexto de Elegibilidade e Programas Sociais
- **Programas:** VALELEG, CADPROG
- **DDM primário:** PROGRAMA-SOCIAL (FNR 155)
- **Racional:** Regras de elegibilidade variam por programa; separar permite adicionar novos programas sem tocar na lógica de pagamento. ⚠️ Rever MYS-016 antes.

### Hipótese 3 — Contexto de Cálculo e Geração de Pagamentos
- **Programas:** CALCBENF, CALCDSCT, CALCCORR, BATCHPGT
- **DDM primário:** PAGAMENTO (FNR 160)
- **Racional:** Todo cálculo financeiro está aqui; separar permite versionar regras independentemente. ⚠️ MYS-010 e MYS-016 devem ser resolvidos antes.

### Hipótese 4 — Contexto de Conciliação Bancária
- **Programas:** BATCHCON
- **DDM primário:** PAGAMENTO (FNR 160) + AUDITORIA (FNR 170) — escrita
- **Racional:** Único programa com parsing CNAB 240 e integração bancária; isolar facilita troca de banco ou padrão sem impactar outros contextos.

### Hipótese 5 — Contexto de Relatórios e Auditoria
- **Programas:** BATCHREL, RELAUDIT
- **DDM primário:** AUDITORIA (FNR 170) + PAGAMENTO (FNR 160) — somente leitura
- **Racional:** Ambos são read-only; separar simplifica compliance legal (IN-TCU 63/2010). ⚠️ MYS-019 e MYS-023 afetam este contexto.

---

## 5. Artefatos-Fonte

| Artefato               | Caminho                                                          | Status                         |
| ---------------------- | ---------------------------------------------------------------- | ------------------------------ |
| Glossário (105 termos) | [glossary.md](glossary.md)                                       | ✅ Completo                     |
| Regras de Negócio      | [business-rules-catalog.md](business-rules-catalog.md)           | ✅ 21+ regras, 100% rastreáveis |
| Mapa de Dependências   | [dependency-map.md](dependency-map.md)                           | ✅ 14 programas, 43 operações   |
| Mistérios Catalogados  | [mysteries-found.md](mysteries-found.md)                         | ✅ 29 mistérios, 7 blockers     |
| Checklist de Mistérios | [mysteries-checklist.md](mysteries-checklist.md)                 | ✅ 32/32 pontos                 |
| Código Legado          | [legado-sifap/natural-programs/](legado-sifap/natural-programs/) | 14 programas .NSN              |
| DDMs Adabas            | [legado-sifap/adabas-ddms/](legado-sifap/adabas-ddms/)           | 4 DDMs completos               |

---

## 6. Métricas do Estágio

| Métrica                       | Valor               |
| ----------------------------- | ------------------- |
| Programas analisados          | **14** / 14         |
| DDMs mapeados                 | **4** / 4           |
| Regras de negócio confirmadas | **21+**             |
| Regras escondidas encontradas | **10** / 10         |
| Easter eggs encontrados       | **3** / 3           |
| Termos no glossário           | **105**             |
| Mistérios catalogados         | **29** (7 blockers) |
| Operações de dados mapeadas   | **43**              |
| Dependências CALLNAT          | **0**               |
| Pontuação mysteries-checklist | **32 / 32** 🏆       |

---

## 7. Notas para o Stage 2

1. **Comece pelo MYS-016.** A constante 0.347215 em CADPROG e sua interação com FATOR-REAJ em CALCBENF/BATCHPGT invalida specs financeiras escritas sem entender o fluxo completo. Confirmar com SENARC o valor real armazenado no DDM PROGRAMA-SOCIAL.

2. **Defina política de arredondamento como requisito EARS explícito.** O sistema legado tem dois comportamentos em produção. Escolha um e documente.

3. **A arquitetura de entry-points favorece migração gradual.** Com 0 CALLNAT, é possível migrar um contexto de cada vez. Sugere-se começar pela Hipótese 1 (Cadastro) — menor risco financeiro.

4. **As tabelas do DDM PROGRAMA-SOCIAL são uma oportunidade.** GRP-FAIXA-CALCULO e GRP-PARAM-REGIONAL já existem no schema mas nunca foram usadas. Na migração, esses valores podem ir para PostgreSQL, eliminando hardcode e recompilação.

5. **180 milhões de registros de PAGAMENTO sem purge desde 1998.** Qualquer migração precisa de estratégia de retenção/archival antes do Stage 3.

---

## 8. Aprovação da Equipe

| Campo            | Valor                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------- |
| **Revisado por** | _(preencha com nomes do time)_                                                        |
| **Data**         | 2026-06-10                                                                            |
| **Confiança**    | **MÉDIO** — arquitetura clara, documentação legada inválida, 7 blockers resolvíveis   |
| **Go / No-Go**   | ⚠️ **GO CONDICIONAL** — resolver MYS-016 e MYS-010 antes de escrever specs financeiras |

