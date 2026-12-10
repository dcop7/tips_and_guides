# Cheatsheet — Quick Reference (Capacities edition, free plan)

A one-page companion to `personal-productivity-system-capacities.md` (the full guide) and `example-workspace-capacities.md` (everything filled in with dummy data). Read the full guide for the reasoning; use this when you already know the system.

> **Know before you start:** this edition runs on the **free Basic plan** and uses nothing from Pro. Saved and embedded queries are Pro; on every plan you can still filter and sort a type dashboard. So the review reads a **sorted dashboard**, not a saved list. Pro would add one saved query (end of the sheet).

---

## The idea in one screen (works with any tools)

**Four kinds of things, four places**

| Kind | Place (this guide) | Any tool that can… |
|---|---|---|
| **Actions** (do, chase, verify) | Todoist | add a task by phone in seconds, with date and time typed in words, and remind you |
| **Information** (heard, decided, learned) | **A line in today's daily note** (Capacities) | take one line in two taps, search, link to a team or project later |
| **Today** (focus) | Paper notebook | be used without notifications; disposable |
| **Structure** (projects, teams, people, systems) | Capacities **objects** with properties | hold records with fields, filters and links |

**The loop:** capture instantly and unsorted → **one weekly review** gives every line a fate → nothing ages in the middle.

**Eight ideas**

1. Capture without classifying.
2. Two inboxes: actions and information. Never mixed.
3. One home per thing; link by name, don't copy.
4. Name things in whole words; refer to a project by its own name everywhere.
5. The weekly review is the engine (20 min, one agenda; 5-min minimum for bad weeks).
6. Every line ends somewhere: Act · Keep · File · Graduate · Toss.
7. Structure is earned: rule of three; start with four object types.
8. Limit commitments by looking: capacity check + one protected focus block per week.

**Start small:** week 1 = Todoist + daily note + weekly review. Week 3 = Project and Team objects. Later = People, Meetings. Optional object types only on need.

---

## Where does this go?

```mermaid
flowchart TD
    A[Something needs your attention] --> B{What kind of thing?}
    B -->|"I must DO something"| T[("📋 Todoist")]
    B -->|"Today's focus"| N[("📓 Notebook")]
    B -->|"I heard / learned / noticed something"| No[("📝 Line in today's daily note")]
    B -->|"Structured, recurring kind of record"| DB[("🗂️ Capacities object")]
```

| If it's… | It goes to |
|---|---|
| An action | Todoist (not Capacities Tasks) |
| Today's top 3 | Notebook (shortlisted from Todoist) |
| Anything you heard, saw or thought — even half-formed | **A line in today's daily note** (nothing filed) |
| An idea | The line, starting `Idea:` (tag `idea` at triage) |
| A vague worry or a rough decision | The line, starting `Risk:` / `Decision:`; graduates on Friday if it recurs |
| A project plan | The Project object's page, as plain text |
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

**Project name:** no code to memorise. Put the project's own name, as you'd say it, in brackets at the end of the title: `(DB migration)`. In Capacities it is the Project object's title. Forgot it? Capture without it and add it at the weekly review.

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

**Projects without tasks:** Todoist holds only actions. A Project's *Next check* date is read in the weekly review: open the Project dashboard, hide `Done`, **sort by *Next check***, and read down until the dates are in the future. There is no ⚠️ column, no row colour and (on Basic) no saved query: **the order is the signal**. Resolve each project whose date has passed — new date, clear the date, or set `On Hold` / `Done`. Every `Now` project needs an open task or a future *Next check*: also glance at projects with an **empty** date, which sort away from the top. Need a nudge at a specific time? Make it a Todoist task.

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

## The daily note (Capacities inbox)

**Template:** one empty bullet, loaded from the daily note's `⋯` menu. Nothing else.

| Rule | Detail |
|---|---|
| One line per bullet | Don't file at capture; an `@` mention only if it is free (desktop) |
| Shape | `Team: the thing (Project name)` — team prefix and project name are optional plain text. Kind as a word: `Decision:` `Risk:` `Idea:` |
| Capture paths | Android: **long-press the Calendar tab** = quick note; tap Calendar again = daily note editor; experimental home-screen widgets (Daily Note, Quick Capture; plan unconfirmed). Quick Note Pro and Funnel are Pro, so not used. iPhone: widgets + App Shortcuts, share sheet. Cloud app with offline |
| Searching | Instant; quotes = exact match. Partial words (`migr`) **unverified** — write whole words |
| Don't put here | Actions (→ Todoist), meetings (→ the Meeting object), 1:1 content (→ the Person object), secrets (→ password manager) |

| Where to look | What it is |
|---|---|
| Today's daily note | Today's captures |
| **The calendar** week strip | This week's daily notes, one click each (there is no Weekly page) |
| A Team or Project object | Backlinks: the lines that mention it, with context |
| The tag's page (`idea`, `decision`, `risk`) | Lines you tagged at triage, with context (unverified for blocks) |
| Search `Idea:` | Older ideas, quarterly review |

**Friday triage: five fates** — a line with no `@` mention is one you haven't triaged yet. Nothing lists them for you on Basic: read the week's daily notes

```mermaid
flowchart LR
    R["Line in this week's daily notes"] --> A["Act → Todoist task, delete line<br/>(two-minute rule here)"]
    R --> K["Keep → add the @mention of the Team / Project"]
    R --> F["File → move under a dated heading in the object"]
    R --> G["Graduate → bulk action: turn the block into an object"]
    R --> T["Toss → delete"]
```

**Old lines (item 5, five weeks later):** each kept line gets one more look — open that week's daily notes from the calendar.

| Fate | When | Do |
|---|---|---|
| **File** | Lasting info that belongs somewhere | Move the line into the Team / Project / Person / Meeting object, a Resources page, or a record |
| **Leave** | Useful, nowhere better yet | Nothing — an old daily note is already out of every view |

There is no *Archive* fate for lines. Hesitating more than five seconds? **Keep** it: add the `@`. Use `@Org-wide` for cross-team lines, so *no mention* always means *not triaged yet*.

---

## Graduation ladder (rule of three)

| Stage | Trigger |
|---|---|
| 1. A line | The first time |
| 2. A keyword or tag + a search | Three similar lines |
| 3. An object type | Three real objects, same shape, and you filter them |

Two object types with the same shape are one type. If the real data lives elsewhere, link, don't copy.

---

## PARA (Capacities)

| Category | Rule of thumb |
|---|---|
| **Projects** | Has an end, several sessions of work — a Project object |
| **Areas** | Ongoing, never ends — Team objects |
| **Resources** | Reference, no responsibility — Pages tagged `resource` |
| **Archive** | Inactive — a status or the tag `archive`, never a move |

The type is the folder. Never create an empty type, tag or object before real content exists.

---

## Object type or page?

| Question | Page | Object type |
|---|---|---|
| How many items? | Few, stable | Many or growing |
| Same properties? | No | Yes |
| Filter / sort / compare? | No | Yes |
| Repeats? | No | Yes |

Two or more on one side decides. Tie → keep what you have.

| Property | Use when |
|---|---|
| Label | One value from a fixed list (**a real Select**): Status, Priority, Kind |
| Tag | A theme that crosses types; also usable on a single block |
| Object select | The value is a thing with its own page: Team, Project, Person |
| Date | A real date |
| Created / Last edited (built-in) | Free and automatic: prefer to a manual date |

---

## The space

```
📌 Pinned (max 6)    Home · Projects (dashboard) · Atlas · Beacon · Cobalt
🗂️ Types (sidebar)   Daily notes · Project · Team · Person · Meeting · Page
Home = a Page of plain links (Teams, the Project dashboard, tags)
No Weekly page: the agenda is in the recurring Todoist task
```

```mermaid
graph TD
    Teams[("⭐ Team objects")] --- Lines["Daily-note lines (@mentions)"]
    Teams --- Projects[("⭐ Projects")]
    Teams --- People[("People + 1:1 log")]
    Teams -.- SC[("Service Catalog (optional)")]
    Teams -.- RM[("Roadmap (optional)")]
    Projects --- RM
    SC -.- RD[("Risks and Debt (optional)")]
```

Not used on purpose: Capacities **Tasks**, calendar integration, AI (all Pro) and saved or embedded queries (Pro).

---

## Seeing everything about one team

| Want | Do |
|---|---|
| What is attached to the team | Open its object: the three mirrored properties plus backlinks |
| Projects, People, Meetings of that team | **Two-way linked properties** `Projects`, `People`, `Meetings` on Team, mirroring `Team` on each type. Set once per type; **unverified on Basic**, and with a multi-select Team check one team first |
| Lines about the team | Backlinks on the Team object (the lines you gave an `@`) |
| Hide `Done` projects of one team | Project dashboard: filter by Team and Status (a property list cannot hide `Done`) |
| All projects, sorted | The Project type dashboard (filter and sort work on every plan) |

---

## All object types at a glance

**Core (four, plus the inbox lines) — the base, always**

| Object type | Key properties | One-liner |
|---|---|---|
| **Lines** (daily notes) | `@` mention of Team / Project, optional block tag | The information inbox |
| **Project** | Status, Priority, Next check, Target, Team | Anything with an end; default page template |
| **Team** | Title, Full name, Also known as; mirrored Projects · People · Meetings | The hub; includes **Org-wide**. Every object has a team (`Org-wide` if for all) |
| **Person** | Team, Role | Who you work with — **and their 1:1 log** (Next + dated sections) |
| **Meeting** | Kind, Project, Team | One object per series |

**Project dashboard (a filter and sort you apply each time):** hide `Done`, sort by *Next check* · or filter Status = Done for the record. Column order: Title → Status → Priority → Next check → Target → Team.

**Optional — only when needed (rule of three). Structures are in Part 9 of the full document; filled-in samples in `example-workspace-capacities.md`**

| Object type | Verdict | Key properties |
|---|---|---|
| **Service Catalog** | Yes, if you own systems | Team, Category, Criticality, Status, SLO; SLO section in the page |
| **Roadmap** | Yes, if you set direction across teams | Horizon, Year, Status, Theme, Team, Related Project |
| **Decisions** | Yes | Status, Team, Confidence, Superseded by, Date |
| **Risks and Debt** | Yes (one type, Type = Risk / Issue / Debt) | Type, Impact, Likelihood, Effort, Status, System |
| **Technology Radar** | Conditional | Quadrant, Ring (Adopt / Trial / Assess / Hold), Team |
| SLOs & Reliability | **No** | Property + section on the service page |
| KPIs & Metrics | **No** | One page: *Metrics I watch* |
| Technical initiatives | **No** | Roadmap → Projects |
| Incidents / postmortems | **No** | Link to the official one |
| Runbooks | **No** | Pages |
| Hiring / OKRs | Out of scope | — |
| Dependencies / assumptions | **No** | Project page + `Chase` task |

Test for an optional type: **three or more objects of the same shape that I want to filter.**

---

## Closing things out

| Thing | How |
|---|---|
| A **Project** | `Status → Done`, stays in the space (the dashboard filter hides it) |
| A **Service** | `Status → Deprecated` (`Legacy` stays visible) |
| A **Decision** | `Superseded` + link to the newer one |
| A **Risk / Debt** | `Closed` or `Accepted` |
| A **Radar** item | Move the Ring, don't delete |
| An **idea** (line) | Drop it, or it becomes a Project object |
| A plain **page** | Tag `archive` |

Objects with a Status: change the status. Don't move or delete the object.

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

**The weekly review (one meeting with yourself, ~20 min)** — run from the recurring Todoist task; open the Project dashboard and the calendar

| # | Item | Do | Min |
|---|---|---|---|
| 1 | **Tasks** | *Due in 7 days*: do / reschedule / delete overdue. **Capacity check:** over ~15? push the least important out | 3 |
| 2 | **Follow-ups** | Send due nudges, set next date, close what arrived | 2 |
| 3 | **Projects** | Project dashboard, `Done` hidden, sorted by *Next check*. Resolve each project whose date has passed: new *Next check* / clear it / `On Hold` or `Done`. Each `Now` needs an open task or a future *Next check* | 3 |
| 4 | **New lines** | This week's daily notes (calendar week strip): Act / Keep / File / Graduate / Toss | 4 |
| 5 | **Old lines** | Daily notes of five weeks ago (calendar): File / Leave | 3 |
| 6 | **Next week** | Pick ONE thing for a 30+ min focus block; book it | 3 |
| 7 | **Close** | Anything loose → Todoist or today's daily note | 1 |

| Situation | Do |
|---|---|
| **Bad week** | Items 1 and 2 only (5 min) |
| **Skipped a week** | Don't catch up; if unlinked lines pass ~30, run item 4 twice that week |
| **Takes too long** | Cut, don't extend |
| **Later add-ons** (only after the object types exist) | First review of the month: Risks and Debt · Metrics page · Service Catalog by oldest edit. First of the quarter: Decisions · Radar · Roadmap · the `idea` tag's page (and `Idea:` search for older lines) |

---

## Designing any new object type

1. Few properties: only what you'll filter or sort by.
2. Right type per field (Label for a state, Object select for a thing with its own page, tag for a theme).
3. The title identifies the object alone.
4. Rich content → page body.
5. Two or three looks on the dashboard: daily filtered, needs-attention, unfiltered audit (filters you apply, not saved).
6. Built-in dates before manual ones.
7. Name the concrete question it answers *today*. No answer, no type.
8. Objects needing very different properties → split, or it isn't a type.
9. Same shape as an existing type → merge.
10. When it fails twice, remove something before adding something.

---

## A one-screen example (full version in `example-workspace-capacities.md`)

| Where | What |
|---|---|
| Daily note (Tue) | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` |
| Friday triage | Graduate → a Decision object, Status `Accepted` (or Keep with tag `decision`) |
| Projects | `Event Bus upgrade` moves `Next` → `Now` |
| Todoist | `Draft the event contract template (Event Bus upgrade)` in `#Work` |
| Todoist | `Chase Vendor X for the audit report (Access review)` in `#Work`, shown by the Follow-ups filter |
| Notebook | `→ Draft the event contract template (Event Bus upgrade)` |

---

## What the free plan costs you

| Pro would give | Free edition does instead |
|---|---|
| A saved *Needs a look* query, empty when all is fine | The sorted Project dashboard, read for ~30 s each week |
| Queries on `Home` and a Weekly page | Plain links on `Home`; agenda in the Todoist task; calendar week strip |
| Team page lists from queries | Two-way linked properties (done projects stay in the list) |
| Tasks, calendar integration, AI, Quick Note Pro | Todoist, notebook, the app's own long-press and widgets |

If you upgrade, the one query worth adding: *Project · Next check is on or before Yesterday · Status is not Done*, embedded in `Home`.

---

## Verify in-app first

Everything runs on Basic, including two-way linked properties with a multi-select Team · the dashboard keeps its sort and hidden `Done` · tag on a block gives the tag's page its lines · backlinks show the mentioning line with context · bulk "turn blocks into objects" · Android long-press and widgets · partial-word search · Todoist `search:` with brackets.
