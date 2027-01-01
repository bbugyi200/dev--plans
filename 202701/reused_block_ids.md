---
tier: tale
size: medium
title: Let a new task reuse the block ID of an archived one
goal:
  A new task that reuses the block ID of an archived or moved task starts its own agent,
  instead of being told that it already ran.
proposed_by: bbugyi200.athena.dev-5r--review
proposed_with: codex/gpt-6.3-astra
bead: dev-5r
create_time: 2027-01-01 09:43:43
status: wip
---

- **BEAD:**
  [dev-5r](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-5r/README.md)

<!-- sase:links:start -->

## Links

| Relation   | Artifact         | Why                         |
| ---------- | ---------------- | --------------------------- |
| implements | [bead:dev-5r][1] | approved plan for this task |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-5r/README.md

<!-- sase:links:end -->

# Let a new task reuse the block ID of an archived one

Bead: `dev-5r`. All code changes are in the `sase-bob` repo. Open it with
`sase repo open sase-bob -r "<why>"` and work only in the printed path.

## What went wrong

Bryan's guess is right. sase-bob keeps one ledger row per agent run, filed under the
task's address at that time, and never updates the address.

1. On Dec 26 the task `sase.md#^fix-athena-errors` ran as `sase-24x`.
2. On Dec 28 `bob task archive` moved that task to `done/sase_done.md` and pointed the
   agent note's `task:` at the new place. The ledger row kept the old address.
3. On Jan 1 a new task in `sase.md` got the same ID. Intake looked up that address,
   found the old run, saw no 🤖 link to it on the new line, and wrote "this request
   already ran".

This will happen again: 148 of the 201 rows in athena's ledger belong to tasks that have
left their address, so each of those IDs is a trap. Bob can also hand out a freed ID by
itself, because it only checks the note it writes to.

I reproduced four failures on today's code with the repo's simulated vault (`World` and
`ClaimHarness`). In each one an archived task's ID is used again:

| Case                                                       | Today                                                                                                                                     |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| The old run is over, and the new task is tagged            | The "already ran" row. This is the screenshot                                                                                             |
| The old agent is still at work, and the new task is tagged | No row and no agent: the tag silently joins the old run                                                                                   |
| `sase bob claim` on the new task                           | Old run over: `request_conflict`, and a drafted bead that derives from the old one is left behind. Old agent at work: `active_generation` |
| Another task links the new task, which never ran           | The bead names the old task's bead as the linked task's bead                                                                              |

## The fix

**When a task has left its address, its ledger rows go with it.** Then the address is
free. Some reads can come before intake sees the new tag, or on a task that is never
tagged. They need the same check.

Bob already has the proof. `bob task move`, `restore` and `archive` keep the 🤖 link on
the task's line and re-point the agent note's `task:`. So sase-bob asks Bob where the
run's task is, and only when an unlinked run is about to be matched to a line.

I tried the original steps 1 to 3 on a scratch copy, without claim's second call (after
anchoring), its dry run, or the `block_id_reused` result. That fixed the first three
cases. An old agent that was still at work also reached Review, and a Bob error that
passed was retried. The 841 existing intake, next-run, ledger, linked-task, claim,
cancel, logged-run and reaction tests still passed. Step 4 and the changes from review
are untried.

### 1. New module `src/bob_sase/run_home.py`

- `home_of(bob, run) -> AgentRequest | None`: where the run's task is now. Without a
  bead ID return `None`. Read the agent note (`show_agent(run.bead_id)`), then the task
  its `task:` names (`request_for_task`). Return that task only if all of this holds,
  else `None`:
  - As in `preclaim.note_for`, the note is a dispatch note, its stem and bead match
    `run.bead_id`, and its `request` is this run's request ID.
  - The task has a block ID.
  - The task's line links the run, or Bob reports the run in `logged_runs` with
    `entry: true`. A missing entry (`entry: false`) can hold a tag while a run stops,
    but proves no move.

  Compare Bob's resolved locators, since a wikilink can spell the same address
  differently. A Done or Cancelled task returned with `eligible: false` counts. A
  missing, ambiguous or damaged note, or a task lookup error in `preclaim.GONE_CODES`,
  `ambiguous_note` or `ambiguous_task`, gives `None`. Raise other Bob errors so the
  caller tries again later.

- `displaced(ledger, bob, line) -> tuple[Request, AgentRequest] | None`: the newest
  claimed run at `line.locator` (`Ledger.claimed_request`) and its real task, when that
  task has another locator. Return `None` before asking Bob anything if there is no such
  run, or if the line itself links or logs it. So a normal tag or re-tag costs no extra
  read. Keep `preclaim.prior_claim`'s checks for pending withdrawals and ambiguous older
  drops in intake and claim.
- `make_way(ledger, bob, line) -> bool`: move a displaced run's rows with
  `Ledger.move_requests`. Return `False` if they cannot move. That includes a line that
  still links or logs an earlier generation about to move. It could be a restored copy
  of the same task, and an older link cannot stand in for the latest one.

### 2. `Ledger.move_requests(run, home) -> bool` in `ledger/store.py`

In one write transaction, set `anchor`, `block_id` and `residence` of `run` and of every
earlier generation at its anchor to those of `home`. Change no other request fields.
Gates find their members by gate ID. Beads and launch grants check request identity and
generation. Keep all launch checks on the moved task, including its link, lane, machine,
route and visibility (`decisions:machine-owns-agent-request`).

- **Newer rows stay**, including the draft that today's failed `sase bob claim` leaves
  behind.
- **A redo moves with its predecessor.** A reserved or drafted redo (even on hold) can
  have no bead or no note yet. Only for such a `redo_change_id`, let `displaced` use the
  previous generation's proved home and move through the redo. An ambiguous or damaged
  note never counts as absent.
- Remove any `reserved` observations at the old address that point to the moved request
  IDs in the same transaction. Leave the new tag's own observation alone.
- **If `home` already has rows, change nothing and return `False`.** The task may have
  run at both addresses or the ledger may still have another task's history there.
  `(anchor, generation)` is unique. Bob suffixes IDs taken in the archive, so use the
  actual block ID Bob returned.

There is no schema change and no migration.

### 3. Call it where a line is matched to a run

- **Intake** (`Intake._decide`): call `make_way` right before `current_request`, for a
  line with a block ID. On `False`, write today's "already ran" row and stop. Never let
  the tag join. The method calls itself again after it anchors a line, so IDs that Bob
  hands out are covered. Add `show_agent` to the `IntakeBob` protocol.
- **A tag can come back before intake sees it gone.** A `reserved` observation skips
  `_decide` even when the text changes. In `_check_reserved`, check for displacement
  before cancellation or a hold. On proof or a temporary read error, forget that
  observation and observe the tag afresh. It must settle again before
  `Drafter._reclaim_joined` can bind anything to it.
- **A line without an ID** can match a live run's original intent. When
  `_restored_owner` finds its anchor gone, skip that owner only if the run is proved
  elsewhere and this line neither links nor logs it. Otherwise keep today's protection
  for a copy restored by sync.
- **Claim** (`_attach_with_lock`): do the check in both calls to
  `_inspect_ledger_state`, after the trip check and before looking up the current row,
  with the anchored locator and block ID the second time. Skip it without a ledger or
  block ID. On `False`, return a `conflict` with reason `block_id_reused` and a message
  that says to give the task another ID. Map Bob errors with `_bob_refusal_result`, as
  the other reads there do.
- **Resuming a claim.** `claimed_request` returns a `reserved` or `drafted` attachment
  even before it has a note. Only on the same caller's retry of an unbound attachment,
  check the predecessor found by `_prior_bead_for_generation` too. If displaced, move
  through that predecessor with the same conflict checks and recompute it before
  drafting or passing `--supersedes`. Keep the unbound attachment and its generation. An
  existing draft may still carry the old link and quote. Leave published beads alone.
- **Claim dry run:** its ledger is read-only. Let `_inspect_ledger_state` treat a
  displaced run as no current request, unless a newer row is there. Give the same
  `block_id_reused` conflicts as a real claim, including on retry. A dry run cannot
  predict a minted ID.
- Both paths should ignore a displaced run in `_keep_claimed_owner` and still refuse a
  worker or swarm already attached elsewhere.

### 4. Reads before the rows have moved

- In `LinkedTaskFinder._bead_of`, the ledger fallback must return no bead when the run
  is proved at another locator. Keep the fallback for a new draft with no note. Add
  `show_agent` to `LinkBob` and `ReactionBob` (reactions also builds a finder).
- Use the same read-only check in `preview_authors` and in `commands._live_request` and
  `_read_only_stored_digest`. A preview or mirror of the new task must not pick up the
  old run's authors, warning or digest. Keep these reads best effort.
- A redo can arrive before the new tag settles. In `Reactor._redo_check`, check that the
  line still links the run being redone before reserving or drafting from it. On a
  retry, also accept the redo's own link in case Bob finished the bind before a crash.
  Never send the new task's text to the old task's bead.
- In harvest, a successful read at the old anchor can now be a different task. When the
  line lacks the run's link, use its proved home for `_question_line`,
  `_closed_before_launch` and `_moved_before_launch` if available. Keep the existing
  missing-task handling. Live updates and cancellation already follow the agent note.

## What stays the same

- A re-tag of the **same** task without its link or log still gets the "already ran"
  row. That rule comes from bob-cli's `decisions:agent-log-keeps-earlier-runs`, and this
  plan keeps it.
- So does a new task whose namesake was **deleted** instead of archived. Nothing then
  tells the two apart. A new block ID or a logged run still clears it.
- `bob-cli`, `bob-plugins` and `sase` need no change. Reusing an archived ID is normal
  in Bob, and SASE identifies these beads by request (`bob:req:…`), not by block ID.
- Nothing needs repair. Bryan renamed the new task to `^fix-new-athena-errors`, and
  `sase-2av` picked it up.

## Tests

Use `World.running()`, `FakeVault.archive()` and `ClaimHarness`. `archive()` does not
re-point the agent note, so set `vault.claims[bead]["task"]` to the locator it returns.
Set the archived task's `closed` flag too. For a move of an open task, put it in another
live note and re-point the agent note.

- **`tests/test_next_run.py`**
  - Old run over, ID reused: no row, and the new task gets its own bead at generation 1.
    The bead has no `derives_from` and no `previous_run`. The old row sits at the
    archive.
  - Old agent still at work: the new task starts, and the old run still reaches Review.
    With live updates on, an edit to the new task never reaches the old bead
    (`decisions:task-text-stays-live-on-its-bead`).
  - Reuse the ID right after `World.gated()`, without a tick that sees the tag gone.
    Check that the old gate still launches only its own moved, open task and the new tag
    settles separately. Repeat with a busy read and check there is no wrong bind.
  - A new line without an ID, for which Bob mints the freed one. Include an identical
    twin of a live run proved elsewhere and retain the sync restore test.
  - A suffixed archive ID and a logged run with a real entry both work. An absent entry
    alone, a different request ID or bead, and an ambiguous read prove nothing.
  - The refusal stays when the agent note is missing, when its `task:` still names this
    line, when the named task neither links nor logs the run, when the new place has
    rows, and when the line here still links an earlier generation of the moved run.
  - A Bob error that can pass (`lock_busy`) on either read defers the tag, writes no
    row, and the next tick starts it.
  - Intake makes no `show` call for a normal re-tag with its link. Draft can still read
    the note to quote the previous run.
- **`tests/test_ledger.py`**: `move_requests` moves the run and older generations,
  leaves newer ones, and changes nothing when the target has rows. `previous`,
  `current_request` and `redo_chain` still agree afterwards. Reload by request ID and
  check that a grant for the original generation still matches only that request.
- **`tests/test_claim.py`**: old run over and old agent at work, each for real and as a
  dry run. Cover a minted ID, same-caller retry of a draft above the old run without
  passing the old stem to bind, and `block_id_reused` for both real and dry runs. A
  fresh claim gets no old link or quote. Dry runs and a tripped ledger leave all rows in
  place.
- **`tests/test_linked_tasks.py`**: a linked task that never ran shows no bead when its
  ID belonged to an archived one. Check preview and mirror before intake in
  `test_preview_area_check.py` and `test_mirror_tooling.py`.
- **`tests/test_reactions.py`**: reuse the address during an interrupted redo. Only the
  moved task gets the redo, once, with the right predecessor and text.
- **`tests/test_harvest.py`**: give the moved question's old address to an untagged task
  with the opposite answer state. Harvest still judges the moved question.

## Docs

In `docs/dispatch.md`:

- **The next run on a task:** a new task may reuse the ID of one that was archived or
  moved, what proves it, and the deleted-task exception.
- **Identity at intake**, **Claim**, and **Identity and generations:** rows follow their
  task when its old address is needed, and `anchor` is where the task was last found.

Update the module docstrings of `intake.py` and `ledger/__init__.py` where they say that
a live generation owns its anchor.

## Finish

1. Run `sase tool run check` in the `sase-bob` checkout (lint, types and all tests).
2. Commit as `fix(dispatch): let a new task reuse an archived task's block ID`.
3. Record the return, then close the bead:

   ```bash
   sase bead return dev-5r -o done \
     -s 'A new task can reuse the block ID of an archived or moved task and its agent starts' \
     -v 'Give a new #agent task the block ID of an archived task that ran: its agent starts, with no "already ran" row' \
     -e <commit SHA>
   sase bead close dev-5r --note "<what you verified>"
   ```

Never edit vault files or the live ledger. `sase-bob` runs from its primary checkout on
each machine, so the fix takes effect there after that checkout updates. Do not run a
global install.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                      | Why                                               | Uses |
| -------- | ----------------------------- | ------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.athena.dev-5r | prompt reference @plan:202701/reused_block_ids.md |    1 |
| read-by  | agent:dev-5r--code            | Check harvest scope against the plan              |    2 |

<!-- sase:referenced-by:end -->
