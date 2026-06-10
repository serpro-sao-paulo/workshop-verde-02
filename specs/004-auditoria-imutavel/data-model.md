# Phase 1 — Data Model: Trilha de Auditoria Imutavel

**Feature**: `004-auditoria-imutavel` | **Date**: 2026-06-10
**Fonte legada**: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`

Mapeamento da FDT do arquivo Adabas 153 para PostgreSQL 16. Decisões de mapeamento:
ADR-001 (grupos MU → `JSONB`).

---

## Entidade: `audit_event` (EventoAuditoria)

Registro append-only e imutável de um evento auditável. Agregado raiz.

| Coluna PostgreSQL    | Tipo                 | Origem DDM (campo)           | Nulo? | Regra / Observação                     | FR             |
| -------------------- | -------------------- | ---------------------------- | ----- | -------------------------------------- | -------------- |
| `id`                 | `BIGINT IDENTITY` PK | `AA NUM-AUDITORIA` N(15)     | não   | Sequencial único gerado                | FR-001         |
| `event_date`         | `DATE`               | `AB DT-EVENTO` N(8) AAAAMMDD | não   | Data do evento                         | FR-002         |
| `event_time`         | `TIME`               | `AC HR-EVENTO` N(6) HHMMSS   | não   | Hora do evento                         | FR-002         |
| `event_timestamp`    | `TIMESTAMPTZ`        | `AD TS-EVENTO` N(14)         | não   | Timestamp completo (precisão)          | FR-002         |
| `action_code`        | `VARCHAR(2)`         | `BA COD-ACAO` A(2)           | não   | Enum `AuditAction` (sem `CO`)          | FR-003, FR-004 |
| `module_code`        | `VARCHAR(8)`         | `BB COD-MODULO` A(8)         | não   | Nome do programa/módulo de origem      | FR-003         |
| `action_description` | `VARCHAR(80)`        | `BC DES-ACAO` A(80)          | sim   | Descrição livre                        | —              |
| `entity_type`        | `VARCHAR(4)`         | `CA TIPO-ENTIDADE` A(4)      | sim   | BENF/PGTO/PROG/ADMN/SIST               | FR-005         |
| `entity_id`          | `VARCHAR(15)`        | `CB ID-ENTIDADE` A(15)       | sim   | Chave da entidade afetada              | FR-005         |
| `affected_cpf`       | `VARCHAR(11)`        | `CC NUM-CPF-AFETADO` A(11)   | sim   | CPF (se aplicável) — **dado sensível** | FR-005         |
| `before_values`      | `JSONB`              | `DA GRP-ANTES` (DB/DC MU)    | sim   | Array `[{field,value}]`, máx. 20       | FR-006         |
| `after_values`       | `JSONB`              | `DD GRP-DEPOIS` (DE/DF MU)   | sim   | Array `[{field,value}]`, máx. 20       | FR-006         |
| `user_login`         | `VARCHAR(8)`         | `EA USR-EVENTO` A(8)         | não   | Login do usuário                       | FR-007         |
| `user_name`          | `VARCHAR(40)`        | `EB NOME-USUARIO` A(40)      | sim   | Nome completo                          | FR-007         |
| `profile_code`       | `VARCHAR(3)`         | `EC COD-PERFIL` A(3)         | sim   | ADM/OPR/CON/AUD/SUP                    | FR-007         |
| `org_unit_code`      | `VARCHAR(10)`        | `ED COD-LOTACAO` A(10)       | sim   | Unidade organizacional                 | FR-007         |
| `origin_ip`          | `VARCHAR(15)`        | `EE IP-ORIGEM` A(15)         | sim   | IP do terminal (adic. 2012)            | FR-007         |
| `session_id`         | `VARCHAR(20)`        | `EF ID-SESSAO` A(20)         | sim   | Identificador de sessão                | FR-007         |
| `batch_cycle`        | `INTEGER`            | `FA NUM-CICLO-BATCH` N(6)    | sim   | Só para ação BT                        | FR-008         |
| `batch_seq`          | `BIGINT`             | `FB NUM-SEQ-BATCH` N(10)     | sim   | Sequencial no ciclo                    | FR-008         |
| `batch_job_name`     | `VARCHAR(16)`        | `FC NOM-JOB-BATCH` A(16)     | sim   | Nome do job                            | FR-008         |
| `batch_status`       | `VARCHAR(1)`         | `FD SIT-BATCH` A(1)          | sim   | S=sucesso E=erro W=warning             | FR-008         |
| `batch_error_msg`    | `VARCHAR(120)`       | `FE DES-ERRO-BATCH` A(120)   | sim   | Mensagem de erro batch                 | FR-008         |
| `correlation_id`     | `VARCHAR(36)`        | `GA ID-CORRELACAO` A(36)     | sim   | UUID de operação composta              | FR-009         |
| `correlation_seq`    | `SMALLINT`           | `GB NUM-SEQ-CORRELACAO` N(3) | sim   | Sequencial dentro da operação          | FR-009         |

### Estrutura `JSONB` de `before_values` / `after_values`

```json
[
  { "field": "VALOR-BENEFICIO", "value": "1320.00" },
  { "field": "SITUACAO",        "value": "ATIVO" }
]
```

`field` deriva de `CAMPO-ALTERADO-ANT/DEP` A(30); `value` de `VALOR-ANTERIOR/
POSTERIOR` A(80). Limite de 20 itens por array (FR-006). Mapeado em Hibernate com
`@JdbcTypeCode(SqlTypes.JSON)` sobre uma lista de `FieldChange` (record/embeddable).

---

## Objetos de valor (no agregado, não tabelas separadas)

- **`FieldChange`** (par campo/valor): `{ field: String(30), value: String(80) }`.
  Serializado dentro de `before_values`/`after_values`.
- **`BatchContext`**: agrupa `batch_cycle`, `batch_seq`, `batch_job_name`,
  `batch_status`, `batch_error_msg` (colunas planas — sem MU, sempre escalares).
- **`CorrelationContext`**: agrupa `correlation_id`, `correlation_seq`.

Estes são modelados como componentes/records no domínio Java, mas persistidos como
colunas da própria `audit_event` (não há cardinalidade > 1 fora dos MU).

---

## Enum: `AuditAction` (COD-ACAO)

| Código | Significado | Persistido?                               |
| ------ | ----------- | ----------------------------------------- |
| `IN`   | Inclusão    | sim                                       |
| `AL`   | Alteração   | sim                                       |
| `EX`   | Exclusão    | sim (nunca ocultada na consulta — FR-012) |
| `LG`   | Login       | sim                                       |
| `LO`   | Logout      | sim                                       |
| `BT`   | Batch       | sim                                       |
| `ER`   | Erro        | sim                                       |
| `AU`   | Autorização | sim                                       |
| `RE`   | Rejeição    | sim                                       |
| `CO`   | Consulta    | **NÃO** — política de volume (FR-004)     |

---

## Índices

| Índice                  | Colunas                                | Origem / Motivo                                             | FR     |
| ----------------------- | -------------------------------------- | ----------------------------------------------------------- | ------ |
| PK                      | `id`                                   | Sequencial único                                            | FR-001 |
| `idx_audit_entity_date` | `(entity_type, entity_id, event_date)` | Superdescriptor `S2` do DDM — consulta por entidade+período | FR-012 |
| `idx_audit_user_date`   | `(user_login, event_date)`             | Superdescriptor `S3` — consulta por usuário                 | FR-007 |
| `idx_audit_date_action` | `(event_date, action_code)`            | Superdescriptor `S1` — consulta por data+ação               | FR-003 |
| `idx_audit_correlation` | `(correlation_id, correlation_seq)`    | Reconstrução de operações compostas                         | FR-009 |

---

## Regras de validação (camada de domínio)

| Regra                                                                                                        | FR                     | Fonte                     |
| ------------------------------------------------------------------------------------------------------------ | ---------------------- | ------------------------- |
| `action_code` deve pertencer ao enum (exclui `CO`)                                                           | FR-003, FR-004         | DDM `BA` + nota CGTI      |
| `before_values`/`after_values` ≤ 20 itens cada; excesso → falha de validação registrada sem corromper trilha | FR-006                 | DDM MU máx 20 + Edge Case |
| Campos obrigatórios mínimos sempre presentes: `event_*`, `action_code`, `module_code`, `user_login`          | FR-001, FR-002, FR-007 | DDM (DE)                  |
| `entity_id`/`affected_cpf` opcionais; ausência marcada de forma consistente                                  | FR-005                 | Edge Case                 |
| Contexto batch obrigatório quando `action_code = BT`                                                         | FR-008                 | DDM `FA..FE`              |

---

## Restrições de imutabilidade

- Gatilho `BEFORE UPDATE OR DELETE ON audit_event` → `RAISE EXCEPTION` (FR-010,
  SC-002). Defesa em profundidade junto à camada de aplicação (sem `update`/`delete`
  no repositório).
- Sem rotina de purga — retenção mínima de 10 anos garantida por política (FR-011,
  SC-005).

---

## Pontos de atenção

- **Mascaramento de `affected_cpf`**: dado sensível. Em logs, sempre mascarado.
  Na resposta de consulta ao auditor, decidir mascaramento total vs. parcial no
  design do DTO (ver `contracts/`). Nunca exposto em mensagens de erro (Princípio IV).
