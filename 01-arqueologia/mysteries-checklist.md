<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# Checklist de Mistérios do SIFAP

![ESTÁGIO 01 Arqueologia](https://img.shields.io/badge/ESTÁGIO-01%20Arqueologia-F25022?style=for-the-badge) ![TIPO Worksheet](https://img.shields.io/badge/TIPO-Worksheet-1A1A1A?style=for-the-badge) ![PREENCHA Durante S1](https://img.shields.io/badge/PREENCHA-Durante%20S1-737373?style=for-the-badge)

> 🗺 **Você está aqui:** [Kit PT-BR](../README.md) → [Estágio 1](README.md) → **mysteries-checklist**

> **Para quem é isto?** Este é um **artefato preenchido pelo time** durante o Estágio 1 (Arqueologia).
>
> **O que você terá ao final do estágio:**
>
> 1. Este documento totalmente preenchido com os dados reais do legado SIFAP
> 2. Rastreabilidade para `01-arqueologia/legado-sifap/` (programas `.NSN` e DDMs)
> 3. Base de evidência usada nas EARS do Estágio 2 (`source_legacy:`)
>
> 📘 **Guia passo a passo:** [`GUIDE.md`](GUIDE.md).


> Há **10 regras de negócio escondidas** e **3 easter eggs** plantados no código legado. Quanto mais seu time encontrar, melhor a nota na rubrica (dimensão A1).

## Por que isso existe

Em sistemas legados de verdade, regras de negócio críticas frequentemente ficam escondidas em código sem comentário, em constantes mágicas, em casos especiais sem justificativa. A facilitadora plantou 10 dessas armadilhas no SIFAP justamente para treinar o olhar do time. Quem aprende a achar mistérios no workshop, acha em produção.

## Como funciona

- Cada mistério vale 1–3 pontos dependendo da dificuldade
- Total possível: **32 pontos**
- Os mistérios estão distribuídos nos 15 programas .NSN e nos 4 DDMs
- Nenhum mistério está documentado em `legacy-docs/` (os docs estão desatualizados de propósito!)

## Regras de Negócio Escondidas (10)

Marque [x] quando encontrar:

- [x] **MYS-001** (★★): Um programa modifica silenciosamente o status do beneficiário baseado em um critério demográfico. Onde? Por quê?
  > ✅ **ENCONTRADO** — `CADBENEF.NSN#L163-L165`: beneficiários > 75 anos têm status forçado para 'S' (Suspenso) em qualquer inclusão ou alteração, sem notificação nem log de auditoria. O Manual Técnico 2008 documenta limite de dependentes mas **não menciona esta regra**. REGRAS-NEGOCIO-2012 também silencia sobre ela. → Ver `mysteries-found.md` MYS-017.

- [x] **MYS-002** (★): Um limite numérico está hardcoded no código mas contradiz a capacidade definida no DDM. Qual é o limite? Em qual programa?
  > ✅ **ENCONTRADO** — Trilha de contradições: `ARQUITETURA-1997` e `MANUAL-2008` documentam **máximo 3 dependentes**; `REGRAS-NEGOCIO-2012` suspeita que virou 5; `CADDEPEND.NSN#L56` confirma limite = **5**; `BENEFICIARIO.ddm#L42` define PE `max=10`. Três versões diferentes no mesmo sistema. → Ver `mysteries-found.md` MYS-020.

- [x] **MYS-003** (★★★): Uma variável misteriosa é usada em cálculos mas nunca foi documentada — ninguém sabe de onde veio a constante. Qual variável?
  > ✅ **ENCONTRADO** — `CADPROG.NSN#L67`: constante `0.347215` usada no cálculo `FATOR-K = 1.00 + (FATOR-REAJ × 0.347215)`. O DDM `PROGRAMA-SOCIAL.ddm#L46` tem campo `BG FATOR-K` com comentário `>>> NAO DOCUMENTADO <<<` e "ATENDE SOLICITACAO SENARC" sem detalhe. `REGRAS-NEGOCIO-2012 seção 6` cita explicitamente "Fator K (multiplicador de cálculo) — Marcos Antônio não soube explicar" como pendente de alta prioridade. Constante **nunca documentada em 27 anos**. → Ver `mysteries-found.md` MYS-016.

- [x] **MYS-004** (★★★): Em um mês específico do ano, o cálculo de benefício muda completamente. Qual mês? O que muda?
  > ✅ **ENCONTRADO** — `CALCBENF.NSN#L243-L260` e `BATCHPGT.NSN` duplicado: mês **12 (dezembro)** ativa cálculo diferenciado: `TIPO-PGTO = 'D'`, calcula 13° salário (`VLR-BASE × FATOR-REG × FATOR-IDADE`) e adiciona Abono Natalino de 15% para programas tipo 'A'. `MANUAL-2008 seção 3.3.1` menciona "Regras de cálculo do 13o benefício — A COMPLETAR". `REGRAS-NEGOCIO-2012 seção 6` lista como pendente de alta prioridade. → Ver `business-rules-catalog.md` BR-004.

- [x] **MYS-005** (★★★): O sistema usa uma técnica de arredondamento que causa perda sistemática de centavos. Qual técnica? Onde?
  > ✅ **ENCONTRADO** — `BATCHREL.NSN#L137`: código comentado `"NOTA: ARREDONDAMENTO DIFERE DO CALCBENF (ROUND VS TRUNCATE)"` — aplica `+0.005` antes de truncar (arredondamento bancário). `CALCBENF.NSN#L229` e `BATCHPGT.NSN`: apenas truncamento. `REGRAS-NEGOCIO-2012 RN-014` documenta "truncamento, não arredondamento" mas não menciona a divergência. Divergência causa discrepância nos totalizadores de relatório vs. pagamentos reais. → Ver `mysteries-found.md` MYS-002.

- [x] **MYS-006** (★★): Um tipo de desconto ignora uma regra de limite que se aplica a todos os outros. Qual tipo? Por quê?
  > ✅ **ENCONTRADO** — `CALCDSCT.NSN#L131-L137`: desconto **Judicial ('J')** tem `APLICA-TETO = FALSE` — isento do limite de 30% do valor bruto. Todos os outros tipos (P, I, S, A) estão sujeitos ao teto. `REGRAS-NEGOCIO-2012 RN-021` diz "Marcos Antônio mencionou que existe uma exceção para retenções judiciais — não foi possível confirmar no código". **Agora confirmado**. → Ver `business-rules-catalog.md` BR-001.

- [x] **MYS-007** (★): Certos CPFs são aceitos sem validação real. Quais? Isso é um bug ou feature?
  > ✅ **ENCONTRADO** — Dois mecanismos distintos:
  > 1. `VALBENEF.NSN#L197-L203`: CPF com todos dígitos iguais **iniciando por 000** → aceito como válido ("TESTE GOVERNO")
  > 2. `VALDOCS.NSN#L36-L43 + L113-L127`: **8 prefixos especiais** (000, 001, 002, 010, 011, 099, 100, 999) → bypass completo de TODA validação, zerando erros acumulados
  > `REGRAS-NEGOCIO-2012` e `MANUAL-2008` não mencionam nenhum desses mecanismos. Feature de teste que nunca foi removida. → Ver `mysteries-found.md` MYS-007 + MYS-021.

- [x] **MYS-008** (★): Beneficiários de uma região específica pulam TODAS as verificações de elegibilidade. Qual região?
  > ✅ **ENCONTRADO** — `VALELEG.NSN#L84-L88`: `IF #COD-REG = 99 → MOVE TRUE TO #ELEGIVEL → ESCAPE ROUTINE`. Região **99 (Internacional/Diplomático)** — elegível automaticamente, sem verificar renda, idade, documentação, status. `REGRAS-NEGOCIO-2012 seção 4 nota`: "identificado no código, sem explicação conhecida — suspeita-se que seja mecanismo de teste ou bypass administrativo implementado pelo Sr. Roberto Carlos". → Ver `mysteries-found.md` MYS-027.

- [x] **MYS-009** (★★): O processamento batch segue uma ordem que não é a mais lógica, mas que virou dependência de outros sistemas. Qual ordem?
  > ✅ **ENCONTRADO** — `BATCHPGT.NSN#L176-L178`: comentário explícito `"LEITURA EM ORDEM ALFABETICA POR CPF (OTIMIZACAO 1999) — NOTA: SISTEMAS DOWNSTREAM DEPENDEM DESTA ORDENACAO"`. `MANUAL-2008 seção 3.5.1` menciona "ordenação padrão (conforme descritor Adabas)" sem nomear e com nota HTML: "artefato da modelagem original de 1997 — alterar poderia causar divergências nos totalizadores". Sistemas downstream não identificados. → Ver `mysteries-found.md` MYS-026.

- [x] **MYS-010** (★★★): Um tipo de evento de auditoria é sistematicamente ocultado dos relatórios. Qual tipo? Isso é intencional ou bug?
  > ✅ **ENCONTRADO** — `RELAUDIT.NSN#L104-L107`: `IF AUDITORIA-V.ACAO = 'EX' → ADD 1 TO #QTD-FILTRADOS → ESCAPE TOP`. Ações de **exclusão ('EX') nunca aparecem** no relatório de auditoria. `AUDITORIA.ddm` nota2 confirma e instrui usar SYSAOS para ver exclusões. `ARQUITETURA-1997 seção 6.2` define que exclusões DEVEM gerar auditoria. Risco legal: **IN-TCU 63/2010**. Intencional ou não — desconhecido. → Ver `mysteries-found.md` MYS-019.

## Easter Eggs (3)

- [x] **EGG-001** (★): Um bloco de código comentado referencia uma política econômica dos anos 90 que nunca foi removida. Qual política?
  > ✅ **ENCONTRADO** — `CALCCORR.NSN#L59-L68`: bloco comentado com `"NAO REMOVER (HISTORICO)"` que ajusta índice acumulado para o período **Plano Verão (01/1989 a 01/1991)**, transição moeda Cruzado→Cruzeiro. Fatores: `× 2.7500` e `× 1.4289`. Responsável: "JOAO BATISTA - 15/03/2003". Nenhum dos três documentos de referência menciona este bloco. → Ver `mysteries-found.md` MYS-004.

- [x] **EGG-002** (★): Um programa tem uma função de validação especial que aceita certos documentos sem verificação. Parece um backdoor de teste. Onde?
  > ✅ **ENCONTRADO** — `VALDOCS.NSN#L113-L127`: sub-rotina `CHECK-DOC-ESPECIAL` carrega 8 prefixos CPF hardcoded (000, 001, 002, 010, 011, 099, 100, 999) — ao identificar qualquer um deles, seta `#CPF-OK = TRUE`, `#RESULTADO = 'V'` e **zera todos os erros acumulados** (`MOVE 0 TO #QTD-ERROS`), incluindo erros de RG e outros documentos já capturados. Backdoor amplo e silencioso. → Ver `mysteries-found.md` MYS-021.

- [x] **EGG-003** (★): Código morto referencia uma integração com uma empresa que não existe mais. Qual empresa?
  > ✅ **ENCONTRADO** — `BATCHCON.NSN#L218-L229`: bloco comentado com `"INTEGRACAO BANCO REAL - DESCONTINUADA"`, comentário `"BANCO REAL FOI ADQUIRIDO PELO SANTANDER EM 2007"`, mantido por `"MARCOS RIBEIRO - 18/09/2005"` para "referência histórica". Layout do Banco Real (CPF na posição 30-43, valor na 100-112) difere do BB. Banco Real deixou de existir há 19 anos. → Ver `mysteries-found.md` MYS-008.

## Inconsistências entre Documentação e Código (bônus)

- [x] **INC-001**: Um limite documentado diverge do que o código permite
  > ✅ **ENCONTRADO** — Trilha de inconsistências no limite de dependentes:
  > - `ARQUITETURA-1997 seção 3.2.1`: "campo BN-QT-DEPEND aceita valores de 0 a **3**"
  > - `MANUAL-2008 seção 3.2.1`: "máximo: **3** por titular"
  > - `REGRAS-NEGOCIO-2012 RN-004`: "máximo **3** — nota: conferir, pode ter sido alterado para 5"
  > - `CADDEPEND.NSN#L56`: `IF #NUM-DEP > 5 → LIMITE ATINGIDO` (**5**)
  > - `BENEFICIARIO.ddm#L42`: `GRP-DEPENDENTE PE max=10` (**10**)
  > Quatro respostas diferentes. O schema suporta 10; o código aceita 5; a documentação diz 3.

- [x] **INC-002**: O documento de arquitetura original não menciona uma estrutura de dados que foi adicionada depois
  > ✅ **ENCONTRADO** — Múltiplas estruturas não previstas:
  > - `ARQUITETURA-1997`: previa **3 DDMs** (BENEFICIARIO, PROGRAMA-SOCIAL, PAGAMENTO); o DDM **AUDITORIA (FNR 153)** criado em 2005 não estava no projeto. O próprio `ARQUITETURA-1997` tem comentário HTML oculto confirmando: *"O DDM AUDITORIA não constava no projeto original. Foi adicionado em 2005."*
  > - `MANUAL-2008 seção 2.3`: lista 3 DDMs, com nota `<!-- NOTA: DDM AUDITORIA não consta pois foi adicionado após a redação -->`
  > - Programas `CALCDSCT` (2015) e `RELAUDIT` (2005) não constam em nenhum planejamento documentado.

- [x] **INC-003**: Regras críticas de cálculo não aparecem em nenhum documento
  > ✅ **ENCONTRADO** — Três regras críticas sem documentação:
  > 1. **FATOR-K / 0.347215**: `CADPROG.NSN#L67` — `REGRAS-NEGOCIO-2012 seção 6` lista explicitamente como "pendente de levantamento — Marcos Antônio não soube explicar". Nunca documentada em 27 anos.
  > 2. **Fatores regionais (27 valores)**: `CALCBENF.NSN#L55-L82` — nenhum documento menciona os multiplicadores por estado (1.0–1.4). `REGRAS-NEGOCIO-2012 RN-013` documenta fórmula básica mas omite completamente os fatores regionais.
  > 3. **Faixas de renda e fatores multiplicadores**: `CALCBENF.NSN#L83-L98` — 5 faixas (R$300/600/1000/1500/9999) com fatores 1.0→0.4 não aparecem em nenhum documento de negócio.

- [x] **INC-004**: Dois programas usam métodos de arredondamento diferentes para o mesmo tipo de valor
  > ✅ **ENCONTRADO** — Divergência confirmada e auto-documentada pelo próprio código:
  > - `BATCHREL.NSN#L137`: comentário `"NOTA: ARREDONDAMENTO DIFERE DO CALCBENF (ROUND VS TRUNCATE)"` — aplica `+0.005` antes de truncar (arredondamento para cima em 0.5 centavo)
  > - `CALCBENF.NSN#L229`, `BATCHPGT.NSN`, `CALCCORR.NSN`: truncamento direto (`× 100 / 100`)
  > - `REGRAS-NEGOCIO-2012 RN-014`: documenta "truncamento, não arredondamento matemático" como regra canônica — mas não menciona a divergência no BATCHREL.
  > Impacto: totalizadores do relatório mensal divergem dos pagamentos reais por acúmulo de diferenças de 0.005 × 3.8M registros/mês.

## Pontuação

| Faixa        | Classificação                           |
| ------------ | --------------------------------------- |
| 26–32 pontos | Excelente — arqueologia completa!       |
| 18–25 pontos | Sólido — bom trabalho de investigação   |
| 10–17 pontos | Satisfatório — encontrou o básico       |
| 0–9 pontos   | Precisa melhorar — explore mais a fundo |

### Pontuação Calculada

| Categoria               | Itens                              | Pontos/item | Total         |
| ----------------------- | ---------------------------------- | ----------- | ------------- |
| Regras de Negócio (★)   | MYS-002, MYS-007, MYS-008          | 1           | 3             |
| Regras de Negócio (★★)  | MYS-001, MYS-006, MYS-009          | 2           | 6             |
| Regras de Negócio (★★★) | MYS-003, MYS-004, MYS-005, MYS-010 | 3           | 12            |
| Easter Eggs (★)         | EGG-001, EGG-002, EGG-003          | 1           | 3             |
| Inconsistências (bônus) | INC-001, INC-002, INC-003, INC-004 | 2           | 8             |
| **TOTAL**               | **17 itens**                       | —           | **32 / 32** 🏆 |

**Classificação: EXCELENTE — arqueologia completa!**

## Dicas

- Use **Copilot Chat** para perguntar sobre cada programa: _"Tem alguma lógica escondida neste código? Existe alguma condição que parece um workaround ou caso especial não documentado?"_
- Compare o que a **documentação diz** com o que o **código faz** — as inconsistências são intencionais
- Os DDMs também contêm pistas em seus comentários
- Se travar, levante a mão — o facilitador pode dar uma dica calibrada após 90 minutos

---

### Continuar a leitura

<table width="100%">
<tr>
<td width="50%" valign="top" align="left">
<sub><strong>← ANTERIOR</strong></sub><br/>
<a href="GUIDE.md"><strong>GUIDE do Estágio 1</strong></a><br/>
<sub>Passo a passo do estágio.</sub>
</td>
<td width="50%" valign="top" align="right">
<sub><strong>PRÓXIMO →</strong></sub><br/>
<a href="mysteries-found.md"><strong>mysteries-found.md</strong></a><br/>
<sub>Onde você registra os mistérios.</sub>
</td>
</tr>
</table>

<sub>↑ <a href="README.md">Voltar ao Kit PT-BR</a></sub>

