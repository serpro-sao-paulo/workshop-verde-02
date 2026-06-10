<!-- markdownlint-disable MD013 MD025 MD026 MD028 MD029 MD034 MD040 MD051 MD060 -->

# ADR-004: Mapeamento do Grupo PE de Dependentes do DDM BENEFICIARIO

**Data**: 2026-06-10
**Status**: Aceita
**Decisores**: Software Architect, DBA

## Contexto

O DDM `BENEFICIARIO.ddm` (FNR 150) contém um grupo do tipo PE (Periodic Group)
para dependentes, com até 10 ocorrências por beneficiário:

```
GRP-DEPENDENTE  PE  max 10 ocorrências
  CPF-DEPENDENTE     A 11
  NOME-DEPENDENTE    A 60
  DT-NASC-DEPEND     N  8
  PARENTESCO         A  2   (FI=Filho CJ=Cônjuge NT=Neto TU=Tutelado)
  SIT-DEPENDENTE     A  1   (A=Ativo I=Inativo D=Desligado)
  IND-DEFICIENCIA    A  1   (S/N)
```

Regras de negócio extraídas do catálogo que incidem diretamente sobre este grupo:

- **BR-004**: Beneficiário com status C ou D não pode receber novos dependentes.
- **BR-005**: CPF de dependente deve ser único dentro do mesmo titular.
- **BR-006**: Limite máximo de 5 dependentes por beneficiário titular.
- **BR-013**: Fator familiar progressivo calculado a partir de `NUM-DEPENDENTES`.

A decisão é necessária agora porque:

1. REQ-002, REQ-003 e REQ-004 dependem de queries que verificam contagem e
   unicidade de CPF de dependente; o modelo de persistência determina como
   implementar essas validações no JPA.
2. REQ-014 (fator familiar) precisa contar dependentes ativos de forma eficiente
   durante o ciclo batch de 3.8M pagamentos.
3. Com 4.2M beneficiários e média de ~2 dependentes cada, o volume estimado de
   linhas filho é ~8.4M — significativo e diferente do caso PROGRAMA-SOCIAL.
4. O campo `HASH-DIGITAL` (biometria SHA-256) consta como "NAO IMPL" no DDM —
   deve ser preservado mas não processado.

## Opções Consideradas

### Opção 1: Tabela filha `beneficiary_dependent` com FK + unique constraint

- **Descrição**: Cada ocorrência do grupo PE vira uma linha na tabela
  `beneficiary_dependent(id, beneficiary_id FK, cpf, nome, dt_nascimento,
  parentesco, situacao, ind_deficiencia)`. Constraint `UNIQUE(beneficiary_id, cpf)`
  garante BR-005. `CHECK COUNT ≤ 5` via trigger ou validação na camada de service
  garante BR-006.
- **Prós**:
  - Integridade referencial garantida por FK e unique constraint no banco.
  - BR-005 (CPF único por titular) enforçado diretamente pelo banco sem lógica extra.
  - Contagem de dependentes ativos para REQ-014 via `COUNT(*) WHERE situacao='A'`
    com índice; performático para o batch.
  - Consultas por CPF de dependente em toda a base (auditoria cross-beneficiário)
    possíveis com índice em `cpf`.
  - Compatível direto com `@OneToMany(cascade = ALL)` JPA + `orphanRemoval = true`.
- **Contras**:
  - 8.4M linhas filho; migrations de carga histórica mais lentas que JSONB.
  - JOIN necessário para carregar beneficiário com seus dependentes.
- **Risco**: Baixo. Volume e estrutura são padrão para `@OneToMany` JPA.
- **Esforço relativo**: Médio.

### Opção 2: JSONB — dependentes como array JSON em `beneficiario`

- **Descrição**: O grupo PE serializado como coluna `dependentes JSONB` na tabela
  `beneficiario`. Cada item: `{"cpf":"...", "nome":"...", "parentesco":"...", ...}`.
- **Prós**:
  - Leitura de beneficiário com dependentes sem JOIN.
  - Migração de carga histórica mais simples (um UPDATE por registro).
- **Contras**:
  - BR-005 (unicidade de CPF) não pode ser enforçado pelo banco; exige verificação
    aplicativa em toda inclusão — risco de inconsistência em operações concorrentes.
  - BR-006 (limite de 5) fica inteiramente na aplicação; sem `CHECK` no banco.
  - Consulta de dependentes para fator familiar (REQ-014) exige `jsonb_array_elements`
    em 4.2M registros durante o batch — gargalo de performance.
  - Busca cross-beneficiário por CPF de dependente (caso de auditoria) impraticável
    sem varredura completa do JSONB.
- **Risco**: Concorrência em inserção de dependentes pode violar BR-005 sem lock
  explícito na aplicação.
- **Esforço relativo**: Menor na modelagem; maior em custo de consulta e risco.

### Opção 3: `@ElementCollection` JPA mapeando para tabela embeddable

- **Descrição**: Idêntico à Opção 1 em estrutura de banco, mas usando
  `@ElementCollection` com `@Embeddable DependenteVO` em vez de entidade
  `@OneToMany` com identidade própria.
- **Prós**:
  - Menor overhead de mapeamento JPA para coleções sem identidade independente.
  - Ciclo de vida totalmente gerenciado pelo pai (`Beneficiario`).
- **Contras**:
  - Sem `id` próprio por dependente, auditoria de alterações em dependente
    específico exige recarregar toda a coleção.
  - Unique constraint em `(beneficiary_id, cpf)` ainda precisa ser definida
    manualmente na migration — igual à Opção 1.
  - Futuras queries de dependente isolado (ex.: "todos os dependentes com
    `ind_deficiencia = 'S'`") exigem `JOIN` sem alias de entidade.
- **Risco**: Baixo, mas limitações de query podem forçar refatoração para
  `@OneToMany` mais tarde.
- **Esforço relativo**: Médio-baixo (similar à Opção 1).

## Decisão

**Decidimos usar tabela filha normalizada `beneficiary_dependent` com FK e
unique constraint (Opção 1), mapeada como entidade `@OneToMany` com identidade
própria (`id UUID`).**

## Justificativa

A Opção 2 (JSONB) é rejeitada porque BR-005 (unicidade de CPF por titular) e
REQ-014 (contagem de dependentes ativos no batch) não podem ser satisfeitos de
forma segura e eficiente sem integridade relacional. O volume de 8.4M linhas é
gerenciável com `@OneToMany` e índice em `cpf`. A Opção 3 (`@ElementCollection`)
foi considerada, mas a ausência de identidade própria dificulta rastreabilidade
de auditoria por dependente — o DDM de auditoria registra `ID-ENTIDADE` por
operação, exigindo chave identificável no dependente.

## Consequências

### Positivas

- BR-005 enforçado por `UNIQUE(beneficiary_id, cpf)` no banco — zero risco de CPF
  duplicado mesmo sob concorrência.
- REQ-014 (fator familiar) implementado com `COUNT(*) WHERE situacao='A'` com
  índice; sem `jsonb_array_elements` no caminho crítico do batch.
- Auditoria de operação sobre dependente específico rastreável via `id UUID`.
- `@OneToMany(fetch = LAZY)` evita carregar dependentes em queries que não precisam.

### Negativas

- BR-006 (limite de 5) deve ser verificado na camada de service antes do INSERT,
  pois PostgreSQL não tem `CHECK COUNT` nativo — mitigação: validação em
  `BeneficiaryService.addDependent()` com lock pessimista
  (`SELECT FOR UPDATE` no beneficiário pai).
- `HASH-DIGITAL` presente no DDM como não implementado; coluna persiste como
  `VARCHAR(64) NULLABLE` sem processamento — mitigação: coluna mapeada mas ignorada
  pelo service; marcada com comment `/* legacy: HASH-DIGITAL - not implemented */`.

### Riscos

- Carga histórica de 8.4M linhas filho pode demorar mais que 10 minutos no
  PostgreSQL local do workshop. **Plano de contingência**: migration de carga em
  lotes de 100k linhas com `COPY FROM` em vez de `INSERT`.

## Referências

- source_legacy: `01-arqueologia/legado-sifap/adabas-ddms/BENEFICIARIO.ddm`
- Requisitos EARS relacionados: REQ-002, REQ-003, REQ-004, REQ-005, REQ-014
- Regras de negócio relacionadas: BR-004, BR-005, BR-006, BR-013
