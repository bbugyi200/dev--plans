---
tier: epic
title: Standing tasks that keep SASE releasing
goal: "Release blockers and, if enabled, weekly releases automatically get an Obsidian
  task and an agent. Two models review each plan before Bryan approves it. Each run
  links to its standing task so the agent can look up earlier repairs.

  "
research:
  - ref: research:202701/standing_tasks_guide.md
    why:
      Identifies the weekly release gap and shows how to check live tasks without
      starting agents.
decisions:
  weekly_release:
    ask: Should a second standing task also ship sase itself every week?
    default: true
    why:
      Nothing starts a sase release today. 0.20.0 was started by hand, and sase-274
      still waits.
    answer: true
  next_run:
    ask:
      May any standing task, including bob-cli's, start another run while a finished one
      awaits your review?
    default: true
    why: Once SASE checks the result, an unread task would otherwise hold up that job.
    answer: true
  bob_cli_plans:
    ask:
      Should bob-cli's release repairs also wait for a reviewed plan that you approve?
    default: true
    why:
      This gives bob-cli the same review as SASE. Today its repairs land without asking
      you.
    answer: true
phases:
  - id: blockers
    title: A check that finds what blocks SASE's releases
    depends_on: []
    size: medium
    description:
      "blockers: add bugyi_chop_release_blockers to bugyi-chops, which reports red main
      branches, stuck release PRs and tags missing from PyPI, and proposes one repair
      that always plans first. Share its readers and the plan setting with
      release_watch."
  - id: weekly
    title: A check that says when sase's weekly release is due
    depends_on:
      - blockers
    size: small
    description:
      "weekly: add bugyi_chop_weekly_release to bugyi-chops, with a recipe that follows
      the release runbook, and say in sase's release-train page who starts a release.
      Skip this phase if weekly_release is no."
  - id: next-run
    title: A finished run no longer holds up the next one
    depends_on: []
    size: small
    description:
      "next-run: let the scheduler skip finished Bob tasks awaiting review. Update the
      sase and sase-bob docs. Skip this phase if next_run is no."
  - id: switch-on
    title: Turn on the approved tasks and watch the first run
    depends_on:
      - blockers
      - weekly
      - next-run
    size: medium
    description:
      "switch-on: configure the jobs for athena in chezmoi, ask Bryan once through a
      gate to install the code and create the standing tasks, and prove the first live
      run up to its reviewed plan."
proposed_by: bbugyi200.athena.dev-6a--review_2
proposed_with: agy/gemini-4-neon-xhigh
parent_bead: dev-6a
decided_by: reviewer
decided_via: tui
create_time: 2027-01-02 07:07:03
status: wip
---

- **PROMPT:**
  [prompts/202701/release_standing_tasks.md](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202701/release_standing_tasks.md)

# Plan: Standing tasks that keep SASE releasing

For `dev-6a`, use bob-cli's daily release check as the model. By January 1, sase's
Master Gate had failed 38 times since its last green run on December 31. Two failing
tests already had beads (`sase-2aj`, `dev-5o`).

## What you will see

1. A check on athena finds something that blocks a release.
2. A task such as **"Repair sase's Master Gate"** appears in `sase.md`, with an agent.
3. The agent plans. `gpt-6.3-astra` and then `gemini-4-neon-xhigh` review the plan.
4. **You approve the plan.** The agent does the work and closes its bead.
5. The check runs again and records `fixed` or `missed`. With `next_run` on, you can
   review and close the Obsidian task later without delaying the next run.

Two misses on one problem set it aside for seven days. Three misses in a row pause the
task. To stop new runs yourself, use `sase standing pause <id> -r "<why>"`. Canceling an
Obsidian task isn't enough, because the next check makes a new one.

## Standing tasks

| Standing task                              | False when                                         | What the run does                  |
| ------------------------------------------ | -------------------------------------------------- | ---------------------------------- |
| **Nothing blocks SASE's next releases**    | A limit in the next table is passed                | Repairs everything the check found |
| **A sase release reaches PyPI every week** | The last release is 7 days old and a new one waits | Ships the next version             |

A standing task has one run at a time. Keeping the optional weekly release separate lets
repairs proceed while a release waits for approval.

### What counts as blocked

| Package                        | Main branch is red                                        | Release PR waits | Tag not on PyPI |
| ------------------------------ | --------------------------------------------------------- | ---------------- | --------------- |
| `sase`                         | Master Gate for 12 h, or Full CI's blocking jobs for 36 h | weekly task      | 12 h            |
| `sase-core`                    | CI for 12 h                                               | 3 days           | 12 h            |
| `sase-github`, `sase-telegram` | CI for 12 h                                               | 2 days           | 12 h            |

**Expect about one repair a week from sase's CI alone.** Here is the replay through
January 1.

| Limit                        | Times passed | Period            |
| ---------------------------- | ------------ | ----------------- |
| Master Gate red for 6 h      | 9            | since December 1  |
| **Master Gate red for 12 h** | **4**        | since December 1  |
| Master Gate red for 24 h     | 3            | since December 1  |
| **Full CI blocked for 36 h** | **3**        | since December 15 |

Shorter red spells ended without a task like this. The Full CI ones overlap with the
Master Gate ones. Full CI is included because a release has to pass the same jobs.

### What the weekly release asks of you

You approve the plan, the freeze and the publish. The last two require human gates under
`docs/contribute/release-train.md` and `decisions:host-owned-completion`. After two
frozen releases you can reconsider publish approval
(`decisions:frozen-commit-releases`). It stays required here. The first was 0.20.0. The
second (`sase-274`) is due January 4.

## Rules for every worker

- Explore sase, bob-cli and sase-bob as requested in `dev-6a`.
- Never edit files in Bryan's Bob vault. Read-only `bob query` is fine.
- Open every other repo with `/sase_repo` and read its `AGENTS.md` first. The checks are
  in `gh:bbugyi200/bugyi-chops`, beside `src/bugyi_chops/release_watch.py`, which is the
  model for both.
- Run `just lint` and `just test` in bugyi-chops and `sase tool run check` where
  available. Read sase's `docs_writing.md` before editing docs and `lint_and_test.md`
  before finishing.
- The checks only read. They never merge, tag, push or start a workflow. Anything they
  can't read is a `check_error`, never "nothing found".
- Epic workers don't create beads. Write a `PROPOSED FOLLOW-UP:` note on your phase
  bead.

## Phases

### blockers: A check that finds what blocks SASE's releases

- **Share first.** Extract the GitHub reader, standing task and run lookup and
  `undecided` result from `release_watch.py`. Keep bob-cli's findings and item names.
- **Configuration.** The job's `vars` name each repository with its gates, its PyPI
  package and its limits, so a limit is one line to change. Reject unknown keys and bad
  values before any request.
- **Red main branch.** One finding per gate. Count completed runs on the default branch,
  excluding `pull_request` events. Find the newest green run first, then count the
  failures after it. The gate is red since the first of them. Cancelled runs say
  nothing: many Master Gate runs are cancelled at their time limit (`sase-2a5`).
- **Full CI** (`decisions:ci-two-speed-split`). In `full.yml`, match the `full /` jobs
  to blocking `ci.yml` checks in the target's `.github/release-qualification.json`. All
  must pass in one run. Ignore advisory failures. Look back at most 60 runs.
- With no green in view, use the observed failures as a lower bound. Keep the item
  stable as the window moves. Missing history alone proves neither failure nor recovery.
- **Stuck release.** The release PR (`release-please--*` or `release-plz-*`) has waited
  since it was opened or since the last release, whichever is later.
- **Missing from PyPI.** Check the newest release tag against that exact version on PyPI
  (`sase-core-rs` for sase-core). Include tagged drafts (using `created_at` when
  `published_at` is null). SASE only publishes the GitHub release after PyPI
  confirmation, so `releases/latest` misses failed uploads. Skip abandoned drafts
  (`[ABANDONED]` title prefix or `abandoned` asset). After 12 hours, count a 404,
  missing unyanked wheel or sdist, a `sase` draft still unpublished, or for
  `sase-core-rs` any missing or yanked file from `EXPECTED_DIST_SUFFIXES` in its
  `release-plz.yml` at that tag.
- **Stable items.** Use the last green commit or release, as in
  `sase Master Gate after a0d270c2b5`. A new problem gets a fresh count of misses.
- **Evidence.** Include the item name even for a single finding, the failing jobs,
  duration, count and newest run URL. The saved Bob block then identifies the items
  before SASE writes the verdict.
- **One proposal.** Report all findings, even those in `context.set_aside`. Propose once
  without an `item` if any are eligible. SASE filters the evidence to eligible items.
- **Give a repair time to show.** For a finding still present after an unjudged `done`
  run (no stored `run_verdict` yet) that worked on it, allow its limit again, capped at
  30 hours from close. While waiting, report `undecided` with a reason and omit findings
  and proposals. End the wait on recovery. A different problem alone never extends it.
- **Always plan.** Both new jobs require `vars.plan_macros` to be exactly
  `"#grill:gpt-6.3-astra,gemini-4-neon-xhigh #plan"`. Reject anything else before any
  request, including `#plan` alone or an added `%auto`. Append it once to the recipe.
  Only `release_watch` may omit it (the default); if set there, enforce the same value.
- **Past repairs.** Fill in the standing bead ID in both recipes when the task exists
  (omit the log hint during a dry run before creation). If the installed SASE lacks
  `standing log` (`sase-2ax.1.5`), offer
  `sase bead read <id> -r "Look up earlier runs"`.

The recipe, with the evidence added by sase-bob as quoted data:

```text
Something blocks the next releases of SASE's packages. Plan the repair of everything that
the check found.

1. You can look up earlier repairs, missed items and commits in `sase standing log <id>`.
2. For CI failures, compare several runs. A cancelled job can hide the one that failed.
3. Check open beads. Reuse matching beads and leave active repairs to their agents.
4. Name the cause, repository and fix for each blocker. If it cleared, plan only
   verification and say what fixed it. Wait for review and human approval before acting.
5. Never skip or weaken a test. Prove each reported problem cleared. For CI, check the
   affected jobs on a commit containing the fix. For sase, follow "Waiting for one
   commit" in docs/contribute/release-train.md through /sase_monitor. For a stuck PR
   or missing upload, recheck the PR or PyPI. Close only the work you verified.
   Record a Bob return before closing your bead.

Never merge a release PR, edit a version, or create a tag.
```

- **Tests.** Replay small fixtures for the periods above and reproduce the counts. Cover
  cancellations, `pull_request` exclusion, no green in view, grace expiry,
  already-judged runs, mixed eligible and set-aside findings, all set aside, a tagged
  draft, partial or yanked PyPI uploads, bad macros and unreadable GitHub, PyPI or SASE
  responses. Keep bob-cli's existing tests passing.
- Describe the check in the README. Put a live dry run and its run time on your phase
  bead. It must stay under a minute.

### weekly: A check that says when sase's weekly release is due

- **Due.** The last published release is at least seven New York calendar days old and
  the release PR is open. The first check after midnight can propose
  `release after <last tag>`. Use the same review and log rules as `blockers`.
- **Evidence.** Give the age, proposed version, PR, waiting commit count and newest
  green Full CI run, or say none was green in the window.

```text
sase is due for its weekly release. Plan the next one, and ship it once the plan is approved.

1. Follow docs/contribute/release-train.md and the memory decisions:frozen-commit-releases.
2. Optional background: `sase standing log <id>` lists earlier releases. sase-264 has the
   first one that shipped a frozen commit.
3. Check open beads and in-flight releases. Coordinate with active agents. Never start
   a second cut. For the second frozen release, include sase-274's acceptance checks.
4. Plan the version, full SHA, omissions and warnings from `tools/release_cut plan`,
   blockers and repairs. Recheck the candidate after approval.
5. Freeze through /sase_gate and rehearse that SHA through /sase_monitor. Only after
   qualify and exercise pass, ask for a publish gate covering the same SHA, tag and
   retries. Follow the runbook's steward disable and re-enable steps.
6. Land copy-back and attach proof to your bead and any release bead you complete.
   Record a Bob return before closing. Return partial if any proof is missing.

Never merge the release PR.
```

- In sase, add a short paragraph to `docs/contribute/release-train.md`: which standing
  task starts a release, which one repairs blockers, and that a person still approves
  each freeze and publish.
- **Tests.** Cover midnight, a clock change, no release PR, a release that appeared
  since the check, and each invalid review setting.

> [!decision] weekly_release = no Close this phase without a change. `switch-on` then
> sets up only the first standing task.

### next-run: A finished run no longer holds up the next one

Today a task awaiting review blocks that job's next run. This change applies to every
standing task reviewed through Bob, including bob-cli's release task.

- Let only sase-bob's `standing_review.py` opt into this rule in `add.py`. Under the
  existing lock, skip an untagged task only when its single linked agent note is in
  `review` or `review_thin` with no `change_request`, no `next` superseding run and no
  `stopping_runs`, and that linked run is closed `done` for this standing bead. Keep
  scanning for other matches. Tagged, draft, active, `declined`, `failed`, `dropped`,
  canceled or unreadable tasks still count. Manual `sase bob add` keeps its current
  behavior.
- Preserve the `unjudged_bead` check in `src/sase/axe/standing_launch.py`. In
  `src/sase/axe/standing_reviewed.py`, ignore any redo bead whose `derives-from` chain
  starts at a bead created before `run.started_at`, so a redo on an older task is never
  judged under a newer run's items.
- Correct the text that describes the old rule: sase's
  `docs/reference/work-units/standing-tasks.md`, `docs/contribute/plugin-api.md` and the
  docstring in `src/sase/standing_review.py`, and sase-bob's `docs/dispatch.md` and
  `docs/commands.md`.
- **Tests.** A finished task and a new finding give a second task. A further check finds
  the active one even if the finished one comes first. A `declined` or `running` note
  still blocks even if its bead closed `done`. An unjudged run blocks launch. A redo
  waits for an active run, a pending redo blocks a new run, and a redo of an older task
  is never judged against a newer run's items. Check that each verdict names the right
  items.

> [!decision] next_run = no Close this phase without a change. Each new repair then
> waits until you have closed the Obsidian task of the last one.

### switch-on: Turn on the approved tasks and watch the first run

- **Configure.** In chezmoi's `home/dot_config/sase/sase_athena.yml`, add the approved
  jobs to `run_every` for project `sase` with `runs.review: each`. Update the routine
  description.

  | Job                | Key                | Every | Runs per day |
  | ------------------ | ------------------ | ----- | ------------ |
  | `release_blockers` | `release-blockers` | 1 h   | 2            |
  | `weekly_release`   | `weekly-release`   | 3 h   | 1            |

  Set `standing_key` to match each job's key and set
  `plan_macros: "#grill:gpt-6.3-astra,gemini-4-neon-xhigh #plan"` on each.

- **Before you ask,** dry-run each changed job. With fixtures, pass its complete Bob
  block through sase-bob's analyzer. Verify `#for(<standing-id>, keep=true)`, both
  reviewers in order, plan mode and no automatic approval. Evidence must stay inert.
- **Ask once.** After the earlier phases land, stage one `/sase_gate` on athena and
  submit an explicit `commit` declaration for `chezmoi` in `/sase_final`
  (`decisions:handoffs-end-through-host-completion`) so the gate's
  `chezmoi update -a --force` pulls the new config. Have the gate update sase, sase-bob
  and bugyi-chops, apply chezmoi, create any missing approved standing tasks with
  `sase standing new ... -y` and the titles above, then restart the scheduler
  (`decisions:global-install-is-human-only`). Explain each step and reuse existing tasks
  on retry.
- **Prove it on athena,** waiting through `/sase_monitor`:
  - `sase standing check <id>` gives the right answer for each enabled task.
  - The first eligible tick creates one task in `sase.md` per triggered standing task. A
    repeat tick creates no duplicate. Trace its agent through both reviewers to a
    pending human plan gate with both sets of notes.
  - If nothing is blocked, use the weekly task when due. If that is off or has no PR,
    replay a failure with a fake Bob client and record that live proof is pending. Never
    break a branch to cause a run.
- Put the IDs, job runs and links on your phase bead.

> [!decision] bob_cli_plans Give bob-cli's `release_watch` job the same `plan_macros`.
> Keep publication on its daily train (`decisions:bob-cli-releases-ride-a-daily-train`).

> [!decision] bob_cli_plans = no Leave bob-cli's job as it is.

## Landing

The land agent checks the approved tasks on athena and the first run's links, reviewer
notes and human approval gate. It needn't wait for the repair or release to finish.
Triage `PROPOSED FOLLOW-UP:` notes. If the weekly task is enabled and `sase-274` is
still open, add its ID there.

Before it closes this epic, it records the return for the sponsoring bead:

```bash
sase bead return dev-6a -o done \
  -s "<one line naming only the tasks enabled and verified>" \
  -v "Run sase standing to see the release tasks. Open the newest run in sase.md and check its plan and reviewers." \
  -e <this plan's plan: ref>
```

If a part is missing, it returns `partial` and says which.

## Left out

- **CI notifications stay.** `ci_watch` still tells you when a branch turns red. Once
  the repairs work, you may want to quiet it.
- **Two more packages are stuck.** The release PRs of `sase-research-artifacts` and
  `sase-listen` have been open since October, because nothing merges them. Merging them
  needs a change to `ci_watch`, not a repair.
- **`sase-nvim`** has no CI and no releases.

## Main risks

| Risk                                                | What limits it                                                                           |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Too many plans to approve                           | The 12-hour limit, one run at a time per task, and a daily limit                         |
| A good repair counts as a miss, because others push | One green run is enough, and each repair gets time to show it                            |
| A repair duplicates another agent's work            | The recipe searches open beads first, and the plan says who is already on it             |
| A run skips review                                  | The job requires both reviewers and `#plan`. Rollout checks the resulting approval gate. |
| The weekly agent publishes something you didn't see | The freeze and the publish each need your approval, and a rehearsal can't publish        |

## Background

These belong to the sase project. Read them with
`sase artifact read -p sase <ref> "<why>"`:

- `plan:202612/standing_tasks.md`: how standing tasks work. It lists both of these tasks
  under "Later".
- `plan:202701/standing_run_log.md`: the log of earlier runs that the recipes point to.
