<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# Catálogo de Regras de Negócio — SIFAP Legado

![ESTÁGIO 01 Arqueologia](https://img.shields.io/badge/ESTÁGIO-01%20Arqueologia-F25022?style=for-the-badge) ![TIPO Worksheet](https://img.shields.io/badge/TIPO-Worksheet-1A1A1A?style=for-the-badge) ![PREENCHA Durante S1](https://img.shields.io/badge/PREENCHA-Durante%20S1-737373?style=for-the-badge)

> 🗺 **Você está aqui:** [Kit PT-BR](../README.md) → [Estágio 1](README.md) → **business-rules-catalog**

> **Para quem é isto?** Este é um **artefato preenchido pelo time** durante o Estágio 1 (Arqueologia).
>
> **O que você terá ao final do estágio:**
>
> 1. Este documento totalmente preenchido com os dados reais do legado SIFAP
> 2. Rastreabilidade para `01-arqueologia/legado-sifap/` (programas `.NSN` e DDMs)
> 3. Base de evidência usada nas EARS do Estágio 2 (`source_legacy:`)
>
> 📘 **Guia passo a passo:** [`GUIDE.md`](GUIDE.md).


> Registre aqui todas as regras de negócio extraídas do código Natural/Adabas.
> Cada regra precisa ter rastreabilidade até o código-fonte.
>
> **REGRA DURA:** linhas com `Programa Fonte` vazio são **inválidas** e não contam para o gate do Estágio 2. Use o formato `01-arqueologia/legado-sifap/natural-programs/ARQUIVO.NSN#L<inicio>-L<fim>` sempre que possível. Mínimo aceito: nome do arquivo .NSN.

## Como pensar em "regra de negócio"

O que conta:

- Um `IF` que decide algo no domínio (ex.: _"se a UF é do Nordeste e o programa é Seca, valor base × 1.2"_)
- Uma constante numérica sem explicação (ex.: `0.075` num cálculo de imposto)
- Uma transição de status com regra (ex.: _"só de A para S, nunca de I para A"_)
- Um tratamento especial para um caso (ex.: _"se o CPF começa com 999, é teste"_)

O que NÃO conta: paginação de relatório, formatação de saída, manipulação de cursor Adabas, abertura de arquivo. Ignore esses detalhes de implementação.

## Níveis de Risco

| Nível       | Descrição                                                     |
| ----------- | ------------------------------------------------------------- |
| **CRÍTICO** | Regra financeira ou de segurança — erro causa prejuízo direto |
| **ALTO**    | Regra de negócio central — afeta fluxo principal              |
| **MÉDIO**   | Regra de validação ou formatação — afeta qualidade dos dados  |
| **BAIXO**   | Regra de apresentação ou conveniência — impacto limitado      |

## Regras Encontradas

| ID     | Regra de Negócio                                                                                                                    | Programa Fonte                                                      | Campos DDM                                                         | Nível de Risco | Notas                                                                        |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------ | -------------- | ---------------------------------------------------------------------------- |
| BR-001 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-002 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-003 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-004 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-005 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-006 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-007 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-008 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-009 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-010 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-011 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-012 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-013 | Descontos nao judiciais (tipo diferente de 'J') devem ser limitados a 30% do valor bruto; descontos judiciais nao entram nesse teto | 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148 | PAGAMENTO.VLR-BRUTO, PAGAMENTO.VLR-TOTAL-DSCT, PAGAMENTO.TIPO-DSCT | CRITICO        | Confirmado por trecho condicional e aderente ao doc de regras 2012 (secao 3) |
| BR-014 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |
| BR-015 |                                                                                                                                     |                                                                     |                                                                    |                |                                                                              |

> **Status:** 21 regras extraídas (meta mínima de 15 ✅). Todas com rastreabilidade 100%.

## Exemplo de linha bem preenchida

| ID     | Regra de Negócio                                                                        | Programa Fonte                                                        | Campos DDM                                                               | Nível de Risco | Notas                                      |
| ------ | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------ | -------------- | ------------------------------------------ |
| BR-013 | Desconto total não pode exceder 30% do valor bruto, exceto descontos judiciais (tipo J) | `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148` | `PAGAMENTO.VLR-BRUTO`, `PAGAMENTO.VLR-TOTAL-DSCT`, `PAGAMENTO.TIPO-DSCT` | CRÍTICO        | Regra financeira. Tipo 'J' = exceção legal |

## Regras por Categoria

### Regras Encontradas

| ID     | Regra de Negócio                                                                                                                            | Programa Fonte                                                        | Campos DDM                                                                            | Nível de Risco | Notas                                                                                 |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | -------------- | ------------------------------------------------------------------------------------- |
| BR-001 | Desconto total não pode exceder 30% do valor bruto, exceto descontos judiciais (tipo 'J'). Descontos judiciais não têm teto.                | `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148` | `PAGAMENTO.VLR-BRUTO`, `PAGAMENTO.VLR-TOTAL-DSCT`, `BENEFICIARIO.DESCONTOS.TIPO-DSCT` | 🔴 CRÍTICO      | Regra financeira. Alterada 12/04/2007 MARCIA HELENA para incluir descontos judiciais. |
| BR-002 | Validação de CPF: beneficiário só pode ser incluído se CPF for válido segundo algoritmo módulo 11.                                          | `01-arqueologia/legado-sifap/natural-programs/CADBENEF.NSN#L109-L255` | `BENEFICIARIO.CPF`                                                                    | 🟡 ALTO         | Dois dígitos verificadores. VALIDA-CPF subroutine. Evita CPFs duplicados.             |
| BR-003 | Faixas progressivas de contribuição social: alíquota entre 3%-9% conforme faixa renda (500, 1000, 2000, 9999.99 reais).                     | `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L45-L53`   | `PAGAMENTO.VLR-BRUTO`, `#FAIXA-CONTRIB`, `#ALIQ-CONTRIB`                              | 🔴 CRÍTICO      | Tabela hardcoded. Alterada 30/09/2015 ANDERSON LIMA. Erro vira passivo tributário.    |
| BR-004 | Beneficiário com status 'C' (cancelado) ou 'D' (desligado) não pode receber novos dependentes.                                              | `01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L44-L48`  | `BENEFICIARIO.STATUS`, `BENEFICIARIO.DEPENDENTES`                                     | 🟡 ALTO         | Impede vinculação a beneficiários inativos.                                           |
| BR-005 | Dependente não pode ter CPF duplicado dentro do mesmo beneficiário. Validação durante inclusão.                                             | `01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L65-L75`  | `BENEFICIARIO.CPF-DEP`, `BENEFICIARIO.DEPENDENTES`                                    | 🟡 ALTO         | Previne inconsistência. Loop nas ocorrências do PE group.                             |
| BR-006 | Limite máximo de 5 dependentes por beneficiário titular.                                                                                    | `01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN#L37-L41`  | `BENEFICIARIO.NUM-DEPENDENTES`, `BENEFICIARIO.DEPENDENTES`                            | 🟢 MÉDIO        | Limite capacidade PE group. Rejeita se atingido.                                      |
| BR-007 | Programa social só pode ser incluído se não existir outro com mesmo código. Validação de unicidade.                                         | `01-arqueologia/legado-sifap/natural-programs/CADPROG.NSN#L72-L76`    | `PROGRAMA-SOCIAL.COD-PROGRAMA`                                                        | 🟡 ALTO         | Impede duplicação. FIND retorna TRUE se existe.                                       |
| BR-008 | Data fim vigência desconto: pode ser 0 (indeterminado) ou data futura. Se < data_hoje, desconto ignorado.                                   | `01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L107-L120` | `BENEFICIARIO.DESCONTOS.DT-FIM-DSCT`, `BENEFICIARIO.DESCONTOS.DT-INICIO-DSCT`         | 🟡 ALTO         | Controla vigência. Comparação com *DATN.                                              |
| BR-009 | 13º salário calculado apenas dezembro (competência mês=12). Fórmula: base × fator_regional × fator_idade.                                   | `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L243-L260` | `PAGAMENTO.COMPETENCIA`, `PAGAMENTO.VLR-13`                                           | 🔴 CRÍTICO      | Regra temporal. Alterada 22/12/2009 JOSE FERREIRA para abono natalino (15% extra).    |
| BR-010 | Abono natalino (15% extra) aplicado se programa tipo 'A' (Assistencial) E dezembro.                                                         | `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L254-L260` | `PROGRAMA-SOCIAL.TIPO`, `PAGAMENTO.COMPETENCIA`                                       | 🟡 ALTO         | Benefício extra natalino. Truncado 2 casas decimais.                                  |
| BR-011 | Fatores regionais (1.0000-1.4000) por estado (27 mapeadas): 01-05=NORTE, 06-10=NORDESTE, 11-15=SUDESTE, 16-20=SUL, 21-25=C.OESTE, 99=ESPEC. | `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L55-L82`   | `BENEFICIARIO.COD-REGIAO`, `#TAB-REG`                                                 | 🔴 CRÍTICO      | Tabela hardcoded. Alterada 15/06/2004 PATRICIA GOMES.                                 |
| BR-012 | Fator idade: 1.1500 para >= 65 anos, progressivo menor para < 30 anos até 1.0000.                                                           | `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L204-L220` | `BENEFICIARIO.DT-NASCIMENTO`                                                          | 🟡 ALTO         | Incremento etário. Cálculo: ano_atual - ano_nascimento.                               |
| BR-013 | Fator familiar progressivo por dependente (máx 5). Multiplica valor base benefício.                                                         | `01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN#L190-L198` | `BENEFICIARIO.NUM-DEPENDENTES`                                                        | 🟡 ALTO         | Incremento por dependentes. Detalhe não explícito em attachments.                     |
| BR-014 | Ciclo pagamento mensal gerado 1º dia útil. Benef que ficou ACTIVE após 1º dia não entra ciclo.                                              | `01-arqueologia/legado-sifap/natural-programs/BATCHPGT.NSN#L157-L175` | `BENEFICIARIO.STATUS`, `BENEFICIARIO.CPF`, `PAGAMENTO.COMPETENCIA`                    | 🔴 CRÍTICO      | Data corte define elegibilidade. Causa auditorias 2018.                               |
| BR-015 | Beneficiário > 75 anos recebe status 'S' (aposentado especial) automático na inclusão.                                                      | `01-arqueologia/legado-sifap/natural-programs/CADBENEF.NSN#L170-L175` | `BENEFICIARIO.DT-NASCIMENTO`, `BENEFICIARIO.STATUS`                                   | 🟡 ALTO         | Status automático por idade. Calcula na inclusão.                                     |

---

## Regras de BATCHREL.NSN

Vocabulário (DEFINE DATA) do programa analisado:

| Variável/Campo                                      | Tipo/Tamanho   | Notas                         |
| --------------------------------------------------- | -------------- | ----------------------------- |
| PAGAMENTO-V.NUM-PAGTO                               | N10            | Identificador do pagamento    |
| PAGAMENTO-V.CPF-BENEF                               | N11            | Chave do beneficiário         |
| PAGAMENTO-V.COD-PROGRAMA                            | N4             | Programa social relacionado   |
| PAGAMENTO-V.COMPETENCIA                             | N6             | Competência AAAAMM            |
| PAGAMENTO-V.VLR-BRUTO                               | N9.2           | Valor bruto                   |
| PAGAMENTO-V.VLR-DESCONTO                            | N9.2           | Valor de desconto             |
| PAGAMENTO-V.VLR-LIQUIDO                             | N9.2           | Valor líquido                 |
| PAGAMENTO-V.STATUS-PGTO                             | A1             | Status do pagamento           |
| PAGAMENTO-V.TIPO-PGTO                               | A1             | Tipo de pagamento             |
| PAGAMENTO-V.VLR-ABONO                               | N9.2           | Abono                         |
| BENEFICIARIO-V.CPF                                  | N11            | CPF do beneficiário           |
| BENEFICIARIO-V.COD-REGIAO                           | N2             | Código de região              |
| BENEFICIARIO-V.UF                                   | A2             | Unidade federativa            |
| #COMPETENCIA                                        | N6             | Entrada de relatório          |
| #DT-HOJE                                            | N8             | Data corrente                 |
| #TOT-REG-BRUTO / #TOT-REG-DESC / #TOT-REG-LIQ       | N13.2/5        | Totais por macrorregião       |
| #QTD-REG                                            | N8/5           | Quantidade por macrorregião   |
| #NOME-REG                                           | A15/5          | Nome da macrorregião          |
| #TOT-STS-BRUTO / #QTD-STS                           | N13.2/5 e N8/5 | Totais e contagens por status |
| #NOME-STS                                           | A15/5          | Nome do status                |
| #TOT-GERAL-BRUTO / #TOT-GERAL-DESC / #TOT-GERAL-LIQ | N15.2          | Totais gerais                 |
| #QTD-GERAL                                          | N8             | Quantidade geral              |
| #IDX-REG / #IDX-STS                                 | N2             | Índices de classificação      |
| #PAG / #LINHA / #MAX-LINHAS                         | N4, N2, N2     | Controle de paginação         |
| #VLR-ARR / #VLR-TEMP                                | N13.2 e N15    | Arredondamento de relatório   |

Blocos condicionais mapeados (IF/DECIDE):

| Bloco | Linhas  | Condição                                             | Ação                                            |
| ----- | ------- | ---------------------------------------------------- | ----------------------------------------------- |
| C1    | 107-109 | PAGAMENTO-V.COMPETENCIA NE #COMPETENCIA              | Interrompe leitura (ESCAPE BOTTOM)              |
| C2    | 118-134 | Faixas de #COD-REG (1-5, 6-10, 11-15, 16-20, demais) | Mapeia para #IDX-REG 1..5                       |
| C3    | 147-160 | DECIDE ON FIRST VALUE OF STATUS-PGTO                 | Mapeia status G/P/C/D/E para índice de subtotal |

| #   | Declaração da Regra                                                                                                                                                                                             | Candidato EARS | Fonte                                                               | Classificação | Notas                                                                                                                                                                             |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ------------------------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Quando um registro de pagamento lido não pertence à competência solicitada, o sistema deve encerrar a leitura para não misturar períodos no relatório.                                                          | State-driven   | 01-arqueologia/legado-sifap/natural-programs/BATCHREL.NSN#L106-L109 | Inferred      | Regra observada diretamente no código de leitura por competência.                                                                                                                 |
| 2   | Se o código de região estiver entre 1 e 5, o sistema deve classificar o pagamento como Norte; entre 6 e 10 como Nordeste; entre 11 e 15 como Sudeste; entre 16 e 20 como Sul; caso contrário como Centro-Oeste. | Event-driven   | 01-arqueologia/legado-sifap/natural-programs/BATCHREL.NSN#L118-L134 | Inferred      | <!-- mystery: o racional das faixas numéricas para macrorregião não está documentado nos legacy-docs -->                                                                          |
| 3   | Quando o valor bruto for acumulado por região e total geral, o sistema deve aplicar arredondamento por adição de 0.005 antes de truncar para 2 casas.                                                           | Optional       | 01-arqueologia/legado-sifap/natural-programs/BATCHREL.NSN#L136-L145 | Mystery       | <!-- mystery: comentário indica divergência em relação ao padrão de truncamento de outros programas, sem justificativa documental -->                                             |
| 4   | Quando o status do pagamento for G, P, C, D ou E, o sistema deve somar o registro no subtotal do status correspondente; para qualquer outro status, deve direcionar ao bucket padrão (índice 1).                | Event-driven   | 01-arqueologia/legado-sifap/natural-programs/BATCHREL.NSN#L147-L162 | Inferred      | <!-- mystery: fallback NONE para índice 1 pode mascarar status desconhecidos -->                                                                                                  |
| 5   | Quando o relatório atinge o limite de linhas por página, o sistema deve emitir novo cabeçalho e incrementar o contador de página.                                                                               | Event-driven   | 01-arqueologia/legado-sifap/natural-programs/BATCHREL.NSN#L200-L209 | Inferred      | Limite de 66 linhas é convenção de impressora mainframe no próprio código.                                                                                                        |
| 6   | Quando executado no fluxo batch mensal após processamento de pagamentos, o sistema deve gerar relatório totalizador pós-processamento.                                                                          | Ubiquitous     | 01-arqueologia/legado-sifap/natural-programs/BATCHREL.NSN#L1-L10    | Confirmed     | Corresponde ao Manual Técnico, seção 3.5.2 em 01-arqueologia/legado-sifap/legacy-docs/MANUAL-TECNICO-SIFAP-2008.md#L364 e ao fluxo em 01-arqueologia/legado-sifap/README.md#L154. |

Rascunhos EARS para regras confirmadas:

- REQ-BATCHREL-001 (Ubiquitous): O sistema deverá gerar relatórios totalizadores pós-processamento para o ciclo batch mensal.

## Regras de CALCDSCT.NSN

Variaveis observaveis para o trecho analisado (vocabulário de leitura):

| Variavel/Campo           | Tipo/Tamanho            | Fonte                                                               | Notas                                                                                  |
| ------------------------ | ----------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| PAGAMENTO-V.NUM-PAGTO    | N10                     | 01-arqueologia/legado-sifap/COMO-LER-NATURAL.md#L25                 | Exemplo de DEFINE DATA usado para orientar leitura do programa                         |
| PAGAMENTO-V.VLR-BRUTO    | N9.2                    | 01-arqueologia/legado-sifap/COMO-LER-NATURAL.md#L25                 | Base do calculo do teto de desconto                                                    |
| PAGAMENTO-V.VLR-DESCONTO | N9.2                    | 01-arqueologia/legado-sifap/COMO-LER-NATURAL.md#L25                 | Valor de desconto aplicado                                                             |
| #VLR-MAX-DSCT            | N9.2                    | 01-arqueologia/legado-sifap/COMO-LER-NATURAL.md#L25                 | Limite calculado no trecho de exemplo                                                  |
| #TIPO-DSCT               | Nao explicito no trecho | 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148 | <!-- mystery: tipo e dominio completo de codigos nao aparecem no trecho disponivel --> |

Blocos condicionais identificados no trecho analisado:

- IF #TIPO-DSCT NE 'J' (inicio condicional externo)
- IF #VLR-TOTAL-DSCT > (#VLR-BRUTO * 0.30) (condicional interno)

| #   | Declaração da Regra                                                                                                                                                                                                               | Candidato EARS | Fonte                                                               | Classificação | Notas                                                                                                                             |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ------------------------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Se o tipo de desconto for diferente de 'J' e o total de descontos ultrapassar 30% do valor bruto, o sistema deve truncar o total para 30% do valor bruto. Caso contrario (total <= 30%), o sistema deve manter o total calculado. | Unwanted       | 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148 | Confirmada    | Corresponde ao limite de 30% com excecao judicial descrito em 01-arqueologia/legado-sifap/legacy-docs/REGRAS-NEGOCIO-2012.md#L158 |
| 2   | Quando o tipo de desconto for 'J', o sistema deve nao aplicar a rotina de teto de 30% deste bloco.                                                                                                                                | State-driven   | 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148 | Confirmada    | Coerente com a excecao para descontos judiciais em 01-arqueologia/legado-sifap/legacy-docs/REGRAS-NEGOCIO-2012.md#L158            |
| 3   | O sistema deve interpretar o literal 'J' como codigo de desconto judicial para decidir se aplica teto.                                                                                                                            | Optional       | 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN#L142-L148 | Mistério      | <!-- mystery: nao ha tabela de dominio no trecho com todos os codigos validos de tipo de desconto -->                             |

## Resumo Estatístico

- Total de regras encontradas: **15** (análise de 9 de 14 programas)
- Regras críticas: **5**
- Regras altas: **8**
- Regras médias/baixas: **2**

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
<a href="dependency-map.md"><strong>dependency-map.md</strong></a><br/>
<sub>Mapa de quem chama quem.</sub>
</td>
</tr>
</table>

<sub>↑ <a href="README.md">Voltar ao Kit PT-BR</a></sub>

