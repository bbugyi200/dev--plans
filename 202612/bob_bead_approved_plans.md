---
tier: epic
title: Show a Bob task's approved plans on its bead
goal: Publish a Bob task's plan link about a minute after approval. Once a machine
  syncs, an agent reading the bead sees the plan's title, goal and the command that
  opens it.
phases:
- id: link
  title: Link an approved plan to its task bead right after approval (sase)
  size: medium
  depends_on: []
  description: 'link: In sase, derive an `implements` link from an approved plan to
    the task bead it was written for, publish it from a detached worker right after
    approval, and let the hourly sweep add the links that older plans lack. See Phase
    link in the plan.'
- id: show
  title: Add an Approved Plans section to bead reads (sase)
  size: medium
  depends_on: []
  description: 'show: In sase, give `sase bead read` and `sase bead show` an APPROVED
    PLANS section with each plan''s title, goal and approval time. Add a read command
    for agents and plan metadata in JSON. See Phase show in the plan.'
- id: rows
  title: Name approved plans in Linked Tasks rows (sase-bob)
  size: medium
  depends_on: []
  description: 'rows: In sase-bob, name a linked task''s approved plans in its Linked
    Tasks row and tell the worker to check for one before planning related work. See
    Phase rows in the plan.'
- id: proof
  title: Prove the whole path with real SASE and existing beads
  size: small
  depends_on:
  - link
  - show
  - rows
  description: 'proof: Add one end-to-end test in sase-bob that approves a plan and
    reads it from another bead, then check real beads and measure the delay. See Phase
    proof in the plan.'
proposed_by: bbugyi200.athena.dev-44--review
proposed_with: codex/gpt-6.3-astra
parent_bead: dev-44
create_time: 2026-12-29 19:57:55
status: done
bead_id: dev-44.1
---

- **PROMPT:** [prompts/202612/bob_bead_approved_plans.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/bob_bead_approved_plans.md)
- **BEAD:** [dev-44.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-44/dev-44.1.md)

# Show a Bob task's approved plans on its bead

Sponsor: `dev-44`. Read it with `sase bead read dev-44 -r "<why>"`.

## Why

On 2026-12-29 Bryan approved `plan:202612/copy_capture_draft.md` for `bob-cli-1ap` at
18:11. At 18:26 another agent started on `bob-cli-1as`, a question that links to that
bead. It read the bead, said "The linked copy-panel task has no plan yet", and answered.
Bryan had to leave a note, and the agent then corrected its answer.

Three things hid the plan:

1. **The automatic link misses the task.** An approved tale stores its bead as `bead:`,
   and an epic stores its sponsor as `parent_bead:`. `derive_plan_implements_bead` reads
   only `bead_id:`, which names the epic's own bead.
2. **Links arrive late.** Over one week, 28 epic links took a median of 25 to 30 minutes
   to appear after the epic's plan commit. Only 6 took under 2 minutes. Some took 3
   hours. One possible cause is that the commit hook tries to publish from its own
   checkout. A probe there failed with "checkout has no matching live workspace claim".
   The hourly `artifact_link_backfill` job can pick up missed links.
3. **A link alone says little.** The row reads
   `implemented-by · plan:… · added 1970-01-01T00:00:00Z`. It gives no title, does not
   say that the plan was approved, and does not say how to open it.

## What an agent sees

`sase bead read bob-cli-1ap -r "<why>"`, run from another project:

```text
APPROVED PLANS (1)
  ✓ Copy a task as a capture draft
    tale · approved 2026-12-29 18:11
    Cmd+Y then D copies the task's words, sub-bullets and drawers for pasting into
    Capture without the original task's metadata or capture commands.
    → sase artifact read -p bob-cli plan:202612/copy_capture_draft.md "<why>"
```

When the plan became an epic, the second line also names the epic and its status:

```text
    epic dev-3m.1 [IN_PROGRESS] · approved 2026-12-29 10:25
```

In a new bead that links to that task, the row names the plan:

```text
this task — mentions → “Add an option to the Obsidian copy panel that copies a task…”
  in progress · bead:bob-cli-1ap · approved plan:202612/copy_capture_draft.md
```

## Rules for every phase

- **Only approved plans.** Require an approval and a shared copy in the project's plans
  sidecar. A proposal, a rejected or superseded draft, or a local-only approval gets no
  automatic task link. Archive repair can copy a local proposal, so a file alone is
  insufficient.
- **Task beads only.** This covers every Bob bead, and sase needs no Bob-specific code.
  Epic and phase beads already show their plan under EPIC PLAN. Linking every bead would
  add thousands of rows. About 320 plans name tasks across dev, bob-cli and sase.
- **Keep the work off the approval path.** Dispatch has a time budget. Bead reads use
  local data only. Failures in the new steps never fail the original operation.
- **No interruptions.** A plan link adds no note and leaves the running agent's required
  reads unchanged (`decisions:live-bead-not-snapshot`, bob-cli's
  `decisions:task-text-stays-live-on-its-bead`).
- **Protect private plans.** The new links and rows carry no title or goal. Even a
  filename can give a plan away. Check visibility before writing the link on the
  sponsoring bead and again before copying a reference to another bead. A public or
  possibly public destination may name only a verified public plan. Keep private
  references out of diagnostics too.
- Open each repo you need with `/sase_repo`. Run `sase tool run check` in each repo you
  change. Never run `just check-full` or a global install (`decisions:guarded-recipes`,
  `decisions:check-full-is-explicit`, `decisions:global-install-is-human-only`).
- Never edit the Bob vault. Read-only `bob query` is fine.

`link`, `show` and `rows` can run at the same time. Their only contract is the existing
bead link. For `plan:<ref> implements bead:<id>`, the task's `issue.links` entry has
`relation="implements"`, `direction="in"`, `target_ref="plan:<ref>"`, `origin="derived"`
and `description="approved plan for this task"`. Match all five in both readers. The
older `bead_id:` rule can also produce a derived link at proposal time. Its reason is
different. Keep the existing Rust link and event contracts
(`decisions:rust-core-required`).

```mermaid
flowchart LR
  A[Bryan approves] --> B[Plan archived at approval]
  B --> C[Detached worker]
  B -. if the worker fails .-> D[Hourly sweep]
  C --> E[Link on the task bead]
  D --> E
  E --> F[APPROVED PLANS on bead reads]
  E --> G[Linked Tasks rows in new beads]
```

## Phase link

Repository: sase.

**The rule** (`src/sase/artifact_links/derive/_plan_implements.py`)

- Keep the `bead_id:` row exactly as it is, including its description. Link operation
  IDs are built from the description, so rewording it would write every epic link again.
- Use `bead:` for a tale and `parent_bead:` for an epic or legend. When it names a task
  in this project, emit the row above once, even if both fields name it. Do this
  independently of `bead_id:`. An epic plan is committed once before it has a `bead_id:`
  and once after. Both must produce the same task link.
- Use the committed plan at its exact `YYYYMM/name.md` path. Check the archive history
  for SASE's `Archive approved plan` commit touching that path and naming the same
  sponsor in the archived frontmatter. A `Link approved epic plan to its bead` commit
  with that sponsor also counts. Later edits such as `status: done` keep the link.
  Neither `Backfill missing plan archives` alone nor a prompt, untracked file or working
  copy edit qualifies. Batch the history lookup for the sweep and coverage.
- Check the plans and beads remotes once per project pass before queuing a new task
  link. Reuse `resolve_remote_visibility` in `bead/attachments/remote_visibility.py`.
  Defer on uncertainty when the public-page rule cannot be met. Leave a known private
  plan off a public bead.
- Preserve a manual link on the same endpoints and relation. It stays in LINKS. The
  reducer shows just one version of an edge, so do not add a competing version or count
  the manual one as an automatic approval in coverage.
- Add `task_bead_ids`, empty by default, to `derive_candidate_links` and
  `ArtifactLinkDerivationInputs`. Load it in the same store read as `known_bead_ids`.
  Keep an explicit read result so a failed read differs from an empty store. Reuse the
  issues' incoming links to check which tasks already have the row.
- Only the worker, the hourly sweep and link health enable the new rule. Pass task IDs
  only for a document that passed the checks above. Keep the rule off by default in
  `artifact_link_derivation_inputs`, including for `_derive_artifact_links_for_commit`
  and `sase plan propose`.

**The worker** (new module, for example `src/sase/sdd/approved_plan_links.py`)

- Follow `push_bead_work_launch_async` in `src/sase/bead/_sync_publication.py`. Use
  `detach_scope`, a log file and no exception reaching the caller. Pass the project key
  and canonical plan ref. The worker must survive release of the caller's lease.
- For tales, start once after `archive_approved_plan` succeeds, outside its replay loop.
  For epics and legends, use the common result of `_work_from_plan_file_locked` in
  `bead/cli_work_from_plan.py`. Creation and resume both return there after the push
  attempt. The earlier plan-link commit is local and can still roll back. Skip dry runs,
  explicit no-push launches and plans known to have no task sponsor. Do no bead lookup
  in the caller. Leave coder launches and claims to `dev-3m.1`.
- Resolve the project's primary checkout by key and pass it to
  `resolve_machine_artifact_link_store`. Read and write through the hidden host-owned
  clones (`decisions:machine-link-writes-off-primary`). For this rule, both worker and
  sweep need a confirmed refresh of plans and beads. `fresh=True` alone tolerates an
  offline remote. Use `require_refresh=True` for those reads and reject an unresolved
  beads role even if the primary copy is readable.
- Use `derive_and_persist_artifact_links` for the one plan with the checked inputs and
  `mutation_origin="machine"`. Keep the existing operation ID and outbox rules. Retry
  with backoff when the archive has yet to arrive, a read or lock fails, or publication
  is deferred or incomplete. A queued event or an aggregate row alone cannot tell
  `sase-bob` that the link reached the bead. Check the bead projection. Pass one
  five-minute deadline through refresh and publication. Leave unfinished work to the
  sweep. Never write sweep checkpoints from the worker.
- About a minute is a target. Reading link events took 15 to 16 seconds and loading bead
  IDs took 5 to 8 seconds in the largest projects. Publication and the next pull on
  another machine are separate steps.

**The hourly sweep** (`src/sase/sdd/artifact_link_backfill.py`,
`src/sase/scripts/_artifact_link_backfill_*.py`)

- Store a rule version per project alongside the swept refs. Treat today's state as
  version zero and keep its refs. While behind, bypass `sweep_skippable` and remove from
  the swept set only eligible plans missing their task link. Scan within the job budget.
  Filter for sponsor fields before parsing, because sase has 12,000 plans. Save progress
  across ticks if the scan exceeds the shared 45-second sweep budget.
- Save the new version and the revised set in the same atomic checkpoint, only after a
  complete scan. A timeout, failed refresh, unreadable store or incomplete history
  lookup must allow another pass. Clear the old skip fingerprint while work remains.
  Carry the version through both checkpoint writes, including the final one in
  `sase_chop_artifact_link_backfill.py`.
- On ordinary ticks too, keep affected plans pending on read failure. A successful read
  of a current store can settle an unknown bead ID. For an eligible plan, check the
  actual incoming task row before marking it swept. Keep existing outbox retries and
  parking for removed or foreign endpoints. Leave unrelated documents moving.

**Tests**

- Tale to task, epic to task (before and after `bead_id:`), both fields naming one bead,
  phase and epic beads ignored, unknown bead ignored.
- No new task event for a proposal, rejection, repair-only draft or uncommitted plan.
  Keep the existing `tests/test_plan_propose_derivation.py` case for `bead_id:`. Cover
  manual collisions and private or unknown plans on public beads.
- Each eligible approval (gate, TUI background, `sase plan approve`, epic creation or
  resume) starts one worker even after replay. A failed start leaves approval intact.
- Delay the push, hold the lock and fail between event commit and bead projection. Race
  a retry with a sweep. Expect one operation and one incoming link with one use.
- Start with the old checkpoint and a matching skip fingerprint. Interrupt the upgrade,
  restart it, and drain across batches. Test an offline but readable clone, a failed
  bead read and a genuinely empty store. A healthy second pass does no extra work.
- The test suite must never start a real worker. Turn it off by default in the shared
  test setup.

Update `docs/reference/artifact-links.md` and the `bead:` and `parent_bead:` entries in
`docs/reference/work-units/plan-format.md`. Give the new links their own line in link
health coverage (`_link_health_coverage.py`).

## Phase show

Repository: sase. Tests build the stored row by hand, so this does not wait for `link`.

**Which plans.** Start with the task's own stored links, using the contract above. The
merged neighborhood can include the caller's project and pending events. Use the same
list of distinct plan refs for text and JSON. Manual and older links stay in LINKS.

**The section** (new module beside `src/sase/bead/cli_detail_links.py`)

- Print APPROVED PLANS after PARENT and before CHILDREN, so that it comes well before
  the long LINKS and REFERENCED BY lists. Print nothing when there are no plans.
- Read the exact committed file from this entry's project plans root. The full
  `plan_roots` used by DECISIONS also searches machine-local proposals. Never substitute
  a same-named draft, a different month's file or another project's plan. Show the
  title, tier, archive `create_time` to the minute and goal. Omit an unknown date.
- For an epic, match the plan's `bead_id:` with the bead's child epics and show its ID
  and status in the status color.
- Sort newest first, with undated plans last. Break ties by reference.
- `sase bead read` ends each entry with the full read command. Add `-p <project>`, using
  the project's display name, only when the bead belongs to another project
  (`decisions:project-labels-never-keys`). Shell-quote arguments as needed and keep the
  command copyable at narrow widths. `sase bead show` prints the plan reference.
- If the file is missing, unreadable or names another sponsor, use the reference as the
  title. Say the approved copy is unavailable here and label the command for use after
  sync. Never fail the read.
- In text output, leave these rows out of LINKS so that each plan appears once.
- `--no-links` hides the section, as it hides LINKS.

**JSON.** Add `approved_plans` for task beads that have any: `ref`, `title`, `goal`,
`tier`, `approved_at`, `epic_id`. Unknown values are `null`. Leave `artifact_links` as
it is.

**A small fix.** Derived links store a fixed time of 1970-01-01. In LINKS, print only
the origin for such a row, without `added 1970-01-01… by …`.

**Tests.** Cover a tale, an epic with its status, several plans in order, mixed projects
with the same filename and the right `-p` on each command, and a missing archive with a
local draft of the same name. Keep manual and older `bead_id:` links in LINKS. Check
phase and epic beads, `--no-links` in text and JSON, narrow wrapping, and styled and
plain output. Update `docs/reference/work-units/bead-cli-inspection.md`. The pager uses
the same renderer, so run its tests, and its PNG snapshots only if they change.

## Phase rows

Repository: sase-bob. The installed sase already exposes the link through `issue.links`,
so this does not wait for the other phases.

- Gather the existing direct rows first. After `LinkedTaskFinder._may_show` allows a
  task, resolve its full bead ID to one project with `sase_api.bead_project_keys`. Read
  the task's `issue.links` through `sase_api` using the contract above. Reuse `RunReads`
  or batch by project, since opening a store can fetch it. Spend only the finder's
  remaining `TimeBudget`. On ambiguity, error or timeout keep today's row.
- For public or unknown destinations require
  `VisibilityResolver.for_store(linked_project, "plans", fresh=True)` to say public.
  Check the linked bead's actual project even when its task routes elsewhere today.
  Cache the check only within the pass. Omit hidden refs before counting or formatting.
- Add the allowed refs to `LinkedTask`. Append ` · approved plan:<ref>` after the bead
  in `task_row`. Keep them out of copied attachments, which also call `task_facts`. Sort
  distinct refs in a stable order, write `approved` once and separate them with commas.
  Show at most 3, then `+N more`. For another project use its display name as a report
  row does. If a ref would make the row unsafe, omit the ref.
- When any row shows a bead, add this paragraph to the description, next to
  `REPORT_RULE`:

  > Before you recommend or plan anything that touches a linked task, check for its
  > approved plans with `sase bead read <bead> -r "<why>"`. A row may omit a plan or
  > predate its approval. Open a plan with
  > `sase artifact read -p <project> <plan ref> "<why>"`.

- Add the paragraph only for a rendered bead row, outside the quoted data, on draft and
  redo. Keep plan refs out of digests, link identity and `late_links._wanted`. A later
  approval alone never rewrites the section or sends a note. Preserve the existing rules
  for when a late row is allowed.

Test one plan, several plans, none, another project, a failed read and no time left.
Check that private or unknown plan refs reach no public row, file, note or log. Run both
live updates and the late check after approval and assert no new write or reminder.
Update "Linked tasks" in `docs/dispatch.md` and the matching part of
`docs/bob-contracts.md`.

## Phase proof

Repository: sase-bob for the test. The rest only reads real data.

1. Use `tests/e2e/real_sase_plans.py` with source SASE from the completed phases,
   scratch stores and a scratch vault. Set `bead:` to task A's ID in the tale fixture.
   Approve it, capture the worker launch and run its entry point inline with the
   captured arguments. Sync a second checkout, read A's bead there, then draft B linking
   to A. Check the title and command on A and the reference on B. Repeat with an epic
   naming A in `parent_bead:`. Check that an unapproved proposal appears in neither. Run
   the targeted `just e2e` case per `tests/e2e/README.md` as well as the ordinary check.
2. Check real beads with the installed sase. `bob-cli-1ap` and `dev-41` should show a
   tale, and `dev-2z` an epic. If the installed sase predates these phases, or the
   hourly sweep has not run since the update, say so in the bead note. Leave the
   installed sase and the sweep state alone.
3. If a plan for a task bead was approved after the update, measure the time from its
   `Archive approved plan` commit to the bead's link commit. The target is about a
   minute. If there was none, say that the delay is unmeasured.

## Landing

The land agent records Bryan's return on the sponsor before it closes this epic:

```bash
sase bead return dev-44 -o done \
  -s 'Beads of Bob tasks now list their approved plans, with the command to open each one.' \
  -v 'Run sase bead show bob-cli-1ap: APPROVED PLANS lists Copy a task as a capture draft. Approve a plan for a Bob task and look at its bead a minute later.' \
  -e plan:202612/bob_bead_approved_plans.md
```

Use `-o partial` and say what is missing if the real beads do not show their plans yet.
Use this plan's real reference if it was archived under another name.

## Not included

- **Telling agents that are already running.** When a linked task's plan is approved
  mid-run, nobody is interrupted. The new paragraph tells agents to check the bead
  before they recommend anything, which would have been enough in the example.
- **bob-cli and Obsidian.** Nothing changes there. `bob` knows nothing about SASE, and
  the Agent Card already shows a plan that waits for approval.
- **Slow link loading.** Reading a plan from a large project can take most of a minute.
  `dev-3g` tracks that.
