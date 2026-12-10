# Example Workspace — the whole system, filled with dummy data (Joplin edition)

A companion to `personal-productivity-system-joplin.en.md`. Read it like a folder of screenshots: every screen of the system, populated, for one fictional company (**Acme**, three platform teams, about twenty engineers). Nothing here is real.

**"Today" is Monday, October 26, 2026.** The Inbox notes cover October 19–23; Todoist shows the state on Monday morning.

The text is in English; the names of notebooks, tags, templates and fields are the same as in the other editions. The "generated" tables are the output that the Note Overview plugin writes into the note, and **they were not tested** on a real installation: the exact format may vary.

## Contents

1. [Cast and vocabulary](#1-cast-and-vocabulary)
2. [The Joplin tree](#2-the-joplin-tree)
3. [The Inbox: one note per line](#3-the-inbox-one-note-per-line)
4. [Friday triage, step by step](#4-friday-triage-step-by-step)
5. [Teams, people, 1:1s and meetings](#5-teams-people-11s-and-meetings)
6. [Projects](#6-projects)
7. [Reference, Books and Household](#7-reference-books-and-household)
8. [Todoist and notebook](#8-todoist-and-notebook)
9. [A full week](#9-a-full-week)
10. [Where one fact lives](#10-where-one-fact-lives)
11. [Build the core in about 40 minutes](#11-build-the-core-in-about-40-minutes)
12. [Health checks](#12-health-checks)

---

## 1. Cast and vocabulary

| Team | Full name | Lead | Owns |
|---|---|---|---|
| **Atlas** | Platform Infrastructure | Ana Reyes | Databases, messaging, Kubernetes |
| **Beacon** | Data Platform | Chloe Martin | Warehouse, pipelines |
| **Cobalt** | Developer Experience | Elena Rossi | CI, build |
| **Org-wide** | Cross-team | — | What does not belong to a single team |

| Project name | What it is | Status (tag) | Check (to-do date) |
|---|---|---|---|
| `DB migration` | Core DB migration | `status-now` | 30 Oct |
| `CI revamp` | CI pipeline revamp | `status-now` | 2 Nov |
| `Event Bus upgrade` | Event Bus upgrade | `status-next` | 9 Nov |
| `SLO rollout` | SLO rollout | `status-next` | 16 Nov |
| `Cost review` | Cloud cost review | `status-later` | 1 Dec |
| `Access review` | Access review | `status-hold` | 19 Oct (overdue) |
| `DR test` | DR failover test | (completed) | — |

| Word | Meaning | Example |
|---|---|---|
| **Project name** | The project's name, as you say it, in brackets at the end of a title | `(DB migration)` |
| **Chase** | Verb for "I am waiting on someone" | `Chase Ana for replication lag numbers (DB migration)` |
| **Graduate** | Take a note out of the Inbox and create a record from a template | Note → Decision |

---

## 2. The Joplin tree

```
Notebooks (all top-level, no sub-notebooks)
├── Inbox          one note per captured line
├── Projects       DB migration · CI revamp · Event Bus upgrade · SLO rollout
│                  Cost review · Access review · DR test           (to-do notes)
├── Teams          Atlas · Beacon · Cobalt · Org-wide
├── People         Ana Reyes · Ben Okafor · Chloe Martin · Dev Patel · Elena Rossi
├── 1-1s           1-1 Ana · 1-1 Ben · 1-1 Dev
├── Meetings       Platform weekly sync · Monthly reliability review
├── Reference      Postgres: backup and restore · Linux: systemd and logs
├── Books          Designing Data-Intensive Applications · The Phoenix Project
├── Household      Home insurance · Electricity contract · School calendar
├── Archive        (2025)
└── Templates      Project · Team · Person · 1-1 · Meeting series · Reference · Book · Household item

Tags (no hierarchy)
status-now · status-next · status-later · status-hold
team-atlas · team-beacon · team-cobalt · team-org
linux · postgres · book-want · book-reading · book-read · template
```

**Favorites** (five): `Home` · `Inbox` · `Projects` · `Weekly review` (the latest) · `Atlas`.

**The `Home` note** (the only one you open every day):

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

What the plugin writes under the first block, on 26 October:

| Status | Due | Title | Tags |
|---|---|---|---|
| ⚠ | 19/10/2026 | Access review | status-hold, team-atlas |
| ☐ | 30/10/2026 | DB migration | status-now, team-atlas |
| ☐ | 02/11/2026 | CI revamp | status-now, team-cobalt |

When the table is empty, the day is fine.

---

## 3. The Inbox: one note per line

Each line is a **new note** in the `Inbox` notebook. The title is the line; the body is usually empty. The notebook's list, by creation date, is the inbox.

| Created | Note title | Where it was captured |
|---|---|---|
| Mon 19 Oct | Atlas: cutover rehearsal needs a 4h freeze window (DB migration) | Desktop |
| Mon 19 Oct | Ana says replication lag is under 2s on staging (DB migration) | Desktop |
| Tue 20 Oct | CI cache hit rate dropped after the runner upgrade (CI revamp) | Desktop |
| Tue 20 Oct | Decision: keep one team-owned Event Bus cluster for now (Event Bus upgrade) | Desktop |
| Wed 21 Oct | Chloe asked for a read replica for the warehouse team | Android (new note) |
| Wed 21 Oct | Risk: the access review owner left, no replacement yet (Access review) | Desktop |
| Thu 22 Oct | pg_dump with --jobs is much faster on the new host | Desktop |
| Thu 22 Oct | Elena wants a retro on the CI flaky tests (CI revamp) | Desktop |
| Fri 23 Oct | Idea: dashboard for deploy freeze windows | Android (new note) |
| Fri 23 Oct | Book: finished the first half of Designing Data-Intensive Applications | Android (new note) |

Nothing was classified at the time. The notes made on Android are **new notes**, not edits to old notes.

---

## 4. Friday triage, step by step

Friday, 23 October, 16 minutes.

| Note | Fate | What I did |
|---|---|---|
| Cutover rehearsal needs a 4h freeze window | **File** | Pasted the line into `DB migration`, *Notes* section. Deleted the Inbox note |
| Replication lag under 2s on staging | **File** | Same |
| CI cache hit rate dropped | **Act** | Todoist: `Check CI cache config after runner upgrade (CI revamp)` |
| Keep one Event Bus cluster for now | **Graduate** | Decision. Created the note `Decision: single Event Bus cluster` (inside `Event Bus upgrade`, *Decisions* section) |
| Read replica for the warehouse team | **Act** | Todoist: `Ask Chloe for the read replica requirements (Cost review)` |
| Access review owner left | **File** | Pasted into `Access review`, *Risks* section |
| pg_dump with --jobs is faster | **Graduate** | Third time I have gone looking for this. Note `Reference: Postgres: backup and restore` |
| Retro on CI flaky tests | **Act** | Todoist: `Schedule a CI flaky tests retro with Elena (CI revamp)` |
| Dashboard for deploy freeze windows | **Keep** | Stays one more week |
| Book: DDIA first half | **File** | Pasted into `Designing Data-Intensive Applications` |

**Rule of three in action**: `pg_dump` showed up three times in my searches, so it became a note in `Reference`.

The Inbox was left with **one note** (the dashboard). Next Friday you decide: it becomes a project, or it is deleted.

---

## 5. Teams, people, 1:1s and meetings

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

Result:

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

### 1:1: `1-1 Ana` (one note, never recreated, tag `team-atlas`)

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

New meetings go **at the top**. Edit on the desktop.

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

## 6. Projects

Each project is a **to-do note** in `Projects`. The due date is the **Next check**; "completed" is Done; the tags say status and team.

### `DB migration` (to-do, due 30 Oct, tags: `status-now`, `team-atlas`)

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

### `Access review` (to-do, due 19 Oct, tags: `status-hold`, `team-atlas`)

```markdown
## Goal
Review production access every quarter.

## Risks
- The access review owner left, no replacement yet.

## Notes
- 2026-10-23: Owner left; waiting on the new security lead.
```

This is the row with ⚠ in "Needs a look". The review's decision: either you tidy up the date, or you move it to `status-later`.

### `Event Bus upgrade` and `CI revamp`

They follow the same template. `CI revamp` (due 2 Nov, `status-now`, `team-cobalt`) receives the line "Elena wants a retro on the CI flaky tests" in the *Notes* section.

### When a project closes

`DR test` is completed. You mark the to-do as completed, remove the status tag and **move the note to `Archive`**. In Joplin, unlike Capacities and Obsidian, moving is natural.

---

## 7. Reference, Books and Household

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

The renewal reminder **does not live here**: it is in Todoist (`Review home insurance renewal`, 1 Feb, with a link to the note).

---

## 8. Todoist and notebook

**Todoist, Monday morning**

```
#Work
  Chase Ana for replication lag numbers (DB migration)                  Tue
  Check CI cache config after runner upgrade (CI revamp)                Wed
  Schedule a CI flaky tests retro with Elena (CI revamp)                Fri
  Ask Chloe for the read replica requirements (Cost review)            Mon next
#Personal
  Review home insurance renewal                                         1 Feb
```

Three pinned filters: **7 days**, **Chase** (waiting for someone) and **no date**.

**Notebook, Monday**

```
Mon 26 Oct
Big 3:
 □ Verify the rollback test passed
 □ Review the migration freeze calendar
 □ Reply to Chloe about the read replica
```

---

## 9. A full week

| Day | What happens |
|---|---|
| **Monday** | Notebook: the three for the day. Todoist 7 days. I open `Home`: three rows in *Needs a look*. Platform weekly sync: notes in the series note |
| **Tuesday** | New note in `Inbox` on the desktop: "CI cache hit rate dropped...". Action to Todoist |
| **Wednesday** | On the phone, a **new note** in `Inbox` ("read replica"). I sync before leaving the app |
| **Thursday** | 1:1 with Ana: I add the dated section at the top of `1-1 Ana`, **on the desktop**. Action to Todoist |
| **Friday** | Review (16 min): Todoist, `Home`, Inbox triage, 1:1s, capacity, sync on all devices, check whether a `Conflicts` notebook exists |
| **Monthly** | Export JEX and Markdown |

---

## 10. Where one fact lives

| Fact | Home | How to find it |
|---|---|---|
| "Chase Ana for the lag numbers" | Todoist | Chase filter |
| "Cutover needs a 4h freeze window" | `DB migration` note, *Notes* section | Search for "freeze window" |
| "Ana prefers short written updates" | `Ana Reyes` note | Search or `Atlas` |
| "Keep one Event Bus cluster for now" | `Event Bus upgrade`, *Decisions* section | Search "Event Bus" |
| `pg_dump -Fd -j 4` | `Reference: Postgres: backup and restore` | Search "pg_dump" |
| Insurance renewal | Todoist (reminder) and `Household` (details) | Search "insurance" |

Every fact has **one** home. The rest is a link or a search.

---

## 11. Build the core in about 40 minutes

1. **5 min**: install Joplin on the desktop and on Android. On the desktop, connect Dropbox and **E2EE with an empty vault**. Same password on Android.
2. **5 min**: install Templates, Note Overview, Quick Links, Automatic Backlinks, Favorites.
3. **5 min**: create the top-level notebooks from section 2 and the status and team tags.
4. **10 min**: create the templates in `Templates` (at least Project, Team, Person, 1-1).
5. **5 min**: create the `Home` note with the three blocks and pin it in Favorites.
6. **5 min**: create one Team and one Project (to-do with a date and tags) and confirm that "Needs a look" shows it.
7. **5 min**: create a note on Android, sync, see it on the desktop; and the other way round.

After this, **do the guide's conflict test** (section 14) before you migrate everything.

---

## 12. Health checks

Once a month, 10 minutes:

- [ ] Does the Inbox have fewer than ten notes?
- [ ] Is "Needs a look" empty, or are its rows justified?
- [ ] Any project with no check date?
- [ ] Is there a `Conflicts` notebook? (Check on Android too.)
- [ ] Any completed project still outside `Archive`?
- [ ] This month's export done (JEX and Markdown)?
- [ ] Did the plugins update without breaking Note Overview blocks?
- [ ] Is the E2EE password in the password manager?
- [ ] A tag that answers no question? Delete it.
