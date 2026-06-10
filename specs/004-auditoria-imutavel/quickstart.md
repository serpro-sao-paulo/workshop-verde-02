# Quickstart — Validação da Trilha de Auditoria Imutavel

**Feature**: `004-auditoria-imutavel` | **Date**: 2026-06-10

Guia de validação end-to-end que prova que a feature funciona. Detalhes de schema e
contrato estão em [data-model.md](data-model.md) e
[contracts/audit-api.openapi.yaml](contracts/audit-api.openapi.yaml); não são
duplicados aqui. A implementação detalhada será decomposta em `tasks.md`
(`/speckit.tasks`).

## Pré-requisitos

- Java 21 (JDK) e Maven/Gradle configurados
- Docker em execução (Testcontainers sobe PostgreSQL 16 real)
- Backend do Monolito Modular com o módulo `com.sifap.auditoria` (ADR-003)

## Setup

```bash
# Na raiz do backend
docker compose up -d db      # PostgreSQL 16 local (paridade)
./mvnw flyway:migrate        # aplica V004__create_audit_event.sql (tabela + gatilho + índices)
```

## Execução dos testes (prova de comportamento)

```bash
./mvnw test -Dtest="Audit*"
```

Os testes usam Testcontainers (PostgreSQL real) e cada um cita o FR-ID que verifica.

## Cenários de validação

### Cenário 1 — Registrar evento auditável gera exatamente 1 registro (US1 / FR-001, FR-002, FR-003, FR-007)

- **Setup**: invocar `AuditRecordingService` para uma operação `AL` (alteração) de
  uma entidade `BENF`.
- **Ação**: concluir a operação.
- **Esperado**: exatamente um `audit_event` persistido com `id` sequencial,
  `event_date`/`event_time`/`event_timestamp`, `action_code = AL`, `module_code`,
  `user_login` e contexto de sessão preenchidos.

### Cenário 2 — Registro é imutável (US1 / FR-010, SC-002)

- **Setup**: persistir um evento de auditoria.
- **Ação**: tentar `UPDATE` e `DELETE` do registro (via repositório e via SQL direto).
- **Esperado**: ambas as tentativas falham; o gatilho `BEFORE UPDATE OR DELETE`
  lança exceção e o registro original permanece intacto.

### Cenário 3 — Estado antes/depois com limite de 20 pares (US1 / FR-006)

- **Setup**: evento `AL` com listas `before_values`/`after_values`.
- **Ação A**: 20 pares → persiste em `JSONB` e recupera idêntico.
- **Ação B**: 21+ pares → falha de validação registrada; trilha não corrompida.

### Cenário 4 — Ação `CO` (consulta) não é persistida (FR-004)

- **Ação**: solicitar registro de um evento `CO`.
- **Esperado**: nenhum `audit_event` é criado; sem erro lançado.

### Cenário 5 — Consulta por entidade e período retorna o filtro, incluindo exclusões (US2 / FR-012, SC-003)

- **Setup**: eventos de múltiplas entidades em datas distintas, incluindo um `EX`.
- **Ação**: `GET /api/v1/audit-events?entityType=BENF&entityId=...&dateFrom=...&dateTo=...`
  com JWT `ROLE_AUDITOR`.
- **Esperado**: HTTP 200; somente eventos do filtro, em ordem cronológica; o evento
  `EX` aparece explicitamente (corrige o defeito do legado `RELAUDIT.NSN`).

### Cenário 6 — Contexto batch e correlação (US3 / FR-008, FR-009, SC-004)

- **Setup**: execução batch (`BT`) com `batch_cycle`, `batch_seq`, `batch_job_name`,
  `batch_status`; e uma operação composta com `correlation_id`.
- **Ação**: registrar e consultar.
- **Esperado**: metadados de batch presentes; consulta por `correlationId` retorna os
  passos com `correlation_seq` ordenado.

### Cenário 7 — Autorização (FR-005 / Princípio IV / ADR-005)

- **Ação**: chamar a consulta sem JWT e com JWT sem papel de auditoria.
- **Esperado**: HTTP 401 (sem token) e HTTP 403 (papel insuficiente); `affected_cpf`
  retornado mascarado quando autorizado.

## Critérios de aceite do quickstart

- [ ] `flyway:migrate` cria `audit_event`, gatilho de imutabilidade e os 4 índices
- [ ] Todos os cenários 1–7 passam via `./mvnw test`
- [ ] Nenhum teste exige operação de `UPDATE`/`DELETE` na trilha
- [ ] CPF e valores nunca aparecem em log de teste sem máscara
