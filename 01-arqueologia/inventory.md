# Inventário Legado — [Nome da Equipe]

Data: 2026-06-10

Nota: Esta é a primeira passada (top-down) baseada apenas em nomes de arquivos e estrutura de pastas. Revisar este inventário conforme a equipe avançar para leitura individual dos programas.

## Estrutura de Pastas

```text
01-arqueologia/legado-sifap/
├── adabas-ddms/
├── legacy-docs/
└── natural-programs/
```

Total de diretórios (incluindo a raiz analisada): 4

## Contagem de Arquivos por Tipo

| Extensão | Contagem | Finalidade provável                           |
| -------- | -------: | --------------------------------------------- |
| .NSN     |       15 | Programa-fonte Natural                        |
| .ddm     |        4 | Data Definition Module (schema lógico Adabas) |
| .md      |        8 | Documentação, guias e contexto histórico      |
| .cpy     |        0 | Copycode Natural (blocos reutilizáveis)       |
| .map     |        0 | Mapa de tela Natural (online)                 |

## Padrões de Convenção de Nomes

Padrão aplicado: agrupamento por prefixo inicial (2-5 caracteres) observado no nome do arquivo, sem leitura de conteúdo.

| Prefixo | Contagem | Hipótese                                                          |
| ------- | -------: | ----------------------------------------------------------------- |
| BATCH   |        3 | Batch entry points ou rotinas principais de processamento em lote |
| CAD     |        3 | Rotinas de cadastro/manutenção                                    |
| CALC    |        3 | Rotinas de cálculo/regra numérica                                 |
| VAL     |        3 | Rotinas de validação                                              |
| REL     |        2 | Rotinas de relatório                                              |
| README  |        3 | Documentação por submódulo                                        |

Prefixos com ocorrência única foram mantidos fora da tabela principal para investigação posterior (ex.: CONS, AUDITORIA, PAGAMENTO).

## Itens Incomuns (Top 3)

1. Path: 01-arqueologia/legado-sifap/adabas-ddms/PROGRAMA-SOCIAL.ddm  
   Incomum porque: único arquivo .ddm com hífen no nome (padrão de nomenclatura distinto dentro do mesmo diretório).  
   Ação sugerida: validar se há convenção semântica especial para arquivos compostos por hífen.

2. Path: 01-arqueologia/legado-sifap/natural-programs/CONSBENF.NSN  
   Incomum porque: prefixo CONS aparece apenas uma vez entre os programas Natural listados.  
   Ação sugerida: investigar no próximo passo se é programa de consulta isolado ou ponto de integração.

3. Path: 01-arqueologia/legado-sifap/legacy-docs/MANUAL-TECNICO-SIFAP-2008.md  
   Incomum porque: nome mais longo e com carimbo temporal explícito no sufixo, potencialmente documento de referência histórica central.  
   Ação sugerida: priorizar leitura documental inicial para contexto arquitetural antes do detalhamento dos programas.

## Ordem de Leitura Proposta

Hipótese inicial (pode mudar quando a equipe começar a rastrear dependências reais):

1. DDMs primeiro (modelo de dados):
   - 01-arqueologia/legado-sifap/adabas-ddms/BENEFICIARIO.ddm
   - 01-arqueologia/legado-sifap/adabas-ddms/PAGAMENTO.ddm
   - 01-arqueologia/legado-sifap/adabas-ddms/PROGRAMA-SOCIAL.ddm
   - 01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm

2. Entry points batch (prefixo BATCH):
   - 01-arqueologia/legado-sifap/natural-programs/BATCHCON.NSN
   - 01-arqueologia/legado-sifap/natural-programs/BATCHPGT.NSN
   - 01-arqueologia/legado-sifap/natural-programs/BATCHREL.NSN

3. Rotinas de validação e cálculo (prefixos VAL e CALC):
   - 01-arqueologia/legado-sifap/natural-programs/VALBENEF.NSN
   - 01-arqueologia/legado-sifap/natural-programs/VALDOCS.NSN
   - 01-arqueologia/legado-sifap/natural-programs/VALELEG.NSN
   - 01-arqueologia/legado-sifap/natural-programs/CALCBENF.NSN
   - 01-arqueologia/legado-sifap/natural-programs/CALCCORR.NSN
   - 01-arqueologia/legado-sifap/natural-programs/CALCDSCT.NSN

4. Cadastro e consulta (prefixos CAD e CONS):
   - 01-arqueologia/legado-sifap/natural-programs/CADBENEF.NSN
   - 01-arqueologia/legado-sifap/natural-programs/CADDEPEND.NSN
   - 01-arqueologia/legado-sifap/natural-programs/CADPROG.NSN
   - 01-arqueologia/legado-sifap/natural-programs/CONSBENF.NSN

5. Relatórios e possíveis programas conectados por semântica nominal (REL + token compartilhado):
   - 01-arqueologia/legado-sifap/natural-programs/RELPGT.NSN (token PGT em comum com BATCHPGT)
   - 01-arqueologia/legado-sifap/natural-programs/RELAUDIT.NSN (token AUDIT em comum com AUDITORIA)

Observação: a conectividade acima é inferida apenas por similaridade de nomes, não por CALLNAT real. Confirmar no próximo ciclo de leitura de dependências.
