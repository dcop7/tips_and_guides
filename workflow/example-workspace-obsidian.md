# Example Workspace — the whole system, filled with dummy data (Obsidian edition)

A companion to `personal-productivity-system-obsidian.md`. Read it like a folder of screenshots: every screen of the system, populated, for one fictional company (**Acme**, three platform teams, about twenty engineers). Nothing here is real. Names, numbers and dates are invented.

**"Today" is Monday, October 26, 2026.** The daily notes cover Oct 12–23; Todoist shows the state on Monday morning; the last sections walk through the full week.

**What is core and what is only a sample**

| | Record types | In this file |
|---|---|---|
| **Core: always** | Daily-note lines · Projects · Teams · People · 1:1s · Meetings | Sections 3–6 |
| **Optional: only when needed** | Service Catalog · Roadmap · Decisions · Risks and Debt · Technology Radar | Sections 7–9 are samples of the structures in Part 9 of the full document. Skip them until a real need appears |
| **Notes, not record types** | Metrics I watch · runbooks · house rules | Section 10 |

## Contents

1. [Cast and vocabulary](#1-cast-and-vocabulary)
2. [The vault](#2-the-vault)
3. [The daily notes: the information inbox](#3-the-daily-notes-the-information-inbox)
4. [Friday triage, step by step](#4-friday-triage-step-by-step)
5. [Teams, People, Meetings](#5-teams-people-meetings)
6. [Projects and project notes](#6-projects-and-project-notes)
7. [Service Catalog (optional)](#7-service-catalog-optional)
8. [Roadmap (optional)](#8-roadmap-optional)
9. [Optional record types: Decisions, Risks and Debt, Technology Radar](#9-optional-record-types-decisions-risks-and-debt-technology-radar)
10. [Resources: notes, not record types](#10-resources-notes-not-record-types)
11. [Todoist](#11-todoist)
12. [Notebook](#12-notebook)
13. [A full week, day by day](#13-a-full-week-day-by-day)
14. [Where one fact lives](#14-where-one-fact-lives)
15. [Build the core in about 40 minutes](#15-build-the-core-in-about-40-minutes)
16. [Health checks](#16-health-checks)

---

## 1. Cast and vocabulary

| Team | Full name | Lead | Owns |
|---|---|---|---|
| **Atlas** | Platform Infrastructure | Ana Reyes | Databases, messaging, Kubernetes |
| **Beacon** | Data Platform | Chloe Martin | Warehouse, pipelines |
| **Cobalt** | Developer Experience | Elena Rossi | CI, build tooling |
| **Org-wide** | Cross-team | — | Anything that belongs to no single team (the same note in every record type) |

| Project name (as used in titles) | What it is | Status |
|---|---|---|
| `DB migration` | Core DB migration | Now |
| `CI revamp` | CI pipeline revamp | Now |
| `Event Bus upgrade` | Event Bus upgrade | Next |
| `SLO rollout` | SLO rollout | Next |
| `Cost review` | Cloud cost review | Later |
| `Access review` | Access review | On Hold |
| `DR test` | DR failover test | Done |

**Three terms used everywhere**

| Word | Meaning | Example |
|---|---|---|
| **Project name** | The project's own name, as you'd say it, in brackets at the end of a title or line. No code to memorise. In the vault it is the file name of the project note | `(DB migration)` |
| **Chase** | Verb for "I'm waiting on someone" | `Chase Ana for replication lag numbers (DB migration)` |
| **Graduate** | Pull a line out of a daily note into its own note from a template | Line → a Decision note |

---

## 2. The vault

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
│   └── Technology/ Core DB.md · Container Platform.md …   (optional types)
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

**`Home.md`** — the only page opened every day:

```
# Home

## Needs a look
![[Projects.base#Needs a look]]

## Teams
[[Atlas]] · [[Beacon]] · [[Cobalt]] · [[Org-wide]]
```

On a good day the *Needs a look* embed is empty. Five bookmarks (limit: six). Everything else is one click from a team note, or one search away.

---

## 3. The daily notes: the information inbox

**Template `_Templates/Daily`:** one empty bullet. **Properties:** none. A line has no fields: it gets a **link** at triage and, if you like, a `#tag` typed at capture.

### The week of Oct 19–23, as captured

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

Fourteen lines, five seconds each, and **no link on any of them**: nothing was filed at capture. That is the point. A line with no `[[link]]` is, by definition, a line not yet triaged.

### The Weekly note, Friday Oct 23

Created from the template with Templater. It embeds the seven daily notes you just saw (so the inbox is on one page), seven more from five weeks ago (empty this week, the system is new) and the *Projects* view:

```
# Weekly review — 2026-10-23

## This week's lines
![[2026-10-23]]  ![[2026-10-22]]  ![[2026-10-21]]  ![[2026-10-20]]  ![[2026-10-19]]  …

## Five weeks ago
![[2026-09-23]] … ![[2026-09-17]]      (no notes yet)

## Projects
![[Projects.base#Active]]
```

### After triage: the same lines, linked

```
- [[Cobalt]]: new runner images land Nov 3, expect a flaky week (CI revamp) #process
- [[Beacon]]: warehouse nightly load now takes 3h, was 1h (warehouse) #system
- [[Cobalt]]: build cache hit rate dropped to 55% (CI revamp) #metric
- Idea: weekly 15-min "ask the platform" office hours #idea [[Org-wide]]
```

Opening the **Cobalt** note and its **Backlinks** pane now shows these under *Linked mentions*, with their daily note as context. Before triage the same lines sat under *Unlinked mentions*, each with a **Link** button.

### What the team notes show (after triage, with older lines)

| Team note | Linked line | Tag | Written |
|---|---|---|---|
| **Atlas** | Core DB error budget 60% burned this month (DB migration) | `#metric` | Oct 23 |
| **Atlas** | Vendor X renewal due Jan 15, pricing +20% (Access review) | `#vendor` | Oct 21 |
| **Atlas** | Core DB failover takes 3–5 min, not the 90 s quoted in the old doc | `#system` | Oct 13 |
| **Atlas** | Pager rotation: swap rule — trade by Wednesday noon | `#process` | Oct 12 |
| **Beacon** | Warehouse nightly load now takes 3h, was 1h (warehouse) | `#system` | Oct 19 |
| **Beacon** | Analytics wants a read replica with 5-minute lag, not 1 hour | `#system` | Oct 14 |
| **Beacon** | Dev's contract with the BI vendor ends in March | `#vendor` | Oct 13 |
| **Cobalt** | Runner images land Nov 3, expect a flaky week (CI revamp) | `#process` | Oct 19 |
| **Cobalt** | Build cache hit rate dropped to 55% (CI revamp) | `#metric` | Oct 21 |
| **Cobalt** | Wants CI templates in H1 (CI revamp) | `#planning` | Oct 23 |
| **Cobalt** | Flaky test list: 14 quarantined, oldest from March | `#debt` | Oct 15 |
| **Org-wide** | Weekly 15-min "ask the platform" office hours | `#idea` | Oct 20 |
| **Org-wide** | Offsite: facilities needs headcount by Oct 23 | `#planning` | Oct 12 |
| **Org-wide** | Finance closes budget requests on Nov 20 | `#planning` | Oct 14 |

### Old lines: *Five weeks ago*, the Weekly note's second section

The section embeds seven daily notes (days 30–36 before the review). Each linked line gets one more look and one of two fates: File or Leave.

**Friday Nov 13** — the slice is Oct 8–14 (only the early notes exist, so it is short)

| Written | Line | Fate | What happens |
|---|---|---|---|
| Oct 12 | Atlas: pager rotation — swap rule, trade by Wednesday noon | **File** | Moved into the **Atlas team note** under *How we work* |
| Oct 12 | Org-wide: offsite — facilities needs headcount by Oct 23 | **Leave** | Done long ago; stays in its daily note, out of every view |
| Oct 13 | Atlas: Core DB failover takes 3–5 min, not the 90 s in the old doc | **File** | Added, dated, to the **Failover runbook** (Resources) |
| Oct 14 | Beacon: analytics wants a read replica with 5-minute lag, not 1 hour | **File** | Added to the **DB migration** note, *Context* |
| Oct 14 | Org-wide: finance closes budget requests Nov 20 | **Leave** | The date will pass; nothing to move |

**Friday Nov 20** — the slice is Oct 15–21

| Written | Line | Fate | What happens |
|---|---|---|---|
| Oct 15 | Cobalt: flaky test list, 14 quarantined, oldest from March | **Leave** | Already tracked as a Risks and Debt note (optional record type) |
| Oct 19 | Beacon: warehouse nightly load now takes 3h, was 1h | **Leave** | Still unresolved; stays linked to Beacon |
| Oct 20 | Org-wide: weekly 15-min "ask the platform" office hours | **Leave** | Idea; the quarterly `#idea` search decides |

Result: about three minutes each week. There is no *Archive* step: an old daily note is already out of every view, so *Leave* costs nothing, and none of those lines had to be kept "just in case".

```
ATLAS — team note (excerpt after filing)

HOW WE WORK
  · Pager rotation: swap rule — trade by Wednesday noon  (Oct 12)
```

### Ideas: a search, not a view

Search `tag:#idea`:

| Written | Idea | Linked to |
|---|---|---|
| Oct 20 | Weekly 15-min "ask the platform" office hours | Org-wide |
| Sep 28 | A "paved road" template repo for new services | Cobalt |
| Sep 11 | Chaos day once a quarter | Atlas |
| Aug 30 | Publish a monthly "state of the platform" one-pager | Org-wide |

Reviewed quarterly. Each idea ends in one of two ways: dropped, or it becomes a project note.

### Finding things later

| You remember… | Search for… | Finds |
|---|---|---|
| "Something about failover time" | `failover` | The Oct 13 line, the Failover runbook, the Core DB note |
| "What did Cobalt say about templates?" | `line:(cobalt templates)` | The Oct 23 line |
| "Everything on that project" | `migration`, or open the **DB migration** note and read its Backlinks | Lines, project note, meeting entries (Todoist search separately) |
| "Which vendor renews in January?" | `renewal` | The Oct 21 line |

**Whether partial words match** (`renew` → `renewal`) is unverified: type the full word. That is why lines are written with complete words (`warehouse`, `replication`), not abbreviations.

---

## 4. Friday triage, step by step

Friday Oct 23, the Weekly note, 14 lines, five minutes. One of five fates for each line.

```mermaid
flowchart TD
    N["A line with no link"] --> Q{"Fate?"}
    Q -->|"Still useful as information"| K["KEEP<br/>press Link on the team note"]
    Q -->|"Needs me to do something"| A["ACT<br/>Todoist task, then delete the line (or keep it)"]
    Q -->|"Belongs inside a page"| F["FILE<br/>move it under a dated heading"]
    Q -->|"A recurring kind of thing"| G["GRADUATE<br/>extract into a note from a template"]
    Q -->|"Meaningless now"| T["TOSS<br/>delete"]
```

| # | Line | Fate | Action taken |
|---|---|---|---|
| 1 | Cutover rehearsal needs a 4h freeze | **Act** | Todoist: `Ask Cobalt for a 4h deploy freeze before rehearsal (DB migration)`; line deleted |
| 2 | Warehouse load 3h | **Keep** | Link on the **Beacon** note |
| 3 | Runner images Nov 3 | **Keep** | Link on the **Cobalt** note |
| 4 | Event Bus decision | **Graduate** | *Extract current selection* → a Decision note, `status: Accepted` |
| 5 | Kubernetes behind | **Graduate** | A Risks and Debt note, `type: debt`, impact Medium, effort M |
| 6 | Office hours idea | **Keep** | `[[Org-wide]]` added, `#idea` stays |
| 7 | Single point of knowledge | **Graduate** | A Risks and Debt note, `type: risk`, impact High |
| 8 | Cache hit rate 55% | **Keep** | Link on the **Cobalt** note |
| 9 | Vendor X renewal | **Act** | Todoist: `Chase procurement for the Vendor X renewal terms (Access review)`; line kept (holds the date), Link on **Atlas** |
| 10 | On-call doc outdated | **Act** | Todoist: `Update the on-call handoff doc with DB failover steps` |
| 11 | Dev wants to pair | **Act** | Todoist: `Ask Ana about pairing on warehouse snapshots` |
| 12 | Move sync to 9:45? | **Toss** | Deleted |
| 13 | Error budget 60% burned | **Keep** | Link on the **Atlas** note |
| 14 | Cobalt wants CI templates | **Keep** | Link on the **Cobalt** note |

```mermaid
flowchart LR
    A["14 lines"] --> K["7 stay, linked<br/>2 3 6 8 9 13 14"]
    A --> G["3 graduate<br/>4 5 7"]
    A --> D["4 deleted<br/>1 10 11 after tasks, 12 tossed"]
    D -.-> T["4 Todoist tasks<br/>1 9 10 11"]
```

Result: no unlinked lines left; 7 lines linked, 3 notes created, 4 tasks. Rule of thumb: if you hesitate for more than five seconds on a line, **Keep** it and press Link. If you have not created the Decisions or Risks and Debt record types yet (they are optional), Keep the line and add `#decision` or `#risk`; it becomes a note when it recurs a third time.

---

## 5. Teams, People, Meetings

### Teams

| Note | Full name | People | Projects | Lines linked |
|---|---|---|---|---|
| Atlas | Platform Infrastructure | 2 | DB migration, Event Bus upgrade, Access review, DR test | 6 |
| Beacon | Data Platform | 2 | Event Bus upgrade | 3 |
| Cobalt | Developer Experience | 2 | CI revamp, SLO rollout | 4 |
| Org-wide | Cross-team | 0 | Cost review | 3 |

Opening a team note shows its people, projects and meetings (the three embeds below) and, in the Backlinks pane, every line and page that links to it — the hub everything relates to.

```
ATLAS — Areas/Teams/Atlas.md
---
type: team
full_name: Platform Infrastructure
aka: Old SRE team
aliases: [Old SRE team]
---

HOW WE WORK
  · Pager rotation: swap rule — trade by Wednesday noon  (Oct 12)

## Projects
![[Team view.base#Projects]]
## People
![[Team view.base#People]]
## Meetings
![[Team view.base#Meetings]]
```

`Team view.base` filters on `team.contains(this)`, so the same three lines work in every team note. The *Projects* embed on Atlas lists four rows: DB migration, Event Bus upgrade, Access review (DR test is `Done`, so it is filtered out). **Unverified in-app**; see the full guide's checklist.

### People

| Name | Team | Role | Last 1:1 | Next 1:1 |
|---|---|---|---|---|
| Ana Reyes | Atlas | Tech Lead | Oct 21 | Nov 4 |
| Ben Okafor | Atlas | SRE | Oct 14 | Oct 28 |
| Chloe Martin | Beacon | Engineering Manager | Oct 20 | Nov 3 |
| Dev Patel | Beacon | Data Engineer | Oct 9 | **Oct 26 (overdue)** |
| Elena Rossi | Cobalt | Tech Lead | Oct 22 | Nov 5 |
| Farid Haddad | Cobalt | Developer | Oct 16 | Oct 30 |

*Last 1:1* and *Next 1:1* are read off the 1:1 note (its last dated section, and the NEXT block). Nothing is entered in the person's note; the `People` base view shows `role`, and `file.mtime` of the 1:1 note is a free "last touched".

### A 1:1 note (one per person, never recreated)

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

Items under NEXT are written whenever they occur to you. At the 1:1, read from the top; afterwards, move them down into the LOG with what was decided.

### Meetings (one note per series, it grows)

| Name | `meeting_type` | `project` | `team` |
|---|---|---|---|
| Platform weekly sync | Recurring | — | `[[Org-wide]]` |
| Architecture review | Recurring | — | `[[Atlas]]` |
| Monthly reliability review | Recurring | — | `[[Atlas]]` |
| Quarterly planning | Recurring | — | `[[Org-wide]]` |
| Vendor X check-in | On Demand | `[[Access review]]` | `[[Atlas]]` |

Every meeting has a team (`Org-wide` for the two that involve everyone), and some also link to a project. The two links are independent: *Vendor X check-in* is about the `Access review` project and belongs to Atlas.

**One meeting note — Monthly reliability review**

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

## 6. Projects and project notes

### `Projects.base` — view *Active*, grouped by Check

Bases has no row colour, so the warning is a **band**: the view groups by the `Check` formula, descending, which puts the ⚠️ group on top.

| Group | Name | Check | status | priority | next_check | target | team |
|---|---|---|---|---|---|---|---|
| **⚠️** | SLO rollout | ⚠️ | Next | — | **Oct 23** | Q2 2027 | Atlas, Cobalt |
| **(empty)** | DB migration | | **Now** | P1 | Oct 30 | Q1 2027 | Atlas |
| | CI revamp | | **Now** | — | Nov 3 | Dec 2026 | Cobalt |
| | Event Bus upgrade | | Next | — | Nov 6 | Q1 2027 | Atlas, Beacon |
| | Access review | | On Hold | — | Nov 2 | Nov 2026 | Atlas |
| | Cost review | | Later | — | — | — | Org-wide |

(*DR test* is `Done`, so the *Active* view hides it; it is in the *Done* view.)

On Monday Oct 26 only *SLO rollout* shows ⚠️ (its date was Oct 23). The view *Needs a look* shows exactly that one row, and the `Needs a look` embed on `Home` and in the Weekly note shows it too. Notice that `Event Bus upgrade`, `SLO rollout` and `Cost review` have **no task in Todoist**: they are `Next` or `Later`, so there is nothing to do yet. That is normal; the Projects base holds them, and the weekly review resolves the ⚠️.

Views: **Active** (`status != "Done"`, grouped by Check) · **Needs a look** · **Done** (a running record).

`Projects.base`, as stored:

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

### Project note: Core DB migration (Now · P1)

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

### Project note: CI pipeline revamp (Now)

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

### Project note: Access review (On Hold)

```
Projects/Access review.md      status: On Hold · team: ["[[Atlas]]"] · next_check: 2026-11-02

Objective     Quarterly review of who has access to what, evidence for audit.
Why on hold   Waiting for Vendor X's audit report and renewal terms.
Waiting on    Vendor X (audit report) · Procurement (renewal terms)
              → both are `Chase` tasks in Todoist; nothing else open
Resume when   Audit report received
```

Note how an `On Hold` project has **only** `Chase` tasks in Todoist, and nothing that implies work is happening.

### Project note: Event Bus upgrade (Next)

```
Projects/Event Bus upgrade.md      status: Next · team: ["[[Atlas]]", "[[Beacon]]"] · next_check: 2026-11-06

Objective     Upgrade the Event Bus two minor versions; adopt event contracts.
Context       Decision of Oct 20: new services publish through the bus only.
Plan          1. Event contract template
              2. Compatibility test in staging
              3. Rolling upgrade, one broker at a time
Starts        When DB migration cutover rehearsal #1 is done
```

Open the **DB migration** note and look at its Backlinks pane: *Linked mentions* hold the lines you linked to it; *Unlinked mentions* hold any line that wrote "DB migration" as plain text and has not been linked yet. That is the Obsidian-native way to answer "what do I know about this project?", with no extra field.

---

## 7. Service Catalog (optional)

| Name | Team | Category | Criticality | Status | SLO | Modified |
|---|---|---|---|---|---|---|
| Core DB (PostgreSQL) | Atlas | Database | 🔴 Critical | Active | Defined | Oct 23 |
| Event Bus (Kafka) | Atlas | Messaging | 🔴 Critical | Active | Defined | Oct 20 |
| Container Platform (Kubernetes) | Atlas | Infra/Platform | 🔴 Critical | Active | **Missing** | Sep 2 |
| CI Pipeline (GitLab CI) | Cobalt | CI/CD | 🟠 Important | Active | Missing | Oct 21 |
| Data Warehouse | Beacon | Database | 🟠 Important | Active | Missing | Oct 22 |
| Legacy Job Scheduler | Atlas | Infra/Platform | 🟠 Important | Legacy | n/a | Aug 14 |
| Old Mail Relay | Atlas | Infra/Platform | 🟢 Low | Deprecated | n/a | Jun 3 |

Useful view: **Critical and SLO = Missing** → exactly one row (Container Platform). That is the to-do.
Audit view: sorted by modified date (`file.mtime`) ascending → oldest first (Old Mail Relay, Legacy Scheduler, Container Platform).

### Service page: Core DB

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

### Service page: Container Platform (SLO missing)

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

## 8. Roadmap (optional)

| Name | Horizon | Year | Status | Theme | Team | Related Project |
|---|---|---|---|---|---|---|
| Core DB migration | This year | 2026 | In Progress | Reliability | Atlas | DB migration |
| CI pipeline revamp | This year | 2026 | In Progress | Developer Experience | Cobalt | CI revamp |
| Self-service CI templates | Next year | 2027 | Planned | Developer Experience | Cobalt | — |
| SLOs for critical services | Next year | 2027 | Planned | Reliability | Org-wide | SLO rollout |
| Cost visibility per team | Next year | — | Planned | Cost | Org-wide | Cost review |
| Multi-region data layer | Someday | — | Planned | Reliability | — | — |
| Retire the legacy job scheduler | This year | 2026 | Cut | Cost | Atlas | — |

The roadmap is never recreated per year; `Year` is filled only when it is honest. A row with a `Related Project` is what turns a plan into work; a row without one is still an intention.

---

## 9. Optional record types: Decisions, Risks and Debt, Technology Radar

Each of these earned its place by passing one test: **three or more records of the same shape that I want to filter.**

### Decisions

| Decision | Status | Team | Confidence | Superseded by | Date |
|---|---|---|---|---|---|
| All new services publish to the Event Bus; no shared DB access | Accepted | Atlas, Beacon | High | — | Oct 20 |
| Freeze deploys for 4h around each cutover rehearsal | Accepted | Atlas, Cobalt | High | — | Oct 26 |
| Adopt runner images v3 org-wide after the pilot | Proposed | Cobalt | Medium | — | Oct 22 |
| Keep the legacy job scheduler until the DB migration is done | Accepted | Atlas | Medium | — | Oct 12 |
| Retire the legacy job scheduler in 2026 | Superseded | Atlas | Low | *Keep the scheduler…* | Aug 3 |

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

### Risks and Debt (one record type, `type` = Risk / Issue / Debt)

| Name | Type | Impact | Likelihood | Effort | Status | Team | System |
|---|---|---|---|---|---|---|---|
| Single point of knowledge on the legacy scheduler | Risk | High | Medium | — | Open | Atlas | Legacy Job Scheduler |
| Kubernetes is two minor versions behind | Debt | Medium | — | M | Open | Atlas | Container Platform |
| Nightly warehouse load takes 3h and rising | Issue | High | — | — | Mitigating | Beacon | Data Warehouse |
| Flaky integration tests quarantined, never fixed | Debt | Low | — | S | Open | Cobalt | CI Pipeline |
| Deprecated mail relay still referenced by two scripts | Risk | Medium | Low | — | Accepted | Atlas | Old Mail Relay |
| No automated failover tests for the core database | Debt | High | — | L | Open | Atlas | Core DB |

**Monthly add-on view: Open and High impact** → 3 rows. Each must end in one of three states: has a next action in Todoist, `Accepted`, or `Closed`.

| Row in view | Next action (in Todoist) |
|---|---|
| Single point of knowledge | `Schedule a knowledge-transfer session on the legacy scheduler` |
| Warehouse load 3h | `Ask Ana about pairing on warehouse snapshots` |
| No failover tests | `Draft the failover test plan (DR test follow-up)` — or Accept it |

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

The point of the radar is the last row: `Hold` means "don't start new uses", even though the Service Catalog may still say `Active`.

### Considered and rejected (no record type)

| Candidate | Why not | Where it lives instead |
|---|---|---|
| SLOs & Reliability | Fewer than ~5 rows; belongs to a service | `SLO` property + SLO section on the Service page |
| KPIs & Metrics | Numbers live in the tools that produce them | One page: *Metrics I watch* |
| Technical initiatives | Same shape as Roadmap → Projects | Roadmap rows linked to Projects |
| Incidents / postmortems | The official postmortem already exists elsewhere | Link from the Service page |
| Runbooks | Long, unique documents | Pages under Resources |
| Dependencies / assumptions | Per-project | Project page + a `Chase` task |

---

## 10. Resources: notes, not record types

**Metrics I watch** (one page, a table; one manual column)

| Metric | Why | Source | Owner | Cadence | Last reading |
|---|---|---|---|---|---|
| Deployment frequency | Delivery speed | CI dashboard | Elena | Weekly | 14/day (Oct 23) |
| Lead time for changes | Delivery speed | CI dashboard | Elena | Weekly | 2.1 days (Oct 23) |
| Change failure rate | Stability | Incident tool | Ana | Monthly | 12% (Sep) |
| Time to restore service | Stability | Incident tool | Ana | Monthly | 38 min (Sep) |
| Core DB error budget left | Reliability | Observability → Core DB SLO | Ana | Monthly | 40% (Oct 23) |
| Pages per on-call week | Toil | On-call tool | Ben | Monthly | 11 (Sep) |

**House rules for deploy freezes** (one short page)

```
· A freeze is declared in #platform at least 48h ahead
· Freeze windows: rehearsals (4h), cutover (full day), quarter-end (last 3 days)
· Emergencies bypass the freeze with Ana's or Chloe's approval
· After any bypass: write one line in the Decisions notes
```

**Failover runbook** (long page, not shown): numbered steps, who to page, rollback, verification queries.

---

## 11. Todoist

### Monday morning, Oct 26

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

One list for work. What decides whether something is here is simple: **does it need an action or a reminder?** If it belongs to a project, the project name ends the title; the `p1` flag marks the one thing that must not slip. Projects with nothing to do today (*Event Bus upgrade*, *SLO rollout*, *Cost review*) have no task at all.

### The three saved filters

| Filter | Query | Result on Monday |
|---|---|---|
| **Today** | `overdue \| today` | Send the offsite headcount (⚠) · Email Ana about the offsite agenda — **2 tasks** |
| **Due in 7 days** | `due before: in 7 days` | The overdue task plus everything through Sat Oct 31 — **13 tasks**, `p1` first |
| **Follow-ups** | `search: Chase` | Ana (Tue 27) · Elena (Fri 30) · Vendor X (Mon Nov 2) · Procurement (Tue Nov 3) — **4 tasks** |

**Search for the project name**, typing `migration` in the search bar, returns the four open tasks for that project across both containers.

### Quick-add lines (what you type → what you get)

| You type | Result |
|---|---|
| `Chase Ana for replication lag numbers (DB migration) #Work tue` | Follow-up, due Tuesday |
| `Email Ana about the offsite agenda #Work today` | Light reminder, due today |
| `Verify rollback test passed in staging (DB migration) #Work wed p1` | Commitment with priority |
| `Renew gym membership #Personal fri` | Personal, due Friday |
| `Weekly review #Work every friday at 15:00` | The recurring review; its description is the agenda |

### When a task gets subtasks

```mermaid
flowchart TD
    P["☐ Prepare cutover runbook (DB migration)<br/>Fri Oct 30"] --> S1["☐ Collect failover steps from Ana"]
    P --> S2["☐ Draft the runbook"]
    P --> S3["☐ Review with the Atlas on-call"]
```

Subtasks decompose **one concrete task** with distinct steps. They are not a mirror of the project plan (that lives in the project note).

### The most common mistake, and the fix

| Wrong | Right | Why |
|---|---|---|
| `☐ Core DB migration` (parent) with 20 subtasks | Plan in the project note; only the *next* steps in Todoist | The plan changes weekly; a mirrored copy goes stale |
| `Waiting for Ana` in a label | `Chase Ana for X (DB migration)` with a due date | A follow-up needs a date or it never happens |
| `Check the thing` | `Verify rollback test passed in staging (DB migration)` | Verb-first and a project name make it self-explanatory in a filter |

---

## 12. Notebook

**Tuesday, October 27**, the Big 3 picked from *Due in 7 days*.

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

| Symbol | Meaning | Todoist action at the end of the day |
|---|---|---|
| ✓ | Done | Already checked off |
| → | Still open | Nothing — it stays |
| ✕ | No longer needed | Delete in Todoist |

The page dies at midnight. Nothing is migrated.

---

## 13. A full week, day by day

### Monday, Oct 26

| Time | What happens | Where it goes |
|---|---|---|
| 08:45 | Morning, 2 min: *Due in 7 days* (13 tasks). Pick the Big 3 | Notebook |
| 10:30 | Corridor: Chloe says a new monthly batch job starts in March, doubles load | **Daily note**: `- Beacon: new monthly batch job starts in March, doubles warehouse load (warehouse)` |
| 11:00 | Platform weekly sync | The meeting's page, one dated entry |
| 14:15 | Asked to warn Beacon about the freeze | Todoist: `Mention the freeze window to Team Beacon at the Thursday sync #Work Thu` |
| 17:30 | Close the day: `✓` `→` `✕` | Notebook |

### Tuesday, Oct 27

| Time | What happens | Where it goes |
|---|---|---|
| 08:45 | Big 3 (see §12) | Notebook |
| 09:30 | Message Cobalt about the freeze → they agree to 4h | Todoist task checked; Project note: Decisions line added; a Decision note is created (it's the third freeze-related decision → pattern) |
| 11:00 | Ana sends the replication lag numbers (Tue-morning chase) | Task checked; Assumption on project page updated |
| 15:00 | Stray thought: "should we sunset the mail relay?" | Daily note: `- Old Mail Relay: sunset by December?` (one line) |

### Wednesday, Oct 28

| Time | What happens | Where it goes |
|---|---|---|
| 08:45 | Big 3: verify rollback, book room, 1:1 with Ben | Notebook |
| 10:00 | 1:1 with Ben | His 1:1 note: NEXT items read, LOG entry added |
| 10:45 | In the 1:1, Ben mentions pager fatigue | Daily note: `- Ben: pages per on-call week trending up, 11 in Sep #metric` |
| 13:00 | Verify rollback test: it failed | Todoist: task checked; new `Fix rollback test in staging (DB migration)` |

### Thursday, Oct 29

| Time | What happens | Where it goes |
|---|---|---|
| 09:30 | Thursday sync: mention freeze to Beacon | Task checked |
| 09:45 | Beacon asks for the freeze dates in writing | Todoist: `Send Beacon the freeze dates in writing (DB migration)` |
| 14:00 | Monthly reliability review | Meeting page: new dated entry; actions → Todoist |

### Friday, Oct 30 — the weekly review (16 min)

Run from the recurring task `Weekly review`, whose description is the agenda.

| # | Item | What you find | What you do | Min |
|---|---|---|---|---|
| 1 | **Tasks** | Two tasks slipped; about 12 in *Due in 7 days*, under the ~15 rule of thumb | Moved both to Monday | 3 |
| 2 | **Follow-ups** | Elena still hasn't sent the template spec | Message her; task → Tue Nov 3 | 2 |
| 3 | **Projects** | `DB migration`, `CI revamp`: search the name → tasks exist ✓. `Access review` (On Hold): two `Chase` ✓. **⚠️ on `SLO rollout`** (Next check was Oct 23): nothing to do before January → new date Dec 4. `Event Bus upgrade`: Decision accepted → `Next` → `Now`; first task created, *Next check* Nov 6 kept | Statuses and dates updated | 3 |
| 4 | **New lines** | 9 new unlinked lines in the Weekly note's *This week's lines* | 5 Keep (press Link) · 2 Act · 1 Graduate · 1 Toss | 4 |
| 5 | **Old lines** | *Five weeks ago* shows empty embeds: the system is only five weeks old, so no daily note is 30 days old yet | Nothing to do (first slice arrives Nov 13) | 0 |
| 6 | **Next week** | Calendar is full Wednesday and Thursday | Book Tuesday 14:00–14:45 as the focus block for the cutover runbook | 3 |
| 7 | **Close** | A sticky note with a vendor name | Into today's daily note | 1 |
| | | | **Total** | **16** |

**A bad week** (Friday Nov 6; a customer escalation took Wednesday and Thursday)

| # | Item | What you do | Min |
|---|---|---|---|
| 1 | **Tasks** | 19 tasks, over the ~15 rule of thumb → push four low-value ones to the next week | 3 |
| 2 | **Follow-ups** | Send the one nudge that is due | 2 |
| 3–7 | Everything else | **Skipped on purpose.** 11 unlinked lines, below the ~30 threshold | 0 |
| | **Minimum review** | | **5** |

Next Friday: the normal seven items, with no catch-up.

**Focus block.** Each Tuesday 14:00–14:45 is blocked in the calendar for the week's most important item (this week: the cutover runbook). On the bad week it moved to Monday, and nothing else changed.

```mermaid
gantt
    title Time spent on the system, one week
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

## 14. Where one fact lives

The same real-world event, in the one place it belongs.

| Fact | Lives in | Not in |
|---|---|---|
| "Cobalt agreed to a 4h freeze" | **Decisions** (the record), project page (a one-line mention) | Todoist (the task is checked, then gone) |
| "I must tell Beacon about it" | **Todoist** | The daily note |
| "Vendor X renewal is Jan 15" | **Daily note** (a line, linked to Atlas) | Todoist title (it's information, not an action) |
| "Chase Vendor X for the audit report" | **Todoist** | The daily note |
| "Core DB SLO is 99.95%" | **Service Catalog** page | Metrics page (that holds *readings*, not definitions) |
| "Error budget 40% left" | **Observability tool** (the source); Metrics page (a snapshot) | Service page |
| "Kubernetes is behind" | **Risks and Debt** | Service page prose |
| "Today's three priorities" | **Notebook** | Todoist (the tasks live there; the shortlist is paper) |

---

## 15. Build the core in about 40 minutes

Order matters: each step uses the one before.

| Step | Time | What you do |
|---|---|---|
| 1 | 5 min | **Install and set up the vault.** On Android choose device storage, not app storage. Turn on the core plugins (Daily notes, Templates, Bases, Properties, Backlinks, Search, Quick switcher, Bookmarks, Note composer). Install **Templater**. Daily notes: folder `Daily`, format `YYYY-MM-DD`, template `_Templates/Daily` (one empty bullet) |
| 2 | 5 min | **Team notes**: Atlas, Beacon, Cobalt and **Org-wide** (`type: team`, `full_name`). Create `_Bases/Team view.base` and put the three embeds in the `_Templates/Team` template |
| 3 | 5 min | **Capture paths**: Android: Daily note widget on the first home screen (QuickDaily if you want the floating window); iPhone: Quick Capture to today's daily note; desktop: a hotkey for *Open today's daily note*. Choose sync: Obsidian Sync or Syncthing-Fork |
| 4 | 5 min | **Todoist**: two containers, three saved filters (`overdue \| today`, `due before: in 7 days`, `search: Chase`) |
| 5 | 5 min | **Projects**: `_Templates/Project` (Objective / Context / Assumptions / Plan / Decisions / Links) and `_Bases/Projects.base` with the `Check` formula and the three views |
| 6 | 5 min | **People, 1:1s, Meetings**: three templates with their `type` and link properties |
| 7 | 5 min | **Bookmarks and Home**: five bookmarks, `Home.md` with the *Needs a look* embed and the team links; the folders of the vault tree in section 2 |
| 8 | 5 min | The `_Templates/Weekly` template (Templater loop), and the recurring Todoist task **`Weekly review`** at a fixed time with the agenda from Part 10 of the full guide pasted into its description, plus a calendar block of 30+ min for your most important thing |
| — | later | **Optional record types** (Service Catalog, Roadmap, Decisions, Risks and Debt, Radar…) **only** when the test in Part 9 says so; `Health.base` once the vault has a few months in it. Sections 7–9 show what they look like; none is required |

---

## 16. Health checks

Run these inside the weekly review (items 1–5) or whenever something feels off. Each takes under a minute.

| Check | How | Healthy | Fix when not |
|---|---|---|---|
| Unlinked lines | The Weekly note's *This week's lines*: any line without `[[…]]` | None after Friday | Triage (Keep when in doubt: press Link) |
| Stale follow-ups | Todoist filter `search: Chase` and `overdue` | None overdue | Message, reschedule, or drop |
| Orphan tasks | Search `#Work` for tasks that clearly belong to a project but lack its name | None | Add the project name |
| Unwatched projects | Each `Now` project in `Projects.base` | An open task (search its name in Todoist) **or** a future `next_check` | Create the next task, set a date, or move to `On Hold` |
| Warnings | `Projects.base`, view *Needs a look* (embedded in `Home`) | An empty view | New date, clear it, or `On Hold` / `Done` |
| Property typos | `Health.base`: projects with a `status` outside the list | 0 rows | Fix the spelling |
| Notes with no team | `Health.base`: any note with a `type` and an empty `team` | 0 rows | Add the team, or `[[Org-wide]]` |
| Stale services | Service Catalog sorted by modified date, oldest first | Oldest under ~6 months | Review or set `Deprecated` |
| Open high risks | Risks and Debt: open and high impact | Each has an action, `Accepted`, or `Closed` | Decide |
| SLO gaps | Service Catalog: Critical and SLO = Missing | 0 rows | Draft the SLO |
| Bookmarks | Count them | 6 or fewer | Remove the least-clicked |

When something fails twice in a row, don't add structure. Remove something.
