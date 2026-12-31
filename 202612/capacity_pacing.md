---
tier: epic
title: "Capacity pacing: let Bob pick the machine with %sase:auto"
goal: "Typing %o:a or %sa in the capture panel writes %sase:auto, Bob saves the task to
  the machine with the most free capacity under its real name, and Bryan can turn this
  off or keep one machine out of it.

  "
research:
  - ref: research:202612/capacity_pacing_auto_machine/capacity_pacing_auto_machine__final.md
    why:
      Sets the picking rule (room first, then percentage free, queue only when all are
      full), the choice at save time, the additive fill edit, and the requirement
      changes.
decisions:
  menu_row:
    ask: Should `auto` be listed as the last row of the MACHINE menu?
    default: true
    why: Completion should list every word it accepts
    answer: true
  single_machine:
    ask:
      Should the shortcuts write `auto` even when only one machine allows automatic
      work?
    default: true
    why: One rule to remember, and the machine it picks is still the right one
    answer: true
  glossary_term:
    ask: Add a Capacity Pacing entry to bob-cli's glossary memory?
    default: true
    why: 'The task asks: "Add an excellent new glossary term for "capacity pacing"."'
    answer: true
  pacing_record:
    ask:
      Add a bob-cli decision record for pacing and mark capacity-glance-shows-room
      partly superseded?
    default: false
    why:
      Not requested. Without it, "Room informs and never decides" is no longer true of
      auto
    answer: true
phases:
  - id: picker
    title: Config keys, the picker, and the auto line in bob agents capacity
    depends_on: []
    size: medium
    description:
      "picker: add both capacity_pacing keys to bob-cli, reserve the name auto, write
      the one picking function, and show its answer in bob agents capacity."
  - id: resolve
    title: Accept %sase:auto and save a real machine name
    depends_on:
      - picker
    size: medium
    description:
      "resolve: teach bob-cli's capture grammar the word auto, turn it into a real
      machine once per capture, and report the pick in previews and results."
  - id: expand
    title: Offer auto from %o:a, %sa, and the MACHINE menu
    depends_on:
      - resolve
    size: medium
    description:
      "expand: add the optional fill edit to bob-cli's %o:a lead and %sa rewrite, list
      auto last in the MACHINE menu, and prove the typing lanes stay fast."
  - id: mac
    title: Bob Mac Capture applies auto and takes it back with Backspace
    depends_on:
      - expand
    size: medium
    description:
      "mac: apply Bob's fill edit as its own undo step, make the first Backspace remove
      it and open the machine menu, and finish the preview line with Bob's words."
  - id: turn-on
    title: Turn it on in chezmoi and write down the term
    depends_on:
      - mac
    size: small
    description:
      "turn-on: enable pacing and exclude hypnos in the chezmoi Bob config, add the
      approved glossary and decision records to bob-cli, and check the live result."
proposed_by: bbugyi200.athena.dev-55.plan
proposed_with: claude/opus
parent_bead: dev-55
decided_by: reviewer
decided_via: tui
create_time: 2026-12-31 17:09:00
status: wip
---

- **PROMPT:**
  [prompts/202612/capacity_pacing.md](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202612/capacity_pacing.md)

# Plan: Capacity pacing with `%sase:auto`

## What Bryan gets

- Type `%o:a` or `%sa` in the capture panel and it becomes `%sase:auto `. The preview
  says `runs on ● apollo · auto · 40% free` before anything is saved.
- Saving writes `sase @apollo`. No note ever contains `@auto`, so SASE, `sase-bob`, and
  the Obsidian plugins need no change.
- Backspace takes back `auto` and opens the machine menu. A second Backspace does what
  the first one does today.
- One switch turns it on. One line on a machine's row keeps that machine out, though it
  can still be named by hand. `hypnos` gets that line.

This plan follows the report named in `research:`. It was written after launch, so Bryan
has not reviewed it.

## Changes to the original requirements

From the report:

| Asked for                  | Planned                                                                   | Why                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Highest percentage free    | The same, among machines with room for one more agent                     | 0.75 free of 2 beats 1 free of 4 on percentage, but only the second can start an agent                               |
| Consider the queue         | Only when every machine is full                                           | Queued agents are often held by their own lower limits while units sit free, and SASE starts a later agent that fits |
| Backspace deletes `auto`   | It deletes `auto` and the space Bob added                                 | Otherwise a stray space follows the caret                                                                            |
| `%sa` always writes `auto` | Not on a task that already has a recipe, or before Bob has reported on it | It would move that task to another machine without asking                                                            |
| Turn it off                | A typed `%sase:auto` then refuses and names the setting                   | "Unknown machine" would not explain it                                                                               |
| _(new)_                    | `auto` cannot be a machine's name or one of its `hosts`                   | The word would be ambiguous                                                                                          |
| _(new)_                    | Being offline never blocks a capture                                      | It uses the default machine and says so                                                                              |

Found in the code while planning, and not in the report:

| Finding                                                                                                                                   | Planned                                                                                      |
| ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| After `%o:a`, the Mac app swallows the letters `gent`. With the caret now in recipe text, `get the logs` would lose its first two letters | Letters type normally. Only a complete `gent` directly after `auto ` is removed (see `mac`)  |
| Escape on the added `%sase:` line removes it today                                                                                        | It still removes the whole line in one press, `auto` included                                |
| `bob capture` can plan a draft more than once in one run                                                                                  | The pick is made once per run and reused, so every pass names the same machine               |
| A preview may not use the network, but a save may                                                                                         | With no usable reading, the preview says Bob checks again on save instead of claiming a pick |
| Installed `bob` builds ignore unknown keys under `agents` and in a machine's row                                                          | Applying the config early is harmless. It still goes last, so the feature appears complete   |

## Rules every phase follows

**Repositories.** The code lives outside this project. Open each repository with
`/sase_repo` and use only the path it prints:

| Repository      | Open with                                    | Phases                           |
| --------------- | -------------------------------------------- | -------------------------------- |
| bob-cli         | `sase repo open bob-cli`                     | picker, resolve, expand, turn-on |
| Bob Mac Capture | `sase repo open gh:bobs-org/bob-mac-capture` | mac                              |
| chezmoi         | `sase repo open chezmoi`                     | turn-on                          |

Run the `sase memory read -p … AGENTS.md` command each open prints before touching
files. In bob-cli also read `cli_rules.md`, `docs.md`, and `compiling_bob.md`.

**The vault is off limits.** Never write to Bryan's Bob vault. Test in throwaway vaults
with `BOB_DIR`, `BOB_CONFIG_FILE`, `XDG_STATE_HOME`, and `BOB_NOW`, and stub gateways
with `BOB_AGENTS_CURL`. Against the real vault, use `--dry-run` only.

**bob-cli checks.** `sase tool run check` and `just docs-check`, through `/sase_monitor`
when long. Never edit `Cargo.toml` versions or `CHANGELOG.md`. Do not compile on
`hypnos`. This work only adds to the CLI and JSON contracts, so commits use a plain
`feat(...)` with no `!`.

**Governing decisions.** `decisions:mac-capture-is-a-thin-client` (Bob writes every word
and offset), `decisions:capture-keystrokes-have-latency-budgets`,
`decisions:bob-reads-capacity-from-the-gateway`, `decisions:machine-owns-agent-request`,
`decisions:machine-is-known-by-its-row`, `decisions:capture-edits-sase-blocks`, and
`decisions:capacity-glance-shows-room`. This plan departs from only one of them: clause
3 of the last, "Room informs and never decides", and only for `%sase:auto`.

**Memory edits.** `glossary_term` and `pacing_record` are bob-cli memory notes. A memory
decision can only name notes in this project, so they are plain toggles here, as in
earlier plans for bob-cli. A yes approves that edit and nothing else, and the host may
still warn `memory_change_uncovered`, which blocks nothing. No other memory note may
change.

**Discovered work.** Record it as a `PROPOSED FOLLOW-UP:` note on your own phase bead.

## Phase `picker`: config and one picking function (bob-cli)

### Config

```yaml
agents:
  capacity_pacing: true # off when missing
  machines:
    - name: hypnos
      capacity_pacing: false # never picked by %sase:auto; it can still be named
```

In `src/native/config/agents.rs`:

- Add the top-level switch to `AgentsConfig`. Keep a malformed value (such as `on`,
  which is a string here) as an "invalid" state with a message that names the key and
  file, the way `WriterPin` does. Pacing is then off, `%sase:auto` refuses with that
  message, and nothing else that reads the `agents:` block breaks.
- Add the row flag to `AgentMachine`, true when missing. A malformed value makes the
  list `MachinesPin::Invalid`, like every other row field.
- Reject `auto` as a `name` or in `hosts`, in any case, with a message saying it is
  reserved.
- `load_agents_block`, the fast per-keystroke reader, must see both keys.

### The picker

Add `src/native/agents/capacity/pick.rs`: a pure function over the config, one capacity
cache document, the current time, and the units already promised to each machine by
earlier tasks in the same draft. Everything that shows or saves a pick calls it.

1. **Usable machines.** The row allows pacing, its reading is live (`project_machine`,
   under three minutes old), its last check did not fail (`last_error` is empty), it is
   not `blocked`, and its limit is above zero.
2. **Any with room?** Subtract promised units from `free` and `room`. Among machines
   whose `room` is still at least 1, take the highest `free / limit`. Compare the raw
   ratio, not the rounded `fill`.
3. **None with room?** Take the lowest `(used + promised + queued) / limit`.
4. **None usable?** Take the default machine (`agents.writer`), or the first allowed
   machine in config order when the default is excluded or unset.
5. **Ties** go to the default machine, then config order.

It returns the machine's row, a reason (`room`, `queue`, `unchecked`), and Bob's words:

| Case                            | Words                               |
| ------------------------------- | ----------------------------------- |
| Room                            | `auto · 40% free`                   |
| Every machine full              | `auto · all full, shortest line`    |
| No usable reading, in a preview | `auto · checks again when you save` |
| No usable reading, on save      | `auto · couldn't check capacity`    |

Pacing that is off, and pacing with every machine excluded, are separate typed refusals
that name the setting to change.

### `bob agents capacity`

With pacing on, the text output ends with `auto → apollo · 40% free`, and each excluded
row ends with a dim `not automatic`. JSON keeps `schema_version: 1` and gains an
optional top-level `auto` object (`machine`, `reason`, `summary`). With pacing off, both
outputs stay byte-identical to today's.

### Docs and tests

Add a "Capacity pacing" section to `docs/agents.md` beside Capacity, with the rule and
the worked example below. Update the `agents` list in `docs/reference/configuration.md`.
In the new section, link the design study by its public URL, in a sentence and never as
a `research:` reference:
`https://github.com/bugyi-life/dev--research/blob/main/202612/capacity_pacing_auto_machine/capacity_pacing_auto_machine__final.md`.

Unit tests cover this example, plus ties, a stale reading, a failed last check,
`blocked`, fractional free units (0.75 of 2 against 1 of 4), all full, all excluded, an
excluded default, promised units changing the winner, and both malformed keys.

| Machine |    Free | Percentage | Queued | Result   |
| ------- | ------: | ---------: | -----: | -------- |
| athena  | 7 of 32 |        22% |      7 | second   |
| apollo  | 8 of 20 |        40% |      3 | picked   |
| hypnos  |  4 of 4 |       100% |      0 | excluded |

## Phase `resolve`: `%sase:auto` becomes a real machine (bob-cli)

### Grammar

- Accept `auto`, in any ASCII case, where a machine name goes: `%sase:auto`, with or
  without recipe text after it, and a draft's ` ```sase @auto ` fence, because
  Shift-Return turns the first into the second. The place is `resolve_set_machine` in
  `src/native/capture_language/sase_block.rs`.
- Represent it with a type, not the string `"auto"`: replace
  `SaseBlockSet.machine: Option<String>` with an enum for unnamed, named, and auto. The
  compiler then finds every reader, and code that writes a fence can only receive a real
  name. Checks for "a machine was named" treat auto as named, so `%sase:auto` alone is a
  complete recipe line, as `%sase:apollo` is.
- With pacing off or every machine excluded, report an error with its own code (for
  example `capacity_pacing_off`) that names the setting.
- `capture-parse` keeps reporting a `sase_machine` span over the word, with no `hue`.
- Raise `GRAMMAR_REVISION` from 68 to 69, or to the next free number, with its history
  comment.

### Choosing

In `plan_capture_batch_once` (`src/native/capture/plan.rs`), turn each `auto` into a
named machine right after parsing, in draft order, so all later planning and writing
code sees an ordinary name.

- **One snapshot per run.** Load the capacity reading once and keep it in the capture
  `RequestScope`, because `plan_capture_batch_inner` and the pull-in path can plan
  twice.
- **Several tasks in one draft.** Each earlier item that adds `#agent` promises 1 unit
  to its machine: picked, named, or the default when it names none.
- **Previews** (`--dry-run`) read only the cache file. No network, no lock, no
  subprocess.
- **Saves** use the cache too. Only when no allowed machine has a usable reading do they
  call `collect_capacity` once, without `refresh`. That is bounded at about five seconds
  by the existing two-second fetch and three-second lock wait. Planning holds no vault
  lock, and it must stay that way.
- If that fails too, save to the fallback machine and add a capture warning such as
  `couldn't check capacity, so this runs on athena, the default machine`.
- `agent_needs.rs` compares recipes between passes. It must compare the word `auto`, not
  the pick.

Existing tasks work the same way: `@route+id %sase:auto` picks again and keeps the
stored recipe text. Without `%sase:auto`, nothing ever moves a saved task.

### Reporting

Each item keeps `machine` (the real name) and gains an optional `machine_pick` with
`source: "auto"`, `reason`, `hue`, and `summary` (Bob's words). Bob's human output shows
the same line. Update `docs/capture.md` (SASE recipes),
`docs/reference/capture-syntax.md`, `json-capture.md`, `json-outputs.md`,
`compatibility.md`, and the grammar paragraph in the `bob capture` help.

### Tests

In `tests/cli/capture/sase_blocks.rs` and the parser tests: the written fence is
`sase @apollo`; no output file ever contains `@auto`; preview and save agree on one
cache; a two-task draft spreads out when the first task changes the winner; an offline
save succeeds with the warning; a dry run with a failing `BOB_AGENTS_CURL` stub never
calls it; a second planning pass keeps the pick; the fence form works; pacing off
refuses. Every existing capture test passes unchanged with pacing off.

## Phase `expand`: the shortcuts and the menu (bob-cli)

### The `fill` edit

Keep today's edits exactly as they are and add one optional object:
`auto_apply.lead.fill` for `%o:a`, and a top-level `fill` in the `capture-rewrite` reply
for `%sa`.

```json
"fill": { "insert_at": 26, "text": "auto ", "cursor_after": 31 }
```

- Offsets are UTF-8 bytes into the draft with the earlier edit applied. The caret must
  be at `insert_at`.
- If a separator space already follows the colon, `text` is `auto` and `cursor_after`
  lands after that space, so Backspace never removes a space the user typed.
- On an existing task, `fill` for `%sa` carries
  `requires: {"existing_sase_block":"absent"}`, the condition `%o:a`'s lead already
  uses. The lead's own `requires` covers its `fill`.
- Send `fill` only when pacing is on, at least one machine allows it, and the MACHINE
  menu would open there. Otherwise the replies are byte-identical to today's.
- Released Mac apps ignore the key and open the menu. The Mac app accepts a lead only if
  it ends in `%sase:`, which is why `auto` must not go into the lead itself.

> [!decision] single_machine = no Send `fill` only when at least two machines allow
> pacing.

Typing `%sase:` in full still opens the menu, and so does picking the **SASE recipe**
row, because both mean "I want to choose".

### The MACHINE menu

> [!decision] menu_row Add `auto` as the last row. Its detail names the current answer,
> such as `picks apollo · 40% free`. It has no `hue` and no `accelerator`, takes no part
> in letter assignment, and is never expanded from a prefix, so no real machine loses a
> letter. Return on the untouched menu still picks the default machine. Shell completion
> lists `%sase:auto` too.

> [!decision] menu_row = no Leave the menu's rows alone. `auto` still works when typed
> or filled.

Either way, an excluded machine's detail ends in `not automatic` while pacing is on, and
a fully typed `auto` counts as complete, so Return submits.

### Speed

`decisions:capture-keystrokes-have-latency-budgets` requires numbers. Add a preview lane
and a parse lane for `Fix sink %o:agent %sase:auto` to `scripts/dev/bench_capture`.
Compare them and `complete-tag-chain`, `complete-machine-menu`, and
`rewrite-sase-shortcut` before and after with pacing on. Record the results in
`docs/develop/capture-performance.md`. A lane more than 20% slower blocks landing.

### Tests and docs

Test `fill` for `%o:a`, `%sa`, `- %sa`, CRLF drafts, an existing trailing space, an
existing task, pacing off, one configured machine, and all machines excluded. Check that
`athena`/`apollo`/`hypnos` keep today's letters. Update the machine-menu sections of
`docs/capture.md` and `docs/reference/json-capture.md`.

## Phase `mac`: the capture panel (Bob Mac Capture)

| Key        | After `%o:a`                                           | After `%sa`                          |
| ---------- | ------------------------------------------------------ | ------------------------------------ |
| expands to | `%sase:auto ▏`                                         | `%sase:auto ▏`                       |
| Backspace  | `%sase:▏` and the machine menu                         | `%sase:▏` and the machine menu       |
| Backspace  | recipe line gone, `%o:agent` stays                     | the original `%sa`                   |
| ⌘Z         | takes back the same steps, one at a time               | the same                             |
| Escape     | recipe line gone in one press, as today                | closes the panel and keeps the draft |
| one Space  | absorbed, because it is already there                  | absorbed                             |
| Return     | swallowed within the existing 0.35 s grace, then saves | saves                                |

### How

- Decode `fill` leniently, as `lead` is decoded: malformed data means "no fill". Check
  its offsets against the draft before using it, in `CaptureExpansionLeadPlan` and
  `SaseDirectiveExpansion`.
- **`%o:a`:** in `landExpansionLead`, apply `fill` right after the lead, as its own
  native edit and undo group. This also covers the lead that waits for an existing
  task's preview. After the fill, schedule a normal analysis without opening the menu.
- **`%sa`:** apply `fill` after Bob's rewrite only if it has no `requires`, or if
  `saseStoredRecipe` is `.absent`. For `.present` and `.unknown`, open the menu as
  today, and never add `auto` later while Bryan may be choosing.
- **First Backspace:** remove exactly `fill.text`. The draft and caret are then what
  today's app would show, so continue on the existing path: request the menu with
  `awaitSaseMachineMenu`, and let the existing Backspace steps handle the next press. A
  fill that was taken back never returns by itself.
- **Letters after `%o:a`:** stop absorbing the rest of the tag (`gent`) once the fill
  lands. Let letters type, and only when `gent` is complete directly after `auto `
  remove those four in one edit, the way `SaseDirectiveExpansion` handles `se:`.
  `get the logs` must keep every letter.
- **Finishing `%sa` by hand:** `se:` removes `auto ` and opens the menu, because typing
  the colon means "I want to choose". `se!` still becomes `%sase!`.
- **Undo groups:** close the group between the edits but not after the last one. An
  empty group eats the next ⌘Z.
- **Preview line:** after `runs on ● apollo`, add `·` and `machine_pick.summary` in the
  secondary color, and take the dot's color from `machine_pick.hue`. Read it all to
  VoiceOver. After saving, wherever the panel names what was saved, use the machine Bob
  reports.
- **Menu rows:** the `auto` row has no hue, so check that its neutral dot and long
  detail look right in light and dark.

### Tests, docs, and landing

Record fixtures from a real build of the landed bob-cli with a script like
`Scripts/generate-sase-machine-fixtures.sh`. Extend `SaseMachineHostedTests`,
`SaseShortcutHostedTests`, `SaseRecipeLineHostedTests`, and `CaptureTaskTagHostedTests`
to cover every cell of the table, a reply without `fill`, a malformed `fill`, both
stored-recipe states, and Return pressed before Bob answers. Update
`docs/sase-recipes.md`, including the sentence saying the **SASE recipe** row does what
`%sa` does, and `docs/keyboard.md`.

Run `just portable-check` and `just docs-check` on Linux. Run `Scripts/macos-ci-check`
before landing and `Scripts/macos-ci-check --landed` after the push, both through
`/sase_monitor`. Never build on `hypnos`. Do not close the phase while its macOS
**Build** is unverified.

## Phase `turn-on`: config, words, and a live check

### chezmoi

In `home/dot_config/bob/config.yml`, set `agents.capacity_pacing: true` and add
`capacity_pacing: false` to the `hypnos` row. Give each a short comment in the file's
style, and mention `%sase:auto` in the comment above `machines`. Run the repository's
checks for what changed. After the commit lands, run `chezmoi update -a --force` here,
as its `AGENTS.md` requires. If it can only land after your turn, say in the phase's
closing note that this command is still owed.

### Glossary

> [!decision] glossary_term Use `/sase_memory_write`, add
> `sase/memory/glossary/capacity-pacing.md` in bob-cli in the style of `machine.md`, run
> `sase memory init` there, then `just docs-gen` for the public glossary page.

Start from this text, and correct anything the landed code does differently:

> **Capacity Pacing** (_auto machine, `%sase:auto`_)
>
> Letting Bob choose a new task's [[machine]] by how much of each machine is free.
>
> In [[capture]], `%sase:auto` compares the machines that allow automatic work. Among
> those with room for one more agent, Bob picks the one with the highest percentage of
> its capacity free. If all are full, it picks the shortest line for the machine's size.
> If it can't check any of them, it uses the default machine and says so. Bob then
> writes the machine's name into the [[sase-block]] (`sase @<machine>`). It chooses
> once, when the capture is saved, and the task never moves by itself.
>
> `agents.capacity_pacing` turns it on. `capacity_pacing: false` on a machine's row
> keeps that machine out, though you can still name it.
>
> Not SASE's usage pacing, which picks a _model_ from spare weekly allowance. Not a
> queue: SASE still decides when the agent starts.

### Decision record

> [!decision] pacing_record Add
> `sase/memory/decisions/capacity-pacing-picks-at-capture.md` in the web's usual shape.
> It says: Bob picks once at save time and writes a real name; room comes before
> percentage; the queue counts only when all are full; it falls back visibly. Give the
> rejected alternatives and cite the landed commits and this plan. Mark
> `capacity-glance-shows-room` as superseded in part by it, with a back-link limited to
> clause 3 and `%sase:auto`.

> [!decision] pacing_record = no Leave both records alone. Clause 3, "Room informs and
> never decides", then stays on the books as written although `%sase:auto` no longer
> follows it.

This one defaults to no only because the original request did not ask for it. Turning it
on is recommended.

### Live check

With a build of the landed bob-cli and the new config, on this host:

1. `bob agents capacity` ends with an `auto →` line, and `hypnos` says `not automatic`.
2. `bob capture --dry-run -f json 'Pacing check %o:agent %sase:auto'` names the same
   machine and has a `machine_pick`.
3. The same command with a copy of the config that has pacing off refuses and names the
   setting.

Note on the phase bead which `bob` and Bob Mac Capture versions `hypnos` has, read over
SSH without changing anything, so Bryan knows whether he still has to update them.

## Settled without asking

- **A draft without `#agent` still gets a machine when it is saved.** Keeping `@auto`
  until the task is tagged would mean teaching every tool that reads recipes a new word.
  That is a different plan, so ask for it as feedback if it matters.
  `@route+id %sase:auto` picks again.
- **Every machine excluded:** the shortcuts behave as they do today, and a typed
  `%sase:auto` refuses and names the setting.

## Not in this plan

These are possible follow-ups, not work for any phase:

1. SASE reports low disk space in its empty `warnings` list, and Bob skips that machine.
2. The Obsidian Task Card offers Auto.
3. Bob remembers what it sent in the last minute or two, if quick captures pile onto one
   machine.
4. `#@auto` in Google Keep notes. Until then it is refused as an unknown machine.

## Landing the epic

The land agent checks the combined result:

- With apollo freer, `Fix it %o:agent %sase:auto` saves as `sase @apollo`. No test vault
  contains `@auto`.
- `hypnos` is never picked, even when it is idle and both servers are full or offline.
- An offline save succeeds and says it used the default machine.
- `%sa` on a task with a recipe never changes its machine.
- With pacing off, capture behaves exactly as before.
- Every key in the `mac` table has a passing test in a verified macOS CI run.
- The capture bench shows no typing lane more than 20% slower.

**Before closing the epic**, record the return on the sponsoring bead, `dev-55`. Closing
the epic does not do that.

```bash
sase bead return dev-55 -o done \
  -s "<one line, at most 160 characters>" \
  -v "<one line, at most 240 characters: how Bryan checks it>" \
  -e <this plan's ref or URL> \
  -e research:202612/capacity_pacing_auto_machine/capacity_pacing_auto_machine__final.md
```

A good `-v`: update `bob` and Bob Mac Capture on the Mac, type `Test %o:a`, and check
that the line reads `%sase:auto`, the preview names a machine, and Backspace opens the
menu.
