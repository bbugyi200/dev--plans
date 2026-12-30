---
tier: tale
title: Finish the approved plan backfill and land its epic
goal:
  Older Bob tasks get their approved plan links even in projects with many links, and
  epic dev-44.1 and its sponsor dev-44 are closed.
size: small
bead: dev-44.1
proposed_by: bbugyi200.athena.dev-44.1.land
proposed_with: claude/opus
status: done
---

- **PARENT:**
  [202612/bob_bead_approved_plans.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_bead_approved_plans.md)
- **BEAD:**
  [dev-44.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-44/dev-44.1.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-44.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-44.1.land.md)
- **COMMITS:**
  - [49e619c](https://github.com/sase-org/sase/commit/49e619cbe669569f0d8f0894fbd6ec22cbfcaa60)
    — fix(sdd): skip manual link event load during approved plan backfill scan

# Finish the approved plan backfill and land its epic

This is the last work on epic `dev-44.1` (`plan:202612/bob_bead_approved_plans.md`). It
has one fix in the `sase` repository, then the epic's closeout. The land agent has
already checked the four phases and triaged their follow-ups. The notes on `dev-44.1`
hold the results.

## What is wrong

New approvals work, and beads with a link show APPROVED PLANS. Older plans in `bob-cli`
may never get their links. On 2026-12-30 at 01:05 EST, 83 of its 84 eligible plans had
none, including the one for `bob-cli-1ap`, the example behind this epic.

The hourly `artifact_link_backfill` job must finish a one-time scan of each project
before it adds these links. In `run_artifact_link_backfill_batch`
(`src/sase/sdd/artifact_link_backfill.py`), that scan calls `PlanLinkPass.missing`
(`src/sase/sdd/approved_plan_tasks.py`). If any plan lacks its link, `missing` reads
`manual_events`, which loads and reduces every link event in the project.

| Step for `bob-cli`                   | Seconds |
| ------------------------------------ | ------- |
| Scan the plans and their Git history | 2.4     |
| Read the beads                       | 0.6     |
| Check repository visibility          | 0.2     |
| Load every link event                | 25.0    |

All projects share one 45-second sweep budget per run. `bob-cli` also needs about 8
seconds of setup, so it can only finish when it goes first on a quiet machine. In the
23:59 run it scanned all its plans, spent 48 seconds in the sweep, ran out of time and
discarded the result. After such a timeout the function returns early, so that project's
new documents wait too.

The scan only decides which plans to look at again. It does not write links, so it does
not need the event check.

## The fix

Repository: `sase`. Open it with `/sase_repo`.

1. **Split the check** in `PlanLinkPass`. Add a method that returns the plans that may
   need a link, using only the store checks, the bead read and the visibility check.
   Have `missing` call it and then apply `manual_events`. The worker in
   `approved_plan_links.py` keeps calling `missing`.
2. **Use the cheap method in the one-time scan.** Remove its plans from the swept set
   and mark the scan complete. Unknown visibility or a failed read must still leave the
   scan incomplete.
3. **Check manual links before writing.** `_run_pending_batch` currently accepts the
   `verified` plans without another check. Pass those in the batch through
   `evidence.missing`, together with the ones it reads itself. A plan whose only link is
   manual then gets no second link and is marked swept. If the check fails, defer all of
   those plans, as today.
4. **Keep a finished scan when time is up.** Drop the `TimeoutError` raised after the
   check. If the budget has passed by then, return the reduced swept set with the scan
   complete, and report work remaining. Otherwise `record_sweep` would store a
   fingerprint and the next run would skip the project.

Leave the budgets, the checkpoint format and `SWEEP_RULE_VERSION` alone. Making the
event load faster is `dev-3g`, not this plan. Writes stay in the hidden clones
(`decisions:machine-link-writes-off-primary`).

## Tests

Add to `tests/sdd/test_approved_plan_links.py`:

- Start from an old checkpoint with one plan that lacks its link, and make
  `manual_events` fail if the scan reads it. The scan completes, and the plan leaves the
  swept set.
- Let the budget pass during the scan's last step. The saved state has the new version
  and lacks the plan. The next run is not skipped and adds the link.
- Start from an old checkpoint where a queued manual link covers the same plan and task.
  No second link appears, and the plan ends up swept.

Run that file and `tests/sdd/test_artifact_link_backfill.py`, plus the
`artifact_link_backfill` chop tests under `tests/`. Then run `sase tool run check` in
`sase` (`decisions:guarded-recipes`). Do not run `just check-full`
(`decisions:check-full-is-explicit`). If Symvision fails only on `sase-bob` URI pragmas,
that is `dev-10`: open `sase-bob` with `/sase_repo` and rerun with
`SYMVISION_EXTERNAL_REPO_PATHS` set to its path.

Do not install `sase` globally (`decisions:global-install-is-human-only`), and do not
edit the live backfill state.

## Close the epic

Do this in the same turn as the fix. Do not wait for its commit, a push, CI or an hourly
run.

1. Run `sase bead read bob-cli-1ap -r "<why>"` and look for APPROVED PLANS.
2. Record the return on the sponsor. Use this if the plan is still missing, which is
   likely because the installed `sase` will not have the fix yet:

   ```bash
   sase bead return dev-44 -o partial \
     -s 'New approvals show on Bob task beads. Older bob-cli plans appear after sase updates and the hourly job runs.' \
     -v 'After a sase update and a few hourly runs, sase bead show bob-cli-1ap lists Copy a task as a capture draft under APPROVED PLANS.' \
     -e plan:202612/bob_bead_approved_plans.md
   ```

   If the plan does show, use the `-o done` command from the Landing section of
   `plan:202612/bob_bead_approved_plans.md`.

3. Run `sase bead epic-symbols dev-44.1`. It listed nothing on 2026-12-30. Resolve any
   entry that has appeared, or re-key it to an open bead that still needs it.
4. Close the epic with `sase bead close dev-44.1 --note "<verification>"`. Say what the
   fix changed, which tests and checks passed, and whether `bob-cli-1ap` shows its plan.
   Mention that the follow-up results are in the epic's notes. Never use `--force`.
5. Run `just symvision` in `sase`, with the same `sase-bob` path if needed.
6. Set `status: done` in the frontmatter of `202612/bob_bead_approved_plans.md` in the
   project's plans sidecar. `sase bead read dev-44.1` prints its path.
7. Read the parent task `dev-44`. Closing the epic may have closed it. If it is still
   open and nothing else is unfinished, close it with
   `sase bead close dev-44 --note "<what you verified>"`. If SASE refuses, add a note to
   `dev-44` with the reason and report it.
