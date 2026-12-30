---
tier: epic
title: Run any SASE swarm from a Bob task, with one agent that returns it
goal: "A Bob task's sase block can start several agents, the preview shows who runs and
  who finishes, and exactly one agent returns the task.

  "
decisions:
  fork_changes:
    ask: What should agents in a fork do with their code changes?
    choices:
      save: Each saves a diff, and the owner commits one result
      refuse:
        Forks may only write answers, reports and plans; a code change fails that agent
    default: save
    why: Two attempts at the same fix must not both land
    answer: save
  fork_plan:
    ask: Should `#plan` on a whole fork lead to one plan approval, not a refusal?
    default: true
    why: Comparing two plan drafts is a main use of a fork, and you should be asked once
    answer: true
  turn_on:
    ask:
      Turn swarm blocks on when the tests pass, before `%repeat` and remote machines are
      removed?
    default: true
    why: Blocks refuse both either way, so nothing here depends on those removals
    answer: true
  land_model:
    ask: Should the added land agent get its own model setting?
    default: false
    why: The task's default model fits, and a custom land macro can already set one
    answer: false
  swarm_term:
    ask: Add "swarm" to the sase project's glossary memory?
    default: true
    why: 'The task asks for it: add a glossary memory strand for "swarm" if not'
    answer: true
phases:
  - id: guard
    title: Refuse blocks that run as the wrong thing (sase-core, sase)
    depends_on: []
    size: small
    description:
      "guard: refuse undeclared macro swarms, script guards and processes in a block,
      and give every saved diff its own file."
  - id: waits
    title: Make a bare %wait cover the whole previous step (sase)
    depends_on: []
    size: small
    description:
      "waits: after a fork, a bare %wait waits for every variant instead of the last
      one."
  - id: shape
    title: Add the one-owner rule to the core (sase-core)
    depends_on:
      - guard
    size: medium
    description:
      "shape: one core function that finds a swarm's owner or its loose ends, plus an
      opt-in block analysis that allows swarms."
  - id: plan
    title: Plan a block's agents without starting any (sase)
    depends_on:
      - shape
    size: medium
    description:
      "plan: one read-only function that turns a block into named agents, an owner, a
      fingerprint or a clear refusal, using the task's project."
  - id: preview
    title: Show the agents before launch (sase-bob)
    depends_on:
      - plan
    size: small
    description:
      "preview: sase bob preview lists each step, agent, model and the owner, or says
      why the block is refused and what to write instead."
  - id: save
    title: Prove the saved-diff path (sase)
    depends_on:
      - guard
    size: medium
    description:
      "save: record one saved diff per code repository, keep committing to sidecars, and
      prove the path end to end."
  - id: results
    title: Give waiting agents a list of results (sase)
    depends_on:
      - save
    size: medium
    description:
      "results: add wait.results with each agent's outcome, reply, artifacts, commits,
      diffs, plan file and variables."
  - id: compile
    title: Launch any supported swarm for a task (sase)
    depends_on:
      - plan
      - waits
    size: medium
    description:
      "compile: turn the planned agents into a launchable task swarm with safe names,
      member and owner prompts, and per-member retry."
  - id: returns
    title: Let only the owner return the task (sase)
    depends_on:
      - compile
    size: small
    description:
      "returns: refuse a return or a close from a swarm member that is not the owner."
  - id: land
    title: Add the land agent and its macro (sase)
    depends_on:
      - compile
      - results
    size: medium
    description:
      "land: the land_task tag, the built-in bd/land_task macro, saved diffs for forks,
      and one plan approval per task."
  - id: launch
    title: Launch swarms from Bob tasks, switched off (sase-bob)
    depends_on:
      - preview
      - returns
      - land
    size: medium
    description:
      "launch: the bob_sase.swarms settings, delivery text for members and the owner,
      exposure checks, the size gate and the recheck."
  - id: track
    title: Follow a swarm on one card (sase, sase-bob)
    depends_on:
      - launch
    size: medium
    description:
      "track: one agent note per swarm with progress, questions from any member, a named
      failure, and recovery after a retry."
  - id: proof
    title: Prove the eight cases and turn it on (sase-bob, sase-core)
    depends_on:
      - track
    size: medium
    description:
      "proof: real-SASE end-to-end tests for the eight cases, user docs, the editor
      check, and the default switch."
proposed_by: bbugyi200.athena.dev-4f.plan
proposed_with: claude/opus
parent_bead: dev-4f
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-30 16:19:51
status: wip
---

- **PROMPT:**
  [prompts/202612/swarm_blocks.md](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202612/swarm_blocks.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                     | Why                                                                                              |
| ------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| derives-from | [research:202612/swarm_blocks_one_owner/swarm_blocks_one_owner__final.md][1] | Sets the one-owner rule, when a land agent is added, the exceptions, and the tests to pass first |

[1]:
  https://github.com/bugyi-life/dev--research/blob/HEAD/202612/swarm_blocks_one_owner/swarm_blocks_one_owner__final.md

<!-- sase:links:end -->

# Run any SASE swarm from a Bob task, with one agent that returns it

Sponsor: `dev-4f`. Read it with `sase bead read dev-4f -r "<why>"`. The design comes
from `research:202612/swarm_blocks_one_owner/swarm_blocks_one_owner__final.md`, which
the swarm's lead wrote after launch. Bryan had not reviewed it when this plan was
proposed.

## The idea

**Every swarm has one owner: the agent that returns the task.**

- If exactly one agent has nobody waiting for it, it already depends on all the others.
  It is the owner, and nothing is added.
- If several agents have nobody waiting for them, SASE adds a **land agent** that waits
  for them, combines their results and returns the task.

"Alone in the last wave" is not the same test. An agent can run last and still have
missed someone, and that failure is silent.

## What you will see

You write:

````text
```sase
%{%m:opus | %m:sonnet} Fix the cache.
```
````

`sase bob preview` answers, leading with the number of agents:

```text
→ sase 🔒
  sase block · swarm · 3 agents · ✓ allowed
    1  opus       saves a diff
       sonnet     saves a diff
    2  land ◆     waits for opus and sonnet, commits, returns the task
  ◆ added by SASE, because 2 agents finish last
```

One card follows the whole swarm: `1 of 3 done`, then `2 of 3 done · landing`, then
Review. To choose how results are combined, write the last step yourself. It becomes the
owner, and nothing is added:

```text
%{%m:opus | %m:sonnet} Fix the cache.
---
%wait
Pick the smaller diff that includes a regression test.
```

## Changes to the request

| You asked for                   | This plan does                                                                                                                    | Why                                                           |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| A macro at the end of the swarm | Adds it only when several agents finish last                                                                                      | A chain and `#research_swarm` already have an owner           |
| A configurable macro            | A `land_task` tag with a built-in `#bd/land_task`                                                                                 | Epics already work this way: tag your own macro to replace it |
| Consolidate the output          | SASE hands the owner a list of results                                                                                            | The macro then only has to judge them                         |
| Any swarm                       | One project and a known set of agents                                                                                             | See the exceptions below                                      |
| _Not mentioned_                 | Forked agents save diffs; one approval per plan; bare `%wait` covers the whole previous step; a question first above eight agents | See the decisions and phases                                  |

**Refused for now**, each with a message that says what to write instead: `%repeat`,
`%dispatch`, `%if::` scripts, `%proc`, several projects, a standalone `#!workflow`,
`%clan`, `%id(…, session=…)`, and a declared swarm mixed with other agents.
`%if(should_run=…)` is fine unless no agent is left.

**Where this plan differs from the report, after checking the code:**

- **A wait on a fork's name matches nobody today.** `%id:impl` on a fork creates
  `impl.cld_opus` and `impl.cld_sonnet`, so `%wait:impl` names no agent. In a block it
  will mean every variant.
- **A step after `---` with no project tag starts in the home workspace.** In a block,
  every step gets the task's project.
- **The return check can't use names.** The land agent of a child epic is called
  `dev-4f.1.land`, which looks like a member of `dev-4f`. The check uses what the launch
  recorded. For the same reason, a step can't have a number as its name.
- **`$(command)` stays allowed.** It keeps its confirmation gate, and the launch is
  refused if the output changes which agents run.
- **The report's five steps are 13 phases**, so that each is small enough to build
  directly and several can run at the same time.

## Rules for every phase

- Open repos with `/sase_repo`: `sase`, `sase-bob`, `gh:sase-org/sase-core`, and
  `bob-cli` for reading only. Read each repo's `AGENTS.md` first with the command that
  the open prints. bob-cli needs no change. Never edit the Bob vault; read-only
  `bob query` is fine.
- Run `sase tool run check` in each repo you change. Never run `just check-full` or a
  global install (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`,
  `decisions:global-install-is-human-only`).
- The owner rule and block analysis live in sase-core, with no Python copy
  (`decisions:rust-core-required`). After a core change, move sase's pin with
  `just ratchet-core-revision` before calling the new binding.
- Agents never commit or land work outside host finalizers
  (`decisions:host-owned-completion`).
- `#research_swarm` must behave exactly as before, with and without a planner. Its
  existing tests stay unchanged.
- Nothing launches a new kind of swarm from Bob until `proof` turns it on.
- Refusal messages never contain vault text or SASE directory keys.
- In sase, update the Reference page of each behavior you change (`docs_writing.md`).
- Record out-of-scope finds as `PROPOSED FOLLOW-UP:` notes on your phase bead.
- `dev-3o` lists five sase-bob e2e cases that already fail. Don't chase them.

## Phase guard

Repositories: sase-core, then sase. This fixes `dev-2b`; read it first.

Today `#sase/reads` plans four agents but compiles as one worker that keeps only the
first step. `%if::` and `%proc` also compile and are then ignored.

- In `editor/sase_block/analyze.rs`, report an error for a called macro whose body has
  more than one step and no `task_dispatch`. Use `macro_bodies`, not the `swarm` tag,
  which no author can set. Report `%if::` and `%proc` too. Keep `%if(should_run=…)`
  legal.
- Check the same three in `compile_sase_block_task_prompt`, so the launch refuses them
  even if the editor check was skipped.
- `save_diff` in `workflows/commit_utils/workspace.py` names files by change and second,
  so two saves in one second leave one file. Create the file exclusively and add a short
  suffix when the name is taken. Keep the current name when it is free.

Test each shape through the bead-work path, and two saves in the same second.

## Phase waits

Repository: sase, `agent/multi_prompt_launch_execution.py`.

After a fork, a bare `%wait` in the next step uses only the last record. Make it wait
for every agent of the previous step, including one split by project. Use planned names,
and fall back to every predecessor's recorded identity when a name isn't known yet. Do
the same for typed launches, where a bare `%wait` targets the preceding unit.

A bare `#fork` can resume only one conversation, so it keeps using the last agent.
Refuse to guess elsewhere: leave explicit waits alone.

Search the built-in, plugin and project macros for a bare `%wait` after a fork. The
report found none in 49 files, so no feature flag is needed. If you find one that relies
on the old meaning, change it in the same phase. Update `multi-agent-prompts.md`,
`directive-launch.md`, `directive-composition.md` and `directive-syntax.md`, which
document the old behavior.

## Phase shape

Repository: sase-core.

**The owner rule.** Add one module with a binding. The input is the ordered agents, each
with a name, its step and the names it waits for. The output is the owner or the loose
ends, the waves, and any problems. Reuse `layer_dependency_waves`.

- One loose end: it is the owner. Several: a land agent is needed.
- Declared swarms such as `#research_swarm` don't use this rule. They name their own
  owner, and members such as `.image` may finish after it.
- Problems: a wait cycle, a duplicate name, no agents, and a wait that names a later
  step. A wait on an agent outside the swarm is reported but isn't an edge.

Test it against every ordered wait graph of up to six agents: the owner it returns must
reach all the others.

**Block analysis.** Add `allow_swarms` to the analyze request, false by default, so an
older sase-bob keeps refusing. When true:

- `---`, `%{ | }`, undeclared macro swarms and `%id:<name>` are allowed.
- `%clan`, `%id(…, session=…)`, `%repeat`, `%dispatch`, `%if::` and `%proc` stay errors.
- The "model set twice" check runs per step, not per block.
- The result says how many steps and forks the block has.

## Phase plan

Repository: sase.

**Use the right project.** `expand_macro_swarms_with_metadata` calls `get_all_macros()`
with no project, so `+sase #sase/reads` planned from another project shows one agent.
Pass the segment's project through it and `plan_launch_slots`. A launch must resolve
macros the same way.

**One planning function.** Add `plan_task_swarm`, used by the preview and the launch, so
they can't disagree. It takes the block, the bead ID and the project, runs no command
and starts nothing. It returns:

- the agents: short name, full name, step, model, what each waits for, and whether it
  saves diffs;
- the owner, and whether it was added;
- a refusal with a code and a message that says what to write instead;
- a fingerprint of the names, models, waits, owner, project and output stores.

A block that starts one agent returns no swarm and takes today's path.

**Names.** `%id:impl` becomes `<bead>.impl`. Fork variants use their model, such as
`<bead>.opus` or `<bead>.impl.opus`, and fall back to the planner's longer suffix when
two would be equal. An unnamed step is `<bead>.s2`. The added agent is `<bead>.land`.
Refuse a step named with a number, and a step named `land` when a land agent is needed.

**Waits.** A wait on a step's name means that step's agent, or every variant of a fork.
`#fork:<name>` counts as a wait, because it is one.

`sase bead work <id> --dry-run` prints the same table as the preview above.

> [!decision] swarm_term Add the strand `swarm` to the sase repo's glossary through
> `/sase_memory_write`, then run `sase memory init` there. It says: a swarm is one
> prompt that launches two or more agents, through `---`, `%{ }`, several project tags
> or a macro that expands to them. An agent session counts once, however many turns it
> takes. A swarm that runs for a bead has one owner, which returns the result. Link
> `macro-swarm`, `sase-agent-session` and `agent-clan`. This yes covers that one new
> strand and the files `sase memory init` generates. A decision here can't name another
> project's notes, so the commit may still print a `memory_change_uncovered` warning.
> That is expected.

> [!decision] swarm_term = no Change no memory.

## Phase preview

Repository: sase-bob, `sase_block.py` and `commands.py`.

- Call `plan_task_swarm` through a capability-checked adapter in `sase_api.py`. An older
  sase gives `swarm_support_unavailable · upgrade sase`.
- Print the layout under "What you will see". Leave the mark and its line out when
  nothing was added. Show a model only when it differs from the agent's name.
- Add a `swarm` object to the preview JSON: the agent count, the steps, the owner,
  whether it was added, and the refusal. Leave the existing keys alone.
- Until `launch` lands, a swarm block shows its agents and then
  `✗ refused · swarm blocks are not on yet`.
- `scan --dry-run` shows the agent count on the task's row.

Snapshot a fork, a chain, a loose end, an undeclared macro swarm, `#research_swarm` and
each refusal.

## Phase save

Repository: sase. The path behind `#propose` was last used in August, so prove it before
anything depends on it.

- `_run_stitch_argv` passes one commit method to every repository. Keep
  `create_proposal` for the primary and linked repositories, and always commit to
  sidecars. Otherwise a report meant for the research repository becomes a diff.
- Record every saved diff in the run's artifacts, with its repository and a content
  hash. One `commit_result.json` can't describe two repositories.
- Clean the workspace only after the diff has been read back and matches. Include new
  and binary files.
- The commit finalizer must accept a verified saved diff as settled, without asking for
  a commit or a bead action.
- A retry after a crash must find the saved diff, not report "no changes".

Prove it with real finalizers and a stub provider in a sandbox home: two agents change
the same file in the same second, one also writes a sidecar report, and both diffs apply
cleanly to the base. Then do one live two-agent run through `/sase_run`, followed with
`/sase_monitor`, and record what happened on the phase bead.

> [!decision] fork_changes = save If the proof fails for a reason you can't fix here,
> say so in a phase note. `land` then builds the `refuse` branch instead.

> [!decision] fork_changes = refuse Still fix sidecar commits, the diff records and the
> cleanup order. Skip the live run.

## Phase results

Repository: sase, `axe/run_agent_refs.py`.

A waiting agent gets transcripts and artifacts today, but no outcomes, commits or diffs.
Add `wait.results`, evaluated on first use like `wait.artifacts`. It has one entry per
agent the reader depends on, including indirect ones, in launch order:

| Field                      | Content                                  |
| -------------------------- | ---------------------------------------- |
| `name`, `model`, `outcome` | Who ran, on what, and how it ended       |
| `reply_path`               | Its final reply                          |
| `artifacts`                | The same records as `wait.artifacts`     |
| `commits`                  | Repository, SHA and subject              |
| `diffs`                    | Repository, path and changed-line counts |
| `plan_file`                | A plan or plan draft                     |
| `vars`                     | Its output variables                     |

- An agent session is one entry, with its last answer and all of its commits.
- Paths and short facts only, never file contents.
- A missing record gives an empty field, never an error.
- Follow indirect waits only inside the same launch.

Document it in `templating.md` and add it to editor completion. Test a chain, a fork, a
session, a clan and an agent with no output.

## Phase compile

Repository: sase, beside `work_sase_swarm.py`.

Turn the result of `plan_task_swarm` into the same launch plan that declared swarms use
(`ResearchPromptPlan`), so preflight, checkpoint, rollback and retry are shared. Keep
`lead_name`, because plugins read it.

- **Every agent** gets the project prefix, its full name, the clan `<bead>`, its waits
  as full names, its model or the task's default, and the quoted task brief.
- **Members** get their step's text and one added rule: report your result, and don't
  return, answer or close the task.
- **The owner** gets the bead binding, declares the clan, and gets the return
  instructions. If it waits for anyone, it also gets the `wait.results` list, so a last
  step you wrote can find the diffs.
- Record `swarm_owner` and the bead in every agent's metadata. Every agent already
  records its launch bead, so canceling the task stops them all
  (`decisions:canceled-bead-stops-agents`).
- Swarm agents need no worker macro. Refuse `#bd/work_task` or `#bob` in one, and name
  any macro input that is missing instead of guessing it.
- If the bead has a `swarm_fingerprint` field and the new plan's differs, refuse with
  `the swarm changed since it was checked`.
- When several agents are loose, `land` supplies the owner. Until then, refuse with
  `add a last step with %wait`.

Relaunching with `sase bead work <id>` starts only the members that failed or never
started. Test a launch that stops halfway, a retried member under its retry name, a
switch from one worker to a swarm and back, and a changed fingerprint.

## Phase returns

Repository: sase, `bead/cli_crud_return.py` and the close path.

`sase bead return` doesn't check who calls it. Refuse a return or a close when the
calling run's own metadata names this bead and a different `swarm_owner`:

```text
Error: dev-9.opus is part of the swarm for dev-9. Its owner, dev-9.land, returns the task.
```

Put the check in one shared function, so `sase bob answer` and the finalizer's bead
action use it too. These keep working: a person, the owner's later turns, a retried
owner, the coder of the owner's plan, a child epic's land agent, an agent that takes
over a failed run, and every member of `#research_swarm`. Test each one.

## Phase land

Repository: sase.

- Add the `land_task` tag and `resolve_land_task_macro`, beside `land_epic`. A user's
  own tagged macro replaces the built-in everywhere.
- When agents are loose, add `<bead>.land`. It waits for the loose ends and runs that
  macro.

**The built-in `#bd/land_task`** reads `wait.results` and follows what it finds:

| The agents produced | The land agent                                                          |
| ------------------- | ----------------------------------------------------------------------- |
| Diffs               | Applies the best one or combines them, runs the checks and commits once |
| Commits             | Checks that they work together and fixes what doesn't                   |
| Reports             | Writes and registers one report, and says where they disagree           |
| Plan drafts         | Proposes one plan                                                       |
| Answers             | Gives one answer and says where the agents differed                     |

For a mix, it handles each kind and returns once. The return says which attempt won and
why. If the agents conflict and the task doesn't settle it, it returns `partial` and
names the choice. It never asks for a vote or averages opinions.

> [!decision] fork_changes = save Add `#propose` to every agent of a fork, unless its
> text has `#commit` or `#pr`. Agents in ordinary `---` steps commit as they do today,
> because later steps build on their work.

> [!decision] fork_changes = refuse Tell forked agents not to change code. If one does,
> its run fails with `a fork can't change code`, and its work must be kept as a
> snapshot.

> [!decision] fork_plan When `#plan` applies to a whole last fork, take it out of the
> variants and give it to the owner. Each variant drafts its plan in a file, registers
> it as an artifact and doesn't propose it. The owner proposes one plan. A task that
> plans because of its size works the same way.

> [!decision] fork_plan = no Refuse `#plan` on a fork, and say to add a last step with
> `%wait` and `#plan`.

In both cases, refuse `#plan` inside one branch, or on a step that isn't the owner's.

> [!decision] land_model Add a `land_task_model` setting next to the size aliases. It
> applies only to the added agent, and a model in the macro still wins.

Test each row of the table with a stub provider, a user's own tagged macro, and two
macros with the tag, which must fail with a clear message.

## Phase launch

Repository: sase-bob.

**Settings**, with schema, `doctor` checks and docs:

```yaml
bob_sase:
  swarms:
    enabled: false # launch blocks that start several agents
    ask_over: 8 # above this many agents, ask before launching
```

Swarm blocks also need `enforcement.enabled`, like the plan and research modes. Neither
setting affects `#research_swarm`: most research swarms have eight or nine agents.

- **Mode.** A swarm is `direct`, or `plan` when the owner plans. It is not a new mode,
  so bob-cli needs no change.
- **Bead text.** Add a short swarm section to the delivery text in `draft.py`: which
  agent owns the bead, and that no other agent returns or closes it. A question's owner
  runs `sase bob answer`.
- **Exposure.** Check the union of every member's output stores. A private task is
  refused if any member could write to a public store.
- **Size.** Above `ask_over`, use the existing one-task gate
  (`requires_individual_gate`). Lead its text with the number of agents and list them.
- **Fingerprint.** Save it on the drafted bead as a hidden `swarm_fingerprint` field.
  Compare it in `recheck`, and hold with `the swarm changed` when it differs. A redo or
  an edited block gets a new one. sase compares it again at launch.
- **Owner.** Record it as `lead_agent`, and find it by name instead of by the `.final`
  and `.plan` suffixes.

`dev-4i` is a separate bug in the same `recheck` function. Don't fix it here, and rebase
carefully if it lands first.

## Phase track

Repositories: sase, then sase-bob.

**sase.** Add a lookup beside `lookup_research_clan` that returns the owner and every
member with its host verdict, for any task swarm. Use the recorded `swarm_owner`, not
name suffixes.

**sase-bob.** Follow a swarm in two stages, as planning swarms do:

1. **Until the owner starts**, the card follows the members.
2. **After that**, the existing direct or plan rules apply to the owner.

| What happens                    | The card shows                       |
| ------------------------------- | ------------------------------------ |
| Agents are working              | Running, `1 of 3 done`               |
| The added land agent is working | Running, `2 of 3 done · landing`     |
| Any member asks a question      | Needs you, even while others run     |
| A member fails                  | Failed, `opus failed`, at once       |
| The owner returns               | Review, Declined or Failed, as today |

- Check for questions first, then failures. Skipped members don't count.
- Keep progress within bob's 40 characters, and write it only when it changes.
- The failure alert gives the exact retry command, `sase bead work <bead>`, which starts
  only that member. The owner is still waiting, so it then runs by itself.
- A Failed card goes back to Running when the failed member has a newer live run. The
  takeover rule looks only at the assignee today, and here that is the waiting owner.
- When reads disagree or fail, write nothing.
- Dropping, canceling and logging a run reach every member, including while the land
  agent works.

Test every row, a retry, a member that fails while another asks a question, an
unreadable store, and a cancel in each stage.

## Phase proof

Repositories: sase-bob (`tests/e2e/`, starting from `real_sase_blocks.py`), then
sase-core for the editor.

Use source builds of every changed repo, sandbox remotes and the fake visibility prober.
All eight must pass:

1. Two forked agents save diffs in the same second. Both survive, and one commit lands.
2. In a block where `research` leads to `build` while `audit` runs alone, a land agent
   is added and `audit`'s result reaches it.
3. One member fails. The card says so, a retry starts only that member, and the land
   agent then runs.
4. A launch stops halfway. The retry leaves one agent per role and one return.
5. Canceling the task during landing stops every agent.
6. A member that tries to return, answer or close the task is refused.
7. A private task is refused when any member could write to a public repository.
8. `#research_swarm` behaves exactly as before, with and without a planner.

Also run the two examples from "What you will see", and a `#plan` fork that asks for
approval once, or is refused if you chose that.

Then:

- Pass `allow_swarms` from the macro language server, so the editor stops marking `---`
  and `%{ }` as errors in a block.
- Write the user docs in `docs/dispatch.md`: the owner rule, writing your own last step,
  replacing the land macro, the exceptions, retrying, and the cost. A two-way fork runs
  three agents instead of one.

> [!decision] turn_on Set the shipped default of `bob_sase.swarms.enabled` to `true`,
> but only when all eight cases pass.

> [!decision] turn_on = no Leave the default off.

Fix small defects you find in the repo that owns them. Note larger ones on your phase
bead.

## Finishing (land agent)

1. Check that every phase landed, that sase's core pin includes the `guard`, `shape` and
   `proof` core commits, and that the shipped default matches what the tests showed.
2. Confirm that `dev-2b`'s three cases are refused or run correctly, then close it.
3. If `save` or `land` fell back to refusing code changes in forks, file that with
   `/sase_new_task` and say so in the return.

   > [!decision] turn_on = no Also file one small task to turn swarm blocks on once both
   > removals have landed.

4. Record the sponsor's return **before** closing this epic, with this plan's own
   reference. Change the text if swarms are off or something fell back:

   ```bash
   sase bead return dev-4f -o done \
     -s "Bob tasks can run any supported swarm; one owner, or an added land agent, returns the task" \
     -v "Update sase and sase-bob, put %{%m:opus | %m:sonnet} in a task's sase block, run sase bob preview on it, then tag it #agent" \
     -e <this plan's plan: ref> \
     -e research:202612/swarm_blocks_one_owner/swarm_blocks_one_owner__final.md
   ```

## Settled without asking

- **A failed member stops the swarm.** Landing without it needs a new kind of wait, and
  only 2 of 182 research swarms had a researcher fail.
- **Bare `%wait` changes everywhere in SASE**, not only in blocks, so it has one
  meaning.
- **The macro setting lives in SASE as a tag**, so the prompt composer could use the
  same macro later.
- **Work already in flight.** `dev-4b` and `dev-48.1` touch nearby sase-bob code but
  don't change how blocks launch, so nothing waits for them.

## Not building

Landing with a missing member, swarms across several projects, a `%join` directive,
filling in a macro's missing input from the task, a retry key on the Agent Card, and a
land agent for prompts launched outside Bob.
