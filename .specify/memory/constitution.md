<!--
SYNC IMPACT REPORT
==================
Version change: (template/unversioned) → 1.0.0
Bump rationale: Initial ratification — first concrete fill of the constitution
  template for the SIFAP 2.0 modernization workshop. MAJOR baseline (1.0.0).

Modified principles:
  - [PRINCIPLE_1_NAME] → I. Legacy-First Traceability (NON-NEGOTIABLE)
  - [PRINCIPLE_2_NAME] → II. Spec-Driven Development (EARS + REQ-IDs)
  - [PRINCIPLE_3_NAME] → III. Test-First & Behavioral Equivalence (NON-NEGOTIABLE)
  - [PRINCIPLE_4_NAME] → IV. Secure by Default (OWASP Top 10)
  - [PRINCIPLE_5_NAME] → V. Approved Toolchain & Stack Discipline

Added sections:
  - Technology Stack & Architecture Constraints (Section 2)
  - Development Workflow & Quality Gates (Section 3)

Removed sections: none (all template placeholders replaced)

Templates requiring updates:
  - .specify/templates/plan-template.md ✅ aligned (generic "Constitution Check"
    gate; no hardcoded principle names — no edit required)
  - .specify/templates/spec-template.md ✅ aligned (EARS/requirement structure
    consistent with Principles I & II — no edit required)
  - .specify/templates/tasks-template.md ✅ aligned (test-first task ordering
    consistent with Principle III — no edit required)
  - .github/copilot-instructions.md ✅ consistent (constitution derived from it)

Follow-up TODOs: none
-->

# SIFAP 2.0 Constitution

<!-- Modernization of the legacy SIFAP (Sistema de Fiscalização e Administração
de Pagamentos): Natural/Adabas → Java 21 + Next.js 15. -->

## Core Principles

### I. Legacy-First Traceability (NON-NEGOTIABLE)

No new-application code is generated before the corresponding legacy source has
been read and a requirement that points back to it exists.

- Every requirement MUST carry a `source_legacy:` line referencing
  `01-arqueologia/legado-sifap/natural-programs/*.NSN`,
  `01-arqueologia/legado-sifap/adabas-ddms/*.ddm`, or `[GREENFIELD]` with an
  explicit justification.
- The CI job `legacy-traceability` MUST reject any PR that violates this rule.
- Before writing EARS in Stage 2, the pair MUST have read the assigned Natural
  programs (HARD GATE — see `01-arqueologia/LEGACY-EXPLORATION-CHECKLIST.md`).

**Rationale**: A 29-year-old payments system encodes business rules nowhere else
documented. Skipping the legacy read produces plausible-but-wrong behavior and
silently drops fiscal rules, breaking the spec → code → test audit trail.

### II. Spec-Driven Development (EARS + REQ-IDs)

Specification precedes implementation, using the GitHub Spec-Kit flow.

- Every requirement MUST use EARS notation (Easy Approach to Requirements Syntax).
- Every requirement MUST have a unique `REQ-NNN` identifier.
- Tests MUST trace to REQ-IDs via inline comments.
- Architecturally significant decisions and any new dependency MUST be recorded
  in an ADR before adoption.

**Rationale**: EARS + REQ-IDs give every line of code and test a verifiable
parent requirement, making coverage, traceability, and the live demo defensible.

### III. Test-First & Behavioral Equivalence (NON-NEGOTIABLE)

Tests are written while implementing, never after the fact.

- Business logic MUST have automated tests written alongside the code that
  satisfies it; tests MUST NOT be deferred.
- Behavior translated from legacy MUST be guarded by equivalence tests that
  assert the modern result matches the legacy rule.
- Backend uses JUnit 5 + Testcontainers; frontend uses Vitest + Testing Library.
- Each test MUST reference the REQ-ID it verifies.

**Rationale**: Equivalence tests are the only objective proof that the Java/
Next.js system preserves SIFAP's fiscal behavior; deferred tests erode that proof.

### IV. Secure by Default (OWASP Top 10)

Security is a build-time gate, not a later review.

- Inputs MUST be validated at every system boundary (`@Valid` + Bean Validation
  at controllers; strict types at the frontend boundary).
- Secrets, API keys, and credentials MUST NOT be hardcoded; Azure secrets live
  only in `azurerm_key_vault_secret`; service-to-service auth uses Managed Identity.
- SQL access MUST go through JPA/JPQL only — no string concatenation.
- Sensitive data (CPF, benefit values) MUST be masked in logs and never exposed
  in commits, PR descriptions, or error messages.
- Authentication uses OAuth2/JWT (Spring Security); CORS is explicit — no `*` in
  production.

**Rationale**: SIFAP handles citizens' payment and benefit data; a single leaked
field or injection point is a regulatory and trust failure, not a bug.

### V. Approved Toolchain & Stack Discipline

The workshop runs on one fixed, shared toolchain and target stack.

- Allowed tools ONLY: VS Code (or Insiders), GitHub Copilot (Ask + Plan + Agent),
  GitHub Copilot CLI (optional), GitHub Spec-Kit, GitHub (Issues/PRs/Actions/
  Projects), Docker/Docker Compose, and Terraform (Azure provider).
- Alternative AI assistants, alternative IDEs, web chat UIs for code generation,
  and alternative SDD frameworks MUST NOT be used.
- The target stack is fixed: Java 21 + Spring Boot 3.3 + JPA/Hibernate +
  PostgreSQL 16 (backend); Next.js 15 App Router + TypeScript 5 strict + Tailwind
  + shadcn/ui (frontend); Terraform `plan` only — never `apply`.

**Rationale**: Mixed tools fragment the team and break the spec → code → test
traceability and the demos the workshop depends on.

## Technology Stack & Architecture Constraints

- **Architecture**: Modular Monolith, package-by-feature, bounded contexts; one
  Terraform module per Azure service area (networking, compute, database,
  monitoring).
- **Java**: Use Java 21 features (records for DTOs, sealed interfaces, pattern
  matching, virtual threads); never return `null` from public methods (use
  `Optional`); `@Transactional` only on the service layer; class names and
  comments in English; unit tests mandatory for business logic.
- **TypeScript/Next.js**: `strict: true` with no exceptions; server actions for
  mutations; never expose secrets in client components; named exports only.
- **REST APIs**: path convention `/api/v1/{resource}`; correct HTTP verbs and
  status codes (`201`, `204`, `409`); every endpoint documented with OpenAPI/
  Swagger annotations.
- **Terraform**: every resource tagged with `project`, `environment`, `owner`;
  `terraform fmt` and `terraform validate` MUST pass before commit.

## Development Workflow & Quality Gates

- **Branch strategy**: `spec/<NNN>-<feature>` → `develop` → `main` (no `stage`;
  see `00-GIT-WORKFLOW.md`).
- **Review**: no merge to `main` without at least one peer review.
- **CI gates** (must pass): `legacy-traceability`, build, tests, lint, and
  `terraform fmt`/`validate` for infrastructure changes.
- **Stage handoffs**: the guided 5-minute handoff conversation at each stage
  transition MUST NOT be skipped (see `00-TEAM-FLOW.md`).
- **Secrets hygiene**: secrets MUST NOT appear in commit messages, logs, or PR
  descriptions.

## Governance

This constitution supersedes other practices in conflict with it. All PRs and
reviews MUST verify compliance with the Core Principles; any deviation MUST be
justified in an ADR and recorded in the relevant PR.

- **Amendments**: proposed via PR that edits this file, including a Sync Impact
  Report and updates to any dependent templates and guidance documents. Approval
  requires at least one peer review.
- **Versioning policy** (semantic): MAJOR for backward-incompatible governance or
  principle removals/redefinitions; MINOR for a new principle/section or
  materially expanded guidance; PATCH for clarifications and non-semantic edits.
- **Compliance review**: principle adherence is checked at the plan-time
  Constitution Check gate and at PR review; unresolved violations block merge.
- **Runtime guidance**: `.github/copilot-instructions.md` is the operational
  companion to this constitution; when the two conflict, this constitution wins
  and the instructions file MUST be updated to match.

**Version**: 1.0.0 | **Ratified**: 2026-06-10 | **Last Amended**: 2026-06-10
