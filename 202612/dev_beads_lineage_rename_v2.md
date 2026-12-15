---
tier: tale
size: medium
title:
  Rename every dev beads-N lineage to dev-N and switch the prefix (v2, open tasks
  included)
goal: "Every beads-N lineage in the dev bead store - the epics beads-1 and beads-2 and
  the open task beads - is dev-N everywhere SASE reads or routes it, the store mints
  dev-N from now on, and the ^bob chain hops to the subtask-3 epic planner once that is
  verified.

  "
decisions:
  open_tasks:
    ask:
      Rename the open, unclaimed task beads in the same migration instead of waiting for
      every root to close?
    choices:
      rename:
        Migrate as soon as beads-1 closes; unclaimed READY/snoozed task beads rename in
        place
      wait:
        Keep the every-root-closed precondition; migration and epic 2 stay blocked,
        likely weeks
    default: rename
    why:
      No agent, claim, or running work is named after any task bead, so renaming is safe
    answer: rename
proposed_by: bbugyi200.athena.1n1
proposed_with: claude/claude-fable-5
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-15 11:30:38
status: wip
---

# Plan: Rename every dev `beads-N` lineage to `dev-N` and switch the prefix (v2)

This plan supersedes the approved `plan:202612/dev_beads_lineage_rename.md`. It keeps
that plan's rename rule, surfaces, event re-minting procedure, single-gate execution,
and verification, and changes only what its own precondition got wrong: the migration
set is no longer two closed-when-ready epics, because the `beads-2` land triage minted
open task beads into the same store. It also carries the `^bob` chain forward (hop 3)
after the migration is verified. It is self-contained: the executor needs no other plan
document.

## Context (re-verified 2026-12-15, ~11:15 EST)

- **Root cause is fixed.** sase commit `6fddea8e51` ("fix(bead): persist a
  project-derived prefix before a store's first mint",
  `plan:202612/bead_store_prefix_first_mint.md`) is on sase master. New stores can no
  longer mint the generic `beads` prefix, but `dev`'s existing `config.json` still says
  `{"issue_prefix": "beads", "next_counter": 18, "owner": ""}`, so every new `dev`
  top-level bead keeps minting `beads-N` until this migration flips it.
- **The superseded plan is approved but stopped.** Reviewer decisions on it are final:
  full lineage rename (not prefix-only), and `actstat_prefix = true`. Its coder
  (`1ms.f0--code`) stopped cleanly at the precondition on 2026-12-15: `beads-1` and
  `beads-2` were in flight and `beads-3` had just appeared. Nothing has been migrated.
- **The migration set grew from 2 to 17.** `events/streams/` now holds `beads-1.jsonl`
  .. `beads-h.jsonl`. `beads-2` (epic) CLOSED at 10:33 EST today with all 10 phases
  closed. `beads-1` (epic) is still IN_PROGRESS with phases 1.1-1.3 open and live
  WAITING agents `beads-1.2`, `beads-1.3`, `beads-1.land`. `beads-3`..`beads-h` are 15
  task beads, every one READY and unclaimed, none snoozed, no assignee, and no live
  agent anywhere is named after any of them (verified via `sase agent list -j`).
  `beads-g` (landing-fix leftovers) and `beads-h` (sase-bob rename follow-through on
  apollo/Mac) are newer than the `^bob` chain plan and belong to the same set.
- **The contradiction this plan fixes.** The superseded plan's precondition ("every root
  in the set is closed, with all its children closed") can stay false for weeks while
  task beads sit READY, yet nothing about an unclaimed task bead makes renaming it
  unsafe. The dangers the precondition guarded against - live agents named after a
  lineage, and cross-project routing of in-flight phase IDs - apply only to claimed or
  running work.
- **Chain state.** Subtask 1 landed (`bobs-org/sase-bob`, topic `sase--plugin`).
  `sase-1ys` (sase store) is SNOOZED until tonight waiting on `beads-1`; this plan still
  supersedes and closes it. The `dev--agents` sidecar is being rebuilt right now by
  `beads-1.2`, so agent-bundle names must be enumerated at apply time, not assumed.
- **Gotcha found by the stopped coder.** The superseded plan's per-command
  `SASE_SDD_BEADS_DIR` override does not take effect from a sase workspace (it listed
  sase beads). From a dev workspace the env already points at the dev store (verified
  today: `sase bead list` there lists dev beads). See Environment, below.

## Launch timing

Approve this plan with **Wait for** set to `bead=beads-1`. `beads-2` is already closed.
Tale approvals apply the wait to the coder, so it launches only after `beads-1` closes.
If the coder is launched while `beads-1` is still open anyway, it must not end its turn
to wait: it sleeps with `/sase_monitor` (a `sleep`-then-recheck loop, at most about 30
minutes in total), and if `beads-1` is still open after that, it adds a stop note (see
Procedure step 1) and finishes cleanly with the relaunch condition. A turn is never
ended just to wait.

## Rename rule (kept from the superseded plan, two touch-ups)

- The migration set is every `N` with an `events/streams/beads-<N>.jsonl` in the dev
  store **when the apply runs** (today
  `{1, 2, 3, 4, 5, 6, 7, 8, 9, a, b, c, d, e, f, g, h}`). A `beads-i` or later minted
  before the gate runs joins the set.
- Each `beads-<N>` becomes `dev-<N>`, keeping `N`. Everything derived from it follows:
  `beads-2.6` → `dev-2.6`, `beads-2.6--gate` → `dev-2.6--gate`, `beads-2.land` →
  `dev-2.land`, `bbugyi200.athena.beads-2.1` → `bbugyi200.athena.dev-2.1`,
  `pages/beads-2/beads-2.3.md` → `pages/dev-2/dev-2.3.md`.
- Token match: `(?<![A-Za-z0-9_-])beads-(<N>)(?![0-9A-Za-z])`, with `<N>` limited to the
  migration set. Touch-up: the lookahead now excludes letters as well as digits, because
  counters are no longer purely numeric (`beads-a`..`beads-h`); this keeps `beads-a`
  from matching inside a future `beads-ab` exactly as the old lookahead kept `beads-1`
  out of `beads-10`. `dev--beads`, `sase--beads` and `beads-directory-map.png` still
  never match.
- The new `config.json` has `issue_prefix: dev`; `next_counter` unchanged (18 today),
  which stays past every renamed counter; `owner` set to the same owner value the `sase`
  store's `config.json` carries - copy it programmatically, never write it into notes or
  gate text.

## Precondition (amended - this is the one substantive change)

Checked by the coder before any change, and re-checked inside the gate. If any check
fails, add a note to this plan's bead (if the tale has no bead, to `sase-1ys`, the
precedent the stopped coder set) saying which check failed and the relaunch condition,
and stop without changing anything.

1. Build the migration set from the dev store's stream file names.
2. Every root in the set is **either**:
   - closed, with all of its children closed (`sase bead read beads-<N>`); **or**
   - under `open_tasks = rename`: an open **task-tier** bead with no children, status
     READY or SNOOZED, with no assignee and no claim. An epic- or plan-tier root, or any
     bead with children, must be closed. A task bead that is IN_PROGRESS or claimed
     fails the check.
3. No live agent's name contains any lineage token (`sase agent list -j`; WAITING counts
   as live). Today that means `beads-1.2`, `beads-1.3` and `beads-1.land` must have
   ended, which `beads-1` closing implies. If only a land agent is still finishing,
   sleep with `/sase_monitor` and recheck, for at most about 30 minutes in total.
4. Every clone of `dev--beads`, `dev--plans` and `dev--agents` on athena and apollo is
   clean and fully pushed: the hidden clones under
   `~/.sase/projects/gh_bbugyi200__dev/repos/`, the dev primary's nested
   `sase/repos/<role>` clones, and the numbered dev workspaces.

> [!decision] open_tasks = rename Open READY/SNOOZED unclaimed task beads are renamed in
> place as part of the set; only epic/plan-tier roots and claimed or in-progress tasks
> block the migration.

> [!decision] open_tasks = wait Precondition 2 reverts to the superseded plan's rule:
> every root in the set must be closed with all children closed. The coder will stop at
> the precondition today and the chain pauses until every task bead closes; hop 3 waits
> with it.

## Surfaces

**Rewrite.** Identity-bearing records owned by the lineages (unchanged list, updated
counts):

1. **`dev--beads`**: `config.json`; each `events/streams/beads-<N>.jsonl` →
   `dev-<N>.jsonl` (17 streams today - rewrite every ID-bearing field, plus note text
   and link targets: issue IDs, parent IDs, dependencies, assignees, actors - e.g.
   `beads-2.land` is the creating actor inside the task-bead streams - and
   `bead:`/`agent:` refs, then re-mint every `event_id`, see Procedure step 3);
   `events/manifest.json` if it names streams; `pages/beads-<N>/` → `pages/dev-<N>/`
   with file names and contents; any README index. In-store links between lineages (e.g.
   `beads-2` ↔ `beads-3`..`beads-g`, `beads-h` → `beads-8`/`beads-e`) are covered by
   rewriting both ends' streams.
2. **`dev--plans`**: the `bead_id:` frontmatter of `202612/make_dev_repos_public.md`
   (`beads-1`) and `202612/bob_sase_agent_identity.md` (`beads-2`) - verified today the
   only two plans with `bead_id:` in the set; their `BEAD` provenance bullets, refreshed
   with `sase plan links refresh`; `links/` and `link-events/` records that target the
   lineage. Plan **body prose** stays untouched (see exceptions) - in particular
   `202612/bob_handoff_chain_dev.md` must NOT be rewritten: the `^bob` chain copies its
   prompts verbatim, and its Prompt P3 already handles both names.
3. **`dev--agents`**: the `agents/bbugyi200.athena.beads-<N>*` bundle dirs, `sessions/`,
   `families/` and `prompts/` entries, snapshot and manifest files that list them.
   Enumerate at apply time: `beads-1.2` is rebuilding this sidecar right now, and no
   bundles exist yet for task beads (no agent has ever been named after one).
4. **Local athena state under `~/.sase`**: in `projects/gh_bbugyi200__dev/`:
   `artifacts/ace-run` agent metadata, `artifacts/epic-plans/beads-<N>.md`,
   `link-events/`, `artifact-links.json`, `artifact-link-projection.json`,
   `artifact-link-outbox.jsonl`, `agents-publication-outbox.json`; plus
   `revival_inputs/gh_bbugyi200__dev`, `chats/` (file names and identity fields),
   `workflows/`, the agent registry under `artifacts/agents`, `dismissed_bundles/`,
   notification or interaction records the TUI uses to jump to these beads or agents,
   and generated markdown PDFs and `done.json` references, if any. Afterwards rebuild
   `~/.sase/agent_artifact_index.sqlite` through the `sase agent index` CLI; never edit
   the sqlite file by hand.
5. **Structured references in other projects' local link stores** (for example the
   `gh_sase-org__sase` link events and artifact-link outbox), only where the target is a
   lineage `bead:` or `agent:` ref.
6. **apollo**: read-only scan over `ssh apollo` using `sase repo list --json` to find
   clones; apply the same rewrite only if it holds identity-bearing state. Its clones
   converge by fast-forward. Treat the mac as best-effort, as `beads-1`'s plan does.

**Leave as accepted exceptions.** List each with counts in the closing note:

- Primary-repo commit history in dev, sase, bob-cli, bob-sase, chezmoi and bob-plugins
  (e.g. `SASE_BEAD=[beads-2.1]` footers); their links to old page paths will 404, as
  `sase-ez.4` accepted.
- Append-only audit logs: `artifact_reads.jsonl`, `repo_opens.jsonl`,
  `skill_uses.jsonl`, `memory_reads.jsonl`, `file_hooks/audit`, `tools/runs.sqlite`,
  Telegram logs and `prompt_history`.
- Free-form prose in plans, chats, research and other projects' beads: dev plan bodies
  (`bob_handoff_chain_dev.md`, `beads2_landing_fixes.md`, `sase_bob_repo_rename.md`, and
  the two `bead_id` plans' prose), the dev research sidecar (e.g.
  `research:202612/dev2_successor_epics`), `sase-1ys`,
  `plan:202612/bead_store_prefix_first_mint.md`, and the `~/bob` vault's `sase.md`
  (prose mentions of `beads-*`; bob owns every vault byte).
- The private `*-prepurge` archive repos created by `beads-1`.
- Leftover live-process files (`procs/runtime`, locks, runner slots) of agents that have
  ended.

## Procedure

0. **Chain duties first.** Apply the governing plan's `bind_bob` to yourself (quick
   `sase bob status`; only when healthy, `sase bob bind sase:bob <your-agent-name>`; any
   failure is skipped silently and mentioned in one sentence in the final report). Then
   link the supersession:
   `sase artifact link add plan:202612/dev_beads_lineage_rename_v2.md supersedes plan:202612/dev_beads_lineage_rename.md "v2 widens the migration set to open unclaimed task beads and drops the every-root-closed precondition"`
   (substitute this plan's real archived ref if it differs).
1. **Precondition** (above). On failure: note + clean stop, no hop.
2. **Workspace and script.** One-off script, manifest and backups in a new mode-700
   directory outside every repo and outside `~/.sase` (e.g.
   `~/sase-reprefix/dev-<UTC ts>/`; copies left inside `~/.sase` would be republished).
   Fresh `git clone`s of the three dev sidecars under `mktemp -d`;
   `sase repo open agents` refuses the hidden agents sidecar, so clone
   `git@github.com:bbugyi200/dev--agents.git` directly, as `beads-1`'s plan does.
3. **Event re-minting.** An event ID is
   `{stream_id}:{ordinal:06}:{operation}:{issue_id}:{sha256}`, hashed over the compact
   serde JSON array `[schema_version, timestamp, actor, operation, issue_id, payload]`.
   See `mint_bead_event_id` in sase-core's `crates/sase_core/src/bead/events/merge.rs`
   (open with `sase repo open sase-core`); `remapped_event` there shows which payload
   fields carry IDs. Before rewriting anything, recompute the hash of **every existing**
   event (all 17 streams) and assert it equals the stored `event_id` - key order,
   compact separators, `ensure_ascii=False`. On any mismatch, stop.
4. **Dry run.** Manifest: per file, planned rewrite count, renames, deletes, plus the
   exceptions bucket with counts. Every hit must fall into a classified bucket. Record
   pre-migration heads of the three sidecars.
5. **One `/sase_gate`.** Read the `/sase_gate` skill first, then stage a single gate
   whose commands, in order:
   1. re-run the precondition, and refuse if the migration set or file list changed
      since the dry run (on refusal nothing has changed; the gate follow-up re-runs the
      dry run and stages a fresh gate);
   2. back up every file to be touched, plus a git bundle of each sidecar, into the
      private directory;
   3. apply the local rewrites;
   4. commit in each temp clone (Conventional Commit subjects, e.g.
      `chore(beads): rename beads-N lineages to dev-N`) and push `main`;
   5. fast-forward every athena clone, and apollo's clones over ssh;
   6. run a full `sase agent sync` for dev; if it re-creates pages for old identities
      from immutable `SASE_AGENT` footers (the `sase-f6` gotcha `sase-ez.4` hit), retire
      them again and push again;
   7. set `issue_prefix: actstat` in a temp clone of actstat's beads sidecar (named in
      its `.sase/sdd-store.json`) and push it, first confirming the stored value is
      `gh_bbugyi200__actstat`, `next_counter` is 1, and no stream files exist. This is
      the superseded plan's step 5.7; its reviewer decision `actstat_prefix = true` is
      final and is not re-asked here.

   Gate text, commit messages and notes carry IDs, paths and counts only, never content
   excerpts (no followed-show name is written anywhere durable, per `beads-1`'s rule).
   The gate ends the coder's turn (`decisions:gates-never-block`); verification
   continues in the gate's follow-up.

6. **Verify** in the gate follow-up (see Verification). The follow-up vehicle runs the
   hop pre-flight at the START of its turn (see Chain continuation) and applies
   `bind_bob` to itself, then verifies.
7. **Close out.**
   - Note on this plan's bead (or `sase-1ys` if the tale has no bead): backup path, pre-
     and post-migration heads, counts, and the exception list.
   - Close `sase-1ys` with `-R superseded` and a reason naming this plan.
   - If the footer re-creation recurred, use `/sase_new_task` with `sase-f6` as the
     duplicate candidate. File nothing else.
8. **Hop 3** (see Chain continuation) - only after every Verification check passes.

## Environment

Launched agents may carry `SASE_SDD_BEADS_DIR`/`SASE_SDD_PLANS_DIR` pointing at another
project's store, and the superseded plan's per-command override was verified NOT to work
from a sase workspace. Run this plan's bead reads from a **dev** workspace, where the
env already points at the dev store (verified 2026-12-15: `sase bead list` there lists
dev beads - confirm the output shows dev lineages before trusting it). Cross-project
`sase bead read <full-id>` routes correctly from anywhere. The migration script itself
must read and write store files by path, not through the bead CLI.

## Verification

- From a sase workspace, `sase bead read dev-1` and `sase bead read dev-2` show
  `Project: dev`, children `dev-N.M`, assignee `dev-N.land`, and a resolving plan link;
  `sase bead read dev-6` (sample task bead) shows `Project: dev` and status READY;
  `sase bead read beads-2` reports not found.
- The dev store's `config.json` has `issue_prefix: dev`, the real owner, and an
  unchanged `next_counter`.
- Against the dev store (from a dev workspace), `sase bead doctor` is clean and
  `sase bead history dev-2` renders. Do not mint a test bead.
- `sase plan validate` on both `bead_id` plans adds no new diagnostics, and their `BEAD`
  bullets name `dev-N`.
- After the full sync, `sase agent sync --check --refresh -p dev` exits 0 with ahead=0
  and behind=0, and `dev--agents` has no old-identity dirs.
- `sase agent index verify -j` shows no new missing, stale or corrupt rows.
- A chat lookup for `dev-2.land` resolves, and one for `beads-2.land` returns nothing.
- A boundary scan finds zero lineage tokens in every rewrite surface, and every
  remaining hit is a listed exception.
- `sase bead doctor` against actstat's store no longer prints the ProjectSpec-key
  warning.

## Chain continuation - hop 3 (`^bob` chain, settled `p3_launch = yes`)

After the migration has landed and **every Verification check passed**, the gate
follow-up (or, if verification needed a successor, whichever vehicle completed it)
performs hop 3: start the subtask-3 epic planner. This hop must not happen before
subtask 2 is verifiably done; a precondition stop or a gate refusal means no hop - the
stop note tells Bryan how to relaunch, and the hop belongs to the successful run. Follow
the governing plan's Hop protocol exactly; its commands are copied here with the hop's
real token (`plan3`) so this plan needs no other source.

1. **Pre-flight, at the START of the hopping vehicle's turn** (it reproduces the
   adoption the host will attempt; run read-only from the vehicle's shell):

   ```bash
   PY=$(head -1 "$(which sase)" | sed 's/^#!//')
   NAME=$(sase agent list -a -j | "$PY" -c "import json,sys,os
   rows = json.load(sys.stdin)
   print(next(r['name'] for r in rows
         if (r.get('artifacts_dir') or '').endswith(os.environ['SASE_AGENT_TIMESTAMP'])))")
   "$PY" -c "
   from sase.agent._agent_session_attach_resolution import resolve_agent_session_attach_plan
   from sase.agent._agent_session_attach_types import AgentSessionAttachDirective
   resolve_agent_session_attach_plan(
       AgentSessionAttachDirective(parent='$NAME', suffix='--plan3'),
       project_name='gh_bbugyi200__dev',
   )
   print('PIPE-SAFE')
   "
   ```

2. If it prints `PIPE-SAFE`, stage the hop at the end of the turn with the
   `/sase_handoff` skill (expect **Staged**; never wait for the successor):

   ```bash
   sase pipe "<body>" --fresh --model claude/claude-fable-5 -n plan3 --reason "plan ^bob subtask 3 (next Bob->SASE epic)"
   ```

3. If it raises `AgentSessionAttachError` (or the name lookup fails), apply the chain's
   `run_fallback = fallback`: use the `/sase_run` skill to request a launch whose prompt
   is `+dev %m:claude/claude-fable-5 ` + `<body>`; LaunchApproval is Bryan's approve
   button. The leading tag and directive are live only in this launch path - never put
   them inside a piped prompt.

`<body>` is the governing plan's **Prompt P3**, copied verbatim:

```text
You are the subtask-3 epic planner in the ^bob handoff chain (attempt 2, dev
project). Governing plan: plan:202612/bob_handoff_chain_dev.md - read it with sase
artifact read; also read the ^bob anchor block in ~/bob/sase.md. You run on
claude/claude-fable-5. Apply the governing plan's bind_bob behavior to yourself now.

Subtask 3: plan the next epic of the Bob -> SASE agent loop (epic 2 - the previous
epic's description says the reserved agent-request family is "ready for the dispatch
epic"). First read, with audited reads: the previous epic bead (dev-2, or beads-2 if
the lineage rename has not landed), its plan plan:202612/bob_sase_agent_identity.md,
the successor-epics roadmap
research:202612/dev2_successor_epics/dev2_successor_epics.md, and the design ref note
ref/chat/bob_task_agent_delegation.md in the ~/bob vault. Then author the epic plan
with your /sase_plan skill and propose it with "sase plan propose"; EpicApproval is
Bryan's gate.

HARD REQUIREMENT the epic plan must state: after the epic lands, whichever vehicle
closes out the landing (the lander, or its landing tale's final vehicle) starts a
fresh-context successor on claude/claude-fable-5 that plans the NEXT epic of this
chain if and only if more epics are expected per the roadmap - and it starts that
successor by following the governing plan's "Hop protocol" exactly (pre-flight, then
sase pipe, else a +dev /sase_run launch per run_fallback = fallback), carrying this
same lander instruction AND the Hop protocol forward into that next epic plan; when
no further epics are expected, the lander instead ends with a closing report to Bryan
and the chain ends.
```

Every vehicle of this plan finishes through `/sase_final` and never polls its staged
successor (`decisions:handoffs-end-through-host-completion`,
`decisions:single-turn-agents`).

## Governing decisions

- `decisions:machine-link-writes-off-primary`: never commit inside the sidecar clones
  nested under a primary checkout; rewrite in fresh temporary clones, push, and let
  every other clone fast-forward.
- `decisions:agents-sync-publish-only`: `dev--agents` is rebuilt from local state by
  publication with no import leg, so local agent state must be renamed too or the
  sidecar rename would be undone.
- `decisions:gates-never-block` and `decisions:host-owned-completion`: every commit and
  push to the dev sidecars runs inside the one reviewed `/sase_gate`; the gate ends the
  coder's turn and verification continues in its follow-up.
- `decisions:handoffs-end-through-host-completion` and `decisions:single-turn-agents`:
  hop 3 is a staged handoff or gated launch adopted after host completion; no vehicle
  waits for its successor.
- Settled `^bob`-chain decisions honored as fixed: `subtask2_reuse = yes` (this plan
  builds on, and supersedes, the approved rename plan), `p3_launch = yes` (this plan's
  final vehicle starts the subtask-3 planner), `bind_bob = yes` (each vehicle
  health-checks and binds, failures skipped silently), and the superseded plan's
  `actstat_prefix = true`.
