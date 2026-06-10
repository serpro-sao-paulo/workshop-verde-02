<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-002: Fórmula canônica única de cálculo de benefício (online e batch)

- **Status:** Accepted
- **Data:** 2026-06-10
- **Aprovadores:** Software Architect, Technical Lead, Enterprise Architect
- **Resolve:** [OQ-010 / MYS-010](../SPECIFICATION.md#7-open-questions-ainda-não-são-requisitos)
- **REQs vinculados:** REQ-010, REQ-011, REQ-012, REQ-013, REQ-014, REQ-015
- **ADRs vinculados:** ADR-001 (valor base/FATOR-K, consumido aqui), ADR-003 (arredondamento, aplicado aqui)
- **Substitui:** —

---

## 1. Contexto

MYS-010 confirmou que a fórmula de cálculo de benefício está **duplicada verbatim** entre o fluxo online (`CALCBENF.NSN#L226`) e o fluxo batch (`BATCHPGT.NSN#L159+`), incluindo a tabela regional (27 valores) e a tabela de renda (5 valores) copiadas idênticas. O risco é divergência silenciosa: se uma cópia for atualizada e a outra não, online e batch passam a pagar valores diferentes para o mesmo beneficiário.

No recorte do Estágio 2, o contexto *Benefit & Payment Calculation* é o dono exclusivo de `PAGAMENTO` e de toda a lógica financeira (REQ-010–015). A decisão é **como** garantir que online e batch usem exatamente a mesma regra.

Nota de dependência: MYS-011 (52+ trechos "Lines Omitted") impede provar hoje que as duas cópias são byte-a-byte idênticas — ver §6.

Restrições: Java 21, Spring Boot 3.3, Modular Monolith (comunicação in-process), `BigDecimal` para dinheiro.

## 2. Opções Consideradas

### Opção A — Um único serviço de domínio chamado por online e batch (escolhida)

- **Descrição:** Uma única classe de domínio (`BenefitCalculationService.calculate(...)`) implementa a fórmula. O caminho online (controller/REST) e o job batch (ciclo mensal) **invocam o mesmo método** — nenhuma cópia da lógica. As tabelas regional/renda viram dados parametrizados (alinha OQ-022/ADR-001).
- **Prós:**
  - Divergência online×batch torna-se **impossível** — há uma só implementação.
  - Um único conjunto de testes cobre os dois fluxos.
  - Coerente com a fronteira do contexto (a regra mora onde está `PAGAMENTO`).
- **Contras:**
  - Exige cuidado para a fórmula não ter dependências específicas de transporte (sem `HttpServletRequest` no domínio).
- **Risco:** Acoplar acidentalmente o domínio ao framework; mitigado mantendo o serviço como POJO de domínio puro.
- **Esforço:** Same/Higher na montagem inicial, muito menor na manutenção.

### Opção B — Duas implementações com suíte de testes de equivalência (golden master)

- **Descrição:** Mantém código separado para online e batch, mas adiciona testes que comparam as saídas das duas para os mesmos insumos.
- **Prós:**
  - Menos refatoração imediata do batch legado.
- **Contras:**
  - A duplicação permanece — o defeito estrutural de MYS-010 continua existindo.
  - Testes de equivalência detectam a divergência depois que ela já foi escrita, não previnem.
- **Risco:** Alguém altera um lado e o teste de equivalência é esquecido/silenciado.
- **Esforço:** Lower agora, Higher no acumulado.

### Opção C — Batch chama o serviço online via API interna

- **Descrição:** O batch consome o cálculo através de uma chamada HTTP/REST ao módulo online.
- **Prós:**
  - Reúso da lógica sem duplicar.
- **Contras:**
  - **Viola o estilo Modular Monolith** (comunicação in-process, não HTTP entre módulos).
  - Acopla o throughput do batch (milhões de registros) à latência/SLO da camada web.
- **Risco:** Gargalo e falhas de rede num job que processa ~3,8M pagamentos.
- **Esforço:** Higher.

## 3. Decisão

Adotamos a **Opção A**: uma **única rotina canônica de domínio** (`BenefitCalculationService`) implementa a fórmula de cálculo de benefício, e tanto o fluxo online quanto o job batch a invocam **in-process**. A duplicação verbatim do legado é eliminada; as tabelas regional/renda passam a ser dados parametrizados consumidos por essa rotina.

## 4. Justificativa

É a única opção que **previne** a divergência em vez de apenas **detectá-la**, e respeita a fronteira do bounded context e o estilo Modular Monolith. Concentrar a fórmula num ponto único é pré-requisito para aplicar de forma consistente o valor base do ADR-001 e a política de arredondamento do ADR-003.

## 5. Consequências

### Positivas

- Online e batch não podem mais divergir — destrava REQ-010 e REQ-015.
- Um só lugar para testar fatores regional/idade/familiar (REQ-012–014) e 13º/abono (REQ-010/011).
- Caminho limpo para parametrizar tabelas (OQ-022).

### Negativas

- Refatoração inicial para extrair a fórmula do batch legado.
- O serviço de domínio precisa ser mantido livre de dependências de transporte/persistência.

### Riscos

- Sem o código completo (MYS-011), há risco de a rotina canônica omitir um ramo presente só numa das cópias — ver Validação.

## 6. Validação

- **Pré-condição:** recuperar o código-fonte completo (OQ-011) para garantir que a rotina canônica cobre todos os ramos de `CALCBENF` e `BATCHPGT`.
- **Teste de paridade online/batch:** para o mesmo conjunto de insumos, `calculate()` produz resultado idêntico independentemente do fluxo chamador.
- **Golden master legado:** uma amostra de pagamentos históricos é reproduzida pela rotina canônica dentro da tolerância definida no ADR-003.

---

<sub>↑ <a href="../bounded-contexts.md">bounded-contexts</a> · <a href="../SPECIFICATION.md">SPECIFICATION</a></sub>
