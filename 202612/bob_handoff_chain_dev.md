---
tier: tale
size: small
title: Bootstrap the ^bob handoff chain from dev, with crash-proof hops
goal: "All three subtasks of the ^bob task in ~/bob/sase.md get planned and implemented
  one at a time through a chain of fable-5 planner agents, each gated by Bryan's
  approval, and no chain hop can be killed by the session-attach host bug that crashed
  the first (1mx) attempt.

  "
decisions:
  run_fallback:
    ask:
      May a hop fall back to a /sase_run LaunchApproval request when its pipe pre-flight
      fails?
    choices:
      fallback:
        The chain continues the same day; costs one extra approve click per affected hop
      stall:
        The vehicle ends with a report and Bryan relaunches the hop after the sase fix
        lands
    default: fallback
    why: The chain survives the known host bug without losing any hop
    answer: fallback
proposed_by: bbugyi200.athena.1mz
proposed_with: claude/claude-fable-5
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 10:24:56
status: wip
---

# Bootstrap the ^bob handoff chain (attempt 2, from dev)

## The task

`~/bob/sase.md`, anchor `^bob` — "Clean up and finish sase-bob!" — has three subtasks
(task reqs), plus a note that some work MAY need to wait for the `beads-2` epic:

1. Rename `bobs-org/bob-sase` to `bobs-org/sase-bob` and give it a "`sase--plugins`
   GitHub label" so it shows up in the TUI.
2. Fix the issue that caused `beads-*` bead names instead of `dev-*` bead names, and
   rename the old `beads-*` beads.
3. Plan the next epic, which must instruct its lander agent to use `/sase_handoff` to
   launch a new agent after landing its epic; that agent plans the following epic with
   the same lander instruction iff more epics are expected.

Bryan asked for each subtask's planning and implementation to be delegated through a
`/sase_handoff` chain, one subtask at a time, implementation only after he approves,
with every planner in the chain on the `claude/claude-fable-5` model. Coder/vehicle
models stay Bryan's choice at each approval gate; only planners are pinned. He also
asked this attempt to learn from and work around the `1mx` failure.

## Why attempt 1 (1mx) failed, and the workaround

The first chain (`plan:202612/bob_task_handoff_chain.md`, sase project, approved
2026-12-15 09:57) died when its coder `1mx--code` staged the first `sase pipe`: at
host-completion time the staged-pipe adoption raised
`AgentSessionAttachError: ... parent agent '1mx--code' was not found in project 'gh_sase-org__sase'`
and the agent was marked failed (workspace sase_10 held; its tree is clean, so
dismissing it loses nothing). Root cause, confirmed by reproduction: the Rust parent
resolver finds session ROOT records (`1mx--plan` resolves) but treats workflow STEP
members (`--code`, `--gate`) as absent — and in this chain every post-approval hop is
necessarily staged by a step agent. The `1my` agent (sase project, @xlarge, launched
10:02) is working on the fix, but this chain must not assume the fix lands before any
given hop runs. The crash happens AFTER the staging turn ends, so a vehicle can never
observe its own hop failing — the only defense is a pre-flight check before choosing the
hop mechanism.

The pre-flight is the exact resolution the host will attempt, run read-only from the
vehicle's shell (validated 2026-12-15 10:12: it reproduces the `1mx--code` failure and
resolves root agents cleanly):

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

## Hop protocol (every chain hop follows this)

A "hop" is one vehicle starting the next planner. `<token>` is the hop's session role
token (`plan1`, `plan2`, `plan3`) and `<body>` the hop's verbatim prompt from this plan.

1. Run the pre-flight above at the START of the vehicle's turn (minimizes the race where
   the fix lands mid-turn but the vehicle's already-running host process still has the
   buggy code), with the hop's real `<token>`.
2. If it prints `PIPE-SAFE`, stage the hop at the end of the turn with the
   `/sase_handoff` skill (expect **Staged**):

   ```bash
   sase pipe "<body>" --fresh --model claude/claude-fable-5 -n <token> --reason "<hop reason>"
   ```

3. If it raises `AgentSessionAttachError` (or the name lookup fails), apply
   `run_fallback`.

> [!decision] run_fallback = fallback Use the `/sase_run` skill to request a launch
> whose prompt is `+dev %m:claude/claude-fable-5 ` + `<body>`; LaunchApproval is Bryan's
> approve button. The leading tag and directive are intentionally live only in this
> launch path — never put them inside a piped prompt (the model is pinned by `--model`
> there, and a pipe already stays in this project).

> [!decision] run_fallback = stall End the turn with a report that names the hop, the
> pre-flight error, and the exact `sase pipe` command to rerun; stage nothing.

Recovery if a hop still crashes at adoption (the residual race): every hop body below is
self-contained, so Bryan (or any agent) relaunches the chain by submitting
`+dev %m:claude/claude-fable-5 ` + that hop's body as a fresh run — nothing else is
lost. The failed vehicle's workspace should be inspected (expect it clean) and
dismissed.

## Context (verified 2026-12-15, second pass)

This chain runs in the **dev** project (`gh_bbugyi200__dev`) — unlike attempt 1 (sase
project). That is deliberate: subtask 2 rewrites dev's bead store and sidecars, subtask
3 plans a dev epic, and dev has `chezmoi` as a linked repo for subtask 1's config edits
— so every hop (including P3, which attempt 1 had to launch cross-project) can be a
plain same-project hop.

**Subtask 1.** The TUI plugin catalog is driven by the GitHub repository _topic_
`sase--plugin` (singular) — `SASE_PLUGIN_TOPIC` in the sase repo's
`src/sase/plugins/_github_source_gh.py`. The vault task's "`sase--plugins` GitHub label"
means adding that topic. Verified just now via `gh repo view`: `bobs-org/bob-sase` still
has its old name and `repositoryTopics: null`. bob-sase is a registered SASE project
(tag `+bob-sase`, primary checkout `~/projects/github/bobs-org/bob-sase/`); registration
lives in the chezmoi-managed global sase config (open chezmoi with `/sase_repo`). GitHub
renames leave redirects, but local clones, hidden sidecar clones, chezmoi config, and
plugin install state do not follow automatically. Timing hazards P1 must assess live:
`beads-2`'s land agents are RUNNING and its triage minted open task bead `beads-8`
("bob-sase: bootstrap sase memory and record the #bob macro and scan-routing
decisions"), which works in the very repo being renamed.

**Subtask 2.** Mostly already handled: the root cause was fixed by sase `6fddea8e51`
(`plan:202612/bead_store_prefix_first_mint.md`), and the rename is planned and
reviewer-approved in `plan:202612/dev_beads_lineage_rename.md` (decision
`actstat_prefix = true`). Its coder (`1ms.f0--code`) stopped cleanly at the precondition
on 2026-12-15 because `beads-1`/`beads-2` were in flight. New fact that approved plan
predates: the beads-2 land triage minted task beads `beads-3`..`beads-f` in the dev
store (confirmed via `sase bead list`: all open/ready, none claimed or in progress), so
the plan's migration set ("every N with `events/streams/beads-<N>.jsonl`") now contains
open task beads and its "every root in the set is closed" precondition may not become
true for weeks. Remaining work = amend or supersede per `subtask2_reuse`, then execute
once safe.

**Subtask 3.** The next epic is epic 2 of the Bob → SASE loop (`beads-2` is "Bob → SASE
agent loop, epic 1"). Inputs all live in dev: the epic-1 plan
`plan:202612/bob_sase_agent_identity.md`, the successor-epics roadmap report
`research:202612/dev2_successor_epics/dev2_successor_epics.md` in dev's research
sidecar, and the design ref note `ref/chat/bob_task_agent_delegation.md` in the ~/bob
vault. Subtask 3 must run strictly after subtask 2: an epic minted before the prefix
migration would be named `beads-N` and block the migration's precondition again.

**Settled reviewer decisions carried forward.** Bryan already answered these at attempt
1's PlanApproval gate (recorded on `plan:202612/bob_task_handoff_chain.md`, decided via
Telegram 09:57); this plan adopts them as fixed rather than re-asking:

- `subtask2_reuse = yes` — the subtask-2 planner builds on the approved
  `dev_beads_lineage_rename` plan instead of re-planning from scratch.
- `p3_launch = yes` — subtask 2's final vehicle starts the subtask-3 epic planner itself
  instead of handing Bryan a template to launch.
- `bind_bob = yes` — each chain vehicle first runs a quick `sase bob status` health
  check and, only when healthy, binds itself to the `^bob` task line with
  `sase bob bind`; any failure is skipped silently (one sentence in the final report).

Governing decisions: `decisions:handoffs-end-through-host-completion` and
`decisions:single-turn-agents` (every hop is a staged handoff or gated launch adopted
after host completion — no agent ever waits for its own successor);
`decisions:helpers-return-roots-declare` and `decisions:host-owned-completion` (each
chain member finishes through `/sase_final`; commits/PRs are host-owned);
`decisions:gates-never-block` (outward `gh` mutations in subtask 1 and sidecar pushes in
subtask 2 run through gates whose follow-ups continue the chain). Subtask 2 execution
additionally stays governed by `decisions:machine-link-writes-off-primary` and
`decisions:agents-sync-publish-only`, inherited from the approved rename plan.

## Chain map

- **C0** — this tale's coder (model: Bryan's pick at approval). Verifies state, then
  performs hop 1 to P1 under the Hop protocol. Changes no repository files (its only
  writes are host-owned artifact-link and vault-bind records).
- **P1** — subtask-1 planner, `claude/claude-fable-5`, token `plan1`. Proposes the
  repo-rename plan → Bryan approves → its vehicle implements; after the rename is
  verified landed, the final vehicle performs hop 2 to P2.
- **P2** — subtask-2 planner, `claude/claude-fable-5`, token `plan2`. Amends/supersedes
  the approved lineage-rename plan → Bryan approves → execution (waiting on
  `beads-1`/`beads-2` closure via approval wait or `/sase_monitor`); after the migration
  is verified, the final vehicle performs hop 3 to P3.
- **P3** — subtask-3 epic planner, `claude/claude-fable-5`, token `plan3`. Proposes epic
  2 with the self-perpetuating lander-handoff instruction (which itself carries the Hop
  protocol forward); EpicApproval = Bryan.

## Steps for the coder (C0)

1. Run the hop pre-flight first (Hop protocol step 1, token `plan1`), so its verdict
   reflects the code this vehicle's host process is running.
2. Re-verify chain state: `sase bead read beads-1 beads-2 -r "..."`, the
   `/sase_agents_status` skill, and
   `gh repo view bobs-org/bob-sase --json name,repositoryTopics`. Material deltas
   (beads-2 closed; lineage rename already executed; repo already renamed; the `1my`
   session-attach fix landed) go into a short "State delta (from C0)" paragraph appended
   to the P1 prompt.
3. Apply `bind_bob` (health check, bind). If `sase bob status` is healthy, also run
   `sase bob refresh` once so the stale `agents/2026/1mx-code` vault note (still
   "running") reconciles to its real failed state.
4. Link this plan over its crashed predecessor:
   `sase artifact link add plan:202612/bob_handoff_chain_dev.md supersedes plan:202612/bob_task_handoff_chain.md "replaces the sase-project chain whose coder crashed at hop 1"`.
   If the cross-project target does not resolve, skip with one sentence in the final
   report.
5. Build the P1 prompt: copy **Prompt P1** below verbatim and append the state-delta
   paragraph if any. Confirm `plan:202612/bob_handoff_chain_dev.md` resolves with
   `sase artifact show`; if the archived ref differs, substitute the real one everywhere
   it appears in the body.
6. Perform hop 1 under the Hop protocol (token `plan1`, reason "plan ^bob subtask 1
   (sase-bob repo rename + sase--plugin topic)").
7. Finish through `/sase_final`. Do not wait for, or poll, the successor.

## Prompt P1 (verbatim)

```text
You are the subtask-1 planner in the ^bob handoff chain (attempt 2, dev project).
Governing plan: plan:202612/bob_handoff_chain_dev.md - read it first with: sase
artifact read plan:202612/bob_handoff_chain_dev.md "chain planner needs the governing
plan". Also read the ^bob anchor block in ~/bob/sase.md ("Clean up and finish
sase-bob!"). You run on claude/claude-fable-5. Apply the governing plan's bind_bob
behavior to yourself now.

Your job: author, validate, and propose (with your /sase_plan skill, then "sase plan
propose") the plan for subtask 1 ONLY: rename the GitHub repo bobs-org/bob-sase to
bobs-org/sase-bob and give it the GitHub repository topic sase--plugin so it appears
in the TUI plugin catalog. Key facts already verified, with sources, are in the
governing plan's Context: the catalog topic is sase--plugin (singular) even though the
vault task writes "sase--plugins label"; bob-sase is a registered SASE project whose
registration lives in the chezmoi-managed global sase config (open chezmoi with
/sase_repo); GitHub renames leave redirects, but local clones, hidden sidecar clones,
chezmoi config, and plugin install state do not follow automatically; the beads-2 epic
built this plugin, its land agents were running when the chain was planned, and open
task bead beads-8 works in this same repo - so verify live state (sase bead read
beads-2 beads-8; /sase_agents_status) and choose your own timing precondition or
approval wait.

Decide inside your plan, as reviewer decisions where the answer is reviewer-worthy:
whether internal names (Python package/dist name, plugin id, the "sase bob" command
mount, project key/tag/display name) rename too or only the repo + registration; how
gated gh mutations are sequenced (honor decisions:gates-never-block and
decisions:host-owned-completion); and which memory notes in the projects you touch
mention bob-sase and need corrections governed by /sase_memory_write.

HARD REQUIREMENT - chain continuation, one subtask at a time: your plan's final step,
owned by whichever vehicle verifies the landed rename (coder or gate follow-up), is
hop 2: start the subtask-2 planner by following the governing plan's "Hop protocol"
section exactly (pre-flight at turn start, token plan2, model claude/claude-fable-5,
reason "plan ^bob subtask 2 (beads lineage rename)", run_fallback = fallback), with a
body that is the governing plan's "Prompt P2" section copied verbatim. Copy the Hop
protocol's commands into your plan so your vehicle needs no other source. That hop
must not happen before subtask 1 is verifiably done. Implementation starts only after
Bryan approves your plan through the PlanApproval gate.
```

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

## Prompt P3 (verbatim)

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

## Verification

- C0's hop 1 ends with `sase pipe` reporting **Staged** or with a `/sase_run`
  LaunchApproval request submitted; C0 then finishes through `/sase_final` without
  polling the successor.
- The pre-flight command in this plan, run by C0 with token `plan1`, either prints
  `PIPE-SAFE` or raises `AgentSessionAttachError` — any other failure mode means the
  plan's guard is wrong and C0 must fall back to `/sase_run` and say so.
- This tale changes no repository files beyond host-owned artifact-link and vault-bind
  records; every other file change in the chain lands only through a later plan Bryan
  has approved (PlanApproval/EpicApproval) or a gate he has accepted.
- Chain-level: subtasks complete strictly in order 1 → 2 → 3; the `^bob` checkboxes in
  the vault stay Bryan's to tick.
