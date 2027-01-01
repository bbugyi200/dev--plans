---
tier: tale
title:
  "Finish bead followers: save contributions for everyone, fix a stuck role, close the
  epic"
goal: "What each follower did is saved on its bead on every machine without a flag, an
  agent that is launched again as a follower counts as one, and epic dev-4s.1 and task
  dev-4s are closed.

  "
size: medium
proposed_by: bbugyi200.athena.dev-4s.1.land
proposed_with: claude/opus
bead: dev-4s.1
status: done
---

- **PARENT:**
  [202612/bead_followers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md)
- **BEAD:**
  [dev-4s.1](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-4s/dev-4s.1.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-4s.1.land](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.1.land.md)
- **COMMITS:**
  - [ce6e2d1](https://github.com/sase-org/sase-core/commit/ce6e2d1af7f2f012433e35da62e033343939d0f0)
    — fix(bead): let the latest launch decide a session's role

# Plan: finish and close the bead followers epic (dev-4s.1)

All 11 phases of dev-4s.1 are done, and their code matches the epic's plan,
`plan:202612/bead_followers.md`. Landing it turned up four problems the epic caused and
one cleanup its plan asks for. This plan does those five things and closes the epic.

## What you will see

- Every follower's result stays on its bead. Today that needs
  `sase flag enable bead_contributions`; afterwards it always happens.
- An agent that once owned a bead and is launched again as a follower is listed under
  FOLLOWERS, and its result is saved. Today it stays an owner for good.
- Two tests stop failing at random, and sase's TUI import check gets 880 bytes of room
  instead of 26.

## 1. The latest launch decides the role (sase-core)

**Problem.** `merge_record` in `crates/sase_core/src/bead/change_ledger/merge.rs` keeps
`record.role.max(update.role)`, so an owner can never become a follower. Reproduced with
the real core: `demo-7.final` owned the bead, was launched again beside `demo-7.plan`,
and stayed `owner`. It was missing from FOLLOWERS, its contribution was not saved, and
"read" on the Agent Card waited for it.

**Change.**

- Add `role_at: Option<String>` to `BeadSessionRecordWire` in `wire.rs`, with
  `#[serde(default, skip_serializing_if = "Option::is_none")]`. It is the `at` of the
  update that set the role.
- In `merge_record`, when the update carries a role, keep the larger of
  `(role_at, role)`. The later time wins, and at the same time the owner wins. A record
  without `role_at` counts as the earliest. This keeps the merge independent of order,
  as the module's header promises.
- Set `role_at: None` in `empty_record`, and correct the comments on
  `BeadSessionRoleWire` and on the update's `role`, which say the owner always wins.
- Leave the schema version at 1. Older cores ignore the new field, and sase reads the
  record by key.

**Tests** in `change_ledger/tests/merging.rs`, each in every order and with repeats:

- owner, then follower later: follower
- follower, then owner later (a takeover): owner. Keep the existing test.
- the same time: owner
- an old record with `role: owner` and no `role_at`, then a follower: follower

Extend the Python binding test in `crates/sase_core_py/src/beads/change_ledger.rs` with
one relaunch from owner to follower.

sase itself needs no change for this: `seed_launch_baselines` already sends the role
with the launch time. Do not move `sase-core-revision.txt`; the usual pin update picks
the fix up. So add no sase test that needs the new core.

## 2. Remove the `bead_contributions` flag (sase, sase-bob)

The flag was there until every machine could read the new event. All three can: athena,
apollo and hypnos have a sase that contains 9cd36d0159 and a core with
`bead_record_contribution`. An epic removes its own beta flag before it lands.

In sase:

- `src/sase/bead/contributions.py`: delete `_enabled()`, its two checks and the
  docstring line about the flag. Replace `_enabled_session(x)` with
  `run_change_session(x)`. Drop `install_process_feature_flags()` from `main` unless
  something the worker calls reads another flag.
- `src/sase/feature_flags/registry.py`: delete the enum member and its definition. Then
  run `just sync-feature-flags-schema`, and after it `just fix`, which rebuilds the
  generated config reference.
- `docs/reference/work-units/bead-changes.md` (Saved contributions) and
  `bead-cli-records.md` (`sase bead contribute`): say that SASE saves the contribution
  when the follower ends, with no flag.
- `tests/test_bead/test_contributions_saved.py`: delete the `flag_on` fixture and its
  uses, `test_nothing_is_written_while_the_flag_is_off` and
  `test_no_worker_starts_while_the_flag_is_off`.
- Make sure no other test now starts a real worker through `save_after_exit`,
  `save_missing_in_background` or `save_missing_before_launch`. The callers are
  `axe/run_agent_exec.py`, `axe/_run_agent_runner_shutdown_finalize.py` and
  `bead/cli_work_task.py`.
- Close the flag's bead in the same turn:
  `sase bead close sase-2a1 --note "Flag removed: athena, apollo and hypnos all read contribution events."`

In sase-bob, under `tests/e2e/`:

- `real_sase_followers.py`: drop the `enabled` argument of `_configure` and its
  `SASE_FEATURE_FLAGS` line, `_flag_off`, and the `followers_off` entry.
- `real_sase_swarms.py` (`_plan`): drop the `SASE_FEATURE_FLAGS` line.
- `test_real_sase_swarms.py`: delete
  `test_no_follower_event_when_contributions_are_off`.
- `README.md`: drop the sentence about the flag being off.

The two repositories can land in either order, because an unknown flag key is ignored.

## 3. Load less when the TUI starts (sase)

`src/sase/ace/tui/widgets/artifacts/beads_filtering.py` and
`src/sase/bead/cli_query_render.py` import `contributions_search_text` at the top of the
file, so the TUI loads `contribution_presentation.py` at startup. Move each import into
the function that uses it. Measured on d356fff3fa, this and the flag removal take the
import size from 11,366,923 to 11,366,069 bytes. The limit is 11,366,949. Do not raise
it.

## 4. Two tests that fail at random (sase)

- **The wrong event is picked.** Event times have one-second resolution, and ties sort
  by a random ID, so `world.events(...)[-1]` is not always the newest. Add a helper to
  `BeadChangesWorld` that finds a note's event by its text. Use it in
  `test_bead_changes_following.py` (lines 74, 255 and 280) and
  `test_bead_changes_followers.py` (line 165). `test_bead_changes_followers.py:214`
  takes the last two events of one commit; pick those by origin.
- **A background push races with the test's own `git pull --rebase`.** Each bead commit
  in these tests starts a detached `sase.bead.sync_worker`, 126 of them in three files.
  In `make_bead_changes_world`, replace `sase.bead.sync.push_bead_work_launch_async`
  with a function that returns `None`. Turning off `bead_refresh_mode` does not help:
  the workers come from `push_sdd_store_after_commit`. Running the push in the
  foreground is too slow: the same tests did not finish in 400 seconds.
- Make `_git` in `bead_changes_test_helpers.py` show Git's stderr when a command fails.

Tried in a scratch copy with the flag removed: 232 tests passed, no worker started, and
only the two tests that section 2 deletes failed.

## 5. Check

- sase-core, sase and sase-bob: `sase tool run check` in each. Never run
  `just check-full`.
- sase: set `SYMVISION_EXTERNAL_REPO_PATHS` to the sase-bob checkout you opened, or
  Symvision reports false errors there (dev-10).
- sase: run `tests/test_bead/test_bead_changes_*.py` and `test_contributions_saved.py`
  three times. One run took about four minutes with five workers on a busy machine.
- sase-bob: run the follower cases with `just e2e` as `tests/e2e/README.md` describes,
  against this sase and this core.

These failures are known and not yours: `test_standing` where the clock is in UTC
(dev-5j), sase-bob's `test_handoff` (dev-2l), and the oversized
`tests/ace/tui/widgets/test_agent_queue_field.py`, which the `toobig_split` routine
owns.

This follows `decisions:rust-core-required`, `decisions:check-full-is-explicit` and
`decisions:global-install-is-human-only`: the merge rule stays in the core, and no
machine is updated from here.

## 6. Close the epic

Do this last, in the same turn as the code. Do not wait for this work's own commit, its
CI result or a new core pin. The follow-ups are already filed and recorded on dev-4s.1.
Run these from the host workspace:

1. `sase bead epic-symbols dev-4s.1`. It listed nothing when this plan was written. If
   it lists an entry now, resolve it, or re-key it to an open bead that still needs it.
2. Record the task's return. This has to come before the epic closes:

   ```bash
   sase bead return dev-4s -o done \
     -s "Every agent in a task's swarm now hears your edits; followers and what they did show in sase bead and on the agent page" \
     -v "Update sase, sase-bob and bob, start a research swarm from a task, edit the task while it runs, then run sase bead show on its bead and open the agent page" \
     -e plan:202612/bead_followers.md \
     -e research:202612/bead_followers/bead_followers__final.md
   ```

3. Close the epic, adding the results of section 5 to the note:

   ```bash
   sase bead close dev-4s.1 --note "All 11 phases checked against their code and commits; the three decisions hold; no phase ended without a commit. Nothing that landed meanwhile needed changes. The landing plan fixed the stuck owner role in sase-core, removed the bead_contributions flag (sase-2a1), deferred the contribution import in the TUI, and fixed two flaky tests. Follow-ups are in the note of the land agent."
   ```

   Never add `--force`. If the close is refused, fix what it names.

4. `just symvision` in sase, with the same `SYMVISION_EXTERNAL_REPO_PATHS`.
5. Set `status: done` in the frontmatter of `plan:202612/bead_followers.md`, at the PLAN
   path that `sase bead read dev-4s.1` shows.
6. `sase bead read dev-4s -r "Check whether the task closed with its epic"`. If it is
   still open, close it:
   `sase bead close dev-4s --note "Epic dev-4s.1 delivered it: followers are tracked from launch, hear every edit, and show in sase bead and on the Agent Card."`
   It has no parent, so stop there.
7. `sase bead note sase-29j "dev-4s.1 deferred its import and removed its flag; the import check now measures <bytes> against 11,366,949."`,
   with the number you measured.
