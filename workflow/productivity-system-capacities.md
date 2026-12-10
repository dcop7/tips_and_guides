# A Personal Productivity System: Capture, Triage, Review — Capacities edition (free plan)

*A guide you can use with any tools — shown here with Todoist, Capacities (free Basic plan) and a paper notebook.*

This guide describes a way to keep track of work when you lead several things at once: teams, projects, systems, people. It has two layers.

1. **The idea** (next section) — a small model that does not depend on any product. If you understand it, you can build the system in whatever tools you already use.
2. **The reference implementation** (Parts 1–11) — the same model built with **Todoist** (actions), **Capacities** (information and structure) and a **paper notebook** (today's focus), following two well-known frameworks: **GTD** (*Getting Things Done*, David Allen) for capturing and acting on tasks, and **PARA** (Tiago Forte, *Building a Second Brain*) for organizing knowledge.

**This guide is built around how Capacities actually works, on the free Basic plan.** Everything in Capacities is a typed *object* (a Page, a Person, a Project…) with *properties*; objects link to each other with `@` mentions and show *backlinks*; and the **daily note** is the official inbox [1]. Saving and embedding **queries is a Pro feature**; on every plan you can still filter and sort an object type's dashboard [2]. So this edition uses **no queries at all**. Where the Pro edition had a live list, this one has something that costs a little more attention and nothing in euros: a sorted dashboard, two-way linked properties, contextual backlinks and tag pages. Part 6 says exactly what you give up, and what Pro would add if you ever want it.

Everything here is a snapshot of a working design, detailed enough to copy as-is. Every name, team, system and number in the examples is fictional; a complete filled-in example is in the companion file `example-workspace-capacities.md`, and a one-page summary is in `cheatsheet-capacities.md`.

Numbers in square brackets, like [3], point to the sources in the [Appendix](#appendix--evidence-and-sources).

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
- [Part 4 — PARA in Capacities: organizing by actionability, not topic](#part-4--para-in-capacities-organizing-by-actionability-not-topic)
  - [Origin, and how it relates to GTD](#origin-and-how-it-relates-to-gtd)
  - [Four categories, ordered by actionability](#four-categories-ordered-by-actionability)
  - [Why PARA fits Capacities specifically](#why-para-fits-capacities-specifically)
  - [Closing things out: when "Archive" means a status, not a move](#closing-things-out-when-archive-means-a-status-not-a-move)
- [Part 5 — Object type or page? A decision framework](#part-5--object-type-or-page-a-decision-framework)
  - [The four questions](#the-four-questions)
  - [From note to object type: the graduation ladder](#from-note-to-object-type-the-graduation-ladder)
- [Part 6 — The Capacities structure](#part-6--the-capacities-structure)
  - [Setting it up](#setting-it-up)
  - [The space and the front door](#the-space-and-the-front-door)
  - [Projects](#projects)
  - [Roadmaps: continuous, not a Project](#roadmaps-continuous-not-a-project)
  - [Resources and Archive](#resources-and-archive)
- [Part 7 — The Team object: a relational hub](#part-7--the-team-object-a-relational-hub)
  - [A Team page that fills itself: two-way linked properties](#a-team-page-that-fills-itself-two-way-linked-properties)
- [Part 8 — The core objects](#part-8--the-core-objects)
  - [Project](#project)
  - [Keeping projects visible without tasks in Todoist](#keeping-projects-visible-without-tasks-in-todoist)
  - [Team](#team)
  - [Person](#person)
  - [Meeting](#meeting)
- [Part 9 — Optional object types: which ones earn a place](#part-9--optional-object-types-which-ones-earn-a-place)
  - [The test](#the-test)
  - [Verdicts at a glance](#verdicts-at-a-glance)
  - [How to create one in Capacities](#how-to-create-one-in-capacities)
  - [Field types used in the schemas below](#field-types-used-in-the-schemas-below)
  - [Two structures that used to be core](#two-structures-that-used-to-be-core)
  - [Service Catalog (optional)](#service-catalog-optional)
  - [Roadmap (optional)](#roadmap-optional)
  - [Decisions](#decisions)
  - [Risks and Debt](#risks-and-debt)
  - [Technology Radar](#technology-radar)
  - [SLOs and reliability: a section, not an object type](#slos-and-reliability-a-section-not-an-object-type)
  - [KPIs and metrics: a page, not an object type](#kpis-and-metrics-a-page-not-an-object-type)
  - [Technical initiatives: already covered](#technical-initiatives-already-covered)
  - [Incidents and postmortems: link, don't copy](#incidents-and-postmortems-link-dont-copy)
  - [Runbooks, hiring, OKRs](#runbooks-hiring-okrs)
- [Part 10 — Daily and weekly rituals](#part-10--daily-and-weekly-rituals)
  - [The daily rhythm](#the-daily-rhythm)
  - [The weekly review: one meeting with yourself](#the-weekly-review-one-meeting-with-yourself)
  - [Later: add-ons for slower things](#later-add-ons-for-slower-things)
- [Part 11 — General principles for structuring any new object type](#part-11--general-principles-for-structuring-any-new-object-type)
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
| **Information** | What did I hear, decide or learn, and where do I look it up? | Add one line in seconds; search by whole words; optional fields (team, tags); filtered views | Lines in your daily note, linked to objects | Any notes app or spreadsheet with search and filters |
| **Today** | What am I focusing on today? | Work without notifications or email; disposable | A paper notebook | A plain text note, a whiteboard, an index card |
| **Structure** | What are my projects, teams, people, systems — and how do they link? | Records with fields, filters and links between them | Typed objects (Project, Team, Person, Meeting) with properties | A database or notes tool with relations (check each product's free-plan limits) |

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
7. **Structure is earned.** Start with a handful of object types. A new one appears only after the same kind of note has shown up three times (the rule of three).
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
| **Week 3** | A Project type and a Team type (needed to link daily-note lines to them) |
| **Later** | People (with their 1:1 log) and Meetings — four core object types in all |
| **Only when needed** | Optional object types (Part 9) — each one only after the rule of three says so |

### How to read the rest

Parts 1–3 are the three places you capture into (Todoist, notebook, Notes). Parts 4–9 are the Capacities side: organization, object types, properties, optional object types. Part 10 is the weekly review and the daily rhythm. Part 11 is a checklist for designing any new object type. Part 12 points to the filled-in example. If you use other tools, read each Part as a description of *what the place does*; the tool names are the reference implementation.

---

## The reference implementation at a glance

Most productivity systems collapse because one tool is asked to do everything. This system gives each tool a single, non-overlapping responsibility. Capacities has its own task manager and calendar integration (both Pro); this guide uses neither — a task has one home, and that home is Todoist.

```mermaid
flowchart TD
    A[Something needs your attention] --> B{What kind of thing is it?}
    B -->|"An action: do, chase, verify"| Todoist[("📋 Todoist")]
    B -->|"Today's focus"| Notebook[("📓 Paper notebook")]
    B -->|"Something I heard, decided or learned"| Notes[("📝 Capacities: a line in today's daily note")]
    B -->|"Structure: a project, a team, a person"| Obj[("🗂️ Capacities: an object with properties")]
```

| Tool | Answers the question | Time horizon | Governing framework |
|---|---|---|---|
| **Todoist** | What do I need to *do*, *chase* or *verify*? | Now / this week | GTD |
| **Paper notebook** | What am I focusing on *today*? | Today, disposable | — |
| **Capacities** | What did I *hear, decide or learn* — and what do I need to look up? | Months / years | PARA |

| If it's... | It goes to | Example |
|---|---|---|
| An action, a reminder, a follow-up | Todoist | `Chase Ana for replication lag numbers (DB migration)` |
| One of today's three priorities | Notebook (shortlist from Todoist) | `□ Verify rollback test passed` |
| Something heard, decided or learned, in one line | Capacities → a line in today's daily note | `Atlas: cutover rehearsal needs a 4h freeze window (DB migration)` |
| A project, a team, a person | Capacities → an object of that type | A **Project** object `DB migration` |
| Notes taken *inside* a scheduled meeting | Capacities → that meeting's object | A dated section in `Platform weekly sync` |

How the pieces move, end to end:

```mermaid
flowchart LR
    subgraph IN["Capture — seconds, no filing"]
        TQ["📋 Todoist quick-add"]
        NQ["📝 One line in today's daily note"]
    end
    subgraph WEEK["Weekly review — 20 min"]
        R1["Todoist: 7-day filter, follow-ups"]
        R2["Project dashboard sorted by Next check"]
        R3["Daily notes: this week and five weeks ago"]
    end
    subgraph HOMES["Where things end up"]
        H1["🗂️ Linked to a Project or Team object"]
        H2["✅ Done or deleted"]
    end
    TQ --> R1 --> H2
    NQ --> R3 --> H1
    R3 -->|"an action was hiding in a line"| TQ
    R2 --> H1
```

---

## Design principles

Eight rules explain every choice below. Each one comes from the GTD and second-brain literature, from research, or from the limits of the free tiers of Todoist and Capacities.

| # | Principle | In practice | Evidence |
|---|---|---|---|
| 1 | **Capture without classifying** | One drop zone per kind of thing. Where it lives is decided later, in batch. | GTD's capture rules: few capture points, emptied regularly [4]; a default "drop zone" so you never debate where something belongs [5] |
| 2 | **Two inboxes, not twelve** | Actions → Todoist. Information → Notes. The notebook is for focus, not capture. | Action items go to the task manager, notes to the notes app [6]; minimize capture locations [4] |
| 3 | **One home per thing** | No task in Capacities, no knowledge in Todoist, no checklist that mirrors a plan. | Mirrors of a plan drift out of sync the first time the plan changes |
| 4 | **Search before structure** | Write titles that stand alone; add structure only where search fails. | IBM field study: people who filed into folders were not more successful at finding things [3]; retrieval is mostly opportunistic [7]; "only organize what search cannot find" [8]; organize only when retrieval failed [5] |
| 5 | **Name the project, don't code it** | The project's own name, in the words you use, appears in Capacities, Todoist and Notes alike — one search finds everything. No codes to memorise. | Plain text in titles needs no schema to maintain; a code you must recall is friction at capture |
| 6 | **An object type must earn its place** | Line → @link or tag → sorted dashboard → object type, in that order (Part 5). | Forte's golden rule (Part 4); Part 11, principle 7 |
| 7 | **One weekly review, about 20 minutes** | One meeting with yourself, one agenda; slower checks are add-ons to it, never separate habits. | The weekly review is GTD's critical success factor — and where it most often breaks down when it gets long [4] |
| 8 | **Link, don't copy** | Metrics, incidents and tickets live in their own tools; Capacities holds the definition and the link. | A copied number is out of date the next day |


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

Todoist is used here purely as a capture-and-action engine: quick-add from any device, reliable notifications. It deliberately does **not** try to hold knowledge, context, or history — that is what the daily note and the Capacities objects are for (Part 3). That discipline is what keeps capture fast.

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

Todoist's "Projects" feature just means a simple container here — a folder to file a task into, nothing more. That's different from "a Project" in the GTD or PARA sense (a multi-step initiative with a defined outcome and an end date), which lives in Capacities instead (Part 8). The word never carries that heavier meaning inside Todoist.

| Container | What goes in |
|---|---|
| `#Work` | Every action or reminder about work |
| `#Personal` | Anything outside work |

**The rule that decides whether something belongs in Todoist at all:** *does it need me to do something, or to remind me of something?* Yes → Todoist. No → it is information (Notes) or the state of a project (the Project objects, Part 8). A project with nothing to do right now has no task, and that is normal — the Project object tracks it, with a date to look at it again (Part 8).

**Attention is not a container.** An earlier version of this system split work in two, by "how bad is it if I forget this?". In practice that recreated the project list inside Todoist, even for projects with no action to take. Two things do that job with one decision less at capture time:

- the **priority flag** (below) marks what must not be dropped;
- the **project name in the title** (next section) lets search group everything about a project.

Short enough to use as each container's description field:

| Container | Description |
|---|---|
| `#Work` | Actions and reminders about work. Project name at the end of the title when it belongs to a project |
| `#Personal` | Anything outside work |

Two containers, both flat. No sub-projects, no nesting. The free plan allows five active personal projects [9][10], so this leaves three spare. No Labels are used at all: the project name in the title does the job a label would, as plain text, with no schema to maintain. A delegated or stalled task is caught by the `Chase` convention and the weekly review instead (below, and Part 10).

### The project name in the title

There is no code to memorise. A task, a note line and a Capacities project are linked by nothing more than **the project's own name, written the way you would say it**: in brackets at the end of a Todoist title — `(DB migration)`, `(CI revamp)` — and as plain words in a note line.

| Where | How the name appears |
|---|---|
| Capacities → the Project object | The object's title *is* the project name: `DB migration` |
| Todoist → task titles | At the end: `Prepare cutover runbook (DB migration)` |
| Capacities → daily-note lines | At the end, as plain text: `Cobalt: new runner images land Nov 3 (CI revamp)`. At triage the words can become an `@` mention (Part 3) |

Search then does the grouping:

| Search for `migration` in... | Returns |
|---|---|
| Todoist (search bar, or `search: migration`) [11] | Every open task whose title contains the word |
| Capacities (search) | The Project object and every daily note that mentions the word |

Rules, kept deliberately loose:

- **Use words you would naturally type.** Any word from the project's name works as a search term, so you never need to remember an exact code.
- **Forgot the name? Don't stop.** Capture the task without it and add the name at the weekly review, or search a word you remember from the task. The `Project` type dashboard is the list of names.
- **Renaming a project costs only search grouping.** Old titles stay readable; they just stop appearing under the new word. Inside Capacities, `@` mentions follow the object.
- A system or ongoing area may get a name too (`Core DB`, `Compliance`) if you keep writing it in tasks and notes. If it has none, nothing breaks.
- There is no link *from* Capacities *to* Todoist, by design: nobody opens a project page wondering which tasks exist; they open Todoist and search the name (Part 11, principle 7).

> **[Assumption to verify]** Todoist documents `search:` with a single keyword [11]. A word inside brackets in a title should match as plain text, but this hasn't been confirmed in-app. Test it once with a real project before relying on it.

### Subtasks: decompose a task, never mirror a plan

Subtasks answer one question: *what are the steps of this one concrete task?* They never answer *what is the plan for the project?* — the plan is text in the Capacities project page (Part 8).

| Use subtasks when | Don't, when |
|---|---|
| The task has three or more genuinely distinct steps | The steps are completely predictable and sequential — just rename the task to the next step [12] |
| Steps have different due dates or different people | You'd be pre-loading the project's later phases |
| You're about to start the task | The project is still `Next` or `Later` |

Rules that keep this light:

- **Create subtasks when you start the task**, not in advance. A pre-loaded stack of subtasks is a second copy of the Capacities page, and the two drift apart the first time the plan changes.
- A step that needs more than a day, its own deadline, or another owner becomes a **standalone task** with the project name.
- Todoist caps active tasks per Todoist project at 300, sub-tasks included [9] — plenty, but a reason not to hoard.
- The free plan includes subtasks [13].

> **[Assumption to verify]** Whether subtasks accept their own due date on the free plan hasn't been confirmed in-app.

```
☐ Prepare cutover runbook (DB migration)              due Fri
    ☐ Collect failover steps from Ana
    ☐ Draft the runbook
    ☐ Review with the Atlas on-call
```

### Follow-ups: the Waiting For list without labels

GTD keeps a *Waiting For* list for everything you depend on someone else for [14][15]. The practical trick that works in any task manager: record the follow-up as a next action with a due date — the date you'll check, not the date you expect the result [14].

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

The free plan allows exactly three saved filters [11][10], so these three use every slot. Everything else is a search-bar query (a project name, a person) — which is how this system is meant to be used anyway. A saved filter trades a repeated mental query for a single tap.

### Optional: the parent-task pattern for crowded projects

By default there is **no** parent task per project: tasks carry the project name and search groups them. The older pattern — one undated parent task per `Now` project in `#Work`, holding subtasks — is kept as an option for the rare project that has **five or more open tasks in parallel** and needs them grouped on screen.

If you use it, keep its rules tight:

- Only for `Now` projects; created when Status moves to `Now`, checked off when it moves to `Done`.
- The parent task never has a due date; dates live on its subtasks, and only when real.
- Named after the project (the one exception to verb-first); the Capacities page URL goes in its description.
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

Three things to notice. Tasks about a project end with its name; the others don't, and nothing else distinguishes them — one list, one decision. Subtasks appear under exactly one task, the one being worked on. And both `Chase` tasks have the date of the *next nudge*. Priority appears once: most days, nothing is flagged. A project with no task today (say, one in `Next`) simply doesn't appear here; it lives in the Project objects.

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

Todoist captures *actions*. But a large share of a manager's day isn't actions: a fact someone mentions about a system, a process that changed, a decision made in a corridor, a risk that surfaced in passing. If the answer to "where does this go?" is "in the right object", capture fails, because choosing the object while the person is still talking is exactly the decision that makes capture fail.

The fix follows two rules from the literature. GTD says to **minimize capture locations** and empty them regularly [4]. Building a Second Brain says to **capture first and organize later**, and is explicit about the split: action items go to the task manager, notes go to the notes app [6][5]. So the system has exactly two inboxes — Todoist for actions, **the daily note** for information — and the notebook stays what it is (today's focus, never capture). Engineering managers describe the same habit: the more effective ones diligently make notes and review them daily and weekly [16].

**Why the daily note, and not one object per note?** Because that is how Capacities is meant to be used. Its own playbook says to send everything to the daily note so that you never ask "where does this go?" while capturing, and then to turn the daily note into structure: lines become objects [1]. The same page suggests turning action items into Capacities tasks; this system sends them to Todoist instead.

| | Todoist | Notes (Capacities) |
|---|---|---|
| Holds | Things to do, chase, verify | Things heard, decided, learned |
| One item is | A task with a verb | A one-line bullet in today's daily note |
| Organized by | Container (Work / Personal) + project name | `@` mentions of Team and Project objects, block tags, plus search |
| Cleared when | Done | Never — it is a record; only tossed lines are deleted |
| Reviewed | Daily (filters) + Friday | Friday triage (≤ 5 min) |

### What counts as a note

| Kind | Example line | Kind word (optional tag) |
|---|---|---|
| Fact about a system | `Beacon: warehouse nightly load now takes 3h, was 1h (warehouse)` | system |
| Process change | `Cobalt: new runner images land Nov 3, expect a flaky week (CI revamp)` | process |
| Decision | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` | decision |
| Risk | `Risk: only one person knows the legacy scheduler setup` | risk |
| Technical debt | `Atlas: Kubernetes is two minor versions behind` | debt |
| Metric reading | `Cobalt: build cache hit rate dropped to 55% (CI revamp)` | metric |
| Idea | `Idea: weekly 15-min "ask the platform" office hours` | idea |
| Vendor or external | `Vendor X renewal due Jan 15, pricing +20% (Access review)` | vendor |
| Planning input | `Quarterly planning: Cobalt wants CI templates in H1 (CI revamp)` | planning |

The kind is a word in the line (`Decision:`, `Risk:`, `Idea:`), which search finds. Capacities also lets you tag **blocks**, not only whole objects [17], and a tag's own page lists the blocks tagged with it, with their context [18] — so at triage you can turn the word into a tag and get an Ideas or Decisions list for free (see *Views*, below).

### Capture rules

1. **One line, one bullet.** If it needs a paragraph, write the line now and the paragraph in an object later (Graduate, below).
2. **Team first**, as a prefix: `Atlas: ...`. Cross-team or unknown → no prefix.
3. **Project name last**, as plain words in brackets, when the line is about a project or system.
4. **A line that still makes sense in three months** — who or what, not "check this".
5. **No `@` mentions and no tags at capture, unless it is free.** On a phone, creating a mention while someone is talking costs more than the line. At the desk, typing `@Atlas` is fine. Triage adds the rest.
6. **If it's an action, it's a Todoist task, not a line.** If it's both, the task wins; the line is optional.
7. **Notes taken inside a scheduled meeting** go in that meeting's object, not here. Everything from the corridor, a chat or an unplanned call → the daily note.

| Weak | Strong |
|---|---|
| `Talk about the freeze` | `Atlas: cutover rehearsal needs a 4h freeze window (DB migration)` |
| `Kafka thing` | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` |
| `Remember to check cache` | *(that's an action)* → Todoist: `Verify build cache hit rate recovered (CI revamp)` |
| `Ana said something important about the DB` | `Atlas: Ana flagged replication lag spikes at month-end (DB migration)` |

### Capture paths

The target is **under ten seconds from unlocking the phone to typing**. If a path misses that consistently, the path is wrong, not the method. Capacities is a cloud app with offline support, and its mobile app is described by its makers as a companion to the desktop app for "search and capture on the go" [19].

| Where | Path | Taps |
|---|---|---|
| **Android** (primary) | **Long-press the Calendar tab** in the app: it starts a quick note [19]. Tap the Calendar tab again while on the calendar to focus today's daily note editor | App → long-press → type |
| Android (widgets) | **Home-screen widgets** for Daily Note and Quick Capture — marked *Experimental* in the Mobile App 2.0 release notes [20]. That page does not say whether they are free | Widget → type |
| iPhone | The same experimental widgets, plus App Shortcuts for quick capture and search [20]; the share sheet for links | Widget → type |
| Desktop | Open the app → today's daily note is the first page; a keyboard shortcut for it is **not verified** here | 2 clicks |
| Offline | Capacities works offline on Basic as well as Pro; sync catches up later [21] | — |

Two community capture apps exist (Quick Note Pro for Android, Funnel for iPhone), but the docs label both **Pro** [22], so this edition does not use them.

The daily note template is one empty bullet, so there is a place to type the moment the note opens. Daily notes can load a template from the note's `⋯` menu [19].

> **[Assumptions to verify]**
> - Where the cursor lands after the long-press (end of the note, or a new block) is not documented in what I found. Try both the long-press and the widget and keep the one that needs no extra tap.
> - Whether the experimental widgets are available on Basic. If not, the long-press is the documented path.
> - Capacities is a cloud app. Whether your employer allows work notes in it is a question for your company, not for this guide.

### Where the "team" and "tags" went

A database row had a *Team* field. A line has none, and gets something better: an **`@` mention** of the Team object. When you write `Atlas:` at the start of a line and later turn the word into `@Atlas`, the line appears on the Atlas page as a **contextual backlink**: Capacities shows the block where the link was made, with its parent blocks [18]. Backlinks work on every plan [23].

The docs also describe *unlinked mentions* (title matches with no explicit link) [23]. I could not confirm which plan has them, so this edition does not rely on them: **triage means reading the day's lines and adding the `@` yourself** — which you are doing anyway to decide the fate.

Cross-team lines get `@Org-wide`, so that *every kept line has at least one mention* — and a line with no mention is, by definition, one you have not triaged yet.

### Views

Capacities has no filtered view of lines, and on Basic there are no saved queries, so the "views" you would have in a database become places:

| What you want | Where |
|---|---|
| Today's captures | Today's daily note |
| This week's captures, to triage | The **calendar**: the week strip, one daily note per day |
| Lines for one team or project | That object's page: **backlinks** with their context [18] |
| Ideas, decisions, risks | The **tag's page** (`idea`, `decision`, `risk`) lists every tagged block with its context [18][17] — only for lines you tagged at triage |
| Lines from five weeks ago, to review | The calendar: the daily notes of that week |
| Anything | Search |

There is **no Weekly page** in this edition: the agenda lives in the description of the recurring Todoist task (Part 10), and the calendar is the list of daily notes. That is one fewer thing to create every Friday.

> **[Assumptions to verify]**
> - That a block tag's page lists the tagged *blocks* (release notes say contextual backlinks cover "the individual blocks where the link or tag has been made" [18]); and how you apply a tag to a block (typically `#`).
> - That backlinks on a Team object show lines from daily notes with their context in the way the release notes describe.

### Friday triage: five outcomes

Open the week's daily notes and give each line exactly one fate. About five minutes, inside the weekly review (Part 10).

| Outcome | When | What you do |
|---|---|---|
| **Act** | It was hiding an action | If it takes under two minutes, just do it now — the two-minute rule belongs to the clarify step, not to capture [24]. Otherwise create the Todoist task, and delete the line unless it also holds lasting information |
| **Keep** | Information worth finding later | Turn the team or project word into an `@` mention (or add `@Org-wide`); add a tag if it is an idea, decision or risk. The line stays where it is, and now also shows on that object. It gets one more look in the old-lines review (below) |
| **File** | It clearly belongs inside a page | Cut the line and paste it under a dated heading in that object: the Team, the Project (Context or Decisions), the Person's log, a Meeting |
| **Graduate** | It belongs to something structured or needs a paragraph | Select the block and use the **bulk action to turn it into an object** of the right type [1], then fill the few properties |
| **Toss** | You know you'll never look at it again | Delete the line |

```mermaid
flowchart TD
    N["📝 A line in this week's daily notes"] --> Q{"What is it?"}
    Q -->|"Hides an action"| A["Act: Todoist task, then delete the line"]
    Q -->|"Worth finding later"| K["Keep: add the @mention (and a tag)"]
    Q -->|"Belongs inside a page"| F["File: move it into that object"]
    Q -->|"Needs its own object"| G["Graduate: turn the block into an object"]
    Q -->|"Never needed again"| T["Toss: delete"]
```

A note on cadence. Ahrens's slip-box method asks for a pass over fleeting notes within a day or two, because a pile of unprocessed fleeting notes is just clutter [25]. This system uses a weekly pass instead, because most work notes are *reference* — a fact, a date, a decision — not raw ideas that need developing. If you regularly end the week with more than about 30 unprocessed lines, triage twice a week.

### Old lines: file it or leave it

Friday triage decides what a *new* line is. A kept line that is never looked at again is how an inbox turns into a graveyard, so once, about five weeks after it was written, every line gets one more look: open that week's daily notes from the calendar.

| Fate | When | What you do |
|---|---|---|
| **File** | The information is lasting and belongs somewhere | Move the line into the page it belongs to: the **Team**, the **Project** (Context or Decisions), the **Person's** log, a **Meeting**, a **Resources** page, or a record (a service's *Known limitations*, a Decision, a Risk) |
| **Leave** | Still useful, nowhere better to go yet | Do nothing. It stays in its daily note, mentioned on its team or project |

Notes:

- **There is no Archive fate for lines.** A line in an old daily note is already out of every view: it appears nowhere unless you search or open an object that mentions it. Leaving it costs nothing. Delete only what is pure noise.
- **File, don't re-type.** The line is usually one sentence; paste it under a dated heading on the target page.
- **Time:** about three minutes for the 35–70 lines of one week (at 5–10 lines a day).

### Finding things later

| You want | Do |
|---|---|
| Anything about a topic | Capacities search for the project, the system or a name; or open the Project object and read its backlinks |
| What's new for a team | Open the Team object: its two-way linked properties and backlinks show everything attached (Part 7) |
| All lines of one kind | The tag's page (`decision`, `risk`, `idea`) — or, once it exists, the dedicated object type (Part 9) |

Capacities' search is described in its release notes (which I read earlier in this work and did not re-check) as instant and offline, with *exact match* by quotes. Whether a partial word (`migr`) finds `migration` is **not verified**; write lines with whole words.

Why not file carefully at capture? In a field study of 345 email users and 85,000 re-finding actions, people who invested in folder structures were no more successful at finding things than people who searched [3]; end to end the gap was small, and the filing itself costs extra time [7]. Email isn't notes, so treat it as supporting evidence, not proof; the practical rule that follows is the one other practitioners reach: organize what search cannot find [5][8].

### How big can it get?

At 5–10 lines a day over roughly 230 working days, that is **1,150–2,300 lines a year**, in about 230 daily notes. Capacities lists unlimited objects and blocks on the free plan [21]. One review site claims a 1,000-object cap on the free plan, which contradicts the vendor-linked pages I read; I treat it as wrong, but check the pricing page before you rely on it.

### What does not go in the daily note

| Not a line | Goes to |
|---|---|
| An action | Todoist |
| Anything said inside a scheduled meeting | That meeting's object (Part 8) |
| Performance feedback, wins or concerns about a person | That person's object log — and check your company's rules about where such information may be stored |
| Credentials or secrets | A password manager |
| Real data that has its own source of truth — metrics, tickets, incidents | The tool that owns it; Capacities keeps a link and a one-line reading |

---

## Part 4 — PARA in Capacities: organizing by actionability, not topic

### Origin, and how it relates to GTD

PARA comes from Tiago Forte's *Building a Second Brain*, where it is the "Organize" step of a larger loop called **CODE** — Capture, Organize, Distill, Express [6][26]. That parallels GTD's own Capture step neatly: GTD governs the flow of *actions* (handled by Todoist, Part 1); PARA governs the structure of *knowledge* (handled by Capacities, this part and onward). The two frameworks aren't competing — they cover different halves of the same problem. Notes (Part 3) is where Capture happens for knowledge; the databases are where it lives once it has earned a home.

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

### Why PARA fits Capacities specifically

Capacities' own PARA page says a project object replaces a project folder, and you link whatever is useful to it [1]. There are no folders to speak of: you have **object types**, **tags** and **links**. This guide takes the same approach, in one sentence: **the type is the folder.** A Project is an object of type Project; an Area is a Team or a topic page; Resources are Pages with a tag; Archive is a status or a tag, not a place.

Tags in Capacities span *all* types and can sit on objects or blocks, so they are the right tool for a theme (`reliability`, `vendor`); the type is the right tool for a structure [17].

### Closing things out: when "Archive" means a status, not a move

Forte's original model treats Archive as a place you move things to. For anything that has a Status property, Capacities does better: **let the status do the archiving, and hide the finished ones instead of moving the object.**

- A project has `Status: Done`. On the dashboard you filter `Done` out for the day-to-day list; filtering and sorting a type's dashboard works on every plan [2].
- A service moves to `Deprecated`, a decision to `Superseded`, a risk to `Closed` — and they drop out of the list you look at without leaving the space.
- For Pages that have no status of their own (a stale Resources page), give them the tag `archive`.

Ideas have no object type: an idea is a line starting with `Idea:` (optionally tagged), reviewed quarterly. When it is acted on, it graduates into a Project object, and the line is deleted.

---

## Part 5 — Object type or page? A decision framework

### The four questions

Every time something new needs a home in Capacities, the same four questions decide the format:

| Question | Signal for a Page | Signal for an Object type |
|---|---|---|
| How many items, in total? | Few and stable (up to ~8–10) | Many, or growing over time |
| Do they all share the same "shape" (the same fields)? | No — each one is its own world | Yes — the same properties across all of them |
| Do you need to compare, filter, or sort several at once? | No | Yes |
| Is it a structure that repeats often? | Not repetitive | Yes, and duplicating it by hand is annoying |

Rule of thumb: two or more answers on the same side decide it. On a tie, default to what you already have today — turning a page into a typed object later is cheap.

Two corollaries:

- **Two object types with the same shape are one object type.** That is why *Someday / Ideas* was folded into Notes: both had a title, tags and a created time.
- **If the real data lives in another tool, it isn't an object type here.** Capacities holds the definition and the link (Part 9).


> **Property types in Capacities, and what that means for design.** Capacities properties include *text, date, labels (a dropdown), object select (one or several objects of a type) and tags* [27]. **Labels give you a real Select**: a status is a dropdown with a fixed list. Use it for Status, Priority, Meeting kind, Criticality.
>
> **When to use an object-select property:** whenever the value is itself a thing with a page of its own — a Team, a Project, a Person. It supports single or multiple selection and **two-way linked properties** [27]: you switch it on in the property's settings, and the linked property on the other type stays in sync automatically [28]. That is how a Team page lists its projects without any query (Part 7).
>
> **Labels vs tags:** labels are per property and fixed; tags are free, cross-type and good for themes. A status is a label; a theme is a tag.

### From note to object type: the graduation ladder

New kinds of information show up all the time: decisions, risks, technical debt, vendor facts. Creating an object type for each one *before* it recurs is the premature structure the golden rule warns against — and, worse, it brings back the capture-time question "where does this go?". So every new kind starts at the bottom of a ladder and climbs only when it has earned it.

```mermaid
flowchart LR
    R0["Rung 0<br/>A note whose title says what it is"] -->|"third one written"| R1["Rung 1<br/>A tag and a filtered view of Notes"] -->|"need a field only this kind has"| R2["Rung 2<br/>A dedicated object type"]
```

| Rung | What it is | Cost | Climb when |
|---|---|---|---|
| **0** | A note whose title carries the kind: `Decision: all new services publish to the Event Bus` | Zero | You write the **third** one of that kind |
| **1** | The tag `decision` plus a filtered view of Notes | One tag, one view | You want to **sort or filter by a field only this kind has** — Status, Impact, Ring |
| **2** | A dedicated object type with that kind's few fields (Part 9) | One object type, a handful of properties | — |

The **rule of three** is the trigger for the first climb: the first note of a kind is just a note, the second is a coincidence, the third is a pattern. The second trigger — needing to sort by a field that only that kind has — is what justifies an object type. Until then a filtered view of Notes does the job and costs nothing.

To climb to rung 2: create the object type from the ready-made schema in Part 9, then move the existing rows over. An object type row can usually be moved into another object type with matching property names carrying over, but test that with one row first.

---

## Part 6 — The Capacities structure

### Setting it up

| Step | What | Notes |
|---|---|---|
| 1 | **Create one space** and sign in on the phone and desktop | The free Basic plan covers objects, daily notes, custom object types, sync and offline [21][29]. Capacities is a cloud app |
| 2 | **Stay on Basic** | Pro costs US$9.99/month billed yearly, US$11.99 monthly (listed in US dollars) [30]. This edition needs **nothing from Pro**; see the box below for what you give up |
| 3 | **Create the object types** | Project, Team, Person, Meeting (Part 8). Types and properties are set up in the type's settings |
| 4 | **Switch on two-way links** | On Project, Person and Meeting, make the Team property two-way linked with a property on Team (Part 7) |
| 5 | **Create the Org-wide Team object** and one Team object per team | |
| 6 | **Daily note template** | One empty bullet, loaded from the daily note's `⋯` menu |
| 7 | **Templates for each type** | Project skeleton, Person log, Meeting (whether templates are free is on the checklist) |
| 8 | **Pin** up to six objects | Home and the teams you open weekly |

**What to leave off.** Capacities has Tasks, calendar integration, AI and saved queries, all Pro. This system uses none of them: tasks live in Todoist (one home per thing), the notebook plans the day, and the weekly review is the only ritual.

**What you give up on Basic, honestly.**

| Pro would give | What this edition does instead | What it costs you |
|---|---|---|
| A saved *Needs a look* query that is empty when all is fine | Open the Project dashboard, hide `Done`, **sort by Next check**, read the top rows | About 30 seconds a week, and no "empty list = nothing to do" signal |
| Queries embedded in `Home` and a Weekly page | No Weekly page; the agenda is in the Todoist task; `Home` holds plain links | Nothing you will miss |
| Team page lists from variable queries | **Two-way linked properties** on the Team object | Done projects stay in the list |
| A list of daily notes per week | The calendar's week strip | Seven clicks instead of one embed |
| Quick Note Pro, Funnel | The app's own long-press and widgets | Maybe a tap more |

If you ever upgrade, the saved query is one rule: *Project · Next check is on or before Yesterday · Status is not Done*, embedded in `Home` [2]. Nothing else in this edition would change.

### The space and the front door

Capacities has no folder tree. You navigate with the **sidebar** (object types), **pinned** objects, the **calendar** and **search**.

```
📌 Pinned (4–6)
   Home
   Atlas
   Cobalt
   Beacon

🗂️ Types in the sidebar
   Daily notes · Project · Team · Person · Meeting · Page (Resources)
   (the Project type's "All" is the project dashboard)
```

`Home` is a Page with plain links: `@Atlas` `@Beacon` `@Cobalt` `@Org-wide` and a line reminding you where the project dashboard is. It is the only page opened every day.

Rules:

- **At most six pinned objects.** A page earns a pin if it is opened at least weekly.
- **Today is not pinned**: it is the calendar's first screen.
- **The Team objects are the second front door.** Each shows everything attached to its team (Part 7).

### Projects

A Project is an **object of type Project**. A note is a project when it has an end, spans several work sessions and deserves a status. The rest:

| It is... | It goes in |
|---|---|
| Has an end, spans several work sessions, worth a Status | A Project object |
| Short-lived and one-off, nothing to track | A line in the daily note (with an object of its own if it needs a body) |
| An action | Todoist |
| A scheduled meeting | A Meeting object |

### Roadmaps: continuous, not a Project

*Only relevant if you create the optional Roadmap object type (Part 9).* A roadmap is an ongoing responsibility that keeps producing new instances (2027, 2028…). The fix is the one used for meetings: **no "Roadmap 2027" and "Roadmap 2028" as separate pages** — one object type accumulating items across every year, with a `Year` property, and a `Horizon` label (`This year` / `Next year` / `Someday`) as the honest low-confidence default. An item crosses into Projects when its status becomes `In Progress` and a project is linked; the roadmap item stays as the record of when the idea became real work. Both arrows into Projects are manual.

```mermaid
flowchart LR
    Idea["💡 Lines starting with Idea:"] -->|you decide to act| Proj[("🗂️ Project objects<br/>Status: Later / Next / Now")]
    Road["🗓️ Roadmap items<br/>Horizon: Someday / Next year / This year"] -->|"status → In Progress<br/>project linked"| Proj
    Proj -->|Status → Done| Fin["Stays in the space<br/>Status = Done"]
```

### Resources and Archive

- **Resources** — commands, guides, house rules, process notes, runbooks, and single reference pages such as *Metrics I watch* (Part 9). Pages tagged `resource`. Reference material that doesn't expire and has no single owner.
- **Archive** — whatever is no longer needed; a tag or a status (per Part 4), never a move.

---

## Part 7 — The Team object: a relational hub

People, Meetings, Projects and the inbox lines each need some notion of "which team" — and so do the optional object types. Without a dedicated object per team, the same list of names would be typed as text in many places and would drift the first time a team is renamed. A **Team object** is the single place where the team exists; other objects point to it with an object-select property.

```mermaid
graph LR
    Teams[("⭐ Team objects")]
    Lines["Daily-note lines"] -->|"@mention, added at triage"| Teams
    People["People"] -->|Team| Teams
    Meetings["Meetings"] -->|"Team (Org-wide if for all)"| Teams
    Projects["Projects"] -->|"Team (several allowed)"| Teams
    SC["Service Catalog"] -.->|"Team (optional)"| Teams
    Roadmap["Roadmap"] -.->|"Team (optional)"| Teams
    Dec["Decisions"] -.->|"Team (optional)"| Teams
    RD["Risks and Debt"] -.->|"Team (optional)"| Teams
    Radar["Technology Radar"] -.->|"Team (optional)"| Teams
    Meetings -.->|"Project (optional)"| Projects
    RD -.->|System| SC
```

Each Team object is a full page: free text about the team (how it works, its priorities) and, below it, the lists of everything attached to it.

### A Team page that fills itself: two-way linked properties

Without queries, the Team page gets its lists from **two-way linked properties**. On the *Project* type, the `Team` property is an object select; in its settings you turn on two-way linking and choose (or create) a matching property on the *Team* type, `Projects`. From then on, the connection is handled automatically [28]: set a project's Team, and the project appears in the Team's `Projects` property; add a project to the Team page and the project's Team is set. Two-way linking works between custom object types, not for Pages or tags [28].

| On the Team type | Mirrors | Property on the other type |
|---|---|---|
| `Projects` | Project → Team | `Team` (several allowed) |
| `People` | Person → Team | `Team` |
| `Meetings` | Meeting → Team | `Team` (several allowed) |

The docs add that a two-way link moves the connection *out of* the backlinks and *into* the property [28], which keeps the Team page's backlinks for what they are best at: the **lines** that mention the team.

> **[Assumptions to verify]**
> - That two-way linking is available on Basic. The docs I read do not label it Pro [27], but they do not state a plan either.
> - That it works with a **multi** object select on both sides (a project of two teams should appear on both Team pages).
> - A limit: the `Projects` list on a Team object shows every linked project, including `Done`. You cannot filter it. If that is noisy, open the Project dashboard, filter by team, and hide `Done`.

**Every object has a team.** A project or meeting that belongs to no single team gets `Org-wide`, and one that spans several gets all of them. That gives one rule everywhere: *Team is empty* always means someone forgot, never *it's for everyone*.

| If you want… | Do |
|---|---|
| Just to see what is attached | Open the Team object: the three properties, plus backlinks for lines |
| Filters and sorting on one team's data | The type's dashboard: filter by Team (the filter is not saved on Basic) |
| All Projects, sorted | The Project type dashboard: sort by Next check |
| One selector that filters every list at once | No such thing; open a Team object instead |

---

## Part 8 — The core objects

Four object types and the inbox lines — the Capacities version of the core. **Person** objects also hold the 1:1 log, so there is no separate 1:1 type: an object is a full page, and a person has one page. Each type is defined once, with a template.

### Project

*Type `Project`. One object per project.*

| Property | Type | Notes |
|---|---|---|
| Title | Name | The initiative's name, in the words you use for it: `DB migration` |
| Status | Label | `Now` · `Next` · `Later` · `On Hold` · `Done` — see below |
| Priority | Label | Optional — `P1` · `P2` · `P3`, blank by default. Mirrors Todoist's own priority: only set when one `Now` project is genuinely more urgent than the rest, not as a habit |
| Next check | Date | Optional — the next date you want to *look* at this project again. Different from *Target*: when it should finish |
| Target | Text | Optional — a meaningful target or timeframe (`2027`, `Q2 2027`, `Dec 2026`). Text, not a date, because "Q2 2027" is not a day |
| Team | Object select (several), two-way linked to `Team.Projects` | `Org-wide` for team-agnostic ones |

Created and last-edited dates are free. Ticket links and the like are **not** a property. If a project has one, put it in the page body, under *Links*.

**Default template — the project page skeleton:**

```
Objective      One or two sentences. What is true when this is done?
Context        Why now, who is involved, what it depends on
Assumptions    What we're taking on faith, and how to check it
Plan           Phases as plain text — no checkboxes. The next step goes to
               Todoist only when it is actually next.
Decisions      Dated lines — 24 Oct: chose X over Y because Z
Links          Ticket (e.g. PLAT-120), documents, dashboards
Document       A sub-page for the document being prepared, if there is one
```

**Status values.** `Now` = being worked on this period, `Next` = decided, not started, `Later` = idea with weight, `On Hold` = blocked or waiting (only `Chase` tasks in Todoist), `Done` = finished. Closing a project means changing Status; the object stays (Part 4).

**The project dashboard** — the Project type's *All* page, where you can filter, sort and group on every plan [31]. Column order, if your table lets you arrange it: Title → Status → Priority → Next check → Target → Team. The three looks you use:

| Look | How | Use |
|---|---|---|
| **Review** | Sort by *Next check*, earliest first; hide `Done` | The weekly review, item 3 |
| **Done** | Filter Status = Done | A running record, rarely |
| **By team** | Filter or group by Team | One team's projects |

The docs say filtering and sorting work on every plan and that **saving** them as a query is Pro [31][2]. They do not say whether an unsaved filter is still there next time you open the dashboard. Expect to redo it in the review (two taps).

### Keeping projects visible without tasks in Todoist

Todoist holds only actions and reminders (Part 1), so a project can have no task at all and still be alive. The risk is that it quietly rots. Capacities covers that with **one date and one sorted list**:

| Piece | What it does |
|---|---|
| **Next check** | You set it when you move a project to `Now` or `Next`, or whenever you look at it: "I want to see this again on…" |
| **The sorted dashboard** | Sorted by Next check, the projects whose date has passed are at the top. Nothing notifies you; the weekly review opens it, so you see them there |

**Why not a ⚠️ column.** Capacities Pro has *formulas for tables*, but I did not find the syntax documented, and it is Pro anyway. On Basic there is nothing computed, so the signal is **the order**: with a handful of active projects (typically five to fifteen) the whole list fits on one screen. Read down until the dates are in the future. A hole in this design, which you should know about: an **empty** Next check sorts somewhere you may not look (usually the bottom), so a `Now` project with no date and no Todoist task can hide there. The rule below closes it.

Every project whose date has passed ends in one of three ways: **set a new date**, **clear the date** (nothing to watch), or **change the status** (`On Hold` or `Done`).

**The rule that closes the gap:** every `Now` project has either an open task in Todoist or a future *Next check*. A `Now` project with neither is the one that nobody will notice. In the weekly review, glance at the `Now` projects with an empty date and check each has a task.

| Need | Where |
|---|---|
| To be nudged at a specific time | A Todoist task with a date and time |
| To look at a project during the weekly review | *Next check* on the Project object |

> **[Assumptions to verify]**
> - That the dashboard's sort by a Date property puts empty dates at one end and keeps the sort choice next time.
> - That you can hide a Label value such as `Done` with a dashboard filter on Basic [2].

### Team

*Type `Team`. Pinned as needed — the relational hub from Part 7.*

| Property | Type | Notes |
|---|---|---|
| Title | Name | Short form — this is what shows up everywhere the team is mentioned, so it stays compact (`Atlas`) |
| Full name | Text | The spelled-out version (`Platform Infrastructure`) |
| Also known as | Text | One line — an alias, a former name (`Old SRE team`) |
| Projects · People · Meetings | Object select, two-way linked | The mirror properties from Part 7; you never fill them by hand |

Keep one extra Team object, **Org-wide** (full name: *Cross-team*), for anything that belongs to no single team. It is used in **every** type.

### Person

*Type `Person`. Reached from the Team object. One page per person, **also their 1:1 log**.*

| Property | Type | Notes |
|---|---|---|
| Title | Name | The person's name |
| Team | Object select, two-way linked to `Team.People` | |
| Role | Text | Job title or function |

Body: a **Next** block at the top, followed by dated sections — one per 1:1. The page is never recreated, it only grows. "Date of the last 1:1" is not a property: read the last dated section. This is also the right home for performance feedback, wins and concerns about a person — not the inbox (Part 3).

### Meeting

*Type `Meeting`. Recurring and one-off meetings live together, distinguished by `Kind`.*

| Property | Type | Notes |
|---|---|---|
| Title | Name | The series name (recurring) or the meeting's name (one-off) |
| Kind | Label | `Recurring` · `On Demand` |
| Project | Object select | Optional — links a one-off meeting to a project |
| Team | Object select (several), two-way linked to `Team.Meetings` | `Org-wide` = cross-team; add a project as well when the meeting is about one (the two links are independent) |

Usage rule: one object per recurring **series** (never per occurrence) — the body grows with one dated section per session. Notes taken *during* a scheduled meeting live here; notes from anywhere else go to the daily note.

---

## Part 9 — Optional object types: which ones earn a place

An engineering lead can be tempted to build an object type for every artefact the literature mentions: a technology radar, a technical-debt register, a risk log, SLOs, KPIs, an initiatives tracker. Most of them *don't* deserve one. This part runs every candidate through the same test and gives the honest verdict — including the several that stay as a section or a page.

### The test

Apply in this order. A candidate needs to pass all four to become an object type.

| # | Test | Fails when... |
|---|---|---|
| 1 | **Same few fields?** Do all the items share a shape (Part 5)? | Each item is its own world |
| 2 | **Has it recurred?** Have you written at least three notes of this kind (the rule of three, Part 5)? | You're building it "for later" |
| 3 | **A field only this kind has?** Is there something you'd sort or filter by that Notes can't express (Impact, Ring, Status)? | A tag and a filtered view would do |
| 4 | **Is the real data elsewhere?** If the numbers or the records live in another tool, Capacities keeps the definition and a link, not a copy (Part 11, principle 9) | A dashboard, ticket system or wiki is the source of truth |

On top of the test, the usual question from Part 11, principle 7: name the concrete question the object type answers *today*.

### Verdicts at a glance

| Candidate | Verdict | Home | Why |
|---|---|---|---|
| Inbox lines · Projects · Teams · People (with their 1:1 log) · Meetings | **Core object types** | Part 8 | Every workspace of this kind needs them |
| **Service Catalog** | ✅ **Optional object type** — if you own systems | Technology | Structure below; SLO is a property and a section here |
| **Roadmap** | ✅ **Optional object type** — if you set direction across teams | Technology | Structure below; one object type for every year |
| **Decisions** | ✅ **Optional object type** — create at the third `Decision:` note | Technology | Append-only records with status and supersession; same shape every time [32][33] |
| **Risks and Debt** | ✅ **Optional object type** — *one* object type, with a `Type` | Technology | Risks, issues and technical debt share most fields; the type-specific ones are optional [34][35][36] |
| **Technology Radar** | 🟡 **Conditional object type** — only if you set or advise technology direction across teams | Technology | A stance (Adopt/Trial/Assess/Hold) with 30–80 items, not an inventory [37][38] |
| **SLOs and reliability** | ❌ **No object type** — a section and one property on Service Catalog | Service Catalog | One SLO per service, a small count by design, with live numbers in monitoring [39][40] |
| **KPIs and metrics** | ❌ **No object type** — one page | Resources | A handful of metrics; the numbers live in dashboards [41] |
| **Technical initiatives** | ❌ **No object type** | Roadmap → Projects | Already two object types' job; a third would duplicate them [42] |
| **Incidents and postmortems** | ❌ **No object type** — link to the official postmortem | Notes + the company's tool | The source of truth is elsewhere [43] |
| **Runbooks, how-tos** | ❌ **Pages** | Resources | Each has its own shape; a handful of pages |
| **Hiring pipeline, OKRs** | ❌ **Out of scope** | The company's tools | Others own the data |
| RAID's *Assumptions* and *Dependencies* | ❌ **No separate object type** | Project page · Todoist `Chase` | An assumption belongs to a project; a dependency is a follow-up |

These verdicts assume a personal workspace for someone leading several teams. If your role changes — you start owning an incident process, or a hiring pipeline with nowhere else to live — re-run the test; a "no" can become a "yes".

### How to create one in Capacities

A new kind of thing becomes an object type in four steps: **(1)** create the type, with only the few properties it needs; **(2)** a template with the page skeleton; **(3)** use its dashboard: filter and sort when you review it (saving the filter as a query is Pro); **(4)** turn the existing lines into objects with the bulk action (Part 3). Pin it only if you open it weekly.

On Basic, every "view" named in the schemas below (for example *Open · High impact*) is a **filter and sort you apply on the type's dashboard** each time, not a saved list.

### Field types used in the schemas below

The schemas that follow are written once, for any tool. In Capacities:

| Schema says | In Capacities |
|---|---|
| Title | The object's title |
| Select | A **Label** property (a real dropdown) |
| Multi-select / Tags | A multi-**Label**, or **tags** (which span types, objects and blocks) |
| Relation → X | An **Object select** property pointing to type X, with two-way linking switched on |
| Date | A **Date** property |
| Rollup | A two-way linked property on the other type (a list, not a calculation) |
| Text · URL | A **Text** property |

### Two structures that used to be core

**Service Catalog** and **Roadmap** are no longer core. They are worth creating only if you own systems or set direction across teams — which is the same test as every other object type in this part. Their structures are kept here so that you can create them in minutes when the time comes.

### Service Catalog (optional)
*In Areas (or in Technology, once it exists). Not pinned — reached from the Team object. Living memory for the systems and assets you own.*

| Field | Type | Notes |
|---|---|---|
| Name | Title | The system or asset's name |
| Team | Relation → Teams | |
| Category | Select | `Database` · `Messaging` · `CI/CD` · `Cloud` · `Infra/Platform` · `Provider` — see below |
| Criticality | Select | 🔴 Critical · 🟠 Important · 🟢 Low |
| Status | Select | `Active` · `Legacy` · `Deprecated` — see below |
| SLO | Select | `Defined` · `Missing` · `n/a` — answers one question: *which critical systems still have no SLO?* (Part 9) |
| Last edited | Built-in | Free staleness signal — if it's old, the entry probably needs a look |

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
*Optional. In Areas (or in Technology, once it exists). Not pinned. One object type spanning every year — see Part 6 for why this is never recreated per year.*

| Field | Type | Notes |
|---|---|---|
| Name | Title | The initiative or theme |
| Horizon | Select | `This year` · `Next year` · `Someday` — the honest default; use until a specific year is a real decision |
| Year | Select | `2026` · `2027` · `2028` … — optional, filled in only once genuinely committed |
| Status | Select | `Planned` · `In Progress` · `Done` · `Cut` |
| Theme | Select | Optional grouping, e.g. `Reliability`, `Developer Experience`, `Cost` |
| Team | Relation → Teams | `Org-wide` for cross-team initiatives |
| Related Project | Relation → Projects | Filled in once the item is committed and work begins |
| Created | Built-in | How long an initiative has been on the radar before being planned |


### Decisions

**Question it answers:** *What did we decide about X, why, and is it still valid?*

**Create it when** you write the third `Decision:` note (Part 5). Until then, `Decision:` notes with the tag `decision` and a filtered view do the job.

The format comes from Architecture Decision Records: one record per significant decision, with a title, a status, the context, the decision and its consequences [32][33]. Records are never edited once accepted — a decision that no longer holds is *superseded* by a new one, so the reasoning behind past choices stays readable [32]. Recording the confidence level, and what change in context would reopen the decision, is a small habit that makes the log far more useful later [32]. Routine implementation choices don't need an entry.

| Field | Type | Notes |
|---|---|---|
| Name | Title | The decision as a short statement: `All new services publish to the Event Bus` |
| Status | Select | `Proposed` · `Accepted` · `Superseded` · `Rejected` |
| Team | Relation → Teams | Multiple allowed; `Org-wide` = cross-team |
| Confidence | Select | `High` · `Medium` · `Low` — low-confidence decisions get revisited first |
| Superseded by | Relation → Decisions | Optional — filled in when a later decision replaces this one |
| Created | Built-in | The date of the decision |

Default template for the page body:

```
Context        What forces this decision now?
Decision       What are we doing? One paragraph.
Consequences   What gets easier? What gets harder?
Revisit when   What change in context would reopen this?
```

Views: **Active** (Status not `Superseded` or `Rejected`) · **By team** · **Low confidence** · **All**. Review quarterly: `Proposed` and low-confidence items only.

A technology moving between rings of the radar *is* a decision: link the two [38].

### Risks and Debt

**Question it answers:** *What could hurt us, what already hurts us, and what are we carrying?*

**Create it when** the third `risk` or `debt` note appears. It is **one** object type with a `Type`, not three, because the types share almost everything — a team, a system, an impact, a status — and RAID practice itself keeps risks and issues distinct but tracks them in one log with a category column [35]. The fields that differ by type are simply optional. RAID guidance does warn that each type needs slightly different fields to be useful [34]; the two that matter here are likelihood (for risks) and effort (for debt).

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
| Likelihood | Select | `High` · `Medium` · `Low` — **risks only**; a risk with no likelihood is just a list of worries [34] |
| Effort | Select | `S` · `M` · `L` — **debt only**; lets you sort "high impact, low effort" first [36] |
| Status | Select | `Open` · `Mitigating` · `Accepted` · `Closed` — `Accepted` means you knowingly live with it |
| Team | Relation → Teams | |
| System | Relation → Service Catalog | Two-way: a system's page shows every risk and debt item against it |
| Created | Built-in | How long it has been carried |

Add **later**, when you first need the question: `Owner` (Relation → People — "what does Ana own?", useful in a 1:1) and `Project` (Relation → Projects — "which project pays this debt down?"). Not before.

Rules that keep it honest:

- **Track only what you will act on.** Begin with the essential fields and expand based on real outcomes [36].
- **Every open, high-impact item has a next action — and the action lives in Todoist**, as a task with the project name. Capacities holds the item; Todoist holds the verb.
- **Debt is paid through Projects.** Technical debt at scale is rarely repaid by ad-hoc fixes; it is repaid by deliberate migrations [42]. When you decide to pay an item, it becomes (or joins) a Project, and you add the `Project` relation then.
- A risk that happens changes `Type` to `Issue`; it doesn't become a new row.

Views: **Open · High impact** · **By system** · **Debt: impact × effort** (grouped by Impact) · **Closed**. Review monthly: every open high-impact item either has a next action, is `Accepted`, or is `Closed`.

### Technology Radar

**Question it answers:** *What is our stance on technology X — should a team start using it?*

**Condition:** you set or advise technology direction across more than one team. If you don't, skip it.

The model is the Thoughtworks Technology Radar: four quadrants — Techniques, Tools, Platforms, Languages and Frameworks — and four rings — Adopt, Trial, Assess, Hold [37]. Their litmus test for moving something from Assess to Trial is serious use on real project work [37].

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
| Last edited | Built-in | Free staleness signal |

Page body: one line on why it sits in that ring, and a link to the decision that put it there [38]. Views: **By ring** (board) · **By quadrant**. Review quarterly: what moved, what's stale. Radar items usually number 30–80, share the same fields and are filtered by ring — which is why this one *is* an object type, unlike the next three.

### SLOs and reliability: a section, not an object type

**Question:** *Do my critical systems have objectives, and are we meeting them?*

It fails tests 3 and 4. There is one SLO per service, and the number of objectives is kept small on purpose — every SLO is a promise someone has to watch and defend, and one you can never use to win a conversation about priorities probably isn't worth having [40]. The live numbers come from observability data, not from Capacities [39].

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

The error budget is simply 100% minus the SLO [39]; 0.05% of a 28-day window (40,320 minutes) is about 20 minutes.

- A **recurring row in Meetings** — *Monthly reliability review* — whose page grows one dated entry per month: what the dashboard said, what was decided.

### KPIs and metrics: a page, not an object type

**Question:** *What do I watch, where, and what was the last reading?*

It fails tests 1, 3 and 4: a handful of metrics (a page, by Part 5's count), each living in its own dashboard. An object type would invite copying numbers into Capacities, which are stale the next day.

The answer is **one page in Resources, *Metrics I watch***, with a table of at most eight rows and one manually updated column:

| Metric | Why | Source | Owner | Cadence | Last reading |
|---|---|---|---|---|---|
| Deployment frequency | Delivery speed | CI dashboard | Elena | Weekly | 14/day (Oct 23) |
| Lead time for changes | Delivery speed | CI dashboard | Elena | Weekly | 2.1 days (Oct 23) |
| Change failure rate | Stability | Incident tool | Ana | Monthly | 12% (Sep) |
| Time to restore service | Stability | Incident tool | Ana | Monthly | 38 min (Sep) |

Those first four are the DORA metrics: deployment frequency and lead time for changes measure velocity; change failure rate and time to restore service measure stability [41]. They don't compare well *between* teams — a team deploying twice a day and one deploying once a month aren't playing the same game [41] — so use them to watch a team against its own history.

Between monthly readings, oddities go to Notes with the tag `metric`. If the page ever passes ~10 rows or needs per-team filtering, it is time to climb the ladder (Part 5).

### Technical initiatives: already covered

**Question:** *What are the big technical efforts, and where do they stand?*

Two object types already answer it: **Roadmap** (intent, horizon, theme) and **Projects** (execution, Status). A third would hold the same rows twice. A large migration is a Project with several teams in its Team relation and the plan in its body — and migrations are, after all, the mechanism by which technical debt actually gets paid at scale [42]. To tell strategic work from routine, use the Roadmap's `Theme` (`Reliability`, `Cost`, `Developer Experience`).

### Incidents and postmortems: link, don't copy

A proper blameless postmortem has an owner, reviewers, an impact statement, a timeline, contributing factors and action items with owners and dates — and a repository where it is kept [43]. Your company already has that home. A copy in Capacities would just be a second, staler version.

What Capacities *does* hold:

| What | Where |
|---|---|
| A pointer | A note: `Atlas: core DB failover incident Oct 14, postmortem in the wiki (core-db)` |
| A lesson that changes how you work | A Risks and Debt row, or a Decision |
| A postmortem action you own | A Todoist task with the project name |

If you personally run the postmortem process and no other home exists, that's the moment the test is re-run.

### Runbooks, hiring, OKRs

- **Runbooks and how-tos** are pages in Resources: each has its own shape, and they number in the handful. When they pass ~10 and share a template, they become an object type (Part 5).
- **Hiring pipeline and OKRs** belong to the company's tools. Capacities keeps at most a link and, in a meeting page, the decision of the week.
- **RAID's Assumptions** live in the *Assumptions* line of the project page (Part 8); **Dependencies** are `Chase` tasks in Todoist (Part 1).

---

## Part 10 — Daily and weekly rituals

There is **one** review: the weekly review. Everything slower (monthly and quarterly checks of the optional object types) is an add-on you attach to it later, not a separate habit. Splitting the rhythms into many reviews is what makes people drop all of them.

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
| 3 | **Projects** | Open the Project dashboard (*All*), hide `Done`, sort by *Next check*. Resolve every project whose date has passed: new `Next check`, clear it, or set `On Hold` / `Done`. Each `Now` project must have an open task (search its name in the task list) or a future `Next check` | 3 |
| 4 | **New lines** | Open this week's daily notes from the calendar. One fate per line: Act / Keep / File / Graduate / Toss (Part 3) | 4 |
| 5 | **Old lines** | Open the daily notes of five weeks ago from the calendar. One fate per line: File / Leave (Part 3) | 3 |
| 6 | **Next week** | Look at the calendar and *Due in 7 days*. Choose the one thing for a **protected focus block of 30+ minutes** and book it | 3 |
| 7 | **Close** | Anything still loose, on paper or in your head → task list or Notes | 1 |
| | | **Total** | **19** |

**Copy-paste for the task description:**

```
Weekly review — 20 min, phone away
1. Tasks (3): filter "Due in 7 days". Overdue: do / reschedule / delete. More than ~15? Push the least important out first.
2. Follow-ups (2): filter "Follow-ups". Send due nudges, set next date, close what arrived.
3. Projects (3): the Project dashboard, hide Done, sorted by Next check. Resolve each project whose date has passed: new Next check date / clear it / set On Hold or Done. Each project in Now needs an open task (search its name in Todoist) or a future Next check.
4. New lines (4): this week's daily notes. Act (task) / Keep (@link) / File (move) / Graduate (own object) / Toss (delete).
5. Old lines (3): daily notes of five weeks ago. File into its page / Leave.
6. Next week (3): calendar + "Due in 7 days". Pick ONE thing for a 30+ min focus block and book it.
7. Close (1): anything loose (paper, head) goes to Todoist or Notes.
Bad week: do 1 and 2 only (5 min). Skipped a week: don't catch up.
```

**Rules that keep it alive**

| Situation | Do |
|---|---|
| Normal week | The seven items (about 20 minutes) |
| **Bad week** | Minimum review, 5 minutes: items 1 and 2 only. Everything else waits one week |
| **Skipped a week** | Don't catch up. Run the normal review next time; if the unlinked lines pass ~30, run item 4 twice that week |
| **Takes too long** | Cut, don't extend. The review is the part of GTD people most often drop, and it gets dropped when it grows [4][44] |
| **Trigger** | A recurring task, fixed time. Pair it with something you like (coffee) [44] |
| **Protected block** | At least 30 minutes, sized to the task and movable when the week changes. A light borrow from time blocking, not scheduling every hour [45] |

### Later: add-ons for slower things

Do **not** start with these. Once the weekly review is a habit and you have created the corresponding object type, attach the checks to specific weeks as extra lines of the same agenda. The task is the same, only the description grows.

| What | When | What happens |
|---|---|---|
| **Risks and Debt** *(optional object type)* | First review of the month | Open, high-impact items: each has a next action in the task list, or is `Accepted`, or `Closed` |
| **Metrics I watch** *(page)* | First review of the month | Update the *last reading* column |
| **Service Catalog** *(optional object type)* | First review of the month | Sort the type dashboard by last edited, oldest first; open a few entries. Check the view *Critical and SLO = Missing* |
| **Reliability review** *(Meetings row)* | First review of the month | Read the dashboards for systems with a `Defined` SLO; add one dated entry |
| **Decisions, Technology Radar** *(optional object types)* | First review of the quarter | `Proposed` and low-confidence decisions; what moved ring, what is stale |
| **Roadmap** *(optional object type)* | First review of the quarter | Recheck anything still on a rough `Horizon` |
| **Ideas** *(the `idea` tag's page)* | First review of the quarter | Skim, oldest first; drop what is not going anywhere. This keeps the list of ideas from becoming a graveyard |

---

## Part 11 — General principles for structuring any new object type

1. **Few properties** — only the ones that answer a real filtering or sorting question.
2. **The right type for each field** — a Label for a state with a fixed list; an Object select when the value is a thing with its own page; a date only for real dates; a tag for a theme that crosses types.
3. **The title identifies the object on its own** — without needing to open it.
4. **Rich content lives in the page body**, never in a property — properties are for filtering, not for narrating.
5. **Two or three looks cover almost everything** — one sorted or filtered for daily use, one that shows only what needs attention, one for the rare full audit.
6. **Let the built-in dates do free work.** Created and last-edited exist for every object at no cost. Prefer them over a manual "last updated" property whenever editing the object *is* the update. Reserve a manual date for a signal Capacities can't infer: *Next check* is a person deliberately saying "look at this again", which is a different fact from "something changed".
7. **Before adding anything — an object type, a link, even a single property — name the concrete question it answers today.** Not one you might have someday; one you actually have right now. If you can't name it, it is decoration, not structure.
8. **A kind of thing has one home.** Tasks never live in Capacities; knowledge never lives in Todoist. And two object types with the same shape are one type — that is how Someday / Ideas became a line.
9. **If the real data lives in another tool, store the definition and the link, not the data.** Metrics, incidents, tickets and SLO numbers stay where they are produced.
10. **New kinds of information climb a ladder.** A line, then a mention or a tag, then an object type — one rung at a time, with the rule of three as the first trigger (Part 5).
11. **Design for the plan you have.** A design that quietly needs a paid feature is not a free design. This one needs none; Part 6 lists what Pro would add.

If the objects of one type start needing very different properties from one another, that's a sign they should be two types — or not an object type at all.

---

## Part 12 — Seeing it filled in

The worked example is a separate file, **`example-workspace-capacities.md`**, so this document stays about the system and not about one company's data. It shows, with dummy data for a fictional company:

- the space layout, a week of daily-note lines and the Friday triage;
- the Project dashboard sorted by Next check, the Team pages with their two-way linked properties, People (with their 1:1 logs) and Meetings;
- the optional object types (Service Catalog, Roadmap, Decisions, Risks and Debt, Technology Radar) as examples of what you *could* add later;
- Todoist with tasks, subtasks and the three filters; a notebook page; a full week day by day.

Treat the optional object types there as samples of the structures in Part 9 — none of them is required.

---

## Appendix — Evidence and sources

Sources for the tool-independent parts (GTD, PARA, the research on searching versus filing, Todoist limits) are the established references named in the text. The Capacities-specific rows are the vendor's own documentation and release notes, plus price aggregators and one third-party review where the vendor page does not say. Prices are US dollars as listed.

| # | Source | Used for |
|---|---|---|
| [1] | Capacities docs: Daily notes (the daily note is the inbox; turn lines into objects) — https://docs.capacities.io/reference/use-cases/daily-notes | Capture and triage |
| [2] | Capacities docs: Queries (saving and embedding queries is Pro; dashboard filter and sort on every plan) — https://docs.capacities.io/reference/queries | What is Pro |
| [3] | IBM Research: *Am I wasting my time organizing email?* — https://researcher.ibm.com/publications/am-i-wasting-my-time-organizing-email-a-study-of-email-refinding | Folders vs search (345 users, 85,000 actions) |
| [4] | GTD overview — https://developers.fabric.so/learn/getting-things-done | Capture points, weekly review as critical success factor and failure point |
| [5] | Second brain glossary — https://weekplan.net/academy/glossary/second-brain/ | One trusted inbox; organize only when retrieval fails |
| [6] | Forte Labs: Building a Second Brain overview — https://fortelabs.com/basboverview/ | CODE; action items to the task manager, notes to the notes app |
| [7] | Caveat on the study's headline numbers — https://www.getmailbird.com/organize-email-inbox/ | Per-operation vs end-to-end timings |
| [8] | Evan Hahn: only organize when you cannot search — https://evanhahn.com/only-organize-when-you-cannot-search | Search before structure |
| [9] | Todoist usage limits — https://todoist.com/help/articles/usage-limits-in-todoist | 5 free projects, 300 active tasks per project |
| [10] | Todoist free plan limits — https://www.usecarly.com/blog/todoist-free-plan-limits/ | 3 filters; reminders |
| [11] | Todoist filters — https://todoist.com/help/articles/how-to-best-use-filters | `search:` syntax; filter limits |
| [12] | GTD with Asana: rename the task instead of subtasks — https://forum.asana.com/t/dependencies-bringing-child-tasks-to-my-tasks-once-parent-task-is-completed/49596/19 | Subtasks only for non-predictable steps |
| [13] | Todoist review — https://crm.org/news/todoist-review | Free plan includes subtasks |
| [14] | GTD forum: projects with waiting-fors — https://forum.gettingthingsdone.com/threads/projects-with-waiting-fors.5708 | Follow-up as a dated next action |
| [15] | Waiting For list template — https://super-productivity.com/blog/gtd-waiting-for-list/ | Waiting For vs next action |
| [16] | Pat Kua: top tools for engineering managers — https://www.patkua.com/blog/top-tools-for-engineering-managers/ | Effective managers take and review notes |
| [17] | Capacities docs: Organizational structures (tags work across types, on objects and blocks) — https://docs.capacities.io/reference/organizational-structures | Tags |
| [18] | Capacities release 9: contextual backlinks, including blocks where a link or tag is used — https://capacities.io/whats-new/release-9 | Backlinks with context; tag pages |
| [19] | Capacities docs: Capacities on Mobile (long-press Calendar for a quick note; daily note ⋯ menu) — https://docs.capacities.io/reference/mobile | Android capture |
| [20] | Capacities release 68: Mobile App 2.0, home-screen widgets (experimental) — https://www.capacities.io/whats-new/release-68 | Widgets |
| [21] | Is Capacities Pro worth it in 2026? (third-party review; Basic vs Pro feature list, offline) — https://academy.techpresso.co/reviews/is-capacities-worth-it | What Basic includes and lacks |
| [22] | Capacities docs: Quick Note Pro (labelled Capacities Pro) — https://docs.capacities.io/reference/integrations/community/quick-note-pro | Why it is not used |
| [23] | Capacities docs: Backlinks (backlinks vs unlinked mentions) — https://docs.capacities.io/reference/backlinks | Linking lines to objects |
| [24] | GTD forum: the two-minute rule belongs to the clarify step — https://forum.gettingthingsdone.com/posts/149872 | Act outcome in triage |
| [25] | *How to Take Smart Notes* summary — https://www.ybrikman.com/blog/2023/08/10/how-to-take-smart-notes/ | Fleeting notes must be processed |
| [26] | BASB book summary — https://mmapped.blog/posts/16-building-a-second-brain | CODE, PARA |
| [27] | Capacities docs: Properties (object select: single or multiple, two-way linked) — https://docs.capacities.io/reference/properties | Properties |
| [28] | Capacities release 50: two-way linking of properties — https://capacities.io/whats-new/release-50 | Team page without queries |
| [29] | Capacities: Why this pricing? (Basic is intentionally generous and will remain so) — https://capacities.io/pricing/why | Free plan |
| [30] | Capacities pricing (aggregator): Pro US$9.99/month billed annually, US$11.99 monthly; Basic free — https://pricingsaas.com/companies/capacities | Price |
| [31] | Capacities docs: Object types (dashboards; filter, sort, group; Save as query is Pro) — https://docs.capacities.io/reference/content-types | Dashboard |
| [32] | Martin Fowler: Architecture Decision Record — https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html | Status, consequences, confidence, supersession |
| [33] | Nygard's ADR template — https://docs.clan.lol/decisions/template | Title, status, context, decision, consequences |
| [34] | RAID in project management — https://www.ppm.express/blog/what-is-raid-in-project-management | Fields differ per type |
| [35] | RAID log template — https://affine.pro/blog/raid-log | One table with a category column |
| [36] | Technical debt register — https://routine.co/blog/posts/ai-technical-debt-prioritize | Track only what you will act on |
| [37] | Thoughtworks: build your own Technology Radar — https://www.thoughtworks.com/en-ca/insights/blog/build-your-own-technology-radar | Quadrants, rings, litmus test |
| [38] | Technology Radar and ADRs — https://concepts.dsebastien.net/concept/technology-radar/ | Radar positions, decisions explain |
| [39] | Google SRE Workbook: implementing SLOs — https://sre.google/workbook/implementing-slos/ | SLI, SLO, error budget |
| [40] | SRE book notes on SLOs — https://dev.to/bitmaybewise/sre-book-notes-service-level-objectives-5aom | Keep SLOs few; defend the ones you pick |
| [41] | DORA metrics — https://www.checklyhq.com/learn/incidents/dora-metrics | Four key metrics; comparison caveat |
| [42] | Will Larson: paying technical debt at scale — https://www.infoq.com/presentations/stripe-technical-debt | Migrations as the mechanism |
| [43] | Blameless postmortem template — https://oneuptime.com/blog/post/2026-07-30-blameless-postmortem-template/view | Postmortem structure and repository |
| [44] | Todoist: how to make GTD stick (weekly review, overcommitting, saying no) — https://www.todoist.com/inspiration/gtd-tips | Review skipped; capacity check |
| [45] | GTD Forum: Time Blocking and GTD — https://forum.gettingthingsdone.com/threads/time-blocking-and-gtd.18942/post-149343 | Light time blocking vs every-hour blocking |

### Things to verify in-app

| # | What to verify | If it does not hold |
|---|---|---|
| 1 | **Everything here works on Basic**: two-way linked properties, backlinks, tags on blocks, dashboard filter and sort, the daily note template | Note which one is paywalled; the Part 6 table says what Pro would give |
| 2 | **Two-way linking** works with a *multi* Team on Project and Meeting, and the Team page lists the projects | Give each project one main team; use the Project dashboard filtered by team |
| 3 | The Project dashboard keeps a **sort by Next check** (and a hidden `Done`) next time you open it, and shows where empty dates sit | Redo the sort in the review; check empty-date `Now` projects by hand |
| 4 | A **tag on a block** gives the tag's page a list of the tagged lines with context | Search the kind word (`Decision:`) instead |
| 5 | Backlinks on a Team object show the **mentioning lines with their context** | Read the daily notes; add the `@` while you do |
| 6 | Whether a **bulk action turns selected blocks into objects** on Basic | Create the object, paste the line in |
| 7 | The Android quick paths: long-press on Calendar; the experimental widgets on Basic | Use the app → Calendar → daily note path |
| 8 | Search finds partial words (`migr` → `migration`) | Write whole words |
| 9 | Todoist `search:` finds a word inside brackets | Search without brackets |
| 10 | Your company allows work notes in a cloud app | Do not use this edition for work data |
