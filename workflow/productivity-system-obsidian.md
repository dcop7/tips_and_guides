# A Personal Productivity System: Capture, Triage, Review — Obsidian edition

*A guide you can use with any tools — shown here with Todoist, Obsidian and a paper notebook.*

This guide describes a way to keep track of work when you lead several things at once: teams, projects, systems, people. It has two layers.

1. **The idea** (next section) — a small model that does not depend on any product. If you understand it, you can build the system in whatever tools you already use.
2. **The reference implementation** (Parts 1–11) — the same model built with **Todoist** (actions), **Obsidian** (information and structure) and a **paper notebook** (today's focus), following two well-known frameworks: **GTD** (*Getting Things Done*, David Allen) for capturing and acting on tasks, and **PARA** (Tiago Forte, *Building a Second Brain*) for organizing knowledge.

**This guide is built around how Obsidian actually works, not around a database tool.** Notes are plain Markdown files on your device, structure comes from *properties* and *links*, and database-like views are *Bases* — so Obsidian does some things better than a database (backlinks, embeds, files you own, a free sync option) and is honest about where it is worse (no field-by-field "Select" type, no row colouring, a heavier mobile capture path). The mission is the same whatever the tool; the implementation follows the tool. Where a choice is specific to Obsidian, the text says why.

Everything here is a snapshot of a working design, detailed enough to copy as-is. Every name, team, system and number in the examples is fictional; a complete filled-in example is in the companion file `example-workspace-obsidian.md`, and a one-page summary is in `cheatsheet-obsidian.md`.

Numbers in square brackets, like [1], point to the sources in the [Appendix](#appendix--evidence-and-sources).

---

## Table of contents

- [The idea](#the-idea)
  - [The problem](#the-problem)
  - [Four kinds of things, four places](#four-kinds-of-things-four-places)
  - [The loop](#the-loop)
  - [Eight ideas that make it work](#eight-ideas-that-make-it-work)
  - [What to look for in any tool](#what-to-look-for-in-any-tool)
  - [Start small](#start-small)
  - [How to read the rest](#how-to-read-the-rest)
- [The reference implementation at a glance](#the-reference-implementation-at-a-glance)
- [Design principles](#design-principles)
- [Part 1 — GTD in Todoist: capture with (almost) zero friction](#part-1--gtd-in-todoist-capture-with-almost-zero-friction)
  - [What GTD actually says](#what-gtd-actually-says)
  - [Capture: the step Todoist is built for](#capture-the-step-todoist-is-built-for)
  - [Clarify: verb-first naming forces the decision at capture time](#clarify-verb-first-naming-forces-the-decision-at-capture-time)
  - [Organize: two containers, priority for attention](#organize-two-containers-priority-for-attention)
  - [The project name in the title](#the-project-name-in-the-title)
  - [Subtasks: decompose a task, never mirror a plan](#subtasks-decompose-a-task-never-mirror-a-plan)
  - [Follow-ups: the Waiting For list without labels](#follow-ups-the-waiting-for-list-without-labels)
  - [Priority: only when it's actually true](#priority-only-when-its-actually-true)
  - [Engage: three saved filters, pinned to the top](#engage-three-saved-filters-pinned-to-the-top)
  - [Optional: the parent-task pattern for crowded projects](#optional-the-parent-task-pattern-for-crowded-projects)
  - [Example](#example)
- [Part 2 — The Notebook: today's focus, made disposable](#part-2--the-notebook-todays-focus-made-disposable)
  - [Philosophy](#philosophy)
  - [The "Big 3"](#the-big-3)
  - [Symbols — kept to a minimum, but expressive enough](#symbols--kept-to-a-minimum-but-expressive-enough)
  - [An optional addition: drafting tomorrow](#an-optional-addition-drafting-tomorrow)
  - [Example page](#example-page)
- [Part 3 — Notes: the information inbox](#part-3--notes-the-information-inbox)
  - [Why a second inbox](#why-a-second-inbox)
  - [What counts as a note](#what-counts-as-a-note)
  - [Capture rules](#capture-rules)
  - [Capture paths](#capture-paths)
  - [Where the "team" and "tags" went](#where-the-team-and-tags-went)
  - [Views](#views)
  - [Friday triage: five outcomes](#friday-triage-five-outcomes)
  - [Old lines: file it or leave it](#old-lines-file-it-or-leave-it)
  - [Finding things later](#finding-things-later)
  - [How big can it get?](#how-big-can-it-get)
  - [What does not go in the daily note](#what-does-not-go-in-the-daily-note)
- [Part 4 — PARA in Obsidian: organizing by actionability, not topic](#part-4--para-in-obsidian-organizing-by-actionability-not-topic)
  - [Origin, and how it relates to GTD](#origin-and-how-it-relates-to-gtd)
  - [Four categories, ordered by actionability](#four-categories-ordered-by-actionability)
  - [Why PARA fits Obsidian specifically](#why-para-fits-obsidian-specifically)
  - [Closing things out: when "Archive" means a status, not a move](#closing-things-out-when-archive-means-a-status-not-a-move)
- [Part 5 — Record type or page? A decision framework](#part-5--record-type-or-page-a-decision-framework)
  - [The four questions](#the-four-questions)
  - [From note to record type: the graduation ladder](#from-note-to-record-type-the-graduation-ladder)
- [Part 6 — The Obsidian structure](#part-6--the-obsidian-structure)
  - [Setting it up](#setting-it-up)
  - [Top level and the front door](#top-level-and-the-front-door)
  - [Projects](#projects)
  - [Roadmaps: continuous, not a Project](#roadmaps-continuous-not-a-project)
  - [Resources and Archive](#resources-and-archive)
  - [Health checks](#health-checks)
- [Part 7 — The Teams note: a relational hub](#part-7--the-teams-note-a-relational-hub)
  - [A team page with a view per record type — the part Obsidian does better](#a-team-page-with-a-view-per-record-type--the-part-obsidian-does-better)
- [Part 8 — The core records](#part-8--the-core-records)
  - [Projects](#projects)
  - [Keeping projects visible without tasks in Todoist](#keeping-projects-visible-without-tasks-in-todoist)
  - [Teams](#teams)
  - [People](#people)
  - [1:1s](#11s)
  - [Meetings](#meetings)
- [Part 9 — Optional record types: which ones earn a place](#part-9--optional-record-types-which-ones-earn-a-place)
  - [The test](#the-test)
  - [Verdicts at a glance](#verdicts-at-a-glance)
  - [How to create one in Obsidian](#how-to-create-one-in-obsidian)
  - [Field types used in the schemas below](#field-types-used-in-the-schemas-below)
  - [Two structures that used to be core](#two-structures-that-used-to-be-core)
  - [Service Catalog (optional)](#service-catalog-optional)
  - [Roadmap (optional)](#roadmap-optional)
  - [Decisions](#decisions)
  - [Risks and Debt](#risks-and-debt)
  - [Technology Radar](#technology-radar)
  - [SLOs and reliability: a section, not a record type](#slos-and-reliability-a-section-not-a-record-type)
  - [KPIs and metrics: a page, not a record type](#kpis-and-metrics-a-page-not-a-record-type)
  - [Technical initiatives: already covered](#technical-initiatives-already-covered)
  - [Incidents and postmortems: link, don't copy](#incidents-and-postmortems-link-dont-copy)
  - [Runbooks, hiring, OKRs](#runbooks-hiring-okrs)
- [Part 10 — Daily and weekly rituals](#part-10--daily-and-weekly-rituals)
  - [The daily rhythm](#the-daily-rhythm)
  - [The weekly review: one meeting with yourself](#the-weekly-review-one-meeting-with-yourself)
  - [Later: add-ons for slower things](#later-add-ons-for-slower-things)
- [Part 11 — General principles for structuring any new record type](#part-11--general-principles-for-structuring-any-new-record-type)
- [Part 12 — Seeing it filled in](#part-12--seeing-it-filled-in)
- [Appendix — Evidence and sources](#appendix--evidence-and-sources)
  - [Things to verify in-app](#things-to-verify-in-app)

---

## The idea

### The problem

Most people lose track for the same few reasons: actions and information are mixed in one place; there are too many places to look; structure is built before there is anything to put in it; and nothing forces a regular look at what has piled up. The fix is not a better app. It is a small model, followed consistently.

### Four kinds of things, four places

Everything that asks for your attention is one of four kinds. Each kind gets one place, and each place has one job.

```mermaid
flowchart TD
    A["Something needs your attention"] --> B{"What kind of thing is it?"}
    B -->|"Something I must DO, chase or verify"| ACT["1 · ACTIONS<br/>a task list with dates and reminders"]
    B -->|"Something I heard, decided or learned"| INFO["2 · INFORMATION<br/>one inbox for notes, sorted weekly"]
    B -->|"What I focus on today"| TODAY["3 · TODAY<br/>a short, disposable list"]
    B -->|"A project, a team, a person, a system"| STRUCT["4 · STRUCTURE<br/>records you can filter and link"]
```

| Kind | Question it answers | What the place must do | In this guide | Could also be |
|---|---|---|---|---|
| **Actions** | What do I need to do, chase or verify? | Add a task in seconds on a phone, with a date and time typed in plain words; remind you at that time; search | Todoist | Any task manager or reminders app with those properties |
| **Information** | What did I hear, decide or learn, and where do I look it up? | Add one line in seconds; search by whole words; optional fields (team, tags); filtered views | Lines in your daily notes, linked to projects and teams | Any notes app or spreadsheet with search and filters |
| **Today** | What am I focusing on today? | Work without notifications or email; disposable | A paper notebook | A plain text note, a whiteboard, an index card |
| **Structure** | What are my projects, teams, people, systems — and how do they link? | Records with fields, filters and links between them | Notes with properties, shown through Bases | A database or notes tool with relations (check each product's free-plan limits) |

The alternatives are examples of *categories of tool*, not tested recommendations. What matters is that each place can do what is in the third column.

### The loop

Capture is instant and unsorted. Sorting happens once a week, in batch.

```mermaid
flowchart LR
    C1["Capture an action<br/>seconds"] --> TL["Task list"]
    C2["Capture a note<br/>one line, seconds"] --> NI["Notes inbox"]
    TL --> W["WEEKLY REVIEW<br/>~20 min, one agenda"]
    NI --> W
    W -->|"Act"| TL
    W -->|"File"| PG["The page it belongs to"]
    W -->|"Graduate"| DB["A structured record"]
    W -->|"Keep / Leave"| NI
    W -->|"Archive or toss"| OUT["Out of sight"]
```

### Eight ideas that make it work

1. **Capture without classifying.** Writing it down must cost seconds. Deciding where it belongs happens later, in batch.
2. **Two inboxes, not one and not twelve.** Actions in one, information in the other. A note is never a to-do, and a to-do is never a note.
3. **One home per thing; link by name, don't copy.** If the real data lives somewhere else (a ticket, a dashboard), keep the definition and a link.
4. **Name things in whole words.** Titles that stand alone, and a project is referred to by its own name wherever it appears. That one habit lets search do the filing for you.
5. **The weekly review is the engine.** One regular meeting with yourself, with a fixed agenda and a time limit. Without it, every inbox becomes a graveyard. A shorter minimum version exists for bad weeks.
6. **Every note ends somewhere.** Each note, on its way through the review, gets one fate: *act* on it, *keep* it, *file* it into the page it belongs to, *graduate* it into a record, or *archive/toss* it. Nothing ages in the middle.
7. **Structure is earned.** Start with a handful of record types. A new one appears only after the same kind of note has shown up three times (the rule of three).
8. **Limit commitments by looking, not by caps.** Each review includes a quick capacity check, and one protected block of time each week goes to the thing that matters most.

The evidence and reasoning behind each is in [Design principles](#design-principles).

### What to look for in any tool

Before you adopt a tool for a role, check it against the list for that role. If it fails an item, you will feel it within a week.

| Role | Must have | Nice to have |
|---|---|---|
| Actions | Quick add from the phone's home screen; natural-language dates and times; reminders at a time; search; recurring tasks | Saved filters; subtasks |
| Information | One-line capture in two taps or fewer; whole-word search; a team/tag field; filtered views; works offline | Relations to other records; a page body for each note |
| Today | No notifications; nothing to maintain | Room to draw |
| Structure | Records with fields; filters and views; links between records | Templates for new records |

### Start small

You do not need the whole guide on day one.

| When | Set up |
|---|---|
| **Week 1** | The task list with a few saved filters; the Notes inbox; the weekly review (agenda in Part 10) |
| **Week 3** | A Projects base and one note per team (so inbox lines can be linked to them) |
| **Later** | People, 1:1s, Meetings — the five core record types in all |
| **Only when needed** | Optional record types (Part 9) — each one only after the rule of three says so |

### How to read the rest

Parts 1–3 are the three places you capture into (Todoist, notebook, Notes). Parts 4–9 are the Obsidian side: organization, vault structure, properties, optional record types. Part 10 is the weekly review and the daily rhythm. Part 11 is a checklist for designing any new record type. Part 12 points to the filled-in example. If you use other tools, read each Part as a description of *what the place does*; the tool names are the reference implementation.

---

## The reference implementation at a glance

Most productivity systems collapse because one tool is asked to do everything. This system gives each tool a single, non-overlapping responsibility. In Obsidian's case there is an extra reason to be strict: it *can* hold tasks (through plugins), and the temptation is to move Todoist into the vault. This guide does not — a task has one home, and Bases cannot read task lines anyway, because task details live in the file contents, not in properties [2].

```mermaid
flowchart TD
    A[Something needs your attention] --> B{What kind of thing is it?}
    B -->|"An action: do, chase, verify"| Todoist[("📋 Todoist")]
    B -->|"Today's focus"| Notebook[("📓 Paper notebook")]
    B -->|"Something I heard, decided or learned"| Notes[("📝 Obsidian: a line in today's daily note")]
    B -->|"Structure: a project, a team, a person"| Vault[("🗂️ Obsidian: a note with properties, shown in a base")]
```

| Tool | Answers the question | Time horizon | Governing framework |
|---|---|---|---|
| **Todoist** | What do I need to *do*, *chase* or *verify*? | Now / this week | GTD |
| **Paper notebook** | What am I focusing on *today*? | Today, disposable | — |
| **Obsidian** | What did I *hear, decide or learn* — and what do I need to look up? | Months / years | PARA |

| If it's... | It goes to | Example |
|---|---|---|
| An action, a reminder, a follow-up | Todoist | `Chase Ana for replication lag numbers (DB migration)` |
| One of today's three priorities | Notebook (shortlist from Todoist) | `□ Verify rollback test passed` |
| Something heard, decided or learned, in one line | Obsidian → a line in today's daily note | `Atlas: cutover rehearsal needs a 4h freeze window (DB migration)` |
| A project, a team, a person | Obsidian → its own note, with properties | `Projects/DB migration.md` |
| Notes taken *inside* a scheduled meeting | Obsidian → that meeting's note | A dated section in `Platform weekly sync` |

How the pieces move, end to end:

```mermaid
flowchart LR
    subgraph IN["Capture — seconds, no filing"]
        TQ["📋 Todoist quick-add"]
        NQ["📝 One line in today's daily note"]
    end
    subgraph WEEK["Weekly review — 20 min"]
        R1["Todoist: 7-day filter, follow-ups"]
        R2["Projects base: ⚠️ rows"]
        R3["Weekly note: this week's lines and the lines from five weeks ago"]
    end
    subgraph HOMES["Where things end up"]
        H1["🗂️ Linked to a project or team note"]
        H2["✅ Done or deleted"]
    end
    TQ --> R1 --> H2
    NQ --> R3 --> H1
    R3 -->|"an action was hiding in a line"| TQ
    R2 --> H1
```

---

## Design principles

Eight rules explain every choice below. Each one comes from the GTD and second-brain literature, from research, or from the limits of the free tiers of Todoist and Obsidian.

| # | Principle | In practice | Evidence |
|---|---|---|---|
| 1 | **Capture without classifying** | One drop zone per kind of thing. Where it lives is decided later, in batch. | GTD's capture rules: few capture points, emptied regularly [3]; a default "drop zone" so you never debate where something belongs [4] |
| 2 | **Two inboxes, not twelve** | Actions → Todoist. Information → Notes. The notebook is for focus, not capture. | Action items go to the task manager, notes to the notes app [5]; minimize capture locations [3] |
| 3 | **One home per thing** | No task in Obsidian, no knowledge in Todoist, no checklist that mirrors a plan. | Mirrors of a plan drift out of sync the first time the plan changes |
| 4 | **Search before structure** | Write titles that stand alone; add structure only where search fails. | IBM field study: people who filed into folders were not more successful at finding things [1]; retrieval is mostly opportunistic [6]; "only organize what search cannot find" [7]; organize only when retrieval failed [4] |
| 5 | **Name the project, don't code it** | The project's own name, in the words you use, appears in Obsidian, Todoist and Notes alike — one search finds everything. No codes to memorise. | Plain text in titles needs no schema to maintain; a code you must recall is friction at capture |
| 6 | **A record type must earn its place** | Inbox line → link or tag → filtered view → record type, in that order (Part 5). | Forte's golden rule (Part 4); Part 11, principle 7 |
| 7 | **One weekly review, about 20 minutes** | One meeting with yourself, one agenda; slower checks are add-ons to it, never separate habits. | The weekly review is GTD's critical success factor — and where it most often breaks down when it gets long [3] |
| 8 | **Link, don't copy** | Metrics, incidents and tickets live in their own tools; Obsidian holds the definition and the link. | A copied number is out of date the next day |


## Part 1 — GTD in Todoist: capture with (almost) zero friction

### What GTD actually says

David Allen's *Getting Things Done* is built on one observation: anything that has your attention but isn't captured in a system you trust creates background stress — what Allen calls an "open loop." The method closes those loops through five stages:

```mermaid
flowchart LR
    Capture --> Clarify --> Organize --> Reflect --> Engage
    Engage -.->|new things keep showing up| Capture
```

| Stage | What it means | Where it happens in this system |
|---|---|---|
| **Capture** | Collect everything that has your attention, immediately, without judging it | Todoist quick-add (actions) · Notes, one line (information) |
| **Clarify** | Decide what each captured item actually means and what the next physical action is | Verb-first task naming (below) · a team prefix on notes |
| **Organize** | File the clarified item where it belongs | Two containers + the project name in the title (below) · Friday triage of Notes (Part 3) |
| **Reflect** | Review the system regularly so you keep trusting it | Daily notebook ritual + weekly review (Part 10) |
| **Engage** | Choose what to do right now with confidence | Three saved filters (below) |

### Capture: the step Todoist is built for

The entire value of GTD's capture step depends on friction being close to zero. If jotting something down takes more than a few seconds, you stop trusting yourself to do it consistently — and the moment you stop trusting the capture step, the whole method quietly falls apart, because things start living in your head again.

Todoist is used here purely as a capture-and-action engine: quick-add from any device, reliable notifications. It deliberately does **not** try to hold knowledge, context, or history — that is what Notes and the Obsidian vault are for (Part 3). That discipline is what keeps capture fast.

**Smart Date Recognition** is what makes this concrete. Typing `Schedule vendor meeting #Work tomorrow at 8` into the quick-add box in one go creates a task named "Schedule vendor meeting," filed under `#Work`, due tomorrow at 8am — three fields filled from a single continuous line of typing, no extra clicks, no switching to a date picker mid-thought. Container names are single words on purpose: Todoist's quick-add reads `#ProjectName` up to the next space, so a name with a space in it ("Work Projects") would break this one-line capture.

A project-related capture looks the same, with the project name (below) at the end of the title: `Verify rollback test passed in staging (DB migration) #Work Wed p1`.

The project and the date are both optional, not habitual: type `tomorrow at 8` only when there's a real time constraint, and leave it off otherwise — an undated task simply sits on whichever container it's filed under until it's picked up during a normal pass. Forcing a due date onto something that doesn't have one yet is false precision, the same trap avoided for Projects' Target and Roadmap's Year (Part 6), just one level further down.

### Clarify: verb-first naming forces the decision at capture time

GTD defines a "next action" as a physical, visible activity — not a topic, not a vague intention. A task named **"Vendor meeting"** is ambiguous within a few days: was it to schedule the meeting? prepare for it? just show up? A task named **"Schedule vendor meeting"** never loses its meaning, because the verb *is* the clarification GTD asks for.

| Instead of | Write |
|---|---|
| Vendor meeting | Schedule vendor meeting |
| Cluster upgrade proposal | Review cluster upgrade proposal (Cluster upgrade) |
| Roadmap slides | Update roadmap slides |
| Waiting for Ana's numbers | Chase Ana for replication lag numbers (DB migration) |
| Did the rollback test pass? | Verify rollback test passed in staging (DB migration) |

A small, stable vocabulary of verbs keeps tasks scannable. Two of them carry most of the weight for commitments:

| Verb | Means |
|---|---|
| **Verify** | Check that something someone else owns was actually done |
| **Chase** | You are waiting on someone; this is the date you'll follow up (see Follow-ups below) |
| Draft · Review · Prepare · Decide | You produce or judge something |
| Email · Mention · Ask · Book · Schedule · Send | A light, quick action |

This single habit — always start with a verb — does most of the "Clarify" work for you, right at the moment of capture, so nothing sits half-formed on the list.

### Organize: two containers, priority for attention

Todoist's "Projects" feature just means a simple container here — a folder to file a task into, nothing more. That's different from "a Project" in the GTD or PARA sense (a multi-step initiative with a defined outcome and an end date), which lives in Obsidian instead (Part 8). The word never carries that heavier meaning inside Todoist.

| Container | What goes in |
|---|---|
| `#Work` | Every action or reminder about work |
| `#Personal` | Anything outside work |

**The rule that decides whether something belongs in Todoist at all:** *does it need me to do something, or to remind me of something?* Yes → Todoist. No → it is information (Notes) or the state of a project (the Projects base, Part 8). A project with nothing to do right now has no task, and that is normal — the Projects base tracks it, with a date to look at it again (Part 8).

**Attention is not a container.** An earlier version of this system split work in two, by "how bad is it if I forget this?". In practice that recreated the project list inside Todoist, even for projects with no action to take. Two things do that job with one decision less at capture time:

- the **priority flag** (below) marks what must not be dropped;
- the **project name in the title** (next section) lets search group everything about a project.

Short enough to use as each container's description field:

| Container | Description |
|---|---|
| `#Work` | Actions and reminders about work. Project name at the end of the title when it belongs to a project |
| `#Personal` | Anything outside work |

Two containers, both flat. No sub-projects, no nesting. The free plan allows five active personal projects [8][9], so this leaves three spare. No Labels are used at all: the project name in the title does the job a label would, as plain text, with no schema to maintain. A delegated or stalled task is caught by the `Chase` convention and the weekly review instead (below, and Part 10).

### The project name in the title

There is no code to memorise. A task, a note line and an Obsidian project are linked by nothing more than **the project's own name, written the way you would say it**: in brackets at the end of a Todoist title — `(DB migration)`, `(CI revamp)` — and as plain words in a note line.

| Where | How the name appears |
|---|---|
| Obsidian → the project note | The file's name *is* the project name: `Projects/DB migration.md` |
| Todoist → task titles | At the end: `Prepare cutover runbook (DB migration)` |
| Obsidian → inbox lines | At the end, as plain text: `Cobalt: new runner images land Nov 3 (CI revamp)`. At triage it becomes a link with one click (Part 3) |

Search then does the grouping:

| Search for `migration` in... | Returns |
|---|---|
| Todoist (search bar, or `search: migration`) [10] | Every open task whose title contains the word |
| Obsidian (search, or the project note's *Unlinked mentions*) | The project note, and every line or meeting entry that mentions the name |

Rules, kept deliberately loose:

- **Use words you would naturally type.** Any word from the project's name works as a search term, so you never need to remember an exact code.
- **Forgot the name? Don't stop.** Capture the task without it and add the name at the weekly review, or search a word you remember from the task. The `Projects` base is the list of names.
- **Renaming a project costs only search grouping.** Old titles stay readable; they just stop appearing under the new word. Inside Obsidian, renaming the note updates the links to it.
- A system or ongoing area may get a name too (`Core DB`, `Compliance`) if you keep writing it in tasks and notes. If it has none, nothing breaks.
- There is no link *from* Obsidian *to* Todoist, by design: nobody opens a project note wondering which tasks exist; they open Todoist and search the name (Part 11, principle 7). If you want the list on the page anyway, see the optional read-only plugin in Part 6.

> **[Assumption to verify]** Todoist documents `search:` with a single keyword [10]. A word inside brackets in a title should match as plain text, but this hasn't been confirmed in-app. Test it once with a real project before relying on it.

### Subtasks: decompose a task, never mirror a plan

Subtasks answer one question: *what are the steps of this one concrete task?* They never answer *what is the plan for the project?* — the plan is text in the Obsidian project page (Part 8).

| Use subtasks when | Don't, when |
|---|---|
| The task has three or more genuinely distinct steps | The steps are completely predictable and sequential — just rename the task to the next step [11] |
| Steps have different due dates or different people | You'd be pre-loading the project's later phases |
| You're about to start the task | The project is still `Next` or `Later` |

Rules that keep this light:

- **Create subtasks when you start the task**, not in advance. A pre-loaded stack of subtasks is a second copy of the Obsidian page, and the two drift apart the first time the plan changes.
- A step that needs more than a day, its own deadline, or another owner becomes a **standalone task** with the project name.
- Todoist caps active tasks per Todoist project at 300, sub-tasks included [8] — plenty, but a reason not to hoard.
- The free plan includes subtasks [12].

> **[Assumption to verify]** Whether subtasks accept their own due date on the free plan hasn't been confirmed in-app.

```
☐ Prepare cutover runbook (DB migration)              due Fri
    ☐ Collect failover steps from Ana
    ☐ Draft the runbook
    ☐ Review with the Atlas on-call
```

### Follow-ups: the Waiting For list without labels

GTD keeps a *Waiting For* list for everything you depend on someone else for [13][14]. The practical trick that works in any task manager: record the follow-up as a next action with a due date — the date you'll check, not the date you expect the result [13].

In this system that is a task starting with **`Chase`**:

| Situation | Task |
|---|---|
| You asked Ana for numbers | `Chase Ana for replication lag numbers (DB migration)` — due the day you'll ask again |
| Waiting on a vendor | `Chase Vendor X for the audit report (Access review)` |
| You delegated a doc | `Chase Elena for the template spec draft (CI revamp)` |
| Something small, no project | `Chase facilities about the room booking` |

When the thing arrives, close the task. When the date comes and it hasn't, the task is your nudge — send the message and move the date. No `@waiting` label is needed: the third saved filter (below) lists every `Chase` task in one place, and the Friday review scans it.

### Priority: only when it's actually true

Todoist has four priority levels, and `P4` — no flag at all — is the state every task starts in. It should stay that way for almost everything. Mark `P1`, `P2`, or `P3` only when something is genuinely more urgent than the rest of the list — or is a commitment you must not drop (this is what a separate "important" container used to do), typed inline the same way as a project tag or a date (`p1` while capturing sets it directly). Applied as a habit to every task, priority would just recreate the "everything is important" noise it exists to cut through — most days, nothing gets flagged, and that's the system working, not something missing.

This doesn't compete with the Big 3 (Part 2). Big 3 is which three things get today's attention, decided fresh each morning; Priority is a property on the task itself, useful the moment you're scanning a longer list and want the genuinely urgent items to stand out from everything that's merely due.

### Engage: three saved filters, pinned to the top

- **Today** — query `overdue | today`. Includes anything overdue, not just what's freshly due — the morning pick should never miss something that slipped.
- **Due in 7 days** — query `due before: in 7 days`. This catches overdue items too: anything with a due date before "7 days from now" includes everything already late. A plain "next 7 days" filter would miss those — a task quietly slipping past its date shouldn't fall out of view.
- **Follow-ups** — query `search: Chase`. Every open `Chase` task, whatever its date: the Waiting For list, with no label to maintain.

The free plan allows exactly three saved filters [10][9], so these three use every slot. Everything else is a search-bar query (a project name, a person) — which is how this system is meant to be used anyway. A saved filter trades a repeated mental query for a single tap.

### Optional: the parent-task pattern for crowded projects

By default there is **no** parent task per project: tasks carry the project name and search groups them. The older pattern — one undated parent task per `Now` project in `#Work`, holding subtasks — is kept as an option for the rare project that has **five or more open tasks in parallel** and needs them grouped on screen.

If you use it, keep its rules tight:

- Only for `Now` projects; created when Status moves to `Now`, checked off when it moves to `Done`.
- The parent task never has a due date; dates live on its subtasks, and only when real.
- Named after the project (the one exception to verb-first); the Obsidian page URL goes in its description.
- Friday check: the parent still has a live subtask, and it's checked off if the project turned `Done`.

The cost is a second place to keep in sync by hand (create, check off, strip dates when the project goes `On Hold`). That cost is why this is not the default.

### Example

```
#Work
☐ Verify rollback test passed in staging (DB migration)      Wed  p1
☐ Ask Cobalt for a 4h deploy freeze before rehearsal (DB migration)   Tue
☐ Prepare cutover runbook (DB migration)                     Fri
    ☐ Collect failover steps from Ana
    ☐ Draft the runbook
    ☐ Review with the Atlas on-call
☐ Chase Ana for replication lag numbers (DB migration)       Tue
☐ Chase Elena for the template spec draft (CI revamp)        Fri
☐ Email Ana about the offsite agenda                          today
☐ Mention the freeze window to Team Beacon at Thursday sync   Thu
☐ Book a room for quarterly planning

#Personal
☐ Book car service appointment                                Sat
```

Three things to notice. Tasks about a project end with its name; the others don't, and nothing else distinguishes them — one list, one decision. Subtasks appear under exactly one task, the one being worked on. And both `Chase` tasks have the date of the *next nudge*. Priority appears once: most days, nothing is flagged. A project with no task today (say, one in `Next`) simply doesn't appear here; it lives in the Projects base.

---


## Part 2 — The Notebook: today's focus, made disposable

### Philosophy

The notebook exists to answer one question: what am I focusing on *today*? There is no index, no migrating unfinished items to a new page, no reviewing last week — every page is meant to die at the end of the day. That's a deliberate choice, not a limitation: a system that requires looking backward carries more overhead than this use case justifies.

> **Why paper, in the author's own experience:** the notebook is a place to work and think *away from the computer*, with no email and no notifications competing for attention, so the work is more focused. Writing by hand also allows quick drawings and diagrams. These are personal observations, not research claims — which is why the notebook stays regardless of the duplication it costs.

### The "Big 3"

Three items, picked each morning straight from Todoist's Due in 7 days filter — which also surfaces anything overdue, so nothing that slipped gets missed — written down as today's focus. This is a **shortlist**, not a second place where tasks live: the task itself still exists, and still gets completed, in Todoist. The notebook just spotlights three of them so the day has a clear center of gravity instead of a scrolling list.

The notebook is not a capture point either. A thought that arrives mid-day goes to Todoist (if it's an action) or to Notes (if it's information) — never onto the page, where it would die with it.

### Symbols — kept to a minimum, but expressive enough

The creator of the Bullet Journal method, Ryder Carroll, is explicit about this: *"keep custom bullets and signifiers to an absolute minimum — the more you invent, the more complex it is, and the slower you become."* This system uses exactly four:

| Symbol | Meaning | Written |
|---|---|---|
| `□` | Picked from Todoist this morning, not resolved yet | Morning |
| `✓` | Done — also checked off in Todoist | Evening |
| `→` | Still open — stays in Todoist as-is, just not today | Evening |
| `✕` | No longer needed — cleared from Todoist too | Evening |

The arrow and the cross separate two different reasons a shortlisted item doesn't close out. `→` means it's still a live Todoist task, simply not today's — there's nothing to *do*, it stays exactly where it already was and can get picked again tomorrow if it's still relevant. `✕` means the opposite: the task itself is done for, and that needs to be reflected back in Todoist too, or it'll keep resurfacing on a list it no longer belongs on. Either way, Todoist stays the single source of truth for which tasks exist — the notebook only ever tracks how today's chosen three went.

```mermaid
flowchart LR
    Filter["📋 Todoist<br/>Due in 7 days filter"] -->|"pick 3, each morning"| Big3["📓 Notebook<br/>Big 3 — □ □ □"]
    Big3 -->|"✓ done"| A["Checked off in Todoist"]
    Big3 -->|"→ still open"| B["Stays in Todoist, untouched"]
    Big3 -->|"✕ no longer needed"| C["Cleared from Todoist"]
```

The notebook never holds a task Todoist doesn't already have — every arrow out of the Big 3 either closes, leaves alone, or clears the same task back in Todoist. Nothing new gets created on the notebook side.

### An optional addition: drafting tomorrow

**One line drafting tomorrow** — at the end of the day, optionally write one likely item for tomorrow's Big 3. It removes the "blank page" friction the next morning, for a cost of about ten seconds. This isn't a core habit like the symbols — skip it on any day it doesn't come naturally; the only thing that matters is that today's page still dies at midnight either way.

### Example page

```
Wednesday, October 28
─────────────────────────────────────
BIG 3
✓  Verify rollback test passed in staging (DB migration)
→  Prepare cutover runbook (DB migration)
✕  Book a room for quarterly planning (moved online — cleared from Todoist too)
- - - - - - - - - - - - - - - - - - -
Tomorrow, maybe: chase Elena for the template spec draft
```

All three items started the morning as `□` — three tasks pulled straight from Todoist's Due in 7 days filter. By evening, one is finished (and checked off in Todoist too), one simply didn't happen and stays exactly where it already was, and one no longer applies at all, which gets cleared out of Todoist so it doesn't linger. The last line is the optional draft for tomorrow — present here, skippable on any other day.

---

## Part 3 — Notes: the information inbox

### Why a second inbox

Todoist captures *actions*. But a large share of a manager's day isn't actions: a fact someone mentions about a system, a process that changed, a decision made in a corridor, a risk that surfaced in passing. If the answer to "where does this go?" is "in the right note", capture fails, because choosing the note while the person is still talking is exactly the decision that makes capture fail.

The fix follows two rules from the literature. GTD says to **minimize capture locations** and empty them regularly [3]. Building a Second Brain says to **capture first and organize later**, and is explicit about the split: action items go to the task manager, notes go to the notes app [5][4]. So the system has exactly two inboxes — Todoist for actions, **the daily note** for information — and the notebook stays what it is (today's focus, never capture). Engineering managers describe the same habit: the more effective ones diligently make notes and review them daily and weekly [15].

**Why the daily note, and not one file per note?** Obsidian is built on files and links, and that changes the design. One file per note (the closest copy of a database row) means a new file, a title and properties to fill for every thought. A line in the daily note is the cheapest capture Obsidian offers, it lands in chronological order, and a **link** can later do what a *Team* field did in a database — with the added benefit that the line then shows up on the team's note. This is the daily-note-as-inbox pattern recommended for Obsidian vaults in 2026 write-ups [16], and the same pattern Capacities documents for its own daily notes.

| | Todoist | Notes (Obsidian) |
|---|---|---|
| Holds | Things to do, chase, verify | Things heard, decided, learned |
| One item is | A task with a verb | A one-line bullet in today's daily note |
| Organized by | Container (Work / Personal) + project name | Links to team and project notes, plus search |
| Cleared when | Done | Never — it is a record; only tossed lines are deleted |
| Reviewed | Daily (filters) + Friday | Friday triage (≤ 5 min) |

### What counts as a note

| Kind | Example line | Inline tag (optional) |
|---|---|---|
| Fact about a system | `Beacon: warehouse nightly load now takes 3h, was 1h (warehouse)` | `#system` |
| Process change | `Cobalt: new runner images land Nov 3, expect a flaky week (CI revamp)` | `#process` |
| Decision | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` | `#decision` |
| Risk | `Risk: only one person knows the legacy scheduler setup` | `#risk` |
| Technical debt | `Atlas: Kubernetes is two minor versions behind` | `#debt` |
| Metric reading | `Cobalt: build cache hit rate dropped to 55% (CI revamp)` | `#metric` |
| Idea | `Idea: weekly 15-min "ask the platform" office hours` | `#idea` |
| Vendor or external | `Vendor X renewal due Jan 15, pricing +20% (Access review)` | `#vendor` |
| Planning input | `Quarterly planning: Cobalt wants CI templates in H1 (CI revamp)` | `#planning` |

Tags are optional and loose; nothing is required at capture.

### Capture rules

1. **One line, one bullet.** If it needs a paragraph, write the line now and the paragraph in a note later (Graduate, below).
2. **Team first**, as a prefix: `Atlas: ...`. Cross-team or unknown → no prefix.
3. **Project name last**, as plain words in brackets, when the line is about a project or system.
4. **A line that still makes sense in three months** — who or what, not "check this".
5. **No links, no tags, no properties at capture.** Triage adds them (it takes one click, below).
6. **If it's an action, it's a Todoist task, not a line.** If it's both, the task wins; the line is optional.
7. **Notes taken inside a scheduled meeting** go in that meeting's note, not here. Everything from the corridor, a chat or an unplanned call → the daily note.

| Weak | Strong |
|---|---|
| `Talk about the freeze` | `Atlas: cutover rehearsal needs a 4h freeze window (DB migration)` |
| `Kafka thing` | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` |
| `Remember to check cache` | *(that's an action)* → Todoist: `Verify build cache hit rate recovered (CI revamp)` |
| `Ana said something important about the DB` | `Atlas: Ana flagged replication lag spikes at month-end (DB migration)` |

### Capture paths

The target is **under ten seconds from unlocking the phone to typing**. If a path misses that consistently, the path is wrong, not the method.

| Where | Path | Taps |
|---|---|---|
| **Android** (primary) | Obsidian's **Daily note widget** on the first home screen (long-press the home screen → *Widgets* → Obsidian → *Daily note*; choose the vault, or *Currently open vault*) [17]. It opens today's note; tap the last bullet and type | Widget → type |
| Android (backup) | **Quick Settings tile** and the app-icon shortcut *Daily note* (long-press the Obsidian icon) [18] | Tile or icon → type |
| Android (third-party) | **QuickDaily**, a free open-source app with a floating window that appends to today's daily note without opening Obsidian [19] | Widget → type |
| iPhone | Quick Capture (iOS 26): Lock Screen, Control Center or Shortcuts, with a location set to *today's daily note*, without waiting for the vault to load [20] | Control → type |
| Desktop | A hotkey for the core command *Daily notes: Open today's daily note* | 1 keystroke |
| Offline | Always: the vault is files on the device | — |

The **daily note template** is one line — an empty bullet — so there is a place to type the moment the note opens:

```
- 
```

> **[Assumptions to verify]**
> - The widget opens today's note, but where the cursor lands (end of the note, or where you last left it) is not documented in what I found. If it is not at the end, make the bullet the *only* content of the template so there is nothing else to tap past.
> - The Android *Quick Settings tile* is listed in the 1.11 release notes without saying what it does [18]; check whether it opens a new note or the daily note before relying on it.
> - A new daily note is created when you open it; if the Daily notes plugin is off the widget shows a warning instead [18].
> - Android asks Obsidian for "All files" access to work reliably [17]. If your work phone's rules do not allow that, this edition is not for you.

### Where the "team" and "tags" went

A database row had a *Team* field. A line has none, and gets something better: a **link**. When you write `Atlas:` at the start of a line and `(DB migration)` at the end, the words are plain text. Obsidian's **Backlinks** pane, opened on the `Atlas` note, lists the lines that mention "Atlas" *without* linking to it, under **Unlinked mentions**, and each has a **Link** button that turns the word into a link in the original line [21][22]. So triage is not "fill in four fields"; it is "open the team note, press Link on each line that belongs to it". The same works on a project note. A linked line then appears in that note's *Linked mentions*, with its surrounding context.

Cross-team lines get `[[Org-wide]]`, so that *every kept line has at least one link* — and a line with no link is, by definition, one you have not triaged yet.

### Views

Obsidian has no filtered view of lines, so "views" of lines become places and searches:

| What you want | Where |
|---|---|
| Today's captures | Today's daily note |
| This week's captures, to triage | The **Weekly note**: it embeds each day of the week (below) |
| Lines for one team or project | That note's **Backlinks** pane (linked and unlinked mentions) |
| Ideas | Search `#idea` (optionally `tag:#idea`) [23] |
| Lines from five weeks ago, to review | The Weekly note embeds them too |
| Anything | Search, or the quick switcher |

The **Weekly note** is created once a week from a template with the Templater plugin. It embeds each of the last seven daily notes and the seven that are 30–36 days old:

```
# Weekly review — <% tp.date.now("YYYY-MM-DD") %>

## This week's lines
<%* for (let i = 0; i < 7; i++) { tR += "![[" + tp.date.now("YYYY-MM-DD", -i) + "]]\n"; } %>

## Five weeks ago
<%* for (let i = 30; i < 37; i++) { tR += "![[" + tp.date.now("YYYY-MM-DD", -i) + "]]\n"; } %>

## Projects
![[Projects.base#Active]]
```

`tp.date.now(format, offset)` takes the offset in days [24]. Embeds of days that have no note show as an empty link; ignore them.

> **[Assumption to verify]** I have not run this template. Check three things on a copy: the embeds render the lines; you can edit a line inside the embed (otherwise click the embed's title to open that day); and `Projects.base#Active` embeds the view called *Active* — the `![[File.base#View]]` form is documented [25].

### Friday triage: five outcomes

Open the Weekly note and give each line from this week exactly one fate. About five minutes, inside the weekly review (Part 10).

| Outcome | When | What you do |
|---|---|---|
| **Act** | It was hiding an action | If it takes under two minutes, just do it now — the two-minute rule belongs to the clarify step, not to capture [26]. Otherwise create the Todoist task, and delete the line unless it also holds lasting information |
| **Keep** | Information worth finding later | Link it: press **Link** on the team or project note's *Unlinked mentions*, or add `[[Org-wide]]`. The line stays where it is, and now also shows on that note. It gets one more look in the old-lines review (below) |
| **File** | It clearly belongs inside a page | Cut the line and paste it under a dated heading in that page: the team note, the project note (Context or Decisions), the person's 1:1 note, a meeting note |
| **Graduate** | It belongs to something structured or needs a paragraph | Select the line → *Note composer: Extract current selection* (core plugin) into a new note from the right template, or create the note from a template and paste the line [27] |
| **Toss** | You know you'll never look at it again | Delete the line |

```mermaid
flowchart TD
    N["📝 A line in this week's daily notes"] --> Q{"What is it?"}
    Q -->|"Hides an action"| A["Act: Todoist task, then delete the line"]
    Q -->|"Worth finding later"| K["Keep: press Link on the team or project note"]
    Q -->|"Belongs inside a page"| F["File: move it into that page"]
    Q -->|"Needs its own note"| G["Graduate: extract into a note from a template"]
    Q -->|"Never needed again"| T["Toss: delete"]
```

A note on cadence. Ahrens's slip-box method asks for a pass over fleeting notes within a day or two, because a pile of unprocessed fleeting notes is just clutter [28]. This system uses a weekly pass instead, because most work notes are *reference* — a fact, a date, a decision — not raw ideas that need developing. If you regularly end the week with more than about 30 unprocessed lines, triage twice a week.

### Old lines: file it or leave it

Friday triage decides what a *new* line is. A kept line that is never looked at again is how an inbox turns into a graveyard, so once, about five weeks after it was written, every line gets one more look — the Weekly note's second section:

| Fate | When | What you do |
|---|---|---|
| **File** | The information is lasting and belongs somewhere | Move the line into the page it belongs to: the **team note**, the **project note** (Context or Decisions), the person's **1:1 note**, a **meeting note**, a **Resources** page, or a record (a service's *Known limitations*, a Decision, a Risk) |
| **Leave** | Still useful, nowhere better to go yet | Do nothing. It stays in its daily note, linked to its team or project |

Notes:

- **A one-week slice, with no marker.** The daily note's *file name is its date*, so "30–36 days ago" is just seven embeds. If you skip a week, widen the window once.
- **There is no Archive fate for lines.** A line in an old daily note is *already* out of every view: it appears nowhere unless you search for it or open a note it is linked to. Leaving it costs nothing, which is why the third fate disappears. Delete only what is pure noise.
- **File, don't re-type.** The line is usually one sentence; paste it under a dated heading on the target page. The page now holds the fact.
- **Time:** about three minutes for the 35–70 lines in a one-week slice (at 5–10 lines a day).

### Finding things later

| You want | Do |
|---|---|
| Anything about a topic | Obsidian search for the project, the system or a name; or open the project note and read its **Linked** and **Unlinked mentions** |
| What's new for a team | Open the team's note: the base blocks and the Backlinks pane show everything linked to it (Part 7) |
| All lines of one kind | Search the tag (`tag:#decision`, `tag:#risk`, `tag:#idea`) — or, once it exists, the dedicated record type (Part 9) |

Search takes operators: `file:`, `path:`, `content:`, `tag:`, `line:()`, `[property:value]`, quotes for exact phrases and `/regex/`; results sort by name or date, not by relevance [23][29]. `line:(atlas freeze)` finds both words **on the same line** — exactly what you want for one-line notes.

> **[Assumption to verify — partial words]** I did **not** find a source that states how Obsidian's search treats partial words, and I have not tested it. Try it once (`migr` should find `migration` if it does substring matching). If you want the opposite — whole words only — a community plugin adds a whole-word toggle to the search pane [30]. Either way, write lines with the full words you will remember.

Why not file carefully at capture? In a field study of 345 email users and 85,000 re-finding actions, people who invested in folder structures were no more successful at finding things than people who searched [1]; end to end the gap was small, and the filing itself costs extra time [6]. Email isn't notes, so treat it as supporting evidence, not proof; the practical rule that follows is the one other practitioners reach: organize what search cannot find [4][7].

### How big can it get?

At 5–10 lines a day over roughly 230 working days, that is **1,150–2,300 lines a year** — in about 230 daily files. I found no documented limit on vault size, and I found no measurement of a vault with tens of thousands of files; the reasoning is only that views read properties, not lines, so the number of lines does not slow a base — the number of *notes with properties* does, and that stays in the hundreds (Part 8). That is an inference.

### What does not go in the daily note

| Not a line | Goes to |
|---|---|
| An action | Todoist |
| Anything said inside a scheduled meeting | That meeting's note (Part 8) |
| Performance feedback, wins or concerns about a person | That person's 1:1 note — and check your company's rules about where such information may be stored |
| Credentials or secrets | A password manager |
| Real data that has its own source of truth — metrics, tickets, incidents | The tool that owns it; the vault keeps a link and a one-line reading |

---

## Part 4 — PARA in Obsidian: organizing by actionability, not topic

### Origin, and how it relates to GTD

PARA comes from Tiago Forte's *Building a Second Brain*, where it is the "Organize" step of a larger loop called **CODE** — Capture, Organize, Distill, Express [5][31]. That parallels GTD's own Capture step neatly: GTD governs the flow of *actions* (handled by Todoist, Part 1); PARA governs the structure of *knowledge* (handled by Obsidian, this part and onward). The two frameworks aren't competing — they cover different halves of the same problem. Notes (Part 3) is where Capture happens for knowledge; the databases are where it lives once it has earned a home.

### Four categories, ordered by actionability

PARA's central move is to file things by **how actionable they are right now**, never by subject. The question is never "what is this about" — it's "how ready for action is this":

```mermaid
flowchart LR
    P["🗂️ Projects<br/>most actionable"] --> A["🟩 Areas<br/>ongoing, no deadline"] --> R["🟨 Resources<br/>low actionability"] --> AR["📦 Archive<br/>inactive"]
```

| Category | Definition | Example |
|---|---|---|
| **Projects** | A defined outcome with an end date, spanning multiple work sessions | "Migrate the core database to a managed provider" |
| **Areas** | An ongoing responsibility with no end | "Team Atlas operations" |
| **Resources** | Reference material or an interest, with no responsibility attached | "Failover runbook" |
| **Archive** | Everything else — out of sight, not deleted | A finished project, a defunct system |

Items **flow** between categories over time: a Resource can become a Project the moment you decide to act on it; a Project becomes Archive when it's done; an Area can go inactive and move to Archive.

> **The golden rule** (Tiago Forte's own words): never create an empty folder, tag, or database before you have real content for it. Structure built "for later" before it's needed is the single most common mistake in systems like this — and the easiest one to avoid.

### Why PARA fits Obsidian specifically

Every note in Obsidian is a file you own, and a file can carry **properties** (structured fields at the top) *and* free text below — the two things PARA needs: structured Projects and Areas, plus open pages for narrative and context. There is no forced split between "database" and "page".

Obsidian does not prescribe a layout, and practitioners disagree: some run the four PARA folders with atomic notes inside Areas; Obsidian's own CEO runs a near-folderless vault that routes notes by a `categories` property [16]. This guide takes the middle path that fits a manager's work: **four light PARA folders, and `type` properties that do the real filtering**. Because views filter on `type`, not on the folder, moving a note between folders never breaks a view.

### Closing things out: when "Archive" means a status, not a move

Forte's original model treats Archive as a place you move things to. For anything that has a Status field, Obsidian does better: **let the status do the archiving, and split the view instead of moving the note.**

- A project has `status: Done`. One view of the Projects base excludes it for the day-to-day list; a second view shows only `Done` as a running record — still filterable by team, still sortable.
- A service moves to `Deprecated`, a decision to `Superseded`, a risk to `Closed` — and they leave the default view without leaving the vault.
- The physical `Archive/` folder is for notes that have **no status of their own**: a team note for a team that no longer exists, a Resources page that went stale. Moving a note is cheap in Obsidian — links to it are updated automatically (the default setting; confirm *Automatically update internal links* is on).

Ideas have no record type: an idea is a line tagged `#idea`, reviewed quarterly. When it is acted on, it graduates into a project note, and the line is deleted.

---

## Part 5 — Record type or page? A decision framework

### The four questions

Every time something new needs a home in Obsidian, the same four questions decide the format:

| Question | Signal for a Page | Signal for a Record type |
|---|---|---|
| How many items, in total? | Few and stable (up to ~8–10) | Many, or growing over time |
| Do they all share the same "shape" (the same fields)? | No — each one is its own world | Yes — the same properties across all of them |
| Do you need to compare, filter, or sort several at once? | No | Yes |
| Is it a structure that repeats often? | Not repetitive | Yes, and duplicating it by hand is annoying |

Rule of thumb: two or more answers on the same side decide it. On a tie, default to what you already have today — migrating from a plain page to a record type later is cheap.

Two corollaries:

- **Two record types with the same shape are one record type.** That is why *Someday / Ideas* was folded into Notes: both had a title, tags and a created time.
- **If the real data lives in another tool, it isn't a record type here.** Obsidian holds the definition and the link (Part 9).


> **Property types in Obsidian, and what that means for design.** Obsidian properties are *text, list, number, checkbox, date, date and time* and *tags*. There is **no Select** (I know this from the Properties documentation, not from a source I fetched for this guide): a "status" is a text property whose allowed values are a convention. Two consequences: keep status vocabularies short (`Now · Next · Later · On Hold · Done`), and put the default value in the template so that nobody types it. A typo creates a row that no view shows, so each base has a health-check view for values outside the list (Part 6).
>
> **When to use a link property instead of plain text:** only when you need the connection from both sides (the team note showing its projects) or when the same value would otherwise be repeated in three or more record types. A link property holds a wikilink in quotes — `team: ["[[Atlas]]"]` — and Bases can filter on it [32].
>
> **List vs text:** a *list* property (`team: [...]`) lets a note carry none, one or several values, as Tags do in a database. Use it for team (a project can span teams); use plain text for single states.

### From note to record type: the graduation ladder

New kinds of information show up all the time: decisions, risks, technical debt, vendor facts. Creating a record type for each one *before* it recurs is the premature structure the golden rule warns against — and, worse, it brings back the capture-time question "where does this go?". So every new kind starts at the bottom of a ladder and climbs only when it has earned it.

```mermaid
flowchart LR
    R0["Rung 0<br/>A note whose title says what it is"] -->|"third one written"| R1["Rung 1<br/>A tag and a filtered view of Notes"] -->|"need a field only this kind has"| R2["Rung 2<br/>A dedicated record type"]
```

| Rung | What it is | Cost | Climb when |
|---|---|---|---|
| **0** | A note whose title carries the kind: `Decision: all new services publish to the Event Bus` | Zero | You write the **third** one of that kind |
| **1** | The tag `decision` plus a filtered view of Notes | One tag, one view | You want to **sort or filter by a field only this kind has** — Status, Impact, Ring |
| **2** | A dedicated record type with that kind's few fields (Part 9) | One record type, a handful of properties | — |

The **rule of three** is the trigger for the first climb: the first note of a kind is just a note, the second is a coincidence, the third is a pattern. The second trigger — needing to sort by a field that only that kind has — is what justifies a record type. Until then a filtered view of Notes does the job and costs nothing.

To climb to rung 2: create the record type from the ready-made schema in Part 9, then move the existing rows over. A record type row can usually be moved into another record type with matching property names carrying over, but test that with one row first.

---

## Part 6 — The Obsidian structure

### Setting it up

| Step | What | Notes |
|---|---|---|
| 1 | **Install Obsidian** and create one vault | Free for personal use, and since February 2025 free for work too — the commercial licence is optional [33][34] |
| 2 | **Vault location on Android: device storage, not app storage** | The choice decides which sync methods work: external apps such as Syncthing cannot read app storage [35] |
| 3 | **Core plugins on:** Daily notes, Templates, Bases, Properties, Backlinks, Search, Quick switcher, Bookmarks, Note composer | All ship with the app |
| 4 | **One community plugin: Templater** | Needed only for the Weekly note template (Part 3) and for date-aware templates; skip it if you will type the weekly embeds by hand |
| 5 | **Sync** | Obsidian Sync costs US$4 per user per month billed annually (end-to-end encryption, version history) [34]. Free on Android: **Syncthing-Fork**, which the 2026 guides call the best free answer, or Git/cloud plugins such as Remotely Save [35]. Prices are listed in US dollars; check the euro price at checkout |
| 6 | **Templates folder** `_Templates/` with one template per record type (Part 8) | Core Templates plugin; set the folder in its settings |
| 7 | **Daily notes** → folder `Daily`, format `YYYY-MM-DD`, template `_Templates/Daily` | The one-line template from Part 3 |

**Community plugins are code that runs inside the app with access to your files.** Install few, from the in-app browser, and prefer ones with many downloads. This guide needs one (Templater). Nothing here needs Dataview: Dataview is for line-level and always-on queries, whereas Bases covers interactive views of properties, and tasks do not live in the vault [36].

> **Optional: show a project's Todoist tasks on its page.** Community plugins can display Todoist tasks inside notes; *Todoist Sync* (by jamiebrynes7, about 170,000 downloads) renders query blocks of tasks [37]. If you want it, use it **read-only**: a query block on the project note searching the project name. Do not use the two-way sync plugins; they copy actions into the vault, which breaks "one home per thing" (Part 1). I have not tested any of them.

### Top level and the front door

Four PARA folders, plus the working folders:

```
Vault/
├── Home.md                  ← the front door (Bookmarked, opened at start)
├── Daily/                   ← 2026-12-07.md …  (the inbox)
├── Weekly/                  ← 2026-12-04.md …  (the review)
├── Projects/                ← one note per project
├── Areas/
│   ├── Teams/               ← Atlas.md, Cobalt.md, Beacon.md, Org-wide.md
│   ├── People/              ← Ana.md …
│   ├── 1-1s/                ← 1-1 Ana.md …
│   └── Meetings/            ← Platform weekly sync.md …
├── Resources/               ← runbooks, house rules, "Metrics I watch"
├── Archive/                 ← notes with no status of their own
├── _Templates/
└── _Bases/                  ← Projects.base, Team view.base, Health.base
```

Daily navigation does **not** go through the folders. It goes through **Bookmarks** (the core plugin; Obsidian's equivalent of Favorites) and the `Home` note.

```
🔖 Bookmarks (5–6)
   Home
   Today (the daily note)
   Projects.base
   Weekly review (latest)
   Atlas · Cobalt   ← one slot may rotate
```

`Home.md` is a short note with the embeds you look at every day: `![[Projects.base#Needs a look]]` (empty when everything is fine) and links to the team notes. There is nothing to maintain.

Rules:

- **At most six bookmarks.** A note earns one if it is opened at least weekly.
- **Today is always first.** It is the capture point.
- **The team notes are the second front door.** Each shows everything linked to its team (Part 7).

### Projects

Projects live in `Projects/`, one note per project, in the project's own name. A note is a project when it has an end, spans several work sessions and deserves a status. The rest:

| It is... | It goes in |
|---|---|
| Has an end, spans several work sessions, worth a Status | A note in `Projects/` with `type: project` |
| Short-lived and one-off, nothing to track | A line in the daily note (with a note of its own if it needs a body) |
| An action | Todoist |
| A scheduled meeting | `Areas/Meetings/` |

### Roadmaps: continuous, not a Project

*Only relevant if you create the optional Roadmap record type (Part 9).* A roadmap is an ongoing responsibility that keeps producing new instances (2027, 2028…). The fix is the one used for meetings: **no "Roadmap 2027" and "Roadmap 2028" as separate notes** — one record type accumulating items across every year, with a `year` property, and a `horizon` property (`This year` / `Next year` / `Someday`) as the honest low-confidence default. An item crosses into Projects when its status becomes `In Progress` and a project is linked; the roadmap item stays as the record of when the idea became real work. Both arrows into Projects are manual.

```mermaid
flowchart LR
    Idea["💡 Lines tagged #idea"] -->|you decide to act| Proj[("🗂️ Projects base<br/>status: Later / Next / Now")]
    Road["🗓️ Roadmap items<br/>horizon: Someday / Next year / This year"] -->|"status → In Progress<br/>project linked"| Proj
    Proj -->|status → Done| Fin["Stays in the base<br/>status = Done"]
```

### Resources and Archive

- **Resources** — commands, guides, house rules, process notes, runbooks, and single reference pages such as *Metrics I watch* (Part 9). Reference material that doesn't expire and has no single owner.
- **Archive** — whatever is no longer needed, grouped by year; always a destination, and (per Part 4) only for notes with no status of their own.

### Health checks

One base, `Health.base`, with views that should all be empty: *Projects with a status outside the list*; *Notes of any type with no `team`*; *Projects in `Now` with no `next_check`* (the Todoist side is checked in the review, Part 8). Open it monthly.

---

## Part 7 — The Teams note: a relational hub

People, 1:1s, Meetings, Projects and the inbox lines each need some notion of "which team" — and so do the optional record types. Without a dedicated note per team, the same list of names would be typed as text in many places and would drift the first time a team is renamed. A **team note** (`Areas/Teams/Atlas.md`) is the single place where the team exists; other notes point to it with a link property, and renaming the file updates every link.

```mermaid
graph LR
    Teams[("⭐ Team notes")]
    Lines["Inbox lines"] -->|"link, added at triage"| Teams
    People["People"] -->|team| Teams
    OneOnOne["1:1 notes"] -->|team| Teams
    Meetings["Meetings"] -->|"team (Org-wide if for all)"| Teams
    Projects["Projects"] -->|"team (list)"| Teams
    SC["Service Catalog"] -.->|"team (optional)"| Teams
    Roadmap["Roadmap"] -.->|"team (optional)"| Teams
    Dec["Decisions"] -.->|"team (optional)"| Teams
    RD["Risks and Debt"] -.->|"team (optional)"| Teams
    Radar["Technology Radar"] -.->|"team (optional)"| Teams
    Meetings -.->|"project (optional)"| Projects
    RD -.->|system| SC
```

Each team note is a full page: free text about the team (how it works, its priorities) and, in the body, the views of everything linked to it.

### A team page with a view per record type — the part Obsidian does better

A team page that shows "this team's projects, people and meetings" needs one filtered view per record type. A **base embedded in a note** can filter on **the note it sits in**: `this` is the embedding note [32]. So one base, embedded in the team template, shows the right rows for *every* team, and teams that already exist get the new section by pasting the same three lines.

`_Bases/Team view.base`:

```yaml
filters:
  and:
    - 'team.contains(this)'
views:
  - type: table
    name: Projects
    filters:
      and:
        - 'type == "project"'
        - 'status != "Done"'
    order:
      - file.name
      - status
      - priority
      - next_check
  - type: table
    name: People
    filters:
      and:
        - 'type == "person"'
    order:
      - file.name
      - role
  - type: table
    name: Meetings
    filters:
      and:
        - 'type == "meeting"'
    order:
      - file.name
      - meeting_type
      - file.mtime
```

In the team template body:

```
## Projects
![[Team view.base#Projects]]
## People
![[Team view.base#People]]
## Meetings
![[Team view.base#Meetings]]
```

The pane at the bottom of the note (Backlinks) adds the lines and any page that links to the team.

> **[Assumption to verify]** The `this`-based filter and the `list.contains(this)` form come from the Bases syntax page, which shows `authors.contains(this)` for a list of links [32]. I have not run this base. Create it on one team first and check that the Projects section lists only that team's projects; if `contains(this)` does not match, try `team.contains(this.file)` or `list(team).contains(this)`.

**Every note has a team.** A project or meeting that belongs to no single team gets `[[Org-wide]]`, and one that spans several gets all of them. That gives one rule everywhere: *`team` is empty* always means someone forgot, never *it's for everyone*. The health base (Part 6) has a view per record type filtered to an empty `team`.

| If you want… | Do |
|---|---|
| Just to see what is linked | Open the team note: the Backlinks pane |
| Filters and sorting on one team's data | The embedded base views above |
| Projects grouped by team | In `Projects.base`, a view grouped by `team` — note that a list property puts a project with two teams in **one combined group**, not in each [38] |
| One selector that filters every view at once | No such thing in core Bases; open a team note instead |

Bases show rows from notes only, not from lines; there is no union of "notes + lines" in one table. For that, search.

---

## Part 8 — The core records

Five record types, besides the inbox lines. Each is a note with a `type` property; the templates live in `_Templates/`.

### Projects

*`Projects/`. One note per project. The base: `_Bases/Projects.base`.*

| Property | Type | Notes |
|---|---|---|
| (file name) | Name | The initiative's name, in the words you use for it: `DB migration` |
| `type` | Text | Always `project` |
| Check | Formula (in the base) | Shows ⚠️ when `next_check` has passed and the project isn't `Done`. See below |
| `status` | Text | `Now` · `Next` · `Later` · `On Hold` · `Done` — see below |
| `priority` | Text | Optional — `P1` · `P2` · `P3`, blank by default. Mirrors Todoist's own priority: only set when one `Now` project is genuinely more urgent than the rest, not as a habit |
| `next_check` | Date | Optional — the next date you want to *look* at this project again. Different from `target` (when it should finish) |
| `target` | Text | Optional — a meaningful target or timeframe (`2027`, `Q2 2027`, `Dec 2026`). Text, not a date, because "Q2 2027" is not a day |
| `team` | List of links | `["[[Atlas]]", "[[Cobalt]]"]`; `[[Org-wide]]` for team-agnostic ones |

The file's creation and modification dates are free (`file.ctime`, `file.mtime`): no field is needed for "how long did this idea sit before it became a project".

Ticket links and the like are **not** a property. If a project has one, put it in the page body, under *Links*.

**Default template — the project note skeleton** (`_Templates/Project.md`):

```
---
type: project
status: Next
priority:
next_check:
target:
team: []
---
Objective      One or two sentences. What is true when this is done?
Context        Why now, who is involved, what it depends on
Assumptions    What we're taking on faith, and how to check it
Plan           Phases as plain text — no checkboxes. The next step goes to
               Todoist only when it is actually next.
Decisions      Dated lines — 24 Oct: chose X over Y because Z
Links          Ticket (e.g. PLAT-120), documents, dashboards
Document       A sub-note for the document being prepared, if there is one
```

**Status values.** `Now` = being worked on this period, `Next` = decided, not started, `Later` = idea with weight, `On Hold` = blocked or waiting (only `Chase` tasks in Todoist), `Done` = finished. Closing a project means changing `status`; the note stays (Part 4).

**The base** (`_Bases/Projects.base`). Column order follows the design: name → check → status → priority → next check → target → team.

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
    order:
      - file.name
      - formula.Check
      - status
      - priority
      - next_check
      - target
      - team
  - type: table
    name: Needs a look
    filters:
      and:
        - 'next_check && next_check < today() && status != "Done"'
    order:
      - file.name
      - status
      - next_check
  - type: table
    name: Done
    filters:
      and:
        - 'status == "Done"'
    order:
      - file.name
      - target
      - team
```

Sort each view from the **Sort** menu (for *Active*: `next_check`, earliest first). Obsidian's base help describes filters, formulas, `groupBy`, `order` and per-view filters [32][39].

### Keeping projects visible without tasks in Todoist

Todoist holds only actions and reminders (Part 1), so a project can have no task at all and still be alive. The risk is that it quietly rots. The Projects base covers that with **one date and one formula**:

| Piece | What it does |
|---|---|
| **`next_check`** | You set it when you move a project to `Now` or `Next`, or whenever you look at it: "I want to see this again on…" |
| **Check** (⚠️) | Appears when that date has passed and the project isn't `Done`. Nothing notifies you; the weekly review opens the base, so you see it there |

**How the warning stays visible.** Bases offers no row colouring: I found no conditional-format option in the Bases syntax or views help [32]. What it does offer is **grouping by a formula**, and grouping by `Check` in descending order puts every ⚠️ row in a **band at the top**, under a group header, with the calm rows below. A second view, **Needs a look**, shows *only* the warning rows, so it is empty when everything is fine. Embed that one in `Home` and in the Weekly note: an empty box is the signal that there is nothing to do. (Community plugins that add colours to Bases views exist; I have not evaluated them.)

Every ⚠️ ends in one of three ways: **set a new date**, **clear the date** (nothing to watch), or **change the status** (`On Hold` or `Done`).

**The rule that closes the gap:** every `Now` project has either an open task in Todoist or a future `next_check`. A `Now` project with neither is the one that nobody will notice.

**Where the line is between the two tools:**

| Need | Where |
|---|---|
| To be nudged at a specific time | A Todoist task with a date and time |
| To look at a project during the weekly review | `next_check` in the project note |

> **[Assumption to verify]** The formula uses `today()` and date comparison, which the Bases syntax page documents; the exact form `next_check < today()` is the page's pattern for dates but is not shown verbatim [32]. Check on one project that a date of today does **not** show ⚠️ and yesterday's does, and that an empty date shows nothing. Also check that grouping by a formula property is accepted in the group menu (a forum example groups by `formula.group`) [40].

### Teams

*`Areas/Teams/`. Directly in Areas; bookmarked as needed — the relational hub from Part 7.*

| Property | Type | Notes |
|---|---|---|
| (file name) | Name | Short form — this is what shows up everywhere the team is linked, so it stays compact (`Atlas`) |
| `type` | Text | `team` |
| `full_name` | Text | The spelled-out version (`Platform Infrastructure`) |
| `aka` | Text | One line — an alias, a former name (`Old SRE team`). Also add it to Obsidian's `aliases` property so that links and unlinked mentions find it |

Keep one extra note, **Org-wide** (`full_name: Cross-team`), for anything that belongs to no single team. It is used in **every** record type.

### People

*`Areas/People/`. Reached from the team note or the 1:1.*

| Property | Type | Notes |
|---|---|---|
| (file name) | Name | The person's name |
| `type` | Text | `person` |
| `team` | List of links | |
| `role` | Text | Job title or function |

"Date of the last 1:1" is not a field: open the 1:1 note and read its last dated section, or show `file.mtime`.

### 1:1s

*`Areas/1-1s/`. One note per person, not per session. Bookmarked.*

| Property | Type | Notes |
|---|---|---|
| (file name) | Name | `1-1 Ana` |
| `type` | Text | `one-on-one` |
| `person` | Link | `"[[Ana]]"` |
| `team` | List of links | |

Body: a **Next** block at the top, followed by dated sections — one per session. The note is never recreated, it only grows. This is also the right home for performance feedback, wins and concerns about a person — not the inbox (Part 3).

### Meetings

*`Areas/Meetings/`. Recurring and one-off meetings live together, distinguished by `meeting_type`.*

| Property | Type | Notes |
|---|---|---|
| (file name) | Name | The series name (recurring) or the meeting's name (one-off) |
| `type` | Text | `meeting` |
| `meeting_type` | Text | `Recurring` · `On Demand` |
| `project` | Link | Optional — links a one-off meeting to a project |
| `team` | List of links | `[[Org-wide]]` = cross-team; add a project as well when the meeting is about one (the two links are independent) |

Usage rule: one note per recurring **series** (never per occurrence) — the body grows with one dated section per session. Notes taken *during* a scheduled meeting live here; notes from anywhere else go to the daily note.

---

## Part 9 — Optional record types: which ones earn a place

An engineering lead can be tempted to build a record type for every artefact the literature mentions: a technology radar, a technical-debt register, a risk log, SLOs, KPIs, an initiatives tracker. Most of them *don't* deserve one. This part runs every candidate through the same test and gives the honest verdict — including the several that stay as a section or a page.

### The test

Apply in this order. A candidate needs to pass all four to become a record type.

| # | Test | Fails when... |
|---|---|---|
| 1 | **Same few fields?** Do all the items share a shape (Part 5)? | Each item is its own world |
| 2 | **Has it recurred?** Have you written at least three notes of this kind (the rule of three, Part 5)? | You're building it "for later" |
| 3 | **A field only this kind has?** Is there something you'd sort or filter by that Notes can't express (Impact, Ring, Status)? | A tag and a filtered view would do |
| 4 | **Is the real data elsewhere?** If the numbers or the records live in another tool, Obsidian keeps the definition and a link, not a copy (Part 11, principle 9) | A dashboard, ticket system or wiki is the source of truth |

On top of the test, the usual question from Part 11, principle 7: name the concrete question the record type answers *today*.

### Verdicts at a glance

| Candidate | Verdict | Home | Why |
|---|---|---|---|
| Inbox lines · Projects · Teams · People · 1:1s · Meetings | **Core record types** | Part 8 | Every workspace of this kind needs them |
| **Service Catalog** | ✅ **Optional record type** — if you own systems | Technology | Structure below; SLO is a property and a section here |
| **Roadmap** | ✅ **Optional record type** — if you set direction across teams | Technology | Structure below; one record type for every year |
| **Decisions** | ✅ **Optional record type** — create at the third `Decision:` note | Technology | Append-only records with status and supersession; same shape every time [41][42] |
| **Risks and Debt** | ✅ **Optional record type** — *one* record type, with a `Type` | Technology | Risks, issues and technical debt share most fields; the type-specific ones are optional [43][44][45] |
| **Technology Radar** | 🟡 **Conditional record type** — only if you set or advise technology direction across teams | Technology | A stance (Adopt/Trial/Assess/Hold) with 30–80 items, not an inventory [46][47] |
| **SLOs and reliability** | ❌ **No record type** — a section and one property on Service Catalog | Service Catalog | One SLO per service, a small count by design, with live numbers in monitoring [48][49] |
| **KPIs and metrics** | ❌ **No record type** — one page | Resources | A handful of metrics; the numbers live in dashboards [50] |
| **Technical initiatives** | ❌ **No record type** | Roadmap → Projects | Already two record types' job; a third would duplicate them [51] |
| **Incidents and postmortems** | ❌ **No record type** — link to the official postmortem | Notes + the company's tool | The source of truth is elsewhere [52] |
| **Runbooks, how-tos** | ❌ **Pages** | Resources | Each has its own shape; a handful of pages |
| **Hiring pipeline, OKRs** | ❌ **Out of scope** | The company's tools | Others own the data |
| RAID's *Assumptions* and *Dependencies* | ❌ **No separate record type** | Project page · Todoist `Chase` | An assumption belongs to a project; a dependency is a follow-up |

These verdicts assume a personal workspace for someone leading several teams. If your role changes — you start owning an incident process, or a hiring pipeline with nowhere else to live — re-run the test; a "no" can become a "yes".

### How to create one in Obsidian

A new kind of thing becomes a record type in four steps: **(1)** a template in `_Templates/` with `type: <kind>` and the few properties it needs; **(2)** a base (or a view in an existing one) filtered by that `type`; **(3)** a line in `Home` or a Bookmark only if you open it weekly; **(4)** move the existing lines in by *Extract current selection* (Part 3). Nothing else — no folder is needed until the third technology record type exists (Part 6).

### Field types used in the schemas below

The schemas that follow are written once, for any tool. In Obsidian:

| Schema says | In Obsidian |
|---|---|
| Title | The file name |
| Select | A **text** property with a fixed list of values (a convention; put the default in the template) |
| Multi-select / Tags | A **list** property, or inline `#tags` |
| Relation → X | A **link** property (`"[[X]]"`), or a list of links; two-way is automatic through backlinks |
| Date | A **date** property |
| Rollup | A Bases **formula** or summary |
| Text · URL | A **text** property |

### Two structures that used to be core

**Service Catalog** and **Roadmap** are no longer core. They are worth creating only if you own systems or set direction across teams — which is the same test as every other record type in this part. Their structures are kept here so that you can create them in minutes when the time comes.

### Service Catalog (optional)
*In Areas (or in Technology, once it exists). Not bookmarked — reached from the team note. Living memory for the systems and assets you own.*

| Field | Type | Notes |
|---|---|---|
| Name | Title | The system or asset's name |
| Team | Relation → Teams | |
| Category | Select | `Database` · `Messaging` · `CI/CD` · `Cloud` · `Infra/Platform` · `Provider` — see below |
| Criticality | Select | 🔴 Critical · 🟠 Important · 🟢 Low |
| Status | Select | `Active` · `Legacy` · `Deprecated` — see below |
| SLO | Select | `Defined` · `Missing` · `n/a` — answers one question: *which critical systems still have no SLO?* (Part 9) |
| `file.mtime` | Built-in | Free staleness signal — if it's old, the entry probably needs a look |

| Category | Examples |
|---|---|
| `Database` | PostgreSQL, MySQL, MongoDB, a data warehouse |
| `Messaging` | Kafka, RabbitMQ, Amazon SQS |
| `CI/CD` | GitLab CI, Jenkins, GitHub Actions |
| `Cloud` | AWS, GCP, Azure |
| `Infra/Platform` | Kubernetes, Terraform, Ansible, HashiCorp Vault, a legacy job scheduler, a midrange system |
| `Provider` | An observability vendor, an on-call tool, an identity provider |

Not a strict taxonomy — `Infra/Platform` in particular spans everything from a modern orchestrator to a decades-old scheduler, and that's fine: the field only needs to answer "roughly what is this," not draw a precise line.

| Value | Meaning |
|---|---|
| `Active` | In use and still being built on — new capabilities can go into it |
| `Legacy` | Still in use, still depended on — but frozen. Nothing new gets added; it's kept running, not grown |
| `Deprecated` | No longer used. Nothing live depends on it anymore |

Page body, with five fixed sections: *Known Limitations*, *Common Issues and Fixes*, *Improvement Ideas*, *Useful Links*, and **SLO** — the definition (indicator, target, window, error budget, dashboard link), never the live numbers, which stay in the monitoring tool (Part 9).

### Roadmap (optional)
*Optional. In Areas (or in Technology, once it exists). Not bookmarked. One record type spanning every year — see Part 6 for why this is never recreated per year.*

| Field | Type | Notes |
|---|---|---|
| Name | Title | The initiative or theme |
| Horizon | Select | `This year` · `Next year` · `Someday` — the honest default; use until a specific year is a real decision |
| Year | Select | `2026` · `2027` · `2028` … — optional, filled in only once genuinely committed |
| Status | Select | `Planned` · `In Progress` · `Done` · `Cut` |
| Theme | Select | Optional grouping, e.g. `Reliability`, `Developer Experience`, `Cost` |
| Team | Relation → Teams | `Org-wide` for cross-team initiatives |
| Related Project | Relation → Projects | Filled in once the item is committed and work begins |
| `file.ctime` | Built-in | How long an initiative has been on the radar before being planned |


### Decisions

**Question it answers:** *What did we decide about X, why, and is it still valid?*

**Create it when** you write the third `Decision:` note (Part 5). Until then, `Decision:` notes with the tag `decision` and a filtered view do the job.

The format comes from Architecture Decision Records: one record per significant decision, with a title, a status, the context, the decision and its consequences [41][42]. Records are never edited once accepted — a decision that no longer holds is *superseded* by a new one, so the reasoning behind past choices stays readable [41]. Recording the confidence level, and what change in context would reopen the decision, is a small habit that makes the log far more useful later [41]. Routine implementation choices don't need an entry.

| Field | Type | Notes |
|---|---|---|
| Name | Title | The decision as a short statement: `All new services publish to the Event Bus` |
| Status | Select | `Proposed` · `Accepted` · `Superseded` · `Rejected` |
| Team | Relation → Teams | Multiple allowed; `Org-wide` = cross-team |
| Confidence | Select | `High` · `Medium` · `Low` — low-confidence decisions get revisited first |
| Superseded by | Relation → Decisions | Optional — filled in when a later decision replaces this one |
| `file.ctime` | Built-in | The date of the decision |

Default template for the page body:

```
Context        What forces this decision now?
Decision       What are we doing? One paragraph.
Consequences   What gets easier? What gets harder?
Revisit when   What change in context would reopen this?
```

Views: **Active** (Status not `Superseded` or `Rejected`) · **By team** · **Low confidence** · **All**. Review quarterly: `Proposed` and low-confidence items only.

A technology moving between rings of the radar *is* a decision: link the two [47].

### Risks and Debt

**Question it answers:** *What could hurt us, what already hurts us, and what are we carrying?*

**Create it when** the third `risk` or `debt` note appears. It is **one** record type with a `Type`, not three, because the types share almost everything — a team, a system, an impact, a status — and RAID practice itself keeps risks and issues distinct but tracks them in one log with a category column [44]. The fields that differ by type are simply optional. RAID guidance does warn that each type needs slightly different fields to be useful [43]; the two that matter here are likelihood (for risks) and effort (for debt).

| Type | Means | Example title |
|---|---|---|
| **Risk** | It might happen; it hasn't | `Single point of knowledge on the legacy scheduler` |
| **Issue** | It has happened and it's hurting now | `Nightly warehouse load takes 3h and rising` |
| **Debt** | A shortcut you're paying interest on | `Kubernetes is two minor versions behind` |

| Field | Type | Notes |
|---|---|---|
| Name | Title | A condition and its consequence, not a topic |
| Type | Select | `Risk` · `Issue` · `Debt` |
| Impact | Select | `High` · `Medium` · `Low` — if it happens, or as it is today |
| Likelihood | Select | `High` · `Medium` · `Low` — **risks only**; a risk with no likelihood is just a list of worries [43] |
| Effort | Select | `S` · `M` · `L` — **debt only**; lets you sort "high impact, low effort" first [45] |
| Status | Select | `Open` · `Mitigating` · `Accepted` · `Closed` — `Accepted` means you knowingly live with it |
| Team | Relation → Teams | |
| System | Relation → Service Catalog | Two-way: a system's page shows every risk and debt item against it |
| `file.ctime` | Built-in | How long it has been carried |

Add **later**, when you first need the question: `Owner` (Relation → People — "what does Ana own?", useful in a 1:1) and `Project` (Relation → Projects — "which project pays this debt down?"). Not before.

Rules that keep it honest:

- **Track only what you will act on.** Begin with the essential fields and expand based on real outcomes [45].
- **Every open, high-impact item has a next action — and the action lives in Todoist**, as a task with the project name. Obsidian holds the item; Todoist holds the verb.
- **Debt is paid through Projects.** Technical debt at scale is rarely repaid by ad-hoc fixes; it is repaid by deliberate migrations [51]. When you decide to pay an item, it becomes (or joins) a Project, and you add the `Project` relation then.
- A risk that happens changes `Type` to `Issue`; it doesn't become a new row.

Views: **Open · High impact** · **By system** · **Debt: impact × effort** (grouped by Impact) · **Closed**. Review monthly: every open high-impact item either has a next action, is `Accepted`, or is `Closed`.

### Technology Radar

**Question it answers:** *What is our stance on technology X — should a team start using it?*

**Condition:** you set or advise technology direction across more than one team. If you don't, skip it.

The model is the Thoughtworks Technology Radar: four quadrants — Techniques, Tools, Platforms, Languages and Frameworks — and four rings — Adopt, Trial, Assess, Hold [46]. Their litmus test for moving something from Assess to Trial is serious use on real project work [46].

A radar is a **stance**; the Service Catalog is an **inventory**. They are different things and shouldn't be merged: a system can be `Active` in the catalog and on `Hold` in the radar — keep running it, don't start new uses.

| Ring | Meaning |
|---|---|
| **Adopt** | Proven, the default choice where it fits |
| **Trial** | Worth using on low-risk work, to gain real experience |
| **Assess** | Worth exploring to understand it; not tried hands-on yet |
| **Hold** | Proceed with caution; don't start new uses |

| Field | Type | Notes |
|---|---|---|
| Name | Title | The technology or technique |
| Quadrant | Select | `Techniques` · `Tools` · `Platforms` · `Languages and Frameworks` |
| Ring | Select | `Adopt` · `Trial` · `Assess` · `Hold` |
| Team | Relation → Teams | `Org-wide` when it applies to everyone |
| `file.mtime` | Built-in | Free staleness signal |

Page body: one line on why it sits in that ring, and a link to the decision that put it there [47]. Views: **By ring** (grouped by ring) · **By quadrant** (grouped by quadrant). Review quarterly: what moved, what's stale. Radar items usually number 30–80, share the same fields and are filtered by ring — which is why this one *is* a record type, unlike the next three.

### SLOs and reliability: a section, not a record type

**Question:** *Do my critical systems have objectives, and are we meeting them?*

It fails tests 3 and 4. There is one SLO per service, and the number of objectives is kept small on purpose — every SLO is a promise someone has to watch and defend, and one you can never use to win a conversation about priorities probably isn't worth having [49]. The live numbers come from observability data, not from Obsidian [48].

So the answer is built from pieces that already exist:

- A **`SLO` property** on Service Catalog (`Defined` · `Missing` · `n/a`). The view *Criticality = Critical and SLO = Missing* is the to-do list.
- A **`SLO` section** in each Service Catalog page body — the *definition*, never the live numbers:

```
SLI        What is measured (e.g. the share of connection attempts that succeed)
SLO        Target and window (99.95% over 28 days)
Budget     100% − SLO = 0.05% ≈ 20 min of full downtime per 28 days
Dashboard  Link to the monitoring tool — the numbers live there
Owner      Who defends it
Policy     What changes when the budget is spent (e.g. freeze risky changes)
```

The error budget is simply 100% minus the SLO [48]; 0.05% of a 28-day window (40,320 minutes) is about 20 minutes.

- A **recurring row in Meetings** — *Monthly reliability review* — whose page grows one dated entry per month: what the dashboard said, what was decided.

### KPIs and metrics: a page, not a record type

**Question:** *What do I watch, where, and what was the last reading?*

It fails tests 1, 3 and 4: a handful of metrics (a page, by Part 5's count), each living in its own dashboard. A record type would invite copying numbers into Obsidian, which are stale the next day.

The answer is **one page in Resources, *Metrics I watch***, with a table of at most eight rows and one manually updated column:

| Metric | Why | Source | Owner | Cadence | Last reading |
|---|---|---|---|---|---|
| Deployment frequency | Delivery speed | CI dashboard | Elena | Weekly | 14/day (Oct 23) |
| Lead time for changes | Delivery speed | CI dashboard | Elena | Weekly | 2.1 days (Oct 23) |
| Change failure rate | Stability | Incident tool | Ana | Monthly | 12% (Sep) |
| Time to restore service | Stability | Incident tool | Ana | Monthly | 38 min (Sep) |

Those first four are the DORA metrics: deployment frequency and lead time for changes measure velocity; change failure rate and time to restore service measure stability [50]. They don't compare well *between* teams — a team deploying twice a day and one deploying once a month aren't playing the same game [50] — so use them to watch a team against its own history.

Between monthly readings, oddities go to Notes with the tag `metric`. If the page ever passes ~10 rows or needs per-team filtering, it is time to climb the ladder (Part 5).

### Technical initiatives: already covered

**Question:** *What are the big technical efforts, and where do they stand?*

Two record types already answer it: **Roadmap** (intent, horizon, theme) and **Projects** (execution, Status). A third would hold the same rows twice. A large migration is a Project with several teams in its Team relation and the plan in its body — and migrations are, after all, the mechanism by which technical debt actually gets paid at scale [51]. To tell strategic work from routine, use the Roadmap's `Theme` (`Reliability`, `Cost`, `Developer Experience`).

### Incidents and postmortems: link, don't copy

A proper blameless postmortem has an owner, reviewers, an impact statement, a timeline, contributing factors and action items with owners and dates — and a repository where it is kept [52]. Your company already has that home. A copy in Obsidian would just be a second, staler version.

What Obsidian *does* hold:

| What | Where |
|---|---|
| A pointer | A note: `Atlas: core DB failover incident Oct 14, postmortem in the wiki (core-db)` |
| A lesson that changes how you work | A Risks and Debt row, or a Decision |
| A postmortem action you own | A Todoist task with the project name |

If you personally run the postmortem process and no other home exists, that's the moment the test is re-run.

### Runbooks, hiring, OKRs

- **Runbooks and how-tos** are pages in Resources: each has its own shape, and they number in the handful. When they pass ~10 and share a template, they become a record type (Part 5).
- **Hiring pipeline and OKRs** belong to the company's tools. Obsidian keeps at most a link and, in a meeting page, the decision of the week.
- **RAID's Assumptions** live in the *Assumptions* line of the project page (Part 8); **Dependencies** are `Chase` tasks in Todoist (Part 1).

---

## Part 10 — Daily and weekly rituals

There is **one** review: the weekly review. Everything slower (monthly and quarterly checks of the optional record types) is an add-on you attach to it later, not a separate habit. Splitting the rhythms into many reviews is what makes people drop all of them.

```mermaid
flowchart LR
    M["🌅 Morning — 2 min"] --> D["☀️ During the day<br/>capture only"] --> E["🌙 End of day — 2 min"] --> F["📅 Weekly review — 20 min"]
    F -.-> M
```

### The daily rhythm

| Moment | Duration | What happens |
|---|---|---|
| **Morning** | 2 min | Open the "Due in 7 days" filter (overdue included). Pick the notebook's Big 3 — use yesterday's draft line if there is one. |
| **During the day** | — | Capture: an action → task list, information → Notes (one line, team first). The notebook stays open for thinking and drawing. |
| **End of day** | 2 min | Close the notebook's symbols (`✓`, `→`, `✕`). Anything marked `✕` gets cleared from the task list too. Optionally, draft tomorrow's first item. |

### The weekly review: one meeting with yourself

**When:** the same slot every week (Friday afternoon works well), 20 minutes, phone away. It runs from a **single recurring task** in the task list whose description *is* the agenda — copy the block below into it.

| # | Item | What you do | Min |
|---|---|---|---|
| 1 | **Tasks** | Open *Due in 7 days*. Overdue: do, reschedule or delete. **Capacity check:** more than about 15 tasks? Move the least important to a later week *before* adding anything new | 3 |
| 2 | **Follow-ups** | Open *Follow-ups*. Send the nudges that are due, set the next date, close what arrived | 2 |
| 3 | **Projects** | Open the Projects base (the ⚠️ rows are grouped on top). Resolve every ⚠️: new `Next check`, clear it, or set `On Hold` / `Done`. Each `Now` project must have an open task (search its name in the task list) or a future `Next check` | 3 |
| 4 | **New lines** | Open this week's Weekly note: it shows each day's inbox. One fate per line: Act / Keep / File / Graduate / Toss (Part 3) | 4 |
| 5 | **Old lines** | The same Weekly note shows the inbox of five weeks ago. One fate per line: File / Leave (Part 3) | 3 |
| 6 | **Next week** | Look at the calendar and *Due in 7 days*. Choose the one thing for a **protected focus block of 30+ minutes** and book it | 3 |
| 7 | **Close** | Anything still loose, on paper or in your head → task list or Notes | 1 |
| | | **Total** | **19** |

**Copy-paste for the task description:**

```
Weekly review — 20 min, phone away
1. Tasks (3): filter "Due in 7 days". Overdue: do / reschedule / delete. More than ~15? Push the least important out first.
2. Follow-ups (2): filter "Follow-ups". Send due nudges, set next date, close what arrived.
3. Projects (3): the Projects base; ⚠️ rows are grouped at the top. Resolve each warning sign in Check: new Next check date / clear it / set On Hold or Done. Each project in Now needs an open task (search its name in Todoist) or a future Next check.
4. New lines (4): Weekly note, this week's days. Act (task) / Keep (link it) / File (move it) / Graduate (own note) / Toss (delete).
5. Old lines (3): Weekly note, five weeks ago. File into its page / Leave.
6. Next week (3): calendar + "Due in 7 days". Pick ONE thing for a 30+ min focus block and book it.
7. Close (1): anything loose (paper, head) goes to Todoist or Notes.
Bad week: do 1 and 2 only (5 min). Skipped a week: don't catch up.
```

**Rules that keep it alive**

| Situation | Do |
|---|---|
| Normal week | The seven items (about 20 minutes) |
| **Bad week** | Minimum review, 5 minutes: items 1 and 2 only. Everything else waits one week |
| **Skipped a week** | Don't catch up. Run the normal review next time; if the unprocessed lines pass ~30, run item 4 twice that week |
| **Takes too long** | Cut, don't extend. The review is the part of GTD people most often drop, and it gets dropped when it grows [3][53] |
| **Trigger** | A recurring task, fixed time. Pair it with something you like (coffee) [53] |
| **Protected block** | At least 30 minutes, sized to the task and movable when the week changes. A light borrow from time blocking, not scheduling every hour [54] |

### Later: add-ons for slower things

Do **not** start with these. Once the weekly review is a habit and you have created the corresponding record type, attach the checks to specific weeks as extra lines of the same agenda. The task is the same, only the description grows.

| What | When | What happens |
|---|---|---|
| **Risks and Debt** *(optional record type)* | First review of the month | Open, high-impact items: each has a next action in the task list, or is `Accepted`, or `Closed` |
| **Metrics I watch** *(page)* | First review of the month | Update the *last reading* column |
| **Service Catalog** *(optional record type)* | First review of the month | Sort by modified date, oldest first; open a few entries. Check the view *Critical and SLO = Missing* |
| **Reliability review** *(Meetings row)* | First review of the month | Read the dashboards for systems with a `Defined` SLO; add one dated entry |
| **Decisions, Technology Radar** *(optional record types)* | First review of the quarter | `Proposed` and low-confidence decisions; what moved ring, what is stale |
| **Roadmap** *(optional record type)* | First review of the quarter | Recheck anything still on a rough `Horizon` |
| **Ideas** *(search `#idea`)* | First review of the quarter | Skim, oldest first; drop what is not going anywhere. This keeps the list of ideas from becoming a graveyard |

---

## Part 11 — General principles for structuring any new record type

1. **Few properties** — only the ones that answer a real filtering or sorting question.
2. **The right type for each field** — a list for several values; text with a fixed vocabulary for a state; a date only for real dates; a link only when you gain the view from the other side. Obsidian has no Select, so fewer values and a default in the template.
3. **The file name identifies the note on its own** — without needing to open it.
4. **Rich content lives in the note body**, never in a property — properties are for filtering, not for narrating.
5. **Two or three views cover almost everything** — one filtered for daily use, one that shows only what needs attention, one for the rare full audit.
6. **Let the file's own dates do free work.** `file.ctime` and `file.mtime` exist for every note at no cost and with no discipline required. Prefer them over a manual "last updated" field whenever editing the note *is* the update. Reserve a manual date for a signal Obsidian can't infer: `next_check` is a person deliberately saying "look at this again", which is a different fact from "something changed".
7. **Before adding anything — a record type, a link, even a single property — name the concrete question it answers today.** Not one you might have someday; one you actually have right now. If you can't name it, it is decoration, not structure.
8. **A kind of thing has one home.** Tasks never live in the vault; knowledge never lives in Todoist. And two record types with the same shape are one record type — that is how Someday / Ideas became a tag.
9. **If the real data lives in another tool, store the definition and the link, not the data.** Metrics, incidents, tickets and SLO numbers stay where they are produced.
10. **New kinds of information climb a ladder.** A line, then a tag and a search, then a record type — one rung at a time, with the rule of three as the first trigger (Part 5).
11. **Prefer the plain thing.** A good Obsidian vault is mostly notes and links; properties and bases are for the few things that need a table. A community write-up on vault design puts it bluntly: most of what is written about the "perfect" vault is noise, and over-engineering properties is the common failure [55].

If the notes of one `type` start needing very different properties from one another, that's a sign they should be two types — or not a record type at all.

---

## Part 12 — Seeing it filled in

The worked example is a separate file, **`example-workspace-obsidian.md`**, so this document stays about the system and not about one company's data. It shows, with dummy data for a fictional company:

- the vault tree, a week of daily-note lines, the Weekly note and the Friday triage;
- the Projects base with its ⚠️ band, the team notes with their embedded views, People, 1:1s and Meetings;
- the optional record types (Service Catalog, Roadmap, Decisions, Risks and Debt, Technology Radar) as examples of what you *could* add later;
- Todoist with tasks, subtasks and the three filters; a notebook page; a full week day by day.

Treat the optional record types there as samples of the structures in Part 9 — none of them is required.

---

## Appendix — Evidence and sources

Sources for the tool-independent parts (GTD, PARA, the research on searching versus filing, Todoist limits) are the established references (GTD, PARA and the search-versus-filing studies). The Obsidian-specific rows are the help pages and changelogs of Obsidian itself, plus a few forum threads and blog posts where the help does not say. Third-party pages are marked as such; prices are US dollars as listed.

| # | Source | Used for |
|---|---|---|
| [1] | IBM Research: *Am I wasting my time organizing email?* — https://researcher.ibm.com/publications/am-i-wasting-my-time-organizing-email-a-study-of-email-refinding | Folders vs search (345 users, 85,000 actions) |
| [2] | Obsidian forum: Bases and tasks (task details are in file contents, not read by Bases) — https://forum.obsidian.md/t/bases-support-for-tasks/103074 | Why tasks stay in Todoist |
| [3] | GTD overview — https://developers.fabric.so/learn/getting-things-done | Capture points, weekly review as critical success factor and failure point |
| [4] | Second brain glossary — https://weekplan.net/academy/glossary/second-brain/ | One trusted inbox; organize only when retrieval fails |
| [5] | Forte Labs: Building a Second Brain overview — https://fortelabs.com/basboverview/ | CODE; action items to the task manager, notes to the notes app |
| [6] | Caveat on the study's headline numbers — https://www.getmailbird.com/organize-email-inbox/ | Per-operation vs end-to-end timings |
| [7] | Evan Hahn: only organize when you cannot search — https://evanhahn.com/only-organize-when-you-cannot-search | Search before structure |
| [8] | Todoist usage limits — https://todoist.com/help/articles/usage-limits-in-todoist | 5 free projects, 300 active tasks per project |
| [9] | Todoist free plan limits — https://www.usecarly.com/blog/todoist-free-plan-limits/ | 3 filters; reminders |
| [10] | Todoist filters — https://todoist.com/help/articles/how-to-best-use-filters | `search:` syntax; filter limits |
| [11] | GTD with Asana: rename the task instead of subtasks — https://forum.asana.com/t/dependencies-bringing-child-tasks-to-my-tasks-once-parent-task-is-completed/49596/19 | Subtasks only for non-predictable steps |
| [12] | Todoist review — https://crm.org/news/todoist-review | Free plan includes subtasks |
| [13] | GTD forum: projects with waiting-fors — https://forum.gettingthingsdone.com/threads/projects-with-waiting-fors.5708 | Follow-up as a dated next action |
| [14] | Waiting For list template — https://super-productivity.com/blog/gtd-waiting-for-list/ | Waiting For vs next action |
| [15] | Pat Kua: top tools for engineering managers — https://www.patkua.com/blog/top-tools-for-engineering-managers/ | Effective managers take and review notes |
| [16] | Knowledge-base patterns for a technical Obsidian vault in 2026 (properties-first, daily-note inbox, near-folderless) — https://laoujin.github.io/Atlas/research/2026-04-30-upgrading-a-personal-obsidian-workflow-in-2026/knowledge-base-patterns-for-a-technical-vault/ | Vault design |
| [17] | Obsidian help: Android (widgets, "All files" access) — https://obsidian.md/help/android | Capture widgets |
| [18] | Obsidian mobile changelog 1.11.4 (Quick Settings tile, shortcuts, widgets) — https://obsidian.md/changelog/2026-01-12-mobile-v1.11.4/ | Android capture paths |
| [19] | QuickDaily: Android widget and floating window for the daily note (forum) — https://forum.obsidian.md/t/obsidian-widgets-and-floating-windows-on-android-quickdaily-app/119888 | Third-party capture |
| [20] | Obsidian mobile changelog 1.14.0 (iOS Quick Capture; Android widget shows note name) — https://obsidian.md/changelog/2026-09-02-mobile-v1.14.0/ | iPhone capture |
| [21] | Obsidian help: Backlinks (linked and unlinked mentions) — https://obsidian.md/help/Plugins/Backlinks | Triage by linking |
| [22] | Obsidian forum: the Link button in Unlinked mentions — https://forum.obsidian.md/t/quick-unlinking-from-the-linked-mentions-section/114608 | One-click linking |
| [23] | Obsidian help: Search (operators, properties) — https://obsidian.md/help/plugins/search | Finding things |
| [24] | Templater: `tp.date.now(format, offset, …)` — https://silentvoid13.github.io/Templater/syntax.html | Weekly note template |
| [25] | Obsidian help: Create a base (embed `![[File.base#View]]`) — https://help.obsidian.md/bases/create-base | Embedding views |
| [26] | GTD forum: the two-minute rule belongs to the clarify step — https://forum.gettingthingsdone.com/posts/149872 | Act outcome in triage |
| [27] | Obsidian note composer (extract selection) — https://obsidian.md/help/plugins/note-composer | Graduating a line |
| [28] | *How to Take Smart Notes* summary — https://www.ybrikman.com/blog/2023/08/10/how-to-take-smart-notes/ | Fleeting notes must be processed |
| [29] | Obsidian Search mastered (line:, block:, sorting) — https://www.dsebastien.net/obsidian-search-mastered-quick-switcher-search-operators-and-bases/ | Search operators |
| [30] | Community plugin: Advanced search (whole-word toggle) — https://community.obsidian.md/plugins/advanced-search | Whole-word search |
| [31] | BASB book summary — https://mmapped.blog/posts/16-building-a-second-brain | CODE, PARA |
| [32] | Obsidian help: Bases syntax (filters, formulas, `this`, dates, groupBy) — https://obsidian.md/help/bases/syntax | Check formula; team views |
| [33] | Obsidian is now free for work (Feb 2025) — https://obsidian.md/blog/free-for-work/ | The commercial licence is optional |
| [34] | Obsidian pricing (free; Sync US$4 per user per month billed annually; Publish US$8) — https://obsidian.md/pricing | Cost and what is free |
| [35] | How to sync Obsidian on Android for free (Syncthing-Fork, vault location) — https://www.stephanmiller.com/sync-obsidian-android-free/ | Sync options |
| [36] | Obsidian forum: Dataview vs Bases — https://forum.obsidian.md/t/dataview-vs-bases/113073 | Why no Dataview |
| [37] | Todoist Sync plugin for Obsidian (jamiebrynes7) — https://community.obsidian.md/plugins/todoist-sync-plugin | Optional read-only task list |
| [38] | Obsidian forum: Bases grouping by a list property (one combined group; intended) — https://forum.obsidian.md/t/bases-group-by-sorting-improvement-make-a-note-fall-into-multiple-groups/107097 | Grouping by team |
| [39] | Obsidian help: Bases views (sort, group, one grouping property per view) — https://obsidian.md/help/bases/views | Views |
| [40] | Obsidian forum: group by a formula property (example) — https://forum.obsidian.md/t/how-to-group-bases-by-month/109597 | Grouping by Check |
| [41] | Martin Fowler: Architecture Decision Record — https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html | Status, consequences, confidence, supersession |
| [42] | Nygard's ADR template — https://docs.clan.lol/decisions/template | Title, status, context, decision, consequences |
| [43] | RAID in project management — https://www.ppm.express/blog/what-is-raid-in-project-management | Fields differ per type |
| [44] | RAID log template — https://affine.pro/blog/raid-log | One table with a category column |
| [45] | Technical debt register — https://routine.co/blog/posts/ai-technical-debt-prioritize | Track only what you will act on |
| [46] | Thoughtworks: build your own Technology Radar — https://www.thoughtworks.com/en-ca/insights/blog/build-your-own-technology-radar | Quadrants, rings, litmus test |
| [47] | Technology Radar and ADRs — https://concepts.dsebastien.net/concept/technology-radar/ | Radar positions, decisions explain |
| [48] | Google SRE Workbook: implementing SLOs — https://sre.google/workbook/implementing-slos/ | SLI, SLO, error budget |
| [49] | SRE book notes on SLOs — https://dev.to/bitmaybewise/sre-book-notes-service-level-objectives-5aom | Keep SLOs few; defend the ones you pick |
| [50] | DORA metrics — https://www.checklyhq.com/learn/incidents/dora-metrics | Four key metrics; comparison caveat |
| [51] | Will Larson: paying technical debt at scale — https://www.infoq.com/presentations/stripe-technical-debt | Migrations as the mechanism |
| [52] | Blameless postmortem template — https://oneuptime.com/blog/post/2026-07-30-blameless-postmortem-template/view | Postmortem structure and repository |
| [53] | Todoist: how to make GTD stick (weekly review, overcommitting, saying no) — https://www.todoist.com/inspiration/gtd-tips | Review skipped; capacity check |
| [54] | GTD Forum: Time Blocking and GTD — https://forum.gettingthingsdone.com/threads/time-blocking-and-gtd.18942/post-149343 | Light time blocking vs every-hour blocking |
| [55] | Practitioner notes: don't overdo properties and data views — https://gist.github.com/jenningsb2/6bfac5db32a9cd0efa03354f5b3e814d | Keep it plain |

### Things to verify in-app

| # | What to verify | If it does not hold |
|---|---|---|
| 1 | Obsidian search matches **partial words** (`migr` → `migration`) | If not, write full words or add the whole-word/partial plugin of your choice |
| 2 | The Android daily-note widget puts the cursor where you can type at once; what the Quick Settings tile does | Make the empty bullet the only content of the template; use the widget → tap path |
| 3 | The `Check` formula: today is **not** ⚠️, yesterday is; empty date shows nothing; grouping by the formula works | Use `dateBetween`-style alternatives from the Bases function list, or show the `Needs a look` view only |
| 4 | `team.contains(this)` in an embedded base lists only that team's rows | Try `team.contains(this.file)` or `list(team).contains(this)` |
| 5 | The Weekly note template renders (Templater offsets), embeds are editable or at least open on click | Type the dates by hand once; the rest of the system does not depend on it |
| 6 | Embedding a named view: `![[Projects.base#Active]]` | Embed the whole base and let the first view be the one you want |
| 7 | Whether Android Syncthing-Fork (or your chosen sync) keeps the vault in sync quickly enough for capture on the phone and review on the desktop | Use Obsidian Sync (US$4/month billed annually) or capture to the phone's daily note and review there |
| 8 | Todoist `search:` finds a word inside brackets | Search without brackets |
| 9 | Dates: weekly offsets and `YYYY-MM-DD` daily note names match your Daily notes settings | Align the format in Daily notes settings |
| 10 | If your work rules allow Android's "All files" access and a local vault | Do not use this edition for work data; keep the vault on a managed device |
