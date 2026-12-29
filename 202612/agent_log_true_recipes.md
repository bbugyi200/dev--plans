---
tier: tale
title: Make the Agent Log true for runs without a recipe, and land dev-35.1
goal: "A logged run that had no SASE block never shows a later draft as its recipe, the
  Agent Card's History reads every agent note with a saved block, and epic dev-35.1 is
  closed.

  "
size: small
proposed_by: bbugyi200.athena.dev-35.1.land
proposed_with: claude/opus
bead: dev-35.1
create_time: 2026-12-29 09:48:56
status: wip
---

- **PARENT:**
  [202612/obsidian_agent_log.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_agent_log.md)
- **BEAD:**
  [dev-35.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-35/dev-35.1.md)

# Make the Agent Log true for runs without a recipe, and land dev-35.1

Epic `dev-35.1` is done except for two defects that it caused. The land agent reproduced
both. Fix them, then close the epic. Its plan is `plan:202612/obsidian_agent_log.md`.

## What is wrong

**1. The log can show a recipe that never ran (bob-cli).** A claim saves the task's SASE
block on the agent note. A task without a block saves nothing, which looks the same as a
run from before Bob saved blocks. For those old runs, `bob agents drop --log` copies the
block that the task has now. So this happens today:

1. A task without a SASE block gets `#agent`, runs, and returns.
2. You write the next recipe, `#plan My NEXT draft`, and then press `d`.
3. The Agent Log says that the finished run used `#plan My NEXT draft`.

**2. History can break on a saved block (bob-plugins).** `agentCardHistory` in
`plugins/bob-ledger-tools/src/142n-agent-card-model.js` ends a code fence at any fence
of the same character and ignores its length. It also reads timeline lines inside
fences. Agent notes now hold the task's SASE block, so:

- A recipe with one unbalanced inner fence gives "History unreadable: the managed region
  is damaged".
- A recipe that contains `**Timeline**` and a stamped line adds an event that never
  happened.

## A change to the approved contract

The epic's plan says that a task without a block gets no `recipe` key, and that its
agent note stays byte-identical. This plan changes that: such a claim now writes
`recipe: none`. Without a mark of some kind, Bob can't tell the two cases apart.

An older `bob` that logs such a run writes "Recipe not saved" when the task has a draft.
That is harmless. sase-bob and the plugins don't read the key.

## Rules

- Open both repositories with `sase repo open`: `bob-cli` and `gh:bobs-org/bob-plugins`.
  Read each `AGENTS.md` first.
- Use scratch vaults only. Never edit or test against the real vault.
- bob-cli: read `docs.md` with `sase memory read -p bob-cli` before you edit docs. Never
  edit the version or the changelog.
- bob-plugins: edit `src/` fragments, never `main.js`.
- No memory note changes. The Agent Log records stay true.

## Step 1: bob-cli

- In `src/native/agents/note.rs`, `AgentNote::save_recipe` stores `none` in
  `facts.recipe` for `SaseBlock::Absent`. `Invalid` still stores nothing. Give the value
  one named constant and one helper that says "this run had no block". `saved_recipe()`
  stays `None`.
- In `src/native/agents/log_run.rs`, `Recipe::of` checks that helper first. It then
  returns `LogRecipe::None`, `RecipeLogged::None` and `is_on_task: false`, so the entry
  has no block and the task keeps its draft.
- In `src/native/agents/cli.rs`, the text of `bob agents show` says "no longer the one
  that was saved" for any `recipe` without a saved block. It must say nothing for
  `none`. In JSON, `recipe` is `"none"` and `saved_recipe` stays null.
- A manual bind still writes no `recipe`. A retried claim still changes nothing.
- Update `docs/agents.md`: the `recipe` row of the key table, "The saved SASE block",
  and the table under `drop --log`, which gets a row for a run that had no block. Check
  what `docs/reference/json-outputs.md` says about `recipe`.

Tests:

- `src/native/agents/recipe_tests.rs`: the test that expects an unchanged note for
  `Absent` now expects only the new key. `Invalid` stays as it is.
- `tests/cli/agents_claim.rs`: `a_claim_without_a_block_or_from_before_saves_none` now
  expects `recipe: none` for a new claim. Keep its retry check, and keep a case for a
  note from an older Bob, which has no key. The test's empty fence follows what
  `SaseBlock` says about it: the key only if that is `Absent`.
- `src/native/agents/log_run_tests.rs`: add rows to
  `the_recipe_that_ran_is_logged_and_a_draft_stays` for `recipe: none` with a draft on
  the task (`none`, `kept`) and without one (`none`, `none`). The rows for notes without
  the key stay as they are.
- `tests/cli/agents_log.rs`: the three steps above with the real binary. The entry has
  no SASE block, and the draft is still on the task.
- One queued claim of a task without a block, in `tests/cli/agents_queue.rs`.

## Step 2: bob-plugins

- `agentCardHistory` uses `planFenceMarker` and `planClosesFence` from
  `050-plan-budget.js`, which is in the same script scope and comes earlier in
  `fragments.json`. Skip fenced lines both when it looks for the region's markers and
  when it collects timeline entries.
- `agentRunLogReceipt` in `142y-agent-run-log-model.js`: when `task_recipe` is `kept`
  and `recipe` is `none`, say "Logged. Your new recipe is unchanged." Today it says "The
  recipe also stays on the task", which would be wrong.
- Tests: in `scripts/test-ledger-tools-agent-card.cjs`, extend AC-card-6 with a longer
  fence around an unbalanced inner fence, a region marker inside an inner fence, and
  timeline text in the recipe. In `scripts/test-ledger-tools-agent-run-log.cjs`, add the
  receipt.
- Run `npm run build` and `npm run docs:gen`.

## Step 3: check

- bob-cli: `sase tool run check` and `just docs-check`.
- bob-plugins: `npm test`, `npm run validate`, then `bob plugins sync` under that
  repository's rules.
- bob-plugins in real Obsidian, on athena, with a debug `bob` from step 1:
  `BOB_AGENT_LOG_BOB=<absolute debug bob> npm run test:e2e:agent-run-log`.
- These failures are known and have task beads. They don't block the landing:
  - `dev-19`: the `api.taskLinks` time limit on a busy machine. Repeat that file alone.
  - `dev-1z`: other CPU limits on a busy machine.
  - `dev-3s`: the task-tags fallback fixture, only when `BOB_CLI_DIR` is set.

## Step 4: close the epic

Do this in the same turn, after step 3 passes. Don't wait for the commit, its push or
CI. The follow-up triage is finished and noted on `dev-35.1`.

1. Run `sase bead epic-symbols dev-35.1`. It listed nothing at planning time. Resolve
   anything that it lists now. Re-key an entry only if a later open bead needs it.
2. `dev-35` needs a return before the epic closes:

   ```bash
   sase bead return dev-35 -o done \
     -s "d on an Agent Card now files the run in the task's Agent Log, stops leftovers, and lets the next #agent run start, linked to the old one" \
     -v "On the Mac, press d on a returned run's Agent Card, write a new recipe with a on the Task Card, and launch. The log keeps the old run, and the new bead derives from the old one." \
     -e plan:202612/obsidian_agent_log.md \
     -e research:202612/obsidian_agent_log/obsidian_agent_log__final.md
   ```

3. `sase bead close dev-35.1 --note "<what you verified in steps 1 to 3>"`. Never use
   `--force`. If the close is refused, fix the reason and close again.
4. The `dev` project has no Justfile, so there is no `just symvision` to run. If it has
   one by then, run it.
5. Set `status: done` in the frontmatter of the epic's plan file,
   `202612/obsidian_agent_log.md` in the `dev` project's plans repository. Change
   nothing else there.
6. Read `dev-35`. It should have closed together with the epic. If it is still open,
   close it with `sase bead close dev-35 --note "<what you verified>"`. It has no
   parent.
