---
tier: tale
size: medium
title: Let an edited or untagged Bob task start over before its agent is linked
goal:
  "A Bob task whose sase block or #agent tag changes before its agent is linked starts
  over with the current recipe, and any hold that still stops it shows on the task."
proposed_by: bbugyi200.athena.dev-2x--review
proposed_with: codex/gpt-6.3-astra
bead: dev-2x
create_time: 2026-12-27 19:44:35
status: wip
---

- **BEAD:**
  [dev-2x](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2x/README.md)

# Let an edited or untagged Bob task start over before its agent is linked

Delivers task bead `dev-2x`. Diagnosis:
`research:202612/sase_bob_agent_tag_edit_race.md` (bead `dev-2w`).

## Problem

The dispatcher reserves a tagged task, drafts its bead, and then claims it, which puts
the 🤖 link on the task. If the `sase` block changes or the tag comes off between the
reservation and the claim, the request is held as `task changed`. That hold is a dead
end:

- **Nothing releases it.** Tagging again joins the held request. Undoing the edit does
  not help either.
- **Nothing shows it.** There is no agent note yet and no `⚠️ AGENT:` row.
- **It can run twice.** After 24 hours the old bead goes to triage, where an approval
  starts the old recipe with no link to the task.

I replayed this on sase-bob `9359263` with its own test fakes, live updates on:

| Before the claim, Bryan                                                    | Today                                                                     |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| edits the block, tag kept                                                  | held `task changed`, bead left open, no row                               |
| removes the tag, then tags again                                           | the same                                                                  |
| checks the task off (or cancels it), then reopens it with the tag still on | dropped, then `this request already ran · keep its 🤖 link and tag again` |

The last row is a second dead end that the fix must also remove. That request never ran
and has no link to keep. Without this, withdrawing a request would only swap one trap
for the other.

## Approach

**Until the claim, the task decides.** Extend what `Drafter._claim` does for `#for` runs
whose tag went away to ordinary intake. The boundary is the link on the task. Bob can
write the agent note before the link, and both can land before the ledger catches up.
Recover those writes before deciding whether to withdraw.

| Seen before the claim                                                 | New result                                                      |
| --------------------------------------------------------------------- | --------------------------------------------------------------- |
| block or tag kind changed, tag still on                               | withdraw; the task settles again and starts with the new recipe |
| tag removed, or the task is gone                                      | withdraw; a later tag starts normally                           |
| task done                                                             | withdraw as `task closed`                                       |
| only the text changed, live updates on                                | unchanged: the bead gets the new text                           |
| the task is the same, but its route, exposure, or bead no longer fits | still held, now with a row on the task                          |

On withdrawal the request becomes `dropped`, its unused bead closes as canceled and a
remaining tag settles again. Use the usual two sightings with a whole vault sync between
them (the existing time fallback applies when Bob cannot report sync).

**Why this cannot loop.** The next generation records the current `intent_digest`.
Anchors, agent links and refusal rows do not change it. An unchanged task stays held on
a route or exposure change. Step 4 bounds the one timed retry across generations.

Governing decisions (bob-cli's web): `decisions:agents-wait-on-their-tag` (the tag alone
holds the request, and removing it cancels),
`decisions:task-text-stays-live-on-its-bead` (text goes to the bead, recipes do not),
and `decisions:machine-owns-agent-request` (only the owner writes). SASE's
`decisions:run-links-to-its-bead` and `decisions:canceled-bead-stops-agents` also apply.
Cancel only the unused run bead. The bead named by `#for` stays open.

## Where

All changes are in **sase-bob**: `sase repo open sase-bob -r "<why>"`, then work in the
printed path. Never edit Bryan's vault files. bob-cli and sase were checked and need no
change. Bob's `intent_digest` already covers the block. Reuse SASE's bead close.

## Steps

### 1. Ledger: withdraw in one transaction (`src/bob_sase/ledger/`)

- `rows.py`, two `Request` properties:
  - `awaits_claim` selects ordinary intake only (`claim_source == "intake"`, no
    `redo_change_id`), in `reserved`, `drafted`, `held` from either, or legacy `revoked`
    without a bead. Exclude claim, gate, grant or launch evidence. A revoked bead may
    already be in triage. Check the vault separately even when this property is true.
  - `never_claimed` identifies a `dropped` generation that ended before its bind
    completed. Record verified withdrawals durably, for example with distinct drop
    reasons. Gate and harvest clear `note_state` on `agent_note_missing`, and v2 did not
    backfill dropped rows. For unmarked legacy drops require ordinary intake, a known
    cause such as `task closed` and no evidence of a note, worker, gate, grant,
    admission, launch (including attempts and acknowledgements) or triage. Check the
    bead and Bob for contradictory evidence before waiving a link. Preserve it if
    ambiguous. A worker can attach without any launch attempts. A redo also defaults to
    `claim_source == "intake"`. Neither qualifies for automatic withdrawal.
- In `store.py`, have `Ledger.withdraw` compare-and-set the current request to `dropped`
  only from the expected state and only if it still satisfies `awaits_claim`. Keep the
  transition checks, immutable bead ID, timestamps and clearing of hold fields. Record
  any recovered bead and the pre-claim disposition in that transaction.
- Reset only observations naming that request. For a still-tagged open line keep its
  `block_id`, use the fresh `intent_digest`, set `observed` with no request ID or
  reason, one sighting and first/last seen, `state_since` and `arrived_at` set to now.
  Forget a vanished, closed or untagged line. Zero rows is fine after `Intake._vanish`.
  Never count an absent tag as the first sighting of a later re-tag.
- `states.py`: allow observation `reserved -> observed`, and make
  `transition_observation` refuse that move, as it already does for `reserved`. Only
  `withdraw` may make it.

The short lane already follows `observed` rows. It can settle them within its 45-second
window when the next sync arrives in time. Otherwise the tick takes over.

### 2. Draft and claim: withdraw instead of freezing (`draft.py`)

- Add one helper that says why a request should be withdrawn, or `None`:
  - `None` unless `awaits_claim`. An existing link to this request's bead rules out
    withdrawal, including on timeout.
  - No line: `task changed`. Closed lane: `task closed`. No tag: `tag removed`.
  - Otherwise `task changed` when `intent_digest` differs and one of these is true: the
    request is held, live updates are off, or the block or tag kind differs. Reuse
    `live_block_matches` and the tag check in `_matching_item`. A plan or research block
    still uses `#agent`. Defer on a missing digest for a tagged line or a transient read
    error.
- Recover interrupted binds. Match the dispatch note by request and bead. If its link
  landed, keep the existing exact retry. On subsequent drift, reconcile the claim first
  and hold from `claimed` so the agent note shows it. Never send that case through the
  pre-claim timer. If only the note landed, replay an unchanged bind as today. On
  withdrawal, persist its `note_state` in the withdrawal transaction so `_sync_notes`
  retries marking it `dropped`. Never rebind an edited recipe to heal an orphan. Defer
  uncertain reads and leave conflicting notes alone.
- Add `_withdraw`:
  - Check `digest_ok` and look up the original destination's `external_ref`. With no
    recorded bead, distinguish no match from a collision. Recover only a unique
    `_adoptable` draft and use `confirm_run` for a recovered `#for` run before recording
    its ID. Publication can renumber it. A store error defers. An ambiguous match,
    mismatched recorded ID or evidence of work keeps the hold, even on timeout.
  - Clear the row on an open task we own, then withdraw. Retry a failed clear before
    retiring the request, even if intake already forgot the tag.
  - Use `LaunchDesk._follow_through` to close and retry. For withdrawals, check
    ownership and unused status under the bead store lock in `sase_api.py` on every
    attempt. `close_in_store` currently closes by ID alone. Only cancel this
    generation's open draft. Recognize its already canceled bead on replay. If there is
    a bead, defer replacement until `bead_settled` confirms closure, even after a crash
    or a busy store.
- Use the helper at every place that now holds for drift: `_draft`, `_raced`, and
  `_claim` (including the re-check after clearing a row, and `GONE_CODES` from the bind,
  after re-reading the line). It replaces the `#for`-only block in `_claim`. When it
  returns `None`, hold as today.
- Keep `_moved` and `cancels.check` / `cancels.waits` ahead of drift and timeout on
  every re-read. No task writes on another host's behalf. `_drop_moved` currently skips
  `held` and `revoked` because they are outside `HOLDABLE`.
- Share the recovery and observation cleanup with the other pre-claim drop paths.
  `Intake._forget_foreign`, `CancelDesk._finish` and harvest's closed or moved task
  handling can otherwise retire a reservation before a lost draft is found. Keep
  cancellation settling and stop retries in `cancel.py`. Recover the bead before
  finishing a confirmed cancel, even when intake is off.
- Start `draft_all` with a pass over `held` and `revoked` requests that satisfy
  `awaits_claim`: withdraw them if the helper says so, else show the hold (step 4). This
  also frees requests that were stuck before the upgrade.
- Count `withdrawn` in `DRAFT_COUNT_KEYS` and in the tick's `ACTION_KEYS`.

### 3. Intake: leave unclaimed requests to that stage (`intake.py`)

- `_check_same` and the restored-copy branch of `_decide` leave `awaits_claim` requests
  for the fresh read at draft. Still return early for a restored copy while its owner is
  live. Requests that were claimed hold as today.
- In `_check_reserved`, forget and re-observe a stale reservation pointing at a
  `never_claimed` drop. Otherwise it never reaches `_qualify`.
- In `_qualify`, look past consecutive `never_claimed` drops on this anchor. Keep the
  `already ran` refusal if the latest remaining generation lacks its link. Always pass
  the **current** terminal request ID as `supersedes` to `reserve`, even when no link is
  required. Omitting it rejoins the dropped generation. Repeat normal routing, exposure,
  wait and `#for` checks.
- `claim.py`: do not pass a `never_claimed` generation's bead as `--supersedes` or
  `derives_from`, in both `supersedes_stem` and `_prior_bead_for_generation`. Bob
  requires the superseded note to be linked. Keep the current request ID for
  `reserve_attached` and the same cleanup check as intake. When a manual `#for` claim
  loses the race in `_drive_attach_pipeline`, record the confirmed pre-bind close there.
  Gate follow-through skips attached workers and that draft has no note to supersede.
- `linked_tasks.py`, `_bead_of`: skip a `never_claimed` generation, so another task
  never links to its canceled bead.

### 4. Show every hold that is left

- For a request that stays held before its claim, write one row with
  `bob agents refuse`:

  | Ledger reason  | Row                                                                                                                           |
  | -------------- | ----------------------------------------------------------------------------------------------------------------------------- |
  | `task changed` | `⚠️ AGENT: how or where it runs changed while it was being picked up · remove the tag until this row goes, then tag it again` |
  | any other      | `⚠️ AGENT: it could not be picked up (<reason>) · remove the tag until this row goes, then tag it again`                      |

  Write only on an owned, open, tagged task missing this request's link. Use safe codes,
  never vault text. Bob makes a repeated row a no-op. Retry failed writes on the next
  pass. For an identity conflict that prevents withdrawal, direct Bryan to check the
  conflicting bead instead of waiting for a row that cannot clear. Keep the existing
  busy `#for` wait in `drafted` with its own row and no timeout.

- In `launch_gate.py`, skip `awaits_claim` in `_revoke_due` even with intake off. Never
  hand the unused bead to triage. In step 2, use the original `held_since` for
  `held_revoke_hours`. An expired `task changed` hold with unchanged intent may retry
  once if the live task again matches the reservation. Apply the same checks to a legacy
  beadless revoke. Record a distinct timeout reason on the withdrawn generation and
  check the predecessor so a new hold cannot repeat the retry for the same intent.
  Persistent route, exposure or integrity failures stay visible. Free an expired
  unclaimed `#for` run with the same guarded close even if the hold must remain.
- `sase bob preview`: read this host's ledger with `readonly_ledger`, and report the
  task's current live request. JSON gets an additive `request: {state, reason}` or
  `null`. Text gets one line only when it is held: `  held · <reason>`. `allowed` keeps
  its meaning, and an unreadable ledger reads as `null`.

### 5. Docs

In `docs/dispatch.md`:

- Add a short section, "Changing a task after you tag it", for Bryan:

  | When                | Edit the block or remove the tag                                                 |
  | ------------------- | -------------------------------------------------------------------------------- |
  | before the 🤖 link  | safe: the task starts over, and nothing runs without its tag                     |
  | linked, not started | the agent note says `Held · task changed`; drop it from its card, then tag again |
  | running             | the run keeps its recipe; the edit counts for the next run                       |

- Correct the statements this changes: exact digest admission, the `#for` checks,
  "Before the claim" under live updates, identity at intake, the refusal-row table,
  draft step 1, claim, revoke, the state table, and identity and generations.

Add `request` to the preview section of `docs/commands.md`. Update the module docstrings
of `draft.py`, `intake.py`, and `block_reservation.py` where they describe the hold.

## Tests

Change the tests that pin the old hold, and keep each one's intent. They are in
`test_intake.py`, `test_draft.py`, `test_live_updates.py`, `test_attach.py` (revocation
of a held unclaimed run), and `test_launch_gate.py` (revoke before the claim). Exercise
draft as well as gates for expiry. Update `test_ledger.py`'s
`test_every_observation_move` to exclude the withdrawal-only edge from generic
transitions. Test a stale compare-and-set, rollback and reopening the ledger after
withdrawal. The route and store-visibility tests in `test_draft.py` must keep passing
unchanged.

Use `LiveWorld.edit` or increment the fake task's `edits` on a block edit. Changing
`sase_block` alone leaves the fake's intent unchanged. In multi-generation cases select
from `requests` and use the replacement's bead and gate IDs. The single-request helpers
assume one generation.

1. Edit the block after reservation and after drafting in separate tests. Generation 2
   launches once with the new block. The first case creates no old bead, the second
   closes the old bead as canceled.
2. Tag removed, block edited, tagged again (the reported sequence): the same result. Tag
   removed for good: nothing launches, and no row or open bead is left.
3. An old `task changed` hold with a changed block or missing tag withdraws on the first
   pass. Cover a stale reserved observation and a legacy beadless revoke.
4. Done or canceled before the claim, then reopened with the tag: it starts, with no
   `already ran` row. After a claimed run, the refusal still appears on a restored copy
   missing its link, even with an intervening withdrawal.
5. Crash after the bead was created but before the ledger recorded it, then an edit: no
   open bead is left behind. Repeat with a confirmed cancel. Interrupt row clearing,
   ledger commit and bead close, including a failed close and a retry after renumbering.
   Verify no early replacement or unrelated close. After a completed bind and an edit,
   the agent note shows the hold and no timeout withdraws that generation.
6. Ten passes over an unchanged task after a withdrawal: one new generation and no more.
   A route change alone: still held, one row, no new generation.
7. The row clears when the tag is removed, and the next tag starts.
8. Advance through two hold deadlines. An eligible hold restarts once, a persistent
   route change stays held, an unused attached run releases its target, and nothing goes
   to triage. Keep claimed revocation, cancellation waits and foreign ownership.
9. In `test_lane.py`, allow time for the new sync and settle. Assert one grant in the
   lane and no duplicate from the next tick.
10. `sase bob claim` on a withdrawn task attaches without `--supersedes`, including on
    resume. Check linked-task fallback, a lost manual `#for` race, a redo, and an older
    dropped row with missing note state but launch evidence.
11. Preview shows a held request, and shows `null` with no ledger.
12. In `tests/e2e/test_crash_suite.py`, against a real debug `bob`: a block edit before
    the claim ends in one claim with the new block. Also edit after
    `BOB_AGENTS_TEST_FAIL_AFTER_NOTE_WRITE` and verify the orphan stops showing as
    claimed. Preserve the existing exact retries on both sides of the task write.

## Verify

- Set up with `just install-venv`, and run the touched test files while working. Split
  them across parallel `pytest` runs.
- Run the full check with `sase tool run check`. It typically takes about 10 minutes, so
  start it through `/sase_monitor`.
- Run the new e2e cases with `BOB_E2E_BIN` set to a debug `bob` built from the opened
  bob-cli checkout (`cargo build --locked --bin bob`); `tests/e2e/README.md` has the
  steps. If it cannot be built, say so in the close note instead of skipping it
  silently.
- Never test against the live ledger or vault. Read-only `sase bob dispatch status` is
  fine.

## Finish

After verification, the implementing agent handles `dev-2x` before its final
declaration.

1. `sase bead return dev-2x -o done -s '…' -v '…' -e <approved plan ref>`. For `-v`:
   once the dispatch machine runs this sase-bob, tag a scratch task, change its `sase`
   block before the 🤖 link appears, and see one agent start with the new block.
2. `sase bead close dev-2x --note "<what you verified>"`.
3. Declare the sase-bob commit through `/sase_final` as the last action.

Do not install or update sase-bob on any machine. Bryan does that. After the update a
still-tagged task with an `already ran` row can start once its pre-claim drop is
verified and it qualifies. The live ledger showed no held requests when this plan was
written.

## Out of scope

- **Edits after the link but before the launch.** The agent note already shows that
  hold, and dropping it from the card and tagging again works today. Replacing it
  automatically would have to take back an approval that SASE may be using at that
  moment.
- **Restarting by itself after a route or exposure change.** It is rare, and the row now
  says what to do.
