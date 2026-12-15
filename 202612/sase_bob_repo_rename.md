---
tier: tale
title: Rename bobs-org/bob-sase to bobs-org/sase-bob with the sase--plugin topic
goal:
  The plugin repo is renamed and topic-tagged into the TUI catalog, local names follow,
  and hop 2 starts.
size: medium
decisions:
  internal_names:
    ask:
      Should the dist name, checkout dir, symlink, receipt, and project registration
      follow the rename?
    choices:
      follow:
        Dist, checkout, symlink, uv receipt, and registration all become sase-bob; TUI
        row shows installed
      repo_only:
        Only the GitHub repo and topic change; the TUI lists plugin bob as not installed
        forever
    default: follow
    why:
      the installed-merge keys on normalized dist name, so repo_only breaks the
      installed catalog row
    answer: follow
  module_rename:
    ask: Also rename the import package bob_sase to sase_bob?
    choices:
      rename:
        Module, entry-point keys, the chezmoi bob_sase config key, and journal path all
        churn at once
      keep:
        Imports, the bob_sase config key, journal path, and the sase bob mount stay
        exactly as-is
    default: keep
    why:
      nothing user-facing shows the module name; renaming invalidates config and journal
      state
    answer: keep
  beads2_wait:
    ask: Must execution wait for beads-2 to close before any mutation?
    choices:
      hold:
        The coder mutates nothing until beads-2 is CLOSED (approval wait or monitor
        sleep-recheck)
      go_now:
        Mutate immediately; redirects protect pushes but the live landing tale may write
        the old name
    default: hold
    why:
      beads-2.land agents were RUNNING at planning time and land epic work in this very
      repo
    answer: hold
proposed_by: bbugyi200.athena.1n0
proposed_with: claude/claude-fable-5
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-15 10:49:44
status: wip
---

# Rename bobs-org/bob-sase to bobs-org/sase-bob and add the sase--plugin topic (^bob subtask 1)

## The task

Subtask 1 of the `^bob` handoff chain (governing plan:
`plan:202612/bob_handoff_chain_dev.md`; vault anchor `~/bob/sase.md#^bob`, "Clean up and
finish sase-bob!"): rename the GitHub repo `bobs-org/bob-sase` to `bobs-org/sase-bob`
and give it the GitHub repository **topic** `sase--plugin` (singular - the vault task's
"`sase--plugins` label" means this topic; see Context) so the plugin appears in the TUI
plugin catalog. Then make the machine-local and SASE-side names follow (per
`internal_names`), and finish by performing hop 2 of the chain: starting the subtask-2
planner, exactly as specified in "Hop protocol" below, only after the rename is
verifiably landed.

Every vehicle this plan runs (coder, gate follow-ups) applies the chain's settled
`bind_bob` behavior at turn start: run `sase bob status`; when healthy, bind with
`sase bob bind sase:bob <your-agent-name>`; skip silently on any failure (one sentence
in the final report). A report-only warning (e.g. the current bob 0.9.1 < 0.10.0 version
warning) still counts as healthy.

## Context (verified 2026-12-15, live)

- **Catalog mechanics** (sase repo, open with `sase repo open sase`): the canonical
  plugin registry is "every GitHub repository carrying the `sase--plugin` topic"
  (`SASE_PLUGIN_TOPIC` in `src/sase/plugins/_github_source_gh.py`; the search is
  `topic:sase--plugin`, no org filter). The catalog short name strips a leading `sase-`
  (`_short_name` in `_github_source_parse.py`), so repo `sase-bob` renders as plugin
  **bob**. The installed-merge (`lookup_installed` / `_distribution_name_candidates` in
  `src/sase/plugins/installed.py`) matches a catalog entry to an installed distribution
  by normalized dist name with candidates `{repo, sase-<name>, name}` - for repo
  `sase-bob` that is `{sase-bob, bob}`, which the current dist name `bob-sase` does NOT
  match. This is why `internal_names = follow` renames the dist.
- **Current repo state**: `gh repo view bobs-org/bob-sase --json name,repositoryTopics`
  -> still `bob-sase`, `repositoryTopics: null`.
- **The plugin internals** (bob-sase repo, open with `sase repo open bob-sase`):
  pyproject dist `name = "bob-sase"` (version 0.1.0, `Private :: Do Not Upload` - not on
  PyPI), import package `src/bob_sase/`, entry points: `sase_commands` name `bob` (the
  `sase bob` mount - unchanged by this plan), `sase_macros`/`sase_config`/
  `sase_plugin_manifest` keyed `bob_sase` (unchanged under `module_rename = keep`).
  `[project.urls]` points at the old repo. The repo's `sase/sase.yml` check-tool
  fingerprint calls `version('bob-sase')`. Roughly 60 further `bob-sase` mentions across
  README.md, docs/, src strings, and tests.
- **SASE project registration** (host state, NOT chezmoi):
  `~/.sase/projects/gh_bobs-org__bob-sase/gh_bobs-org__bob-sase.sase` with
  `WORKSPACE_DIR: /home/bryan/projects/github/bobs-org/bob-sase/`,
  `PROJECT_NAME: bob-sase`, tag `+bob-sase`, state enabled. There is no
  `sase project rename`; the path is re-register + disable (steps below). No hidden
  sidecar clones and no `~/.local/state/sase/workspaces/bobs-org/bob-sase` workspace
  dirs exist yet for this project (verified by find), so the only machine-local copies
  on athena are the primary checkout (remote `git@github.com:bobs-org/bob-sase.git`) and
  the editable install below.
- **Chezmoi-managed pieces** (open with `sase repo open chezmoi`):
  `home/dot_config/sase/sase.yml` has a comment block (above the `bob_sase:` config key)
  naming the old repo URL, the old install path, and `acei --with bob-sase`; and
  `home/projects/github/sase-org/symlink_bob-sase` (content `../bobs-org/bob-sase`)
  links the checkout into `~/projects/github/sase-org/` where `install-dev --with`
  resolves sibling plugin checkouts. The `bob_sase:` config KEY itself stays (it binds
  to the `sase_config` entry-point name, not the repo).
- **Plugin install state**: `~/.local/share/uv/tools/sase/uv-receipt.toml` pins
  `{ name = "bob-sase", editable = "/home/bryan/projects/github/sase-org/bob-sase" }`
  (twice). It does not follow a GitHub rename. Refresh is
  `just -f ~/projects/github/sase-org/sase/Justfile install-dev --sync -y --with sase-bob` -
  and per `decisions:global-install-is-human-only`, install-dev refuses to run inside
  agents, so it MUST run inside the human-approved gate.
- **Timing hazards (live at planning time)**: epic `beads-2` is IN_PROGRESS with
  assignee `beads-2.land`; agents `beads-2.land--plan` and `beads-2.land--code` are
  RUNNING in dev, and the land triage's epic-work items include bob-sase changes (2.10#2
  README Install, 2.10#11 status wording). Task bead `beads-8` (bootstrap sase memory in
  bob-sase) is READY but unclaimed, with no live agent. The bob-cli-yz.\* swarm works in
  bobs-org/bob-cli, a different repo.
- **GitHub renames leave redirects** for git fetch/push and most `gh` calls against the
  old name, so a straggler push by an in-flight agent is not data loss - the wait in
  `beads2_wait` is about name hygiene in still-being-written docs, not corruption.
- **Memory notes**: no `sase/memory/` note in dev or chezmoi mentions bob-sase (verified
  by grep in both checkouts); the bob-sase repo has no memory tree yet (that is open
  task bead `beads-8`); the sase project's memory is untouched by this plan. So no
  `/sase_memory_write`-governed corrections are needed anywhere. The only repo-file
  mention outside bob-sase itself is dev `README.md` line ~20
  (`[bob-sase](https://github.com/bobs-org/bob-sase)`).
- **Governing decisions** (sase decisions web): `decisions:gates-never-block` and
  `decisions:handoffs-end-through-host-completion` (a gate is staged, the creating turn
  ends through `/sase_final`, the gate shell runs the approved commands, and a recorded
  follow-up agent continues - never a wait); `decisions:host-owned-completion` (agents
  never commit - file edits in every opened checkout land through host-owned finalizers
  as repository obligations); `decisions:global-install-is-human-only` (gate the
  reinstall); `decisions:single-turn-agents` and
  `decisions:helpers-return-roots-declare` (every vehicle ends through `/sase_final`;
  durable waits go through `/sase_monitor`).

## Steps for the coder (after PlanApproval)

1. `bind_bob` (see "The task"). Read the governing plan if not already in context:
   `sase artifact read plan:202612/bob_handoff_chain_dev.md "subtask-1 coder needs the chain context"`.

2. > [!decision] beads2_wait = hold Verify the timing precondition:
   > `sase bead read beads-2 -r "subtask-1 rename precondition"` must show CLOSED, and
   > `sase agent list -j` must show no live (RUNNING/WAITING) `beads-2*` agent and no
   > live agent in project bob-sase. If Bryan approved this plan with a wait on bead
   > beads-2, this is a formality. If beads-2 is still open, do NOT proceed and do NOT
   > end the turn to wait: start `sase monitor` (via `/sase_monitor`) on a sleep-recheck
   > command that polls `sase bead show beads-2` every 10 minutes and exits when CLOSED
   > (12h cap), so the monitor's follow-up turn re-enters this plan at step 1.

   > [!decision] beads2_wait = go_now Skip the wait; note in the final report that
   > beads-2 was still open.

3. Idempotence check: `gh repo view bobs-org/bob-sase --json name` (and
   `gh repo view bobs-org/sase-bob --json name,repositoryTopics`). If the repo is
   already renamed (a retry after a partial gate run), skip whatever already holds and
   continue from the first unmet step.

4. > [!decision] internal_names = follow Edit the bob-sase checkout
   > (`sase repo open bob-sase`; work only in the printed path):
   - `pyproject.toml`: `name = "sase-bob"`; `[project.urls]` Repository/Issues ->
     `https://github.com/bobs-org/sase-bob`. Keep every entry point, keyword, and the
     `bob_sase` wheel package exactly as-is (`module_rename = keep`).
   - `sase/sase.yml`: fingerprint `version('bob-sase')` -> `version('sase-bob')`.
   - README.md, docs/, src/, tests/: update `bobs-org/bob-sase` URLs and `bob-sase`
     self-references (repo/dist senses only) to `sase-bob`. Do NOT touch `bob_sase`
     module paths, the `bob_sase:` config key, or the `$SASE_HOME/bob_sase/` journal
     path. Do NOT rename the `sase bob` command anywhere.
   - Refresh the checkout's own `.venv` per its Justfile so the renamed dist is
     installed locally, then run the repo's guarded check (`sase tool run check` from
     that checkout) and fix what it finds.

   > [!decision] internal_names = repo_only Skip the bob-sase dist/doc edits except
   > `[project.urls]` and plain-URL doc references, which should point at the
   > post-rename repo either way.

5. > [!decision] internal_names = follow Edit the chezmoi checkout
   > (`sase repo open chezmoi`):
   - `home/dot_config/sase/sase.yml`: rewrite the comment block above `bob_sase:` to
     name `https://github.com/bobs-org/sase-bob`, the install path
     `~/projects/github/bobs-org/sase-bob`, and `acei --with sase-bob`. Leave the
     `bob_sase:` key and its contents untouched.
   - Rename `home/projects/github/sase-org/symlink_bob-sase` ->
     `home/projects/github/sase-org/symlink_sase-bob` with content
     `../bobs-org/sase-bob`.

6. Edit the dev checkout (this workspace): README.md's
   `[bob-sase](https://github.com/bobs-org/bob-sase)` ->
   `[sase-bob](https://github.com/bobs-org/sase-bob)`.

7. Stage ONE gate with `/sase_gate` carrying the outward/privileged commands below in
   order (single "run all, in order" option; honor `decisions:gates-never-block` - stage
   the gate, end the turn through `/sase_final`, never wait for it). All file edits from
   steps 4-6 are committed by host-owned finalizers when this turn ends, BEFORE the gate
   shell can run (`decisions:handoffs-end-through-host-completion`), so the gate's pulls
   see them.

## Gate commands (run by the gate shell on Bryan's approval, in order)

```bash
gh repo rename sase-bob -R bobs-org/bob-sase --yes
gh repo edit bobs-org/sase-bob --add-topic sase--plugin
mv /home/bryan/projects/github/bobs-org/bob-sase /home/bryan/projects/github/bobs-org/sase-bob
git -C /home/bryan/projects/github/bobs-org/sase-bob remote set-url origin git@github.com:bobs-org/sase-bob.git
git -C /home/bryan/projects/github/bobs-org/sase-bob pull --ff-only
rm /home/bryan/projects/github/sase-org/bob-sase
chezmoi update -a --force
just -f /home/bryan/projects/github/sase-org/sase/Justfile install-dev --sync -y --with sase-bob
```

> [!decision] internal_names = repo_only The gate carries only the first two commands;
> the mv, remote/symlink/receipt refresh, and reinstall are dropped (redirects keep the
> old-named checkout working).

Notes for the gate author: `chezmoi update -a --force` pulls the pushed chezmoi commit
and applies it (creating the new symlink; the explicit `rm` is needed because chezmoi
does not delete the no-longer-managed old symlink). The `install-dev` line is the `acei`
function expanded (`~/.config/...aliases.sh`), run through the gate because
`decisions:global-install-is-human-only` forbids agents running it directly; `--sync`
also pulls the plugin checkouts, and `--with sase-bob` is required because install-dev
currently drops non-PyPI plugins without it (known issue, task bead `beads-e`).

## Steps for the gate follow-up (final vehicle)

1. AT TURN START, run the hop pre-flight from "Hop protocol" below with token `plan2`
   (before anything else, so its verdict reflects this host process's code). Then apply
   `bind_bob`.
2. Verify the landed rename (all of these; on any failure, fix forward - re-runnable
   agent-safe commands directly, human-only or outward ones through a fresh repair gate
   whose follow-up re-enters this step - and only hop when all pass):
   - `gh repo view bobs-org/sase-bob --json name,repositoryTopics` shows name `sase-bob`
     and topic `sase--plugin`. (The catalog's
     `gh api search/repositories?q=topic:sase--plugin` may lag GitHub's search indexer
     by minutes; the repo-view topic is authoritative - note the lag, do not block on
     search.)
   - `internal_names = follow` only: `~/projects/github/bobs-org/sase-bob` exists with
     origin `git@github.com:bobs-org/sase-bob.git` and a clean up-to-date tree;
     `~/projects/github/sase-org/sase-bob` symlink resolves;
     `~/.local/share/uv/tools/sase/uv-receipt.toml` names `sase-bob` and no longer names
     `bob-sase`; `sase bob status` is healthy; `sase plugin list` (refresh its cache if
     it offers to) shows plugin `bob` / repo `sase-bob` as installed once the search
     index has caught up.
3. `internal_names = follow` only - re-register the SASE project:
   `sase project set-state bob-sase disabled -f` (its old WORKSPACE_DIR is gone), then
   `sase project add gh:bobs-org/sase-bob -S -n sase-bob` (preview with `-c` first; `-S`
   skips the human-only remote setup - the repo already has `sase/sase.yml`), then
   `sase project alias add sase-bob bob-sase` so old-name references (e.g. open bead
   text) still resolve. Verify with `sase project show sase-bob`.
4. Read `sase memory read sase_beads.md -r "adding a rename note to beads-8"`, then add
   a note to bead `beads-8` stating the repo is now `bobs-org/sase-bob` (project name
   `sase-bob`, alias `bob-sase`) so its eventual worker opens the right repo.
5. Use `/sase_new_task` to file ONE small task bead for the other machines: apollo and
   the Mac each have their own chezmoi apply, and the Mac has its own sase install-dev
   state (and possibly a bob-sase checkout) that this athena-side gate did not touch;
   they need `chezmoi update -a --force` plus (Mac) `acei --with sase-bob` and a
   checkout mv if present. Skip if `/sase_new_task` finds this already filed.
6. Perform hop 2 per "Hop protocol" below: token `plan2`, model `claude/claude-fable-5`,
   reason "plan ^bob subtask 2 (beads lineage rename)", body = the "Prompt P2
   (verbatim)" section below, copied exactly. This hop MUST NOT happen before step 2
   passes in full.
7. End through `/sase_final`. Do not wait for, or poll, the successor.

## Hop protocol (copied verbatim from plan:202612/bob_handoff_chain_dev.md)

A "hop" is one vehicle starting the next planner. `<token>` is the hop's session role
token (here `plan2`) and `<body>` the hop's verbatim prompt from this plan.

1. Run the pre-flight below at the START of the vehicle's turn (minimizes the race where
   the fix lands mid-turn but the vehicle's already-running host process still has the
   buggy code), with the hop's real `<token>`:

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
       AgentSessionAttachDirective(parent='$NAME', suffix='--<token>'),
       project_name='gh_bbugyi200__dev',
   )
   print('PIPE-SAFE')
   "
   ```

2. If it prints `PIPE-SAFE`, stage the hop at the end of the turn with the
   `/sase_handoff` skill (expect **Staged**):

   ```bash
   sase pipe "<body>" --fresh --model claude/claude-fable-5 -n plan2 --reason "plan ^bob subtask 2 (beads lineage rename)"
   ```

3. If it raises `AgentSessionAttachError` (or the name lookup fails), apply
   `run_fallback = fallback`: use the `/sase_run` skill to request a launch whose prompt
   is `+dev %m:claude/claude-fable-5 ` + `<body>`; LaunchApproval is Bryan's approve
   button. The leading tag and directive are intentionally live only in this launch
   path - never put them inside a piped prompt (the model is pinned by `--model` there,
   and a pipe already stays in this project).

Recovery if the hop still crashes at adoption (the residual race): the body below is
self-contained, so Bryan (or any agent) relaunches the chain by submitting
`+dev %m:claude/claude-fable-5 ` + that body as a fresh run - nothing else is lost. The
failed vehicle's workspace should be inspected (expect it clean) and dismissed.

## Prompt P2 (verbatim)

```text
You are the subtask-2 planner in the ^bob handoff chain (attempt 2, dev project).
Governing plan: plan:202612/bob_handoff_chain_dev.md - read it with sase artifact
read; also read the ^bob anchor block in ~/bob/sase.md. You run on
claude/claude-fable-5. Apply the governing plan's bind_bob behavior to yourself now.

Subtask 2: fix the issue that caused beads-* bead names instead of dev-* names, and
rename the old beads-* beads. State when the chain was planned (re-verify ALL of it):
the root cause is already fixed (sase commit 6fddea8e51,
plan:202612/bead_store_prefix_first_mint.md); the rename is already planned AND
reviewer-approved as plan:202612/dev_beads_lineage_rename.md (actstat_prefix = true),
whose coder 1ms.f0--code stopped cleanly at its precondition on 2026-12-15 because
beads-1/beads-2 were in flight; and - new since that approval - the beads-2 land
triage minted task beads beads-3..beads-f in the dev store, so the approved migration
set now contains open task beads and the "every root in the set is closed"
precondition may not become true for weeks.

Per the chain's settled subtask2_reuse decision, build on the approved plan: author
and propose an amendment/supersession that keeps its rename rule and surfaces but
fixes the migration-set/precondition contradiction (for example: rename closed epic
lineages plus open task beads that have no live agents or running work named after
them), rather than re-planning from scratch - unless your re-verification contradicts
the state above, in which case say so in your plan. Read with audited reads: both
plans above, beads-1, beads-2, and a sample of beads-3..beads-f. Honor the approved
plan's governing decisions (decisions:machine-link-writes-off-primary,
decisions:agents-sync-publish-only, decisions:gates-never-block,
decisions:host-owned-completion). If beads-1/beads-2 are still open, your plan must
say how its executor waits (an approval "Wait for bead=..." or /sase_monitor
sleep-recheck) - never by ending a turn to wait.

HARD REQUIREMENT - chain continuation, one subtask at a time: after the migration has
landed and been verified, your plan's final vehicle performs hop 3 per the chain's
settled p3_launch decision: start the subtask-3 epic planner by following the
governing plan's "Hop protocol" section exactly (pre-flight at turn start, token
plan3, model claude/claude-fable-5, reason "plan ^bob subtask 3 (next Bob->SASE
epic)", run_fallback = fallback), with a body that is the governing plan's "Prompt P3"
section copied verbatim. Copy the Hop protocol's commands into your plan so your
vehicle needs no other source. That hop must not happen before subtask 2 is verifiably
done. Implementation starts only after Bryan approves your plan through the
PlanApproval gate.
```

## Verification

- `gh repo view bobs-org/sase-bob --json name,repositoryTopics` -> name `sase-bob`,
  topics include `sase--plugin`; `gh repo view bobs-org/bob-sase` redirects to the same
  repo.
- `internal_names = follow`: the moved checkout's `sase tool run check` passes;
  `sase bob status` healthy; uv receipt names `sase-bob` only;
  `sase project show sase-bob` shows the new key/tag with alias `bob-sase`; the TUI
  plugin catalog lists plugin `bob` (repo `sase-bob`) as installed once GitHub's
  topic-search index catches up.
- The `sase bob` command mount, `bob_sase:` config key, `$SASE_HOME/bob_sase/` journal
  path, and `#bob(...)` macro behavior are unchanged (`module_rename = keep`):
  `sase bob status` and `sase bob scan --dry-run` still work.
- Chain: hop 2 is staged (`sase pipe` reports **Staged**) or a `/sase_run`
  LaunchApproval request is submitted, only on a turn where every check above passed; no
  vehicle waits for or polls its successor; every vehicle ends through `/sase_final`.
- No memory file is created, edited, or deleted by this plan (verified: none mention
  bob-sase); beads-8 gains one informational note; the `^bob` vault checkboxes stay
  Bryan's to tick.

## Out of scope

- Executing beads-8 (bob-sase memory bootstrap) - it lands after the rename, in the
  renamed repo.
- Other-machine (apollo/Mac) follow-through beyond the task bead filed in follow-up
  step 5.
- Historical references to bob-sase in closed bead pages, agent session records, the
  dev--beads sidecar, and the ~/bob vault's existing notes - redirects and the project
  alias keep them resolvable; rewriting history is churn without benefit.
- Subtasks 2 and 3 of the ^bob chain (hopped to, never implemented here).

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                   | Why                                                   | Uses |
| -------- | -------------------------- | ----------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.athena.1n0 | prompt reference @plan:202612/sase_bob_repo_rename.md |    1 |
| read-by  | agent:1n0--1               | gate follow-up executes the final-vehicle steps       |    1 |

<!-- sase:referenced-by:end -->
