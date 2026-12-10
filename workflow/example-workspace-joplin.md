# Example Workspace — o sistema inteiro, preenchido com dados fictícios (Joplin edition)

Complemento de `personal-productivity-system-joplin.md`. Lê-se como uma pasta de capturas de ecrã: cada ecrã do sistema, preenchido, para uma empresa fictícia (**Acme**, três equipas de plataforma, cerca de vinte engenheiros). Nada aqui é real.

**"Hoje" é segunda-feira, 26 de outubro de 2026.** As notas do Inbox cobrem 19 a 23 de outubro; o Todoist mostra o estado de segunda de manhã.

Texto em pt-PT; nomes de notebooks, tags, templates e campos em inglês. As tabelas "geradas" são o resultado que o plugin Note Overview escreve na nota, e **não foram testadas** numa instalação real: o formato exato pode variar.

## Contents

1. [Cast e vocabulário](#1-cast-e-vocabulário)
2. [A árvore do Joplin](#2-a-árvore-do-joplin)
3. [O Inbox: uma nota por linha](#3-o-inbox-uma-nota-por-linha)
4. [Triage de sexta, passo a passo](#4-triage-de-sexta-passo-a-passo)
5. [Equipas, pessoas, 1:1 e reuniões](#5-equipas-pessoas-11-e-reuniões)
6. [Projetos](#6-projetos)
7. [Reference, Books e Household](#7-reference-books-e-household)
8. [Todoist e caderno](#8-todoist-e-caderno)
9. [Uma semana completa](#9-uma-semana-completa)
10. [Onde vive cada facto](#10-onde-vive-cada-facto)
11. [Montar o essencial em cerca de 40 minutos](#11-montar-o-essencial-em-cerca-de-40-minutos)
12. [Health checks](#12-health-checks)

---

## 1. Cast e vocabulário

| Team | Nome completo | Lead | Responsável por |
|---|---|---|---|
| **Atlas** | Platform Infrastructure | Ana Reyes | Bases de dados, mensagens, Kubernetes |
| **Beacon** | Data Platform | Chloe Martin | Warehouse, pipelines |
| **Cobalt** | Developer Experience | Elena Rossi | CI, build |
| **Org-wide** | Cross-team | — | O que não é de uma só equipa |

| Project name | O que é | Estado (tag) | Check (data do to-do) |
|---|---|---|---|
| `DB migration` | Core DB migration | `status-now` | 30 out |
| `CI revamp` | CI pipeline revamp | `status-now` | 2 nov |
| `Event Bus upgrade` | Event Bus upgrade | `status-next` | 9 nov |
| `SLO rollout` | SLO rollout | `status-next` | 16 nov |
| `Cost review` | Cloud cost review | `status-later` | 1 dez |
| `Access review` | Access review | `status-hold` | 19 out (atrasado) |
| `DR test` | DR failover test | (concluído) | — |

| Palavra | Significado | Exemplo |
|---|---|---|
| **Project name** | O nome do projeto, como o dizes, entre parênteses no fim de um título | `(DB migration)` |
| **Chase** | Verbo para "estou à espera de alguém" | `Chase Ana for replication lag numbers (DB migration)` |
| **Graduate** | Tirar uma nota do Inbox e criar um registo a partir de um template | Nota → Decision |

---

## 2. A árvore do Joplin

```
Notebooks (todos de topo, sem sub-notebooks)
├── Inbox          uma nota por linha capturada
├── Projects       DB migration · CI revamp · Event Bus upgrade · SLO rollout
│                  Cost review · Access review · DR test           (notas to-do)
├── Teams          Atlas · Beacon · Cobalt · Org-wide
├── People         Ana Reyes · Ben Okafor · Chloe Martin · Dev Patel · Elena Rossi
├── 1-1s           1-1 Ana · 1-1 Ben · 1-1 Dev
├── Meetings       Platform weekly sync · Monthly reliability review
├── Reference      Postgres: backup and restore · Linux: systemd and logs
├── Books          Designing Data-Intensive Applications · The Phoenix Project
├── Household      Home insurance · Electricity contract · School calendar
├── Archive        (2025)
└── Templates      Project · Team · Person · 1-1 · Meeting series · Reference · Book · Household item

Tags (sem hierarquia)
status-now · status-next · status-later · status-hold
team-atlas · team-beacon · team-cobalt · team-org
linux · postgres · book-want · book-reading · book-read · template
```

**Favorites** (cinco): `Home` · `Inbox` · `Projects` · `Weekly review` (a última) · `Atlas`.

**A nota `Home`** (a única que abres todos os dias):

```markdown
# Home

## Needs a look
<!-- note-overview-plugin
search: notebook:Projects type:todo iscompleted:0 -due:day+7
fields: status, todo_due, title, tags
sort: todo_due ASC
-->

## Projects with no check date
<!-- note-overview-plugin
search: notebook:Projects type:todo iscompleted:0 due:19700201
fields: title, tags
-->

## Inbox older than five weeks
<!-- note-overview-plugin
search: notebook:Inbox created:day-42
fields: created_time, title
sort: created_time ASC
-->

## Teams
Atlas · Beacon · Cobalt · Org-wide
```

O que o plugin escreve por baixo do primeiro bloco, em 26 de outubro:

| Status | Due | Title | Tags |
|---|---|---|---|
| ⚠ | 19/10/2026 | Access review | status-hold, team-atlas |
| ☐ | 30/10/2026 | DB migration | status-now, team-atlas |
| ☐ | 02/11/2026 | CI revamp | status-now, team-cobalt |

Quando a tabela fica vazia, o dia está bem.

---

## 3. O Inbox: uma nota por linha

Cada linha é uma **nota nova** no notebook `Inbox`. O título é a linha; o corpo costuma estar vazio. A lista do notebook, por data de criação, é a caixa de entrada.

| Criada | Título da nota | Onde foi capturada |
|---|---|---|
| Seg 19 out | Atlas: cutover rehearsal needs a 4h freeze window (DB migration) | Desktop |
| Seg 19 out | Ana says replication lag is under 2s on staging (DB migration) | Desktop |
| Ter 20 out | CI cache hit rate dropped after the runner upgrade (CI revamp) | Desktop |
| Ter 20 out | Decision: keep one team-owned Event Bus cluster for now (Event Bus upgrade) | Desktop |
| Qua 21 out | Chloe asked for a read replica for the warehouse team | Android (nota nova) |
| Qua 21 out | Risk: the access review owner left, no replacement yet (Access review) | Desktop |
| Qui 22 out | pg_dump with --jobs is much faster on the new host | Desktop |
| Qui 22 out | Elena wants a retro on the CI flaky tests (CI revamp) | Desktop |
| Sex 23 out | Idea: dashboard for deploy freeze windows | Android (nota nova) |
| Sex 23 out | Book: finished the first half of Designing Data-Intensive Applications | Android (nota nova) |

Nada foi classificado no momento. As notas feitas no Android são **notas novas**, não edições de notas antigas.

---

## 4. Triage de sexta, passo a passo

Sexta, 23 de outubro, 16 minutos.

| Nota | Destino | O que fiz |
|---|---|---|
| Cutover rehearsal needs a 4h freeze window | **File** | Colei a linha em `DB migration`, secção *Notes*. Apaguei a nota do Inbox |
| Replication lag under 2s on staging | **File** | Idem |
| CI cache hit rate dropped | **Act** | Todoist: `Check CI cache config after runner upgrade (CI revamp)` |
| Keep one Event Bus cluster for now | **Graduate** | Decision. Criada a nota `Decision: single Event Bus cluster` (dentro de `Event Bus upgrade`, secção *Decisions*) |
| Read replica for the warehouse team | **Act** | Todoist: `Ask Chloe for the read replica requirements (Cost review)` |
| Access review owner left | **File** | Colada em `Access review`, secção *Risks* |
| pg_dump with --jobs is faster | **Graduate** | Terceira vez que apareço a procurar isto. Nota `Reference: Postgres: backup and restore` |
| Retro on CI flaky tests | **Act** | Todoist: `Schedule a CI flaky tests retro with Elena (CI revamp)` |
| Dashboard for deploy freeze windows | **Keep** | Fica mais uma semana |
| Book: DDIA first half | **File** | Colada em `Designing Data-Intensive Applications` |

**Regra de três em ação**: `pg_dump` apareceu três vezes na procura, por isso passou a nota em `Reference`.

O Inbox ficou com **uma nota** (a dashboard). Na sexta seguinte decide-se: vira projeto, ou é apagada.

---

## 5. Equipas, pessoas, 1:1 e reuniões

### Team: `Atlas`

```markdown
# Atlas

## Mission
Run the shared infrastructure the other teams build on.

## How we work
Weekly sync (Mondays), on-call rota, #atlas-help channel.

## Projects
<!-- note-overview-plugin
search: notebook:Projects tag:team-atlas type:todo iscompleted:0
fields: status, todo_due, title
sort: todo_due ASC
-->

## People
<!-- note-overview-plugin
search: notebook:People tag:team-atlas
fields: title
-->

## Meetings
<!-- note-overview-plugin
search: notebook:Meetings tag:team-atlas
fields: updated_time, title
sort: updated_time DESC
-->
```

Resultado:

| Status | Due | Title |
|---|---|---|
| ⚠ | 19/10/2026 | Access review |
| ☐ | 30/10/2026 | DB migration |
| ☐ | 09/11/2026 | Event Bus upgrade |

| Title |
|---|
| Ana Reyes |
| Ben Okafor |
| Dev Patel |

| Updated | Title |
|---|---|
| 26/10/2026 | Platform weekly sync |

### Person: `Ana Reyes` (tag `team-atlas`)

```markdown
Role: Atlas lead
Team: Atlas
Birthday: 14 March

## What matters to them
Predictable freezes before migrations. Prefers short written updates.

## Working together
Weekly 1:1, Thursdays.

## Related
1-1 Ana · DB migration · Access review
```

### 1:1: `1-1 Ana` (uma nota, nunca recriada, tag `team-atlas`)

```markdown
# 1-1 Ana

## Standing topics
Freeze windows · on-call load · hiring

## 2026-10-22
- Updates: staging replication lag under 2s; cutover rehearsal is next.
- Feedback: given—clear migration plan; received—send updates earlier.
- Agreements: Chase Ana for replication lag numbers (DB migration) -> Todoist.
- For next time: the freeze calendar for November.

## 2026-10-15
- Updates: ...
```

As reuniões novas ficam **no topo**. Edita no desktop.

### Meeting series: `Platform weekly sync` (tag `team-atlas`)

```markdown
# Platform weekly sync

## Purpose and attendees
Cross-team sync for Atlas, Beacon and Cobalt. Leads attend.

## 2026-10-26
- Agenda: DB migration status · CI cache · access review owner
- Notes: staging lag under 2s; Cobalt blocked by runner quota.
- Decisions: Atlas owns the freeze calendar from November.
- Actions (-> Todoist): Check CI cache config after runner upgrade (CI revamp)

## 2026-10-19
- ...
```

---

## 6. Projetos

Cada projeto é uma **nota to-do** em `Projects`. A data de vencimento é o **Next check**; "concluída" é Done; as tags dizem estado e equipa.

### `DB migration` (to-do, vence 30 out, tags: `status-now`, `team-atlas`)

```markdown
## Goal
Move the core DB to the new managed cluster with under 15 minutes of downtime.

## Outcome (done when...)
Traffic is on the new cluster and the old one is switched off.

## Context and links
Runbook: Failover runbook. Ticket: DB-142.

## Decisions
- Cutover rehearsal needs a 4h freeze window.

## Risks
- Replication lag on prod could be higher than on staging.

## People
Ana Reyes (lead) · Ben Okafor

## Notes (dated, newest first)
- 2026-10-23: Ana says replication lag is under 2s on staging.
- 2026-10-19: Atlas: cutover rehearsal needs a 4h freeze window.
```

### `Access review` (to-do, vence 19 out, tags: `status-hold`, `team-atlas`)

```markdown
## Goal
Review production access every quarter.

## Risks
- The access review owner left, no replacement yet.

## Notes
- 2026-10-23: Owner left; waiting on the new security lead.
```

É a linha com ⚠ em "Needs a look". Decisão da revisão: ou arrumas a data, ou passas para `status-later`.

### `Event Bus upgrade` e `CI revamp`

Seguem o mesmo template. `CI revamp` (vence 2 nov, `status-now`, `team-cobalt`) recebe a linha "Elena wants a retro on the CI flaky tests" na secção *Notes*.

### Quando fecha um projeto

`DR test` está concluído. Marcas o to-do como concluído, tiras a tag de estado e **moves a nota para `Archive`**. No Joplin, ao contrário do Capacities e do Obsidian, mover é natural.

---

## 7. Reference, Books e Household

### Reference: `Postgres: backup and restore` (tag `postgres`)

````markdown
# Postgres: backup and restore

## When to use
Full logical backups before a migration; restore into a clean cluster.

## Commands

```bash
# parallel dump (faster on the new host)
pg_dump -Fd -j 4 -f /backups/coredb coredb
```

```bash
# restore the directory-format dump
pg_restore -j 4 -d coredb /backups/coredb
```

## Caveats
--jobs only works with the directory format.

## Related
DB migration
````

### Book: `Designing Data-Intensive Applications` (tag `book-reading`)

```markdown
Author: Martin Kleppmann
Started / Finished: 2026-09 / —
Rating: —

## Why I want to read it
Data pipelines and consistency come up in every migration.

## Key ideas
- Replication and its failure modes.

## Quotes that matter

## What I will do differently
```

### Household: `Home insurance` (notebook `Household`)

```markdown
Category: House
Contact: Insurance broker, +351 ...
Renewal date: 2027-03-01

## Details
Policy number in the password manager.

## Documents (copies, not originals)
Policy PDF attached.
```

O lembrete de renovação **não vive aqui**: está no Todoist (`Review home insurance renewal`, 1 fev, com link para a nota).

---

## 8. Todoist e caderno

**Todoist, segunda de manhã**

```
#Work
  Chase Ana for replication lag numbers (DB migration)                  Tue
  Check CI cache config after runner upgrade (CI revamp)                Wed
  Schedule a CI flaky tests retro with Elena (CI revamp)                Fri
  Ask Chloe for the read replica requirements (Cost review)            Mon next
#Personal
  Review home insurance renewal                                         1 Feb
```

Três filtros fixos: **7 dias**, **Chase** (à espera de alguém) e **sem data**.

**Caderno, segunda**

```
Mon 26 Oct
Big 3:
 □ Verify the rollback test passed
 □ Review the migration freeze calendar
 □ Reply to Chloe about the read replica
```

---

## 9. Uma semana completa

| Dia | O que acontece |
|---|---|
| **Segunda** | Caderno: três do dia. Todoist 7 dias. Abro `Home`: três linhas em *Needs a look*. Platform weekly sync: notas na nota da série |
| **Terça** | Nota nova em `Inbox` no desktop: "CI cache hit rate dropped...". Ação para o Todoist |
| **Quarta** | No telemóvel, **nota nova** em `Inbox` ("read replica"). Sincronizo antes de sair da app |
| **Quinta** | 1:1 com Ana: acrescento a secção datada no topo de `1-1 Ana`, **no desktop**. Ação para o Todoist |
| **Sexta** | Revisão (16 min): Todoist, `Home`, triage do Inbox, 1:1s, capacidade, sync em todos os dispositivos, verificar se existe notebook `Conflicts` |
| **Mensal** | Exportar JEX e Markdown |

---

## 10. Onde vive cada facto

| Facto | Casa | Como se encontra |
|---|---|---|
| "Chase Ana for the lag numbers" | Todoist | Filtro Chase |
| "Cutover needs a 4h freeze window" | Nota `DB migration`, secção *Notes* | Pesquisa por "freeze window" |
| "Ana prefers short written updates" | Nota `Ana Reyes` | Pesquisa ou `Atlas` |
| "Keep one Event Bus cluster for now" | `Event Bus upgrade`, secção *Decisions* | Pesquisa "Event Bus" |
| `pg_dump -Fd -j 4` | `Reference: Postgres: backup and restore` | Pesquisa "pg_dump" |
| Renovação do seguro | Todoist (lembrete) e `Household` (detalhes) | Pesquisa "insurance" |

Cada facto tem **uma** casa. O resto é link ou pesquisa.

---

## 11. Montar o essencial em cerca de 40 minutos

1. **5 min**: instalar Joplin no desktop e no Android. No desktop, ligar Dropbox e **E2EE com a vault vazia**. Mesma palavra-passe no Android.
2. **5 min**: instalar Templates, Note Overview, Quick Links, Automatic Backlinks, Favorites.
3. **5 min**: criar os notebooks de topo da secção 2 e as tags de estado e equipa.
4. **10 min**: criar os templates em `Templates` (pelo menos Project, Team, Person, 1-1).
5. **5 min**: criar a nota `Home` com os três blocos e fixar em Favorites.
6. **5 min**: criar uma Team, um Project (to-do com data e tags) e confirmar que "Needs a look" mostra.
7. **5 min**: criar uma nota no Android, sincronizar, ver no desktop; e o contrário.

Depois disto, **faz o teste do conflito** do guia (secção 14) antes de migrares tudo.

---

## 12. Health checks

Uma vez por mês, 10 minutos:

- [ ] O Inbox tem menos de dez notas?
- [ ] "Needs a look" está vazio ou com linhas justificadas?
- [ ] Algum projeto sem data de check?
- [ ] Existe um notebook `Conflicts`? (Vê no Android também.)
- [ ] Algum projeto concluído ainda fora de `Archive`?
- [ ] Exportação do mês feita (JEX e Markdown)?
- [ ] Os plugins atualizaram sem partir blocos Note Overview?
- [ ] A palavra-passe de E2EE está guardada no gestor?
- [ ] Uma tag que não responde a nenhuma pergunta? Apaga-a.
