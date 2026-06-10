# Feature Specification: Trilha de Auditoria Imutavel

**Feature Branch**: `004-setup-feature-branch`

**Created**: 2026-06-10

**Status**: Draft

**Input**: User description: "@file:AUDITORIA.ddm"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Registrar evento auditavel (Priority: P1)

Como sistema de pagamentos, quero registrar cada evento relevante com identificacao de acao, entidade, usuario e timestamp para manter trilha auditavel e juridicamente defensavel.

**Why this priority**: Sem registro confiavel de eventos, o sistema fica em nao conformidade legal e perde capacidade de auditoria historica.

**Independent Test**: Pode ser testado gerando um evento de alteracao de entidade e verificando que um novo registro imutavel foi armazenado com todos os campos obrigatorios.

**Acceptance Scenarios**:

1. **Given** uma operacao de inclusao, alteracao, exclusao, erro, autorizacao ou processamento batch, **When** a operacao for concluida, **Then** o sistema registra exatamente um evento de auditoria com codigo de acao, modulo, entidade, usuario, sessao e timestamp.
2. **Given** um evento de auditoria ja persistido, **When** qualquer ator tentar alterar ou remover esse evento, **Then** o sistema impede a operacao e preserva o registro original.

---

### User Story 2 - Consultar trilha por entidade e periodo (Priority: P2)

Como auditor interno, quero consultar rapidamente a trilha de alteracoes de uma entidade em um periodo para investigar historico, rastrear responsabilidade e verificar conformidade.

**Why this priority**: A consulta auditavel e essencial para fiscalizacao e resposta a questionamentos de controle interno e externo.

**Independent Test**: Pode ser testado cadastrando eventos de uma entidade em datas diferentes e validando que a consulta por entidade e data retorna apenas os eventos esperados em ordem cronologica.

**Acceptance Scenarios**:

1. **Given** eventos de auditoria para multiplas entidades, **When** o auditor filtrar por tipo de entidade, id da entidade e intervalo de datas, **Then** o sistema retorna somente os eventos correspondentes ao filtro.
2. **Given** um evento do tipo exclusao, **When** o auditor consultar o historico da entidade, **Then** o evento de exclusao aparece explicitamente na resposta sem mascaramento de tipo de acao.

---

### User Story 3 - Evidenciar contexto de processamento (Priority: P3)

Como equipe de operacao, quero registrar contexto adicional de lote e correlacao de operacoes compostas para facilitar analise de incidentes e reconstrucao de fluxos.

**Why this priority**: O valor e alto para diagnostico, mas depende da trilha basica ja estar implementada.

**Independent Test**: Pode ser testado processando uma operacao batch com id de correlacao e confirmando que os metadados de ciclo, sequencia, job e status foram gravados e recuperados.

**Acceptance Scenarios**:

1. **Given** uma execucao batch, **When** um evento for registrado com acao de lote, **Then** o evento inclui ciclo, sequencia interna, nome do job e status de processamento.
2. **Given** uma operacao composta com multiplos passos, **When** os eventos forem consultados por id de correlacao, **Then** os passos sao retornados com sequencia ordenada dentro da correlacao.

### Edge Cases

- Quando uma tentativa de registro nao informa identificador de entidade aplicavel, o sistema deve registrar evento apenas com os campos obrigatorios de contexto e marcar ausencia de identificador de forma consistente.
- Quando o evento conter listas de campos antes/depois maiores que o limite suportado, o sistema deve rejeitar o excesso e registrar falha de validacao sem corromper a trilha.
- Quando um evento tiver tipo de consulta desabilitado por politica de volume, o sistema nao deve gerar registro desse tipo.
- Quando houver alta volumetria historica, a consulta deve continuar funcional por filtros compostos de entidade e periodo.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: When qualquer acao auditavel ocorrer no sistema, the system SHALL criar um registro de auditoria com identificador unico sequencial.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-002**: When um registro de auditoria for criado, the system SHALL armazenar data, hora e timestamp completo do evento.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-003**: The system SHALL suportar os codigos de acao de auditoria IN, AL, EX, LG, LO, BT, ER, AU e RE para classificacao dos eventos.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-004**: When a politica de volume bloquear registros de consulta, the system SHALL nao persistir eventos do tipo CO.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-005**: The system SHALL registrar tipo de entidade, identificador da entidade e CPF afetado quando aplicavel.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-006**: When um evento de alteracao incluir estado anterior e posterior, the system SHALL armazenar ate 20 pares campo/valor para antes e para depois.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-007**: The system SHALL registrar usuario, perfil, lotacao, ip de origem e identificador de sessao do evento.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-008**: When a acao for batch, the system SHALL registrar ciclo, sequencia no ciclo, nome do job, status e mensagem de erro quando existir.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-009**: When eventos fizerem parte de operacao composta, the system SHALL registrar id de correlacao e numero sequencial dentro da correlacao.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-010**: The system SHALL impedir atualizacao ou exclusao de registros de auditoria apos persistencia.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-011**: The system SHALL manter retencao minima de 10 anos para registros de auditoria.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`
- **FR-012**: When um auditor consultar historico por entidade e periodo, the system SHALL retornar eventos correspondentes sem omitir eventos de exclusao.
  - source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/AUDITORIA.ddm`

### Key Entities *(include if feature involves data)*

- **EventoAuditoria**: Representa um evento imutavel de trilha, contendo identificacao, acao, entidade afetada, contexto de usuario e marcacao temporal.
- **DetalhamentoAlteracao**: Representa os pares de campo/valor de estado anterior e posterior associados a eventos de alteracao.
- **ContextoBatch**: Representa metadados de processamento em lote (ciclo, sequencia, job, status e erro).
- **CorrelacaoOperacao**: Representa o agrupamento de eventos de uma operacao composta por id de correlacao e ordem interna.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% das operacoes auditaveis concluidas geram exatamente um registro de trilha com os campos obrigatorios preenchidos.
- **SC-002**: 100% dos registros de auditoria permanecem imutaveis durante todo o ciclo de vida de retenção.
- **SC-003**: Consultas por entidade e periodo retornam resultados corretos com taxa de acerto de 100% em cenarios de validacao funcional.
- **SC-004**: 100% dos eventos batch e correlacionados incluem seus metadados especificos quando aplicaveis.
- **SC-005**: A trilha atende integralmente ao requisito legal de retenção minima de 10 anos em validacao de conformidade.

## Assumptions

- O escopo cobre trilha de auditoria de alteracoes de dados e eventos operacionais do SIFAP, sem redefinir politicas de autorizacao de acesso.
- A acao de consulta (CO) permanece fora da trilha por decisao de volume vigente.
- A rastreabilidade legal e funcional usa o artefato legado AUDITORIA.ddm como fonte principal desta feature.
- O processo de consulta para auditoria usara filtros por entidade, usuario e periodo para lidar com grande volumetria historica.
