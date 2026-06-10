<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-003: Política única de arredondamento monetário

- **Status:** Accepted (com premissa explícita — ver §3 e §6)
- **Data:** 2026-06-10
- **Aprovadores:** Software Architect, Technical Lead, Product Owner; **validação pendente:** área financeira / SENARC (não bloqueia a decisão)
- **Resolve:** [OQ-002 / MYS-002](../SPECIFICATION.md#7-open-questions-ainda-não-são-requisitos)
- **REQs vinculados:** REQ-010, REQ-016 (e todo cálculo de valores monetários: REQ-007, REQ-008, REQ-011–015)
- **ADRs vinculados:** ADR-002 (a rotina canônica aplica esta política)
- **Substitui:** —

---

## 1. Contexto

MYS-002 revelou **duas políticas de arredondamento em produção**:

- `CALCBENF.NSN#L229` / `BATCHPGT`: **truncam** para 2 casas.
- `BATCHREL.NSN#L137`: soma `+0.005` antes de truncar (equivalente a arredondar half-up).

Como o relatório totalizador (REQ-016) e o cálculo (REQ-010) usam políticas diferentes, **os totais divergem** do somatório dos pagamentos individuais. Num sistema com ~3,8M pagamentos/mês, a diferença de centavos acumula e quebra a conciliação. O EARS precisa de **uma** política explícita.

Restrições: Java 21 (`java.math.BigDecimal` + `RoundingMode`), PostgreSQL 16 (`NUMERIC(n,2)`), valores em Reais com 2 casas decimais.

## 2. Opções Consideradas

### Opção A — HALF_UP a 2 casas, aplicado uma vez por linha de pagamento; totais somam valores já arredondados (escolhida)

- **Descrição:** Todo valor monetário é arredondado com `RoundingMode.HALF_UP` para 2 casas **no momento de gravar a linha de pagamento**. Totalizadores **somam linhas já arredondadas**, sem re-arredondar. Equivale ao comportamento `+0.005` de `BATCHREL`.
- **Prós:**
  - Total do relatório passa a bater exatamente com a soma das linhas (conciliação fecha).
  - HALF_UP não enviesa sistematicamente o beneficiário para baixo, como o truncamento.
  - `BigDecimal` + `HALF_UP` é idiomático em Java 21 e fácil de testar.
- **Contras:**
  - Diverge do truncamento usado hoje no cálculo — alguns valores sobem 1 centavo vs. o legado atual.
- **Risco:** Mudança de centavos em massa pode exigir aval financeiro/jurídico antes do go-live.
- **Esforço:** Same.

### Opção B — Truncar (DOWN) a 2 casas em todo o sistema

- **Descrição:** Padroniza no truncamento de `CALCBENF`/`BATCHPGT`; o relatório passa a truncar também.
- **Prós:**
  - Mantém o valor pago idêntico ao cálculo legado atual (zero diferença no pagamento).
  - Conciliação também fecha (uma só política).
- **Contras:**
  - Enviesa consistentemente o valor para baixo — beneficiário recebe centavos a menos.
  - Politicamente sensível em benefício social.
- **Risco:** Questionamento de auditoria sobre subpagamento sistemático.
- **Esforço:** Same.

### Opção C — Manter as duas políticas (status quo)

- **Descrição:** Não unificar; documentar a diferença.
- **Prós:** Nenhum esforço.
- **Contras:** A conciliação continua quebrada; viola o portão financeiro do Estágio 2.
- **Risco:** Divergência permanente entre pagamento e relatório.
- **Esforço:** Lower agora, Higher para sempre.

## 3. Decisão

Adotamos a **Opção A**: **`HALF_UP` a 2 casas decimais**, aplicado **uma única vez por linha de pagamento**; totalizadores somam valores já arredondados e **não** re-arredondam. A política é implementada na rotina canônica do ADR-002, valendo igualmente para online, batch e relatórios.

A decisão é **aceita** para destravar o design financeiro. A validação contra amostra de produção e o referendo da área financeira/SENARC permanecem como **passo de validação** (§6), não como bloqueio: se a amostra mostrar que o truncamento é legalmente obrigatório, este ADR é substituído por um novo adotando a Opção B.

## 4. Justificativa

HALF_UP elimina a divergência cálculo×relatório (causa raiz de MYS-002) e evita o viés de subpagamento do truncamento — preferível num programa de benefício social sob fiscalização. Concentrar o arredondamento num único ponto (ADR-002) garante consistência entre todos os fluxos.

## 5. Consequências

### Positivas

- Conciliação fecha: total do relatório = soma das linhas (destrava REQ-016).
- Política única e testável para todos os REQs monetários.
- Sem viés sistemático contra o beneficiário.

### Negativas

- Alguns valores divergem em 1 centavo do truncamento legado atual.
- Pode exigir aval financeiro/jurídico e comunicação de mudança.

### Riscos

- Se a validação de produção mostrar que o truncamento é legalmente obrigatório, troca-se para a Opção B via novo ADR que substitui este.

## 6. Validação

- **Teste de conciliação:** soma de N linhas arredondadas = total do relatório, diferença R$0,00 (substitui a divergência atual).
- **Amostra de produção:** comparar HALF_UP vs. truncamento numa amostra real e quantificar o impacto agregado (R$/mês) para subsidiar o aval financeiro.
- **Teste unitário de fronteira:** valores terminando em `...x5` na 3ª casa arredondam para cima (ex.: `10.125 → 10.13`).

---

<sub>↑ <a href="../bounded-contexts.md">bounded-contexts</a> · <a href="../SPECIFICATION.md">SPECIFICATION</a></sub>
