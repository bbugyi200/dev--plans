---
tier: epic
title: Run several agents on one Obsidian task, one after another
goal: "Pressing d on an Agent Card files the finished or failed run in a new Agent Log
  on its task, stops anything still running, and clears the task line. A new SASE block
  and #agent then launch the next run, whose bead links to the previous one.

  "
decisions:
  log_label:
    ask: What should the d key be called once it files a run in the Agent Log?
    choices:
      log_run:
        '"Log run" for a run that happened; "Drop" stays for one that never started'
      drop:
        '"Drop" everywhere, as today, although finished work is kept and not discarded'
    default: log_run
    why: '"Drop" sounds like throwing away good work.'
    answer: log_run
  offline_owner:
    ask: What should a new tag do while the old run's machine is offline?
    choices:
      wait: The tag waits and names the machine, for as long as that machine is off
      start_after_day:
        The tag starts after 24 hours, perhaps beside agents that are still running
    default: wait
    why: Only that machine can confirm that the old agents have stopped.
    answer: wait
  add_agent_log_term:
    ask: Add an "Agent Log" entry to bob-cli's glossary memory?
    default: true
    why: 'The task asks for it: "add a good glossary memory strand for this".'
    answer: true
  record_log_decision:
    ask:
      Add a bob-cli decision record that one SASE block is live and any number are
      logged?
    default: false
    why:
      The report suggests it, but nobody asked for it. It also marks two older records.
    answer: true
  link_sase_block_term:
    ask: Mention logged SASE blocks in bob-cli's "SASE Block" glossary memory?
    default: false
    why:
      The report suggests it, but nobody asked for it. The note stays correct without
      it.
    answer: true
phases:
  - id: format
    title: Bob knows the Agent Log
    depends_on: []
    size: medium
    description:
      "format: register the Agent Log as a managed log in bob-cli, with one entry
      format, one parser, shared vectors, and Work Log treatment in every task verb and
      sync merge."
  - id: recipe
    title: Agent notes keep the recipe and the log stamps
    depends_on: []
    size: medium
    description:
      "recipe: save the exact SASE block on the agent note at pickup in bob-cli, and add
      the logged_at, logged_state and log_settled_at keys with their update flag."
  - id: log_run
    title: bob agents drop --log
    depends_on:
      - format
      - recipe
    size: medium
    description:
      "log_run: add --log and --keep-recipe to bob agents drop, behind the
      agents.run_log switch, as a crash-safe local write."
  - id: requests
    title: Bob reports logged runs
    depends_on:
      - format
      - recipe
    size: medium
    description:
      "requests: report logged_runs on each request, keep logged agent notes pointing at
      a moved task, and give waiting tasks an agent_logged reason, in bob-cli."
  - id: settle
    title: The owner stops and settles a logged run
    depends_on:
      - recipe
    size: medium
    description:
      "settle: teach sase-bob's cancel desk to finish logged runs in any state, and keep
      harvest and the card reactions away from them."
  - id: next_run
    title: The next run waits, starts, and knows the last one
    depends_on:
      - requests
      - settle
    size: medium
    description:
      "next_run: hold a new tag until the logged run is settled, accept it without the
      old link, and link and quote the previous run on the new bead, in sase-bob."
  - id: look
    title: The Agent Log in Obsidian
    depends_on:
      - format
    size: medium
    description:
      "look: copy the log grammar into the plugin twins and give the Agent Log its icon,
      count, folding and quiet links, in bob-plugins."
  - id: card
    title: d and n log the run
    depends_on:
      - log_run
      - requests
      - look
    size: medium
    description:
      "card: make d on the Agent Card and Run again on the Task Card log the run, with
      editor saving, confirmation and the stopping mark, in bob-plugins."
  - id: prove
    title: Prove the whole loop on scratch vaults
    depends_on:
      - next_run
      - card
    size: medium
    description:
      "prove: add end-to-end and crash tests with real bob, sase and Obsidian on
      throwaway vaults, and fix what they find."
  - id: guide
    title: Docs and memory
    depends_on:
      - next_run
      - card
    size: small
    description:
      "guide: write the user guide for repeat runs in the three repositories and make
      the memory changes that were accepted."
  - id: turn_on
    title: Turn it on
    depends_on:
      - prove
      - guide
    size: small
    description:
      "turn_on: prove that every dispatch machine is ready, then set agents.run_log in
      the shared Bob config through chezmoi."
proposed_by: bbugyi200.athena.dev-35.plan
proposed_with: claude/opus
parent_bead: dev-35
decided_by: reviewer
decided_via: tui
create_time: 2026-12-28 14:22:43
status: wip
---

- **PROMPT:**
  [prompts/202612/obsidian_agent_log.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/obsidian_agent_log.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                             | Why                                                                                    |
| ------------ | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| derives-from | [research:202612/obsidian_agent_log/obsidian_agent_log__final.md][1] | The lead report whose recommended design and requirement changes this plan implements. |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/obsidian_agent_log/obsidian_agent_log__final.md

<!-- sase:links:end -->

# Run several agents on one Obsidian task, one after another

A task keeps **one live run** on its line. When that run is over, `d` on the Agent Card
moves it into an **Agent Log** at the end of the task. You then write the next SASE
block and add `#agent`.

The design comes from the report
`research:202612/obsidian_agent_log/obsidian_agent_log__final.md`, registered as
`file:explicit:63f4b01198e3d6c6c5561ae8`. Read it before starting a phase. It has the
reasoning, the rejected alternatives and the risks.

## What it looks like

All values are made up.

````markdown
- [/] #task Compare export formats [[agents/2026/demo-3|🤖 demo-3]] ^exports

  ```sase
  #plan Build the CSV export.
  ```

  - Keep the reader's local time.
  - 🤖 **AGENT LOG**
    - _2026-12-28 14:25_ — ✕ Failed · [[agents/2026/demo-2|demo-2]] · Tests failed in
      phase 2
      - **Run:** Plan · 41m · stopped at 2/4
      ```sase
      #plan
      ```
    - _2026-12-28 13:08_ — ✓ Done · [[agents/2026/demo-1|demo-1]] · CSV keeps the dates.
      JSON keeps time zones.
      - **Check:** Open the two samples in the report.
      - **Evidence:** [Report ↗](https://example.org/report) ·
        [Samples ↗](https://example.org/samples)
      - **Run:** Research · 24m
      ```sase
      #research_swarm Compare both export formats.
      ```
````

Folded, the log is one quiet line with a count. A task that runs once looks exactly as
it does today.

## Changes to the original request

| You asked for                     | This plan                                                                  | Why                                                                   |
| --------------------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `d` also adds the next SASE block | `a` on the Task Card does, as today                                        | One key that files a run and starts another invites mistakes          |
| Move the SASE block into the log  | Log the block **that ran**. Remove the task's block only if it is the same | You may already have written the next one                             |
| Remove the `#agent` tag           | Remove the 🤖 link and leave a tag                                         | Pickup already removes the tag, so one that is there is a new request |
| `d` cancels the bead              | Only if the bead is still open                                             | A finished bead should keep saying done                               |
| Every drop makes an entry         | Not for a run that never started                                           | There is nothing to record, and your recipe should stay               |
| Link the new bead to the old one  | Also quote the old result on it                                            | The link alone does not show the agent that result                    |
| _(not asked)_                     | **Run again** (`n`) logs the old run too                                   | Otherwise that key keeps losing history                               |

`d` is not offered while a run is working, as you asked. It never changes the task's
status, dates or place in today's note, and it never starts a run.

## What the code adds to the report

I checked the report against the source, and its main claims hold. I also repeated its
leak test: with today's `bob`, an `AGENT LOG` puts the old result, check and recipe into
the next agent's task text, while a Work Log does not. These points are new or differ,
and they win over the report:

1. **A done bead gives the cancel desk nothing to do.** For a bead that is closed as
   done, `sase_api.cancel` answers `None`, and the desk marks the request `finished` and
   leaves it to harvest. A logged run in that case must settle at once, or its task
   would never run again.
2. **Bob can't tell that a recipe was edited after the run returned.**
   `task_block_changed` is written only while the run is live. For runs picked up before
   this ships, the task's block could be your next draft. So the log gets a copy of it,
   and the task keeps its own.
3. **`needs_you` does not mean that a run started.** A launch approval has that state
   too. A run started if its note has `launched_at`, an outcome or a host result, or if
   its state is `failed` or `declined`.
4. **The run's real result needs its own key.** Settling sets the note to `dropped`. So
   logging also stores the state the run had.
5. **A deleted entry must not hide a run that is still stopping.** Bob also reports an
   unsettled run whose entry is gone. It can hold the next tag, but never unlock it.
6. **One switch replaces the version handshake.** The report wants the plugin to ask bob
   and sase-bob what they support. A shared setting, `agents.run_log`, does the same
   with fewer parts. It is off until the last phase, so every phase can land and deploy
   safely.
7. **Bob Mac Capture needs no change.** It accepts log kinds it does not know.

## Rules for every phase

- Open each repository with `sase repo open`: `bob-cli`, `sase-bob`,
  `gh:bobs-org/bob-plugins`, `chezmoi`. Read its `AGENTS.md` first, and use only the
  path that the command prints.
- **Never edit the vault, and never test against it.** Use scratch vaults.
  `bob agents drop` is for people and refuses agents, so tests clear the agent signature
  the way the existing accept and redo tests do.
- `agents.run_log` stays off until `turn_on`. Reading the format, saving recipes and
  settling do not depend on it.
- Each phase updates the reference docs of what it changes. The guide and all memory
  changes belong to `guide`.
- **bob-cli:** run `sase tool run check`. Never edit the version or the changelog. Read
  `cli_rules.md` before adding a flag and `docs.md` before editing docs, both with
  `sase memory read -p bob-cli`.
- **sase-bob:** run `sase tool run check`, and `just e2e` with a debug `bob` when
  dispatch changes.
- **bob-plugins:** edit `src/` fragments, never `main.js`. Run `npm run build`,
  `npm run docs:gen`, `npm test` and `npm run validate`, and deploy with
  `bob plugins sync` under that repository's rules. If `main.js` conflicts on a rebase,
  rebuild it.
- **`dev-34` works on the same code at the same time.** It changes when a run counts as
  failed, and it may touch the note keys and the chips. Fetch before you start, read
  `dev-34` and any plan it has, and build on what has landed. Do not add a second key or
  helper for the same fact.
- These bob-cli records govern the work: `decisions:task-owned-sase-blocks`,
  `decisions:task-block-anatomy`, `decisions:task-log-entries-are-stamped-at-write`,
  `decisions:sync-merges-task-blocks`, `decisions:servers-queue-note-writes`,
  `decisions:queued-claims-land-on-edited-tasks`,
  `decisions:machine-owns-agent-request`, `decisions:agents-wait-on-their-tag`,
  `decisions:task-text-stays-live-on-its-bead` and `decisions:task-card-agent-stage`.

## The shared contract

Phases that run in parallel build on these names. Do not change them without updating
the other phases' beads.

**Agent note**, sparse keys that Bob owns:

| Key              | Written by   | Meaning                                                                               |
| ---------------- | ------------ | ------------------------------------------------------------------------------------- |
| `recipe`         | the claim    | `sha256:` revision of the saved SASE block. The block itself is in the managed region |
| `logged_at`      | `drop --log` | When the run was logged. It asks the owner to finish the run                          |
| `logged_state`   | `drop --log` | The state the run had, such as `review` or `failed`                                   |
| `log_settled_at` | the owner    | Proof that nothing of the run is left                                                 |

`dropped` alone proves nothing, because older dropped runs kept open beads. The owner is
the machine in `dispatch_host`.

**Log entry**, newest first, one per agent link:

| Part                                     | When                                                                                                     |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Stamp, result, link, one-line summary    | Always. A run without a summary shows its reason, or nothing                                             |
| `**Check:**`                             | If the run returned one                                                                                  |
| `**Evidence:**`                          | If any. Every item, with its link if it has one                                                          |
| `**Run:**` mode, duration, last progress | What is known. Progress only for a run that did not finish                                               |
| `**Missed:**`                            | Only if the run returned without some of your edits                                                      |
| The SASE block                           | If the run had one, with its machine. "Recipe not saved" if Bob knows that it is not the one on the task |

The result is `✓ Done`, `◐ Partial`, `⊘ Declined`, `✕ Failed` or `⊘ Stopped`. Agent text
stays inert and on one line. Model, host, size, IDs and timeline stay on the agent note.

## Phase `format`

Repository: bob-cli.

- Register `🤖 **AGENT LOG**` beside the four kinds in
  `src/native/capture/sub_bullet.rs`, and follow the compiler to every match: task
  children, anatomy, layout, agenda, sync merge, split and demote. It sits last in the
  log zone.
- Write **one** renderer and **one** parser for entries. Every later phase uses them.
  The parser returns the link, stamp, result and block of each entry. It skips a
  hand-typed line that is no entry and never changes it.
- An entry's SASE block is history. It is never the task's recipe, it never makes a task
  `invalid`, and its text never yields tasks, links, TODOs or tags.
- Treat the log as the Work Log is treated in tidy, move, archive, split, merge and
  recurring tasks. A task with an Agent Log cannot be demoted, for the same reason as
  one with a Work Log.
- Sync merge keeps entries from both sides, newest first, and keeps one entry when both
  sides logged the same agent.
- `bob logs` does not offer agent entries as phrases, because you did not write them.

Tests: the leak test above for summary, check and recipe; vectors in
`tests/fixtures/task_anatomy` and the task requirement, drawer and block merge fixtures;
an entry with a long fence, with backticks in the recipe, with CRLF, and with a missing
part; and a parse of every rendered entry.

## Phase `recipe`

Repository: bob-cli.

- A dispatch claim saves the task's SASE block, byte for byte and with its machine, in
  the managed region of the new agent note, and its revision in `recipe`. Take it from
  the text the claim has just checked, under the same lock. A queued claim does this
  too. A task without a block gets neither.
- Add the three log keys to the note model, to `list` and `show`, and to the docs.
  `show` also returns the saved recipe.
- Add `--log-settled` to `bob agents update`. Only the owner may use it, only on a
  logged note, and a repeat changes nothing. It must also work on a note that is already
  `dropped`.
- Refuse `accept` and `redo` on a logged note (`run_logged`).
- A claimed run's note without these keys stays byte-identical to today's.

Tests: a claim with, without and with an `@machine` block; a queued claim; a retry; an
older note; and the region parser on a recipe that contains fences or `bob:agent` text.

## Phase `log_run`

Repository: bob-cli.

Add `--log` (`-l`) and `--keep-recipe` (`-k`) to `bob agents drop`. Pick other short
flags if `cli_rules.md` asks for it. Plain `drop` does not change.

**Refuse, with a clear code and message:** the switch is off (`run_log_off`), a manual
bind, a run that never started, a run that is `claimed` or `running`, an accepted run, a
closed task, a pending change request, a task that is missing or ambiguous, and a queued
change for the task that has not arrived (as Accept does).

**Then, under one lock:**

1. Write `logged_at` and `logged_state` on the agent note.
2. In one write of the task's note, add the entry, remove this run's link from the line,
   and remove the task's SASE block if it is the one that ran.

| The note's recipe                            | In the log                 | On the task                           |
| -------------------------------------------- | -------------------------- | ------------------------------------- |
| Saved, and equal to the task's block         | The saved block            | Removed, or kept with `--keep-recipe` |
| Saved, and different                         | The saved block            | Kept: it is your next draft           |
| Not saved, and `task_block_changed` is unset | A copy of the task's block | Kept                                  |
| Not saved, and `task_block_changed` is set   | "Recipe not saved"         | Kept                                  |

The note comes first so that a crash between the writes leaves the link on the line, and
`d` still works there. Repeating the command finishes the job with the first stamp. It
never adds a second entry.

The JSON says what was logged, what happened to the recipe, whether anything may still
be running, and which machine settles it. The switch is a boolean in the `agents:` block
of the Bob config, off when missing.

Tests: each refusal; each row of the table; a crash after each write, then a repeat; two
links on one line; and a note with CRLF.

## Phase `requests`

Repository: bob-cli.

- Every record of `bob agents requests` gets `logged_runs`, newest first and empty when
  there are none. Each run has its stem, bead, project, visibility, owner, logged and
  settled times, state, outcome, summary, check and evidence with links.
- List a run only if its entry and its agent note name each other, so a hand-typed line
  unlocks nothing. Add an unsettled run whose note names the task but whose entry is
  gone, marked `entry: false`.
- The change is additive. Schema versions 3 and 4 stay.
- **Moved tasks.** `src/native/agents/residence.rs` updates only the notes linked on the
  task line. It must also update the logged ones, for moves, archives and changed block
  IDs.
- **"Starts after".** If task B starts after A and A's last run was logged, B keeps
  waiting, because A is not finished. Add the reason `agent_logged` (`not_started`, "Its
  last run was logged") to the shared `agent_waits` vectors.

Tests: matched and unmatched pairs, a deleted entry, several runs, a moved and an
archived task, and the new wait vectors.

## Phase `settle`

Repository: sase-bob.

**The cancel desk also takes every logged run that is not settled**, whatever its ledger
state. That includes `review`, `failed`, `declined` and `dropped`, which it skips today.
Logging is a person's explicit act, so there is no 60-second wait.

1. Cancel the bead if it is open, stop its agents, and repeat each tick until nothing is
   left. This is the desk's existing path.
2. If the bead was closed as done, settle as soon as none of the run's named agents is
   live. If that cannot be read, try again on the next tick.
3. Write the note: state `dropped`, `--log-settled`, and the reason it already had. Then
   move the ledger to `dropped`. The outcome, summary and evidence stay.

**Everything else leaves a logged run alone:** harvest, including its late correction
from failed to review; live updates; and the card reactions. Today's Drop reaction would
mark the bead `left_open`.

- If the old ledger row is missing, find the bead by its ID in the enabled projects and
  settle from there. If it is not found, do not settle, and let `sase bob doctor` name
  the run.
- The faster lane counts an unsettled logged run as work to do, so a finished run is
  normally settled within seconds.
- With an older bob that has no `--log-settled`, everything works as it does today.

Tests: each ledger state with an open, a done and a canceled bead; an agent that needs
several ticks to stop; a late answer after logging; a crash between note and ledger; and
a missing ledger row.

## Phase `next_run`

Repository: sase-bob.

**Hold.** In intake, before a tag can join or replace a run, look at `logged_runs`. If
one is not settled, leave the tag where it is, write no warning row, and show "waiting
for `<agent>` to stop on `<machine>`" in dispatch status, scan and preview. The same
rule applies when an agent attaches itself with `#bob` or `sase bob claim`.

> [!decision] offline_owner = start_after_day A run that was logged more than 24 hours
> ago by another machine no longer holds the tag. The new bead says that the old run was
> never confirmed as stopped.

**Accept.** A new tag needs the old run linked on the line, as today, **or** logged and
settled. The refusal text then reads "keep its 🤖 link or log the run". This also works
on a machine that never saw the old run, and after a move, because Bob reports the runs
from the vault.

**Link.** Every follow-up run gets a `derives-from` link to the previous bead, also when
its link was still on the line. Ordinary dispatch writes none today. Use
`BeadDraft.derives_from`, and give the link a description that fits a new run. For a
bead of another project, skip the lookup in the new project's store. SASE's core accepts
such links.

**Quote.** Add a **Previous run** section to the bead with the outcome, summary, check
and evidence, quoted as data. Add one line to the rules that says what it is. Use a
prose field like the existing ones, so that it does not count when a retry recognizes
its own draft. Without section support, put it in the description as Requested changes
does.

**Privacy.** If the new bead may be public and the old run is not known to be public,
leave out the link and the quote, and launch anyway.

Tests: a tag added before and after settling; a next run on another machine, in another
project, and from private to public; research, then a plan, then a direct run, which
gives three beads and two links; a retry after a crash; and an older bob without
`logged_runs`.

## Phase `look`

Repository: bob-plugins.

- Copy the log kind into every plugin twin of the grammar: the drawer and requirement
  twins in Ledger Tools, Navigation Hotkeys, Block ID Prompt and the Task Status Cycler,
  and the anatomy model and marks. Search for `REOPEN LOG`. Use the vectors from
  `format`.
- **Header:** the same small header as the other logs, a line-drawn robot in their
  stroke style, and the count.
- **Entries:** muted rows with the usual log tick. The result word carries the tone, and
  the summary stays readable on one line. Detail lines are quieter than the entry.
- **Links stay links.** Live agent chips do not appear in the log, where they would say
  `⊘ dropped` beside `✓ Done`. The one exception is `◌ stopping`, shown until the run is
  settled.
- **The logged block** gets the quiet bracket mark. It has no machine pill, completion
  or launch affordance.
- **Folding** uses Obsidian's own folding. No custom container.
- With the plugins off and on a phone, it is still plain, readable Markdown.

Check it with a preview script like `scripts/preview-task-card-agent.cjs`: light, dark
and forced colors, wide and narrow, zero to three runs, a long summary, and six evidence
links. Look at every screenshot and fix what looks wrong.

## Phase `card`

Repository: bob-plugins. With `agents.run_log` off, both cards behave exactly as today.

| The run is                                           | `d` on the Agent Card                   | Asks first? |
| ---------------------------------------------------- | --------------------------------------- | ----------- |
| Returned or declined                                 | Log run                                 | No          |
| Failed                                               | Log run, "stops anything still running" | No          |
| Waiting for your answer after it started, or unknown | Stop and log                            | Yes         |
| Already dropped, but still on the task line          | Log run, if it ever started             | No          |
| Queued, held or waiting for launch approval          | Drop, as today                          | No          |
| Claimed, running or accepted, or the task is closed  | Not offered                             | –           |

> [!decision] log_label = drop The key reads **Drop** in every row. The confirmation
> still says what will stop.

- **Save the open note first.** The card's action code does not do that today, and an
  autosave could overwrite the new entry. Save every open editor of that note, wait for
  it, then call bob. If saving fails, do nothing and say so.
- **The confirmation** is one step inside the card. It names the run and its machine,
  and `esc` returns to the card.
- **Afterwards** the notice says what happened, for example "Logged. The recipe moved to
  the Agent Log" or "Logged. Your new recipe is unchanged". Fold the log, unless you had
  it open, and keep the cursor on the task.
- **Run again** (`n`) opens the composer as today. Its launch first calls
  `drop --log --keep-recipe` for each linked run, then writes the recipe and the tag. If
  logging fails, it does not launch and says why. Canceling the composer changes
  nothing.
- **After `d`,** `a` opens the composer, as it already does for a task without a link.
- **A tag that waits for a logged run** shows that in the Agent stage and in its
  tooltip, with the machine's name.
- **"Starts after".** Copy the `agent_logged` reason and its vectors, so that the wait
  chip says what bob says.
- **The card of a logged run** shows its real result and "Logged" with the time. It
  offers only **Open note** and **Close**.

Tests: every row with the switch on and off; a dirty editor; two panes on one note; a
bob that refuses, times out or is too old; `n` with a changed recipe; and keyboard and
screen reader labels.

## Phase `prove`

Repositories: sase-bob and bob-plugins, plus fixes where a test finds a defect.
Everything runs on throwaway vaults, bead stores and SASE state.

1. **Dispatch**, in sase-bob's `tests/e2e`, with a debug bob and the real sase sandbox:
   - Research, a build and a review on one task: three beads, two links, two entries. No
     earlier result appears in the task text of a later bead.
   - A failed run with an agent still alive. An early `#agent` waits, the agent stops,
     and only then does the next run launch.
   - A recipe edited after launch. The log has the old one, and the draft is untouched.
   - A crash after each write of `d` and of settling, then a repeat.
   - A next run on another machine, with the old machine offline and then back.
   - A next run in another project, and from private to public.
   - A logged task that moves to another note and then runs again.
2. **Obsidian**, as a new script next to `scripts/obsidian-task-card-agent-e2e.cjs`: `d`
   with unsaved text, folding, the composer after `d`, Run again, and the confirmation.
   Compare the vault files before and after.
3. The second part needs Obsidian and Xvfb. Athena has both, Apollo has neither. Run it
   on athena from a fresh temporary clone, and remove only that clone. If it cannot run,
   say so on the bead. Do not report it as passed.

## Phase `guide`

Repositories: bob-cli, bob-plugins and sase-bob.

- One short guide, "Run another agent on the same task", in bob-cli's docs: when to use
  Request changes, Run again and Log run; the three steps; what an entry keeps; what
  happens to a failed run; and what a waiting tag means. Link it from the agent, Task
  Card and dispatch pages.
- Say that the feature needs `agents.run_log`, how to turn it off again, and that
  existing logs stay readable when it is off.
- Read `sase/memory/public_research_links.md` in this project first. If the report is on
  the public research repository's `main` branch, add one sentence that links it as
  design background. Do not edit the research repository.

> [!decision] add_agent_log_term Add the entry `glossary:agent-log` to bob-cli's memory
> through `/sase_memory_write`, with the text below adjusted to what shipped. Then run
> `just docs-gen` there.
>
> **Agent Log**: The `🤖 **AGENT LOG**` section at the end of a task. It lists the
> task's earlier agent runs, newest first, one entry per run or swarm. An entry keeps
> the result, agent note link, summary, check, evidence, duration and the exact
> [[sase-block]] that ran. `d` on the Agent Card and Run again write it. The 🤖 link on
> the task line is the current run and is never in the log. A logged SASE block can't
> launch, and agents don't see the log in their task text. Not the [[work-log]], which
> records Bryan's own work.

> [!decision] record_log_decision Add the record `agent-log-keeps-earlier-runs` to
> bob-cli's decisions memory: one live recipe, any number of logged ones; the log and
> the agent note must name each other; and the next run waits for the owner's settled
> stamp. Mark `task-owned-sase-blocks` and `task-block-anatomy` as superseded in part,
> with a back-link, and change nothing else in them.

> [!decision] link_sase_block_term Add one sentence to bob-cli's `glossary:sase-block`:
> a logged block is history and does not count toward the one block that a task may own.

## Phase `turn_on`

Repository: chezmoi. This phase changes one setting, and only when every check passes.

1. For each machine in `agents.machines` (athena, apollo and mac), read-only over SSH:
   - `bob agents drop --help` lists `--log`, and `bob agents update --help` lists
     `--log-settled`.
   - The installed sase-bob contains the commits of `settle` and `next_run`.
   - `sase bob doctor` shows no error, and `bob_dispatch` has run recently.
   - `bead.cancel.stops_agents` is on.
   - The deployed plugins contain the `card` commit.
2. If a machine is behind, wait for its normal update with `/sase_monitor`. Do not
   install anything by hand. If a machine stays unreachable, leave the switch off and
   say which check is missing.
3. Set `agents.run_log: true` in `home/dot_config/bob/config.yml`, with a comment that
   says what it needs and how to turn it off. Follow that repository's rules to apply it
   on each machine, and run `sase bob doctor` again.

## Done when

- `d` on a returned run leaves one entry, no link on the line, and no old recipe on the
  task. A recipe that you had already changed stays.
- `d` on a failed run cancels its open bead and stops its agents.
- A new `#agent` never starts beside a run that is still stopping.
- The new bead derives from the old one and quotes its result. A private result never
  reaches a public bead.
- No agent sees the Agent Log in its task text.
- With the switch off, nothing changes for you.

The first real use needs Bryan, because agents may not press `d`.

## Landing

This epic delivers `dev-35`. Before closing this epic, the land agent records its
return, replacing `<plan-ref-or-URL>` with this plan's archived reference:

```bash
sase bead return dev-35 -o done \
  -s "d on an Agent Card now files the run in the task's Agent Log, stops leftovers, and lets the next #agent run start, linked to the old one" \
  -v "On the Mac, press d on a returned run's Agent Card, write a new recipe with a on the Task Card, and launch. The log keeps the old run, and the new bead derives from the old one." \
  -e <plan-ref-or-URL> \
  -e research:202612/obsidian_agent_log/obsidian_agent_log__final.md
```

If the Obsidian check did not run, or the switch is still off, use `-o partial` and say
so in the summary.

## Not in this epic

Parallel runs, several live recipes, `d` on a working run, logging the run that Request
changes replaces, undo, and entries for runs that ended before this ships and are no
longer on a task line.

Two of the report's open questions are settled here as it recommends: a logged run's
note becomes `dropped`, without a new state, and the saved recipe lives in the part of
the agent note that Bob manages.
