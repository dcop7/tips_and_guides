# Example Workspace — o sistema inteiro, preenchido com dados fictícios (edição Obsidian)

Complemento de `personal-productivity-system-obsidian.pt-PT.md`. Lê-se como uma pasta de capturas de ecrã: cada ecrã do sistema, preenchido, para uma empresa fictícia (**Acme**, três equipas de plataforma, cerca de vinte engenheiros). Nada aqui é real. Nomes, números e datas são inventados.

Texto em pt-PT; nomes de record types, propriedades, views, pastas e tags em inglês, como nas outras edições. Os exemplos de linhas capturadas, títulos de tarefas e queries do Todoist ficam em inglês, tal como os escreverias no dia a dia.

**"Hoje" é segunda-feira, 26 de outubro de 2026.** As daily notes cobrem 12 a 23 de outubro; o Todoist mostra o estado de segunda de manhã; as últimas secções percorrem a semana completa.

**O que é essencial e o que é só amostra**

| | Record types | Neste ficheiro |
|---|---|---|
| **Core: sempre** | Linhas das daily notes · Projects · Teams · People · 1:1s · Meetings | Secções 3–6 |
| **Opcionais: só quando necessário** | Service Catalog · Roadmap · Decisions · Risks and Debt · Technology Radar | As secções 7–9 são amostras das estruturas da Parte 9 do documento completo. Salta-as até surgir uma necessidade real |
| **Notas, não record types** | Metrics I watch · runbooks · regras da casa | Secção 10 |

## Contents

1. [Elenco e vocabulário](#1-elenco-e-vocabulário)
2. [O vault](#2-o-vault)
3. [As daily notes: a caixa de entrada de informação](#3-as-daily-notes-a-caixa-de-entrada-de-informação)
4. [Triage de sexta, passo a passo](#4-triage-de-sexta-passo-a-passo)
5. [Teams, People, Meetings](#5-teams-people-meetings)
6. [Projects e notas de projeto](#6-projects-e-notas-de-projeto)
7. [Service Catalog (opcional)](#7-service-catalog-opcional)
8. [Roadmap (opcional)](#8-roadmap-opcional)
9. [Record types opcionais: Decisions, Risks and Debt, Technology Radar](#9-record-types-opcionais-decisions-risks-and-debt-technology-radar)
10. [Resources: notas, não record types](#10-resources-notas-não-record-types)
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
| **Org-wide** | Cross-team | — | O que não pertence a uma só equipa (a mesma nota em todos os record types) |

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
| **Project name** | O nome do próprio projeto, como o dirias, entre parênteses no fim de um título ou de uma linha. Sem código para decorar. No vault é o nome de ficheiro da nota do projeto | `(DB migration)` |
| **Chase** | Verbo para "estou à espera de alguém" | `Chase Ana for replication lag numbers (DB migration)` |
| **Graduate** | Tirar uma linha de uma daily note para a sua própria nota, a partir de um template | Linha → uma nota Decision |

---

## 2. O vault

```
Vault/
├── Home.md
├── Daily/         2026-10-12.md … 2026-10-26.md
├── Weekly/        2026-10-23.md
├── Projects/      DB migration.md · CI revamp.md · Event Bus upgrade.md
│                  SLO rollout.md · Cost review.md · Access review.md · DR test.md
├── Areas/
│   ├── Teams/     Atlas.md · Beacon.md · Cobalt.md · Org-wide.md
│   ├── People/    Ana Reyes.md · Ben Okafor.md · Chloe Martin.md …
│   ├── 1-1s/      1-1 Ana.md · 1-1 Ben.md · 1-1 Dev.md …
│   ├── Meetings/  Platform weekly sync.md · Monthly reliability review.md …
│   └── Technology/ Core DB.md · Container Platform.md …   (types opcionais)
├── Resources/     Failover runbook.md · Metrics I watch.md · House rules for deploy freezes.md
├── Archive/       2025/
├── _Templates/    Daily · Weekly · Project · Team · Person · 1-1 · Meeting
└── _Bases/        Projects.base · Team view.base · Health.base
```

```
🔖 Bookmarks (5)
   Home
   Today
   Projects.base
   Weekly (latest)
   Atlas
```

**`Home.md`** — a única página aberta todos os dias:

```
# Home

## Needs a look
![[Projects.base#Needs a look]]

## Teams
[[Atlas]] · [[Beacon]] · [[Cobalt]] · [[Org-wide]]
```

Num dia bom, o embed *Needs a look* está vazio. Cinco bookmarks (limite: seis). Tudo o resto fica a um clique de uma nota de equipa, ou a uma pesquisa de distância.

---

## 3. As daily notes: a caixa de entrada de informação

**Template `_Templates/Daily`:** um bullet vazio. **Propriedades:** nenhuma. Uma linha não tem campos: recebe um **link** na triage e, se quiseres, uma `#tag` escrita na captura.

### A semana de 19–23 de outubro, como capturada

```
2026-10-19 (Mon)
- Cobalt: new runner images land Nov 3, expect a flaky week (CI revamp) #process
- Beacon: warehouse nightly load now takes 3h, was 1h (warehouse) #system
- Atlas: cutover rehearsal needs a 4h freeze window — ask Cobalt (DB migration)

2026-10-20 (Tue)
- Decision: all new services publish to the Event Bus (Event Bus upgrade) #decision
- Atlas: Kubernetes is two minor versions behind #debt
- Idea: weekly 15-min "ask the platform" office hours #idea

2026-10-21 (Wed)
- Risk: only one person knows the legacy scheduler setup #risk
- Cobalt: build cache hit rate dropped to 55% (CI revamp) #metric
- Vendor X renewal due Jan 15, pricing +20% (Access review) #vendor

2026-10-22 (Thu)
- Atlas: on-call handoff doc is outdated, missing DB failover steps #process
- Beacon: Dev asked to pair with Atlas on warehouse snapshots
- Maybe move the Thursday sync to 9:45?

2026-10-23 (Fri)
- Atlas: Core DB error budget 60% burned this month (DB migration) #metric
- Quarterly planning: Cobalt wants CI templates in H1 (CI revamp) #planning
```

Catorze linhas, cinco segundos cada, e **nenhum link em nenhuma delas**: nada foi arrumado na captura. É esse o objetivo. Uma linha sem `[[link]]` é, por definição, uma linha ainda não triada.

### A nota Weekly, sexta 23 de outubro

Criada a partir do template com o Templater. Embebe as sete daily notes que acabaste de ver (para que a inbox fique numa só página), mais sete de há cinco semanas (vazias esta semana, o sistema é novo) e a view *Projects*:

```
# Weekly review — 2026-10-23

## This week's lines
![[2026-10-23]]  ![[2026-10-22]]  ![[2026-10-21]]  ![[2026-10-20]]  ![[2026-10-19]]  …

## Five weeks ago
![[2026-09-23]] … ![[2026-09-17]]      (no notes yet)

## Projects
![[Projects.base#Active]]
```

### Depois da triage: as mesmas linhas, ligadas

```
- [[Cobalt]]: new runner images land Nov 3, expect a flaky week (CI revamp) #process
- [[Beacon]]: warehouse nightly load now takes 3h, was 1h (warehouse) #system
- [[Cobalt]]: build cache hit rate dropped to 55% (CI revamp) #metric
- Idea: weekly 15-min "ask the platform" office hours #idea [[Org-wide]]
```

Abrir agora a nota **Cobalt** e o seu painel de **Backlinks** mostra estas linhas em *Linked mentions*, com a sua daily note como contexto. Antes da triage as mesmas linhas estavam em *Unlinked mentions*, cada uma com um botão **Link**.

### O que mostram as notas de equipa (depois da triage, com linhas mais antigas)

| Nota de equipa | Linha ligada | Tag | Escrita em |
|---|---|---|---|
| **Atlas** | Core DB error budget 60% burned this month (DB migration) | `#metric` | 23 out |
| **Atlas** | Vendor X renewal due Jan 15, pricing +20% (Access review) | `#vendor` | 21 out |
| **Atlas** | Core DB failover takes 3–5 min, not the 90 s quoted in the old doc | `#system` | 13 out |
| **Atlas** | Pager rotation: swap rule — trade by Wednesday noon | `#process` | 12 out |
| **Beacon** | Warehouse nightly load now takes 3h, was 1h (warehouse) | `#system` | 19 out |
| **Beacon** | Analytics wants a read replica with 5-minute lag, not 1 hour | `#system` | 14 out |
| **Beacon** | Dev's contract with the BI vendor ends in March | `#vendor` | 13 out |
| **Cobalt** | Runner images land Nov 3, expect a flaky week (CI revamp) | `#process` | 19 out |
| **Cobalt** | Build cache hit rate dropped to 55% (CI revamp) | `#metric` | 21 out |
| **Cobalt** | Wants CI templates in H1 (CI revamp) | `#planning` | 23 out |
| **Cobalt** | Flaky test list: 14 quarantined, oldest from March | `#debt` | 15 out |
| **Org-wide** | Weekly 15-min "ask the platform" office hours | `#idea` | 20 out |
| **Org-wide** | Offsite: facilities needs headcount by Oct 23 | `#planning` | 12 out |
| **Org-wide** | Finance closes budget requests on Nov 20 | `#planning` | 14 out |

### Linhas velhas: *Five weeks ago*, a segunda secção da nota Weekly

A secção embebe sete daily notes (dias 30–36 antes da revisão). Cada linha ligada tem mais uma vista e um de dois destinos: File ou Leave.

**Sexta, 13 de novembro** — a fatia é 8–14 de outubro (só existem as notas iniciais, por isso é curta)

| Escrita em | Linha | Destino | O que acontece |
|---|---|---|---|
| 12 out | Atlas: pager rotation — swap rule, trade by Wednesday noon | **File** | Movida para a **nota da equipa Atlas** em *How we work* |
| 12 out | Org-wide: offsite — facilities needs headcount by Oct 23 | **Leave** | Concluído há muito; fica na sua daily note, fora de todas as views |
| 13 out | Atlas: Core DB failover takes 3–5 min, not the 90 s in the old doc | **File** | Acrescentada, com data, ao **Failover runbook** (Resources) |
| 14 out | Beacon: analytics wants a read replica with 5-minute lag, not 1 hour | **File** | Acrescentada à nota **DB migration**, *Context* |
| 14 out | Org-wide: finance closes budget requests Nov 20 | **Leave** | A data vai passar; nada a mover |

**Sexta, 20 de novembro** — a fatia é 15–21 de outubro

| Escrita em | Linha | Destino | O que acontece |
|---|---|---|---|
| 15 out | Cobalt: flaky test list, 14 quarantined, oldest from March | **Leave** | Já acompanhada como nota Risks and Debt (record type opcional) |
| 19 out | Beacon: warehouse nightly load now takes 3h, was 1h | **Leave** | Ainda por resolver; continua ligada a Beacon |
| 20 out | Org-wide: weekly 15-min "ask the platform" office hours | **Leave** | Ideia; a pesquisa trimestral de `#idea` decide |

Resultado: cerca de três minutos por semana. Não há passo *Archive*: uma daily note antiga já está fora de todas as views, por isso *Leave* não custa nada, e nenhuma destas linhas teve de ser guardada "por via das dúvidas".

```
ATLAS — nota de equipa (excerto depois de arrumar)

HOW WE WORK
  · Pager rotation: swap rule — trade by Wednesday noon  (12 out)
```

### Ideas: uma pesquisa, não uma view

Pesquisa `tag:#idea`:

| Escrita em | Idea | Ligada a |
|---|---|---|
| 20 out | Weekly 15-min "ask the platform" office hours | Org-wide |
| 28 set | A "paved road" template repo for new services | Cobalt |
| 11 set | Chaos day once a quarter | Atlas |
| 30 ago | Publish a monthly "state of the platform" one-pager | Org-wide |

Revistas trimestralmente. Cada ideia acaba de uma de duas maneiras: é largada, ou passa a nota de projeto.

### Encontrar coisas mais tarde

| Lembras-te de… | Pesquisa… | Encontra |
|---|---|---|
| "Algo sobre o tempo de failover" | `failover` | A linha de 13 out, o Failover runbook, a nota Core DB |
| "O que disse a Cobalt sobre templates?" | `line:(cobalt templates)` | A linha de 23 out |
| "Tudo sobre aquele projeto" | `migration`, ou abrir a nota **DB migration** e ler os seus Backlinks | Linhas, nota do projeto, entradas de reunião (pesquisa o Todoist à parte) |
| "Que fornecedor renova em janeiro?" | `renewal` | A linha de 21 out |

**Se as palavras parciais encontram** (`renew` → `renewal`) está por verificar: escreve a palavra inteira. É por isso que as linhas se escrevem com palavras completas (`warehouse`, `replication`), não com abreviaturas.

---

## 4. Triage de sexta, passo a passo

Sexta, 23 de outubro, a nota Weekly, 14 linhas, cinco minutos. Um de cinco destinos para cada linha.

```mermaid
flowchart TD
    N["Uma linha sem link"] --> Q{"Destino?"}
    Q -->|"Ainda útil como informação"| K["KEEP<br/>carregar em Link na nota da equipa"]
    Q -->|"Preciso de fazer algo"| A["ACT<br/>tarefa no Todoist, depois apagar a linha (ou manter)"]
    Q -->|"Pertence dentro de uma página"| F["FILE<br/>mover para debaixo de um título datado"]
    Q -->|"Um tipo de coisa recorrente"| G["GRADUATE<br/>extrair para uma nota a partir de um template"]
    Q -->|"Já sem sentido"| T["TOSS<br/>apagar"]
```

| # | Linha | Destino | Ação tomada |
|---|---|---|---|
| 1 | Cutover rehearsal needs a 4h freeze | **Act** | Todoist: `Ask Cobalt for a 4h deploy freeze before rehearsal (DB migration)`; linha apagada |
| 2 | Warehouse load 3h | **Keep** | Link na nota **Beacon** |
| 3 | Runner images Nov 3 | **Keep** | Link na nota **Cobalt** |
| 4 | Event Bus decision | **Graduate** | *Extract current selection* → uma nota Decision, `status: Accepted` |
| 5 | Kubernetes behind | **Graduate** | Uma nota Risks and Debt, `type: debt`, impact Medium, effort M |
| 6 | Office hours idea | **Keep** | `[[Org-wide]]` acrescentado, `#idea` fica |
| 7 | Single point of knowledge | **Graduate** | Uma nota Risks and Debt, `type: risk`, impact High |
| 8 | Cache hit rate 55% | **Keep** | Link na nota **Cobalt** |
| 9 | Vendor X renewal | **Act** | Todoist: `Chase procurement for the Vendor X renewal terms (Access review)`; linha mantida (guarda a data), Link em **Atlas** |
| 10 | On-call doc outdated | **Act** | Todoist: `Update the on-call handoff doc with DB failover steps` |
| 11 | Dev wants to pair | **Act** | Todoist: `Ask Ana about pairing on warehouse snapshots` |
| 12 | Move sync to 9:45? | **Toss** | Apagada |
| 13 | Error budget 60% burned | **Keep** | Link na nota **Atlas** |
| 14 | Cobalt wants CI templates | **Keep** | Link na nota **Cobalt** |

```mermaid
flowchart LR
    A["14 linhas"] --> K["7 ficam, ligadas<br/>2 3 6 8 9 13 14"]
    A --> G["3 graduam<br/>4 5 7"]
    A --> D["4 apagadas<br/>1 10 11 depois das tarefas, 12 descartada"]
    D -.-> T["4 tarefas no Todoist<br/>1 9 10 11"]
```

Resultado: não sobram linhas sem link; 7 linhas ligadas, 3 notas criadas, 4 tarefas. Regra prática: se hesitas mais de cinco segundos numa linha, **Keep** e carrega em Link. Se ainda não criaste os record types Decisions ou Risks and Debt (são opcionais), faz Keep da linha e acrescenta `#decision` ou `#risk`; passa a nota quando se repetir uma terceira vez.

---

## 5. Teams, People, Meetings

### Teams

| Nota | Full name | People | Projects | Linhas ligadas |
|---|---|---|---|---|
| Atlas | Platform Infrastructure | 2 | DB migration, Event Bus upgrade, Access review, DR test | 6 |
| Beacon | Data Platform | 2 | Event Bus upgrade | 3 |
| Cobalt | Developer Experience | 2 | CI revamp, SLO rollout | 4 |
| Org-wide | Cross-team | 0 | Cost review | 3 |

Abrir uma nota de equipa mostra as suas pessoas, projetos e reuniões (os três embeds abaixo) e, no painel de Backlinks, todas as linhas e páginas que lhe ligam — o hub com o qual tudo se relaciona.

```
ATLAS — Areas/Teams/Atlas.md
---
type: team
full_name: Platform Infrastructure
aka: Old SRE team
aliases: [Old SRE team]
---

HOW WE WORK
  · Pager rotation: swap rule — trade by Wednesday noon  (12 out)

## Projects
![[Team view.base#Projects]]
## People
![[Team view.base#People]]
## Meetings
![[Team view.base#Meetings]]
```

`Team view.base` filtra por `team.contains(this)`, por isso as mesmas três linhas servem em todas as notas de equipa. O embed *Projects* na Atlas lista quatro linhas: DB migration, Event Bus upgrade, Access review (DR test está `Done`, por isso é filtrado). **Por verificar na app**; ver a checklist do guia completo.

### People

| Name | Team | Role | Last 1:1 | Next 1:1 |
|---|---|---|---|---|
| Ana Reyes | Atlas | Tech Lead | 21 out | 4 nov |
| Ben Okafor | Atlas | SRE | 14 out | 28 out |
| Chloe Martin | Beacon | Engineering Manager | 20 out | 3 nov |
| Dev Patel | Beacon | Data Engineer | 9 out | **26 out (atrasado)** |
| Elena Rossi | Cobalt | Tech Lead | 22 out | 5 nov |
| Farid Haddad | Cobalt | Developer | 16 out | 30 out |

*Last 1:1* e *Next 1:1* lêem-se da nota do 1:1 (a sua última secção datada e o bloco NEXT). Nada se introduz na nota da pessoa; a view `People` da base mostra o `role`, e o `file.mtime` da nota do 1:1 é um "última vez tocada" grátis.

### Uma nota de 1:1 (uma por pessoa, nunca recriada)

```
1-1 Dev.md
---
type: one-on-one
person: "[[Dev Patel]]"
team: ["[[Beacon]]"]
---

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

### Meetings (uma nota por série, cresce)

| Name | `meeting_type` | `project` | `team` |
|---|---|---|---|
| Platform weekly sync | Recurring | — | `[[Org-wide]]` |
| Architecture review | Recurring | — | `[[Atlas]]` |
| Monthly reliability review | Recurring | — | `[[Atlas]]` |
| Quarterly planning | Recurring | — | `[[Org-wide]]` |
| Vendor X check-in | On Demand | `[[Access review]]` | `[[Atlas]]` |

Toda a reunião tem uma equipa (`Org-wide` para as duas que envolvem todos), e algumas ligam também a um projeto. As duas ligações são independentes: o *Vendor X check-in* é sobre o projeto `Access review` e pertence à Atlas.

**Uma nota de reunião — Monthly reliability review**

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

## 6. Projects e notas de projeto

### `Projects.base` — view *Active*, agrupada por Check

O Bases não tem cor de linha, por isso o aviso é uma **faixa**: a view agrupa pela fórmula `Check`, descendente, o que põe o grupo ⚠️ no topo.

| Grupo | Name | Check | status | priority | next_check | target | team |
|---|---|---|---|---|---|---|---|
| **⚠️** | SLO rollout | ⚠️ | Next | — | **23 out** | Q2 2027 | Atlas, Cobalt |
| **(vazio)** | DB migration | | **Now** | P1 | 30 out | Q1 2027 | Atlas |
| | CI revamp | | **Now** | — | 3 nov | Dez 2026 | Cobalt |
| | Event Bus upgrade | | Next | — | 6 nov | Q1 2027 | Atlas, Beacon |
| | Access review | | On Hold | — | 2 nov | Nov 2026 | Atlas |
| | Cost review | | Later | — | — | — | Org-wide |

(*DR test* está `Done`, por isso a view *Active* esconde-o; está na view *Done*.)

Na segunda, 26 de outubro, só o *SLO rollout* mostra ⚠️ (a data era 23 de outubro). A view *Needs a look* mostra exatamente essa linha, e o embed `Needs a look` em `Home` e na nota Weekly também. Repara que `Event Bus upgrade`, `SLO rollout` e `Cost review` **não têm tarefa no Todoist**: estão em `Next` ou `Later`, por isso ainda não há nada para fazer. É normal; a base Projects guarda-os, e a revisão semanal resolve o ⚠️.

Views: **Active** (`status != "Done"`, agrupada por Check) · **Needs a look** · **Done** (um registo contínuo).

`Projects.base`, tal como guardada:

```yaml
filters:
  and:
    - 'type == "project"'
formulas:
  Check: 'if(next_check && next_check < today() && status != "Done", "⚠️", "")'
properties:
  formula.Check:
    displayName: Check
views:
  - type: table
    name: Active
    filters:
      and:
        - 'status != "Done"'
    groupBy:
      property: formula.Check
      direction: DESC
    order: [file.name, formula.Check, status, priority, next_check, target, team]
  - type: table
    name: Needs a look
    filters:
      and:
        - 'next_check && next_check < today() && status != "Done"'
    order: [file.name, status, next_check]
  - type: table
    name: Done
    filters:
      and:
        - 'status == "Done"'
    order: [file.name, target, team]
```

### Nota de projeto: Core DB migration (Now · P1)

```
Projects/DB migration.md
---
type: project
status: Now
priority: P1
next_check: 2026-10-30
target: Q1 2027
team: ["[[Atlas]]"]
---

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
Document      → [[Cutover runbook]] (sub-note)
```

### Nota de projeto: CI pipeline revamp (Now)

```
Projects/CI revamp.md      status: Now · team: ["[[Cobalt]]"] · next_check: 2026-11-03 · target: Dec 2026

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

### Nota de projeto: Access review (On Hold)

```
Projects/Access review.md      status: On Hold · team: ["[[Atlas]]"] · next_check: 2026-11-02

Objective     Quarterly review of who has access to what, evidence for audit.
Why on hold   Waiting for Vendor X's audit report and renewal terms.
Waiting on    Vendor X (audit report) · Procurement (renewal terms)
              → both are `Chase` tasks in Todoist; nothing else open
Resume when   Audit report received
```

Repara como um projeto `On Hold` tem **apenas** tarefas `Chase` no Todoist, e nada que sugira que o trabalho está a andar.

### Nota de projeto: Event Bus upgrade (Next)

```
Projects/Event Bus upgrade.md      status: Next · team: ["[[Atlas]]", "[[Beacon]]"] · next_check: 2026-11-06

Objective     Upgrade the Event Bus two minor versions; adopt event contracts.
Context       Decision of Oct 20: new services publish through the bus only.
Plan          1. Event contract template
              2. Compatibility test in staging
              3. Rolling upgrade, one broker at a time
Starts        When DB migration cutover rehearsal #1 is done
```

Abre a nota **DB migration** e olha para o seu painel de Backlinks: as *Linked mentions* guardam as linhas que lhe ligaste; as *Unlinked mentions* guardam qualquer linha que escreveu "DB migration" como texto simples e ainda não foi ligada. É a forma nativa do Obsidian de responder a "o que sei sobre este projeto?", sem nenhum campo extra.

---

## 7. Service Catalog (opcional)

| Name | Team | Category | Criticality | Status | SLO | Modified |
|---|---|---|---|---|---|---|
| Core DB (PostgreSQL) | Atlas | Database | 🔴 Critical | Active | Defined | 23 out |
| Event Bus (Kafka) | Atlas | Messaging | 🔴 Critical | Active | Defined | 20 out |
| Container Platform (Kubernetes) | Atlas | Infra/Platform | 🔴 Critical | Active | **Missing** | 2 set |
| CI Pipeline (GitLab CI) | Cobalt | CI/CD | 🟠 Important | Active | Missing | 21 out |
| Data Warehouse | Beacon | Database | 🟠 Important | Active | Missing | 22 out |
| Legacy Job Scheduler | Atlas | Infra/Platform | 🟠 Important | Legacy | n/a | 14 ago |
| Old Mail Relay | Atlas | Infra/Platform | 🟢 Low | Deprecated | n/a | 3 jun |

View útil: **Critical e SLO = Missing** → exatamente uma linha (Container Platform). Essa é a tarefa.
View de auditoria: ordenada por data de modificação (`file.mtime`) ascendente → as mais antigas primeiro (Old Mail Relay, Legacy Scheduler, Container Platform).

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

## 9. Record types opcionais: Decisions, Risks and Debt, Technology Radar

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

### Risks and Debt (um record type, `type` = Risk / Issue / Debt)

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

### Considerados e rejeitados (sem record type)

| Candidato | Porque não | Onde vive em vez disso |
|---|---|---|
| SLOs & Reliability | Menos de ~5 linhas; pertence a um service | Propriedade `SLO` + secção SLO na página do Service |
| KPIs & Metrics | Os números vivem nas ferramentas que os produzem | Uma página: *Metrics I watch* |
| Technical initiatives | Mesma forma que Roadmap → Projects | Linhas do Roadmap ligadas a Projects |
| Incidents / postmortems | O postmortem oficial já existe noutro sítio | Ligação a partir da página do Service |
| Runbooks | Documentos longos e únicos | Páginas em Resources |
| Dependencies / assumptions | Por projeto | Página do projeto + uma tarefa `Chase` |

---

## 10. Resources: notas, não record types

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
· After any bypass: write one line in the Decisions notes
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

As subtarefas decompõem **uma tarefa concreta** com passos distintos. Não são um espelho do plano do projeto (que vive na nota do projeto).

### O erro mais comum, e a correção

| Errado | Certo | Porquê |
|---|---|---|
| `☐ Core DB migration` (pai) com 20 subtarefas | Plano na nota do projeto; só os *próximos* passos no Todoist | O plano muda todas as semanas; uma cópia espelhada fica desatualizada |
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
| 10:30 | Corredor: a Chloe diz que um novo batch job mensal começa em março e duplica a carga | **Daily note**: `- Beacon: new monthly batch job starts in March, doubles warehouse load (warehouse)` |
| 11:00 | Platform weekly sync | A página da reunião, uma entrada datada |
| 14:15 | Pedem-me para avisar a Beacon sobre o freeze | Todoist: `Mention the freeze window to Team Beacon at the Thursday sync #Work Thu` |
| 17:30 | Fechar o dia: `✓` `→` `✕` | Caderno |

### Terça, 27 out

| Hora | O que acontece | Para onde vai |
|---|---|---|
| 08:45 | Big 3 (ver §12) | Caderno |
| 09:30 | Mensagem à Cobalt sobre o freeze → aceitam 4h | Tarefa do Todoist marcada; nota do Project: linha em Decisions acrescentada; é criada uma nota Decision (é a terceira decisão sobre freezes → padrão) |
| 11:00 | A Ana envia os números de replication lag (chase de terça de manhã) | Tarefa marcada; Assumption na página do projeto atualizada |
| 15:00 | Pensamento solto: "should we sunset the mail relay?" | Daily note: `- Old Mail Relay: sunset by December?` (uma linha) |

### Quarta, 28 out

| Hora | O que acontece | Para onde vai |
|---|---|---|
| 08:45 | Big 3: verificar rollback, reservar sala, 1:1 com o Ben | Caderno |
| 10:00 | 1:1 com o Ben | A nota de 1:1 dele: itens de NEXT lidos, entrada acrescentada ao LOG |
| 10:45 | No 1:1, o Ben menciona fadiga de pager | Daily note: `- Ben: pages per on-call week trending up, 11 in Sep #metric` |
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
| 4 | **New lines** | 9 linhas novas sem link em *This week's lines* da nota Weekly | 5 Keep (carregar em Link) · 2 Act · 1 Graduate · 1 Toss | 4 |
| 5 | **Old lines** | *Five weeks ago* mostra embeds vazios: o sistema só tem cinco semanas, por isso nenhuma daily note tem ainda 30 dias | Nada a fazer (a primeira fatia chega a 13 nov) | 0 |
| 6 | **Next week** | O calendário está cheio na quarta e na quinta | Reservar terça 14:00–14:45 como bloco de foco para o cutover runbook | 3 |
| 7 | **Close** | Um post-it com o nome de um fornecedor | Para a daily note de hoje | 1 |
| | | | **Total** | **16** |

**Uma semana má** (sexta 6 nov; uma escalada de cliente levou a quarta e a quinta)

| # | Item | O que fazes | Min |
|---|---|---|---|
| 1 | **Tasks** | 19 tarefas, acima da regra prática de ~15 → empurrar quatro de pouco valor para a semana seguinte | 3 |
| 2 | **Follow-ups** | Enviar o único lembrete devido | 2 |
| 3–7 | Todo o resto | **Saltado de propósito.** 11 linhas sem link, abaixo do limiar de ~30 | 0 |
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
| "Cobalt agreed to a 4h freeze" | **Decisions** (o registo), página do projeto (uma menção numa linha) | Todoist (a tarefa é marcada e desaparece) |
| "I must tell Beacon about it" | **Todoist** | A daily note |
| "Vendor X renewal is Jan 15" | **Daily note** (uma linha, ligada a Atlas) | Título do Todoist (é informação, não uma ação) |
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
| 1 | 5 min | **Instalar e configurar o vault.** No Android escolhe o armazenamento do dispositivo, não o da app. Ativa os plugins core (Daily notes, Templates, Bases, Properties, Backlinks, Search, Quick switcher, Bookmarks, Note composer). Instala o **Templater**. Daily notes: pasta `Daily`, formato `YYYY-MM-DD`, template `_Templates/Daily` (um bullet vazio) |
| 2 | 5 min | **Notas de Team**: Atlas, Beacon, Cobalt e **Org-wide** (`type: team`, `full_name`). Cria `_Bases/Team view.base` e põe os três embeds no template `_Templates/Team` |
| 3 | 5 min | **Caminhos de captura**: Android: widget Daily note no primeiro ecrã inicial (QuickDaily se quiseres a janela flutuante); iPhone: Quick Capture para a daily note de hoje; desktop: um atalho para *Open today's daily note*. Escolher o sync: Obsidian Sync ou Syncthing-Fork |
| 4 | 5 min | **Todoist**: dois contentores, três filtros guardados (`overdue \| today`, `due before: in 7 days`, `search: Chase`) |
| 5 | 5 min | **Projects**: `_Templates/Project` (Objective / Context / Assumptions / Plan / Decisions / Links) e `_Bases/Projects.base` com a fórmula `Check` e as três views |
| 6 | 5 min | **People, 1:1s, Meetings**: três templates com o seu `type` e propriedades de link |
| 7 | 5 min | **Bookmarks e Home**: cinco bookmarks, `Home.md` com o embed *Needs a look* e as ligações às equipas; as pastas da árvore do vault da secção 2 |
| 8 | 5 min | O template `_Templates/Weekly` (ciclo do Templater), e a tarefa recorrente do Todoist **`Weekly review`** a uma hora fixa, com a agenda da Parte 10 do guia completo colada na descrição, mais um bloco de calendário de 30+ min para a tua coisa mais importante |
| — | mais tarde | **Record types opcionais** (Service Catalog, Roadmap, Decisions, Risks and Debt, Radar…) **só** quando o teste da Parte 9 o indicar; `Health.base` quando o vault já tiver alguns meses. As secções 7–9 mostram como ficam; nenhum é obrigatório |

---

## 16. Health checks

Corre isto dentro da revisão semanal (itens 1–5) ou sempre que algo pareça estranho. Cada um demora menos de um minuto.

| Check | Como | Saudável | Correção quando não |
|---|---|---|---|
| Linhas sem link | *This week's lines* da nota Weekly: qualquer linha sem `[[…]]` | Nenhuma depois de sexta | Triage (Keep em caso de dúvida: carregar em Link) |
| Follow-ups parados | Filtro do Todoist `search: Chase` e `overdue` | Nenhum atrasado | Mensagem, reagendar ou largar |
| Tarefas órfãs | Pesquisar `#Work` por tarefas que claramente pertencem a um projeto mas não têm o seu nome | Nenhuma | Acrescentar o nome do projeto |
| Projetos sem vigia | Cada projeto `Now` em `Projects.base` | Uma tarefa aberta (pesquisar o nome no Todoist) **ou** uma `next_check` futura | Criar a próxima tarefa, definir uma data, ou passar a `On Hold` |
| Avisos | `Projects.base`, view *Needs a look* (embebida em `Home`) | Uma view vazia | Nova data, limpar, ou `On Hold` / `Done` |
| Erros nas propriedades | `Health.base`: projetos com um `status` fora da lista | 0 linhas | Corrigir a grafia |
| Notas sem team | `Health.base`: qualquer nota com `type` e `team` vazio | 0 linhas | Acrescentar a team, ou `[[Org-wide]]` |
| Services desatualizados | Service Catalog ordenado por data de modificação, mais antigo primeiro | O mais antigo com menos de ~6 meses | Rever ou passar a `Deprecated` |
| Riscos altos abertos | Risks and Debt: open e high impact | Cada um tem uma ação, `Accepted` ou `Closed` | Decidir |
| Lacunas de SLO | Service Catalog: Critical e SLO = Missing | 0 linhas | Redigir o SLO |
| Bookmarks | Contá-los | 6 ou menos | Tirar o menos clicado |

Quando algo falha duas vezes seguidas, não acrescentes estrutura. Tira alguma coisa.
