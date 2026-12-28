---
tier: tale
title: Let a copied Bob task show what it links to
goal:
  When a bead carries a copy of a linked Bob task, that one file also names every task
  it links to, by bead where one exists, and holds the others as short sections. No bead
  ends up with less than it gets today, and no private task is named on a public bead.
size: medium
decisions:
  further_tasks:
    ask: What should a copy do with a linked task that has no bead?
    choices:
      sections:
        Copy it into the same file as a § section, and follow its links the same way
      names_only:
        Show its title and status only; bead references stay, nothing further is copied
    default: sections
    why: You asked for recursion, and sections add it without adding files.
    answer: sections
  private_link_words:
    ask: Should a copy hide the words of a link to a task that the bead may not show?
    default: false
    why: Copies already show the words Bob displays, and the contract says so.
    answer: false
  further_rows_on_bead:
    ask: Should the bead's own Linked Tasks section also list the further tasks?
    default: false
    why: Every worker would pay for text that few of them need.
    answer: false
  opening_hint:
    ask: Should the bead tell workers which command opens a copy?
    default: false
    why: Agents opened a copy on all five beads studied, without help.
    answer: false
  depth_setting:
    ask: Should there be a setting for how many steps a copy follows?
    default: false
    why: The limit of 20 tasks read per bead already bounds it.
    answer: false
proposed_by: bbugyi200.apollo.dev-31.plan
proposed_with: claude/opus
bead: dev-31
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-27 22:34:55
status: wip
---

- **BEAD:**
  [dev-31](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-31/README.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                         | Why                                                                                |
| ------------ | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| derives-from | [research:202612/recursive_task_snapshots/recursive_task_snapshots__final.md][1] | The lead report recommends this design, its limits, and its changes to the request |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/recursive_task_snapshots/recursive_task_snapshots__final.md

<!-- sase:links:end -->

# Plan: Let a copied Bob task show what it links to

## Context

This plan delivers bead `dev-31` (`sase_bob.md#^recursive-bob-task-snapshots`). It
follows the lead report,
`research:202612/recursive_task_snapshots/recursive_task_snapshots__final.md` (snapshot
`file:explicit:5acb8d46076fb8c720534b4e`), whose verdict is **build it, as sections
inside the files a bead already gets, not as more files**.

Today a bead gets a copy (`linked-<id>.md`) of each linked task that has no bead and is
more than a title. That copy silently drops the task's own Depends On and Links lines. A
link in its text may show only a note's name, even when the linked task has a bead.

After this change the file reads like this (invented example):

```text
Context only. This is a copy of another task and may be out of date.
Tasks it links to are copied below, marked §.

Review the card layout
Task: theme.md#^layout · in theme
Created: 2026-12-20

Requirements:
1. [ ] Use the spacing in “Spacing guide” (bead:design-9)

Links:
- mentions → “Spacing guide”
  done · bead:design-9
- depends on → “Check contrast in dark mode”
  ready · copied below as §1

---

§1 · Check contrast in dark mode
Task: theme.md#^contrast · in theme
Created: 2026-12-21

Requirements:
1. [ ] Compare the two disabled states

Links:
- superseded by → “Audit every disabled state”
  in progress · bead:design-14

1 more linked task is private and is not shown.
```

All the work is in sase-bob. There is no change to bob-cli, sase, or the ledger.

### Changes to the request, adopted from the report

| Asked for                         | This plan                                                        | Why                                                                |
| --------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------ |
| Every reference gets a snapshot   | Past the first step, only links the task holds itself            | Bob mirrors every link, so back-links pull in whole neighbourhoods |
| Recursive snapshots               | Sections in the direct link's file                               | One file per task reached 12 files on one bead; the limit is 8     |
| Bead references preferred         | A bead also **ends** the walk                                    | That bead lists its own links                                      |
| Only non-trivial tasks are copied | A title-only task also gets a file when it links to another task | Its link is its content                                            |
| _Not mentioned_                   | Make the privacy check fast first                                | It is the slowest part, and it slows today's beads too             |

### Checked against the code (sase-bob `0707840`)

| Claim                                                                         | Result                                                                                                                                                                                           |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| The privacy check runs the full `sase` block analysis and uses only the route | Confirmed: `_routes_public` in `linked_tasks.py`. Every exit after the first pass of `decide_sase_block` returns that same route.                                                                |
| The second pass is the slow one                                               | Confirmed, but I measured less than the report: 0.4 to 1.1 seconds on a loaded machine, not 2.6. The first pass took 0.02 seconds or less.                                                       |
| Live updates plan copies and never use them                                   | Confirmed: `prepare_projection` always plans them, and `live_updates._cleared` drops them.                                                                                                       |
| The bead lookup uses the older record                                         | Confirmed: `_read` passes `link.target`, although the record it just read has its own `link_stems`.                                                                                              |
| Only the golden test changes                                                  | **Not quite.** `tests/e2e/test_linked_tasks.py::test_a_linked_task_that_says_more_is_copied` also changes: its `^prove` task is title-only with a Links line, so it now gets a file.             |
| "Links the task holds" is a safe rule                                         | **One gap.** Each new occurrence of a repeating task holds `recurred from` to the one before it, so the walk would follow old, near-identical occurrences back to the limit. See the rule below. |

### For the coder

- Open sase-bob with `/sase_repo` as `gh:bobs-org/sase-bob` and work only in the printed
  path. Bryan's instruction for this bead is to explore the sase, bob-cli, and sase-bob
  repositories first. This plan did that; open `sase` or `bob-cli` only to check a
  detail.
- **Never edit vault files.** Read-only `bob` commands are fine. Tests use the fake
  vault.
- sase-bob is public. Use invented names in code, tests, docs, and commit messages.
- **Another epic edits the same files.** `dev-2z.1.4` and `dev-2z.1.5` add research
  report facts to `linked_tasks.py`, `linked_section.py`, and `mirror.py`. Pull before
  you start and again before you finish.
  - If they have landed, rows in a copy show the same report words, through the shared
    row helper. A report ends the walk, as a bead does. Looking up further reports may
    cost one more resolver call per bead, inside the walk's 10 seconds. If it fails, the
    row stays plain.
  - If they have not, add nothing for reports. Their plan already says to extend these
    rows.
- Governing records: bob-cli `decisions:task-text-stays-live-on-its-bead` (copies stay
  outside live updates; the bead's own text does not change, so `RENDERER_VERSION`
  stays) and sase `decisions:corpus-before-mechanism` (why this stays small).

_For the reviewer: starting this after `dev-2z.1.5` closes avoids a merge, but nothing
here depends on it._

## Step 1: Make the reads fast

1. **Split the route out of `decide_sase_block`** (`sase_block.py`). One function runs
   everything up to and including the first analyzer pass and settles the route or a
   refusal. `decide_sase_block` continues from its result, unchanged in behavior.
   `_routes_public` calls only the new function.
2. **Remember each Bob read** in `LinkedTaskFinder` for the finder's lifetime, which is
   one pass. Remember the record only. Decide what a bead may show each time, because
   that depends on the bead.
3. **Find a task's bead with the record just read** (`linked.link_stems`), not
   `link.target.agent_stems`. Do the same in the check for "nothing says whether its
   bead is private". A bead made in between is then found, so no copy is made and its
   privacy is checked. `bead_of`, which reads no record, stays as it is.
4. **Plan copies only where they are used.** Move that out of the path that live updates
   take. Dispatch, redo, claim, the late check, and `sase bob mirror` keep it.

## Step 2: Walk the links

Put this in a module of its own, for example `src/bob_sase/linked_walk.py`. Keep it
apart from `LinkedTaskFinder.find`, which live updates call after every edit, and keep
its result out of `LinkedTasks`. Otherwise further beads would become SASE links of this
bead.

For each direct task that has no bead, walk breadth first and visit each task once per
file.

**Which links count.** The ones the task holds: Depends On, Links, and links in its
title or rows. Drop incoming links _before_ choosing the strongest link between two
tasks, or a labelled back-link hides a real mention. Skip links to the bead's own task:
no row, no count.

**What each link becomes**, in this order:

1. The bead may not show it (`_may_show`, against this bead's project and visibility):
   count it as private. Never name it, and never read past it.
2. It has a bead: name the bead and stop there.
3. Its label is `recurred from`: show title and status, and stop there. This is the one
   rule the report does not have.
4. It has rows or media, or names a further task itself: copy it once as a section, and
   walk its links the same way.
5. Otherwise its title and status say it all.

> [!decision] further_tasks = names_only Replace rule 4: such a task reads `not copied`,
> and nothing past it is read. Leave out sections, the second intro line, and every rule
> about dropping sections.

**Limits**

| Limit                   | Value                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| Tasks read for one bead | 20 in all, as today. Direct links are read first; the walk gets what is left.                |
| Time                    | A new budget of 10 seconds per pass for the walk, which also counts against the existing 30. |
| Files and size          | 8 files of 32 KB, as today.                                                                  |

A link past the read limit counts as over the limit. One that fails or runs out of time
counts as unreadable. The walk never raises.

> [!decision] depth_setting Add `bob_sase.linked_tasks.max_depth` (a whole number,
> default unlimited) with its validation, summary, default config entry, and a row in
> the settings table of `docs/dispatch.md`. A task at the last step is named and reads
> `not copied`.

## Step 3: Render the file

This stays free of IO, in `linked_copies.py`, and shares the status and bead part of a
row with `task_row` in `linked_section.py`.

**Rows.** `- <label> → “<title>”`, then an indented line with the lane and one ending:

| The linked task                         | Ending                 |
| --------------------------------------- | ---------------------- |
| has a bead                              | `bead:<id>`            |
| gets its section from this row          | `copied below as §1`   |
| has a section that an earlier row named | `see §1`               |
| is the task the file copies             | `see top of this file` |
| has more to say but no section          | `not copied`           |
| is only a title                         | nothing                |

- Rows never say "this task", which could mean either one. They leave out the label's
  sentence, as in the report's example.
- Whole notes on the task's own Links line get a plain row, `release_plan (note)`, under
  the existing privacy rule for notes.
- Counts follow the rows, in the words the bead uses. They belong to the block they
  stand in.
- The list is called `Links`. If the task already has a section with that name, use the
  renderer's existing rule for a free heading.

**Text.** Pass the beads and titles of the shown tasks to `render_task_mirror`, which
already writes `“title” (bead:id)`. A hidden task's link keeps only what Bob displays.

> [!decision] private_link_words In copies only, a link to a task that failed the
> privacy rule reads `[private link]`.

**No links, no change.** A copy whose task holds no link stays byte for byte as it is
today. The second intro line appears only when the file has a section.

**When the file cannot go up whole**, give up as little as possible:

1. A section that would hold a raw link is left out, with every section only it leads
   to.
2. Over 32 KB: drop sections from the last one up. Their rows read `not copied`.
3. Still too long, or still a raw link: use exactly today's copy.
4. The store refuses the finished file: try today's copy once, through the same secret
   scan. Only a refusal gets this second try, not a failed upload.

A row must never point to a § that is not in the file.

**Which tasks get a file.** Those that get one today, then title-only tasks whose file
would name at least one further task. The second kind never takes one of the 8 places
from the first. If its file fails, its row reads as it does today, without `not copied`.
So `task_row` must look for the file before it asks `needs_copy`.

> [!decision] further_rows_on_bead Under each direct row that has a file, also list that
> file's first-level rows, indented. Go no deeper, and add no SASE links for them.

> [!decision] opening_hint When a bead has a copy, its Linked Tasks paragraph in the
> description gains one sentence that names sase's command for opening a bead's
> attachment.

## Step 4: Wire it up and show it

- **Dispatch, redo, and claim** walk while they prepare the mirror. The upload order,
  the note of its own, and recovery stay as they are.
- **The late check** walks for the new direct tasks it is about to add. It still records
  only direct links, so the ledger does not change.
- **`sase bob mirror`** walks while its read-only ledger is still open. After each
  file's name and size it prints the file's text, and JSON gains
  `linked_tasks.files[].text`. That text passed the same privacy rules, so the preview
  shows nothing a bead would not.
- `linked_tasks.enabled: false` still turns everything off.

**Docs.** In `docs/bob-contracts.md`, rewrite "Links are followed one step" and "Copies
of linked tasks", with the new example, the row endings, and the `recurred from` rule.
Update "Linked tasks" in `docs/dispatch.md`, the mirror section of `docs/commands.md`,
and the module docstrings that say links are followed one step.

**Research link.** Read `public_research_links.md` with `/sase_memory_read`. If the
swarm's linker has not done it, add the report's row under `bobs-org/sase-bob` in the
public research index. Then add one sentence of design background beside "Copies of
linked tasks", linking the published report by its full URL.

## Tests

- Two tasks that link to each other; one task reached by two paths; a link back to the
  bead's own task (no row, no count).
- A private task in the middle on a public bead: counted, not named, and nothing past it
  is read or shown. A public task that links to a private bead: no ID and no title.
- A labelled back-link and a real mention between the same two tasks: the mention is
  followed.
- A bead in the middle: named, and nothing past it is read.
- A chain of `recurred from` links: one row, `not copied`, no further reads.
- A file one byte over 32 KB, a section with a raw link, and a file the store refuses:
  today's copy still arrives at worst, and every § named in a row exists.
- A title-only task: a file when it names a further task, none when its only link is
  private or leads back. Nine candidates: the ones that get a file today keep their
  places.
- The read limit and both time budgets: direct links are complete before any further
  read.
- A copy without links is unchanged, byte for byte.
- A further task that is linked directly later gets its own row and file.
- A live update plans no copies and reads no further tasks. The mirror digest is the
  same with and without further tasks.
- The privacy check makes only the first analyzer pass. A bead made after the older
  record is found.
- The mirror command prints the text, and its JSON has it.

Two existing tests change on purpose: the golden test
`test_a_copy_reads_as_the_tasks_own_bead_would` and the end-to-end test named above.
Extend that end-to-end test so that one copy holds a bead reference and a section.

## Checks

1. **Know the baseline.** sase-bob's CI is already red. The last run on `main` before
   this plan (`52207090286`) had 62 failures and 48 errors, and the errors I could see
   were planning-swarm tests in `tests/test_harvest.py`. Finish with no new failure.
2. Run the linked-task, store, mirror, late-link, and live-update tests while you work.
   Then run `sase tool run check`, never a raw `just check`. The full suite takes about
   8 minutes in CI, so start it through `/sase_monitor`.
3. Run `just e2e tests/e2e/test_linked_tasks.py` with a debug `bob` built from bob-cli.
4. **Preview two real tasks** with this checkout's own `.venv/bin/sase`. The command is
   read-only.

   | Command                                     | Today                          | Expected                                                                                                                                                                                                                |
   | ------------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | `sase bob mirror bob:better-task-templates` | 2 files, no links in either    | The same 2 files. `linked-recurring-task-beads.md` names the beads of its two `starts after` tasks. `linked-forever-tasks.md` holds one § section, a copy of that same task. Neither has a row for the bead's own task. |
   | `sase bob mirror sase:q-pr-only-mode`       | `linked-pr-mode.md`, 220 bytes | It also says `superseded by`, with that task's bead.                                                                                                                                                                    |

   If Bryan has changed those links since, say what changed and check the same rules.

5. Time both previews against the installed version. Today they took 22 and 25 seconds
   on a loaded machine. Report before and after; they should not get slower.

## Deliver

When everything above holds, record the return on the sponsoring bead. Use this plan's
own `plan:` ref, and fit the summary to the decisions above:

```bash
sase bead return dev-31 -o done \
  -s "Copies of linked Bob tasks now name the beads they link to and hold further tasks as sections in the same file" \
  -v "Update your sase-bob checkout, then run 'sase bob mirror bob:better-task-templates': 2 files with their text; linked-forever-tasks.md has a § section that names two beads." \
  -e <this plan's plan: ref> \
  -e research:202612/recursive_task_snapshots/recursive_task_snapshots__final.md
```

Then close the bead through `/sase_final` with `bead_action: "close"`. The installed
plugin runs from Bryan's own sase-bob checkout, so tell him the change is live only once
that checkout has the landed commit. Do not update it yourself.

## Out of scope

- A batch read in bob-cli. No bead needed more than 6 reads in the report's crawl.
  Revisit it if passes reach the 10 seconds.
- Updating a copy when its task changes. The first line already says it may be out of
  date.
- `dev-32`: the ledger records copies as attached even when the store refused their
  note. It is a separate small fix in the same code path.
- Memory notes. Nothing here makes one false.
