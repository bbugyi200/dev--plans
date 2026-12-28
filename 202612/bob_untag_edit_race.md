---
tier: tale
title: Start a tagged Bob task over when it changes before its claim
goal:
  "Removing #agent or editing the sase block before claim retires the unused request and
  closes its draft. A tag that stays or returns can launch once with the current block.
  The task and preview explain any remaining hold."
size: medium
proposed_by: bbugyi200.apollo.dev-2v--review
proposed_with: codex/gpt-6.3-astra
bead: dev-2v
create_time: 2026-12-27 19:50:02
status: wip
---

- **BEAD:**
  [dev-2v](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2v/README.md)

# Start a tagged Bob task over when it changes before its claim

Sponsoring bead: `dev-2v`. All code changes are in **sase-bob**
(`sase repo open gh:bobs-org/sase-bob`, branch `main`). bob-cli and sase need no change.

## The problem

Bryan tagged a task `#agent`, removed the tag to edit its `sase` block, and tagged it
again. No agent ever came, and nothing said why.

1. Dispatch had already reserved the first version and drafted its bead. At the claim
   the tag was gone, so `Drafter._claim` held the request as `task changed`.
2. A held request is not terminal. `Intake._decide` therefore joins the new tag to it,
   and `_check_same` leaves it held.
3. Bob had written no agent note, so the hold appeared only in the ledger. After 24
   hours the old recipe could reach triage, where approval would run outdated work.

Background: `research:202612/sase_bob_agent_tag_edit_race.md`.

A replay on `9359263` with the test fakes found two more cases.

- **Editing the block without touching the tag** freezes the task the same way.
- **A request dropped before its claim cannot be tagged again.** It gets
  `this request already ran · keep its 🤖 link and tag again`, but it never ran and has
  no link. `#for` runs already take this path, and so do tasks that moved machines.

## The rule

> Withdraw an unused request when its tag goes away or its recipe changes. A tag that
> stays or returns goes through normal qualification with the current text. Keep the
> destination and audience fixed until a fresh tag.

Dispatch needs a claim to launch. SASE can also launch an open bead directly, and Bob
can write the agent note before dispatch records the claim. Only withdraw a request when
the checks below confirm it is unused.

| Before the claim                            | Today                              | After                                       |
| ------------------------------------------- | ---------------------------------- | ------------------------------------------- |
| Tag removed or old task locator gone        | held, then triage                  | dropped, unused bead closed                 |
| Task done or canceled                       | harvest or cancel desk can drop it | keep cancellation checks first              |
| Tag removed and added again, edited or not  | frozen                             | new generation, current block               |
| Block edited, same destination and audience | frozen                             | new generation, current block               |
| Text edited, live updates on                | goes on with the new text          | same                                        |
| Text edited, live updates off               | frozen                             | new generation, current text                |
| Destination, visibility or exposure changed | held silently as `task changed`    | held with the real reason and a warning row |
| `ID collision`, attachment and other holds  | held silently                      | explain the hold and retry only when safe   |

Everything **after** the claim stays as it is, including the hold for an edited block
and the re-tag rule for a generation that ran.

**Why a changed destination still holds.** The tag was given for one project and one
audience. Following a route or visibility change could publish a task somewhere Bryan
did not choose. While the tag stays, keep that hold even if the text also changed.
Removing the tag and letting dispatch see it gone allows a fresh choice on re-tag.

## Changes

The original prototype covered the main restart paths and warning row. The extra safety
checks below still need tests. Names are suggestions.

### 1. Ledger (`ledger/rows.py`, `ledger/store.py`)

- Require `claim_source == "intake"`, no `redo_change_id`, and no pending cancel, note,
  gate, grant or launch evidence. Allow only `reserved`, `drafted`, or `held` **from one
  of those two**. Both launch gate and harvest can clear `note_state` on
  `agent_note_missing`. A `revoked` request can run from triage without ever getting a
  note.
- In `Ledger.withdraw(request_id, *, expect, reason)`, recheck those conditions and the
  expected state in **one transaction**. Move to `dropped`, clear `held_from` and
  `held_since`, and delete only observations pointing at that request.
- Mark proven pre-claim drops durably, including moves to another machine.
  `claimed_request(anchor)` skips only those unused generations. Recognize the old
  pre-claim `#for` drop (`dropped` with reason `CHANGED` and no claim or launch
  evidence). Keep the link requirement for ambiguous history.
- Allow setting and clearing `reason` on a `reserved` observation to remember which
  warning was written.

### 2. Share the withdrawal checks (`block_reservation.py`)

Use these checks on **every** withdrawal path, including old holds and restored copies.

- A link to this bead or a Bob agent note for this request protects it, even if the line
  vanished. Check `list_agents()` by request and bead before retiring a draft. Bob can
  crash between the note and link writes, and queued claims can be hidden. Keep exact
  bind retries. On conflicting or unavailable evidence, hold or defer.
- Verify the draft is still this request's open, unassigned Bob bead by ID and
  `external_ref` with a fresh read. Never cancel a relocated or unrelated bead by its
  old ID. Preserve lost-draft lookup and adoption before retiring a reservation.
- `line_moved_on` means the task is gone or closed, its tag is missing or changed,
  `live_block_matches` fails, or live updates are off and `intent_digest` differs.
  Compare the tag to `request_tag_mode` even for a plan or research block. A changed
  full digest alone can just be a warning row.

### 3. Draft and claim (`draft.py`)

- Use one `_stop` helper for drift before draft, after adopting a lost draft, in
  `_raced` and at claim. Record any adopted bead first, including when the line changes
  during attachment preparation.
- Keep the classification and reason that `_matching_item` currently discards. Check
  destination and exposure before restarting a still-tagged edit. `reservation_drift`
  checks the block first and can also return `CHANGED` for a change in derived size,
  mode, linker or gate policy alone. Hold those cases with a specific reason. Never use
  the reason string alone to start another generation.
- On `GONE_CODES` at bind, re-read the task. Retry the same draft if it still matches.
  If a targeted read says gone but a fresh listing still shows the same tag, defer on
  the same generation. For a confirmed withdrawal, clear the warning if the task is open
  and owned, then withdraw. This replaces the `#for` special case.
- Let `LaunchDesk._follow_through` close the unused run bead and retry failures. Recheck
  ownership and open status at close under the store lock in `sase_api.py` for these
  drops. Leave the bead named by `#for` alone. While a withdrawn draft's close is
  pending, defer its replacement so a failed close cannot leave two runs.
- `_raced` without drift retries on the next tick whether live updates are on or off.
- The cancel checks still come first, so a task that reads `[-]` waits for `CancelDesk`
  as before.

### 4. Intake (`intake.py`)

- Let `reserved` and `drafted` requests join as now. Leave edits for draft and claim in
  the same pass. Keep `_hold` for claimed requests.
- In `_decide` and `_check_reserved`, apply the same checks to a pre-claim hold. After
  withdrawal, observe the line anew. Repeat settling, qualification and waits. If an
  observation still points at a proven pre-claim drop, forget it and observe again. A
  new observation alone does not prove the tag was removed.
- Recheck old `task changed` holds against the live line. If the reservation still
  matches exactly, resume at `held_from` for the normal checks. If only the route,
  exposure or derived settings changed, keep the hold and its original `held_since` and
  explain why.
- Held requests never reach draft or claim. For a missing tag, check the held request's
  anchor directly, even if `_vanish` already forgot its observation. A confirmed untag
  retires an unused request before it can go to triage. A missing entry in the bulk
  report alone proves nothing. Pass `CancelDesk` through `tick.py` and honor its waits
  and checks here too.
- In `_restored_owner`, defer a reserved owner for draft recovery. Only let the restored
  line proceed on its own after a safe withdrawal. Keep claimed owners protected as
  today.
- In `_qualify`, require the link to the last claimed generation, if any, even with
  withdrawals on top. Always pass the **current terminal request ID** as `supersedes` to
  `Ledger.reserve`. Omitting it rejoins the dead request.
- Extend the intake protocols for the new reads. Handle Bob errors as in `_decide` and
  defer failed lookups without forgetting the request.

### 5. Say it in the note and in the preview

- Use `bob.refuse` once per changed warning on an open, owned task. Clear it when the
  hold ends or the tag goes away. Retry failed writes before updating the observation.

  ```text
  ⚠️ AGENT: destination changed · remove the tag, wait for this warning to clear, then tag again
  ```

  Only direct someone to triage after handoff. A `revoked` request with no bead has
  nothing to launch there. Say that no bead was recorded. Clear stale warnings when a
  run leaves the hold, including after triage.

- In `commands.py`, use `readonly_ledger(ledger_path(env))` as mirror does. Add a
  `request` object (`state`, `reason`) and one text line for the current pre-claim hold
  or handoff. Keep eligibility separate. Omit both additions if the ledger is absent or
  unreadable. Use safe reasons only, as in `refusal_hold_reason`.

### 6. Neighbors that assume every generation was claimed

- For hand claims in `claim.py`, choose `supersedes_stem` from the last claimed
  **earlier** generation in both `_inspect_ledger_state` and
  `_prior_bead_for_generation`. Omit `-U` if none exists. Bob requires the old link
  unless the new agent is already linked on an exact retry. The ledger's `supersedes`
  still names the current generation.
- In `linked_tasks.py`, skip withdrawn drafts in the ledger fallback of `_bead_of` so
  other tasks do not link to a canceled bead.

### 7. Docs

- Add the table under “Changing a task after you tag it” in `docs/dispatch.md`. Search
  for `task changed` and update the pre-claim rules for digest checks, recovery, live
  updates, intake, draft, claim, instructions, revoke and generations. Preserve the
  separate rules for claims, redos and later holds.
- Document the preview's `request` object and text line in `docs/commands.md`.

## Tests

Seven hold-reason assertions in `tests/test_reactions.py` already failed on `9359263`.
Compare against the unchanged tree and report unrelated failures separately. Leave redo
expectations alone. Recheck `test_macro_workflow.py` in the project `.venv`. The
prototype affected 19 cases in the files below. It did not cover e2e.

**Existing tests that change:**

| File                   | Tests                                                                  | New expectation                        |
| ---------------------- | ---------------------------------------------------------------------- | -------------------------------------- |
| `test_draft.py`        | tag removed, edited line, closed or vanished (2), another mode (2)     | `dropped`                              |
| `test_draft.py`        | `task_closed` injected at bind but the line still reads open           | retry the same draft                   |
| `test_draft.py`        | three route changes, store turned public, destination closed           | still `held`, with the specific reason |
| `test_draft.py`        | digest change between export and upload                                | `raced`, then drafted                  |
| `test_intake.py`       | edit to a reserved line, line that returns edited, restored older copy | intake no longer holds                 |
| `test_live_updates.py` | another recipe on a reserved request, edits without live updates (2)   | `dropped`, then a new generation       |

**New tests:**

1. Run whole ticks with `World` in `tests/fakes/tick_world.py`. Interrupt claim after
   draft, untag, edit the block and tag again. Expect one launch with the new block and
   the first bead closed. Repeat with a failed close and retry.
2. Edit the block while tagged. Expect one launch with the new block. Repeated
   inconsistent reads of an unchanged tag must never create more generations.
3. Untag and wait past 24 hours, including from a hold with no observation. The unused
   bead closes and nothing reaches triage. A pending cancel still waits.
4. Recover an old `task changed` hold after a block edit. Repeat with only a route or
   visibility change and with derived settings changing on identical text. Those holds
   keep one warning and one generation across ticks and a restart.
5. Untag a destination hold, wait for the row to clear and re-tag. Qualify afresh,
   including exposure and waits. Retry a failed warning clear.
6. Crash after Bob writes the note, with and without its link. Edit the block or restore
   the old line and tick repeatedly. No withdrawal or second launch.
7. Lose the link and clear `note_state` after launch. Still refuse a re-tag, even with a
   withdrawal on top. A launch through triage also stays protected.
8. Check atomic withdrawal and stale state rejection. Reject post-claim holds, grants,
   redos, attached claims and an in-progress or mismatched bead.
9. Hand claim after withdrawals, both fresh and resumed. Match Bob's `-U` check in
   `FakeVault.claim`, including exact retries. Check the linked-task fallback too.
10. Check preview text and JSON with a hold, a handoff with and without a bead, no hold
    and no ledger. Preview must never create a ledger.
11. In `tests/e2e/test_crash_suite.py`, run case 1 with a debug `bob` and extend the two
    claim crash cases with the edits in case 6.

**Verify** with `sase tool run check` in the sase-bob checkout, after
`just install-venv`. The suite takes several minutes, so hand it to `/sase_monitor`. Run
test 11 with `BOB_E2E_BIN` (see `tests/e2e/README.md`). If it cannot run, say so in the
close note.

## Rules for the worker

- Never edit vault files. Read-only `bob query` is fine. Use only test ledgers.
- Bryan asked that the sase, bob-cli and sase-bob repos be explored before planning.
  That is done. Open bob-cli only to build the debug `bob`.
- sase-bob is public. Use made-up tasks in tests, docs and commit messages, and do not
  quote the pictured task or name its project.
- Do not run a global install. The fix takes effect once Bryan updates the installed
  sase-bob as usual.
- Keep Bob's ownership, queue and live update rules
  (`decisions:machine-owns-agent-request`, `decisions:servers-queue-note-writes`,
  `decisions:queued-claims-land-on-edited-tasks`,
  `decisions:task-text-stays-live-on-its-bead`, `decisions:agents-wait-on-their-tag`)
  and SASE's `decisions:run-links-to-its-bead` and
  `decisions:canceled-bead-stops-agents`.

## Finish

After implementation and verification, record the return before closing the bead.

```bash
sase bead return dev-2v -o done \
  -s 'An eligible Bob task edited or re-tagged before claim now starts once with its current block' \
  -v 'After updating sase-bob, tag a task, untag before claim, edit its block and tag again. One agent starts with the new block' \
  -e "<commit SHA or SASE ref>"
sase bead close dev-2v --note "<what you verified>"
```

In the final reply, explain that the pictured task can recover on the next dispatch
passes if it is still held, tagged and eligible when the fix is installed. The default
triage deadline is about 18:39 EST on Dec 28. If already handed off, check whether the
bead ran before requesting a replacement. Cancel an unused old bead before tagging a new
block ID.

## Not in this plan

- Holds after the claim. The agent note already shows those.
- The SASE blocks user guide in the research repository. It is a dated study, and
  `docs/dispatch.md` is authoritative.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                      | Why                                                                                    | Uses |
| -------- | ----------------------------- | -------------------------------------------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.apollo.dev-2v | prompt reference @plan:202612/bob_untag_edit_race.md                                   |    1 |
| read-by  | agent:dev-2v--code            | Check approved recovery and verification requirements before finalizing implementation |    2 |

<!-- sase:referenced-by:end -->
