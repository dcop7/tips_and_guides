# Cheatsheet — Quick Reference (Obsidian edition)

A one-page companion to `personal-productivity-system-obsidian.md` (the full guide) and `example-workspace-obsidian.md` (everything filled in with dummy data). Read the full guide for the reasoning; use this when you already know the system.

---

## The idea in one screen (works with any tools)

**Four kinds of things, four places**

| Kind | Place (this guide) | Any tool that can… |
|---|---|---|
| **Actions** (do, chase, verify) | Todoist | add a task by phone in seconds, with date and time typed in words, and remind you |
| **Information** (heard, decided, learned) | **A line in today's daily note** (Obsidian) | take one line in two taps, search, link to a team or project later |
| **Today** (focus) | Paper notebook | be used without notifications; disposable |
| **Structure** (projects, teams, people, systems) | Obsidian notes with properties, shown in **Bases** | hold records with fields, filters and links |

**The loop:** capture instantly and unsorted → **one weekly review** gives every line a fate → nothing ages in the middle.

**Eight ideas**

1. Capture without classifying.
2. Two inboxes: actions and information. Never mixed.
3. One home per thing; link by name, don't copy.
4. Name things in whole words; refer to a project by its own name everywhere.
5. The weekly review is the engine (20 min, one agenda; 5-min minimum for bad weeks).
6. Every line ends somewhere: Act · Keep · File · Graduate · Toss.
7. Structure is earned: rule of three; start with five record types.
8. Limit commitments by looking: capacity check + one protected focus block per week.

**Start small:** week 1 = Todoist + daily note + weekly review. Week 3 = Projects base + team notes. Later = People, 1:1, Meetings. Optional record types only on need.

---

## Where does this go?

```mermaid
flowchart TD
    A[Something needs your attention] --> B{What kind of thing?}
    B -->|"I must DO something"| T[("📋 Todoist")]
    B -->|"Today's focus"| N[("📓 Notebook")]
    B -->|"I heard / learned / noticed something"| No[("📝 Line in today's daily note")]
    B -->|"Structured, recurring kind of record"| DB[("🗂️ Note with properties + a base")]
```

| If it's… | It goes to |
|---|---|
| An action | Todoist |
| Today's top 3 | Notebook (shortlisted from Todoist) |
| Anything you heard, saw or thought — even half-formed | **A line in today's daily note** (nothing filed) |
| An idea | The line, tag `#idea` |
| A vague worry or a rough decision | The line, tag `#risk` / `#decision`; graduates on Friday if it recurs |
| A project plan | The project's note, as plain text |
| Didn't happen today | Notebook `→`, stays in Todoist |
| No longer needed | Notebook `✕`, delete in Todoist |

---

## Todoist

| Element | Value |
|---|---|
| Containers | `#Personal` · `#Work` (single words, so quick-add reads them) |
| What goes in | **Only things that need an action or a reminder.** A project with nothing to do today has no task |
| Project name | At the end of the title when it belongs to a project, optional |
| Naming | Start with a verb |
| Follow-ups | Start with **Chase** and give a date |
| Priority | `p1`–`p3` only when true — also marks commitments you must not drop |
| Labels | None |

| Container | Example |
|---|---|
| `#Work` | `Verify rollback test passed in staging (DB migration) p1` · `Email Ana about the offsite agenda` |
| `#Personal` | `Renew gym membership` |

**Project name:** no code to memorise. Put the project's own name, as you'd say it, in brackets at the end of the title: `(DB migration)`. In the vault it is the note's file name, so unlinked mentions find it. Forgot it? Capture without it and add it at the weekly review.

**Three saved filters**

| Name | Query |
|---|---|
| Today | `overdue \| today` |
| Due in 7 days | `due before: in 7 days` |
| Follow-ups | `search: Chase` |

**Subtasks** decompose one concrete task (a document with three steps). They never mirror the project plan.

```
☐ Prepare cutover runbook (DB migration)        Fri
    ☐ Collect failover steps from Ana
    ☐ Draft the runbook
    ☐ Review with the Atlas on-call
```

**Quick-add:** `Chase Ana for replication lag numbers (DB migration) #Work tue`

> **Verify in-app:** free-plan subtask due dates; project-name search in Todoist. See "Things to verify" in the full document.

---

**Projects without tasks:** Todoist holds only actions. A project's `next_check` date shows ⚠️ in the **Check** column of `Projects.base` once it has passed. Bases has **no row colour**, so the *Active* view **groups by Check** (⚠️ band on top), and the *Needs a look* view lists only the warning rows — embed it in `Home` and the Weekly note: **empty = nothing to do**. Resolve each ⚠️ in the weekly review — new date, clear the date, or set `On Hold` / `Done`. Every `Now` project needs an open task or a future `next_check`. Need a nudge at a specific time? Make it a Todoist task.

## Notebook

Stays because it is a place to think away from the computer (no email, no notifications) and to draw — a personal choice, not a research claim.

| Symbol | Meaning | Evening action |
|---|---|---|
| `□` | Picked this morning | — |
| `✓` | Done | Already checked in Todoist |
| `→` | Still open | Nothing, stays in Todoist |
| `✕` | No longer needed | Delete in Todoist |

Big 3 = a shortlist from Todoist, not a second task system. The page dies at midnight.

---

## The daily note (Obsidian inbox)

**Template `_Templates/Daily`:** one empty bullet `- `. Nothing else, so the cursor has nowhere to go but the line.

| Rule | Detail |
|---|---|
| One line per bullet | Don't file, don't link at capture |
| Shape | `Team: the thing (Project name)` — team prefix and project name are optional plain text |
| Capture paths | Android: **Daily note widget** on the home screen (backup: Quick Settings tile, app-icon shortcut; QuickDaily is third-party). iPhone: Quick Capture to today's daily note. Desktop: hotkey for *Open today's daily note*. Needs "All files" access on Android |
| Searching | `line:(atlas freeze)` = both words on one line; `tag:#idea`; quotes for exact phrases. Whether `migr` finds `migration` is **unverified** — write whole words |
| Don't put here | Actions (→ Todoist), meetings (→ the meeting note), 1:1 content (→ 1:1 note), secrets (→ password manager) |

| Where to look | What it is |
|---|---|
| Today's daily note | Today's captures |
| **Weekly note** (Templater) | Embeds the last 7 daily notes + days 30–36 ago + the *Needs a look* view |
| A team or project note → **Backlinks** | *Linked mentions* (done) and *Unlinked mentions* (to triage) |
| Search `#idea` | Ideas, quarterly review |

**Friday triage: five fates** — a line with no `[[link]]` is one you haven't triaged yet

```mermaid
flowchart LR
    R["Line in this week's notes"] --> A["Act → Todoist task, delete line<br/>(two-minute rule here)"]
    R --> K["Keep → press Link on the team / project note"]
    R --> F["File → move under a dated heading in the page"]
    R --> G["Graduate → Extract selection into a note from a template"]
    R --> T["Toss → delete"]
```

**Old lines (item 5, five weeks later):** each kept line gets one more look.

| Fate | When | Do |
|---|---|---|
| **File** | Lasting info that belongs somewhere | Move the line into the team / project / 1:1 / meeting / Resources page, or a record |
| **Leave** | Useful, nowhere better yet | Nothing — an old daily note is already out of every view |

There is no *Archive* fate for lines. Hesitating more than five seconds? **Keep** it: press Link on the team note. Use `[[Org-wide]]` for cross-team lines, so *no link* always means *not triaged yet*.

---

## Graduation ladder (rule of three)

| Stage | Trigger |
|---|---|
| 1. A line | The first time |
| 2. A tag + a search | Three similar lines |
| 3. A record type | Three real notes, same shape, and you filter them |

Two record types with the same shape are one record type. If the real data lives elsewhere, link, don't copy.

---

## PARA (Obsidian)

| Category | Rule of thumb |
|---|---|
| **Projects** | Has an end, several sessions of work |
| **Areas** | Ongoing, never ends |
| **Resources** | Reference, no responsibility |
| **Archive** | Inactive, never deleted |

Light folders; the real filtering is by the `type` property, so moving a note never breaks a view. Never create an empty folder, tag or record type before real content exists.

---

## Record type or page?

| Question | Page | Record type |
|---|---|---|
| How many items? | Few, stable | Many or growing |
| Same properties? | No | Yes |
| Filter / sort / compare? | No | Yes |
| Repeats? | No | Yes |

Two or more on one side decides. Tie → keep what you have.

| Property | Use when |
|---|---|
| Text with a fixed list | A status (there is **no Select**: put the default in the template) |
| List | Several values: `team: ["[[Atlas]]"]` |
| Link | A connection you want from both sides |
| Date | A real date |
| `file.ctime` / `file.mtime` | Free and automatic: prefer to a manual date |

---

## The vault

```
Vault/
├── Home.md           ← front door: "Needs a look" view + team links
├── Daily/            ← 2026-12-07.md …  (the inbox)
├── Weekly/           ← 2026-12-04.md …  (the review)
├── Projects/         ← one note per project
├── Areas/  Teams/ · People/ · 1-1s/ · Meetings/
├── Resources/        ← runbooks, house rules, "Metrics I watch"
├── Archive/          ← notes with no status of their own
├── _Templates/
└── _Bases/           ← Projects.base · Team view.base · Health.base
```

**Bookmarks (max 6):** Home · Today · Projects.base · Weekly (latest) · Atlas / Cobalt.

**Plugins:** core — Daily notes, Templates, Bases, Properties, Backlinks, Search, Quick switcher, Bookmarks, Note composer. Community — **Templater** only. No Dataview (Bases covers the views; tasks live in Todoist), no two-way Todoist sync.

**Sync:** Obsidian Sync (US$4/month billed annually; check € at checkout) or free **Syncthing-Fork** on Android (vault on device storage, not app storage).

```mermaid
graph TD
    Teams[("⭐ Team notes")] --- Lines["Inbox lines (Backlinks)"]
    Teams --- Projects[("⭐ Projects")]
    Teams --- People[("People")]
    Teams -.- SC[("Service Catalog (optional)")]
    Teams -.- RM[("Roadmap (optional)")]
    People --- OO[("1:1 notes")]
    Projects --- RM
    SC -.- RD[("Risks and Debt (optional)")]
```

---

## Seeing everything about one team

| Want | Do |
|---|---|
| What is linked to the team | Open its note: Backlinks lists linked and unlinked lines |
| Projects, People, Meetings of that team | `![[Team view.base#Projects]]` etc. in the team template. Filter `team.contains(this)` — one base serves every team. **Unverified**: check on one team first |
| New teams get it automatically | Put the three embeds in the team template |
| Projects grouped by team | A list property gives a project with two teams **one combined group** |

---

## All record types at a glance

**Core (five, plus the inbox lines) — the base, always**

| Record type | Key properties | One-liner |
|---|---|---|
| **Lines** (daily notes) | Link to team / project | The information inbox |
| **Projects** | **Check** (⚠️ formula), `status`, `priority`, `next_check`, `target`, `team` | Anything with an end; default note template |
| **Teams** | file name, `full_name`, `aka` | The hub; includes **Org-wide**. Every note has a team (`[[Org-wide]]` if for all) |
| **People** | `team`, `role` | Who you work with |
| **1:1s** | `person`, `team` | One note per person, grows forever |
| **Meetings** | `meeting_type`, `project`, `team` | One note per series |

**Projects.base column order:** name → Check → status → priority → next check → target → team. Views: *Active* (grouped by Check), *Needs a look*, *Done*.

```yaml
formulas:
  Check: 'if(next_check && next_check < today() && status != "Done", "⚠️", "")'
```

**Optional — only when needed (rule of three). Structures are in Part 9 of the full document; filled-in samples in `example-workspace-obsidian.md`**

| Record type | Verdict | Key properties |
|---|---|---|
| **Service Catalog** | Yes, if you own systems | team, category, criticality, status, SLO; SLO section in the note |
| **Roadmap** | Yes, if you set direction across teams | horizon, year, status, theme, team, related project |
| **Decisions** | Yes | status, team, confidence, superseded by, date |
| **Risks and Debt** | Yes (one type, `type` = Risk / Issue / Debt) | impact, likelihood, effort, status, system |
| **Technology Radar** | Conditional | quadrant, ring (Adopt / Trial / Assess / Hold), team |
| SLOs & Reliability | **No** | Property + section on the service note |
| KPIs & Metrics | **No** | One note: *Metrics I watch* |
| Technical initiatives | **No** | Roadmap → Projects |
| Incidents / postmortems | **No** | Link to the official one |
| Runbooks | **No** | Notes in Resources |
| Hiring / OKRs | Out of scope | — |
| Dependencies / assumptions | **No** | Project note + `Chase` task |

Test for an optional record type: **three or more notes of the same shape that I want to filter.**

---

## Closing things out

| Thing | How |
|---|---|
| A **Project** | `status: Done`, stays in the vault (the *Done* view) |
| A **Service** | `status: Deprecated` (`Legacy` stays visible) |
| A **Decision** | `Superseded` + link to the newer one |
| A **Risk / Debt** | `Closed` or `Accepted` |
| A **Radar** item | Move the ring, don't delete |
| An **idea** (line) | Drop it, or it becomes a project note |
| A plain **note** with no status | Move to `Archive/` (links update automatically) |

Notes with a status: change the status. Don't move the note.

---

## Rituals

```mermaid
flowchart LR
    M["🌅 Morning<br/>2 min"] --> D["☀️ During day<br/>capture"] --> E["🌙 Evening<br/>2 min"] --> F["📅 Weekly review<br/>20 min"]
    F -.-> M
```

| When | Do |
|---|---|
| Morning | *Due in 7 days* → pick the Big 3 |
| During the day | Capture to the daily note or Todoist, nothing else |
| Evening | `✓` `→` `✕`; delete `✕` in Todoist |
| **Weekly review** | One recurring task; its description is the agenda below |

**The weekly review (one meeting with yourself, ~20 min)** — start by creating the Weekly note (Templater)

| # | Item | Do | Min |
|---|---|---|---|
| 1 | **Tasks** | *Due in 7 days*: do / reschedule / delete overdue. **Capacity check:** over ~15? push the least important out | 3 |
| 2 | **Follow-ups** | Send due nudges, set next date, close what arrived | 2 |
| 3 | **Projects** | The ⚠️ band in the Weekly note's Projects embed. Resolve each: new `next_check` / clear it / `On Hold` or `Done`. Each `Now` needs an open task or a future `next_check` | 3 |
| 4 | **New lines** | This week's days in the Weekly note: Act / Keep / File / Graduate / Toss | 4 |
| 5 | **Old lines** | Five weeks ago in the Weekly note: File / Leave | 3 |
| 6 | **Next week** | Pick ONE thing for a 30+ min focus block; book it | 3 |
| 7 | **Close** | Anything loose → Todoist or today's daily note | 1 |

| Situation | Do |
|---|---|
| **Bad week** | Items 1 and 2 only (5 min) |
| **Skipped a week** | Don't catch up; if unprocessed lines pass ~30, run item 4 twice that week |
| **Takes too long** | Cut, don't extend |
| **Later add-ons** (only after the record types exist) | First review of the month: Risks and Debt · Metrics note · Service Catalog by oldest modified. First of the quarter: Decisions · Radar · Roadmap · `#idea` search |

---

## Designing any new record type

1. Few properties: only what you'll filter or sort by.
2. Right type per field (list for several values, text with a fixed vocabulary for a state, link only for two-sided views).
3. The file name identifies the note alone.
4. Rich content → note body.
5. Two or three views: daily filtered, needs-attention, unfiltered audit.
6. `file.ctime` / `file.mtime` before manual dates.
7. Name the concrete question it answers *today*. No answer, no record type.
8. Notes needing very different properties → split, or it isn't a record type.
9. Same shape as an existing record type → merge.
10. When it fails twice, remove something before adding something.

---

## A one-screen example (full version in `example-workspace-obsidian.md`)

| Where | What |
|---|---|
| Daily note (Tue) | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` |
| Friday triage | Graduate → a Decision note, `status: Accepted` |
| Projects | `Event Bus upgrade` moves `Next` → `Now` |
| Todoist | `Draft the event contract template (Event Bus upgrade)` in `#Work` |
| Todoist | `Chase Vendor X for the audit report (Access review)` in `#Work`, shown by the Follow-ups filter |
| Notebook | `→ Draft the event contract template (Event Bus upgrade)` |

---

## Verify in-app first

`next_check < today()` · grouping by a formula · `team.contains(this)` · `![[Projects.base#Active]]` · partial-word search · Templater `-i` offsets · Android widget cursor · Todoist `search:` with brackets.
