<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-004: Adotar Modular Monolith em vez de Microservices

- **Status:** Accepted
- **Data:** 2026-06-10
- **Aprovadores:** Software Architect, Enterprise Architect, Technical Lead, Product Owner
- **Resolve:** Estilo arquitetural-base do SIFAP 2.0 (premissa de todo o Estágio 2)
- **REQs vinculados:** todos (REQ-001–016) — define como os bounded contexts são empacotados e implantados
- **ADRs vinculados:** ADR-002 (rotina canônica in-process depende deste estilo)
- **Substitui:** —

---

## 1. Contexto

O SIFAP é um sistema Natural/Adabas de 29 anos com 14 programas e **0 chamadas CALLNAT** entre eles — o acoplamento real é só via dados compartilhados (DDMs). O Estágio 2 recortou 5 bounded contexts (ver [bounded-contexts.md](../bounded-contexts.md)). É preciso decidir **como** esses contextos são empacotados e implantados.

Restrições: time pequeno de workshop com janela de implementação curta (2h no Estágio 3); stack Java 21 + Spring Boot 3.3 + PostgreSQL 16; ~3,8M pagamentos/mês; necessidade de coexistência com o legado (Strangler Fig); rastreabilidade e transações fortes no núcleo financeiro.

## 2. Opções Consideradas

### Opção A — Modular Monolith (um deploy, módulos in-process) (escolhida)

- **Descrição:** Um único artefato implantável; cada bounded context é um package com fronteira interna clara; comunicação via interface (`spi/`) + domain events in-process.
- **Prós:**
  - Transações ACID atravessam o cálculo financeiro sem saga distribuída.
  - Fronteiras de módulo preservadas sem custo operacional de N serviços.
  - Compatível com a janela curta de implementação e com a rotina canônica do ADR-002.
- **Contras:**
  - Disciplina de fronteira é por convenção/revisão, não por rede.
  - Escala como unidade única (mitigável por réplicas + worker batch separado).
- **Risco:** Erosão de fronteira ao longo do tempo; mitigado por ArchUnit/revisão de PR.
- **Esforço:** Lower.

### Opção B — Microservices (um serviço por bounded context)

- **Descrição:** 5 serviços implantáveis separados, comunicando via HTTP/mensageria.
- **Prós:**
  - Escala e deploy independentes por contexto.
  - Fronteira fisicamente imposta.
- **Contras:**
  - Cálculo financeiro vira transação distribuída (saga/2PC) — complexidade alta para consistência de pagamento.
  - Sobrecarga operacional (5 pipelines, observabilidade, rede) inviável na janela do workshop.
- **Risco:** Consistência eventual num domínio que exige exatidão monetária.
- **Esforço:** Higher.

### Opção C — Big-ball-of-mud (monolito sem fronteiras de módulo)

- **Descrição:** Manter um monolito em camadas técnicas, sem packages por contexto.
- **Prós:** Menor esforço inicial de organização.
- **Contras:** Recria o acoplamento que a modernização quer eliminar; perde a rastreabilidade contexto→código.
- **Risco:** Reproduz a dívida de 29 anos no código novo.
- **Esforço:** Lower agora, Higher depois.

## 3. Decisão

Adotamos a **Opção A — Modular Monolith**: um único deploy com 5 módulos (`beneficiary`, `program`, `payment`, `reconciliation`, `audit`) + `shared`, comunicação in-process via `spi/` e domain events. As fronteiras são validadas por testes de arquitetura (ArchUnit) e revisão de PR.

## 4. Justificativa

É a única opção que preserva transações fortes no núcleo financeiro **e** cabe na janela de implementação, mantendo fronteiras limpas para uma futura extração de serviços se a escala exigir. Alinha-se ao acoplamento real do legado (só via dados) e à rotina canônica do ADR-002.

## 5. Consequências

### Positivas

- Consistência transacional no cálculo e gravação de pagamento.
- Caminho de evolução para microservices preservado (fronteiras já desenhadas).
- Operacional simples: um pipeline, um deploy.

### Negativas

- Fronteira depende de disciplina — exige tooling de verificação.
- Escala vertical/horizontal como unidade única.

### Riscos

- Sem verificação automatizada, módulos podem vazar dependências — ver Validação.

## 6. Validação

- **ArchUnit:** nenhum package de contexto importa `domain/` ou `repository/` de outro contexto (só `spi/`).
- **Revisão de PR:** mudanças que cruzam fronteira de contexto exigem revisão do architect.
- **Build único:** o monolito constrói e sobe como um único artefato.

---

<sub>↑ <a href="../bounded-contexts.md">bounded-contexts</a> · <a href="../modular-monolith-design.md">modular-monolith-design</a></sub>
