<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-002: Mapeamento de Grupos PE do DDM PROGRAMA-SOCIAL para PostgreSQL

**Data**: 2026-06-10
**Status**: Aceita
**Decisores**: Enterprise Architect, Software Architect, DBA

## Contexto

O DDM `PROGRAMA-SOCIAL.ddm` (FNR 151) contém dois grupos do tipo PE (Periodic
Group), estrutura Adabas sem equivalente nativo em PostgreSQL relacional:

```
GRP-FAIXA-CALCULO  PE  max 5 ocorrências
  RENDA-INICIO     N 7.2
  RENDA-FIM        N 7.2
  FATOR-MULTIPLICADOR N 3.4
  VLR-ADICIONAL    N 7.2
  IND-ACUMULATIVO  A 1

GRP-PARAM-REGIONAL  PE  max 6 ocorrências (5 regiões + especial)
  COD-REGIAO       A 2
  FATOR-REGIONAL   N 3.4
  VLR-COMPLEMENTO-REG N 7.2
  IND-ATIVO-REGIAO A 1
```

Além disso, o campo `TIPO-DSCT-APLIC` é MU (max 8 ocorrências), contendo os
códigos de desconto aplicáveis ao programa (IR, JD, CS, PA, EM, TX, OU, EX).

A decisão é necessária agora porque:

1. REQ-008 (faixas progressivas de contribuição social) e REQ-012 (fator regional
   por código de região) dependem diretamente desses grupos.
2. O bounded context **Payment Calculation** precisa carregar as tabelas de faixas
   e fatores em memória para processar o ciclo batch de ~3.8M pagamentos/mês.
3. Há apenas ~45 registros no DDM (tabela paramétrica de baixa volumetria), o que
   abre opções diferentes das de DDMs com alto volume.
4. `FATOR-K` (campo BG) não está documentado no legado — qualquer decisão de
   mapeamento deve preservar o valor bruto para auditoria.

## Opções Consideradas

### Opção 1: Tabelas filhas normalizadas (`programa_faixa_calculo`, `programa_param_regional`, `programa_tipo_desconto`)

- **Descrição**: Cada ocorrência PE vira uma linha em tabela própria com FK para
  `programa_social`. `TIPO-DSCT-APLIC` MU vira tabela `programa_tipo_desconto`.
- **Prós**:
  - Totalmente relacional; JOINs e filtros diretos com B-tree index.
  - Faixas de cálculo consultadas eficientemente por `RENDA-INICIO`/`RENDA-FIM`
    com range query nativa — crítico para REQ-008.
  - Validação de tipos (`VLR-BASE-INDIVIDUAL`, `FATOR-MULTIPLICADOR`) no nível do banco.
  - Integridade referencial entre programa e suas faixas garantida por FK.
  - Apenas ~45 programas × max 5 faixas × 6 regiões = ~500 linhas filho no total —
    volumetria trivial, sem risco de expansão.
- **Contras**:
  - 3 tabelas adicionais (faixas, regionais, tipos desconto) e mapeamento JPA com
    `@OneToMany`.
  - Migration Flyway com 3 CREATE TABLE + scripts de carga de ~45 programas.
- **Risco**: Baixo. Volume pequeno elimina risco de performance.
- **Esforço relativo**: Médio (mais tabelas, mas modelo simples).

### Opção 2: JSONB — faixas e regionais como colunas JSON

- **Descrição**: `GRP-FAIXA-CALCULO` serializado em `faixas_calculo JSONB`,
  `GRP-PARAM-REGIONAL` em `params_regionais JSONB`, e `TIPO-DSCT-APLIC` em
  `tipos_desconto JSONB` (array de strings) na própria tabela `programa_social`.
- **Prós**:
  - Schema simples: uma única tabela, sem JOIN.
  - Migração direta dos ~45 registros sem transformação de schema.
- **Contras**:
  - Consultas de range sobre faixas de renda exigem `jsonb_array_elements` + cast —
    lento para o batch de 3.8M pagamentos que precisa calcular faixa de contribuição.
  - Sem integridade referencial para validar faixas e fatores regionais.
  - Sem suporte nativo a operações aritméticas sobre valores numéricos dentro do JSON.
- **Risco**: Performance inadequada para o caminho crítico do cálculo batch (REQ-008).
- **Esforço relativo**: Menor na modelagem; maior em custo de consulta.

### Opção 3: Cache em memória (Spring `@Bean` com carga na inicialização)

- **Descrição**: Persistir `GRP-FAIXA-CALCULO` e `GRP-PARAM-REGIONAL` em tabelas
  normalizadas (Opção 1), mas carregar em cache `Map<String, ProgramaSocialCache>`
  no startup do serviço via `@PostConstruct`, evitando queries durante o batch.
- **Prós**:
  - Elimina overhead de banco durante os 3.8M cálculos do ciclo mensal.
  - Tabelas normalizadas mantêm integridade e auditabilidade dos parâmetros.
  - Programas mudam raramente (~45 registros) — cache TTL de 1 hora é suficiente.
- **Contras**:
  - Cache stale se parâmetros forem alterados durante execução do batch.
  - Adiciona complexidade de invalidação de cache.
- **Risco**: Alteração de parâmetro mid-batch processa com valor desatualizado.
  **Mitigação**: Bloquear alterações de programas durante janela de ciclo batch.
- **Esforço relativo**: Médio-alto (tabelas normalizadas + lógica de cache).

## Decisão

**Decidimos usar tabelas filhas normalizadas (Opção 1) combinadas com cache em
memória para o caminho de cálculo batch (Opção 3), aplicadas conjuntamente.**

As tabelas normalizadas garantem integridade, auditabilidade e range queries
corretas. O cache em memória é adicionado como otimização de performance para o
ciclo batch, sem alterar a fonte de verdade relacional.

## Justificativa

A volumetria de ~45 programas elimina qualquer risco de expansão de linhas filho,
tornando a Opção 2 (JSONB) injustificável: seu único benefício (schema simples)
não compensa a incapacidade de executar range queries aritméticas eficientemente
para REQ-008. A Opção 3 como cache complementar é adotada porque o batch mensal
de 3.8M pagamentos consultará os mesmos parâmetros repetidamente; o cache elimina
latência de I/O sem sacrificar a integridade do modelo relacional.

## Consequências

### Positivas

- Range queries de faixa de renda (REQ-008) executam com B-tree index nativo.
- Parâmetros regionais (REQ-012) consultáveis diretamente por `COD-REGIAO`.
- `FATOR-K` e demais campos numéricos tipados e auditáveis no banco.
- Cache elimina overhead de consulta durante o ciclo batch de 3.8M pagamentos.

### Negativas

- 3 tabelas filhas adicionais na migration Flyway — mitigação: scripts de carga
  iniciais com dados legados incluídos na migration `V1__init_programa_social.sql`.
- Cache stale durante alterações mid-batch — mitigação: lock pessimista em
  `programa_social` durante janela de execução do ciclo.

### Riscos

- `FATOR-K` sem documentação no legado pode ter semântica inesperada.
  **Plano de contingência**: preservar valor bruto sem transformação; registrar
  mystery no catálogo; validar com equipe SENARC antes do Estágio 3.

## Referências

- source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/PROGRAMA-SOCIAL.ddm`
- Requisitos EARS relacionados: REQ-008, REQ-011, REQ-012
- Regras de negócio relacionadas: BR-003, BR-010, BR-011
