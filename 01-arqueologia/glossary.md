<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# Glossário do SIFAP Legado

![ESTÁGIO 01 Arqueologia](https://img.shields.io/badge/ESTÁGIO-01%20Arqueologia-F25022?style=for-the-badge) ![TIPO Worksheet](https://img.shields.io/badge/TIPO-Worksheet-1A1A1A?style=for-the-badge) ![PREENCHA Durante S1](https://img.shields.io/badge/PREENCHA-Durante%20S1-737373?style=for-the-badge)

> 🗺 **Você está aqui:** [Kit PT-BR](../README.md) → [Estágio 1](README.md) → **glossary**

> **Para quem é isto?** Este é um **artefato preenchido pelo time** durante o Estágio 1 (Arqueologia).
>
> **O que você terá ao final do estágio:**
>
> 1. Este documento totalmente preenchido com os dados reais do legado SIFAP
> 2. Rastreabilidade para `01-arqueologia/legado-sifap/` (programas `.NSN` e DDMs)
> 3. Base de evidência usada nas EARS do Estágio 2 (`source_legacy:`)
>
> 📘 **Guia passo a passo:** [`GUIDE.md`](GUIDE.md).


> Preencha esta tabela com todos os termos, abreviações e siglas encontrados no código Natural/Adabas.
> **Meta: no mínimo 30 termos.**

## Por que isso importa

Sistemas legados têm vocabulário próprio que ninguém documenta em lugar nenhum — só está no nome das variáveis. Se o time do Estágio 2 não souber o que `DSCT`, `BENF`, `PE` ou `CTC` significam, vai escrever uma spec sobre o que ele _acha_ que isso significa. Glossário é o que evita esse desencontro.

## Como preencher

- **Termo**: a abreviação ou sigla exatamente como aparece no código
- **Expansão**: o significado completo do termo
- **Programa**: em qual arquivo `.NSN` ou `.ddm` o termo foi encontrado
- **Contexto**: breve explicação de como/onde o termo é usado

## Dica de extração

Prompt útil no Copilot Chat (cole o conteúdo de 2–3 arquivos `.NSN` no chat antes):

> _"Liste todas as abreviações e siglas usadas neste código Natural. Para cada uma, sugira a expansão e marque com 'CONFIRMADO' ou 'HIPÓTESE'."_

## Termos encontrados

> **Legenda:** ✅ CONFIRMADO = expansão comprovada por comentário no código ou documentação | 🔶 HIPÓTESE = expansão inferida por contexto, requer validação

### Prefixos de Nomes de Programa

| #   | Termo   | Expansão              | Programa                     | Contexto                                                       |
| --- | ------- | --------------------- | ---------------------------- | -------------------------------------------------------------- |
| 1   | `BATCH` | Processamento em Lote | BATCHPGT, BATCHREL, BATCHCON | ✅ Cabeçalho BATCHPGT: _"GERACAO MENSAL DE PAGAMENTOS EM LOTE"_ |
| 2   | `CAD`   | Cadastro              | CADBENEF, CADDEPEND, CADPROG | ✅ Cabeçalho CADBENEF: _"CADASTRO DE BENEFICIARIO"_             |
| 3   | `CALC`  | Cálculo               | CALCBENF, CALCDSCT, CALCCORR | ✅ Cabeçalho CALCBENF: _"CALCULO VALOR BENEFICIO MENSAL"_       |
| 4   | `CONS`  | Consulta              | CONSBENF                     | ✅ Cabeçalho CONSBENF: _"CONSULTA DADOS BENEFICIARIO"_          |
| 5   | `REL`   | Relatório             | RELAUDIT                     | ✅ Cabeçalho RELAUDIT: _"RELATORIO TRILHA AUDITORIA"_           |
| 6   | `VAL`   | Validação             | VALBENEF, VALDOCS, VALELEG   | ✅ Cabeçalho VALBENEF: _"VALIDACAO DADOS CADASTRAIS"_           |

### Sufixos de Nomes de Programa

| #   | Termo    | Expansão        | Programa                               | Contexto                                                   |
| --- | -------- | --------------- | -------------------------------------- | ---------------------------------------------------------- |
| 7   | `BENEF`  | Beneficiário    | CADBENEF, CALCBENF, CONSBENF, VALBENEF | ✅ Universal nos cabeçalhos                                 |
| 8   | `PGT`    | Pagamento       | BATCHPGT                               | ✅ Cabeçalho: _"GERACAO MENSAL DE PAGAMENTOS"_              |
| 9   | `CON`    | Conciliação     | BATCHCON                               | ✅ Cabeçalho: _"CONCILIACAO PAGAMENTOS X RETORNO BANCARIO"_ |
| 10  | `REL`    | Relatório       | BATCHREL                               | ✅ Cabeçalho: _"GERACAO RELATORIOS CONSOLIDADOS"_           |
| 11  | `DSCT`   | Desconto        | CALCDSCT                               | ✅ Cabeçalho: _"CALCULO DESCONTOS E DEDUCOES"_              |
| 12  | `CORR`   | Correção        | CALCCORR                               | ✅ Cabeçalho: _"CALCULO CORRECAO RETROATIVA"_               |
| 13  | `DEPEND` | Dependente      | CADDEPEND                              | ✅ Cabeçalho: _"CADASTRO DE DEPENDENTES"_                   |
| 14  | `PROG`   | Programa Social | CADPROG                                | ✅ Cabeçalho: _"CADASTRO PROGRAMAS SOCIAIS"_                |
| 15  | `ELEG`   | Elegibilidade   | VALELEG                                | ✅ Cabeçalho: _"VALIDACAO ELEGIBILIDADE BENEFICIARIO"_      |
| 16  | `DOCS`   | Documentos      | VALDOCS                                | ✅ Cabeçalho: _"VALIDACAO DE DOCUMENTOS DO BENEFICIARIO"_   |
| 17  | `AUDIT`  | Auditoria       | RELAUDIT                               | ✅ Cabeçalho: _"RELATORIO TRILHA AUDITORIA"_                |

### Abreviações de Campos (Domínio)

| #   | Termo     | Expansão                                        | Programa                          | Contexto                                                                      |
| --- | --------- | ----------------------------------------------- | --------------------------------- | ----------------------------------------------------------------------------- |
| 18  | `VLR`     | Valor                                           | Todos                             | ✅ VLR-BASE, VLR-BRUTO, VLR-LIQUIDO, VLR-DESCONTO — universal                  |
| 19  | `DT`      | Data                                            | Todos                             | ✅ DT-NASCIMENTO, DT-HOJE, DT-GERACAO — universal                              |
| 20  | `HR`      | Hora                                            | BATCHCON, RELAUDIT, AUDITORIA.ddm | ✅ HR-GERACAO, HR-EVENTO, HR-INCLUSAO                                          |
| 21  | `QTD`     | Quantidade                                      | Todos                             | ✅ QTD-ERROS, QTD-GERADOS, QTD-DEPENDENTES                                     |
| 22  | `COD`     | Código                                          | Todos                             | ✅ COD-REGIAO, COD-PROGRAMA, COD-BANCO                                         |
| 23  | `NUM`     | Número                                          | Todos                             | ✅ NUM-PAGTO, NUM-CPF, NUM-INSCRICAO                                           |
| 24  | `SIT`     | Situação                                        | BENEFICIARIO.ddm, PAGAMENTO.ddm   | ✅ SIT-PAGAMENTO, SIT-BENEFICIARIO, SIT-PROGRAMA                               |
| 25  | `MOT`     | Motivo                                          | BENEFICIARIO.ddm, PAGAMENTO.ddm   | ✅ MOT-SITUACAO, MOT-CANCELAMENTO                                              |
| 26  | `IND`     | Indicador / Índice                              | CALCCORR, BENEFICIARIO.ddm        | ✅ IND-CORRIGIDO (S/N), IND-BIOMETRIA; IND-ACUM = índice IPCA acumulado        |
| 27  | `PCT`     | Percentual                                      | CALCDSCT, PROGRAMA-SOCIAL.ddm     | ✅ PCT-DSCT, PCT-REAJUSTE-ANUAL                                                |
| 28  | `REAJ`    | Reajuste                                        | CALCBENF, PROGRAMA-SOCIAL.ddm     | ✅ FATOR-REAJUSTE, PCT-REAJUSTE-ANUAL                                          |
| 29  | `COMP`    | Competência (mês de referência)                 | BATCHPGT, BATCHREL, CALCBENF      | ✅ Campo COMPETENCIA formato AAAAMM — cabeçalho: _"AAAAMM - COMPETENCIA"_      |
| 30  | `ULT`     | Último                                          | Todos DDMs                        | ✅ DT-ULT-ALTERACAO, DT-ULT-REAJUSTE, DT-ULT-SITUACAO                          |
| 31  | `BRUTO`   | Valor antes de descontos                        | CALCBENF, BATCHPGT                | ✅ VLR-BRUTO — oposto a VLR-LIQUIDO                                            |
| 32  | `LIQ`     | Líquido (valor após descontos)                  | CALCBENF, BATCHPGT                | ✅ VLR-LIQUIDO — campo DDM PAGAMENTO                                           |
| 33  | `TETO`    | Limite máximo                                   | CALCDSCT                          | ✅ _"CALC TETO MAXIMO DESCONTO - 30% DO BRUTO"_                                |
| 34  | `PISO`    | Limite mínimo                                   | PROGRAMA-SOCIAL.ddm               | ✅ VLR-PISO-BENEF — comentário do DDM                                          |
| 35  | `CONTRIB` | Contribuição Social                             | CALCDSCT                          | ✅ Subroutine `CALC-CONTRIB-SOCIAL`                                            |
| 36  | `GRP`     | Grupo (de campos relacionados)                  | Todos DDMs                        | ✅ GRP-ENDERECO, GRP-DEPENDENTE, GRP-DESCONTO — estrutura DDM                  |
| 37  | `USR`     | Usuário                                         | Todos DDMs                        | ✅ USR-INCLUSAO, USR-ULT-ALTERACAO                                             |
| 38  | `SEQ`     | Sequencial                                      | BATCHCON, RELAUDIT                | ✅ SEQ-AUDIT — número sequencial único                                         |
| 39  | `DV`      | Dígito Verificador                              | CADBENEF, VALBENEF, VALDOCS       | ✅ Variáveis `#DV1`, `#DV2` no algoritmo MOD 11 do CPF                         |
| 40  | `DES`     | Descrição                                       | AUDITORIA.ddm, BATCHCON           | ✅ DES-ACAO, DES-RETORNO-BANCO                                                 |
| 41  | `TS`      | Timestamp (data+hora)                           | AUDITORIA.ddm                     | ✅ TS-EVENTO (N14) — comentário: _"AAAAMMDDHHMMSS (PRECISAO)"_                 |
| 42  | `FAM`     | Familiar                                        | CALCBENF                          | 🔶 RENDA-FAMILIAR, `#FATOR-FAM` — inferido de RENDA-FAMILIAR                   |
| 43  | `REG`     | Região                                          | CALCBENF, BATCHREL                | ✅ COD-REGIAO, IDX-REG, NOME-REG — agrupamento geográfico (Norte/NE/SE/Sul/CO) |
| 44  | `STS`     | Status (abreviação de situação em acumuladores) | BATCHREL                          | 🔶 `#NOME-STS`, `#IDX-STS` — inferido do contexto de status                    |
| 45  | `CAB`     | Cabeçalho                                       | BATCHREL, RELAUDIT                | 🔶 Subroutines `IMPRIME-CAB-AUDIT`, `IMPRIME-CABECALHO` — inferido             |

### Abreviações Técnicas / Plataforma

| #   | Termo  | Expansão                                            | Programa                        | Contexto                                                            |
| --- | ------ | --------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------- |
| 46  | `PE`   | Grupo Periódico (Periodic Group)                    | Todos DDMs                      | ✅ DDM BENEFICIARIO: _"PE = PERIODIC GROUP"_ — estrutura repetitiva  |
| 47  | `MU`   | Campo Multi-Valorado (Multiple Value)               | Todos DDMs                      | ✅ DDM BENEFICIARIO: _"MU = MULTIPLE VALUE FIELD"_                   |
| 48  | `DE`   | Descritor / Campo Indexado Adabas                   | Todos DDMs                      | ✅ DDM BENEFICIARIO: _"DE = DESCRIPTOR (CAMPO INDEXADO PARA BUSCA)"_ |
| 49  | `FNR`  | File Number (número do arquivo Adabas)              | Todos DDMs                      | ✅ DDM headers: _"DBID: 57 FNR: 150"_                                |
| 50  | `DBID` | Database Identifier (identificador do banco Adabas) | Todos DDMs                      | ✅ DDM headers: _"DBID: 57"_ — banco Adabas de produção              |
| 51  | `DDM`  | Data Definition Module                              | Todos                           | ✅ Título de todos os arquivos `.ddm`                                |
| 52  | `ISN`  | Internal Sequence Number Adabas                     | BENEFICIARIO.ddm                | ✅ Campo NUM-INSCRICAO: _"ISN ALTERNATIVO / MATRICULA"_              |
| 53  | `SHA`  | Secure Hash Algorithm                               | BENEFICIARIO.ddm, PAGAMENTO.ddm | ✅ Campos HASH-DIGITAL, HASH-ARQ-REMESSA: _"SHA-256 TEMPLATE"_       |
| 54  | `UUID` | Universally Unique Identifier                       | AUDITORIA.ddm                   | ✅ Campo ID-CORRELACAO: _"UUID OPERACAO COMPOSTA"_                   |

### Abreviações Financeiras / Bancárias

| #   | Termo      | Expansão                              | Programa      | Contexto                                                                         |
| --- | ---------- | ------------------------------------- | ------------- | -------------------------------------------------------------------------------- |
| 55  | `CNAB`     | Centro Nacional de Automação Bancária | BATCHCON      | ✅ Comentário: _"PROCESSO CNAB 240 BANCO DO BRASIL"_ — padrão de arquivo bancário |
| 56  | `BB`       | Banco do Brasil                       | BATCHCON      | ✅ Comentário: _"BANCO DO BRASIL"_                                                |
| 57  | `OB`       | Ordem Bancária                        | PAGAMENTO.ddm | ✅ Campo NUM-OB-SIAFI: _"ORDEM BANCARIA SIAFI"_                                   |
| 58  | `NE`       | Nota de Empenho                       | PAGAMENTO.ddm | ✅ Campo NUM-NE-SIAFI: _"NOTA EMPENHO SIAFI"_                                     |
| 59  | `UG`       | Unidade Gestora                       | PAGAMENTO.ddm | ✅ Campo COD-UG-EMITENTE — terminologia orçamentária federal                      |
| 60  | `FEBRABAN` | Federação Brasileira de Bancos        | PAGAMENTO.ddm | ✅ Comentário campo COD-BANCO: _"COD FEBRABAN"_                                   |
| 61  | `IPCA`     | Índice de Preços ao Consumidor Amplo  | CALCCORR      | ✅ Variável `#IPCA-TAB`, `#IPCA-ANO` — índice inflação IBGE                       |

### Siglas Governamentais / Institucionais

| #   | Termo    | Expansão                                           | Programa                              | Contexto                                                            |
| --- | -------- | -------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------- |
| 62  | `CPF`    | Cadastro de Pessoas Físicas                        | Todos                                 | ✅ Universal — campo de identificação único do beneficiário          |
| 63  | `NIS`    | Número de Identificação Social                     | BENEFICIARIO.ddm, VALELEG             | ✅ Campo NIS no DDM BENEFICIARIO — alternativa ao CPF para cadastro  |
| 64  | `RG`     | Registro Geral (identidade)                        | CADBENEF, VALDOCS                     | ✅ Campos RG-NUMERO, RG-ORGAO, RG-UF                                 |
| 65  | `UF`     | Unidade Federativa (estado)                        | VALBENEF, BENEFICIARIO.ddm            | ✅ Campo UF no DDM, tabela de 27 UFs em VALBENEF                     |
| 66  | `IBGE`   | Instituto Brasileiro de Geografia e Estatística    | BENEFICIARIO.ddm                      | ✅ Campo COD-IBGE: _"COD MUNICIPIO IBGE"_                            |
| 67  | `SIAFI`  | Sistema Integrado de Administração Financeira      | PAGAMENTO.ddm, BATCHCON               | ✅ Seção DDM PAGAMENTO: _"INTEGRACAO SIAFI (ADICIONADO 2002)"_       |
| 68  | `TCU`    | Tribunal de Contas da União                        | AUDITORIA.ddm                         | ✅ Comentário: _"OBRIGATORIEDADE LEGAL: IN-TCU 63/2010"_             |
| 69  | `IN`     | Instrução Normativa                                | AUDITORIA.ddm                         | ✅ _"IN-TCU 63/2010"_ — obrigatoriedade legal de auditoria           |
| 70  | `SENARC` | Secretaria Nacional de Renda de Cidadania          | PROGRAMA-SOCIAL.ddm                   | ✅ Comentário: _"AUTORIZACAO DA COORDENACAO DE BENEFICIOS (SENARC)"_ |
| 71  | `CGTI`   | Coordenação-Geral de Tecnologia da Informação      | BENEFICIARIO.ddm                      | ✅ Comentário: _"COMITE TECNICO CGTI/MDAS (PORT. 847/2003)"_         |
| 72  | `MDAS`   | Ministério do Desenvolvimento e Assistência Social | BENEFICIARIO.ddm, PROGRAMA-SOCIAL.ddm | ✅ Comentário BENEFICIARIO.ddm: _"CGTI/MDAS"_                        |
| 73  | `MDS`    | Ministério do Desenvolvimento Social               | PROGRAMA-SOCIAL.ddm                   | ✅ Campo AE: _"COD ORGAO MDS/MDAS"_                                  |
| 74  | `PBF`    | Programa Bolsa Família                             | PROGRAMA-SOCIAL.ddm                   | ✅ Comentário campo AC: _"SIGLA (EX: PBF, BPC, PETI)"_               |
| 75  | `BPC`    | Benefício de Prestação Continuada                  | PROGRAMA-SOCIAL.ddm                   | ✅ Comentário campo AC: _"SIGLA (EX: PBF, BPC, PETI)"_               |
| 76  | `PETI`   | Programa de Erradicação do Trabalho Infantil       | PROGRAMA-SOCIAL.ddm                   | ✅ Comentário campo AC: _"SIGLA (EX: PBF, BPC, PETI)"_               |
| 77  | `CTPS`   | Carteira de Trabalho e Previdência Social          | VALDOCS                               | ✅ Variável `#CTPS (A15)` — documento solicitado na validação        |

### Tipos de Programa (campo TIPO-PROGRAMA)

| #   | Termo       | Expansão       | Programa                     | Contexto                                            |
| --- | ----------- | -------------- | ---------------------------- | --------------------------------------------------- |
| 78  | `ASSISTENC` | Assistencial   | CADPROG, PROGRAMA-SOCIAL.ddm | ✅ DDM campo AD: _"A=ASSISTENC T=TRABALHO P=PREVID"_ |
| 79  | `PREVID`    | Previdenciário | CADPROG, PROGRAMA-SOCIAL.ddm | ✅ DDM campo AD: _"A=ASSISTENC T=TRABALHO P=PREVID"_ |

### Códigos de Status (valores de campos)

| #   | Termo              | Expansão                    | Onde                    | Contexto                                                                    |
| --- | ------------------ | --------------------------- | ----------------------- | --------------------------------------------------------------------------- |
| 80  | `A` (status benef) | Ativo                       | BENEFICIARIO.ddm        | ✅ Campo CE: _"A=ATV S=SUSP C=CANC I=INAT D=DESL"_                           |
| 81  | `S` (status benef) | Suspenso                    | BENEFICIARIO.ddm        | ✅ Mesmo campo; auto-aplicado em CADBENEF para > 75 anos                     |
| 82  | `G` (status pgto)  | Gerado                      | PAGAMENTO.ddm           | ✅ Campo DA: _"G=GERADO"_ — status inicial do batch                          |
| 83  | `P` (status pgto)  | Pendente / Pago             | PAGAMENTO.ddm, BATCHCON | ✅ Campo DA: _"P=PEND"_; em BATCHCON code '00' → _"MOVE 'P' TO STATUS-PGTO"_ |
| 84  | `D` (status pgto)  | Devolvido / Dezembro (tipo) | PAGAMENTO.ddm, CALCBENF | ✅ Campo DA: _"D=DEVOLVIDO"_; e TIPO-PGTO: _"D=DECIMO"_ (13° salário)        |
| 85  | `N` (tipo pgto)    | Normal                      | CALCBENF                | ✅ Variável `#TIPO-PGTO`: _"N=NORMAL D=DECIMO T=TERCEIRO"_                   |
| 86  | `ATV`              | Ativo                       | PROGRAMA-SOCIAL.ddm     | ✅ Campo AI: _"A=ATV I=INAT E=ENCERR"_                                       |
| 87  | `INAT`             | Inativo                     | PROGRAMA-SOCIAL.ddm     | ✅ Campo AI: _"I=INAT"_                                                      |
| 88  | `ENCERR`           | Encerrado                   | PROGRAMA-SOCIAL.ddm     | ✅ Campo AI: _"E=ENCERR"_                                                    |
| 89  | `CONCIL`           | Conciliado                  | PAGAMENTO.ddm           | ✅ Campo GB: _"C=CONCIL D=DIVERG P=PEND N=NA"_                               |
| 90  | `DIVERG`           | Divergente                  | PAGAMENTO.ddm, BATCHCON | ✅ SIT-CONCILIACAO: _"D=DIVERG"_; variável `#QTD-DIVERGENTES`                |

### Tipos de Ação de Auditoria (DDM AUDITORIA)

| #   | Termo       | Expansão                                    | Onde                      | Contexto                                                                                                                                      |
| --- | ----------- | ------------------------------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| 91  | `IN` (ação) | Inclusão                                    | AUDITORIA.ddm, RELAUDIT   | ✅ DDM: _"IN=INCLUSAO"_                                                                                                                        |
| 92  | `AL`        | Alteração                                   | AUDITORIA.ddm, RELAUDIT   | ✅ DDM: _"AL=ALTERACAO"_                                                                                                                       |
| 93  | `EX`        | Exclusão                                    | AUDITORIA.ddm, RELAUDIT   | ✅ DDM: _"EX=EXCLUSAO"_ — **filtrado no RELAUDIT, nunca exibido**                                                                              |
| 94  | `CO` (ação) | Conciliação (no código) / Consulta (no DDM) | BATCHCON vs AUDITORIA.ddm | ⚠️ **INCONSISTÊNCIA DOCUMENTADA**: DDM diz `CO=CONSULTA`; BATCHCON usa `CO` para conciliação; RELAUDIT mapeia `CO→CONCILIACAO` e `CN→CONSULTA` |
| 95  | `BT`        | Batch                                       | AUDITORIA.ddm             | ✅ DDM: _"BT=BATCH"_ — contexto de processamento batch                                                                                         |
| 96  | `DV` (ação) | Divergência                                 | BATCHCON, RELAUDIT        | ✅ BATCHCON: `MOVE 'DV' TO ACAO` para divergências                                                                                             |

### Tipos de Desconto (CALCDSCT)

| #   | Termo          | Expansão           | Onde                       | Contexto                                                        |
| --- | -------------- | ------------------ | -------------------------- | --------------------------------------------------------------- |
| 97  | `J` (desconto) | Judicial           | CALCDSCT, BENEFICIARIO.ddm | ✅ Comentário: _"J=JUDICIAL"_ — único tipo isento do teto de 30% |
| 98  | `P` (desconto) | Pensão alimentícia | CALCDSCT                   | ✅ Comentário: _"P=PENSAO"_                                      |
| 99  | `I` (desconto) | Imposto retido     | CALCDSCT                   | ✅ Comentário: _"I=IMPOSTO"_                                     |
| 100 | `S` (desconto) | Sindical           | CALCDSCT                   | ✅ Comentário: _"S=SINDICAL"_                                    |
| 101 | `A` (desconto) | Administrativo     | CALCDSCT                   | ✅ Comentário: _"A=ADMIN"_                                       |

### Termos Ambíguos / Contexto-Dependente

| #   | Termo    | Expansão                                 | Onde                         | Observação                                                                                                                                                       |
| --- | -------- | ---------------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 102 | `REG`    | Região **ou** Registro                   | BATCHREL vs todos            | 🔶 `COD-REGIAO` = região geográfica; `#QTD-REG` = quantidade por região. Em Natural, `READ ... BY descriptor` lê "registros" — o termo reg pode aparecer em ambos |
| 103 | `IND`    | Indicador (S/N) **ou** Índice (numérico) | BENEFICIARIO.ddm vs CALCCORR | 🔶 `IND-BIOMETRIA (A1) S/N` = booleano; `#IND-ACUM (N5.6)` = índice IPCA acumulado                                                                                |
| 104 | `FATOR`  | Fator multiplicador                      | CALCBENF, CALCCORR           | ✅ FATOR-REG, FATOR-FAM, FATOR-IDADE, FATOR-REAJ — todos são multiplicadores adimensionais aplicados ao VLR-BASE                                                  |
| 105 | `NATSEC` | Natural Security                         | ARQUITETURA-1997             | 🔶 Módulo de segurança do Natural — mencionado na documentação, não nos programas                                                                                 |

## Observações

- **Padrão de prefixo de variáveis locais:** `#` prefixando todas as variáveis locais (ex: `#CPF`, `#VLR-BRUTO`); variáveis sem `#` são campos do DDM acessados via VIEW
- **Padrão de nomenclatura de campos DDM:** `XX-YYYY-ZZZZ` — 2 letras (grupo) + palavras separadas por `-` (ex: `BN-NM-BENEF` = Beneficiário.Nome.Beneficiário)
- **Termos ambíguos que precisam de validação:** `CO` (Consulta vs Conciliação), `REG` (Região vs Registro), `D` como status de pagamento (Devolvido) e como tipo (Décimo/Dezembro)
- **Inconsistência crítica documentada:** `CO` no DDM AUDITORIA = CONSULTA; no código = CONCILIAÇÃO. Ver `mysteries-found.md` MYS-023.

## Exemplo de linha bem preenchida

| #   | Termo  | Expansão | Programa                        | Contexto                                                                                                         |
| --- | ------ | -------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 1   | `DSCT` | Desconto | `CALCDSCT.NSN`, `PAGAMENTO.ddm` | Tipo de dedução aplicada sobre valor bruto do pagamento. Tipos: 'J' (judicial), 'I' (imposto), 'T' (trabalhista) |

## Observações

- Anote aqui qualquer padrão de nomenclatura que o time identificou:
- Convenções de prefixo/sufixo encontradas:
- Termos ambíguos que precisam de validação com especialista:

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
<a href="business-rules-catalog.md"><strong>business-rules-catalog.md</strong></a><br/>
<sub>Catálogo de regras.</sub>
</td>
</tr>
</table>

<sub>↑ <a href="README.md">Voltar ao Kit PT-BR</a></sub>

