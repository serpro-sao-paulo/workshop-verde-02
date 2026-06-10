<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# Mapa de Dependências — SIFAP Legado

![ESTÁGIO 01 Arqueologia](https://img.shields.io/badge/ESTÁGIO-01%20Arqueologia-F25022?style=for-the-badge) ![TIPO Worksheet](https://img.shields.io/badge/TIPO-Worksheet-1A1A1A?style=for-the-badge) ![PREENCHA Durante S1](https://img.shields.io/badge/PREENCHA-Durante%20S1-737373?style=for-the-badge)

> 🗺 **Você está aqui:** [Kit PT-BR](../README.md) → [Estágio 1](README.md) → **dependency-map**

> **Para quem é isto?** Este é um **artefato preenchido pelo time** durante o Estágio 1 (Arqueologia).
>
> **O que você terá ao final do estágio:**
>
> 1. Este documento totalmente preenchido com os dados reais do legado SIFAP
> 2. Rastreabilidade para `01-arqueologia/legado-sifap/` (programas `.NSN` e DDMs)
> 3. Base de evidência usada nas EARS do Estágio 2 (`source_legacy:`)
>
> 📘 **Guia passo a passo:** [`GUIDE.md`](GUIDE.md).


> Use diagramas Mermaid para mapear as dependências entre programas Natural e DDMs Adabas.
> O objetivo é visualizar "quem chama quem" e "quem lê/escreve o quê".

## Como descobrir dependências

Análise completa dos 15 programas em escopo: BATCHCON, BATCHPGT, BATCHREL, CADBENF, CADDEPEND, CADPROG, CALCBENF, CALCCORR, CALCDSCT, CONSBENF, RELAUDIT, RELPGT, VALBENEF, VALDOCS, VALELEG.

- **CALLNAT:** 0 ocorrências (nenhuma chamada inter-programa).
- **INCLUDE:** 0 ocorrências.
- **PERFORM:** 21 sub-rotinas (vide tabela de dependências intra-programa).
- **READ/FIND/STORE/UPDATE:** 45 acessos a dados (vide tabela programa-para-dados).

## Diagrama de Dependências entre Programas

```mermaid
flowchart LR
  classDef program fill:#0f172a,stroke:#334155,color:#e2e8f0
  classDef data fill:#1e293b,stroke:#475569,color:#cbd5e1

  BATCHCON[BATCHCON]:::program
  BATCHPGT[BATCHPGT]:::program
  BATCHREL[BATCHREL]:::program
  CADBENEF[CADBENEF]:::program
  CADDEPEND[CADDEPEND]:::program
  CADPROG[CADPROG]:::program
  CALCBENF[CALCBENF]:::program
  CALCCORR[CALCCORR]:::program
  CALCDSCT[CALCDSCT]:::program
  CONSBENF[CONSBENF]:::program
  RELAUDIT[RELAUDIT]:::program
  RELPGT[RELPGT]:::program
  VALBENEF[VALBENEF]:::program
  VALDOCS[VALDOCS]:::program
  VALELEG[VALELEG]:::program

  BENEFICIARIO[(BENEFICIARIO)]:::data
  PAGAMENTO[(PAGAMENTO)]:::data
  PROGRAMA_SOCIAL[(PROGRAMA-SOCIAL)]:::data
  AUDITORIA[(AUDITORIA)]:::data
  WORK_FILE_1[(WORK FILE 1)]:::data

  BATCHCON -->|READ/FIND/UPDATE/STORE| AUDITORIA
  BATCHCON -->|READ/FIND/UPDATE| PAGAMENTO
  BATCHCON -->|READ| WORK_FILE_1

  BATCHPGT -->|READ/FIND/STORE| PAGAMENTO
  BATCHPGT -->|READ/FIND| BENEFICIARIO
  BATCHPGT -->|FIND| PROGRAMA_SOCIAL

  BATCHREL -->|READ/FIND| PAGAMENTO
  BATCHREL -->|FIND| BENEFICIARIO

  CADBENEF -->|FIND/STORE/UPDATE| BENEFICIARIO
  CADDEPEND -->|FIND/UPDATE| BENEFICIARIO
  CADPROG -->|FIND/STORE| PROGRAMA_SOCIAL

  CALCBENF -->|FIND/STORE| BENEFICIARIO
  CALCBENF -->|FIND| PROGRAMA_SOCIAL
  CALCBENF -->|STORE| PAGAMENTO

  CALCCORR -->|READ/UPDATE| PAGAMENTO
  CALCDSCT -->|FIND/UPDATE| PAGAMENTO
  CALCDSCT -->|FIND| BENEFICIARIO

  CONSBENF -->|FIND/READ| BENEFICIARIO
  CONSBENF -->|READ| PAGAMENTO

  RELAUDIT -->|READ| AUDITORIA

  RELPGT -->|READ| PAGAMENTO
  RELPGT -->|FIND| BENEFICIARIO

  VALELEG -->|FIND| BENEFICIARIO
  VALELEG -->|FIND| PROGRAMA_SOCIAL
```

## Diagrama de Fluxo de Dados (DDMs)

```mermaid
flowchart LR
 subgraph "Entrada de Dados"
 UI["Terminal 3270<br/>CADBENEF, CONSBENF<br/>CADDEPEND, CADPROG"]
 BATCH["Arquivos Batch<br/>BATCHPGT, BATCHREL<br/>BATCHCON"]
 end

 subgraph "Processamento"
 ONLINE["Programas Online<br/>CADBENEF, CADDEPEND<br/>CADPROG, CONSBENF"]
 CALC["Cálculos<br/>CALCBENF, CALCCORR<br/>CALCDSCT"]
 VALID["Validações<br/>VALBENEF, VALDOCS<br/>VALELEG"]
 BATCH_PROG["Batch<br/>BATCHPGT, BATCHREL<br/>BATCHCON"]
 REPORT["Relatórios<br/>RELAUDIT, RELPGT"]
 end

 subgraph "Armazenamento (Adabas)"
 DDM1[("BENEFICIARIO<br/>FNR 150")]
 DDM2[("PAGAMENTO<br/>FNR 152")]
 DDM3[("PROGRAMA-SOCIAL<br/>FNR 151")]
 DDM4[("AUDITORIA<br/>FNR 153")]
 end

 UI -->|lê/escreve| ONLINE
 BATCH -->|executa| BATCH_PROG
 ONLINE -->|valida| VALID
 BATCH_PROG -->|calcula| CALC
 CALC -->|escreve| DDM2
 BATCH_PROG -->|lê| DDM1
 ONLINE -->|consulta| DDM1
 BATCH_PROG -->|consulta| DDM3
 BATCH_PROG -->|registra| DDM4
 REPORT -->|lê| DDM4
```

## Tabela de Dependências Intra-Programa (PERFORM)

| Programa | Sub-rotina             | Arquivo      | Linha | Observação                              |
| -------- | ---------------------- | ------------ | ----- | --------------------------------------- |
| BATCHCON | GRAVA-AUDITORIA-DIVERG | BATCHCON.NSN | 199   | Auditoria de divergência                |
| BATCHCON | GRAVA-AUDITORIA-CONC   | BATCHCON.NSN | 220   | Auditoria de conciliação                |
| BATCHPGT | DET-FAIXA-RENDA-BATCH  | BATCHPGT.NSN | 251   | Determinação de faixa de renda          |
| BATCHREL | IMPRIME-CABECALHO      | BATCHREL.NSN | 186   | Impressão de cabeçalho                  |
| CADBENEF | VALIDA-CPF             | CADBENEF.NSN | 109   | Validação de CPF                        |
| CADPROG  | CONSULTA-PROG          | CADPROG.NSN  | 52    | Consulta de programa                    |
| CALCBENF | DET-FAIXA-RENDA        | CALCBENF.NSN | 204   | Determinação de faixa de renda          |
| CALCBENF | CALC-DESCONTOS         | CALCBENF.NSN | 267   | Cálculo de descontos                    |
| CALCCORR | CALC-INDICE-ACUM       | CALCCORR.NSN | 134   | Cálculo de índice acumulado             |
| CALCDSCT | CALC-CONTRIB-SOCIAL    | CALCDSCT.NSN | 101   | Cálculo de contribuição social          |
| CONSBENF | MASCARA-CPF            | CONSBENF.NSN | 101   | Mascaramento de CPF para exibição       |
| RELAUDIT | IMPRIME-CAB-AUDIT      | RELAUDIT.NSN | 157   | Impressão de cabeçalho de auditoria     |
| RELPGT   | IMPRIME-CABECALHO      | RELPGT.NSN   | 211   | Impressão de cabeçalho do relatório     |
| RELPGT   | IMPRIME-SUBTOTAL       | RELPGT.NSN   | 226   | Subtotal por programa (control-break)   |
| VALBENEF | VALIDA-CPF-COMPLETO    | VALBENEF.NSN | 120   | Validação completa de CPF               |
| VALBENEF | VALIDA-DATA            | VALBENEF.NSN | 130   | Validação de data                       |
| VALBENEF | VALIDA-NOME            | VALBENEF.NSN | 140   | Validação de nome                       |
| VALDOCS  | VALIDA-CPF-DOC         | VALDOCS.NSN  | 68    | Validação de CPF em documentos          |
| VALDOCS  | VALIDA-RG              | VALDOCS.NSN  | 78    | Validação de RG                         |
| VALDOCS  | CHECK-DOC-ESPECIAL     | VALDOCS.NSN  | 90    | Verificação de documentos especiais     |
| VALELEG  | VERIF-ELEG-ESPECIFICA  | VALELEG.NSN  | 229   | Verificação de elegibilidade específica |

## Tabela de Acessos a Dados (Programa → DDM)

| Programa  | DDM             | Operação | Arquivo       | Linha | Observação                             |
| --------- | --------------- | -------- | ------------- | ----- | -------------------------------------- |
| BATCHCON  | AUDITORIA       | READ     | BATCHCON.NSN  | 77    | Leitura sequencial de auditoria        |
| BATCHCON  | WORK FILE 1     | READ     | BATCHCON.NSN  | 103   | Leitura de arquivo de trabalho         |
| BATCHCON  | PAGAMENTO       | FIND     | BATCHCON.NSN  | 141   | Busca de registro de pagamento         |
| BATCHCON  | PAGAMENTO       | UPDATE   | BATCHCON.NSN  | 187   | Atualização de status                  |
| BATCHCON  | PAGAMENTO       | UPDATE   | BATCHCON.NSN  | 195   | Atualização de divergência             |
| BATCHCON  | PAGAMENTO       | UPDATE   | BATCHCON.NSN  | 203   | Atualização de conciliação             |
| BATCHCON  | AUDITORIA       | STORE    | BATCHCON.NSN  | 263   | Gravação de auditoria divergência      |
| BATCHCON  | AUDITORIA       | STORE    | BATCHCON.NSN  | 282   | Gravação de auditoria conciliação      |
| BATCHPGT  | PAGAMENTO       | READ     | BATCHPGT.NSN  | 160   | Leitura sequencial de pagamentos       |
| BATCHPGT  | BENEFICIARIO    | READ     | BATCHPGT.NSN  | 173   | Leitura sequencial de beneficiários    |
| BATCHPGT  | PAGAMENTO       | FIND     | BATCHPGT.NSN  | 191   | Busca de pagamento por CPF             |
| BATCHPGT  | PROGRAMA-SOCIAL | FIND     | BATCHPGT.NSN  | 204   | Busca de programa social               |
| BATCHPGT  | PAGAMENTO       | STORE    | BATCHPGT.NSN  | 332   | Gravação de novo pagamento             |
| BATCHREL  | PAGAMENTO       | READ     | BATCHREL.NSN  | 101   | Leitura sequencial para relatório      |
| BATCHREL  | BENEFICIARIO    | FIND     | BATCHREL.NSN  | 108   | Busca de beneficiário para relatório   |
| CADBENEF  | BENEFICIARIO    | FIND     | CADBENEF.NSN  | 147   | Busca para validação de duplicidade    |
| CADBENEF  | BENEFICIARIO    | STORE    | CADBENEF.NSN  | 219   | Gravação de novo beneficiário          |
| CADBENEF  | BENEFICIARIO    | FIND     | CADBENEF.NSN  | 223   | Busca para alteração                   |
| CADBENEF  | BENEFICIARIO    | UPDATE   | CADBENEF.NSN  | 235   | Atualização de beneficiário            |
| CADDEPEND | BENEFICIARIO    | FIND     | CADDEPEND.NSN | 45    | Busca de beneficiário titular          |
| CADDEPEND | BENEFICIARIO    | FIND     | CADDEPEND.NSN | 93    | Busca para alteração de dependente     |
| CADDEPEND | BENEFICIARIO    | FIND     | CADDEPEND.NSN | 107   | Busca para exclusão de dependente      |
| CADDEPEND | BENEFICIARIO    | UPDATE   | CADDEPEND.NSN | 117   | Atualização de dependente              |
| CADPROG   | PROGRAMA-SOCIAL | FIND     | CADPROG.NSN   | 72    | Busca para validação                   |
| CADPROG   | PROGRAMA-SOCIAL | STORE    | CADPROG.NSN   | 97    | Gravação de novo programa              |
| CADPROG   | PROGRAMA-SOCIAL | FIND     | CADPROG.NSN   | 103   | Busca para alteração                   |
| CALCBENF  | BENEFICIARIO    | FIND     | CALCBENF.NSN  | 143   | Busca de dados do beneficiário         |
| CALCBENF  | PROGRAMA-SOCIAL | FIND     | CALCBENF.NSN  | 160   | Busca de faixa de valor                |
| CALCBENF  | PAGAMENTO       | STORE    | CALCBENF.NSN  | 296   | Gravação de cálculo                    |
| CALCCORR  | PAGAMENTO       | READ     | CALCCORR.NSN  | 116   | Leitura de pagamento para correção     |
| CALCCORR  | PAGAMENTO       | UPDATE   | CALCCORR.NSN  | 153   | Atualização com correção               |
| CALCDSCT  | PAGAMENTO       | FIND     | CALCDSCT.NSN  | 80    | Busca de pagamento para desconto       |
| CALCDSCT  | BENEFICIARIO    | FIND     | CALCDSCT.NSN  | 94    | Busca de tipo de desconto              |
| CALCDSCT  | BENEFICIARIO    | FIND     | CALCDSCT.NSN  | 111   | Busca de limite de desconto            |
| CALCDSCT  | PAGAMENTO       | FIND     | CALCDSCT.NSN  | 185   | Segunda busca de pagamento             |
| CALCDSCT  | PAGAMENTO       | UPDATE   | CALCDSCT.NSN  | 187   | Atualização com desconto aplicado      |
| CONSBENF  | BENEFICIARIO    | FIND     | CONSBENF.NSN  | 79    | Busca por CPF exato                    |
| CONSBENF  | BENEFICIARIO    | FIND     | CONSBENF.NSN  | 83    | Busca por padrão de nome               |
| CONSBENF  | PAGAMENTO       | READ     | CONSBENF.NSN  | 141   | Leitura de pagamentos vinculados       |
| RELAUDIT  | AUDITORIA       | READ     | RELAUDIT.NSN  | 89    | Leitura sequencial de auditoria        |
| RELPGT    | PAGAMENTO       | READ     | RELPGT.NSN    | 88    | Leitura por competência para relatório |
| RELPGT    | BENEFICIARIO    | FIND     | RELPGT.NSN    | 116   | Busca de nome/UF do beneficiário       |
| VALELEG   | BENEFICIARIO    | FIND     | VALELEG.NSN   | 77    | Busca de dados de elegibilidade        |
| VALELEG   | PROGRAMA-SOCIAL | FIND     | VALELEG.NSN   | 97    | Busca de regras de elegibilidade       |
|           |                 |          |               |       |
|           |                 |          |               |       |
|           |                 |          |               |       |
|           |                 |          |               |       |

## Dependências Circulares

Nenhuma encontrada. Todos os programas do escopo são acíclicos.

## Programas Órfãos

Todos os 15 programas no escopo **são órfãos no grafo inter-programa** (nenhum CALLNAT/INCLUDE). Todos funcionam como **pontos de entrada** (online, batch ou utilities).

Classificação por tipo:
- **Batch:** BATCHCON, BATCHPGT, BATCHREL
- **Online/CRUD:** CADBENEF, CADDEPEND, CADPROG, CONSBENF
- **Cálculo:** CALCBENF, CALCCORR, CALCDSCT
- **Validação:** VALBENEF, VALDOCS, VALELEG
- **Relatório:** RELAUDIT, RELPGT

## Métricas Consolidadas

| Métrica                                         | Valor                                                                |
| ----------------------------------------------- | -------------------------------------------------------------------- |
| Programas analisados                            | 15                                                                   |
| Arestas inter-programa (CALLNAT/INCLUDE)        | 0                                                                    |
| Dependências intra-programa (PERFORM)           | 21                                                                   |
| Acessos programa → DDM (READ/FIND/STORE/UPDATE) | 45                                                                   |
| DDMs/arquivos únicos acessados                  | 5 (BENEFICIARIO, PAGAMENTO, PROGRAMA-SOCIAL, AUDITORIA, WORK FILE 1) |
| Programa mais conectado (data access)           | BATCHCON (8 acessos)                                                 |
| DDM mais acessado                               | PAGAMENTO (16 acessos)                                               |
| Dependências circulares                         | 0                                                                    |
| Referências quebradas                           | 0                                                                    |

---

### Continuar a leitura

<table width="100%">
<tr>
<td width="50%" valign="top" align="left">
<sub><strong>← ANTERIOR</strong></sub><br/>
<a href="business-rules-catalog.md"><strong>business-rules-catalog.md</strong></a><br/>
<sub>Catálogo de regras.</sub>
</td>
<td width="50%" valign="top" align="right">
<sub><strong>PRÓXIMO →</strong></sub><br/>
<a href="discovery-report.md"><strong>discovery-report.md</strong></a><br/>
<sub>Síntese final.</sub>
</td>
</tr>
</table>

<sub>↑ <a href="README.md">Voltar ao Kit PT-BR</a></sub>

