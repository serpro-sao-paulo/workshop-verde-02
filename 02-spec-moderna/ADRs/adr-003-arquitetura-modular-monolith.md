<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-003: Arquitetura do Sistema Moderno — Monolito Modular vs Microsserviços

**Data**: 2026-06-10
**Status**: Aceita
**Decisores**: Enterprise Architect, Software Architect, Technical Lead

## Contexto

O SIFAP legado é um sistema Natural/Adabas em mainframe com 15 programas altamente
acoplados compartilhando 4 DDMs. A modernização precisa escolher entre três
topologias de implantação para a versão Java 21 + Spring Boot 3.3.

A decisão é necessária agora porque:

1. A escolha de topologia determina o layout de pacotes, os contratos de API
   entre módulos e a estratégia de migração Flyway.
2. O workshop tem prazo fixo (Estágio 3 começa imediatamente após o Estágio 2);
   qualquer topologia que exija infraestrutura distribuída não pode ser validada
   no ambiente local do workshop.
3. Bounded contexts identificados na SPECIFICATION.md (Beneficiary, Payment
   Calculation, Payment Cycle, Program Catalog, Reporting and Audit) precisam de
   fronteiras bem definidas independentemente da topologia escolhida.

Restrições fixas:
- Stack aprovada: Java 21 + Spring Boot 3.3 + PostgreSQL 16 + Next.js 15.
- Deploy local: Docker Compose com um único banco de dados PostgreSQL.
- Prazo: o protótipo deve ser demonstrável no mesmo dia.
- Regra de governança: `copilot-instructions.md` proíbe microsserviços sem ADR justificando a necessidade.

## Opções Consideradas

### Opção 1: Monolito Modular (package-by-feature com bounded contexts)

- **Descrição**: Um único artefato JAR com módulos internos organizados por
  bounded context (`beneficiary`, `payment`, `cycle`, `catalog`, `audit`). Cada
  módulo expõe API interna via interface Java; comunicação cross-module é síncrona
  via injeção de dependência. Um único schema PostgreSQL com prefixo de tabela por
  módulo.
- **Prós**:
  - Deployável com um único `docker-compose up` sem orquestração distribuída.
  - Fronteiras de módulo enforçadas por convenção de pacotes e code review, não
    por rede — sem latência de rede entre chamadas de módulo durante o batch de
    3.8M pagamentos.
  - Transações ACID nativas entre módulos (ex.: salvar pagamento + evento de
    auditoria em uma única `@Transactional`).
  - Strangler Fig aplicável no futuro: extrair `audit` para serviço separado sem
    alterar os contratos internos já definidos.
  - Compatível com o workshop: Copilot Agent consegue gerar e validar código de
    múltiplos módulos na mesma session sem context-switching entre repositórios.
- **Contras**:
  - Disciplina de fronteiras depende de convenção de pacotes, não de isolamento
    físico; risco de acoplamento acidental em PRs futuros.
  - Escala vertical apenas; se `audit` crescer para 100M+ registros, escalar
    horizontalmente implica escalar o monolito inteiro.
- **Risco**: Acoplamento acidental entre módulos. **Mitigação**: ArchUnit test
  automatizando verificação de dependências proibidas entre pacotes.
- **Esforço relativo**: Menor.

### Opção 2: Microsserviços desde o início

- **Descrição**: Cada bounded context é um serviço Spring Boot independente com
  seu próprio banco PostgreSQL. Comunicação via REST/HTTP ou mensageria (Kafka/RabbitMQ).
  Kubernetes ou Docker Compose multi-service para orquestração.
- **Prós**:
  - Escala e deploy independentes por serviço.
  - Isolamento físico de falhas entre contextos.
  - Evolução tecnológica independente por serviço no futuro.
- **Contras**:
  - Transações distribuídas necessárias para operações cross-service
    (ex.: salvar pagamento + auditoria) — exige Saga ou 2PC, incompatível com
    o prazo do workshop.
  - Infraestrutura local requer service mesh ou API gateway não presentes no
    Docker Compose do workshop.
  - Latência de rede no batch de 3.8M pagamentos pode comprometer SLA.
  - Copilot Agent perde rastreabilidade cross-service sem configuração adicional.
- **Risco**: Inviável de demonstrar no prazo; exige infraestrutura fora do escopo aprovado.
- **Esforço relativo**: Muito maior.

### Opção 3: Monolito não modular (sem fronteiras de bounded context)

- **Descrição**: Um único artefato JAR sem divisão explícita por módulo.
  Organização por camadas técnicas (`controller`, `service`, `repository`).
- **Prós**:
  - Scaffolding imediato; sem overhead de definir contratos de módulo.
- **Contras**:
  - Reintroduz o acoplamento total do legado Natural/Adabas que a modernização
    deve corrigir.
  - Impede Strangler Fig incremental para extração futura de serviços.
  - Viola Princípio V da constituição (stack discipline) e a diretriz de
    package-by-feature do `modular-monolith.instructions.md`.
- **Risco**: Alta dívida técnica estrutural desde o primeiro commit.
- **Esforço relativo**: Menor imediatamente, muito maior a médio prazo.

## Decisão

**Decidimos adotar Monolito Modular (Opção 1) como arquitetura do SIFAP 2.0,
organizado por bounded contexts com fronteiras enforçadas por convenção de
pacotes e validadas por ArchUnit.**

## Justificativa

A Opção 2 é inviável dentro das restrições de prazo e infraestrutura do workshop.
A Opção 3 reproduz o acoplamento legado que a modernização visa eliminar. A
Opção 1 entrega os benefícios de fronteiras de módulo com overhead mínimo, permite
demonstração local e deixa o caminho aberto para extração futura de serviços via
Strangler Fig — padrão já referenciado no `refactor-safely` skill do repositório.

## Consequências

### Positivas

- Layout de pacotes: `com.sifap.<modulo>.{domain,application,infrastructure}`.
- Transações ACID entre módulos via `@Transactional` no service layer.
- Demonstrável com `docker-compose up` em qualquer máquina do workshop.
- Fronteiras de módulo preparadas para extração futura sem refatoração de contratos.

### Negativas

- Disciplina de pacotes deve ser verificada em todo PR — mitigação: ArchUnit
  test em `ArchitectureTest.java` verificando que `payment.*` não importa
  `beneficiary.infrastructure.*` diretamente.
- Escalabilidade vertical apenas no curto prazo — mitigação: documentar no
  backlog a extração do módulo `audit` como próximo candidato a serviço.

### Riscos

- Time pode tendenciosamente organizar por camada técnica em vez de por módulo.
  **Plano de contingência**: template de pacote gerado pelo Copilot Agent no
  início do Estágio 3 enforça a estrutura correta desde o primeiro arquivo.

## Referências

- source_legacy: `01-arqueologia/legado-sifap/README.md` (arquitetura legada)
- Requisitos EARS relacionados: todos os REQ-001 a REQ-022 (todos os bounded contexts)
- Constituição do projeto: `.specify/memory/constitution.md` Princípio V
- Instrução relacionada: `.github/instructions/modular-monolith.instructions.md`
