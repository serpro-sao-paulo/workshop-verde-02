<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# Design do Modular Monolith — SIFAP 2.0

![ESTÁGIO 02 Spec Moderna](https://img.shields.io/badge/ESTÁGIO-02%20Spec%20Moderna-00A4EF?style=for-the-badge) ![ARQUITETURA Modular Monolith](https://img.shields.io/badge/ARQUITETURA-Modular%20Monolith-1A1A1A?style=for-the-badge) ![AGENTE architect](https://img.shields.io/badge/AGENTE-@architect-737373?style=for-the-badge)

> 🗺 **Você está aqui:** [Kit PT-BR](../README.md) → [Estágio 2](README.md) → **modular-monolith-design**

**Time:** Workshop Verde 02
**Data:** 2026-06-10
**Inputs:** [`bounded-contexts.md`](bounded-contexts.md) · [`SPECIFICATION.md`](SPECIFICATION.md) · [`ADRs/`](ADRs/)
**Base package:** `br.gov.sifap`
**Estilo de comunicação inter-context:** **Misto** — queries/commands via interface publicada + domain events in-process (decisão herdada da §4 do bounded-contexts).

---

## 1. Estrutura de Packages

Um package top-level por bounded context. Apenas `api/` e as interfaces explicitamente exportadas em `spi/` (service provider interface, consumida por outros contextos) são públicas. `domain/`, `service/` e `repository/` são internos ao módulo.

```text
br.gov.sifap/
├── beneficiary/                  # Bounded Context: Beneficiary Registry
│   ├── api/                      # REST controllers (público)
│   ├── spi/                      # Interfaces exportadas: BeneficiaryQuery + eventos
│   ├── domain/                   # Beneficiary, Dependent, Status (interno)
│   ├── service/                  # Regras de cadastro, CPF MOD 11, auto-suspensão (interno)
│   └── repository/               # Acesso a BENEFICIARIO (interno)
├── program/                      # Bounded Context: Social Program Eligibility
│   ├── api/
│   ├── spi/                      # SocialProgramQuery, EligibilityService
│   ├── domain/                   # SocialProgram, EligibilityRule, CalculationParameters
│   ├── service/
│   └── repository/               # PROGRAMA-SOCIAL + tabelas paramétricas (MYS-022)
├── payment/                      # Bounded Context: Benefit & Payment Calculation
│   ├── api/
│   ├── spi/                      # PaymentQuery, comando markPaymentReconciled, eventos
│   ├── domain/                   # Payment, Discount, BenefitResult (rotina canônica · ADR-002)
│   ├── service/                  # BenefitCalculationService, DiscountCalculationService, CorrectionService
│   └── repository/               # Acesso a PAGAMENTO
├── reconciliation/               # Bounded Context: Bank Reconciliation
│   ├── api/
│   ├── spi/                      # ReconciliationService, eventos
│   ├── domain/                   # ReconciliationBatch, ReconciliationItem, Cnab240Record
│   ├── service/                  # Parsing CNAB 240, confronto com tolerância
│   └── repository/               # Ledger de conciliação (dado próprio)
├── audit/                        # Bounded Context: Reporting & Audit
│   ├── api/
│   ├── spi/                      # AuditService.record(...)
│   ├── domain/                   # AuditEntry (append-only), Report
│   ├── service/                  # PaymentReportService, AuditReportService
│   └── repository/               # Acesso a AUDITORIA (append-only)
└── shared/                       # Transversal: exceções, tipos-base (Money, Cpf, Competence),
                                 #   RoundingPolicy (ADR-003), publicação de eventos
```

**Regras de visibilidade:**

- Nenhum contexto importa `domain/` ou `repository/` de outro — somente `spi/`.
- DTOs que cruzam fronteira vivem em `spi/` como **Java records** imutáveis.
- `shared/` não contém regra de negócio — apenas tipos-base e infraestrutura (incl. `RoundingPolicy` central do [ADR-003](ADRs/adr-003-politica-arredondamento.md)).

---

## 2. Interfaces de Módulo (SPI)

> Assinaturas Java 21. Records para DTOs cross-context; `Optional` para retornos anuláveis. Estas são **fronteiras** — a implementação pertence ao Estágio 3.

### 2.1 Beneficiary Registry — `br.gov.sifap.beneficiary.spi`

```java
public interface BeneficiaryQuery {
    Optional<BeneficiaryView> findById(long beneficiaryId);
    boolean existsActive(long beneficiaryId);
}

public record BeneficiaryView(
    long beneficiaryId,
    String status,          // 'A','S','C','D','I'
    int age,
    int regionCode,
    int dependentCount
) {}

// Domain event publicado (BR-015 / REQ-005; auditoria greenfield · MYS-017)
public record BeneficiarySuspended(long beneficiaryId, String reason, Instant occurredAt) {}
```

### 2.2 Social Program Eligibility — `br.gov.sifap.program.spi`

```java
public interface SocialProgramQuery {
    Optional<SocialProgramView> getById(int programId);
    CalculationParameters getCalculationParameters(int programId);
}

public interface EligibilityService {
    EligibilityResult evaluate(long beneficiaryId, int programId);   // REQ-005 (BR-005)
}

// VLR-BASE puro; FATOR-K aplicado uma única vez pelo cálculo (ADR-001)
public record SocialProgramView(int programId, char type, BigDecimal baseValuePure, BigDecimal reAdjustFactor) {}
public record CalculationParameters(Map<Integer,BigDecimal> regionalFactors, List<IncomeBracket> incomeBrackets) {}
public record EligibilityResult(boolean eligible, List<String> reasons) {}
```

### 2.3 Benefit & Payment Calculation — `br.gov.sifap.payment.spi`

```java
public interface BenefitCalculationService {           // rotina canônica única · ADR-002
    BenefitResult calculate(long beneficiaryId, int programId, int competence); // REQ-010..014
}

public interface PaymentQuery {
    Optional<PaymentView> findById(long paymentId);     // consumido por Reconciliation e Audit
    List<PaymentView> findByCompetence(int competence);
}

public interface PaymentCommand {
    void markPaymentReconciled(long paymentId, String reconciliationRef); // mantém escritor único de PAGAMENTO
}

public record PaymentView(long paymentId, long beneficiaryId, int competence,
                          BigDecimal grossAmount, BigDecimal netAmount, char status) {}
public record BenefitResult(BigDecimal grossAmount, BigDecimal netAmount, BigDecimal discountTotal);

// Domain event publicado (REQ-010/015)
public record PaymentGenerated(long paymentId, long beneficiaryId,
                               BigDecimal grossAmount, BigDecimal netAmount, int competence) {}
```

### 2.4 Bank Reconciliation — `br.gov.sifap.reconciliation.spi`

```java
public interface ReconciliationService {
    ReconciliationReport reconcile(byte[] cnab240File);   // BR-013
}

public record ReconciliationReport(int matched, int diverged, BigDecimal totalDelta) {}

// Domain events publicados
public record DivergenceDetected(long paymentId, BigDecimal sifapAmount,
                                 BigDecimal bankAmount, BigDecimal delta, String auditType) {} // "DV"
public record PaymentReconciled(long paymentId, String reconciliationRef) {}
```

### 2.5 Reporting & Audit — `br.gov.sifap.audit.spi`

```java
public interface AuditService {
    void record(AuditEntry entry);          // funil único de escrita de auditoria (append-only)
}

public interface ReportService {
    PaymentReport generatePaymentReport(int competence);   // REQ-016 (arredondamento · ADR-003)
    AuditReport generateAuditReport(AuditFilter filter);   // MYS-019: não esconder exclusões
}

public record AuditEntry(String entityType, long entityId, String action,
                         String beforeJson, String afterJson, String correlationId, Instant occurredAt) {}
```

---

## 3. Comunicação Cross-Context

**Decisão da equipe: comunicação MISTA.** Leituras síncronas (queries) e comandos diretos usam **interface direta** (`spi/`); fatos consumados usam **domain events** in-process (`ApplicationEventPublisher`). Justificativa: a leitura precisa de resposta imediata (cálculo não pode prosseguir sem os dados da pessoa/programa), enquanto auditoria/relatório reagem a fatos e não devem acoplar o produtor.

| De | Para | Mecanismo | Dados trocados |
| --- | --- | --- | --- |
| `payment` | `beneficiary` | Interface direta (`BeneficiaryQuery`) | `beneficiaryId` → `BeneficiaryView` |
| `payment` | `program` | Interface direta (`SocialProgramQuery`) | `programId` → `SocialProgramView` + `CalculationParameters` |
| `program` | `beneficiary` | Interface direta (`BeneficiaryQuery`) | `beneficiaryId` → `BeneficiaryView` |
| `reconciliation` | `payment` | Interface direta (`PaymentQuery` + `PaymentCommand`) | `paymentId` → `PaymentView`; comando `markPaymentReconciled` |
| `reconciliation` | `audit` | Domain event (`DivergenceDetected`) | ids + valores + delta + `auditType` |
| `payment` | `audit` | Domain event (`PaymentGenerated`) | ids + valores + competência |
| `beneficiary` | `audit` | Domain event (`BeneficiarySuspended`) | `beneficiaryId` + motivo + timestamp |
| `audit` | `payment` | Interface direta (`PaymentQuery`, read-only) | `competence` → `List<PaymentView>` |

**Invariantes:** (1) escritor único por DDM — `PAGAMENTO` só por `payment`; `AUDITORIA` só por `audit`. (2) Nenhuma chamada HTTP entre módulos (é monolito). (3) Eventos não carregam entidades — apenas ids + dados primitivos.

---

## 4. Diagrama C4 Component (Nível 3)

```mermaid
flowchart TB
    FE["Frontend<br/>Next.js 15"]
    DB[("PostgreSQL 16")]
    BANK["Banco Pagador<br/>CNAB 240"]

    subgraph BEN["beneficiary · Beneficiary Registry"]
        BEN_API["BeneficiaryController<br/>api/"]
        BEN_SVC["BeneficiaryService<br/>+ CpfValidator (MOD 11)"]
        BEN_REPO["BeneficiaryRepository"]
    end
    subgraph PRG["program · Social Program Eligibility"]
        PRG_API["ProgramController<br/>api/"]
        PRG_SVC["EligibilityService"]
        PRG_REPO["SocialProgramRepository"]
    end
    subgraph PAY["payment · Benefit & Payment Calculation"]
        PAY_API["PaymentController<br/>api/"]
        PAY_SVC["BenefitCalculationService<br/>(rotina canônica · ADR-002)"]
        PAY_REPO["PaymentRepository"]
    end
    subgraph REC["reconciliation · Bank Reconciliation"]
        REC_API["ReconciliationController<br/>api/"]
        REC_SVC["ReconciliationService"]
        REC_REPO["ReconciliationRepository"]
    end
    subgraph AUD["audit · Reporting & Audit"]
        AUD_API["ReportController<br/>api/"]
        AUD_SVC["AuditService + ReportService"]
        AUD_REPO["AuditRepository (append-only)"]
    end

    FE -->|REST /api/v1| BEN_API
    FE -->|REST /api/v1| PRG_API
    FE -->|REST /api/v1| PAY_API
    FE -->|REST /api/v1| REC_API
    FE -->|REST /api/v1| AUD_API

    BEN_API --> BEN_SVC --> BEN_REPO --> DB
    PRG_API --> PRG_SVC --> PRG_REPO --> DB
    PAY_API --> PAY_SVC --> PAY_REPO --> DB
    REC_API --> REC_SVC --> REC_REPO --> DB
    AUD_API --> AUD_SVC --> AUD_REPO --> DB

    PAY_SVC -->|"BeneficiaryQuery"| BEN_SVC
    PAY_SVC -->|"SocialProgramQuery"| PRG_SVC
    PRG_SVC -->|"BeneficiaryQuery"| BEN_SVC
    REC_SVC -->|"PaymentQuery + markReconciled"| PAY_SVC
    REC_SVC -.->|"event: DivergenceDetected"| AUD_SVC
    PAY_SVC -.->|"event: PaymentGenerated"| AUD_SVC
    BEN_SVC -.->|"event: BeneficiarySuspended"| AUD_SVC
    AUD_SVC -->|"PaymentQuery (read-only)"| PAY_SVC
    REC_SVC -->|CNAB 240| BANK

    classDef ctx fill:#0f172a,stroke:#334155,color:#e2e8f0
    classDef ext fill:#1e293b,stroke:#334155,color:#e2e8f0
    class BEN_API,BEN_SVC,BEN_REPO,PRG_API,PRG_SVC,PRG_REPO,PAY_API,PAY_SVC,PAY_REPO,REC_API,REC_SVC,REC_REPO,AUD_API,AUD_SVC,AUD_REPO ctx
    class FE,DB,BANK ext
```

> **Legenda:** seta cheia = chamada síncrona (REST, interface direta ou acesso a dados) · seta tracejada = domain event in-process.

---

## 5. Resumo de Endpoints

> Convention: `/api/v1/{resource}`. Detalhes de schema no [openapi.yaml](openapi.yaml). Endpoints derivados dos REQ-IDs da spec.

### Beneficiary Registry (`/api/v1/beneficiaries`)

| Método | Path | Resumo | REQ |
| --- | --- | --- | --- |
| POST | `/api/v1/beneficiaries` | Cadastra beneficiário (valida CPF MOD 11; auto-suspensão >75) | REQ-001, REQ-005 |
| GET | `/api/v1/beneficiaries/{id}` | Consulta beneficiário | — (CONSBENF) |
| POST | `/api/v1/beneficiaries/{id}/dependents` | Inclui dependente (regras de status, unicidade, limite 5) | REQ-002, REQ-003, REQ-004 |

### Social Program Eligibility (`/api/v1/programs`)

| Método | Path | Resumo | REQ |
| --- | --- | --- | --- |
| POST | `/api/v1/programs` | Cadastra programa social (unicidade de código) | REQ-006 |
| GET | `/api/v1/programs/{id}` | Consulta programa (valor base puro + fatores) | REQ-006 |
| GET | `/api/v1/programs/{id}/eligibility?beneficiaryId=` | Avalia elegibilidade | REQ-005 (BR-005) |

### Benefit & Payment Calculation (`/api/v1/payments`)

| Método | Path | Resumo | REQ |
| --- | --- | --- | --- |
| POST | `/api/v1/payments/cycles` | Gera ciclo mensal (corte de elegibilidade) | REQ-015 |
| POST | `/api/v1/payments:calculate` | Calcula benefício online (mesma rotina canônica) | REQ-010..014 |
| GET | `/api/v1/payments/{id}` | Consulta pagamento | — |
| PATCH | `/api/v1/payments/{id}/reconciliation` | Marca pagamento conciliado | (suporte a REC) |

### Bank Reconciliation (`/api/v1/reconciliations`)

| Método | Path | Resumo | REQ |
| --- | --- | --- | --- |
| POST | `/api/v1/reconciliations` | Submete arquivo CNAB 240 e concilia | (BR-013 · OQ-BC) |

### Reporting & Audit (`/api/v1/reports`, `/api/v1/audit`)

| Método | Path | Resumo | REQ |
| --- | --- | --- | --- |
| GET | `/api/v1/reports/payments?competence=` | Relatório totalizador (arredondamento ADR-003) | REQ-016 |
| GET | `/api/v1/audit?entityType=&from=&to=` | Relatório de auditoria (sem esconder exclusões) | (MYS-019) |

---

## 6. ADRs Relacionados

| ADR | Status | Parte do design afetada |
| --- | --- | --- |
| [ADR-001](ADRs/adr-001-vlr-base-fator-k-semantica.md) | Accepted | `SocialProgramView.baseValuePure` + `reAdjustFactor` separados; FATOR-K aplicado só no `payment`. |
| [ADR-002](ADRs/adr-002-formula-canonica-calculo-beneficio.md) | Accepted | `BenefitCalculationService` único em `payment.service`, chamado por API online e Batch Worker. |
| [ADR-003](ADRs/adr-003-politica-arredondamento.md) | Accepted | `shared.RoundingPolicy` (HALF_UP, 2 casas) aplicada no cálculo e nos relatórios. |
| [ADR-004](ADRs/adr-004-monolito-modular.md) | Accepted | Estilo Modular Monolith: 5 packages + `shared`, fronteiras validadas por ArchUnit. |
| [ADR-005](ADRs/adr-005-estrategia-migracao-dados.md) | Accepted | Migração incremental por contexto (Strangler Fig); mapeamento PE/MU por módulo. |
| [ADR-006](ADRs/adr-006-autenticacao-autorizacao.md) | Accepted | Gov.br OIDC + JWT stateless + RBAC nos controllers `api/`. |

---

## 7. Definição de Pronto

- [x] Estrutura de packages mapeia 1:1 para os 5 bounded contexts
- [x] Cada contexto tem interface pública definida (assinaturas Java em `spi/`)
- [x] Comunicação cross-context especificada (mecanismo + dados) — §3
- [x] Diagrama Mermaid C4 component (§4) com a paleta do kit
- [x] Esqueleto OpenAPI com ≥1 endpoint por contexto ([openapi.yaml](openapi.yaml))
- [x] Design referencia ADRs e REQ-IDs relacionados

---

<sub>↑ <a href="bounded-contexts.md">bounded-contexts</a> · <a href="SPECIFICATION.md">SPECIFICATION</a> · <a href="openapi.yaml">openapi.yaml</a></sub>
