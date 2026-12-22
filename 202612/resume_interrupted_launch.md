---
tier: epic
title: Finish approved launches that a scheduler restart interrupts
goal: 'An approved Bob launch that is killed before its proc is submitted starts by
  itself on a later scheduler pass, exactly once, and Bryan is alerted only when a
  launch is truly uncertain.

  '
phases:
- id: core
  title: Record submit progress and admit resumable reservations
  depends_on: []
  size: medium
  description: 'core: record in the sase-core journal whether a submit was attempted,
    and admit reservations that provably never reached one.'
- id: host
  title: Mark the submit attempt and resume interrupted launches
  depends_on:
  - core
  size: medium
  description: 'host: pin the core change, write the marker just before the proc submit,
    and let the triage pass finish an interrupted launch once.'
- id: bridge
  title: Keep resumable launches Queued in Bob
  depends_on:
  - host
  size: small
  description: 'bridge: make sase-bob harvest show Queued while the host will resume
    a launch, and keep the alert for real uncertainty.'
proposed_by: bbugyi200.athena.dev-1l
proposed_with: claude/opus
parent_bead: dev-1l
create_time: 2026-12-22 00:04:20
status: done
bead_id: dev-1l.1
---

- **PROMPT:** [prompts/202612/resume_interrupted_launch.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/resume_interrupted_launch.md)
- **BEAD:** [dev-1l.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1l/dev-1l.1.md)

# Finish approved launches that a scheduler restart interrupts

## What happened

The alert `Launch of bob-cli-12d was unproven` on apollo was correct: the approved
launch never ran. Times are 21 December 2026, Eastern.

| Time     | Evidence on apollo                                                                                                                                |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| 22:27:38 | The bridge granted the launch.                                                                                                                    |
| 22:31:40 | `sase update` finished and ACE restarted to load the new code.                                                                                    |
| 22:31:52 | `bead_task_triage` run `20261221T223152_793474` started as pid 186177.                                                                            |
| 22:32:02 | systemd began stopping `sase.service`.                                                                                                            |
| 22:32:12 | Pid 186177 reserved the launch and claimed a workspace as `lease(task-launch)`.                                                                   |
| 22:32:13 | The journal shows `Killing process 186177 (sase_job_bead_t) with signal SIGKILL`, along with `git` and `ssh` children.                            |
| 22:33:17 | Bob's harvest saw a 65-second-old reservation with no proc, held it, and sent the alert.                                                          |
| 22:36:52 | The next triage passes logged `admission_held=1`. They never retry a reservation, so the grant was stuck.                                         |
| 22:44:58 | A separate `sase bead work` launch started. Its worker came up at 22:45:43, and that proof settled the reservation as `launched` with no proc ID. |

No proc record names the bead. The job died while preparing the leased checkout, before
the proc submit.

`bob-cli-12d` needs no repair: its worker ran, its grant is retired and its note
recovered. The defect remains. Any kill in this window (an update, a reboot, the job's
own timeout) strands an approved launch until a human notices.

## Root cause

`_apply_admit` in `src/sase/scripts/_bead_task_triage_admission.py` reserves first, then
spends seconds acquiring a lease and preparing a checkout, then submits the proc. The
journal records only `reserved` for that whole span. Afterwards nobody can tell "never
submitted" from "submitted, acknowledgement lost", so core predicate 9 holds both
forever.

The proc store cannot settle it later. It keeps only the newest 100 finished procs by
default, so a missing row may have been pruned.

## Design

Write a durable marker immediately before the proc submit.

| Reservation                                              | Meaning                    | Result                                       |
| -------------------------------------------------------- | -------------------------- | -------------------------------------------- |
| `reserved`, phase `preparing`                            | No submit was attempted    | Resume on a later pass, for up to 15 minutes |
| `reserved`, phase `submitting`, with the planned proc ID | A submit may have happened | Sticky hold, as today                        |
| `reserved`, no phase (written before this change)        | Unknown                    | Sticky hold, as today                        |

Resuming is safe because every triage pass holds the exclusive `bead_task_triage.lock`
flock from start to finish. A later pass can only run once the earlier submitter is
gone.

Rules that do not change: an uncertain launch is never resubmitted, TaskTriage is the
only automatic submitter, and pause, blockers, source trips, caps, writer pinning and
human plan review all keep working. The five-minute cadence stays.

Changing how systemd stops the service is out of scope. A graceful stop would not cover
a reboot, a timeout or a crash, and recovery covers all of them.

Use `/sase_repo` for every repository. Use synthetic data and isolated homes. Do not
touch live journals, ledgers, notifications, vaults or installs.

## Phase `core`

Work in `sase-core`, mainly `crates/sase_core/src/bead/approved_launch.rs` and
`crates/sase_core_py/src/approved_launch/mod.rs`. The policy belongs here per
`decisions:rust-core-required`, because the triage pass, `approved-launch dry-run` and
sase-bob all consume the same evaluator.

1. Add a nullable `submit_phase` column to `reservations` with values `preparing` and
   `submitting`, and an optional matching field on `ReservationWire`. Migrate v1
   journals in place to `user_version = 2` inside an immediate transaction, rechecking
   the version under the lock. Existing rows keep a null phase. An older binary then
   refuses the journal and launches nothing, which is the intended fail-closed result.
2. `approved_launch_reserve` writes `preparing`. Replaying it still returns the existing
   row with no second daily debit.
3. Add `approved_launch_mark_submitting(project, request_id, proc_id)` and its binding.
   It moves `reserved` + `preparing` to `submitting` and stores the planned proc ID. An
   exact replay is a no-op. Refuse it when admission is paused, the grant is no longer
   active, the reservation was released, or another proc ID is recorded.
4. `approved_launch_mark_submitted` accepts `preparing` (an already active launch was
   reused) or `submitting` with the same proc ID. It refuses a different ID.
5. In `evaluate_admission`, add the reason code `submit_resumable`. Return `admit` with
   it for a matching `reserved` + `preparing` reservation that has no launch proof and
   an age from 0 to 900 seconds. Keep the 900 seconds as one named core constant.
   - Pause, bead status, blockers, source report and review backlog still win.
   - Skip the daily cap, since this reservation already paid for its slot.
   - The per-pass cap still defers it.
   - Older or future-dated reservations fall through to today's `launch_unproven` hold.

Test the v1 migration with populated rows, two concurrent openers, each phase transition
and refusal, both age boundaries, proof winning over resume, a full daily cap, and every
earlier predicate against a resumable reservation.

## Phase `host`

Work in `sase` once the core commit has landed. Advance `sase-core-revision.txt` with
`just ratchet-core-revision` and rebuild the local binding. Leave release version pins
alone. Add the new binding wherever required bindings are listed.

1. In `src/sase/bead/task_launch.py`, give `submit_task_launch_task` and
   `submit_task_launch_for_project` an optional callback. After the lease is ready,
   choose the proc ID with `new_proc_id()`, call the callback with it, then submit a
   `ProcSubmitRequest` carrying that ID. If the callback raises, release the lease and
   submit nothing. Skip the callback when an active launch is reused. Other callers
   behave as before.
2. In `_bead_task_triage_admission.py`, pass a callback that records
   `approved_launch_mark_submitting`. Let `_eligible_admits` and `_apply_admit` proceed
   with an existing reservation only when the current decision is `submit_resumable`.
   Any other reservation is still left alone. Try each grant at most once per pass, and
   log one line when a launch is resumed.
3. Rewrite the module docstring, which says a crash between reserve and submit never
   resubmits. Update `docs/reference/work-units/bead-approved-launch.md`: the predicate
   table, the reservation definition, and the 15-minute window. Read `docs_writing.md`
   through `/sase_memory_read` first.

Extend `tests/test_axe_chop_bead_task_triage_admission.py`:

- Replace `test_crash_between_reserve_and_submit_never_resubmits` with one that expects
  exactly one submit, one daily debit and a `submitted` reservation after the next pass.
- Keep `test_crash_between_submit_and_ack_never_resubmits` and make it use the marker.
- Add a test that SIGKILLs a real child process, once during lease preparation and once
  just after the marker. The first must end with one proc, the second with no new
  submit.
- Cover an expired window, a legacy null phase, a pause or human `resolve` between the
  crash and the next pass, and a lease error that repeats across passes.

## Phase `bridge`

Work in `sase-bob`, installed from source with `SASE_PYTHON_PATH` and
`SASE_RUST_CORE_PATH` pointing at the landed `sase` and `sase-core` changes.

Harvest already evaluates grants at the start of each run and keeps the decisions in
`_grant_decisions`. Use them in `_reconcile_in_flight` in `src/bob_sase/harvest.py`, so
the bridge needs no copy of the 15-minute window:

| Decision for a `preparing` reservation                | Bob shows                           |
| ----------------------------------------------------- | ----------------------------------- |
| `submit_resumable`, admitted or deferred              | Queued, with no hold and no alert   |
| Held for another reason, such as a pause or a blocker | Held, with that reason              |
| `launch_unproven`                                     | Held, with one deduplicated alert   |
| No decision, or an older host with no phase           | Today's 60-second grace, then alert |

Launch proof still wins over all of these. The alert text stays as it is, because by
then nothing will relaunch.

Extend `tests/test_grant_harvest.py` and the fake admission in
`src/bob_sase/sase_api.py`. Replay this incident with a controlled clock and real
bindings: reserve, kill, harvest at 65 seconds, resume on the next triage pass, worker
proof. Require one submit, no alert, and a note that goes from Queued to Running. Also
cover the window expiring into exactly one alert, and keep the existing
lost-acknowledgement e2e scenario passing. Update the timing section of
`docs/dispatch.md`.

## Verification and landing

Run focused tests first, then each changed repository's own checks. In `sase`, use
`sase tool run check` per `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`. The land agent repeats the incident replay against
the three landed commits and reports their SHAs.

This work is sponsored by Bob task bead `dev-1l`. Before closing this epic, the land
agent must record that bead's return with `sase bead return dev-1l`, citing the landed
commits.

Installing the change on apollo and athena stays with Bryan, through his normal
`sase update`, per `decisions:global-install-is-human-only`.
