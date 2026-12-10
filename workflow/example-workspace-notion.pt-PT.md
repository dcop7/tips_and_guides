# Example Workspace — o sistema inteiro, preenchido com dados fictícios

Complemento de `personal-productivity-system-notion.pt-PT.md`. Lê-se como uma pasta de capturas de ecrã: cada ecrã do sistema, preenchido, para uma empresa fictícia (**Acme**, três equipas de plataforma, cerca de vinte engenheiros). Nada aqui é real. Nomes, números e datas são inventados.

Texto em pt-PT; nomes de databases, propriedades, views e tags em inglês, como nas outras edições. Os exemplos de linhas capturadas, títulos de tarefas e queries do Todoist ficam em inglês, tal como os escreverias no dia a dia.

**"Hoje" é segunda-feira, 26 de outubro de 2026.** As notas cobrem 12 a 23 de outubro; o Todoist mostra o estado de segunda de manhã; a última secção percorre a semana completa.

**O que é essencial e o que é só amostra**

| | Databases | Neste ficheiro |
|---|---|---|
| **Core: sempre** | Notes · Projects · Teams · Persons · 1:1 Meetings · Meetings | Secções 3–6 |
| **Opcionais: só quando necessário** | Service Catalog · Roadmap · Decisions · Risks and Debt · Technology Radar | As secções 7–9 são amostras das estruturas da Parte 9 do documento completo. Salta-as até surgir uma necessidade real |
| **Páginas, não databases** | Metrics I watch · runbooks · regras da casa | Secção 10 |

## Contents

1. [Elenco e vocabulário](#1-elenco-e-vocabulário)
2. [A sidebar](#2-a-sidebar)
3. [A database Notes](#3-a-database-notes)
4. [Triage de sexta, passo a passo](#4-triage-de-sexta-passo-a-passo)
5. [Teams, Persons, Meetings](#5-teams-persons-meetings)
6. [Projects e páginas de projeto](#6-projects-e-páginas-de-projeto)
7. [Service Catalog (opcional)](#7-service-catalog-opcional)
8. [Roadmap (opcional)](#8-roadmap-opcional)
9. [Databases opcionais: Decisions, Risks and Debt, Technology Radar](#9-databases-opcionais-decisions-risks-and-debt-technology-radar)
10. [Resources: páginas, não databases](#10-resources-páginas-não-databases)
11. [Todoist](#11-todoist)
12. [Caderno](#12-caderno)
13. [Uma semana completa, dia a dia](#13-uma-semana-completa-dia-a-dia)
14. [Onde vive cada facto](#14-onde-vive-cada-facto)
15. [Montar o essencial em cerca de 40 minutos](#15-montar-o-essencial-em-cerca-de-40-minutos)
16. [Health checks](#16-health-checks)

---

## 1. Elenco e vocabulário

| Team | Nome completo | Lead | Responsável por |
|---|---|---|---|
| **Atlas** | Platform Infrastructure | Ana Reyes | Bases de dados, mensagens, Kubernetes |
| **Beacon** | Data Platform | Chloe Martin | Warehouse, pipelines |
| **Cobalt** | Developer Experience | Elena Rossi | CI, ferramentas de build |
| **Org-wide** | Cross-team | — | O que não pertence a uma só equipa (em todas as databases) |

| Project name (como usado nos títulos) | O que é | Status |
|---|---|---|
| `DB migration` | Core DB migration | Now |
| `CI revamp` | CI pipeline revamp | Now |
| `Event Bus upgrade` | Event Bus upgrade | Next |
| `SLO rollout` | SLO rollout | Next |
| `Cost review` | Cloud cost review | Later |
| `Access review` | Access review | On Hold |
| `DR test` | DR failover test | Done |

**Três termos usados em todo o lado**

| Palavra | Significado | Exemplo |
|---|---|---|
| **Project name** | O nome do próprio projeto, como o dirias, entre parênteses no fim de um título. Sem código para decorar | `(DB migration)` |
| **Chase** | Verbo para "estou à espera de alguém" | `Chase Ana for replication lag numbers (DB migration)` |
| **Graduate** | Passar uma nota para a sua própria row de database | Note → Decisions |

---

## 2. A sidebar

```
⭐ Favorites (5)
   📝 Notes
   🗂️ Projects
   👥 Teams
   📅 Meetings
   🤝 1:1 Meetings
────────────────────────
🗂️ Projects                  ← a própria database Projects
🟩 Areas
   📝 Notes
   👥 Teams
   📅 Meetings
   🧑‍🤝‍🧑 People Management
        Persons
        1:1 Meetings
   🛠️ Technology
        Service Catalog
        Roadmap
        Decisions
        Risks and Debt
        Technology Radar
🟨 Resources
   Failover runbook
   Metrics I watch
   House rules for deploy freezes
📦 Archive
   2025
```

Cinco favoritos (limite: seis). Tudo o resto fica a um clique de Teams, ou a uma pesquisa de distância.

---

## 3. A database Notes

**Propriedades:** Title · Team (relation) · Tags (multi-select) · Archived (checkbox) · Created (built-in). Mais nada.

### View: Recent (ordenada por Created, mais recentes primeiro)

| Created | Title | Team | Tags |
|---|---|---|---|
| Sex 23 out | Quarterly planning: Cobalt wants CI templates in H1 (CI revamp) | — | `planning` |
| Sex 23 out | Atlas: Core DB error budget 60% burned this month (DB migration) | — | `metric` |
| Qui 22 out | Maybe move the Thursday sync to 9:45? | — | |
| Qui 22 out | Beacon: Dev asked to pair with Atlas on warehouse snapshots | — | |
| Qui 22 out | Atlas: on-call handoff doc is outdated, missing DB failover steps | — | `process` |
| Qua 21 out | Vendor X renewal due Jan 15, pricing +20% (Access review) | — | `vendor` |
| Qua 21 out | Cobalt: build cache hit rate dropped to 55% (CI revamp) | — | `metric` |
| Qua 21 out | Risk: only one person knows the legacy scheduler setup | — | `risk` |
| Ter 20 out | Idea: weekly 15-min "ask the platform" office hours | — | `idea` |
| Ter 20 out | Atlas: Kubernetes is two minor versions behind | — | `debt` |
| Ter 20 out | Decision: all new services publish to the Event Bus (Event Bus upgrade) | — | `decision` |
| Seg 19 out | Cobalt: new runner images land Nov 3, expect a flaky week (CI revamp) | — | `process` |
| Seg 19 out | Beacon: warehouse nightly load now takes 3h, was 1h (warehouse) | — | `system` |
| Seg 19 out | Atlas: cutover rehearsal needs a 4h freeze window — ask Cobalt (DB migration) | — | |

Team está vazia em todas as rows: nada foi arrumado na captura. É esse o objetivo.

### View: No team (filtro: Team is empty) — a fila de sexta

As mesmas rows de cima, na manhã de sexta. Depois da triage, esta view fica vazia.

### View: By team (agrupada por Team) — depois da triage, com notas mais antigas

| Team | Title | Tags | Created |
|---|---|---|---|
| **Atlas** | Core DB error budget 60% burned this month (DB migration) | `metric` | 23 out |
| **Atlas** | Vendor X renewal due Jan 15, pricing +20% (Access review) | `vendor` | 21 out |
| **Atlas** | Core DB failover takes 3–5 min, not the 90 s quoted in the old doc | `system` | 13 out |
| **Atlas** | Pager rotation: swap rule — trade by Wednesday noon | `process` | 12 out |
| **Beacon** | Warehouse nightly load now takes 3h, was 1h (warehouse) | `system` | 19 out |
| **Beacon** | Analytics wants a read replica with 5-minute lag, not 1 hour | `system` | 14 out |
| **Beacon** | Dev's contract with the BI vendor ends in March | `vendor` | 13 out |
| **Cobalt** | Runner images land Nov 3, expect a flaky week (CI revamp) | `process` | 19 out |
| **Cobalt** | Build cache hit rate dropped to 55% (CI revamp) | `metric` | 21 out |
| **Cobalt** | Wants CI templates in H1 (CI revamp) | `planning` | 23 out |
| **Cobalt** | Flaky test list: 14 quarantined, oldest from March | `debt` | 15 out |
| **Org-wide** | Weekly 15-min "ask the platform" office hours | `idea` | 20 out |
| **Org-wide** | Offsite: facilities needs headcount by Oct 23 | `planning` | 12 out |
| **Org-wide** | Finance closes budget requests on Nov 20 | `planning` | 14 out |

### View: Review (semanal, item 5 da revisão semanal)

Filtro: Team is set · **Archived** não marcado · criada há **30–37 dias** · mais antigas primeiro. Cada nota aparece em exatamente uma fatia semanal. Um destino cada.

**Sexta, 13 de novembro** — a fatia é 7–14 de outubro (só existem as notas iniciais, por isso é curta)

| Created | Note | Fate | O que acontece |
|---|---|---|---|
| 12 out | Atlas: pager rotation — swap rule, trade by Wednesday noon | **File** | Colada na **página da equipa Atlas** em *How we work*; **Archived** marcado |
| 12 out | Org-wide: offsite — facilities needs headcount by Oct 23 | **Archive** | Concluído; **Archived** marcado |
| 13 out | Atlas: Core DB failover takes 3–5 min, not the 90 s in the old doc | **File** | Acrescentada, com data, ao **Failover runbook** (Resources); **Archived** marcado |

**Sexta, 20 de novembro** — a fatia é 14–21 de outubro

| Created | Note | Fate | O que acontece |
|---|---|---|---|
| 14 out | Beacon: analytics wants a read replica with 5-minute lag, not 1 hour | **File** | Acrescentada à **página do projeto DB migration**, *Context*; **Archived** marcado |
| 14 out | Org-wide: finance closes budget requests Nov 20 | **Archive** | A data passou |
| 15 out | Cobalt: flaky test list, 14 quarantined, oldest from March | **Archive** | Já acompanhada como row de Risks and Debt (database opcional) |
| 19 out | Beacon: warehouse nightly load now takes 3h, was 1h | **Leave** | Ainda por resolver; fica em Beacon |
| 20 out | Org-wide: weekly 15-min "ask the platform" office hours | **Leave** | Ideia; a verificação trimestral de Ideas decide |

Resultado: cerca de três minutos por semana. A view Review volta a ficar vazia, e nenhuma destas notas teve de ser guardada "por via das dúvidas".

```
ATLAS — página da equipa (excerto depois de arrumar)

HOW WE WORK
  · Pager rotation: swap rule — trade by Wednesday noon  (12 out)
```

### View: Ideas (filtro: Tags contains `idea`)

| Created | Idea | Team |
|---|---|---|
| 20 out | Weekly 15-min "ask the platform" office hours | Org-wide |
| 28 set | A "paved road" template repo for new services | Cobalt |
| 11 set | Chaos day once a quarter | Atlas |
| 30 ago | Publish a monthly "state of the platform" one-pager | Org-wide |

Revistas trimestralmente. Cada ideia acaba de uma de duas maneiras: é largada, ou passa a row de Projects.

### Encontrar coisas mais tarde

| Lembras-te de… | Pesquisa… | Encontra |
|---|---|---|
| "Algo sobre o tempo de failover" | `failover` | A nota de 13 out, o Failover runbook, a página do service Core DB |
| "O que disse a Cobalt sobre templates?" | `Cobalt templates` | A nota de 23 out |
| "Tudo sobre aquele projeto" | `migration` | Notas, página do projeto, tarefas do Todoist (pesquisa o Todoist à parte) |
| "Que fornecedor renova em janeiro?" | `renewal` | A nota de 21 out |

**A pesquisa só encontra palavras inteiras** (testado: "tes" não encontrou "test"). Escreve a palavra completa — `renewal`, não `renew` nem `ren`. É por isso que os títulos se escrevem com palavras completas (`warehouse`, `replication`), não com abreviaturas.

---

## 4. Triage de sexta, passo a passo

Sexta, 23 de outubro, view **No team**, 14 rows, cinco minutos. Um de quatro destinos para cada row.

```mermaid
flowchart TD
    N["Uma row em No team"] --> Q{"Destino?"}
    Q -->|"Ainda útil como informação"| K["KEEP<br/>definir Team, feito"]
    Q -->|"Preciso de fazer algo"| A["ACT<br/>tarefa no Todoist, depois apagar ou manter a nota"]
    Q -->|"Já sem sentido"| T["TOSS<br/>apagar"]
    Q -->|"Um tipo de coisa recorrente"| G["GRADUATE<br/>nova row numa database"]
```

| # | Note | Fate | Ação tomada |
|---|---|---|---|
| 1 | Cutover rehearsal needs a 4h freeze | **Act** | Todoist: `Ask Cobalt for a 4h deploy freeze before rehearsal (DB migration)`; nota apagada |
| 2 | Warehouse load 3h | **Keep** | Team → Beacon |
| 3 | Runner images Nov 3 | **Keep** | Team → Cobalt |
| 4 | Event Bus decision | **Graduate** | Row em Decisions, `Accepted` |
| 5 | Kubernetes behind | **Graduate** | Row em Risks and Debt, `Debt`, impact Medium, effort M |
| 6 | Office hours idea | **Keep** | Team → Org-wide, a tag `idea` fica |
| 7 | Single point of knowledge | **Graduate** | Row em Risks and Debt, `Risk`, impact High |
| 8 | Cache hit rate 55% | **Keep** | Team → Cobalt |
| 9 | Vendor X renewal | **Act** | Todoist: `Chase procurement for the Vendor X renewal terms (Access review)`; nota mantida (guarda a data), Team → Atlas |
| 10 | On-call doc outdated | **Act** | Todoist: `Update the on-call handoff doc with DB failover steps` |
| 11 | Dev wants to pair | **Act** | Todoist: `Ask Ana about pairing on warehouse snapshots` |
| 12 | Move sync to 9:45? | **Toss** | Apagada |
| 13 | Error budget 60% burned | **Keep** | Team → Atlas |
| 14 | Cobalt wants CI templates | **Keep** | Team → Cobalt |

```mermaid
flowchart LR
    A["14 notas"] --> K["7 ficam<br/>2 3 6 8 9 13 14"]
    A --> G["3 graduam<br/>4 5 7"]
    A --> D["4 apagadas<br/>1 10 11 depois das tarefas, 12 descartada"]
    D -.-> T["4 tarefas no Todoist<br/>1 9 10 11"]
```

Resultado: fila vazia; 7 notas, 3 registos, 4 tarefas. Regra prática: se hesitas mais de cinco segundos numa row, **Keep** e define a equipa.

---

## 5. Teams, Persons, Meetings

### Teams

| Name | Full name | Persons | Projects (rollup) | Notes (rollup) |
|---|---|---|---|---|
| Atlas | Platform Infrastructure | 2 | DB migration, Event Bus upgrade, Access review, DR test | 6 |
| Beacon | Data Platform | 2 | Event Bus upgrade | 3 |
| Cobalt | Developer Experience | 2 | CI revamp, SLO rollout | 4 |
| Org-wide | Cross-team | 0 | Cost review | 3 |

Abrir uma página de Team mostra as suas pessoas, projetos, services, riscos e notas — o hub com o qual tudo se relaciona.

### Persons

| Name | Team | Role | Last 1:1 | Next 1:1 |
|---|---|---|---|---|
| Ana Reyes | Atlas | Tech Lead | 21 out | 4 nov |
| Ben Okafor | Atlas | SRE | 14 out | 28 out |
| Chloe Martin | Beacon | Engineering Manager | 20 out | 3 nov |
| Dev Patel | Beacon | Data Engineer | 9 out | **26 out (atrasado)** |
| Elena Rossi | Cobalt | Tech Lead | 22 out | 5 nov |
| Farid Haddad | Cobalt | Developer | 16 out | 30 out |

### Uma página de 1:1 (uma por pessoa, nunca recriada)

```
DEV PATEL — Beacon · Data Engineer

NEXT
  · Ask about the pairing on warehouse snapshots
  · His interest in the streaming work
  · Career: wants a mentor outside the team

LOG
Oct 9
  · Warehouse nightly load slowing; he has a theory (partition skew)
  · Agreed: he writes up findings by Oct 16  → chased, delivered Oct 15
  · Mentioned wanting more design review exposure
Sep 25
  · Onboarding to the pipeline on-call; shadowing Chloe
```

Os itens em NEXT escrevem-se sempre que te ocorrem. No 1:1, lê de cima; depois, move-os para o LOG com o que ficou decidido.

### Meetings (uma row por série, a página cresce)

| Name | Type | Project | Team |
|---|---|---|---|
| Platform weekly sync | Recurring | — | Org-wide |
| Architecture review | Recurring | — | Atlas |
| Monthly reliability review | Recurring | — | Atlas |
| Quarterly planning | Recurring | — | Org-wide |
| Vendor X check-in | On Demand | Access review | Atlas |

Toda a reunião tem uma equipa (`Org-wide` para as duas que envolvem todos), e algumas ligam também a um projeto. As duas ligações são independentes: o *Vendor X check-in* é sobre o projeto `Access review` e pertence à Atlas.

**Uma página de reunião — Monthly reliability review**

```
MONTHLY RELIABILITY REVIEW — Atlas · Recurring, first Thursday

Standing agenda
  1. Error budgets  2. Open high-impact risks  3. Incidents  4. SLO gaps

Oct 1
  Attendees: Ana, Ben, Chloe
  · Core DB at 82% budget left; Event Bus at 91%
  · SLO for Container Platform still missing → Ana owns the draft
  · Decision: tighten the deploy freeze policy (see Decisions)
  Actions
    → Todoist: Chase Ana for the Container Platform SLO draft (SLO rollout)

Sep 3
  · No incidents; flaky failover test noted
```

---

## 6. Projects e páginas de projeto

### A database Projects

| Name | Check | Status | Priority | Next check | Target date | Team |
|---|---|---|---|---|---|---|
| DB migration | | **Now** | P1 | 30 out | Q1 2027 | Atlas |
| CI revamp | | **Now** | — | 3 nov | Dez 2026 | Cobalt |
| Event Bus upgrade | | Next | — | 6 nov | Q1 2027 | Atlas, Beacon |
| SLO rollout | ⚠️ | Next | — | **23 out** | Q2 2027 | Atlas, Cobalt |
| Cost review | | Later | — | — | — | Org-wide |
| Access review | | On Hold | — | 2 nov | Nov 2026 | Atlas |
| DR test | | Done | — | — | Set 2026 | Atlas |

A coluna **Check** é uma fórmula: ⚠️ quando a *Next check* já passou e o projeto não está `Done`. A view **Active** tem uma regra de Conditional color — `Check` não vazio → fundo vermelho claro — por isso, nessa segunda-feira, a row inteira do *SLO rollout* fica vermelha. Na segunda, 26 de outubro, só o *SLO rollout* mostra o aviso (a data era 23 de outubro). Repara que `Event Bus upgrade`, `SLO rollout` e `Cost review` **não têm tarefa no Todoist** — estão em `Next` ou `Later`, por isso ainda não há nada para fazer. É normal; a database Projects guarda-os, e a revisão semanal resolve o ⚠️.

Views: **Active** (`Status is not Done`, agrupada por Status) · **Done** (um registo contínuo) · **By team**.

### Página de projeto: Core DB migration (Now · P1)

```
DB MIGRATION      Now · P1 · Atlas

Objective     Core DB on managed PostgreSQL 16, ≤ 10 min downtime at cutover.
Context       Self-hosted cluster goes out of support Q2 2027. Beacon reads
              from a replica, so their jobs pause during cutover.
Assumptions   Replication lag stays under 5 s under load.
              → check: "Chase Ana for replication lag numbers" (Todoist)
Plan          1. Assess — sizing and extensions               (done)
              2. Rehearse — two full rehearsals                (Nov)
              3. Cutover — a Saturday in January
              4. Clean up — decommission the old cluster
Decisions     Oct 12 — managed service over self-hosted
              Oct 26 — 4h deploy freeze around each rehearsal
Links         PLAT-120 · Rehearsal checklist · Capacity dashboard
Document      → Cutover runbook (sub-page)
```

### Página de projeto: CI pipeline revamp (Now)

```
CI REVAMP        Now · Cobalt

Objective     Median pipeline time under 10 min; cache hit rate above 80%.
Context       Runner images are two years old; flaky tests erode trust.
Assumptions   New runner images (v3) don't break any build.
              → check: "Verify new runner images pass smoke tests" (Todoist)
Plan          1. Pilot v3 images on two repos          (Nov 3)
              2. Cache redesign
              3. Self-service templates                (H1 2027 on the roadmap)
Decisions     Oct 22 — adopt v3 org-wide after the pilot (Proposed)
Links         PLAT-98 · CI dashboard
```

### Página de projeto: Access review (On Hold)

```
ACCESS REVIEW         On Hold · Atlas

Objective     Quarterly review of who has access to what, evidence for audit.
Why on hold   Waiting for Vendor X's audit report and renewal terms.
Waiting on    Vendor X (audit report) · Procurement (renewal terms)
              → both are `Chase` tasks in Todoist; nothing else open
Resume when   Audit report received
```

Repara como um projeto `On Hold` tem **apenas** tarefas `Chase` no Todoist, e nada que sugira que o trabalho está a andar.

### Página de projeto: Event Bus upgrade (Next)

```
EVENT BUS UPGRADE       Next · Atlas, Beacon

Objective     Upgrade the Event Bus two minor versions; adopt event contracts.
Context       Decision of Oct 20: new services publish through the bus only.
Plan          1. Event contract template
              2. Compatibility test in staging
              3. Rolling upgrade, one broker at a time
Starts        When DB migration cutover rehearsal #1 is done
```

---

## 7. Service Catalog (opcional)

| Name | Team | Category | Criticality | Status | SLO | Last edited |
|---|---|---|---|---|---|---|
| Core DB (PostgreSQL) | Atlas | Database | 🔴 Critical | Active | Defined | 23 out |
| Event Bus (Kafka) | Atlas | Messaging | 🔴 Critical | Active | Defined | 20 out |
| Container Platform (Kubernetes) | Atlas | Infra/Platform | 🔴 Critical | Active | **Missing** | 2 set |
| CI Pipeline (GitLab CI) | Cobalt | CI/CD | 🟠 Important | Active | Missing | 21 out |
| Data Warehouse | Beacon | Database | 🟠 Important | Active | Missing | 22 out |
| Legacy Job Scheduler | Atlas | Infra/Platform | 🟠 Important | Legacy | n/a | 14 ago |
| Old Mail Relay | Atlas | Infra/Platform | 🟢 Low | Deprecated | n/a | 3 jun |

View útil: **Critical e SLO = Missing** → exatamente uma row (Container Platform). Essa é a tarefa.
View de auditoria: ordenada por `Last edited time` ascendente → as mais antigas primeiro (Old Mail Relay, Legacy Scheduler, Container Platform).

### Página de service: Core DB

```
CORE DB (PostgreSQL)     Atlas · Database · 🔴 Critical · Active · SLO Defined

Known limitations
  · Single writer; failover takes 3–5 min
  · Extensions pinned to v14 until the migration

Common issues and fixes
  · Replication lag spikes at month-end → pause batch exports on Beacon's replica
  · Connection storms after deploys → restart the pooler, not the database

Improvement ideas
  · Automated failover test every quarter

Links    Failover runbook · Capacity dashboard

SLO
  SLI      Share of connection attempts that succeed
  SLO      99.95% over 28 days
  Budget   0.05% ≈ 20 min full downtime per 28 days
  Owner    Ana
  Policy   Budget spent → no risky changes until it recovers
```

### Página de service: Container Platform (SLO em falta)

```
CONTAINER PLATFORM (Kubernetes)     Atlas · Infra · 🔴 Critical · SLO Missing

Known limitations
  · Two minor versions behind (see Risks and Debt)
  · Node pool upgrades need a 30-min drain window

Common issues and fixes
  · Pods Pending after node upgrade → check PodDisruptionBudgets first

SLO
  (to be drafted — owner Ana, tracked in SLO rollout)
```

---

## 8. Roadmap (opcional)

| Name | Horizon | Year | Status | Theme | Team | Related Project |
|---|---|---|---|---|---|---|
| Core DB migration | This year | 2026 | In Progress | Reliability | Atlas | DB migration |
| CI pipeline revamp | This year | 2026 | In Progress | Developer Experience | Cobalt | CI revamp |
| Self-service CI templates | Next year | 2027 | Planned | Developer Experience | Cobalt | — |
| SLOs for critical services | Next year | 2027 | Planned | Reliability | Org-wide | SLO rollout |
| Cost visibility per team | Next year | — | Planned | Cost | Org-wide | Cost review |
| Multi-region data layer | Someday | — | Planned | Reliability | — | — |
| Retire the legacy job scheduler | This year | 2026 | Cut | Cost | Atlas | — |

O roadmap nunca se recria por ano; `Year` só se preenche quando é honesto. Uma row com `Related Project` é o que transforma um plano em trabalho; uma row sem ele continua a ser uma intenção.

---

## 9. Databases opcionais: Decisions, Risks and Debt, Technology Radar

Cada uma destas ganhou o seu lugar ao passar um teste: **três ou mais registos com a mesma forma que quero filtrar.**

### Decisions

| Decision | Status | Team | Confidence | Superseded by | Date |
|---|---|---|---|---|---|
| All new services publish to the Event Bus; no shared DB access | Accepted | Atlas, Beacon | High | — | 20 out |
| Freeze deploys for 4h around each cutover rehearsal | Accepted | Atlas, Cobalt | High | — | 26 out |
| Adopt runner images v3 org-wide after the pilot | Proposed | Cobalt | Medium | — | 22 out |
| Keep the legacy job scheduler until the DB migration is done | Accepted | Atlas | Medium | — | 12 out |
| Retire the legacy job scheduler in 2026 | Superseded | Atlas | Low | *Keep the scheduler…* | 3 ago |

```
ALL NEW SERVICES PUBLISH TO THE EVENT BUS
Accepted · Atlas, Beacon · Confidence: High · Oct 20, 2026

Context        Three services read each other's tables directly. A schema change
               in one broke another twice this quarter.
Decision       New services publish and consume events through the Event Bus.
               Direct access to another service's database is not allowed.
Consequences   + Schemas change without coordinating releases
               − Every consumer needs an event contract; some added latency
Revisit when   The Event Bus misses its SLO two months running
```

### Risks and Debt (uma database, Type = Risk / Issue / Debt)

| Name | Type | Impact | Likelihood | Effort | Status | Team | System |
|---|---|---|---|---|---|---|---|
| Single point of knowledge on the legacy scheduler | Risk | High | Medium | — | Open | Atlas | Legacy Job Scheduler |
| Kubernetes is two minor versions behind | Debt | Medium | — | M | Open | Atlas | Container Platform |
| Nightly warehouse load takes 3h and rising | Issue | High | — | — | Mitigating | Beacon | Data Warehouse |
| Flaky integration tests quarantined, never fixed | Debt | Low | — | S | Open | Cobalt | CI Pipeline |
| Deprecated mail relay still referenced by two scripts | Risk | Medium | Low | — | Accepted | Atlas | Old Mail Relay |
| No automated failover tests for the core database | Debt | High | — | L | Open | Atlas | Core DB |

**View extra mensal: Open e High impact** → 3 rows. Cada uma tem de acabar num de três estados: ter uma próxima ação no Todoist, `Accepted`, ou `Closed`.

| Row na view | Próxima ação (no Todoist) |
|---|---|
| Single point of knowledge | `Schedule a knowledge-transfer session on the legacy scheduler` |
| Warehouse load 3h | `Ask Ana about pairing on warehouse snapshots` |
| No failover tests | `Draft the failover test plan (DR test follow-up)` — ou Accept |

### Technology Radar

| Name | Quadrant | Ring | Team |
|---|---|---|---|
| Kubernetes | Platforms | **Adopt** | Atlas |
| Terraform | Tools | **Adopt** | Atlas |
| Kafka | Platforms | **Adopt** | Atlas |
| Trunk-based development | Techniques | **Adopt** | Cobalt |
| GitLab CI runners v3 | Tools | **Trial** | Cobalt |
| OpenTelemetry | Tools | **Trial** | Atlas |
| Service mesh | Platforms | **Assess** | Atlas |
| Feature-flag platform | Tools | **Assess** | Cobalt |
| Rust for internal tooling | Languages and Frameworks | **Assess** | Cobalt |
| Self-managed message queue (old) | Platforms | **Hold** | Atlas |

```mermaid
quadrantChart
    title Reading the radar (rings by count)
    x-axis "Fewer rows" --> "More rows"
    y-axis "Hold / Assess" --> "Adopt / Trial"
    quadrant-1 "Healthy core"
    quadrant-2 "Small bets"
    quadrant-3 "Exploring"
    quadrant-4 "Established"
    "Adopt (4)": [0.8, 0.9]
    "Trial (2)": [0.35, 0.65]
    "Assess (3)": [0.55, 0.25]
    "Hold (1)": [0.15, 0.1]
```

O ponto do radar é a última row: `Hold` significa "não comeces novos usos", mesmo que o Service Catalog ainda diga `Active`.

### Considerados e rejeitados (sem database)

| Candidato | Porque não | Onde vive em vez disso |
|---|---|---|
| SLOs & Reliability | Menos de ~5 rows; pertence a um service | Propriedade `SLO` + secção SLO na página do Service |
| KPIs & Metrics | Os números vivem nas ferramentas que os produzem | Uma página: *Metrics I watch* |
| Technical initiatives | Mesma forma que Roadmap → Projects | Rows do Roadmap ligadas a Projects |
| Incidents / postmortems | O postmortem oficial já existe noutro sítio | Ligação a partir da página do Service |
| Runbooks | Documentos longos e únicos | Páginas em Resources |
| Dependencies / assumptions | Por projeto | Página do projeto + uma tarefa `Chase` |

---

## 10. Resources: páginas, não databases

**Metrics I watch** (uma página, uma tabela; uma coluna manual)

| Metric | Why | Source | Owner | Cadence | Last reading |
|---|---|---|---|---|---|
| Deployment frequency | Delivery speed | CI dashboard | Elena | Weekly | 14/day (23 out) |
| Lead time for changes | Delivery speed | CI dashboard | Elena | Weekly | 2.1 days (23 out) |
| Change failure rate | Stability | Incident tool | Ana | Monthly | 12% (set) |
| Time to restore service | Stability | Incident tool | Ana | Monthly | 38 min (set) |
| Core DB error budget left | Reliability | Observability → Core DB SLO | Ana | Monthly | 40% (23 out) |
| Pages per on-call week | Toil | On-call tool | Ben | Monthly | 11 (set) |

**House rules for deploy freezes** (uma página curta)

```
· A freeze is declared in #platform at least 48h ahead
· Freeze windows: rehearsals (4h), cutover (full day), quarter-end (last 3 days)
· Emergencies bypass the freeze with Ana's or Chloe's approval
· After any bypass: write one line in the Decisions DB
```

**Failover runbook** (página longa, não mostrada): passos numerados, a quem chamar, rollback, queries de verificação.

---

## 11. Todoist

### Segunda de manhã, 26 de outubro

```
#Work
☐ Send the offsite headcount to facilities                                 Fri Oct 23   ⚠ overdue
☐ Email Ana about the offsite agenda                                       Mon Oct 26
☐ Ask Cobalt for a 4h deploy freeze before rehearsal (DB migration)        Tue Oct 27
☐ Chase Ana for replication lag numbers (DB migration)                     Tue Oct 27
☐ Ask Ana about pairing on warehouse snapshots                             Tue Oct 27
☐ Verify rollback test passed in staging (DB migration)                    Wed Oct 28   p1
☐ Book a room for quarterly planning                                       Wed Oct 28
☐ Mention the freeze window to Team Beacon at the Thursday sync            Thu Oct 29
☐ Prepare cutover runbook (DB migration)                                   Fri Oct 30
    ☐ Collect failover steps from Ana
    ☐ Draft the runbook
    ☐ Review with the Atlas on-call
☐ Chase Elena for the template spec draft (CI revamp)                      Fri Oct 30
☐ Update the on-call handoff doc with DB failover steps                    Fri Oct 30
☐ Weekly review                                          ↻ every Friday 15:00   Fri Oct 30
☐ Chase Vendor X for the audit report (Access review)                      Mon Nov 2
☐ Verify new runner images pass smoke tests (CI revamp)                    Tue Nov 3
☐ Chase procurement for the Vendor X renewal terms (Access review)         Tue Nov 3

#Personal
☐ Book car service appointment                                             Sat Oct 31
☐ Renew gym membership                                                     Fri Nov 6
```

Uma lista para o trabalho. O que decide se algo está aqui é simples: **precisa de uma ação ou de um lembrete?** Se pertence a um projeto, o nome do projeto fecha o título; a flag `p1` marca a única coisa que não pode escorregar. Os projetos sem nada para fazer hoje (*Event Bus upgrade*, *SLO rollout*, *Cost review*) não têm tarefa nenhuma.

### Os três filtros guardados

| Filtro | Query | Resultado na segunda |
|---|---|---|
| **Today** | `overdue \| today` | Send the offsite headcount (⚠) · Email Ana about the offsite agenda — **2 tarefas** |
| **Due in 7 days** | `due before: in 7 days` | A tarefa atrasada mais tudo até sáb 31 out — **13 tarefas**, `p1` primeiro |
| **Follow-ups** | `search: Chase` | Ana (ter 27) · Elena (sex 30) · Vendor X (seg 2 nov) · Procurement (ter 3 nov) — **4 tarefas** |

**Pesquisar o nome do projeto**, escrevendo `migration` na barra de pesquisa, devolve as quatro tarefas abertas desse projeto nos dois contentores.

### Linhas de quick-add (o que escreves → o que obténs)

| Escreves | Resultado |
|---|---|
| `Chase Ana for replication lag numbers (DB migration) #Work tue` | Follow-up, para terça |
| `Email Ana about the offsite agenda #Work today` | Lembrete leve, para hoje |
| `Verify rollback test passed in staging (DB migration) #Work wed p1` | Compromisso com prioridade |
| `Renew gym membership #Personal fri` | Pessoal, para sexta |
| `Weekly review #Work every friday at 15:00` | A revisão recorrente; a descrição é a agenda |

### Quando uma tarefa ganha subtarefas

```mermaid
flowchart TD
    P["☐ Prepare cutover runbook (DB migration)<br/>Fri Oct 30"] --> S1["☐ Collect failover steps from Ana"]
    P --> S2["☐ Draft the runbook"]
    P --> S3["☐ Review with the Atlas on-call"]
```

As subtarefas decompõem **uma tarefa concreta** com passos distintos. Não são um espelho do plano do projeto (que vive na página do Notion).

### O erro mais comum, e a correção

| Errado | Certo | Porquê |
|---|---|---|
| `☐ Core DB migration` (pai) com 20 subtarefas | Plano no Notion; só os *próximos* passos no Todoist | O plano muda todas as semanas; uma cópia espelhada fica desatualizada |
| `Waiting for Ana` numa label | `Chase Ana for X (DB migration)` com data | Um follow-up precisa de data, ou nunca acontece |
| `Check the thing` | `Verify rollback test passed in staging (DB migration)` | Verbo primeiro e nome do projeto tornam-no claro por si numa filtragem |

---

## 12. Caderno

**Terça, 27 de outubro**, as Big 3 escolhidas a partir de *Due in 7 days*.

```
Tuesday, October 27
─────────────────────────────────────
BIG 3
✓  Ask Cobalt for a 4h deploy freeze before rehearsal (DB migration)
✓  Chase Ana for replication lag numbers (DB migration)
→  Prepare cutover runbook (DB migration)  — outline started, stays in Todoist
- - - - - - - - - - - - - - - - - - -
Tomorrow, maybe: verify the rollback test
```

| Símbolo | Significado | Ação no Todoist ao fim do dia |
|---|---|---|
| ✓ | Feita | Já marcada |
| → | Ainda aberta | Nada — fica |
| ✕ | Já não é precisa | Apaga no Todoist |

A página morre à meia-noite. Nada se migra.

---

## 13. Uma semana completa, dia a dia

### Segunda, 26 out

| Hora | O que acontece | Para onde vai |
|---|---|---|
| 08:45 | Manhã, 2 min: *Due in 7 days* (13 tarefas). Escolher as Big 3 | Caderno |
| 10:30 | Corredor: a Chloe diz que um novo batch job mensal começa em março e duplica a carga | **Notes**: `Beacon: new monthly batch job starts in March, doubles warehouse load (warehouse)` |
| 11:00 | Platform weekly sync | A página da reunião, uma entrada datada |
| 14:15 | Pedem-me para avisar a Beacon sobre o freeze | Todoist: `Mention the freeze window to Team Beacon at the Thursday sync #Work Thu` |
| 17:30 | Fechar o dia: `✓` `→` `✕` | Caderno |

### Terça, 27 out

| Hora | O que acontece | Para onde vai |
|---|---|---|
| 08:45 | Big 3 (ver §12) | Caderno |
| 09:30 | Mensagem à Cobalt sobre o freeze → aceitam 4h | Tarefa do Todoist marcada; página do projeto: linha em Decisions acrescentada; a database Decisions ganha uma row (é a terceira decisão sobre freezes → padrão) |
| 11:00 | A Ana envia os números de replication lag (chase de terça de manhã) | Tarefa marcada; Assumption na página do projeto atualizada |
| 15:00 | Pensamento solto: "should we sunset the mail relay?" | Notes: `Old Mail Relay: sunset by December?` (uma linha) |

### Quarta, 28 out

| Hora | O que acontece | Para onde vai |
|---|---|---|
| 08:45 | Big 3: verificar rollback, reservar sala, 1:1 com o Ben | Caderno |
| 10:00 | 1:1 com o Ben | A página dele: itens de NEXT lidos, entrada acrescentada ao LOG |
| 10:45 | No 1:1, o Ben menciona fadiga de pager | Notes: `Ben: pages per on-call week trending up, 11 in Sep` (tag `metric`) |
| 13:00 | Verificar o rollback test: falhou | Todoist: tarefa marcada; nova `Fix rollback test in staging (DB migration)` |

### Quinta, 29 out

| Hora | O que acontece | Para onde vai |
|---|---|---|
| 09:30 | Sync de quinta: mencionar o freeze à Beacon | Tarefa marcada |
| 09:45 | A Beacon pede as datas do freeze por escrito | Todoist: `Send Beacon the freeze dates in writing (DB migration)` |
| 14:00 | Monthly reliability review | Página da reunião: nova entrada datada; ações → Todoist |

### Sexta, 30 out — a revisão semanal (16 min)

Corre a partir da tarefa recorrente `Weekly review`, cuja descrição é a agenda.

| # | Item | O que encontras | O que fazes | Min |
|---|---|---|---|---|
| 1 | **Tasks** | Duas tarefas escorregaram; cerca de 12 em *Due in 7 days*, abaixo da regra prática de ~15 | Passei as duas para segunda | 3 |
| 2 | **Follow-ups** | A Elena ainda não enviou o rascunho do spec dos templates | Mensagem para ela; tarefa → ter 3 nov | 2 |
| 3 | **Projects** | `DB migration`, `CI revamp`: pesquisar o nome → há tarefas ✓. `Access review` (On Hold): dois `Chase` ✓. **⚠️ em `SLO rollout`** (a Next check era 23 out): nada a fazer antes de janeiro → nova data 4 dez. `Event Bus upgrade`: Decision aceite → `Next` → `Now`; primeira tarefa criada, *Next check* 6 nov mantida | Status e datas atualizados | 3 |
| 4 | **New notes** | 9 rows novas em *No team* | 5 Keep · 2 Act · 1 Graduate · 1 Toss | 4 |
| 5 | **Old notes** | *Review* está vazia: o sistema só tem cinco semanas, por isso nenhuma nota tem ainda 30 dias | Nada a fazer (a primeira fatia chega a 13 nov) | 0 |
| 6 | **Next week** | O calendário está cheio na quarta e na quinta | Reservar terça 14:00–14:45 como bloco de foco para o cutover runbook | 3 |
| 7 | **Close** | Um post-it com o nome de um fornecedor | Para Notes | 1 |
| | | | **Total** | **16** |

**Uma semana má** (sexta 6 nov; uma escalada de cliente levou a quarta e a quinta)

| # | Item | O que fazes | Min |
|---|---|---|---|
| 1 | **Tasks** | 19 tarefas, acima da regra prática de ~15 → empurrar quatro de pouco valor para a semana seguinte | 3 |
| 2 | **Follow-ups** | Enviar o único lembrete devido | 2 |
| 3–7 | Todo o resto | **Saltado de propósito.** A fila de Notes tem 11 rows, abaixo do limiar de ~30 | 0 |
| | **Revisão mínima** | | **5** |

Na sexta seguinte: os sete itens normais, sem recuperar o atraso.

**Bloco de foco.** Cada terça 14:00–14:45 está bloqueada no calendário para o item mais importante da semana (esta semana: o cutover runbook). Na semana má passou para segunda, e mais nada mudou.

```mermaid
gantt
    title Tempo gasto no sistema, uma semana
    dateFormat HH:mm
    axisFormat %H:%M
    section Daily
    Morning pick (2 min)      :08:45, 2m
    Capture (seconds each)    :10:30, 1m
    Close the day (2 min)     :17:30, 2m
    section Weekly review
    Tasks                     :15:00, 3m
    Follow-ups                :15:03, 2m
    Projects                  :15:05, 3m
    New notes                 :15:08, 4m
    Next week + close         :15:12, 4m
```

---

## 14. Onde vive cada facto

O mesmo acontecimento real, no único sítio a que pertence.

| Facto | Vive em | Não em |
|---|---|---|
| "Cobalt agreed to a 4h freeze" | **Decisions** (o registo), página do projeto (uma menção numa linha) | Todoist (a tarefa é marcada e desaparece) |
| "I must tell Beacon about it" | **Todoist** | Notes |
| "Vendor X renewal is Jan 15" | **Notes** (mantida, Atlas) | Título do Todoist (é informação, não uma ação) |
| "Chase Vendor X for the audit report" | **Todoist** | Notes |
| "Core DB SLO is 99.95%" | Página do **Service Catalog** | Página Metrics (guarda *leituras*, não definições) |
| "Error budget 40% left" | **Ferramenta de observabilidade** (a fonte); página Metrics (um instantâneo) | Página do Service |
| "Kubernetes is behind" | **Risks and Debt** | Prosa da página do Service |
| "Today's three priorities" | **Caderno** | Todoist (as tarefas vivem lá; a lista curta é em papel) |

---

## 15. Montar o essencial em cerca de 40 minutos

A ordem importa: cada passo usa o anterior.

| Passo | Tempo | O que fazes |
|---|---|---|
| 1 | 5 min | Database **Teams**: Name, Full name. Acrescentar cada equipa mais **Org-wide** |
| 2 | 5 min | Database **Notes**: Title, Team (relation), Tags. Views: *Recent*, *No team*, *By team*, *Ideas* |
| 3 | 5 min | **Caminhos de captura**: Android: widget Notion Page apontado a Notes → New row (iPhone: o mesmo widget, ou uma automação Shortcuts); desktop: fixar Notes; marcador no browser |
| 4 | 5 min | **Todoist**: três contentores, três filtros guardados (`overdue \| today`, `due before: in 7 days`, `search: Chase`) |
| 5 | 5 min | Database **Projects** + template por defeito (Objective / Context / Assumptions / Plan / Decisions / Links) |
| 6 | 5 min | **Persons**, **1:1 Meetings**, **Meetings** |
| 7 | 5 min | **Sidebar**: cinco favoritos, quatro entradas PARA, a entrada Projects = a própria database |
| 8 | 5 min | Acrescentar a tarefa recorrente do Todoist **`Weekly review`** a uma hora fixa, com a agenda da Parte 10 do guia completo colada na descrição, e um bloco de calendário de 30+ min para a tua coisa mais importante |
| — | mais tarde | **Databases opcionais** (Service Catalog, Roadmap, Decisions, Risks and Debt, Radar…) **só** quando o teste da Parte 9 do documento completo o indicar. As secções 7–9 mostram como ficam; nenhuma é obrigatória |

---

## 16. Health checks

Corre isto dentro da revisão semanal (itens 1–5) ou sempre que algo pareça estranho. Cada um demora menos de um minuto.

| Check | Como | Saudável | Correção quando não |
|---|---|---|---|
| Fila de Notes | View *No team* | 0 rows depois de sexta | Triage (Keep em caso de dúvida) |
| Follow-ups parados | Filtro `search: Chase` e `overdue` | Nenhum atrasado | Mensagem, reagendar ou largar |
| Tarefas órfãs | Pesquisar `#Work` por tarefas que claramente pertencem a um projeto mas não têm o seu nome | Nenhuma | Acrescentar o nome do projeto |
| Projetos sem vigia | Cada projeto `Now` no Notion | Uma tarefa aberta (pesquisar o nome) **ou** uma *Next check* futura | Criar a próxima tarefa, definir uma data, ou passar a `On Hold` |
| Avisos | Database Projects, coluna **Check** | Nenhum ⚠️ depois da revisão semanal | Nova data, limpar, ou `On Hold` / `Done` |
| Services desatualizados | Service Catalog ordenado por `Last edited time` asc | O mais antigo com menos de ~6 meses | Rever ou passar a `Deprecated` |
| Riscos altos abertos | Risks and Debt: Open e High impact | Cada um tem uma ação, `Accepted` ou `Closed` | Decidir |
| Lacunas de SLO | Service Catalog: Critical e SLO = Missing | 0 rows | Redigir o SLO |
| Sidebar | Contar os Favorites | 6 ou menos | Tirar o menos clicado |

Quando algo falha duas vezes seguidas, não acrescentes estrutura. Tira alguma coisa.
