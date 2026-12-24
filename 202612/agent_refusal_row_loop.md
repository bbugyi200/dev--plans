---
tier: tale
title: Stop Bob from stacking up AGENT warning rows under a blocked task
goal:
  "A blocked #agent task shows exactly one warning row, however often tidy and dispatch
  run, and the copies already filed in Notes are removed by Bob itself."
size: medium
proposed_by: bbugyi200.athena.dev-25--1
proposed_with: codex/gpt-6.3-astra
bead: dev-25
create_time: 2026-12-24 08:22:52
status: wip
---

- **BEAD:**
  [dev-25](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-25/README.md)

# Stop Bob from stacking up `⚠️ AGENT:` rows under a blocked task

Work for task bead `dev-25`.

## What Bryan sees

A blocked `#agent` task collects the same line over and over in its Notes drawer:

```markdown
- [?] #task … #agent [dependsOn:: …] ^q-area-to-root
  - ⛓️ **DEPENDS ON:** …
  - [ ] A requirement
  - **Notes**
    - An authored note
    - ⚠️ AGENT: the task is blocked (dep) · unblock it, or remove the tag
    - ⚠️ AGENT: the task is blocked (dep) · unblock it, or remove the tag
    - … and so on, once per tidy
```

One row is correct. The copies are the bug.

## Cause

Two of Bob's own writers undo each other's work, on different machines.

1. sase-bob's intake (athena or apollo) runs `bob agents refuse`, which writes one row
   as a **direct child** of the task.
2. `bob task tidy` (from `bob tick` on the Mac, every 15 minutes) files the loose notes
   of a task that owns a requirement into its Notes drawer. The classifier has no role
   for Bob's warning rows, so the row counts as a loose note and is filed too.
3. `intent_digest` skips a refusal row only when its parent is a task. Under `**Notes**`
   the row becomes part of what the task asks for, so the digest changes.
4. Intake sees a new digest, settles the task again, and calls `bob agents refuse`. That
   looks only at direct children, finds no row, and writes another. Back to step 2.

`bob agents refuse --clear` cannot see the filed copies either, so they would stay after
the task is unblocked.

**Evidence.** In the vault's history each `bob task tidy` commit adds one filed copy and
the next athena commit adds one fresh row (`35e82b357`, then `57b8f99c3`). `bob.md` held
42 of these rows before Bryan cleaned it by hand. `sase_bob.md` has 27 filed copies
under `^bob-task-link-mirroring` and is still growing. In a scratch vault, three rounds
of refuse and tidy with the installed `bob` left 3 rows and 4 different digests, and
`--clear` removed none of them. Only tasks that own a requirement are affected.

The rule that was missed is in `decisions:task-block-anatomy`: a new managed row needs a
registry entry, shared vectors, and a mark before any writer emits it. The `⚠️ AGENT:`,
`⚠️ **GMAIL ROUTE:**`, and `⚠️ **KEEP ROUTE:**` rows never got one.

## The fix

Make Bob's warning rows a real row kind that tidy leaves alone. Then make the refusal
writer and the digest tolerate copies that were already filed, so the loop cannot start
again and the existing copies go away without a hand edit.

Either half stops the growth alone. Queued writes also require the sender and the
enrolled machine to agree on the digest (see Rollout).

## Part 1: bob-cli

Open `bob-cli` with `/sase_repo` and read its `AGENTS.md`. Read `sase/memory/docs.md`
through `/sase_memory_read` before editing docs.

### 1a. A `warning` role

- In `src/native/task_warning_row.rs`, define the three kinds (`agent`, `gmail-route`,
  `keep-route`) and one function that returns a line's kind when its list text **starts
  with** that marker. Make this the only list of markers; `task_todos::is_bob_warning`
  uses it.
- In `src/native/task_children.rs`, add `TaskChildKind::Warning(kind)`, checked right
  after the answer. `is_managed()` returns true for it.
- In `src/native/task_anatomy.rs`, add role `warning` with that kind, for **direct
  children only**. The same text deeper in a block stays a `note`, as with an answer.
- In `src/native/task_block_layout.rs`, treat it exactly like a Gmail wire: authored
  zone, pinned to its slot by `desired_order`, skipped by `layout_violations`, never a
  loose note. No zone is added or renumbered.

### 1b. Other readers of row kinds

| Place                                                          | Behavior for a warning row                                                                                                                                                              |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `task_split/plan.rs` (both matches)                            | Never offer a direct warning. A cursor split refuses as `split_managed_line`. Keep ordinary drawer entries splittable as for answer text.                                               |
| `task_merge/payload.rs`, `capture_complete/transfer_assist.rs` | Stays with the source task and is not counted as a note (follows from `is_managed`)                                                                                                     |
| `task_block_layout/writers.rs`                                 | Ctrl+] refuses a direct warning as `not_a_note`, and refuses a req that would become a direct warning or a filed copy. Keep ordinary deeper notes eligible as for answer text.          |
| `gcal/bullet_block.rs`                                         | Skipped with the other managed rows above an event's description                                                                                                                        |
| `vault_block_merge/outline.rs`                                 | Keep `Role::Plain`, so sync merges behave as today                                                                                                                                      |
| `highlights_ref/overwrite/book.rs` (book promotion)            | Becomes a note, as today                                                                                                                                                                |
| `task_recur/spawn.rs`                                          | Stays with the closed occurrence and is not counted as a kept note                                                                                                                      |
| `agents/requests.rs`, `requests/rows.rs`                       | Exclude direct warnings and filed copies from both `snapshot.notes` and `snapshot.rows`. Use the filed-copy test below for deeper notes in place of the blanket `is_refusal_row` guard. |
| `task_reqs.rs`                                                 | No change; the `RQ` vectors stay as they are                                                                                                                                            |

### 1c. Heal copies that were already filed

- Add one helper that identifies the owning task of a **filed copy**. Require a live
  leaf (`MarkdownIndex`'s `child_count == 0`) in the writer's form
  `- ⚠️ AGENT: <reason> · <fix>`, with both parts nonempty. Tidy only changes
  indentation. A marker alone in authored prose is insufficient for deletion. Its parent
  must be a recognized drawer with key `NOTES` directly under a task
  (`decisions:drawers-keep-their-names`).
- `intent_digest` skips direct refusals and filed copies belonging to **any** task in
  the block, just as `is_managed_refusal_row` handles nested tasks today. Cleaning a
  child must leave the parent's intent stable too. Keep `block_digest` sensitive to the
  edits.
- `refuse::show_row` deletes filed copies whenever it runs, for a set and for `--clear`.
  The set case still leaves exactly one direct row. This covers the queued path in
  `note_queue/dispatch.rs`, which calls the same function. Only edit rows owned by the
  target task. Keep filed indexes separate from direct indexes because
  `task_warning_row::edit_rows` replaces the first supplied row in place. Preserve the
  first direct slot or insert immediately under the task when only filed copies exist.
- `had_row` counts filed copies, so the report says `replaced` or `cleared` correctly.
- `refusal_rows` keeps meaning direct children, because `gkeep/stage.rs` reads the first
  one.
- Other drawers, notes, requirements and fenced examples stay untouched and retain their
  existing intent rules. Never remove a nested task's rows when editing its parent.
- Keep `snapshot_images` and `task_image_candidates` aligned with the filtered note
  positions. In `rows.rs`, explicitly skip filed lines. Dropping just their anatomy role
  would turn them into continuations.

The digest and the writer must use the same helper. If the writer deleted a line that
the digest counted, a live request would be held as `task changed`.

When the ledger's last digest included filed copies, as expected for
`^bob-task-link-mirroring`, the new digest resets the refused observation in
`ledger/store.py`. Once it settles, `intake.py` requests the row again if still blocked.
With an unchanged digest and reason, intake skips the write and cleanup waits for the
next set or clear.

### 1d. Tests and vectors

- **Regression test** in `tests/cli/`: a blocked `#agent` task with a requirement and a
  Notes drawer. Run refuse then `bob task tidy -a` three times. The note is
  byte-identical after the first refusal, tidy reports nothing to do, and
  `intent_digest` never changes.
- **Healing tests** in `refuse_tests.rs` cover a direct row plus filed copies and filed
  copies alone. Both become one direct row. `--clear` removes all of them. Verify
  `intent_digest` stays the same and `block_digest` changes with the bytes. A lookalike
  with children, a row in another drawer, and a fenced row are untouched. Cover a copy
  before the direct row, an authored marker without the separator, and a nested task
  whose cleanup preserves both intent digests.
- In `requests_tests.rs`, check both snapshot lists and the exported note position of an
  image following a filed copy. In `tests/cli/agents_queue.rs`, check set and clear from
  filed copies through the server's projected read and the enrolled machine's sync.
  Verify matching intent, no duplicate on replay, and that an actual intervening note
  edit still holds.
- **Shared vectors**, continuing the current numbering (`TA40`, `RL104`, `RW115` are the
  last):
  - `TA`: all three kinds as direct children, the same text deeper, and near misses such
    as `⚠️ Careful` and `⚠️ AGENT` without a colon.
  - `RL`: no violation and a `null` tidy for the block above with one direct row; tidy
    that files a real loose note while the warning stays put; the loose note home on a
    task with no requirement.
  - `RW`: the first-requirement scoop leaves the row. Check Ctrl+] on a direct warning,
    a deeper ordinary note, and a req that would turn into a managed row or a filed
    copy.
  - `task_recur/spawn_vectors.json`: a direct warning stays on the closed occurrence and
    contributes zero to `kept_notes` (`decisions:bob-owns-recurring-occurrence-spawn`).
- Unit tests for split, merge, and the event description window.
- Update the anatomy and requirements fixture READMEs with the new cases.

### 1e. Docs

- `docs/task-anatomy.md`: add the role to the table, the classification rules, the zone
  summary, the emoji rules, the geometry and ink tables, and the vector range.
- `docs/task-requirements.md` §3: warning rows are pinned and never filed, wherever
  Gmail wires are described that way.
- `docs/agents.md` and `agents/refuse_cli.rs`: cover filed copies in the refuse
  contract, `intent_digest` description and command help. Update the snapshot exclusions
  in `docs/agents.md` and `docs/reference/json-outputs.md` for all three warnings.
- `docs/task-split.md`, `docs/task-merge.md`, and the `bob task tidy` help text.
  Regenerate the CLI reference after Part 2 as described under Checks.

**Glossary.** This fix makes one line of bob-cli's memory false:
`sase/memory/glossary/note-bullet.md` lists every row that is not a note, and warning
rows are missing from it. A plan in this project cannot authorize an edit to bob-cli's
memory, so do not edit it. File a `memory` task bead for bob-cli through
`/sase_new_task` instead. The proposed change is to add Bob's warning rows to that
entry's exception list and to its list of marks.

Do not touch `Cargo.toml` versions or `CHANGELOG.md`
(`decisions:bob-cli-releases-ride-a-daily-train`). This is a `fix`, not a breaking
change.

## Part 2: bob-plugins

Open `gh:bobs-org/bob-plugins` with `/sase_repo`. Its JavaScript readers copy bob-cli's
classifier and vectors, so do this after Part 1. Without it, Ctrl+] in Obsidian would
still file the row when a task gets its first requirement. Edit `src/` fragments only,
then run `npm run build`.

- Copy the changed vectors and READMEs byte for byte into every plugin that carries
  them.
- `task-status-cycler`: update `196-task-block-layout-twin.js` and
  `198-task-reqs-writers-twin.js` as in 1a and 1b, then recopy them into
  `bob-navigation-hotkeys`. In `199b-open-line-plan.js`, have `openLineClassify`
  recognize the warning head as managed by child kind. Its zone is shared with loose
  notes, so checking the zone alone misses it.
- `bob-ledger-tools`:
  - `264-plugin-task-anatomy-model.js`: classify the role.
  - `264a-plugin-task-todos-model.js`: use the same marker list. It is missing
    `KEEP ROUTE` today.
  - `145c-task-recur-planner.js`: `taskRecurCountKept` uses its own classifier. Exclude
    the direct warning head from `kept_notes` to match Rust, preserving counts for real
    notes.
  - `264-plugin-task-anatomy-marks.js` and `styles.css`: draw a triangle with an
    exclamation mark (starting path `M8 2.6 14.2 13.2H1.8Z M8 6.6v3 M8 11.4v.1`) in
    place of the dot, and hide the `⚠️` at rest, as for every other managed row. Use the
    answer's ink (`--text-normal`, opacity 1), because the row asks Bryan to act.
    Include the forced-colors rule.
- Update the unit tests, the anatomy look test, and the plugin docs that list the marks.
- Bump the changed plugins' manifest versions the way recent commits do.

## Checks

- After the plugin manifest bumps, run `just docs-gen` in bob-cli with
  `BOB_DOCS_BOB_PLUGINS_DIR` set to the opened bob-plugins checkout. This also
  regenerates the version inventory in that checkout, which the docs gate checks.
- bob-cli: `sase tool run check`, through `/sase_monitor`.
- bob-plugins: `npm ci`, `npm test`, and `npm run docs:check`, with `BOB_CLI_DIR` set to
  the bob-cli checkout for the requirement and recurrence comparisons. Also `cmp` the
  two `task_anatomy` files in bob-cli's `tests/fixtures` against the ledger plugin's
  `scripts/fixtures` copies. `scripts/task-anatomy-vectors.cjs` searches only ancestor
  directories and can skip that comparison even with `BOB_CLI_DIR` set.
- Repeat the refuse and tidy rounds in a scratch vault with the built binary. Set
  `BOB_DIR` to the scratch vault and give it a local bare `origin`. Use a scratch
  `BOB_CONFIG_FILE` with `agents.writer` matching the test host and no `notes.servers`
  for this direct-write check.

## Rollout

- **Never write to Bryan's vault.** Verify the plugin deploy from the opened bob-plugins
  checkout with `bob plugins sync --no-pull --bob-dir <scratch-vault>` in a separate
  non-Git vault so the Git stamp ignore guard does not block the test. Set
  `BOB_CONFIG_FILE` to a scratch config listing the changed plugins in `plugins.sync`.
  Never pass `-F`. Leave live plugin sync to Bryan after landing.
- Do not install an unlanded `bob`. After landing, Bryan can run `just install` from
  updated bob-cli checkouts on the Mac, athena, and apollo. On the Mac verify the
  selected CI build includes the fix, since it can be an ancestor
  (`decisions:mac-bob-comes-from-ci-builds`).
- For queued dispatch (`decisions:servers-queue-note-writes`), let pending changes drain
  before switching versions. Update the enrolled machine before the sending servers and
  avoid dispatch during the switch. `agents/queued.rs` records the sender's intent
  digest and `note_queue/dispatch.rs` checks it before calling `show_row`. Mixed
  versions can hold a change on a task with filed copies. Check `bob vault-sync status`
  for pending or held changes. In direct mode the owner writes the cleanup itself. In
  queued mode it reaches the vault on the enrolled machine's next successful sync.
- From bob-cli,
  `scripts/dev/bob-host-currency --commit <sha> --plugin bob-ledger-tools=<marker>`
  checks the installed builds and plugin. Use a new identifier from the built `main.js`
  as the required marker.

## Finish the bead

1. Record the return with `sase bead return dev-25 -o done …`. In `-v`, point Bryan to
   the rollout order, `just install` and `bob plugins sync`. After intake settles and
   sync completes, check `^bob-task-link-mirroring` in `sase_bob.md` for one direct
   `⚠️ AGENT:` row if still blocked and tagged, and no copies in Notes.
2. Close it with `sase bead close dev-25 --note "<what you verified>"`.

If the bead changed in the meantime, read it before continuing.

## Not in this plan

- Whether a blocked task should show the row at all. One row is the documented behavior,
  and the task still launches by itself once it is unblocked.
- sase-bob. Its intake is correct once the digest stops changing.
- Gmail and Keep route rows still count toward `intent_digest`, as they do today.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                      | Why                                                     | Uses |
| -------- | ----------------------------- | ------------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.athena.dev-25 | prompt reference @plan:202612/agent_refusal_row_loop.md |    1 |
| read-by  | agent:dev-25--code            | Re-reading Part 2 before the plugin edits               |    2 |

<!-- sase:referenced-by:end -->
