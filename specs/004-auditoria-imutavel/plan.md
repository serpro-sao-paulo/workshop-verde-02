# Implementation Plan: Trilha de Auditoria Imutavel

**Branch**: `004-setup-feature-branch` | **Date**: 2026-06-10 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/004-auditoria-imutavel/spec.md`

## Summary

Implementar a trilha de auditoria imutável do SIFAP 2.0 como um módulo (`auditoria`)
do Monolito Modular (ADR-003). Cada ação auditável (IN, AL, EX, LG, LO, BT, ER, AU,
RE) gera exatamente um registro append-only persistido em PostgreSQL 16, com os
pares campo/valor de estado anterior/posterior armazenados em colunas `JSONB`
(ADR-001), e contexto opcional de batch e correlação. A imutabilidade é garantida
por gatilho de banco (bloqueio de `UPDATE`/`DELETE`) somado à ausência de operações
de escrita pós-inserção na camada de aplicação. Consulta por entidade + período é
servida por endpoint REST versionado e índices compostos. Fonte legada:
`01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`.

## Technical Context

**Language/Version**: Java 21 (records, sealed interfaces, pattern matching)

**Primary Dependencies**: Spring Boot 3.3 (Web, Data JPA, Validation, Security),
Hibernate 6 com tipo `JSONB` (Hibernate `@JdbcTypeCode(SqlTypes.JSON)`), Flyway
para migrações, springdoc-openapi para documentação de API

**Storage**: PostgreSQL 16 — tabela `audit_event` append-only com colunas `JSONB`
para `before_values`/`after_values` (ADR-001); índices compostos para consulta por
entidade e período

**Testing**: JUnit 5 + Testcontainers (PostgreSQL real); testes de equivalência
contra as regras do `AUDITORIA.ddm`; cobertura obrigatória da lógica de negócio

**Target Platform**: Linux server (container Docker), backend serviço web

**Project Type**: Web service (backend Java) — módulo de um Monolito Modular;
sem frontend nesta feature (consulta exposta via REST)

**Performance Goals**: Escrita de evento não bloqueante no caminho da operação
auditada (registro síncrono, < 50 ms p95 por evento); consulta por entidade+período
< 500 ms p95 em volumetria histórica

**Constraints**: Imutabilidade absoluta (sem `UPDATE`/`DELETE` após persistência);
retenção mínima de 10 anos; máximo de 20 pares campo/valor por lista antes/depois;
ação `CO` (consulta) não persistida por política de volume; dados sensíveis (CPF,
valores) mascarados em logs

**Scale/Scope**: Trilha de toda a base SIFAP; alta volumetria histórica acumulada
(milhões de eventos); 12 requisitos funcionais (FR-001 a FR-012)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Princípio                                                 | Status             | Justificativa                                                                                                                                                                                                    |
| --------------------------------------------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| I. Legacy-First Traceability (NON-NEGOTIABLE)             | ✅ PASS             | Todos os FR-001..FR-012 carregam `source_legacy: AUDITORIA.ddm`. O modelo de dados deriva diretamente da FDT do DDM.                                                                                             |
| II. Spec-Driven Development (EARS + REQ-IDs)              | ✅ PASS             | Spec em EARS com IDs FR-001..FR-012. Decisões arquiteturais cobertas por ADR-001 (JSONB para MU) e ADR-003 (Monolito Modular). Sem novas dependências fora do stack aprovado.                                    |
| III. Test-First & Behavioral Equivalence (NON-NEGOTIABLE) | ✅ PASS (planejado) | Plano exige JUnit 5 + Testcontainers escritos junto à implementação; testes de equivalência para imutabilidade, faixa de 20 pares e exclusão de `CO`; cada teste cita o FR-ID.                                   |
| IV. Secure by Default (OWASP Top 10)                      | ✅ PASS             | Imutabilidade reforçada por gatilho de BD; acesso só via JPA/JPQL (sem concatenação SQL); CPF/valores mascarados em logs; consulta protegida por JWT (ROLE_AUDITOR/ROLE_ADMIN, ADR-005); `@Valid` no controller. |
| V. Approved Toolchain & Stack Discipline                  | ✅ PASS             | Java 21 + Spring Boot 3.3 + JPA/Hibernate + PostgreSQL 16; sem dependências fora do stack fixo.                                                                                                                  |

**Resultado**: Sem violações. Nenhuma entrada em Complexity Tracking necessária.

## Project Structure

### Documentation (this feature)

```text
specs/004-auditoria-imutavel/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
│   └── audit-api.openapi.yaml
├── checklists/
│   └── requirements.md  # Pre-existing spec checklist
└── tasks.md             # Phase 2 output (/speckit.tasks — NOT created here)
```

### Source Code (repository root)

A aplicação backend é criada pela equipe no Estágio 3. Esta feature adiciona o
módulo `auditoria` ao Monolito Modular (ADR-003), com fronteiras package-by-feature:

```text
backend/
├── src/main/java/com/sifap/auditoria/
│   ├── domain/                 # Entidades de domínio e regras (EventoAuditoria, AcaoAuditoria)
│   │   ├── AuditEvent.java
│   │   ├── AuditAction.java          # enum: IN, AL, EX, LG, LO, BT, ER, AU, RE (CO excluído)
│   │   ├── FieldChange.java          # par campo/valor (mapeado em JSONB)
│   │   ├── BatchContext.java
│   │   └── CorrelationContext.java
│   ├── application/            # Serviços de aplicação (registro, consulta)
│   │   ├── AuditRecordingService.java
│   │   └── AuditQueryService.java
│   └── infrastructure/         # Persistência e API
│       ├── persistence/
│       │   ├── AuditEventRepository.java     # Spring Data JPA (somente save/find)
│       │   └── AuditEventEntity.java         # @JdbcTypeCode(SqlTypes.JSON)
│       └── web/
│           ├── AuditController.java          # /api/v1/audit-events
│           └── dto/                          # records de request/response
└── src/test/java/com/sifap/auditoria/
    ├── AuditRecordingServiceTest.java
    ├── AuditImmutabilityTest.java            # Testcontainers — bloqueio de UPDATE/DELETE
    ├── AuditQueryServiceTest.java
    └── AuditFieldChangeLimitTest.java

db/migration/                   # Flyway (ADR-001)
└── V004__create_audit_event.sql
```

**Structure Decision**: Web service (backend Java) como módulo do Monolito Modular.
A feature é puramente backend — não há UI nesta entrega; a consulta de auditoria é
exposta via REST (`/api/v1/audit-events`) e consumida por ferramentas/telas futuras.
Estrutura package-by-feature conforme ADR-003: `com.sifap.auditoria.{domain,application,infrastructure}`.

## Complexity Tracking

> Nenhuma violação de Constitution Check. Seção não aplicável.
