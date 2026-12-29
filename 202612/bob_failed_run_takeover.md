---
tier: epic
title: Let a new agent finish a failed Bob task
goal:
  When a Bob task's agent has failed, launching another agent on its plan or bead takes
  over the same bead, the same Agent Card goes back to Running and then Review, and a
  launch is refused while the earlier agent may still be working.
decisions:
  wrong_project:
    ask:
      What should `#coder:<plan>` do when you typed a different project than the plan's?
    choices:
      refuse: The launch stops and prints the corrected prompt for you to paste
      switch:
        The agent starts in the plan's project, with a notice that says the project
        changed
    default: refuse
    why: An agent shouldn't change repositories unasked. Your recording hits this case.
    answer: refuse
  closed_bead:
    ask: What should `#coder:<plan>` do when the plan's bead is already closed?
    choices:
      refuse:
        The launch stops, shows how the bead ended, and suggests `sase bead open <id>`
      unbound:
        The agent starts without a bead, as it does today, and the card never moves
    default: refuse
    why: Otherwise finished work gets built a second time.
    answer: refuse
  live_agent:
    ask: How do you replace an agent that is still alive?
    choices:
      stop_first:
        You stop it yourself; the refusal prints the exact `sase agent kill` command
      kill_option:
        "`sase run` also gets an option that kills the old agent and then takes over"
    default: stop_first
    why: The earlier agent may hold unsaved work or be waiting for your approval.
    answer: stop_first
  hand_return:
    ask:
      A failed run's bead has a return that you recorded by hand. Which agent decides
      the card?
    choices:
      first_agent: The first agent still does, as today, so the card can stay Failed
      trust_return: Your return does, so the card moves to Review
    default: first_agent
    why:
      No agent run is behind a return you typed, so there is nothing to check it
      against.
    answer: first_agent
  old_bob:
    ask: What should sase-bob do when the installed `bob` is too old to resume a card?
    choices:
      skip: The card stays Failed while the new agent works, then still moves to Review
      skip_and_tell: The same, plus one notice that asks you to update `bob`
    default: skip
    why: It lasts only until the next daily `bob` release is installed.
    answer: skip
phases:
  - id: credit
    title: Judge the card by the agent that returned the work
    size: small
    depends_on: []
    description:
      'credit: In sase-bob, read who recorded a bead''s return and in which run, and
      judge a failed or ended run''s card by that agent once it has settled. Route a
      planning swarm''s bead down the plan path whenever the swarm had a planner. See
      "Phase credit" in the epic plan.'
  - id: bob_resume
    title: Add a resume option to bob agents update
    size: small
    depends_on: []
    description:
      'bob_resume: In bob-cli, add one dispatch-only option to `bob agents update` that
      moves a Failed agent note back to an active state for the same request, and refuse
      it everywhere else. See "Phase bob_resume" in the epic plan.'
  - id: rule
    title: Put the takeover rule in sase-core
    size: small
    depends_on: []
    description:
      'rule: In sase-core, add a pure function and its Python binding that turn a
      bead''s status and stranded-work verdict into take over, ordinary claim, or a
      refusal with a reason code. No sase change here. See "Phase rule" in the epic
      plan.'
  - id: card_resume
    title: Return the card to Running when a new agent takes over
    size: medium
    depends_on:
      - credit
      - bob_resume
    description:
      'card_resume: In sase-bob, add one guarded ledger operation that points a Failed
      request at its new worker and moves it to Launched, write the card through bob''s
      resume option, and alert again if the new worker fails. See "Phase card_resume" in
      the epic plan.'
  - id: takeover
    title: Take over a dead agent's bead at launch
    size: medium
    depends_on:
      - rule
      - card_resume
    description:
      'takeover: In sase, check the takeover rule before a bead launch starts and again
      when the runner claims, under a machine-wide lock for that bead, so exactly one
      new agent wins and a live one is never replaced. See "Phase takeover" in the epic
      plan.'
  - id: coder_bind
    title: Tie a typed coder launch to its plan's bead
    size: medium
    depends_on:
      - takeover
    description:
      'coder_bind: In sase, resolve `#coder:<plan>` to the plan''s project, planner
      session and bead before macros expand, then launch it through the takeover check.
      See "Phase coder_bind" in the epic plan.'
  - id: bob_claim
    title: Let a running agent claim by bead ID or plan
    size: medium
    depends_on:
      - coder_bind
    description:
      'bob_claim: In sase-bob, let `sase bob claim` accept a Bob bead ID or a plan,
      apply the same takeover rule, and print the return instructions; update the
      `/bob_claim` skill to match. See "Phase bob_claim" in the epic plan.'
  - id: proof
    title: Prove the rescue with real bob and SASE
    size: medium
    depends_on:
      - bob_claim
    description:
      'proof: In sase-bob''s end-to-end suite, replay the failed-run rescue and its
      refusals against a real `bob` and a real SASE, and fix what they show. See "Phase
      proof" in the epic plan.'
proposed_by: bbugyi200.athena.dev-3m.plan
proposed_with: claude/opus
parent_bead: dev-3m
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 10:25:29
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_failed_run_takeover.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/bob_failed_run_takeover.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                       | Why                                                                                                                                                                   |
| ------------ | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/bob_failed_run_takeover/bob_failed_run_takeover__final.md][1] | The swarm's final report. This plan builds its recommendation: SASE claims the bead at launch, refuses while the earlier agent may be alive, and keeps the same card. |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/bob_failed_run_takeover/bob_failed_run_takeover__final.md

<!-- sase:links:end -->

# Let a new agent finish a failed Bob task

This plan delivers bead `dev-3m`. It builds the recommendation of
`research:202612/bob_failed_run_takeover/bob_failed_run_takeover__final.md`.

## What changes for you

| Situation                                                    | Today                                                | After this epic                                                |
| ------------------------------------------------------------ | ---------------------------------------------------- | -------------------------------------------------------------- |
| The agent failed and you launch `#coder:<plan>`              | The new agent has no bead, and the card stays Failed | It takes over the bead, and the card says Running, then Review |
| The earlier agent is alive, or waits for your approval       | A second agent starts beside it                      | The launch is refused and names the first agent                |
| You launch two replacements at once                          | Both run                                             | One starts and the other is refused                            |
| The work is already done                                     | It gets built again                                  | The launch is refused and shows how the bead ended             |
| You ask an agent in plain words to finish a bead or its plan | The agent may never claim the bead                   | It claims the bead with `sase bob claim` first                 |

Nothing kills an agent for you, starts a rescue by itself, or makes a second card.

## The takeover rule

`rule` implements this once, in this order. `takeover`, `coder_bind` and `bob_claim` all
use it.

1. **The bead is closed:** refuse, and show how it ended.
2. **Nobody worked on it, or the claimer already owns it:** this is an ordinary claim,
   not a takeover.
3. **The earlier turn finished but its finalizer failed:** refuse. Its work may be
   waiting to land, so recover that first.
4. **Somebody is on it:** refuse and name them. This covers a running turn, a pending
   gate, a monitor, a handoff, automatic recovery, a child epic, a relaunch in progress
   and a parked hijack.
5. **The earlier turn ended less than two minutes ago:** refuse, and say how many
   seconds are left.
6. **The end is not proven, or the agent ran on another machine:** refuse, and say what
   is unknown.
7. **The earlier agent is proven dead:** take over.

Do not write a new "is it dead?" check. SASE's stranded-work verdict already answers
steps 4 to 7: `owned` and `delegated`, `settling`, `unknown`, and `stranded`.

## Where the code differs from the report

I checked the report against sase `6806c5d59e`, sase-core `e83db1f5a1`, sase-bob
`54071b50a4` and bob-cli `78fd7e28da`. I read the code and ran none of it.

- **The bead store's write lock can't pick one winner.** The report relies on it, but
  that lock is a file in one workspace's copy of the store, so two launches in different
  workspaces don't exclude each other. Use `lock_beads` in
  `src/sase/agent/bead_stop/locks.py` instead: it already locks one bead for the whole
  machine.
- **`sase plan approve <plan>` can't rescue a committed plan.** It refuses a plan that
  resolves to its committed copy before it looks for a failed coder, and suggests
  `#coder`. So `#coder` has to work for committed plans too.
- **Launching on a closed bead with an explicit `%id(bead=…)` is a documented feature.**
  It attaches without reopening the bead. This plan leaves it alone; only the bead that
  `#coder` finds by itself is refused when closed.
- **A failed finalizer can leave a bead `open`, not `in_progress`.** Today's refusal
  looks only at `in_progress`, and a claim erases the failure record. Step 3 of the rule
  has to read that record.
- **A plan names its bead in `bead:`.** Only 146 of the newest 400 December plans have
  that field, while all 400 name their project and proposer. A plan without a bead
  launches as it does today, or joins its planner's session.

## Decisions that already govern this

- sase: `decisions:canceled-bead-stops-agents` (a canceled bead stops its agents, now
  including a replacement), `decisions:run-links-to-its-bead`,
  `decisions:below-floor-strands-escalate` (the one takeover that exists today; keep
  it), `decisions:live-bead-not-snapshot` and `decisions:rust-core-required`.
- bob-cli: `decisions:agent-log-keeps-earlier-runs`,
  `decisions:machine-owns-agent-request`, `decisions:review-is-read-from-the-agent` and
  `decisions:task-card-agent-stage`.

## Order

```mermaid
flowchart LR
  credit --> card_resume
  bob_resume --> card_resume
  rule --> takeover
  card_resume --> takeover --> coder_bind --> bob_claim --> proof
```

`credit`, `bob_resume` and `rule` can run side by side.

**`card_resume` must land before `takeover`.** Run again on a Failed card cancels its
open bead, and SASE then stops every agent on that bead. Once replacements are tied to
the bead, a card that wrongly says Failed would offer a button that stops a healthy
agent.

No feature flag is needed: each landed phase is complete for the launches it covers.

## Rules for every worker

- **Open repositories with `/sase_repo`.** The names are `sase`, `sase-bob`, `bob-cli`
  and `gh:sase-org/sase-core`. Read each repository's `AGENTS.md` first. If one has
  moved to another GitHub organization, follow the path that `sase repo open` prints.
- **Never edit Bryan's Bob vault.** Read-only `bob query` is fine. Tests use scratch
  vaults.
- **Overlap:** epic `dev-35.1` (Agent Log) changed the same sase-bob and bob-cli files.
  Its phases are closed, but its land agent may still be committing fixes. Start from
  current `main`.
- **Known test trouble in sase-bob:** `dev-1m` (eight unit tests with stale assertions),
  `dev-1n` (`tests/test_macro_workflow.py` reads the real config) and `dev-15` (the
  source test setup omits the research_swarm provider). Don't file these again.
- **Phase workers create no beads.** Record discovered work as a `PROPOSED FOLLOW-UP:`
  note on your phase bead.
- Run each repository's own check with `sase tool run check` where it has one, and
  update the docs that describe what you changed in the same phase.

## Phase credit

Repository: sase-bob.

- `_return_facts` in `src/bob_sase/sase_api.py` drops `recorded_by` and `run`, which
  sase stores with every return. Keep both in `BeadReturnFacts`. Older returns may lack
  them.
- In `src/bob_sase/harvest.py`, when the recorded worker failed or ended without a
  return and another agent recorded one, judge the card by that agent's completion. This
  applies to `_correct_failed_from_host` and to the ordinary mapping of a run that isn't
  Failed yet.
- Accept that agent only if its own run names this bead (`agent_matches_generation`).
- Wait until it has settled. If it closed the bead but still runs, the card must not say
  Review yet.
- `_map_note` chooses the plan path from a `.plan` name. Choose it whenever the swarm
  had a planner. Older swarms owned by `.final` keep their path.
- Add the returning agent to `agents_to_follow`, so a harvest reads it with the others.
- Keep today's rules for evidence, answers, declined returns and the seven-day window.

> [!decision] hand_return = first_agent A return without an agent run leaves the card
> with the first agent, as today.

> [!decision] hand_return = trust_return A finished return without an agent run moves a
> Failed card to Review, under the same evidence and seven-day rules.

Tests: a second agent returns the work and ends (Review); it closes the bead but still
runs (no Review yet); a planner fails and an agent not named `….plan` finishes (Review);
the returning agent's run names another bead (stays Failed); a dropped or logged card
stays as it is.

## Phase bob_resume

Repository: bob-cli. Read its `cli_rules.md` and `docs.md` memory notes first.

- Add one flag to `bob agents update`, named for resuming a run. `--log-settled` in
  `src/native/agents/cli.rs` and `note.rs` is the pattern for a guarded, dispatch-only
  flag.
- `apply_update` refuses every move from an ended state to an active one. With the flag,
  allow exactly one: from Failed to an active state, for the same request.
- Refuse the flag without `--origin dispatch`, from any other state, for another
  request, on a machine that doesn't own the request, and on a logged, dropped or
  replaced note. Each refusal says why.
- A resume clears the old end time, reason and result, and adds one history line that
  names the new agent. Repeating it for the same agent changes nothing.
- Without the flag, nothing changes.
- Make the flag visible in `--help`, because sase-bob looks there to learn whether the
  installed `bob` has it.
- Keep it general enough for cards that stay Failed after an epic phase is retried. That
  is a follow-up and needs the same option.
- Update `docs/agents.md` and the command catalog. Never edit `Cargo.toml` versions or
  `CHANGELOG.md`; the daily release train ships this.

## Phase rule

Repository: sase-core.

- Add a pure function beside `crates/sase_core/src/stranded_work/`, with its own wire
  types, that implements the seven steps above. Export it through `crates/sase_core_py`.
- Input: the bead's status, assignee and completion-failure record, its stranded-work
  verdict, the claiming agent and session, and the current time.
- Output: take over, ordinary claim, or refuse, with a stable reason code, the earlier
  owner, who or what holds the bead, and the seconds left while a turn settles.
- Treat the verdict's `close_failed` cause and a completion-failure record as step 3.
- An unknown verdict state refuses. It never takes over.
- Test every verdict state and stranded cause, a missing verdict, and the exact end of
  the two-minute wait.

Don't change the verdict itself or `claim_for_agent_launch`, which already reassigns an
`in_progress` bead.

## Phase card_resume

Repository: sase-bob. Test with a `bob` built from `bob_resume`; `tests/e2e/README.md`
explains `BOB_E2E_BIN`.

**Ledger.** Add one operation to `src/bob_sase/ledger/store.py`, modeled on
`upgrade_mode`. In one transaction it checks that the request is Failed and still the
anchor's current request, replaces the worker's name and run (and a swarm's lead), and
moves it to Launched. The general `transition` still refuses Failed to Launched. Update
the existing test that says this never happens so that it names the one operation that
may.

**When to resume.** All of these must hold:

- The card is Failed, current, and not dropped, logged or replaced.
- The bead is `in_progress`.
- Its assignee is a different agent whose own run names this bead, or the same session
  has started again with a newer run.
- That agent is running now. How long ago the first one failed doesn't matter.

So `_harvest_one` and `agents_to_follow` must look at Failed cards older than seven days
when their bead is `in_progress`. Read the bead first, so that an old Failed card costs
one cheap check.

**Card.** Write it through bob's new flag. Detect the flag the way `--log-settled` is
detected.

> [!decision] old_bob = skip Without the flag, leave the card and the ledger Failed.
> `credit` still corrects the card at the end.

> [!decision] old_bob = skip_and_tell Do the same, and send one notice per machine that
> asks for a `bob` update.

**Alerts.** `_notify_failed_card` sends one alert per request. Send another when a
replacement fails. Keep today's key for a request's first worker, or every old Failed
card would alert again after the update.

Tests: Failed to Running to Review; the replacement fails too and alerts once more; a
retry that joins the first agent's session shows Running; a failure older than seven
days with a running agent shows Running; dropped, logged and replaced cards never come
back; an agent not tied to the bead changes nothing. Update the state table and
Notifications in `docs/dispatch.md`.

## Phase takeover

Repository: sase. Read its `lint_and_test.md` and `symvision.md` memory notes first.

- Move `sase-core-revision.txt` past `rule`'s commit with `just ratchet-core-revision`,
  and add a thin Python facade next to `src/sase/core/stranded_work_facade.py`.
- **Check before launch.** When a launch names a bead that another agent holds, collect
  the verdict for that one bead (`collect_stranded_work_snapshot(project, bead_ids=…)`)
  and apply the rule. Do it before a workspace is prepared or a model starts, and off
  the TUI's event loop.
- **Refuse clearly.** Raise a `StartRefusedError`, so no fallback starts something else.
  Say who holds the bead, what they are doing, and the next command. Reuse the wording
  in `src/sase/bead/stranded_presentation.py`. Show it both in the terminal and in the
  TUI.
- **Stamp the permission.** When the check allows a takeover, pass the bead and the
  earlier assignee to the runner in a one-shot variable, like
  `SASE_AGENT_FORCE_REUSE_BEAD`.
- **Check again when claiming.** `claim_bead_for_agent_launch` in
  `src/sase/axe/run_agent_runner_bead.py` takes `lock_beads` for the bead and reads a
  fresh store. It takes over only if the stamp is present, the assignee is still the
  stamped one, and the rule still allows it. Hold the lock until the claim is committed
  and published.
- **Without a stamp, keep today's refusal.** That stops an automatic restart of the old
  agent after a takeover.
- **Leave a note on the bead** that names both agents and says where the old one's saved
  work is, if any. Tell the new agent the same at the top of its prompt.
- Export one function that applies the rule and claims for an agent that is already
  running. `bob_claim` calls it.
- Keep these working: an explicit launch on a closed bead, forced name reuse, the strand
  escalation takeover, `sase bead work <task>`, `sase bead work <epic>`, and members
  joining the owner's session.

Refusal details:

- A parked hijack counts as alive. Suggest finishing `sase agent recover NAME` or
  running `sase agent kill -n NAME`.
- After a finalizer failure, name the turn and where its work is. Suggest a way to
  recover the work and a way to give it up, and test that both commands really work.

> [!decision] live_agent = stop_first The refusal prints `sase agent kill -n NAME`.
> There is no option to force a takeover.

> [!decision] live_agent = kill_option Also add one `sase run` option that stops the
> named agent through the same code as `sase agent kill`, waits until its processes are
> gone, and then applies the rule. It refuses when that agent waits at a gate, and it
> never applies unless typed. Follow `cli_rules.md`.

Tests: two launches at once from different workspaces, where exactly one starts; a
planner waiting for approval; a killed owner (allowed) and a parked hijack (refused); a
launch inside the two minutes; an earlier agent on another machine; an automatic restart
after a takeover; an `open` bead with a completion failure; and a store that changes
between the two checks.

Document the rule in sase's bead reference docs.

## Phase coder_bind

Repository: sase.

- **Find `#coder` before macros expand.** There are two places:
  `prepare_launch_workspaces`, reached from `launch_agents_from_cwd`, and
  `expand_prompt_for_typed_launch`. After expansion the macro is only a sentence. Use
  one shared step and the existing macro scanner.
- **Resolve the plan** with the helpers `sase plan approve` uses in
  `src/sase/main/plan_direct_approval_*.py`: planner, project, placement and bead. Move
  shared code to a neutral module instead of copying it.
- **Bind the launch.** Join the planner's session when that is possible, otherwise add
  the bead to `%id(…)`. In both cases run the takeover check first.
- **Leave a prompt alone** when it already names a session or a bead, as the prompts
  from `sase plan approve` do. When it names only the agent, keep the name and add the
  bead.
- **Work out the project** from the plan's `project:`. Committed copies lose that field,
  so fall back to the prefix of the bead ID. With no project typed, use the plan's.
- **A plan with no bead and no planner session** launches as it does today.
- **An epic plan:** refuse and print `sase bead work <plan>`.
- **Two different plans in one prompt segment:** don't guess. Launch as today, with a
  notice.
- **A plan still waiting for approval:** the rule refuses it, because its planner's gate
  holds the bead. Point to that gate.
- `resolve_bead` returns nothing both for a closed bead and for one it can't find. Tell
  these apart here.

The video on the Bob task shows this happening: it launched `+dev #coder:…` on a plan
whose bead is `fleet-4l`. Under the default, that launch is refused once with a
corrected prompt.

> [!decision] wrong_project = refuse Refuse and print the whole prompt with the right
> project tag, ready to paste.

> [!decision] wrong_project = switch Launch in the plan's project and say so in the
> launch output and at the top of the prompt.

> [!decision] closed_bead = refuse Refuse, show the bead's return or close reason, and
> suggest `sase bead open <id>`.

> [!decision] closed_bead = unbound Launch without a bead, as today, with a notice that
> the bead is closed.

Tests: both launch paths; `#coder:path` and `#coder(path)`; a scratch plan and its
committed copy; a dismissed planner session; `sase plan approve` on a failed coder whose
session was dismissed, which I expect the runner refuses today; several segments in one
prompt; and a wait before the launch. Update the `#coder` entry in the macro docs and
`docs/guides/recover-interrupted-agent.md`.

## Phase bob_claim

Repository: sase-bob.

- `sase bob claim` takes a task locator today. Let it also take a Bob bead ID or a plan.
  Resolve a plan with the code from `coder_bind`. Refuse a bead that isn't a Bob task,
  and say what to do instead.
- Apply the rule through the function from `takeover`. `assign_in_progress_in_store`
  refuses a bead that somebody holds, and it stays that strict for fresh drafts.
- After a takeover, bind the running turn to the bead, point the ledger at it through
  `card_resume`'s operation, and print the same return instructions that a fresh claim
  prints.
- An agent that already works on another bead is still refused (`already_bound`).
- Refuse a declined run and point to Request changes.
- Repeating the command after success prints the instructions again and changes nothing.
- Update `skills/bob_claim.md`: use it when asked to finish a Bob bead or its plan, and
  never when only reading one. Update `docs/commands.md`. Deploy the skill only from
  landed code, the way this repository documents.

Tests: claim by bead ID and by plan; each refusal in the rule; a second run of the
command; a bead that isn't a Bob task; and a bound agent.

## Phase proof

Repository: sase-bob, `tests/e2e`. Use a real `bob` with the resume flag and a real SASE
from source. The unit tests' fake vault doesn't enforce bob's ban on Failed to Running,
so passing there proves little.

1. A run fails, `#coder:<plan>` starts, and the card goes Running, then Review.
2. Two replacements start at once, and exactly one runs.
3. A planner waiting for approval is not replaced.
4. The old agent's automatic restart after a takeover is refused.
5. The replacement closes the bead but still runs, and the card doesn't say Review yet.
6. A killed owner can be replaced; a parked hijack can't.
7. A dropped, a logged and a replaced card never come back.
8. The replacement fails too, and a second alert arrives.
9. A running agent claims the bead with `sase bob claim <bead-id>`, and the card follows
   it.

Skip these tests when the installed `bob` lacks the flag, as the `--log-settled` tests
do. Fix small defects here. For a larger one, leave a note on this phase's bead.

## Landing

The land agent does this in order:

1. Confirm that all eight phases are closed and that their commits are on each
   repository's `main`.
2. Check which released `bob` has the resume flag. If none does yet, say so in the
   closing note: until one is installed, a rescued card stays Failed while the new agent
   works. Bryan should not press Run again on it then, because that would stop the new
   agent.
3. **Record the return for `dev-3m` before closing this epic.** Replace `<plan-ref>`
   with this plan's own reference or URL:

   ```bash
   sase bead return dev-3m -o done \
     -s 'A new agent launched on a failed Bob task now takes over its bead, and the same Agent Card goes back to Running, then Review.' \
     -v 'On a Bob task whose run failed, launch #coder:<plan>. The card turns Running, then Review. Launch it again while that agent works: it is refused and names the agent.' \
     -e <plan-ref> \
     -e research:202612/bob_failed_run_takeover/bob_failed_run_takeover__final.md
   ```

   If something didn't land, use `-o partial` and say what is missing.

4. Close this epic. Its close does not replace the return on `dev-3m`.

## Left out

- Taking over from another machine, starting rescues automatically, and rerunning a
  failed research stage. For the last one, launch the swarm again.
- New attempt IDs, a reservation protocol, and a separate `sase bob reclaim` command.
- Any change to Run again and Request changes. They mean "start over".

Follow-ups for the land agent to file through `/sase_new_task`, unless they exist by
then:

- **Cards that stay Failed after an epic phase is retried.** They can use the same
  resume option. See `research:202612/bob_agent_status_after_phase_retries__cdx.md`.
- **SASE updates that crash running agents.** One of the swarm's reports blames an
  update for both rescues it studied. Nobody has rechecked that, so the bead should ask
  for a check first.
