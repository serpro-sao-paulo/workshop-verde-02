<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-001: Mapeamento de Campos MU do DDM AUDITORIA para PostgreSQL

**Data**: 2026-06-10
**Status**: Aceita
**Decisores**: Enterprise Architect, Software Architect, DBA

## Contexto

O DDM `AUDITORIA.ddm` (FNR 153) contém dois grupos com campos multivalorados (MU)
que registram o estado anterior e posterior de cada alteração:

```
GRP-ANTES
  CAMPO-ALTERADO-ANT   MU  A 30  (max 20 ocorrências)
  VALOR-ANTERIOR       MU  A 80  (max 20 ocorrências)

GRP-DEPOIS
  CAMPO-ALTERADO-DEP   MU  A 30  (max 20 ocorrências)
  VALOR-POSTERIOR      MU  A 80  (max 20 ocorrências)
```

A decisão é necessária agora porque:

1. `SPECIFICATION.md` inclui REQ-017 (relatório totalizador batch), REQ-018
   (filtro por competência) e REQ-020 (mascaramento de CPF em relatórios), todos
   dependentes do bounded context **Reporting and Audit**.
2. A migração Flyway e as entidades JPA não podem ser desenhadas sem esta decisão.
3. O DDM especifica obrigatoriedade legal (IN-TCU 63/2010) e retenção mínima de
   10 anos (art. 14 Lei 8.159/91), impondo imutabilidade e restrições de consulta.

Restrições adicionais extraídas do DDM:
- Registro **imutável** — sem UPDATE/DELETE permitido.
- Volumetria: ~25.000.000 registros (referência abr/2018, sem purga desde 1998).
- `NUM-CPF-AFETADO` deve ser mascarado em relatórios (REQ-020).

## Opções Consideradas

### Opção 1: JSONB — pares campo/valor como arrays JSON

- **Descrição**: `GRP-ANTES` e `GRP-DEPOIS` serializados como colunas `JSONB`
  (`campos_antes`, `campos_depois`) em `audit_event`. Cada item:
  `{"campo": "...", "valor": "..."}`.
- **Prós**:
  - Migração direta do Adabas: ocorrência MU → objeto JSON sem transformação de schema.
  - Consultas via operadores JSONB (`@>`, `#>>`); equivalente ao superdescriptor S2 legado.
  - Schema estável pelos 10 anos de retenção obrigatória sem ALTER TABLE.
  - Leitura de trilha completa sem JOIN.
- **Contras**:
  - Valores não tipados no banco; validação de tipo fica inteiramente na aplicação.
  - Índices GIN necessários; não cobrem range queries sobre valores internos.
  - Mascaramento de CPF em pares requer varredura JSON na camada de deserialização.
- **Risco**: Consultas analíticas com `jsonb_array_elements` em 25M+ registros podem
  gerar scans caros sem view materializada.
- **Esforço relativo**: Menor.

### Opção 2: Tabela filha normalizada — `audit_field_change`

- **Descrição**: Cada par (campo, valor) vira uma linha em `audit_field_change`
  com FK para `audit_event`, coluna `direction` (`ANTES`/`DEPOIS`), `field_name`
  e `field_value`.
- **Prós**:
  - Valores tipados e indexáveis com B-tree; agregações por campo são triviais.
  - Mascaramento de CPF aplicável a linhas específicas sem parsear JSON.
  - Compatível com `@ElementCollection` JPA ou entidade `AuditFieldChange`.
- **Contras**:
  - Fator de expansão alto: ~10 linhas filho por evento → ~250M linhas para 25M eventos.
  - Reconstrução de estado anterior exige GROUP BY + JOIN; alto custo de leitura.
  - Migration Flyway mais complexa; risco de falha de FK em carga histórica.
- **Risco**: Volumetria degrada inserts durante o batch mensal de 3.8M pagamentos.
- **Esforço relativo**: Maior.

### Opção 3: Híbrido — campo plano para par principal + JSONB para restante

- **Descrição**: Colunas planas (`campo_principal`, `valor_anterior`, `valor_posterior`)
  capturam o par mais relevante; demais pares vão para `detalhes_antes`/`detalhes_depois`
  JSONB.
- **Prós**: Consultas pelo campo principal rápidas com B-tree; payload completo preservado.
- **Contras**: "Campo principal" não definido no domínio atual; escrita duplicada
  com risco de divergência; maior custo de manutenção.
- **Risco**: Ambiguidade gera gravações inconsistentes entre programas Natural.
- **Esforço relativo**: Maior (pior custo de manutenção).

## Decisão

**Decidimos usar JSONB (Opção 1) para armazenar os grupos MU `GRP-ANTES` e
`GRP-DEPOIS` do DDM AUDITORIA na tabela `audit_event` do PostgreSQL 16.**

## Justificativa

A Opção 1 é a única que preserva a semântica Adabas sem transformação de schema,
crítico para migrar 25M registros históricos imutáveis com segurança. A Opção 2
(~250M linhas filho) representa risco inaceitável de degradação durante o ciclo
mensal de 3.8M pagamentos. A Opção 3 introduz ambiguidade de "campo principal"
não resolvível com mistérios pendentes no catálogo. Índices GIN cobrem o padrão
do superdescriptor S2 (entidade + data), caso de uso dominante de auditoria.

## Consequências

### Positivas

- Migração histórica direta: ocorrência MU → objeto JSON sem transformação.
- Schema estável para os 10 anos de retenção obrigatória.
- Imutabilidade garantida por trigger `BEFORE UPDATE/DELETE` na tabela `audit_event`.

### Negativas

- Validação de tipo fica na aplicação — mitigação: Bean Validation no VO
  `AuditFieldChange` dentro do módulo Java.
- Mascaramento de CPF em pares JSON exige lógica no `AuditReportService` —
  mitigação: mascarar na deserialização, nunca persistir CPF visível em log.
- Agregações analíticas exigem `jsonb_array_elements` — mitigação: view
  materializada `audit_field_summary` para relatórios recorrentes.

### Riscos

- Índice GIN com 25M+ registros pode degradar inserts em carga histórica.
  **Plano de contingência**: desabilitar índice durante carga histórica; recriar
  antes de abrir consultas de auditoria.

## Referências

- source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- Requisitos EARS relacionados: REQ-017, REQ-018, REQ-020, REQ-021
- Regras de negócio relacionadas: BATCHREL Regra #6, RELPGT Regra #3
- Obrigatoriedade legal: IN-TCU 63/2010 · retenção art. 14 Lei 8.159/91
