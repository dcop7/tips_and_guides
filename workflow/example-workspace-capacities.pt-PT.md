# Example Workspace — o sistema inteiro, preenchido com dados fictícios (edição Capacities, plano gratuito)

Complemento de `personal-productivity-system-capacities.pt-PT.md`. Lê-se como uma pasta de capturas de ecrã: cada ecrã do sistema, preenchido, para uma empresa fictícia (**Acme**, três equipas de plataforma, cerca de vinte engenheiros). Nada aqui é real. Nomes, números e datas são inventados.

Texto em pt-PT; nomes de object types, propriedades, views e tags em inglês, como nas outras edições. Os exemplos de linhas capturadas, títulos de tarefas e queries do Todoist ficam em inglês, tal como os escreverias no dia a dia.

**"Hoje" é segunda-feira, 26 de outubro de 2026.** As daily notes cobrem 12 a 23 de outubro; o Todoist mostra o estado de segunda de manhã; as últimas secções percorrem a semana completa.

**Nota sobre o plano.** Esta é a **edição gratuita (Basic)**: sem queries guardadas ou embebidas, sem Tasks, sem integração com o calendário. As listas vêm de um dashboard de type ordenado, de propriedades ligadas nos dois sentidos, de backlinks e de páginas de tags. Tudo o que está marcado como *por verificar na app* não foi testado num space Basic real.

**O que é essencial e o que é só amostra**

| | Object types | Neste ficheiro |
|---|---|---|
| **Core: sempre** | Linhas das daily notes · Project · Team · Person (com o registo de 1:1) · Meeting | Secções 3–6 |
| **Opcionais: só quando necessário** | Service Catalog · Roadmap · Decisions · Risks and Debt · Technology Radar | As secções 7–9 são amostras das estruturas da Parte 9 do documento completo. Salta-as até surgir uma necessidade real |
| **Páginas, não object types** | Metrics I watch · runbooks · regras da casa | Secção 10 |

## Contents

1. [Elenco e vocabulário](#1-elenco-e-vocabulário)
2. [O space](#2-o-space)
3. [As daily notes: a caixa de entrada de informação](#3-as-daily-notes-a-caixa-de-entrada-de-informação)
4. [Triage de sexta, passo a passo](#4-triage-de-sexta-passo-a-passo)
5. [Teams, People, Meetings](#5-teams-people-meetings)
6. [Projects e páginas de projeto](#6-projects-e-páginas-de-projeto)
7. [Service Catalog (opcional)](#7-service-catalog-opcional)
8. [Roadmap (opcional)](#8-roadmap-opcional)
9. [Object types opcionais: Decisions, Risks and Debt, Technology Radar](#9-object-types-opcionais-decisions-risks-and-debt-technology-radar)
10. [Resources: páginas, não object types](#10-resources-páginas-não-object-types)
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
| **Org-wide** | Cross-team | — | O que não pertence a uma só equipa (o mesmo objeto Team em todos os types) |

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
| **Project name** | O nome do próprio projeto, como o dirias, entre parênteses no fim de um título ou de uma linha. Sem código para decorar. No Capacities é o título do objeto Project | `(DB migration)` |
| **Chase** | Verbo para "estou à espera de alguém" | `Chase Ana for replication lag numbers (DB migration)` |
| **Graduate** | Transformar uma linha de uma daily note no seu próprio objeto | Linha → um objeto Decision |

---

## 2. O space

```
📌 Pinned (5)
   Home
   Projects            ← o dashboard do type Project
   Atlas
   Beacon
   Cobalt

🗂️ Types na sidebar
   Daily notes · Project · Team · Person · Meeting · Page
   (opcionais, depois de criados) Service · Roadmap item · Decision · Risk or debt · Radar item
```

**`Home`** — uma Page só com ligações simples (sem queries):

```
Home

Projects           @Project dashboard — sort by Next check, hide Done
Teams              @Atlas · @Beacon · @Cobalt · @Org-wide
Tags               #decision · #risk · #idea
Review             the agenda lives in the Todoist task "Weekly review"
```

Cinco pins (limite: seis). Tudo o resto fica a um clique de um objeto Team, ou a uma pesquisa de distância.

---

## 3. As daily notes: a caixa de entrada de informação

**Template:** um bullet vazio. **Propriedades:** nenhuma. Uma linha não tem campos: recebe uma **menção com `@`** na triage e, se quiseres, uma palavra de tipo escrita na captura (`Decision:`, `Risk:`, `Idea:`).

### A semana de 19–23 de outubro, como capturada

```
Mon Oct 19
- Cobalt: new runner images land Nov 3, expect a flaky week (CI revamp)
- Beacon: warehouse nightly load now takes 3h, was 1h (warehouse)
- Atlas: cutover rehearsal needs a 4h freeze window — ask Cobalt (DB migration)

Tue Oct 20
- Decision: all new services publish to the Event Bus (Event Bus upgrade)
- Atlas: Kubernetes is two minor versions behind
- Idea: weekly 15-min "ask the platform" office hours

Wed Oct 21
- Risk: only one person knows the legacy scheduler setup
- Cobalt: build cache hit rate dropped to 55% (CI revamp)
- Vendor X renewal due Jan 15, pricing +20% (Access review)

Thu Oct 22
- Atlas: on-call handoff doc is outdated, missing DB failover steps
- Beacon: Dev asked to pair with Atlas on warehouse snapshots
- Maybe move the Thursday sync to 9:45?

Fri Oct 23
- Atlas: Core DB error budget 60% burned this month (DB migration)
- Quarterly planning: Cobalt wants CI templates in H1 (CI revamp)
```

Catorze linhas, cinco segundos cada, e **nenhuma menção em nenhuma delas**: nada foi arrumado na captura. É esse o objetivo. Uma linha sem `@` é, por definição, uma linha ainda não triada. No Basic nada as lista por ti: encontras as linhas lendo as daily notes da semana.

### Não há página Weekly

Na sexta, 23 de outubro, abres a tarefa recorrente do Todoist **Weekly review**; a descrição tem a agenda de sete itens. As cinco daily notes da semana (seg 19 – sex 23) ficam a um clique cada na **faixa semanal do calendário**. São cinco cliques em vez de uma lista embebida, e é o custo honesto do plano gratuito.

### Depois da triage: as mesmas linhas, com menções

```
- @Cobalt: new runner images land Nov 3, expect a flaky week (CI revamp)
- @Beacon: warehouse nightly load now takes 3h, was 1h (warehouse)
- @Cobalt: build cache hit rate dropped to 55% (CI revamp)
- Idea: weekly 15-min "ask the platform" office hours @Org-wide  #idea
```

Abrir agora o objeto **Cobalt** Team mostra estas linhas nos seus backlinks, com os blocos à volta como contexto. A última linha leva também a tag `#idea`, por isso a página da tag `idea` a lista. *Por verificar na app:* a forma exata de pôr uma tag num bloco.

### O que mostram os backlinks dos objetos Team (depois da triage, com linhas mais antigas)

| Objeto Team | Linha nos seus backlinks | Escrita em |
|---|---|---|
| **Atlas** | Core DB error budget 60% burned this month (DB migration) | 23 out |
| **Atlas** | Vendor X renewal due Jan 15, pricing +20% (Access review) | 21 out |
| **Atlas** | Core DB failover takes 3–5 min, not the 90 s quoted in the old doc | 13 out |
| **Atlas** | Pager rotation: swap rule — trade by Wednesday noon | 12 out |
| **Beacon** | Warehouse nightly load now takes 3h, was 1h (warehouse) | 19 out |
| **Beacon** | Analytics wants a read replica with 5-minute lag, not 1 hour | 14 out |
| **Beacon** | Dev's contract with the BI vendor ends in March | 13 out |
| **Cobalt** | Runner images land Nov 3, expect a flaky week (CI revamp) | 19 out |
| **Cobalt** | Build cache hit rate dropped to 55% (CI revamp) | 21 out |
| **Cobalt** | Wants CI templates in H1 (CI revamp) | 23 out |
| **Cobalt** | Flaky test list: 14 quarantined, oldest from March | 15 out |
| **Org-wide** | Weekly 15-min "ask the platform" office hours | 20 out |
| **Org-wide** | Offsite: facilities needs headcount by Oct 23 | 12 out |
| **Org-wide** | Finance closes budget requests on Nov 20 | 14 out |

### Linhas velhas: cinco semanas depois, a partir do calendário

Cada linha mantida tem mais uma vista e um de dois destinos: File ou Leave. Abres as daily notes dessa semana a partir do calendário.

**Sexta, 13 de novembro** — a semana de 8–14 de outubro (só existem as notas iniciais, por isso é curta)

| Escrita em | Linha | Destino | O que acontece |
|---|---|---|---|
| 12 out | Atlas: pager rotation — swap rule, trade by Wednesday noon | **File** | Colada na **página da Team Atlas** em *How we work* |
| 12 out | Org-wide: offsite — facilities needs headcount by Oct 23 | **Leave** | Concluído há muito; fica na sua daily note |
| 13 out | Atlas: Core DB failover takes 3–5 min, not the 90 s in the old doc | **File** | Acrescentada, com data, à página **Failover runbook** (Resources) |
| 14 out | Beacon: analytics wants a read replica with 5-minute lag, not 1 hour | **File** | Acrescentada à página do Project **DB migration**, *Context* |
| 14 out | Org-wide: finance closes budget requests Nov 20 | **Leave** | A data vai passar |

**Sexta, 20 de novembro** — a semana de 15–21 de outubro

| Escrita em | Linha | Destino | O que acontece |
|---|---|---|---|
| 15 out | Cobalt: flaky test list, 14 quarantined, oldest from March | **Leave** | Já acompanhada como objeto Risks and Debt (type opcional) |
| 19 out | Beacon: warehouse nightly load now takes 3h, was 1h | **Leave** | Ainda por resolver; continua mencionada em Beacon |
| 20 out | Org-wide: weekly 15-min "ask the platform" office hours | **Leave** | Ideia; a pesquisa trimestral de `Idea:` decide |

Resultado: cerca de três minutos por semana. Não há passo *Archive*: uma daily note antiga já está fora de todas as views.

```
ATLAS — página Team (excerto depois de arrumar)

HOW WE WORK
  · Pager rotation: swap rule — trade by Wednesday noon  (12 out)
```

### Ideas: a página da tag

Abre a página da tag `idea` (linhas marcadas na triage; para as mais antigas, pesquisa `Idea:`):

| Escrita em | Idea | Menciona |
|---|---|---|
| 20 out | Weekly 15-min "ask the platform" office hours | Org-wide |
| 28 set | A "paved road" template repo for new services | Cobalt |
| 11 set | Chaos day once a quarter | Atlas |
| 30 ago | Publish a monthly "state of the platform" one-pager | Org-wide |

Revistas trimestralmente. Cada ideia acaba de uma de duas maneiras: é largada, ou passa a objeto Project. *Por verificar na app:* que a página da tag de um bloco lista as linhas marcadas.

### Encontrar coisas mais tarde

| Lembras-te de… | Pesquisa… | Encontra |
|---|---|---|
| "Algo sobre o tempo de failover" | `failover` | A linha de 13 out, o Failover runbook, a página Core DB |
| "O que disse a Cobalt sobre templates?" | `Cobalt templates` | A linha de 23 out |
| "Tudo sobre aquele projeto" | `migration`, ou abrir o objeto Project **DB migration** e ler os seus backlinks | Linhas, página do Project, entradas de Meeting (pesquisa o Todoist à parte) |
| "Que fornecedor renova em janeiro?" | `renewal` | A linha de 21 out |

As palavras parciais (`renew` → `renewal`) estão **por verificar**: escreve a palavra inteira.

---

## 4. Triage de sexta, passo a passo

Sexta, 23 de outubro, as daily notes desta semana (abertas a partir do calendário), 14 linhas, cinco minutos. Um de cinco destinos para cada linha.

```mermaid
flowchart TD
    N["Uma linha sem menção"] --> Q{"Destino?"}
    Q -->|"Ainda útil como informação"| K["KEEP<br/>acrescentar a menção @"]
    Q -->|"Preciso de fazer algo"| A["ACT<br/>tarefa no Todoist, depois apagar a linha (ou manter)"]
    Q -->|"Pertence dentro de uma página"| F["FILE<br/>mover para debaixo de um título datado"]
    Q -->|"Um tipo de coisa recorrente"| G["GRADUATE<br/>transformar o bloco num objeto"]
    Q -->|"Já sem sentido"| T["TOSS<br/>apagar"]
```

| # | Linha | Destino | Ação tomada |
|---|---|---|---|
| 1 | Cutover rehearsal needs a 4h freeze | **Act** | Todoist: `Ask Cobalt for a 4h deploy freeze before rehearsal (DB migration)`; linha apagada |
| 2 | Warehouse load 3h | **Keep** | `@Beacon` |
| 3 | Runner images Nov 3 | **Keep** | `@Cobalt` |
| 4 | Event Bus decision | **Graduate** | Selecionar o bloco, ação em lote → objeto; um objeto Decision, Status `Accepted` (*por verificar no Basic*) |
| 5 | Kubernetes behind | **Graduate** | Um objeto Risks and Debt, Type `Debt`, impact Medium, effort M |
| 6 | Office hours idea | **Keep** | `@Org-wide` e tag `idea`; a palavra `Idea:` fica |
| 7 | Single point of knowledge | **Graduate** | Um objeto Risks and Debt, Type `Risk`, impact High |
| 8 | Cache hit rate 55% | **Keep** | `@Cobalt` |
| 9 | Vendor X renewal | **Act** | Todoist: `Chase procurement for the Vendor X renewal terms (Access review)`; linha mantida (guarda a data), `@Atlas` |
| 10 | On-call doc outdated | **Act** | Todoist: `Update the on-call handoff doc with DB failover steps` |
| 11 | Dev wants to pair | **Act** | Todoist: `Ask Ana about pairing on warehouse snapshots` |
| 12 | Move sync to 9:45? | **Toss** | Apagada |
| 13 | Error budget 60% burned | **Keep** | `@Atlas` |
| 14 | Cobalt wants CI templates | **Keep** | `@Cobalt` |

```mermaid
flowchart LR
    A["14 linhas"] --> K["7 ficam, mencionadas<br/>2 3 6 8 9 13 14"]
    A --> G["3 graduam<br/>4 5 7"]
    A --> D["4 apagadas<br/>1 10 11 depois das tarefas, 12 descartada"]
    D -.-> T["4 tarefas no Todoist<br/>1 9 10 11"]
```

Resultado: toda a linha mencionada ou removida; 7 linhas mantidas, 3 objetos criados, 4 tarefas. Regra prática: se hesitas mais de cinco segundos numa linha, **Keep** e acrescenta o `@`. Se ainda não criaste os types Decisions ou Risks and Debt (são opcionais), faz Keep da linha com a sua palavra de tipo (`Decision:`, `Risk:`); passa a objeto quando se repetir uma terceira vez.

---

## 5. Teams, People, Meetings

### Teams

| Team | Full name | People | Projects (propriedade nos dois sentidos) | Linhas nos backlinks |
|---|---|---|---|---|
| Atlas | Platform Infrastructure | 2 | DB migration, Event Bus upgrade, Access review, DR test | 6 |
| Beacon | Data Platform | 2 | Event Bus upgrade | 3 |
| Cobalt | Developer Experience | 2 | CI revamp, SLO rollout | 4 |
| Org-wide | Cross-team | 0 | Cost review | 3 |

Abrir um objeto Team mostra as suas pessoas, projetos e reuniões (três **propriedades ligadas nos dois sentidos**, sem queries) e, nos backlinks, todas as linhas e páginas que o mencionam — o hub com o qual tudo se relaciona.

```
ATLAS — objeto Team
Full name: Platform Infrastructure · Also known as: Old SRE team

HOW WE WORK
  · Pager rotation: swap rule — trade by Wednesday noon  (12 out)

Projects      ← propriedade, ligada nos dois sentidos a Project.Team
People        ← propriedade, ligada nos dois sentidos a Person.Team
Meetings      ← propriedade, ligada nos dois sentidos a Meeting.Team
```

Nunca as preenches à mão: definir a Team de um projeto preenche os `Projects` dessa Team. Na Atlas a propriedade Projects tem **quatro** rows: DB migration, Event Bus upgrade, Access review e DR test — uma propriedade não consegue esconder `Done`. **Por verificar na app** (ligação nos dois sentidos no Basic, com várias equipas por projeto).

### People (cada uma com o seu registo de 1:1)

| Name | Team | Role | Last 1:1 | Next 1:1 |
|---|---|---|---|---|
| Ana Reyes | Atlas | Tech Lead | 21 out | 4 nov |
| Ben Okafor | Atlas | SRE | 14 out | 28 out |
| Chloe Martin | Beacon | Engineering Manager | 20 out | 3 nov |
| Dev Patel | Beacon | Data Engineer | 9 out | **26 out (atrasado)** |
| Elena Rossi | Cobalt | Tech Lead | 22 out | 5 nov |
| Farid Haddad | Cobalt | Developer | 16 out | 30 out |

*Last 1:1* e *Next 1:1* lêem-se da página da Person (a sua última secção datada e o seu bloco NEXT); não são propriedades. O objeto Person tem três propriedades: Team, Role e o título.

### Uma página Person (o seu registo de 1:1, nunca recriado)

```
DEV PATEL — Person · Team: Beacon · Role: Data Engineer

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

Os itens em NEXT escrevem-se sempre que te ocorrem. No 1:1, lê de cima; depois, move-os para o LOG com o que ficou decidido. Verifica as regras da tua empresa antes de guardar feedback sobre uma pessoa numa app na cloud.

### Meetings (um objeto por série, a página cresce)

| Title | Kind | Project | Team |
|---|---|---|---|
| Platform weekly sync | Recurring | — | Org-wide |
| Architecture review | Recurring | — | Atlas |
| Monthly reliability review | Recurring | — | Atlas |
| Quarterly planning | Recurring | — | Org-wide |
| Vendor X check-in | On Demand | Access review | Atlas |

Toda a reunião tem uma equipa (`Org-wide` para as duas que envolvem todos), e algumas ligam também a um projeto. As duas ligações são independentes: o *Vendor X check-in* é sobre o projeto `Access review` e pertence à Atlas.

**Uma página Meeting — Monthly reliability review**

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

### O dashboard de Project — filtro Status ≠ Done, ordenado por Next check

| Title | Status | Priority | Next check | Target | Team |
|---|---|---|---|---|---|
| **SLO rollout** | Next | — | **23 out** | Q2 2027 | Atlas, Cobalt |
| DB migration | **Now** | P1 | 30 out | Q1 2027 | Atlas |
| Access review | On Hold | — | 2 nov | Nov 2026 | Atlas |
| CI revamp | **Now** | — | 3 nov | Dez 2026 | Cobalt |
| Event Bus upgrade | Next | — | 6 nov | Q1 2027 | Atlas, Beacon |
| Cost review | Later | — | — | — | Org-wide |

(*DR test* está `Done`, por isso o filtro esconde-o.)

O Capacities não tem coluna ⚠️ nem cor de linha, e no Basic não tem query guardada, por isso **o aviso é a ordem**. Abre o dashboard, esconde `Done`, ordena por *Next check*, e lê para baixo até as datas estarem no futuro. Na segunda, 26 de outubro, isso é exatamente uma linha — *SLO rollout* (a data era 23 de outubro). `Cost review` não tem data e fica numa ponta; está em `Later`, por isso está bem, mas um projeto `Now` nessa posição precisaria de uma tarefa aberta no Todoist. Repara que `Event Bus upgrade`, `SLO rollout` e `Cost review` **não têm tarefa no Todoist**: estão em `Next` ou `Later`, por isso ainda não há nada para fazer. É normal; a revisão semanal resolve a lista.

O filtro e a ordenação aplicam-se de cada vez que abres o dashboard (se o Basic os recorda está *por verificar*). Se alguma vez fizeres upgrade para Pro, o mesmo aspeto passa a ser uma query guardada: *Project · Next check is on or before Yesterday · Status is not Done*.

### Página do Project: Core DB migration (Now · P1)

```
DB MIGRATION      Project · Status: Now · Priority: P1 · Next check: Oct 30
                  Target: Q1 2027 · Team: Atlas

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

### Página do Project: CI pipeline revamp (Now)

```
CI REVAMP        Project · Now · Next check: Nov 3 · Target: Dec 2026 · Team: Cobalt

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

### Página do Project: Access review (On Hold)

```
ACCESS REVIEW         Project · On Hold · Next check: Nov 2 · Team: Atlas

Objective     Quarterly review of who has access to what, evidence for audit.
Why on hold   Waiting for Vendor X's audit report and renewal terms.
Waiting on    Vendor X (audit report) · Procurement (renewal terms)
              → both are `Chase` tasks in Todoist; nothing else open
Resume when   Audit report received
```

Repara como um projeto `On Hold` tem **apenas** tarefas `Chase` no Todoist, e nada que sugira que o trabalho está a andar.

### Página do Project: Event Bus upgrade (Next)

```
EVENT BUS UPGRADE       Project · Next · Next check: Nov 6 · Team: Atlas, Beacon

Objective     Upgrade the Event Bus two minor versions; adopt event contracts.
Context       Decision of Oct 20: new services publish through the bus only.
Plan          1. Event contract template
              2. Compatibility test in staging
              3. Rolling upgrade, one broker at a time
Starts        When DB migration cutover rehearsal #1 is done
```

Abre o objeto Project **DB migration** e olha para os seus backlinks: as linhas em que o mencionaste estão lá, com a sua daily note como contexto.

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

View útil: **Critical e SLO = Missing** → exatamente uma linha (Container Platform). Essa é a tarefa.
View de auditoria: ordenada por *Last edited* ascendente → as mais antigas primeiro (Old Mail Relay, Legacy Scheduler, Container Platform).

### Página de Service: Core DB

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

### Página de Service: Container Platform (SLO em falta)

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

O roadmap nunca se recria por ano; `Year` só se preenche quando é honesto. Uma linha com `Related Project` é o que transforma um plano em trabalho; uma linha sem ele continua a ser uma intenção.

---

## 9. Object types opcionais: Decisions, Risks and Debt, Technology Radar

Cada um destes ganhou o seu lugar ao passar um teste: **três ou mais registos com a mesma forma que quero filtrar.**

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

### Risks and Debt (um object type, Type = Risk / Issue / Debt)

| Name | Type | Impact | Likelihood | Effort | Status | Team | System |
|---|---|---|---|---|---|---|---|
| Single point of knowledge on the legacy scheduler | Risk | High | Medium | — | Open | Atlas | Legacy Job Scheduler |
| Kubernetes is two minor versions behind | Debt | Medium | — | M | Open | Atlas | Container Platform |
| Nightly warehouse load takes 3h and rising | Issue | High | — | — | Mitigating | Beacon | Data Warehouse |
| Flaky integration tests quarantined, never fixed | Debt | Low | — | S | Open | Cobalt | CI Pipeline |
| Deprecated mail relay still referenced by two scripts | Risk | Medium | Low | — | Accepted | Atlas | Old Mail Relay |
| No automated failover tests for the core database | Debt | High | — | L | Open | Atlas | Core DB |

**View extra mensal: Open e High impact** → 3 linhas. Cada uma tem de acabar num de três estados: ter uma próxima ação no Todoist, `Accepted`, ou `Closed`.

| Linha na view | Próxima ação (no Todoist) |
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

O ponto do radar é a última linha: `Hold` significa "não comeces novos usos", mesmo que o Service Catalog ainda diga `Active`.

### Considerados e rejeitados (sem object type)

| Candidato | Porque não | Onde vive em vez disso |
|---|---|---|
| SLOs & Reliability | Menos de ~5 linhas; pertence a um service | Propriedade `SLO` + secção SLO na página do Service |
| KPIs & Metrics | Os números vivem nas ferramentas que os produzem | Uma página: *Metrics I watch* |
| Technical initiatives | Mesma forma que Roadmap → Projects | Linhas do Roadmap ligadas a Projects |
| Incidents / postmortems | O postmortem oficial já existe noutro sítio | Ligação a partir da página do Service |
| Runbooks | Documentos longos e únicos | Páginas em Resources |
| Dependencies / assumptions | Por projeto | Página do Project + uma tarefa `Chase` |

---

## 10. Resources: páginas, não object types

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
· After any bypass: write one line in the Decisions objects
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

As subtarefas decompõem **uma tarefa concreta** com passos distintos. Não são um espelho do plano do projeto (que vive na página do objeto Project).

### O erro mais comum, e a correção

| Errado | Certo | Porquê |
|---|---|---|
| `☐ Core DB migration` (pai) com 20 subtarefas | Plano na página do Project; só os *próximos* passos no Todoist | O plano muda todas as semanas; uma cópia espelhada fica desatualizada |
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
| 10:30 | Corredor: a Chloe diz que um novo batch job mensal começa em março e duplica a carga | **Daily note**: `Beacon: new monthly batch job starts in March, doubles warehouse load (warehouse)` |
| 11:00 | Platform weekly sync | A página da reunião, uma entrada datada |
| 14:15 | Pedem-me para avisar a Beacon sobre o freeze | Todoist: `Mention the freeze window to Team Beacon at the Thursday sync #Work Thu` |
| 17:30 | Fechar o dia: `✓` `→` `✕` | Caderno |

### Terça, 27 out

| Hora | O que acontece | Para onde vai |
|---|---|---|
| 08:45 | Big 3 (ver §12) | Caderno |
| 09:30 | Mensagem à Cobalt sobre o freeze → aceitam 4h | Tarefa do Todoist marcada; página do Project: linha em Decisions acrescentada; é criado um objeto Decision (é a terceira decisão sobre freezes → padrão) |
| 11:00 | A Ana envia os números de replication lag (chase de terça de manhã) | Tarefa marcada; Assumption na página do projeto atualizada |
| 15:00 | Pensamento solto: "should we sunset the mail relay?" | Daily note: `Old Mail Relay: sunset by December?` (uma linha) |

### Quarta, 28 out

| Hora | O que acontece | Para onde vai |
|---|---|---|
| 08:45 | Big 3: verificar rollback, reservar sala, 1:1 com o Ben | Caderno |
| 10:00 | 1:1 com o Ben | A página Person dele (o registo de 1:1): itens de NEXT lidos, entrada acrescentada ao LOG |
| 10:45 | No 1:1, o Ben menciona fadiga de pager | Daily note: `Ben: pages per on-call week trending up, 11 in Sep` |
| 13:00 | Verificar o rollback test: falhou | Todoist: tarefa marcada; nova `Fix rollback test in staging (DB migration)` |

### Quinta, 29 out

| Hora | O que acontece | Para onde vai |
|---|---|---|
| 09:30 | Sync de quinta: mencionar o freeze à Beacon | Tarefa marcada |
| 09:45 | A Beacon pede as datas do freeze por escrito | Todoist: `Send Beacon the freeze dates in writing (DB migration)` |
| 14:00 | Monthly reliability review | Página Meeting: nova entrada datada; ações → Todoist |

### Sexta, 30 out — a revisão semanal (16 min)

Corre a partir da tarefa recorrente `Weekly review`, cuja descrição é a agenda.

| # | Item | O que encontras | O que fazes | Min |
|---|---|---|---|---|
| 1 | **Tasks** | Duas tarefas escorregaram; cerca de 12 em *Due in 7 days*, abaixo da regra prática de ~15 | Passei as duas para segunda | 3 |
| 2 | **Follow-ups** | A Elena ainda não enviou o rascunho do spec dos templates | Mensagem para ela; tarefa → ter 3 nov | 2 |
| 3 | **Projects** | `DB migration`, `CI revamp`: pesquisar o nome → há tarefas ✓. `Access review` (On Hold): dois `Chase` ✓. **⚠️ em `SLO rollout`** (a Next check era 23 out): nada a fazer antes de janeiro → nova data 4 dez. `Event Bus upgrade`: Decision aceite → `Next` → `Now`; primeira tarefa criada, *Next check* 6 nov mantida | Status e datas atualizados | 3 |
| 4 | **New lines** | 9 linhas novas sem menção `@` nas daily notes desta semana | 5 Keep (acrescentar o `@`) · 2 Act · 1 Graduate · 1 Toss | 4 |
| 5 | **Old lines** | As daily notes de há cinco semanas estão vazias: o sistema só tem cinco semanas | Nada a fazer (a primeira fatia chega a 13 nov) | 0 |
| 6 | **Next week** | O calendário está cheio na quarta e na quinta | Reservar terça 14:00–14:45 como bloco de foco para o cutover runbook | 3 |
| 7 | **Close** | Um post-it com o nome de um fornecedor | Para a daily note de hoje | 1 |
| | | | **Total** | **16** |

**Uma semana má** (sexta 6 nov; uma escalada de cliente levou a quarta e a quinta)

| # | Item | O que fazes | Min |
|---|---|---|---|
| 1 | **Tasks** | 19 tarefas, acima da regra prática de ~15 → empurrar quatro de pouco valor para a semana seguinte | 3 |
| 2 | **Follow-ups** | Enviar o único lembrete devido | 2 |
| 3–7 | Todo o resto | **Saltado de propósito.** 11 linhas sem menção, abaixo do limiar de ~30 | 0 |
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
    New lines                 :15:08, 4m
    Next week + close         :15:12, 4m
```

---

## 14. Onde vive cada facto

O mesmo acontecimento real, no único sítio a que pertence.

| Facto | Vive em | Não em |
|---|---|---|
| "Cobalt agreed to a 4h freeze" | **Decisions** (o registo), página do Project (uma menção numa linha) | Todoist (a tarefa é marcada e desaparece) |
| "I must tell Beacon about it" | **Todoist** | A daily note |
| "Vendor X renewal is Jan 15" | **Daily note** (uma linha, a mencionar Atlas) | Título do Todoist (é informação, não uma ação) |
| "Chase Vendor X for the audit report" | **Todoist** | A daily note |
| "Core DB SLO is 99.95%" | Página do **Service Catalog** | Página Metrics (guarda *leituras*, não definições) |
| "Error budget 40% left" | **Ferramenta de observabilidade** (a fonte); página Metrics (um instantâneo) | Página do Service |
| "Kubernetes is behind" | **Risks and Debt** | Prosa da página do Service |
| "Today's three priorities" | **Caderno** | Todoist (as tarefas vivem lá; a lista curta é em papel) |

---

## 15. Montar o essencial em cerca de 40 minutos

A ordem importa: cada passo usa o anterior.

| Passo | Tempo | O que fazes |
|---|---|---|
| 1 | 5 min | **Space.** Criar o space no plano gratuito Basic; instalar as apps de telemóvel e desktop. Nada para comprar |
| 2 | 5 min | **Type Team** e objetos: Atlas, Beacon, Cobalt e **Org-wide** (propriedades: Full name, Also known as) |
| 3 | 5 min | **Template da daily note** (um bullet vazio) e **caminhos de captura**: Android: toque longo no separador Calendar; experimentar os widgets Daily Note / Quick Capture (plano por confirmar); iPhone: widgets ou App Shortcuts, ou a share sheet |
| 4 | 5 min | **Todoist**: dois contentores, três filtros guardados (`overdue \| today`, `due before: in 7 days`, `search: Chase`) |
| 5 | 5 min | **Type Project** (Status, Priority, Next check, Target, Team), e o template de página (Objective / Context / Assumptions / Plan / Decisions / Links) |
| 6 | 5 min | Types **Person** e **Meeting**; em Project, Person e Meeting, passar a propriedade Team a **ligada nos dois sentidos** com `Projects`, `People`, `Meetings` em Team |
| 7 | 5 min | **Home** (uma página de ligações simples) e os pins (seis, no máximo) |
| 8 | 5 min | A tarefa recorrente do Todoist **`Weekly review`** a uma hora fixa, com a agenda da Parte 10 do guia completo colada na descrição, mais um bloco de calendário de 30+ min para a tua coisa mais importante |
| — | mais tarde | **Object types opcionais** (Service Catalog, Roadmap, Decisions, Risks and Debt, Radar…) **só** quando o teste da Parte 9 o indicar. As secções 7–9 mostram como ficam; nenhum é obrigatório |

---

## 16. Health checks

Corre isto dentro da revisão semanal (itens 1–5) ou sempre que algo pareça estranho. Cada um demora menos de um minuto.

| Check | Como | Saudável | Correção quando não |
|---|---|---|---|
| Linhas sem menção | Ler as daily notes desta semana a partir do calendário: qualquer linha sem `@` | Nenhuma depois de sexta | Triage (Keep em caso de dúvida) |
| Follow-ups parados | Filtro do Todoist `search: Chase` e `overdue` | Nenhum atrasado | Mensagem, reagendar ou largar |
| Tarefas órfãs | Pesquisar `#Work` por tarefas que claramente pertencem a um projeto mas não têm o seu nome | Nenhuma | Acrescentar o nome do projeto |
| Projetos sem vigia | Cada projeto `Now` no dashboard de Project, incluindo os de data vazia | Uma tarefa aberta (pesquisar o nome no Todoist) **ou** uma *Next check* futura | Criar a próxima tarefa, definir uma data, ou passar a `On Hold` |
| Avisos | Dashboard de Project, `Done` escondido, ordenado por *Next check* | Nenhuma data no passado | Nova data, limpar, ou `On Hold` / `Done` |
| Objetos sem team | Um filtro de dashboard em cada type: Team is empty | 0 linhas | Acrescentar a team, ou `Org-wide` |
| Services desatualizados | Dashboard do Service Catalog ordenado por *Last edited*, mais antigo primeiro | O mais antigo com menos de ~6 meses | Rever ou passar a `Deprecated` |
| Riscos altos abertos | Risks and Debt: open e high impact | Cada um tem uma ação, `Accepted` ou `Closed` | Decidir |
| Lacunas de SLO | Service Catalog: Critical e SLO = Missing | 0 linhas | Redigir o SLO |
| Pins | Contá-los | 6 ou menos | Tirar o menos clicado |

Quando algo falha duas vezes seguidas, não acrescentes estrutura. Tira alguma coisa.
