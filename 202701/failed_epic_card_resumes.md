---
tier: tale
size: medium
title: Bring a Failed card back when its epic goes on
goal:
  When a failed phase of a Bob task's epic is started again, the task's Agent Card goes
  back to Running or Queued on the next tick, and then to Review like any other.
research:
  - ref: research:202612/bob_agent_status_after_phase_retries__cdx.md
    why:
      Shows that one failed look freezes the card, and why a longer wait before Failed
      would not fix it
proposed_by: bbugyi200.athena.dev-5p--review
proposed_with: codex/gpt-6.3-astra
bead: dev-5p
create_time: 2027-01-01 08:48:45
status: wip
---

- **BEAD:**
  [dev-5p](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-5p/README.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                          | Why                                                                                               |
| ------------ | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/bob_agent_status_after_phase_retries__cdx.md][1] | Shows that one failed look freezes the card, and why a longer wait before Failed would not fix it |
| implements   | [bead:dev-5p][2]                                                  | approved plan for this task                                                                       |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]:
  https://github.com/bugyi-life/dev--research/blob/HEAD/202612/bob_agent_status_after_phase_retries__cdx.md
[2]: https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-5p/README.md

<!-- sase:links:end -->

# Plan: Bring a Failed card back when its epic goes on

Sponsoring bead: `dev-5p`. This also fixes `dev-46`, the same bug filed on 2026-12-30.

## What went wrong

Yes, `sase-2a0.1` is in progress. The card is out of date.

| When (EST)       | What happened                                                                                                                   |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-31 17:51 | Phase `sase-2a0.1.1` stopped: its monitor ended, and the follow-up turn was not launched. The other phases were waiting for it. |
| 2026-12-31 17:52 | Nothing in the epic was running, so the card said `Failed · phase failed`. That was true.                                       |
| 2027-01-01 05:53 | The phase was started again. SASE reports it as `running`.                                                                      |
| Since then       | The card still says Failed.                                                                                                     |

sase-bob treats Failed as the end. Two things can bring such a card back today: a new
agent that takes over the task's own bead, and a retried member of a task swarm. A
retried epic phase is neither, because only the phase's bead is worked on again. So the
card waits for the final return, and after 7 days even that no longer moves it.

This matters beyond the label: a Failed card offers **Run again**, which cancels the
bead and stops the agents that are working.

## What changes for you

| The epic now                                                 | The card                               |
| ------------------------------------------------------------ | -------------------------------------- |
| A phase or the land agent works in a new run                 | Running, with `Epic · k/n`             |
| It asks a question                                           | Running, then Needs you one tick later |
| The retry waits for a free slot, and nothing else has failed | Queued                                 |
| The retry fails too                                          | Failed again, with a new alert         |
| No new work is visible                                       | Failed, as today                       |

- The age of the failure does not matter.
- If the retry is still working, `sase-2a0`'s card repairs itself on the first full
  tick.
- The card still turns Failed at once when a phase fails and nothing else runs.

## Where the work is

Only the `sase-bob` repo changes. Open it with `/sase_repo` and work in the printed
path.

- **bob-cli needs nothing.** `bob agents update --resume` already refuses dropped,
  logged and replaced cards and pending redos
  (`decisions:agent-log-keeps-earlier-runs`).
- **sase needs nothing.** `SaseHostCompletion.lookup` already gives the verdict, the
  start of the latest turn, and whether a run waits. A run that is queued for a slot
  counts as waiting.

A prototype of the original steps 1 to 3 passed tests for every row above and for a
planning swarm like `sase-2a0`. The existing epic, swarm and takeover unit tests passed
too. The e2e suites and the full check have not been run.

## Steps

### 1. Follow the epic again (`src/bob_sase/harvest.py`)

Add `_follow_resumed_epic(request, bead)` and call it from `_follow_new_run` when the
existing checks return `False`. A new agent on the task's own bead must keep winning.

Call it after `_follow_retried_member` too. A swarm whose owner planned an epic takes
that branch, because `failed_on_a_member` is also true for `phase failed`.

It acts only when all of this holds:

1. `may_resume` allows it, and the task's bead is `in_progress`.
2. `_plan_mapping_ready` passes and the next tick will use `_map_plan`. Check for plan
   mode (including an upgraded direct request) or `_is_planned_research` in research
   mode. For a task swarm, the owner must have taken over from the members.
3. `child_plan` finds the latest epic and it was neither canceled nor superseded.
4. Require one of these proofs. Match `_map_plan` on the next tick. Only land counts
   after the epic closes done.
   - **One works.** Count `running` for land and phases in `in_progress`, `claimed` or
     `ready`. Count `needs_you` for land or any open phase. Compare `launched_at` with
     the failed start in `note_facts` as instants via `_rfc3339`. Require both starts. A
     retry must be newer. A proven sibling can have started earlier or in the same
     second, for example when the failed run is still visible.
   - **All wait.** A phase or land failure has cleared. Every agent in
     `child_plan_agents` is settled or `unknown` with `waiting=True`, and at least one
     waits. Missing records rule this out. The same waits can accompany a failed parent
     launch and cannot clear it.
5. `_can_resume`: the installed bob has `--resume`.

Then, in the same order as `_follow_retried_member`:

1. Write `Epic · k/n` and `running` with the working agent's facts and name in
   `resume=`. When all wait, use `queued`, time and host only, and the epic ID in
   `resume=`. Keep `_map_plan`'s `running` exception while land waits after all phases
   finish.
2. If bob accepted it, move the ledger to `launched`.

If the card is already at work (`_at_work`) but the ledger still says failed, finish the
interrupted move without another `--resume` or fresh proof. `_write_note` may already
have replaced the failed start, and the retry may have ended.

### 2. One ledger move for both cases (`src/bob_sase/ledger/`)

Rename `Ledger.resume_swarm` to `resume` in the store and `_follow_retried_member`. Drop
the swarm check. Keep the failed and current checks and leave the worker as it is.
Update both ledger docstrings (`resume` and `take_over`) and the comment in `states.py`.

### 3. Alert for each failed run

Pass the failed agent's name and start from `_map_plan` through `_write_plan_note` to
`_notify_failed_card`, both for open epics and for land after close. Include finalizer
failures. Use the child's own start. `_completion_facts` can fall back to the parent's
start and `merged_facts` can retain an old one. Neither proves a retry.

Append the name and normalized start to `launch_failed:<request>` after any takeover
suffix. Keep parent and swarm keys unchanged. Before a sibling resumes an old card, mark
the matching child's key as already sent if the old alert exists and the match is
unique.

### 4. Tests

In `tests/test_takeover.py`, with the harness of `tests/test_harvest.py`:

- Failed, retried, Running, Review, right away and after 40 days. Check
  `agents_to_follow`, one `--resume`, no old `ended_at` and no change of worker.
- Each row above, including land. Repeat unchanged ticks. A working sibling can start in
  the same second. When it stops, the old failure gets no second alert, even across the
  key change. A failed retry gets exactly one new alert.
- Stay Failed for the same or an older run, no start, a missing record, a wait beside a
  failure, a parent launch failure with all children waiting, an inactive phase
  reporting Running beside a failure, a canceled epic or a task bead outside
  `in_progress`.
- A planning swarm (the case of `sase-2a0`), a task swarm whose owner planned an epic,
  and a research request without a planner, which must stay Failed.
- A dropped, logged or replaced card, a pending redo and a bob without `--resume` stay
  put.
- Stop before and after the ledger saves the card facts, before `resume`. Recover once.

In `tests/e2e/test_takeover.py`, add one case with a real `bob`: an epic card goes from
Failed to Running, and its timeline says `resumed by <phase>`.

Update `resume_swarm` in `tests/test_task_swarm.py` and the takeover-only claim in
`tests/test_ledger.py`. Ordinary `transition` must still refuse failed to launched. In
`tests/e2e/real_sase_completion.py` and `real_sase_plans.py`, check the exact key and
count all failure alerts for the request to catch duplicates under the old key.

### 5. Docs (`docs/dispatch.md`)

- "A new agent takes over" says that an epic keeps its own rules. Add a short paragraph
  on a retried phase there, and link to it from "Plan requests".
- Update the alert rule under "Notifications", the edge label in the state diagram, and
  the `failed` row and the rule about `take_over` and `resume_swarm` in the ledger
  section.
- Add the phase retry to the `test_takeover.py` cases in `tests/e2e/README.md`.

## Check

- `sase tool run check` in sase-bob (`decisions:guarded-recipes`). Ask for the worker
  role first if the host tells you to.
- Run `just e2e tests/e2e/test_takeover.py` with `BOB_E2E_BIN` set to a debug `bob`
  built from bob-cli. Also run the land finalizer and direct failure cases in
  `test_real_sase_plans.py` and `test_real_sase_completion.py` with source SASE. See
  `tests/e2e/README.md`. Report skips.
- Never edit vault files. Reading the card is fine.

## Finish

1. Record the return on `dev-5p`, as its description asks. If the retry is still active
   when athena runs the new sase-bob, Bryan can check `sase-2a0` for Running, Queued or
   Needs you and a `resumed by` line. If it has ended, point to the real-bob test.
2. Close `dev-5p`, and close `dev-46` with a note that names this fix.

## Left out

- **Why the phase's follow-up was not launched.** The logs that remain don't say. SASE
  reported the phase as stranded, which is what it should do.
- **Waiting before the card says Failed.** The report discusses it. It would hide real
  failures for a while, and a later retry would still need this fix.
- **`bob-cli-19o`.** Its card also says Failed for finished work, but for another
  reason: its land agent's run has no end record. That is `dev-5q`.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                      | Why                                                       | Uses |
| -------- | ----------------------------- | --------------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.athena.dev-5p | prompt reference @plan:202701/failed_epic_card_resumes.md |    1 |
| read-by  | agent:dev-5p--code            | Implementing the approved plan                            |    1 |

<!-- sase:referenced-by:end -->
