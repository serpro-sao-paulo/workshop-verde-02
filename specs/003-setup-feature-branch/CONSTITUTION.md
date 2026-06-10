# CONSTITUTION - Backend Modernization from legado-sifap (003-setup-feature-branch)

- Version: 1.0.0
- Date: 2026-06-10
- Approvers: @enterprise-architect, @technical-lead, @infosec-lead
- Inherits from: .specify/memory/constitution.md

## 1. Stack
| ID  | Rule                                                                           | Violation consequence                       |
| --- | ------------------------------------------------------------------------------ | ------------------------------------------- |
| C1  | Backend services MUST run on Java 21 (Temurin) and Spring Boot 3.3.x.          | CI build fails.                             |
| C2  | APIs MUST use /api/v1/* paths and OpenAPI annotations on all public endpoints. | PR review blocks merge.                     |
| C3  | PostgreSQL 16 is the only system of record for modernized backend data.        | InfoSec exception required.                 |
| C4  | Cloud resources for this feature MUST be Azure-only.                           | ADR + architecture board approval required. |

## 2. Security
| ID  | Rule                                                                                                                        | Violation consequence                 |
| --- | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| C5  | Service-to-service auth MUST use Azure Managed Identity; no static client secrets in repo.                                  | PR rejected.                          |
| C6  | Secrets MUST be loaded from Key Vault at runtime; no plaintext secrets in files, logs, or tests.                            | Secret scan fails and merge blocked.  |
| C7  | OWASP baseline is mandatory: input validation, parameterized persistence via JPA/JPQL, and deny-by-default security config. | Security review blocks release.       |
| C8  | Production CORS allowlist MUST be explicit; wildcard origin is forbidden.                                                   | Deployment pipeline blocks promotion. |

## 3. Data
| ID  | Rule                                                                                                           | Violation consequence            |
| --- | -------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| C9  | Every REQ in this feature MUST include source_legacy pointing to .NSN/.ddm or [GREENFIELD] with justification. | legacy-traceability check fails. |
| C10 | CPF and benefit amounts are sensitive and MUST be masked in application logs and error payloads.               | PR blocked by security gate.     |
| C11 | Monetary fields MUST use NUMERIC(15,2) in schema and BigDecimal in Java; FLOAT/DOUBLE are forbidden.           | DBA review rejects migration.    |
| C12 | Audit records MUST be append-only; UPDATE/DELETE on audit storage is forbidden.                                | Migration rejected.              |

## 4. Operations
| ID  | Rule                                                                                   | Violation consequence             |
| --- | -------------------------------------------------------------------------------------- | --------------------------------- |
| C13 | Each public endpoint MUST emit structured logs with requestId, actorId, and latencyMs. | Observability checklist fails.    |
| C14 | Every user-facing API use case MUST define an SLO target in spec requirements.         | Spec review blocks plan approval. |
| C15 | Production deployments require two reviewers and linked change ticket.                 | Pipeline blocks deployment.       |

## 5. Process
| ID  | Rule                                                                                                                        | Violation consequence |
| --- | --------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| C16 | Work MUST stay in branch spec/NNN-feature or NNN-feature mapped to this spec; direct commits to main/develop are forbidden. | PR rejected.          |
| C17 | Requirements MUST use EARS + REQ-ID, and tests MUST reference REQ-ID being validated.                                       | Quality gate fails.   |
| C18 | Significant architectural changes (module boundaries, data model shifts, new dependencies) require ADR before merge.        | Code review blocks.   |

## 6. Compliance
| ID  | Rule                                                                                                            | Violation consequence             |
| --- | --------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| C19 | LGPD subject-right flows (access/export/delete where applicable) MUST be represented in requirements and tests. | Compliance gate blocks release.   |
| C20 | Audit trail completeness for payment and beneficiary operations MUST be verifiable before release.              | Release manager blocks promotion. |

## 7. Mutable vs immutable
- Mutable via ADR + InfoSec sign-off: C13, C14, C15, C16, C17, C18.
- Immutable (constitutional amendment required): C1, C2, C3, C4, C5, C6, C7, C8, C9, C10, C11, C12, C19, C20.

## 8. Amendment process
Open a PR changing this file, include rationale + impacted controls, and update version by semver (minor for additive rules, major for breaking governance changes). Approval from all listed approvers is mandatory.