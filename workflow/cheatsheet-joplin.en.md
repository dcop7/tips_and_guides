# Cheatsheet — Quick Reference (Joplin edition)

Quick reference for the system with Joplin + Dropbox. The text is in English; names are the same as in the other editions. The full guide is `personal-productivity-system-joplin.en.md`; the filled-in example is `example-workspace-joplin.en.md`.

## The idea in one screen

| Kind | Question | Home |
|---|---|---|
| **Actions** | What must I do, chase or verify? | Todoist |
| **Information** | What did I hear, decide or learn? | Joplin `Inbox`, one note per line |
| **Today** | What do I focus on today? | Paper notebook |
| **Structure** | Projects, teams, people | Notes in notebooks, with tags |

Capture without classifying. One home per thing. Triage on Friday. Structure only after three occurrences.

## Where does this go?

| If it is... | It goes to | Example |
|---|---|---|
| An action or reminder | Todoist | `Chase Ana for replication lag numbers (DB migration)` |
| Today's focus | Notebook | `□ Verify the rollback test passed` |
| A line I heard, decided or learned | **New note** in `Inbox` | `Cutover rehearsal needs a 4h freeze window (DB migration)` |
| Notes inside a scheduled meeting | The series note in `Meetings` | Dated section |
| A project, team or person | Record (note) in its own notebook | `Projects/DB migration` |
| Commands and how-tos | `Reference` | `Postgres: backup and restore` |

## Notebooks and tags

```
Inbox · Projects · Teams · People · 1-1s · Meetings
Reference · Books · Household · Archive · Templates
```

| Tags | Use |
|---|---|
| `status-now` `status-next` `status-later` `status-hold` | Project status. Done = completed to-do |
| `team-atlas` `team-beacon` `team-cobalt` `team-org` | Team |
| `linux` `postgres` | Topic in Reference |
| `book-want` `book-reading` `book-read` | Book status |
| `template` | Marks the templates |

Flat notebooks, no sub-notebooks. One status tag per note.

## Project = to-do note

| Project field | In Joplin |
|---|---|
| Name | Note title |
| Next check | **Due date** of the to-do |
| Done | **Completed** to-do (then move to `Archive`) |
| Status | `status-*` tag |
| Team | `team-*` tag |

The project note is a review date, **not a task**. Actions stay in Todoist.

## Joplin search

| I want | Search |
|---|---|
| Open projects | `notebook:Projects type:todo iscompleted:0` |
| Overdue or due in the next 7 days | `-due:day+7 iscompleted:0` |
| No due date | `due:19700201` |
| From the Atlas team | `tag:team-atlas` |
| No tag | `-tag:*` |
| Inbox notes older than 6 weeks | `notebook:Inbox created:day-42` |
| Created in the last week | `created:day-7` |

If the notebook has spaces, use quotes: `notebook:"Name here"`. Test each search once.

## Note Overview (the "view")

```
<!-- note-overview-plugin
search: notebook:Projects tag:team-atlas type:todo iscompleted:0
fields: status, todo_due, title
sort: todo_due ASC
-->
```

- It sorts by **one** field only, and **not** by virtual fields (tags, notebook, status).
- The table updates on the desktop. On a phone you see the result from the last desktop run.
- `alias:` renames columns.

## Templates (plugin)

- Notes or to-dos in the `Templates` notebook (or with the `template` tag).
- Use: Tools → Templates.
- Automatic variables: `{{date}}`, `{{datetime}}`.

## Records

| Record | Where | Rule |
|---|---|---|
| Project | `Projects` (to-do) | Date = check, tags = status and team |
| Team | `Teams` | Note Overview blocks for projects, people and meetings |
| Person | `People` | Team tag |
| 1:1 | `1-1s` | One note per person, dated sections at the top |
| Meeting | `Meetings` | One note per series; one-off meetings with the date in the title |
| Reference | `Reference` | One note per topic, code blocks |
| Book | `Books` | Status tag |
| Household | `Household` | Renewal reminders in Todoist |

## Weekly review (20 min, Friday)

1. Todoist: 7-day filter and Chase.
2. `Home` note: *Needs a look*. For each project: update the date, status or complete it.
3. `Inbox`: each note → **Act / Keep / File / Graduate / Toss**. Those older than 5 weeks: archive or delete.
4. 1:1s: any agreement that has not yet gone to Todoist?
5. Capacity: too many `status-now` projects?
6. Sync on all devices. Is there a `Conflicts` notebook?

Short version: Todoist, *Needs a look*, Inbox until it is below ten notes.

## Sync and conflicts

1. Sync **before** editing and **when leaving**, by hand on Android.
2. On the phone, **new notes**, never edits to old notes.
3. Long records, only on the desktop.
4. Conflict: Joplin copies your note to `Conflicts` and keeps the remote one. Compare, paste, delete the copy. The `Conflicts` notebook is **local** to each device.
5. Recover: information icon → *Previous version* (desktop only). It restores to "Restored Notes".
6. **E2EE**: turn it on with an empty vault, same password everywhere, keep it in a password manager.

## Backup

- Monthly: File → Export all → **JEX** and **Markdown (directory)**.
- Backup plugin (desktop).
- Without the E2EE password, Dropbox cannot be recovered.

## Designing any new record

1. Has the same note appeared **three times**?
2. Does it need fields that do not fit in a title and two tags?
3. Is a search or a Note Overview block not enough?
Only if all three answers are "yes", create a new notebook and template.

## Verify in-app first

- [ ] Does Templates work on Android?
- [ ] Does Joplin count as a device in Dropbox Free (Settings → Security → Devices)?
- [ ] Do `-due:day+7` and `due:19700201` do what you expect?
- [ ] Does the generated table reach the phone?
- [ ] Conflict test: edit the same note on both devices. Do you lose anything?
- [ ] Export and open the Markdown.
