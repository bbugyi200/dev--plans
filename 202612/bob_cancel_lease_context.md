---
tier: tale
size: medium
title: Let sase-bob's bead writes land, so the migrate task can start on apollo
goal:
  A canceled or logged Bob run settles again on every machine. dev-3b settles on apollo,
  and the migrate task's next agent starts there by itself.
decisions:
  doctor_check:
    ask: Should `sase bob doctor` warn when a run has been stopping for over 15 minutes?
    choices:
      warn: Dispatch remembers when it first saw each stop and doctor names overdue runs
      skip: Only the fix lands and a future stuck run still reads as an ordinary wait
    default: warn
    why: love-7 has been stuck since Dec 27 while doctor reported 0 errors
    answer: warn
proposed_by: bbugyi200.athena.dev-3l--review
proposed_with: codex/gpt-6.3-astra
bead: dev-3l
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 10:08:02
status: wip
---

- **BEAD:**
  [dev-3l](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-3l/README.md)

# Let sase-bob's bead writes land, so the migrate task can start on apollo

## Answer to the question

**The migrate task is waiting on apollo. No new agent is queued.** Apollo sees the tag
and reports `waiting for dev-3b to stop on apollo`. dev-3b is the task's first run. It
failed on 2026-12-28 and was logged at 09:15 EST on 2026-12-29. None of its agents is
running. Fixing publication lets the existing tag go through normal intake again.

## What goes wrong

1. Logging a run asks its owner, apollo, to cancel its open bead and stop its agents.
   `LogDesk` in `logged_runs.py` then asks Bob to stamp `log_settled_at` on the note.
   `intake.py` checks for unsettled runs **before** it qualifies or reserves the next
   tag (`decisions:agent-log-keeps-earlier-runs`,
   `decisions:machine-owns-agent-request`).
2. `SaseBeadCancels.cancel` in `src/bob_sase/sase_api.py` opens a leased store, but
   drops the lease's ownership context (`_context`). `cancel_in_store` then writes with
   `mutation_origin="machine"` and no `operation_context`.
3. Without a context, SASE has to infer the lease from the checkout marker. The marker
   says `dev`, so SASE looks for `~/.sase/projects/dev/dev.sase`. The lease is recorded
   in `gh_bbugyi200__dev/gh_bbugyi200__dev.sase`. A read-only probe on athena and apollo
   found no project file under the short name for any of the five GitHub projects tried
   (dev, love, bob-cli, sase, body).
4. SASE refuses the commit with
   `WorkspaceOwnershipError: machine mutation refused … checkout has no matching live workspace claim`.
   `auto_commit_bead_store` logs that and returns `False`. The mutation context manager
   lets the caller continue with the close event still uncommitted.
5. On later ticks dev-3b already reads as canceled, so nothing commits it. Only the push
   is retried. Integration refuses with
   `needs integration but has tracked worktree changes`.
6. SASE's recovery stashes the leftover file every 9 minutes or so. The next tick closes
   the bead again, and the loop restarts.

### Evidence on apollo, 2026-12-29

- In `dispatch.sqlite` the migrate observation is `anchored` with reason
  `stops:dev-3b\tapollo`. The first request is `failed`. The love-7 request is `held`
  from `drafted` with no claim. Both have `bead_settled = canceling`. Their last updates
  were 14:15:59 UTC on Dec 29 and 00:26:34 UTC on Dec 28 respectively.
- Both clones show only their own modified event stream. The dev clone was 18 commits
  behind `origin/main` and love was level with it. Love had about 250 recovery stashes.
- `dev-3b` has no `issue_closed` event on the remote. The event is in the leased
  checkout's worktree and in its recovery stashes.
- The claim log shows that the lease was held during a refused commit.
- Athena's dispatch log has 46 of the same refusals, so this is not only apollo.

In sase-bob, `draft_in_store`, `attach_in_store`, `update_task_in_store`,
`remind_done_in_store` and `copy_notes_in_store` pass the context. Six writers drop it.
They are `cancel_in_store`, `close_in_store`, `assign_in_progress_in_store`,
`complete_verified_research_in_store`, `ready_in_store` and `add_late_links_in_store`.
The other context-free calls to `bead_store_mutation` only read.

The tests missed it because their `_opener_for` store yields `None` as its context and
is in-tree, where SASE never reaches the ownership check.

## Where to work

The code is in the `sase-bob` repository. Open it with `/sase_repo`
(`sase repo open sase-bob -r "<why>"`) and use only the path that prints. Nothing
changes in the `dev` repository. Never edit the Bob vault, the dispatch ledger, or a
beads checkout by hand.

## Changes in sase-bob

### 1. Pass the lease context to all six writers

Make these changes in `src/bob_sase/sase_api.py`.

- Give each of the six functions a keyword `operation_context: Any | None = None`, like
  their siblings, and pass it to `bead_store_mutation`.
- In `SaseBeadCancels.cancel`, pass the context from `self._open_store(project)` to
  `cancel_in_store`.
- In `SaseBeads.close`, `assign_in_progress`, `complete_verified_research` and
  `hand_to_triage`, call the existing `_changing` helper, which passes the context and
  already does what `_writing` does. Keep their operation names and convergence hints.
- `SaseBeads.add_late_links` must also pass the context. Keep its error mapping and
  invalidate cached reads on writes and exceptions, leaving a successful no-op alone.
- `_in_project_store` then serves reads only. Say so in a docstring.

### 2. Commit what an earlier attempt left behind

**Logged run (dev-3b).** In `cancel_in_store`, keep `bead_event_origin("bridge")` and
`mutation.commit` for a new close. For a prior canceled close, asking the mutation to
commit again has no effect because SASE requires `project.mutation_changed`. Like
`_publish_note`, call `auto_commit_bead_store` with the cancel message, `cwd=checkout`,
`push_after_commit=False`, `mutation_origin="machine"` and the lease context. Keep the
lease through publication. Let `_publish` integrate any upstream changes **after** the
local commit. A clean retry should still push an unpublished commit without adding
another event or commit. Leave other resolutions alone.

**Unclaimed draft (love-7).** `CancelDesk._finish` calls `preclaim.recover` before
`cancel_in_store`. For a recorded draft ID, `SaseBeads.bead(fresh=True)` requires a
successful refresh. Unlike the best-effort refresh in `machine_store`, that read raises
on tracked changes even when the clone is current. A repair only in `cancel_in_store`
would leave this path waiting for a recovery stash.

Allow the canceling draft's recovery path to commit the existing close locally before
retrying that refresh. Limit this to a confirmed cancellation with a recorded ID. Under
the lease and store lock, recheck the unique unused draft with `withdrawal_target`, its
exact ID and canceled resolution. Defer on any mismatch or unrelated edits. Pass
`already_locked=True` to the commit helper when holding the Git write lock. Never create
a close in this step. Still require a successful fresh read, the original claim and link
checks and normal cancel publication before withdrawal. Keep ordinary fresh reads,
including launch checks, strict and free of repair writes.

**Both paths.** `auto_commit_bead_store` returns false for both a clean retry and a
failed commit. In SASE's `bead/_sync_publication.py` a busy sync worker can yield
`pushed=True` when the old `HEAD` is upstream, even with a dirty event stream. For a
Git-backed separate store, check `sase.bead.sync.bead_state_is_clean(beads_dir)` before
accepting publication of either a new or recovered close. A dirty store or failed push
must keep the cancel pending. Preserve local agent stopping and return `remaining=True`
or defer on error, even if the agent check finds nothing. Neither desk may settle the
request on that result. Preserve in-tree and no-remote behavior and the existing
handling of beads closed independently by agents.

### 3. Doctor names a run that will not stop

> [!decision] doctor_check = warn

- Add `dispatch.stopping` beside `dispatch.logged_runs` in `src/bob_sase/health.py`.
  Warn after more than 15 minutes observed in `bead_settled = canceling`, including
  terminal requests like dev-3b. Name the bead (or request if unbound), give the first
  observation in UTC and point to the `bob_dispatch` log.
- `Ledger.annotate` advances `updated_at` on unrelated writes, including grant recovery.
  `cancel_seen_at` precedes confirmation and can be absent on logged runs. Instead, at
  the end of `tick._cancels_stage`, keep a small ledger `meta` map of request IDs to
  first observation times using `ledger.now()`. Preserve times across passes, include
  existing stops on first sight, prune settled IDs and write only on change.
- Gather the facts beside `lost_runs` in `harvest.dispatch_status`. Filter against
  requests still canceling. Keep the existing `stopping` tag list and public status JSON
  unchanged. Use the existing `readonly_ledger` pattern with the injected clock so
  status and doctor never create or migrate a ledger (`Ledger.connect` can do both).

> [!decision] doctor_check = skip

- Omit the timing data, check and associated tests and docs.

### 4. Docs

- In `docs/dispatch.md` under "Canceled tasks" and "Logged runs", say that a retry also
  commits a close that an earlier attempt left uncommitted.
- With `doctor_check = warn`, also add `dispatch.stopping` to the list of checks there
  and in `docs/commands.md`.

## Tests

Use the `machines` fixture in `tests/test_sase_api.py`. It has two clones of one bead
store behind a bare remote and constructs a leased `OperationContext` without a checkout
marker.

- **All six writers.** Call each through its adapter (`SaseBeads` or `SaseBeadCancels`).
  Verify the second machine sees the change after a pull and the first clone has no
  uncommitted files. Run these tests against the old code first. Expect an ownership
  refusal, whose exact text can differ from apollo's missing-claim error.
- **Logged retry.** Leave a bridge-origin canceled close uncommitted. Advance the remote
  from the peer. One `cancel` publishes the close, preserves the peer change and returns
  `remaining=False`. A second call adds no commit.
- **Draft retry.** Exercise `CancelDesk` through real `preclaim.recover` and refresh
  with a held, unclaimed draft and its dirty cancel. Prove withdrawal after publication
  without a stash, and refusal if the draft no longer matches. Test with and without an
  intervening peer push.
- **False success.** Force the commit to fail with the old `HEAD` upstream and simulate
  a successful publication result. Inject failure at
  `sase.sdd.files.commit_sdd_store_files` because `bead_store_mutation` binds its
  default auto-commit function at definition time. Test both fresh and leftover closes.
  No settlement stamp or withdrawal is allowed until a healthy retry publishes the close
  exactly once.
- **Doctor**, if chosen, warns at 16 minutes even after a later grant annotation. Test
  both kinds of stop, no warning at 5 or exactly 15 minutes, clearing on settlement and
  read-only status with an absent or older ledger.

Run `sase tool run check` in the sase-bob checkout and follow any monitor instructions
it prints. Also run `just e2e` with the four paths below. Follow `tests/e2e/README.md`
and use `/sase_repo` for all source checkouts. All four need `BOB_E2E_BIN` pointing to
an absolute debug `bob`. The real-SASE tests also require the source environment with
`SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` set. Report any skipped cases and why. Give
any test monitor a `--next` that resumes the plan through deployment and proof.

```bash
just e2e tests/e2e/test_logged_runs.py tests/e2e/test_agent_log.py \
  tests/e2e/test_real_sase_agent_log.py tests/e2e/test_real_sase_close.py
```

## Separate SASE follow-up

SASE's own fallback (`identify_checkout` in
`src/sase/workspace_provider/_ownership_identity.py`) looks a project up by the marker's
short name, so it can miss a lease filed under `gh_<owner>__<name>`. It fails closed,
and callers that pass a context never reach it. File it as a `bug` task bead for the
`sase` project through `/sase_new_task`, with the evidence above. That skill checks for
duplicates.

## Deploy and prove it

After tests pass, stage a deployment monitor with `/sase_monitor` in the opened sase-bob
checkout. Give it a `--next` that checks the results even on timeout and finishes
dev-3l. After `Staged`, use `/sase_final` with an explicit `commit` decision for the
changed repository and `bead_action: keep` when assigned. Do this even when omission
would carry the edits. The host commits before starting the monitor
(`decisions:handoffs-end-through-host-completion`).

The monitored command should do the following.

1. Resolve and print the fix SHA **at monitor runtime** in that checkout. Verify the
   committed `src/bob_sase/sase_api.py` matches the tested file (capture its Git blob ID
   when staging). Fetch `origin/main` and verify the SHA is an ancestor before
   deployment. Bound the wait and fail visibly if publication cannot be confirmed.
2. Check `sase version -j` on apollo (`ssh apollo`, login shell) and athena. Where
   needed, run `sase update -j` and check again. This updates SASE and installed plugins
   together and may skip a checkout. Verify each runtime's `sase-bob` package has a
   clean `git.commit` equal to or containing the fix, checking ancestry in the opened
   repo. Record deployment times. Each dispatch tick starts a new process. If an agent
   cannot update, have the follow-up offer the command through `/sase_gate`.
3. Allow up to 15 minutes after deployment for normal ticks. Read apollo's
   `~/.sase/bob_sase/dispatch.sqlite` with SQLite `mode=ro`. Look for both old requests
   settling and a later generation of `migrate-sase-area-repos` with a new bead and
   queue or launch evidence. Keep waiting if only the old hold has cleared.

The follow-up verifies these results read-only.

1. On athena, `sase bead read dev-3b -r "<why>"` shows it closed as canceled with the
   reason `run logged in Bob`. Its Bob agent note has `log_settled_at`.
2. On apollo, the old wait has cleared and `~/bob/dev.md#^migrate-sase-area-repos` has a
   new 🤖 link. Match it to the new request and report the bead ID and whether the
   research swarm queued, started or already finished there. Never launch it by hand.
3. `love-7` is closed as canceled and its request has been withdrawn.
4. Neither machine's `bob_dispatch` log has a new `WorkspaceOwnershipError` from a
   sase-bob write since the update.

If the tag is still held for another reason, report that reason. Do not work around it.

**What approval sets off.** Once dev-3b settles, the existing `#agent` tag can start the
research swarm on apollo without another action from Bryan, subject to normal intake and
admission checks. The fix also lets the canceled love-7 close. Leave all recovery
stashes in place.

## Finish dev-3l

The turn that has the proof records the return, and then closes the bead.

```bash
sase bead return dev-3l -o done -s '<the answer and the fix, at most 160 characters>' \
  -v '<how Bryan checks it, at most 240 characters>' -e <sase-bob commit SHA>
sase bead close dev-3l --note "<what was verified>"
```

If the fix landed but the migrate task did not start, return `partial` and say why.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                      | Why                                                       | Uses |
| -------- | ----------------------------- | --------------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.athena.dev-3l | prompt reference @plan:202612/bob_cancel_lease_context.md |    1 |
| read-by  | agent:dev-3l--code            | Implement the approved plan                               |    1 |
| read-by  | agent:dev-3v                  | Compare dev-3l's approved plan with dev-3m                |    1 |

<!-- sase:referenced-by:end -->
