---
tier: epic
title: Start a task's approved tale with sase bead work
goal: '`sase bead work <plan>` starts one coder for a tale that names a task bead,
  never a second one beside an agent already on that bead, and the task''s Agent Card
  in Bob follows that coder to Review.

  '
phases:
- id: route
  title: Launch a tale's coder from sase bead work
  depends_on: []
  size: medium
  description: 'route: in sase, send tale plan files to the direct-approval launcher,
    with bead checks, a summary, JSON, tests and docs.'
- id: resume
  title: Let bob resume a declined run that returned nothing
  depends_on: []
  size: small
  description: 'resume: in bob-cli, accept `bob agents update --resume` on a declined
    agent note without an outcome, and say so in the help.'
- id: card
  title: Make the Agent Card follow the new coder
  depends_on:
  - resume
  size: medium
  description: 'card: in sase-bob, move a running or coderless declined card to the
    agent that took its bead over.'
decisions:
  unreviewed:
    ask: Should `sase bead work` also start a tale that was never approved?
    choices:
      approve: Approves it with its default answers and starts the coder, as an epic
        file does
      refuse: Starts nothing and names `sase plan approve`; only approved tales launch
    default: approve
    why: Epic files already work this way, and the summary says so before you confirm
    answer: approve
  replan_hint:
    ask: Should `sase bead work <task-id>` point out an approved tale before planning
      again?
    default: true
    why: In the example, a second planner started 19 minutes after the plan was approved
    answer: true
proposed_by: bbugyi200.athena.dev-50--review
proposed_with: codex/gpt-6.3-astra
parent_bead: dev-50
decided_by: reviewer
decided_via: tui
create_time: 2026-12-31 14:20:08
status: done
bead_id: dev-50.1
---

- **PROMPT:** [prompts/202612/bead_work_tale_plans.md](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202612/bead_work_tale_plans.md)
- **BEAD:** [dev-50.1](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-50/dev-50.1.md)

# Start a task's approved tale with `sase bead work`

## Result

```text
❯ sase bead work ~/.sase/plans/202612/stats_range_yesterday.md
Tale plan  Accept yesterday as a --range value
  task    sase-2a8 · in progress · Bob task
  plan    plan:202612/stats_range_yesterday.md · approved 37m ago
  before  no coder found
  coder   new agent on sase-2a8 · %model:@small
Launch this agent? [y/N]
```

If an agent already has the task, nothing starts, and the command says who has it:

```text
Task sase-2a8 is already running as 1px (queued); no agent was launched.
```

Today both cases end with `plan-file bead work requires tier: epic or legend`.

## What happened in the attached example

Checked on athena on 2026-12-31:

| Time  | Event                                                                            |
| ----- | -------------------------------------------------------------------------------- |
| 13:26 | The tale for `sase-2a8` is approved. No coder of that approval can be found now. |
| 13:45 | A new `sase-2a8` agent starts with the planning prompt again, then ends.         |
| 13:48 | Bryan starts `1px` by hand with `%id(bead=sase-2a8)` and a typed "implement it". |
| 14:00 | `1px` is queued. The Agent Card still says `running` for the dead `sase-2a8`.    |

Three facts from it shape this plan:

1. **SASE can already do most of this.** `sase plan approve <file> --dry-run` offers a
   replacement coder for this plan, with the right project, model and bead. The new
   route reuses that code.
2. **It does not see `1px`.** For an anonymous claimer, `check_bead_takeover` allowed
   takeover because the assignee was stranded. The lookup by launch bead in
   `sase bead work <task-id>` did find `1px`.
3. **The card can stay on the dead agent.** While the request is `launched` and the
   planner's verdict stays `unknown`, harvest skips the new worker. It credits a
   different session's return only for a failed request or a worker verdict of `failed`,
   `finalizer_failed` or `settled`. An isolated check of `_map_plan` with a synthetic
   closed task and a replacement's return confirmed that `unknown` led to no returner
   lookup or card write. The real `1px` return was never tested.

## Rules for the whole epic

- Work in `sase`, `bob-cli` and `sase-bob` through `/sase_repo`, and run the
  `sase memory read -p <project> AGENTS.md` command that it prints. Read
  `lint_and_test.md`, `cli_rules.md` and `docs_writing.md` for sase, and
  `compiling_bob.md` and `docs.md` for bob-cli.
- Never edit files in the Bob vault. Never launch, stop or close `sase-2a8`, `1px` or
  any other real agent or bead as a test. `--dry-run` on real plans is fine.
- Follow `decisions:live-bead-not-snapshot` and `decisions:canceled-bead-stops-agents`.
  Check the live task and keep cancellation protection through submission and claim.
- `decisions:rust-core-required`: this adds no new domain rule. The takeover rule stays
  in sase-core, and the phases only call it.

## Phase `route` — sase

### Which files it takes

- `tier: tale` goes to the new route. Epic and legend files behave exactly as today.
- Keep the existing file versus bead-ID dispatch. For a file target, prefer an existing
  path. Resolve `plan:202612/x.md` and `202612/x.md` with the shared plan resolver,
  preserving the extension and reporting ambiguous candidates. Use
  `locate_plan_candidates` for name lookup. It strips `.md` before trying a ref and can
  lose ambiguity. Report missing plans explicitly. A bare name without `.md` that names
  no file stays a bead ID.
- Use the approved archive for the coder's plan, model and accepted answers when the
  approval committed a copy. Match its proposal for gate and coder history by project,
  task and archive ref. A receipt or gate may point to a different month from the
  proposal. A matching filename alone proves nothing. A conflicting receipt must never
  direct this launch or be overwritten (`receipt_path_for` keys on shard and stem).
- With no local history, verify the committed tale and sponsor in the owning project's
  archive, using the task's derived approval link or the approval history checked by
  `sdd/approved_plan_archive.py`. The link can lag. A repair can copy an unapproved
  proposal into that store. Refuse an unverifiable archive copy with a diagnostic.

### Checks, in this order, before anything is written

Get the facts from `resolve_plan_target`. Pass the resolved project to direct approval
and use its bead store throughout. Committed plans can lack `project:`, and direct
approval alone can fall back to the caller's project. Refuse an unresolved or
conflicting project. A dry run does the same checks.

| Situation                                                         | Answer                                                          |
| ----------------------------------------------------------------- | --------------------------------------------------------------- |
| The plan waits for approval                                       | Refuse: `sase plan approve <name>`, which also starts its coder |
| It names no bead, or a phase or epic bead                         | Refuse: `sase plan approve <file>`                              |
| The bead is missing or unreadable                                 | Refuse and say which                                            |
| The bead is closed                                                | Refuse, say how it closed, and name `sase bead open <id>`       |
| A ready scheduler run needs approval                              | Point to `sase bead work <run-id>` without approving the run    |
| Task launch would refuse it (blockers, status, scheduler-managed) | The same message and exit code as `sase bead work <task-id>`    |
| Ownership is blocked or cannot be verified                        | Refuse with the reason, exit 1                                  |
| An agent launched for the bead runs, waits or is queued           | `already_running`, exit 0, with its name                        |
| `refuse_held_bead` refuses                                        | Its message, exit 1                                             |
| The plan was rejected, canceled or sent back                      | The refusal that `sase plan approve` gives                      |

- Share the ordinary task eligibility checks in `launch_task_bead_work`, including exit
  2 for blockers. Keep run approval and task prompt compilation on the ID path. Bob, bug
  and feature tasks all qualify.
- Reuse the selection behind `preview_bead_work_launch_selection`. Its wrapper checks
  forced names in a task prompt that a coder does not have. Pass `task_work_slots`, the
  current assignee map and **`task=task_launch(task_id, None)`** to the shared selection
  logic. That last argument enables `other_running_targets`, which finds `1px`. Report
  the actual preserved or held names, even with a stale assignee. Skip cleanup entirely.
  Keep this lookup read-only even on registry drift, where `select_bead_work_launch` can
  currently rebuild the registry.
- For a real launch, take the same project lock as task-ID work (`epic_plan_launch_lock`
  on the owning project's root), outside the existing approval or recovery receipt lock.
  Re-read the plan, gate and live task after confirmation. Check eligibility, ownership
  and `refuse_held_bead` again before any approval writes and recheck before spawning.
  Stop on an intervening change to the confirmed plan, task or answers. A worker that
  appeared meanwhile gives the same no-launch result. Preserve the runner's takeover and
  close checks. A dry run never takes a write lock.

### Launch

- Scope the changes to a `DirectApprovalRequest` from bead work, for example with
  `bead_decides`. Keep `sase plan approve` unchanged. Validate the tale and model on
  both paths. Keep pending gates and prior refusals out of the unreviewed path.
- Route approved tales through `execute_coder_recovery` without restamping decisions or
  archiving. Bypassing `already_committed` alone would fall through to new approval.
  `evaluate_approval_recovery` returns `None` without a local receipt or handled gate,
  so supply a `CoderRecovery` with the verified archive ref in that case. Preserve the
  original plan argument for approvals that launched without committing.
- In `_resolve_recovery` and the locked `_refuse_if_recovered`, let an eligible, open
  task override `succeeded` (including plan status `done`). Name any prior coder and
  tell the new one to check what landed first. A takeover notice only appears when
  ownership actually changes. Live coder evidence still prevents launch.
- Carry the verified task ID in the preview, the real `%id` and every fallback or retry,
  including `%id(code, session=…, bead=…)` as in `bind_plan_coders`. Direct approval
  sets `SASE_PLAN`, so automatic binding skips it. Stop if the fallback would drop or
  change the bead. Preserve `--wait` and session inheritance.
- Check `DirectApprovalOutcome.incomplete` and the returned coder. A launch error or
  concurrent gate answer must never print success. Report any approval already saved,
  warnings and how to retry safely. Retrying a saved approval uses recovery.

> [!decision] unreviewed = approve A tale without a review goes through
> `execute_direct_approval`, which stamps the default answers, commits the plan and
> starts the coder. The summary's plan line then reads
> `not approved yet · launching approves it`, and lists each default answer.

> [!decision] unreviewed = refuse Refuse such a tale and name
> `sase plan approve <file>`.

### Options

- `-n`, `-j`, `-y`, `-Y` and `-w/--wait` work. `-j` implies `-Y` as today, and `-y` and
  `-Y` mean the same here. Only a real launch needs confirmation. Without one of those
  three confirmation overrides, non-interactive launch refuses.
- `--capacity`, `--weight`, `--parent`, `--artifacts-dir` and `--cl-name` are refused
  with "only applies to an epic or legend plan". `--no-push` is refused only when the
  launch would have to commit the plan.
- Bypass `finish_epic_launch` for tales on both success and error.
- A run inside an agent stays refused, except `--dry-run`.
- JSON: `ok`, `mode: "plan_file"`, `tier: "tale"`, `dry_run`, `task_id`, `plan`,
  `agent_name`, `launch_state` (`launched`, `already_running`, `declined`, `dry_run`),
  `launched`, `workspace_num`, `project`. A failure has `ok: false` and `error`. Only an
  actual launch sets `launched: true`. A preview that finds a worker reports
  `dry_run: true`, `already_running` and its name. Keep one object per processed target
  and stop at the first error.

> [!decision] replan_hint `sase bead work <task-id>` prints one more line in its summary
> and dry run when the task has an approved tale:
> `This task has an approved plan. To implement it instead: sase bead work plan:202612/x.md`.
> Take it from the first verified `tier == "tale"` result of `approved_plans_for_detail`
> using the task's own plan roots and links. Skip unavailable copies and multi-phase
> plans. A failed lookup prints nothing and never blocks launch.

### Code, tests, docs

- Put the route in a new module beside `cli_work_from_plan.py`. `work_from_plan_file`
  and `cli_work_entry.py` only dispatch to it.
- Tests, with the fixtures in `tests/_plan_coder_helpers.py` and
  `tests/_plan_direct_approval_recovery_helpers.py`:
  - every row of the table, each with nothing written and nothing launched;
  - a queued agent under another name with a stale assignee (the `1px` case), registry
    drift during preview, and a worker or cancellation appearing after confirmation;
  - approved with a coder that never started, failed, or finished with the bead open;
  - a dismissed planner, a joinable one and a failed session attach, checking the task
    and wait in the submitted prompts. Cover a failed launch followed by a retry;
  - a path, a `plan:` ref, a shard path, missing and ambiguous selectors, and an
    approved archive with no local history. Include a conflicting local copy, a
    different caller project and a non-default accepted answer that must survive;
  - the selected `unreviewed` and `replan_hint` behavior, confirmation and decline,
    non-interactive JSON, and a mixed `tale.md epic.md task-id` command;
  - epic and legend files and `sase plan approve` unchanged.
- Docs: `docs/reference/work-units/bead-work.md` gets a "Tale plan files" section.
  Correct the sentences in `plan-cli.md` and `plans.md` that say plan files must be
  epics or legends. Update the parser's description, `TARGET` help and examples, then
  run `just fix`. Finish with `sase tool run check`.

## Phase `resume` — bob-cli

A card says `Declined · plan committed without coder` when Bryan approves a tale without
starting its coder. Starting that coder later is an ordinary use of this feature, but
`bob agents update --resume` accepts only `failed`.

- In `validate_resume` (`src/native/agents/note.rs`), also accept `declined` when the
  note has no `outcome`. An agent that declined the task has one, and stays refused with
  a message that says so. Every other guard stays: request, logged, replaced, change
  request, dropped.
- It clears and appends the same things as a resume from `failed`.
- In `src/native/agents/cli.rs`, update the long help, the `--resume` option help and
  the refusals that say only failed runs resume. Include the phrase
  `declined without an outcome` in the option help for the support check in `card`.
- Tests in `dispatch_tests.rs`: declined without an outcome resumes, and repeating it
  changes nothing; declined with an outcome, logged, dropped and replaced are refused.
- Update the `--resume` row, the state paragraph and the error table in
  `docs/agents.md`, then run `just docs-gen`, `just docs-check` and
  `sase tool run check`. Leave versions and `CHANGELOG.md` untouched per
  `decisions:bob-cli-releases-ride-a-daily-train`.

## Phase `card` — sase-bob

Limit the new paths to the current single-worker request in direct or plan mode. Keep
the existing cancellation, duplicate, privacy and generation checks. Respect
`decisions:machine-owns-agent-request` and `decisions:agent-log-keeps-earlier-runs`.
Swarms, research, child epics, failed-card correction and dropped, logged or replaced
cards keep their rules.

1. **Running, queued or needs-you card.** In `_harvest_one`, check for a replacement
   before mapping the old worker. Currently only `failed` reaches `_follow_new_run`. For
   `launched`, require an `in_progress` bead, a different assignee session and a new,
   uniquely live run whose own metadata names this bead. An active card by itself cannot
   prove an interrupted resume (`_at_work` would bypass the liveness check). Update the
   card without `--resume`. After a successful write, compare against the current
   `launched` request, keep its state, record `worker_agent` and `worker_run` and set
   `first_worker` once as `take_over` does. Follow the new worker's host verdict.
2. **Coderless approval.** Only a `declined` card marked `plan committed without coder`
   with no outcome qualifies. A declined return always rules out resuming. The ledger
   stores the marker in `note_reason`. Allow a proven new live worker to resume the
   card. Check `_is_followed`, `_is_interrupted_attach`, `_harvest_one`, `_may_resume`
   and `agents_to_follow`. The assignee may still be the planner's session. If its exact
   name returns the old planner, check the session's `latest_turn` for a new member on
   this bead. Write the card first with `--resume`, then use `take_over` with the actual
   expected state. It currently hardcodes `S.FAILED` as well as calling
   `_current_failed`. Keep `resume_swarm` restricted to failed runs. Make a retry safe
   even after `_write_note` has cleared `note_reason` but before the worker changed.
3. **The coder finished between ticks.** For a launched request with an `unknown`
   worker, let `_credit_returner` check a return from the new assignee's session.
   Require `recorded_by`, `run` and matching run metadata for this bead. Also check for
   a new return on a coderless card even when the bead has already closed or the coder
   joined the original session. The live-only check and
   `_return_agent_name(..., exclude=worker_name)` miss those cases. Wait for the
   returning worker to settle and apply the usual return, evidence and answer checks.
   For `declined`, add a narrowly guarded ledger correction for this coderless case.
   `REQUEST_FLOW` currently permits only Drop from `declined`. Never report a finished
   worker as running just to change states.
4. **Claim by bead.** In `claim_bead.py`, exempt only the proven coderless case from
   `_is_declined`. Preserve the refusals for a declined return and an unexplained
   decline in the ledger or note. Apply the same eligibility and support checks in
   `_may_resume_card`, `needs_resume` and `_resume_card_and_ledger`, including the
   expected state for `ledger.annotate`.

- In `gateway.py`, check for `--resume` and the full phrase from `resume` after
  normalizing whitespace in `bob agents update --help`. Older versions already say
  `declined` under `--outcome` and `--reason`. On an old or unrecognized Bob leave
  coderless cards alone and preserve existing failed-card support.
- Tests in `tests/test_takeover.py` and `tests/test_claim_bead.py`. Write the failing
  one first. In the harness the planner stays `unknown`, a replacement takes the bead,
  returns and closes, and the card reaches Review only after settlement. Repeat with no
  intermediate tick. Cover both starting states, same-session coders, a crash between
  card and ledger, a mismatched run or bead and a real declined return. Update
  `tests/fakes/fake_vault.py` to model both versions of the help and guard.
- Docs: "A new agent takes over", the host verdict table and "Plan requests" in
  `docs/dispatch.md`, and the `declined` refusal in `docs/commands.md`. Finish with
  `sase tool run check`.

## Landing

The land agent checks the three parts together:

1. Verify the command loads the changed sase checkout. Run
   `sase bead work <plan> --dry-run` by path and by `plan:` ref, and once with `-j`. Use
   an open task with an approved tale, or an isolated fixture if none is available. If
   `sase-2a8` is still open, its preview must name `1px` while that agent is active.
2. Compare an epic file preview with installed sase, both with `--dry-run`.
3. Run the sase-bob takeover tests. They use a fake vault. Separately verify the support
   probe against `bob agents update --help` from the landed bob-cli build and exercise
   the resume through that binary against a disposable test vault only.

Then record the return of the sponsoring Bob bead **before** closing this epic:

```bash
sase bead return dev-50 -o done \
  -s '`sase bead work <plan>` starts the coder of a tale that names a task bead, and the Agent Card follows it' \
  -v 'Run `sase bead work <approved tale> --dry-run`, then without --dry-run, and watch the task card go from Running to Review' \
  -e <sase commit SHA> -e <bob-cli commit SHA> -e <sase-bob commit SHA>
```

## Not in this plan

- The shared takeover check can miss an agent queued under another name. The runner
  checks ownership again at claim time. Fixing the gap for `sase plan approve` and a
  typed `%id(bead=…)` belongs to `dev-51`.
- No `--model` or `--capacity` for a tale. Where `sase plan approve` accepts the plan,
  `-m <model>` selects a coder model.
