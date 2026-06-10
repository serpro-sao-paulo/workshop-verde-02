# Phase 0 — Research: Trilha de Auditoria Imutavel

**Feature**: `004-auditoria-imutavel` | **Date**: 2026-06-10
**Fonte legada**: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm` (Arquivo Adabas 153)

## Resumo

A Technical Context do plano não contém marcadores `NEEDS CLARIFICATION`: o stack
é fixo pela Constitution (Java 21 + Spring Boot 3.3 + JPA/Hibernate + PostgreSQL 16,
JUnit 5 + Testcontainers) e as decisões estruturais já estão registradas em ADRs.
Esta pesquisa consolida as decisões técnicas que sustentam o plano e as ancora na
FDT do `AUDITORIA.ddm`.

---

## Decisão 1 — Mapeamento dos grupos MU antes/depois para `JSONB`

- **Decisão**: Persistir `GRP-ANTES` (DB/DC) e `GRP-DEPOIS` (DE/DF) como duas colunas
  `JSONB` (`before_values`, `after_values`), cada uma um array de objetos
  `{ "field": "<nome>", "value": "<valor>" }`.
- **Racional**: Os campos `CAMPO-ALTERADO-ANT/VALOR-ANTERIOR` e `CAMPO-ALTERADO-DEP/
  VALOR-POSTERIOR` são MU paralelos (máx. 20 ocorrências) lidos sempre em conjunto
  com o evento, nunca consultados isoladamente nem indexados. Conforme **ADR-001**,
  `JSONB` evita 40 colunas esparsas ou uma tabela filha sem ganho de consulta,
  preserva a flexibilidade de schema (nomes de campo variam por entidade) e mantém
  o evento como agregado único e atômico.
- **Alternativas consideradas**:
  - *Tabela filha normalizada* (`audit_field_change`): rejeitada — gera ~até 40
    linhas por evento sem necessidade de query por par campo/valor; aumenta custo
    de escrita no caminho crítico de auditoria.
  - *Colunas planas* (`field_before_1..20`): rejeitada — esquema esparso, frágil e
    acoplado ao limite 20.
- **Validação**: limite de 20 pares (FR-006) aplicado na camada de domínio antes da
  serialização; excesso → falha de validação registrada sem corromper a trilha.

## Decisão 2 — Imutabilidade reforçada por gatilho de banco + camada de aplicação

- **Decisão**: Append-only em duas camadas: (a) o repositório só expõe `save`/`find`
  — nenhuma operação de `update`/`delete`; (b) gatilho PostgreSQL `BEFORE UPDATE OR
  DELETE` na tabela `audit_event` que lança exceção, bloqueando qualquer alteração
  mesmo fora da aplicação.
- **Racional**: O cabeçalho do DDM declara "REGISTRO IMUTAVEL - NAO PERMITE UPDATE/
  DELETE" e "ESTE ARQUIVO NAO DEVE SER REORGANIZADO" (obrigatoriedade legal IN-TCU
  63/2010). Defesa em profundidade satisfaz FR-010 e SC-002 e atende o Princípio IV
  (Secure by Default) — a garantia não depende só de disciplina de código.
- **Alternativas consideradas**:
  - *Somente disciplina de código*: rejeitada — não protege contra acesso direto ao
    BD ou bugs futuros.
  - *Permissões `REVOKE UPDATE,DELETE`*: complementar, mas o gatilho dá mensagem de
    erro explícita e auditável; pode ser somado em hardening de infraestrutura.

## Decisão 3 — Exclusão de eventos `CO` (consulta)

- **Decisão**: O enum de ações modela apenas IN, AL, EX, LG, LO, BT, ER, AU, RE. A
  ação `CO` não é persistida; tentativa de registrar `CO` é descartada na camada de
  aplicação sem erro.
- **Racional**: O DDM nota "ACOES 'CO' (CONSULTA) NAO SAO GRAVADAS DESDE 2010 POR
  QUESTAO DE VOLUME (DECISAO CGTI - PORT. 213/2010)". Reproduz FR-004 preservando a
  decisão de volume vigente.
- **Alternativas consideradas**:
  - *Persistir `CO` com flag desabilitada*: rejeitada — viola a política de volume e
    a Assumption do spec.

## Decisão 4 — Consulta por entidade + período NÃO oculta exclusões

- **Decisão**: O serviço de consulta filtra por `entity_type` + `entity_id` +
  intervalo de datas e retorna **todos** os eventos do filtro, incluindo `EX`
  (exclusão), em ordem cronológica.
- **Racional**: O DDM alerta "PROGRAMA RELAUDIT.NSN FILTRA ACOES 'EX' NA EXIBICAO"
  — um comportamento legado que ocultava exclusões e exigia consulta direta via
  SYSAOS. FR-012 corrige explicitamente esse defeito: nenhum mascaramento de tipo de
  ação. Documentado como melhoria intencional sobre o legado.
- **Índice**: espelha o superdescriptor `S2 = TIPO-ENTIDADE + ID-ENTIDADE + DT-EVENTO`
  do DDM → índice composto `(entity_type, entity_id, event_date)`.

## Decisão 5 — Identificador, data/hora e retenção

- **Decisão**: Chave primária `BIGINT GENERATED ALWAYS AS IDENTITY` (sequencial
  único, espelha `NUM-AUDITORIA` N(15), FR-001). Persistir `event_date` (DATE),
  `event_time` (TIME) e `event_timestamp` (`TIMESTAMP`/`TIMESTAMPTZ`, espelha
  `TS-EVENTO` AAAAMMDDHHMMSS, FR-002). Retenção mínima de 10 anos (FR-011/SC-005) é
  garantida por política operacional: nenhuma rotina de purga é implementada
  (consistente com "NENHUM REGISTRO PURGADO" do DDM).
- **Racional**: Mantém paridade com a FDT e a obrigação legal (Art. 14, Lei 8.159;
  IN-TCU 63/2010).

## Decisão 6 — Autorização da consulta de auditoria

- **Decisão**: Endpoint de consulta protegido por JWT; acesso restrito a
  `ROLE_AUDITOR` e `ROLE_ADMIN` (mapeamento de perfis legado AUD/ADM conforme
  **ADR-005**). Registro de eventos é interno (chamado pelos demais módulos), não
  exposto como endpoint público de escrita.
- **Racional**: Princípio IV (Secure by Default) e ADR-005. CPF e valores são dados
  sensíveis — mascarados em logs e nunca expostos em mensagens de erro.

## Decisão 7 — Versionamento e formato da API

- **Decisão**: Endpoint `GET /api/v1/audit-events` com parâmetros de filtro;
  documentado via OpenAPI (springdoc). Status codes corretos (`200`, `400`, `401`,
  `403`).
- **Racional**: Convenção REST da Constitution (`/api/v1/{resource}`, OpenAPI
  obrigatório).

---

## Itens em aberto (herdados do spec — não bloqueiam o plano)

- **FATOR-K / mistérios de cálculo**: pertencem a outras features (cálculo de
  pagamento), fora do escopo da trilha de auditoria.
- **Granularidade de mascaramento de CPF na resposta de consulta**: a decidir no
  design de DTO (mascaramento total vs. parcial para auditor) — registrado em
  data-model como ponto de atenção; não bloqueia Phase 1.
