---
tier: tale
title: Bob keeps its automatic launch when a bead cannot be found
goal:
  A Bob launch that was approved automatically starts by itself even when a tick cannot
  find its bead, and a person is asked only when something really changed.
size: medium
research:
  - ref: research:202612/bob_launch_lost_auto_approval.md
    why:
      Traces the lost approval to its two causes and sets when Bob may still ask a
      person
proposed_by: bbugyi200.athena.dev-4j
proposed_with: claude/opus
bead: dev-4j
create_time: 2026-12-30 16:34:18
status: wip
---

- **BEAD:**
  [dev-4j](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-4j/README.md)

# Plan: Bob keeps its automatic launch when a bead cannot be found

Sponsoring bead: `dev-4j`. Bug: `dev-4i`. All code changes are in the `sase-bob` repo.

## Problem

Bob launches are approved automatically. `dev-4g` still asked Bryan to click Launch,
although nothing about it had changed. Two mistakes in `sase-bob` caused that:

1. **An adopted draft is not published.** A SASE update killed the lane after it had
   committed the bead and before it had pushed it. The next tick adopted the bead from
   that one clone and never pushed it. No other clone could see it.
2. **A missing bead counts as a changed bead.** Harvest read a clone without the bead,
   and `LaunchDesk.recheck` answered `bead changed`. That is not a temporary hold, so
   harvest revoked the grant. Core never renews a revoked grant, so only a gate was
   left.

Reproduced on `sase-bob` at `ab51cb9`: one missed read turns an approved request into
`held (bead changed)` with its grant revoked, and the next gates stage stages
`Launch bob-cli-1?` with `gate_only` set.

## What changes for Bryan

| Bob's bead is…                 | Today                           | After                                                        |
| ------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| missing from an old copy only  | approval lost, asks for a click | launches by itself                                           |
| missing everywhere for a while | approval lost, asks for a click | card says `Held · bead unavailable`, then launches by itself |
| deleted                        | held, then `handed to triage`   | `Held · bead unavailable`; approval ends after 24 hours      |
| found, but changed or closed   | approval withdrawn              | the same                                                     |

`$(...)` blocks, real changes and the 24-hour limit keep asking a person, as they do
now.

## Design

Two rules, each applied everywhere the launch path needs it:

- **A bead is claimed only once its store's remote has it.**
- **Missing is not changed.** Look again in a refreshed store. If the bead is still not
  there, wait with a visible reason and keep the approval.

Core already treats this case as a hold named `bead unavailable`
(`AdmissionReasonCodeWire::BeadUnknown`), so `sase-bob` uses the same words. `sase`,
`sase-core` and `bob-cli` need no change: bob shows hold reasons as they are.

### 1. Publish before the claim

In `src/bob_sase/draft.py`:

- **`Drafter._draft`, adoption.** When the task has not drifted, call
  `beads.confirm_run` for every adopted bead, with or without `works_on`. Record the ID
  that it returns, because publishing can rename a bead.
  - Do it **after** the store checks, never before. A bead store that has turned public
    must not receive a private draft. `_prepare_dispatch_draft` checks that, but the
    path for a task edited since (live updates) skips it.
  - So move the visibility checks at the top of `prepare_projection` into a small helper
    (project known, store visibility known, private request never to a public store,
    owner allows public). Use it there and just before publishing an adopted bead.
  - Leave the order for `#for` runs as it is. Leave a drifted adoption as it is too: it
    is recorded and held, so nothing launches from it.
- **`Drafter._draft`, a match found by the create call.** Drop the `if match.works_on`
  condition around `confirm_run`.
- **`Drafter._published`.** A draft recorded as `unpublished` is claimed today as soon
  as a lookup sees it, and the clone whose push failed sees its own commit. Call
  `confirm_run` on the match before saying yes. Another ID still holds as
  `ID collision`.

In `src/bob_sase/reactions.py`, do the same for redos: `confirm_run` for every recovered
bead, and in the `UNPUBLISHED` check of `_claim_redo`.

A failed push raises `SaseApiError`. Every one of these callers already turns that, or
must turn it, into `deferred`, so the request keeps its state and the next tick tries
again.

### 2. Look again, then wait

- **`src/bob_sase/sase_api.py`**: add `find_bead(beads, project, bead_id)` beside the
  `Beads` protocol. It calls `bead()`, and on `None` calls it once more with
  `fresh=True`. It returns `None` only if the refreshed store lacks the bead too. A
  store that cannot be refreshed raises, which already means "decide nothing".
- **`src/bob_sase/block_reservation.py`**: add `BEAD_UNAVAILABLE = "bead unavailable"`
  beside `BEAD_CHANGED`.
- **`src/bob_sase/launch_gate.py`**:
  - Add `BEAD_UNAVAILABLE` to `TRANSIENT_HOLDS`.
  - `recheck` uses `find_bead` and returns `BEAD_UNAVAILABLE` for a missing bead. A bead
    that was found and differs is still `BEAD_CHANGED`.
  - `_member` and `launch` treat a missing bead alike, through one helper. A `claimed`
    request is held and resumes by itself. A `gated` or `launching` one keeps its gate
    or its click and counts as `deferred`, because a hold from those states never
    resumes. Once it has been in that state for `held_revoke_hours`, hold it.
  - `run_stage` under `gate` authority also calls `_resume_grantable_holds`. Without it,
    this new hold would never clear there.
  - A request revoked while its reason is `bead unavailable` keeps that reason instead
    of `handed to triage`, in `_revoke_due` and `_revoke_grant_hold`. There is no bead
    to hand over.
- **`src/bob_sase/harvest.py`**:
  - `_recheck_waiting_grant` handles `BEAD_UNAVAILABLE` like `NOT_WRITER`: show the
    hold, keep the grant, stop for this tick. This starts `held_since`, so the existing
    24-hour limit covers a deleted bead.
  - `_reconcile_grant`: core judges from the list of beads read when harvest began. When
    its verdict is a hold with `reason_code` `bead_unknown` but `find_bead` finds the
    bead (or cannot tell), count `deferred` and write nothing. Otherwise the card would
    flash `Held` for a tick.
- **`Drafter._claim` and `Reactions._claim_redo`** read the bead through `find_bead`. If
  it is still missing, they hold as they do today.

## Tests

Extend `tests/fakes/fake_beads.py` so that a bead can be committed but not pushed: the
drafting clone's lookup finds it, `bead`, `named_bead` and `issues` do not, and
`confirm_run` publishes it. Also let non-fresh reads miss a bead that a fresh read
finds.

New tests, each failing before the change unless marked:

- **The incident** (`test_lane.py` or `test_grant_harvest.py`): the lane dies between
  commit and push, the next tick adopts, publishes, claims and grants. No gate is
  created.
- **An old copy:** harvest misses the bead once, a fresh read finds it. The request
  stays `claimed` and `granted`, and its note stays `queued`.
- **Missing for some ticks:** `held (bead unavailable)`, grant still `granted`, no gate.
  When the bead is back: `claimed`, `queued`, `gate_only` false.
- **Missing before the grant:** held, then granted without a new tag.
- **Deleted:** after `held_revoke_hours` the grant is revoked and the card still says
  `bead unavailable`.
- **A stale core verdict:** `bead_unknown` for a bead that exists writes nothing.
- **Gate authority:** a missing bead resumes and gets its gate. A Launch click while it
  is missing answers `ok` (queued) and launches later.
- **Real changes still revoke** (existing, must stay green):
  `test_generation_drift_withdraws_the_waiting_grant` and
  `test_specific_nontransient_refusals_withdraw_waiting_grants`.
- **Adoption:** the published ID is recorded after a rename; a failed push stays
  `reserved` and is retried; an edited task whose store turned public is not published.
  A redo's recovered bead is published too.
- **Contract test with two real clones** (`test_sase_api.py`, the `machines` fixture): a
  bead without `works_on` is committed and its push killed. The other clone cannot see
  it until `confirm_run`, which also succeeds when there is nothing left to push.

`test_an_unpublished_draft_is_claimed_once_a_lookup_sees_it` in `test_draft.py` pins the
old behavior: it claims while the push still fails. Change it to wait, then claim once
the push works, and rename it to match. A scratch prototype of this design changed no
other existing test.

## Docs

In `docs/dispatch.md`, keep the plain style of the page:

- **Dedupe first / Unpublished drafts:** an adopted bead is published before its ID is
  recorded, and claim waits for the push rather than for a lookup.
- **Staging and the Launch check table:** split "gone or closed". Closed is
  `bead changed`, missing is `bead unavailable`, with what happens to a claim, a gate
  and a click.
- **Revoke and Approved launch:** a missing bead keeps its grant, resumes by itself, and
  ends after `held_revoke_hours`.
- **Notes table:** a revoked request whose bead is missing reads
  `Held · bead unavailable`.

## Verification

1. Open `sase-bob` with `/sase_repo` and set up its `.venv` as its `README.md`
   Development section says, with source `sase` as CI does.
2. While working, run the affected test files as separate parallel processes.
3. Before finishing, run `sase tool run check` in `sase-bob` through `/sase_monitor`. It
   typically takes about 20 minutes.

## Finish

- Record the return on `dev-4j` before closing it. Cite the `sase-bob` commit, or this
  plan's ref if the host has not committed yet:
  `sase bead return dev-4j -o done -s '…' -v '…' -e <ref>`, then
  `sase bead close dev-4j --note "<what was verified>"`.
- Do not close `dev-4i`. SASE closes it when `dev-4j` closes as `done`. If something is
  left, return `partial` and say what.
- Never edit files in the Bob vault.
- The fix takes effect on a machine once its installed `sase-bob` is updated. Say so in
  the return.

## Out of scope

- **"Swarms in SASE Blocks" (`dev-4f`)** has no approved plan yet and may touch the same
  files. This fix does not depend on it and should land first.
- **Manual claims (`sase bob claim`)** also adopt without publishing. They have no
  automatic approval to lose, and forcing a push there would make an offline retry fail.
- **Requests whose grant is already revoked** still come back through one gate. Core
  never renews a revoked grant.
