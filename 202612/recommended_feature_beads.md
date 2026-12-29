---
tier: epic
title: Build the four feature beads that dev-42 recommended
goal: "sase-bob sets up against SASE source without compiling Rust and passes its
  research tests, bob names the machine that owns each agent run, relating a task says
  when that starts an agent (in the terminal and in Obsidian), and the public research
  index and the Bob repositories' docs link to each other.

  "
phases:
  - id: setup
    title: Set up sase-bob from a prebuilt core, with the research provider
    depends_on: []
    size: medium
    description:
      "setup: In sase-bob, let `just install-venv` install a prebuilt sase-core wheel
      named by SASE_CORE_WHEEL, and always install the research provider in a source
      setup, locally and in CI. Covers dev-2j and dev-15."
  - id: owner_view
    title: Name the owning machine in bob agents list and show
    depends_on: []
    size: small
    description:
      "owner_view: In bob-cli, add `owner` and `owned` to every agent note's JSON, and
      name the machine in the text of `bob agents list` and `show`. First half of
      dev-3p."
  - id: owner_use
    title: Read the owner in sase-bob instead of probing for it
    depends_on:
      - setup
      - owner_view
    size: small
    description:
      "owner_use: In sase-bob, decide whether a logged run is this machine's from the
      note's `owned` field. Keep the old probe when the verdict is missing or null.
      Second half of dev-3p."
  - id: starts_cli
    title: Say which agents bob task relate starts
    depends_on: []
    size: medium
    description:
      'starts_cli: In bob-cli, add `agent_starts[]` to the JSON of `bob task relate` and
      "starts 1 agent" to its text. Fix how both relate and capture count starts through
      a finished replacement. First half of dev-2q.'
  - id: starts_notice
    title: Show the started agents in Obsidian's relate notice
    depends_on:
      - starts_cli
    size: small
    description:
      'starts_notice: In bob-plugins, add "starts 1 agent" to the notice that follows a
      closing label which moves dependent tasks. Second half of dev-2q.'
  - id: links
    title: Link the public research and the Bob docs both ways
    depends_on:
      - setup
      - starts_notice
    size: medium
    description:
      "links: Index the plan review study under bob-plugins, link it and its docs page
      both ways, and apply the reviewer's choices for the memory table and the sase-bob
      study. Covers dev-23, dev-y and dev-o."
decisions:
  sase_bob_study:
    ask: Also publish a public edition of the sase-bob design study (dev-o)?
    default: true
    why:
      dev-42 suggests doing it with dev-23. It is the largest part of the links phase.
    answer: true
  update_links_note:
    ask: Add the four missing repositories to the table in public_research_links.md?
    default: true
    memory:
      - public_research_links.md
    corrects: This table records how to edit each one.
    answer: false
proposed_by: bbugyi200.athena.dev-43--review
proposed_with: codex/gpt-6.3-astra
parent_bead: dev-43
decided_by: reviewer
decided_via: cli
create_time: 2026-12-29 18:49:49
status: wip
---

# Build the four feature beads that dev-42 recommended

## What this covers

dev-42 ranked the feature beads that agents filed in the last week. Its report is
`research:202612/feature_beads_worth_working.md`. dev-43 asks for all of the recommended
ones.

| Rank | Bead                              | Phases                        | Repositories                         |
| :--: | --------------------------------- | ----------------------------- | ------------------------------------ |
|  1   | dev-2j, with dev-15               | `setup`                       | sase-bob                             |
|  2   | dev-3p                            | `owner_view`, `owner_use`     | bob-cli, sase-bob                    |
|  3   | dev-2q, with the Obsidian message | `starts_cli`, `starts_notice` | bob-cli, bob-plugins                 |
|  4   | dev-23, with dev-y and dev-o      | `links`                       | research, dev, bob-plugins, sase-bob |

The report told dev-23 to wait for the repository move. The part it waited for has
landed: dev-3w.1.7 is closed, and links in all of these repositories already use
`bugyi-life`.

**Left out on purpose**

- **dev-3i** stays snoozed until January 28. It needs 30 days of use first.
- **dev-1p** missed the report's window, and it needs a design decision of its own.
- **dev-2k** (the macro language server in SASE's own setup) is a separate SASE bug.
- **`bob task close-after`** also completes tasks without naming agents. dev-2q doesn't
  ask for it.

## Rules for every phase

- Open each repository with `/sase_repo`, one at a time. Two opens at once can drop one
  from the run's record (dev-2n). Read its `AGENTS.md` when it has one.
- Read each task bead in scope. If one is closed or already being worked, note that on
  the phase bead and skip only that work.
- Don't close the task beads. The land agent does that once the commits are on the
  remote.
- Run guarded checks with `sase tool run check`, never a parallel script of your own.
- Keep JSON changes additive and `schema_version` unchanged. Both bob-cli phases edit
  `docs/reference/json-outputs.md`. Keep their combined edits under its 6,000-word limit
  (5,989 now, dev-b).

## Phase setup

_Repository: sase-bob. Beads: dev-2j, dev-15._

Today `install-source-sase` in the `Justfile` always runs `maturin develop --release`.
It also never installs `sase-research-artifacts`, so research tests fail in every fresh
source environment.

**Earlier planning check.** With sase-bob `f455b47`, sase `ffd082e23d`, a Master Gate
wheel and the Git provider, the planner reported 478 passes in `test_scan.py`,
`test_draft.py`, `test_entry_points.py` and `test_section_split.py` on Python 3.13 with
an empty `HOME`. The full suite still needs checking.

### The core wheel

`just install-venv` picks its sources like this:

| `SASE_PYTHON_PATH` | `SASE_RUST_CORE_PATH` | `SASE_CORE_WHEEL` | Result                                                  |
| :----------------: | :-------------------: | :---------------: | ------------------------------------------------------- |
|         –          |           –           |         –         | SASE from PyPI, as today                                |
|        set         |          set          |         –         | Compiles the core, as today                             |
|        set         |        either         |        set        | Installs the wheel and never calls maturin or cargo     |
|         –          |          any          |        set        | Exits 2: the wheel needs `SASE_PYTHON_PATH`             |
|        set         |           –           |         –         | Exits 2, as today, and the message also names the wheel |
|         –          |          set          |         –         | Exits 2, as today                                       |

- Allow `SASE_RUST_CORE_PATH` beside a wheel. The real SASE tests in `just e2e` need it.
- A value that isn't an existing `.whl` file exits 2 before anything is installed, and
  the message names the path.
- In the overrides file, the line `sase-core-rs @ file://<absolute wheel path>` next to
  the existing `-e <sase>` line makes one install enough. A second run with a different
  wheel of the same version must replace the first. Test that, and force the reinstall
  if needed.
- Print which core was installed. CI puts `sase-core-sha.txt` beside the wheel. Compare
  it with `sase-core-revision.txt` in the SASE checkout and print one line: it matches,
  it differs (a warning with both revisions), or the revision is unknown because the
  file isn't there. Don't stop on a difference: a newer core usually works, and a
  matching wheel may not exist.
- Finish by importing `sase_core_rs` in the new environment, so a wheel for another
  platform fails here and not in the tests.

### The research provider

- Every source setup, with or without a wheel, installs `sase-research-artifacts` with
  `--no-deps`: from `SASE_RESEARCH_ARTIFACTS_PATH` when that is set, else from
  `git+https://github.com/sase-org/sase-research-artifacts` (public, default branch
  `master`).
- dev-15 found that PyPI's 0.2.0 rejected the recipe and source 0.3.1 worked.
- A path that isn't a checkout exits 2. If the Git install fails, the message names the
  variable.
- In `.github/workflows/ci.yml`, check the provider out in both jobs beside SASE and the
  core, and set the variable.
- Leave the PyPI setup alone, and keep the capability check in `enforcement.py` strict.

### Tests and docs

- Add `tests/test_install_recipe.py`. Run a copy of the `Justfile` with a fake `uv` that
  records arguments. Stub `maturin develop --release` to succeed only in the
  source-build case. Fail on any compiler call with a wheel. Cover the table, invalid
  paths, both provider sources, all three revision messages and a path with a space.
- `tests/test_section_split.py` fails instead of skipping when `SASE_RUST_CORE_PATH` is
  set. Do the same for `SASE_CORE_WHEEL`.
- In README Development, show how to choose a successful `RUN_ID`, download into a new
  `EMPTY_DIR` and compare revisions.

  ```bash
  gh run list -R sase-org/sase -w "Master Gate" -b master -s success -L 5
  gh run download "$RUN_ID" -R sase-org/sase -n sase-core-wheel -D "$EMPTY_DIR"
  cat "$EMPTY_DIR/sase-core-sha.txt" "$SASE_PYTHON_PATH/sase-core-revision.txt"
  ```

  Say that CI builds this wheel for Linux x86-64 only, so a Mac still compiles.

- In `tests/e2e/README.md`, drop the manual provider install and mention the wheel.

**Done when** a fresh environment without `cargo` installs a wheel at the pinned
revision and passes the research and section-split tests with `SASE_CORE_WHEEL` set. Run
`sase tool run check`. Verify any remaining failures against the unchanged base (see
dev-1m, dev-1n and dev-2l). If Master Gate has no match, try SASE's source CI artifact.
A different revision is useful for diagnosis but cannot verify the pin.

## Phase owner_view

_Repository: bob-cli. Bead: dev-3p. Follows `decisions:machine-owns-agent-request` and
`decisions:machine-is-known-by-its-row`._

`list_row_json` and `note_json` in `src/native/agents/cli.rs` build every JSON view of
an agent note. Add two keys to both:

| Key     | Meaning                                                                                                                                                                         |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `owner` | `MachineRouting::note_owner(dispatch_host)`, the value that `logged_runs[]` already has: the machine in `dispatch_host` while it is configured, else the default one, else null |
| `owned` | Use `require_note_owner`, as `bob agents update --origin dispatch` does. True on success, false for `not_writer` or `wrong_machine`, null for invalid routing                   |

`owned` goes slightly beyond the bead. Without it, sase-bob would have to compare names
and repeat Bob's rules for unset writers and unlisted hosts.

- `redo`, `bind`, `accept`, `drop` and `update` share `note_json`, so they gain both
  keys too. Load the routing once per command, not once per note.
- Invalid routing makes both keys null and adds one warning to `list`. Keep existing
  errors when `AgentsVault::open` can't read the config. Never relax a write check.
- **Text.** For notes with `origin: dispatch`, `show` gets an `owner` row. `list` adds
  `@<owner>` after the project when at least two machines are configured. A manual bind
  shows neither: its `owner` is only the default machine, not where it ran.
- **Docs.** Update the `list` row and `agent_note` descriptions in `docs/agents.md` and
  the row in `docs/reference/json-outputs.md`. `host` stays the actual hostname.
- **Tests.** This machine's run, another machine's run, an old name listed in `hosts`, a
  host that is no longer configured, a note without `dispatch_host`, a manual bind, an
  unset writer, and an invalid list. In each case `owned` must agree with what a
  dispatch update without any facts does.

**Done when** `sase tool run check` and `just docs-check` pass.

## Phase owner_use

_Repository: sase-bob. Bead: dev-3p. Follows `decisions:agent-log-keeps-earlier-runs`._

`BobClient.owns_note` sends a dispatch update without any facts and reads the refusal.
`LogDesk._one` in `logged_runs.py` calls it only for a run missing from the ledger. It
already holds the note from `bob agents list`. Keep that scope and the settlement write.

- Parse `owner` and `owned` into `AgentNote`. Both are `None` when bob doesn't send
  them.
- Make `owns_note` take the note. Return a boolean `note.owned` without starting a
  process. For `None`, keep the probe. `wrong_machine` and `not_writer` return false.
  Other errors still raise so the next tick retries.
- Update the `LogBob` protocol and let `tests/fakes/fake_vault.py` model both versions.
  Use `tools/record_bob_fixtures.py --bob "$BOB_E2E_BIN"` with repeated `--only` for
  changed note fixtures. A full refresh overwrites old request fixtures and expects
  schema 2, which current bob no longer returns.
- Rewrite the paragraph in `docs/bob-contracts.md` that says no view of a note names its
  `dispatch_host`.
- **Tests.** Both booleans skip the probe. Missing and null verdicts still probe. A
  failed probe defers settlement.

**Done when** the check has no new failures and `just e2e tests/e2e/test_logged_runs.py`
passes with `BOB_E2E_BIN` set to the absolute path of a debug `bob` built with
`owner_view`.

## Phase starts_cli

_Repository: bob-cli. Bead: dev-2q. Follows `decisions:agents-wait-on-their-tag`: Bob
alone gives the verdict, so reuse the rule and don't write a second one._

`bob capture` calls `agent_waits::find_agent_starts` on its planned batch.
`bob task relate` plans the same kind of batch in `prepare_after_plan`
(`src/native/capture/relation_gesture.rs`) and never asks.

- Call it on the mutable batch after the question check and before `finish_prepared`.
  Carry the result in `PreparedRelationGesture`.
- **JSON.** In `src/native/task_relate.rs` add top-level `agent_starts[]` to the relate
  fields in `prepare`. Match capture's shape, omit empty results and keep preview and
  write in sync.
- **Text.** In `render_item_human`, append `copy::starts_agents` to the completion line
  as capture does (` · starts 1 agent`). Share the count of unnamed starts from
  `print_close_results` for the separate `⧗ starts 1 agent` line.
- **Docs.** §24.5 "Agents that a completion starts" and MD9 in `docs/task-relations.md`,
  and the `bob task relate` row in `docs/reference/json-outputs.md`.
- **Tests** in `tests/cli/task_relate.rs`. For the same draft, `agent_starts` equals
  capture's. Cover one and two agents, an agent that something else still holds, a
  cancel label, no `agent_wait_labels`, and the two moving cases below.

**Moving labels.** If B waits for A and a complete label replaces A with C (§24.2),
`wait.locator` names C. Today's `find_agent_starts` misses A in `wait.through` when C
was already finished. Match newly completed tasks along that path too, once per task.
Keep Bob's existing verdict. Test both commands with C finished (one start, A in
`after[]`) and unfinished (none). A cancel alone reports no start.

**Done when** `sase tool run check` and `just docs-check` pass.

## Phase starts_notice

_Repository: bob-plugins. Bead: dev-2q._

Obsidian runs `bob task relate` only for a closing label that moves dependent tasks.
Other completions already say `starts 1 agent`. Because of the rule above, this message
will be rare. It closes the last silent case.

- In `bob-navigation-hotkeys`, count `agent_starts` in `relationMovePreviewSummary`
  (`src/428c-relation-move-preview.js`). Use the applied report for the notice.
- In `formatRelationMoveSuccessNotice` (`src/429b-relation-move-commit.js`), add
  `agentWaitCopyStarts(count)` right after `✓ completed`:
  `🪢 Fix the lexer — implemented by → Write the parser · ✓ completed · starts 1 agent`.
- Don't add it to the confirmation nonce. An agent that becomes free between the preview
  and the write must not ask you to confirm again.
- A bob without the key adds nothing.
- **Tests** in `scripts/test-navigation-relation-move-commit.cjs` cover zero, one and
  two starts, a missing or malformed key, a cancel and a count that changes after
  preview.
- Update the "Before you commit" list in `docs/agent-waits.md`.
- Run `npm ci`, `npm run build`, `npm test` and `npm run docs:check`. Follow
  `docs/develop/deployment.md` for the isolated smoke check, preview,
  `bob plugins sync --repo "$PWD" --no-pull` and post-sync check. Never pass `-F`.

**Done when** those checks pass and the vault has the new build. If sync refuses an
overwrite, follow the recovery steps in `AGENTS.md`.

## Phase links

_Repositories: the research sidecar, dev, bob-plugins, sase-bob. Beads: dev-23, dev-y,
dev-o. Read `public_research_links.md` through `/sase_memory_read`._

This phase follows `setup` because both edit the sase-bob README, and `starts_notice`
because both must sync bob-plugins. Read each report and the index with
`sase artifact read`.

1. In `202612/public_repositories.md`, add the heading
   `## [bobs-org/bob-plugins](https://github.com/bobs-org/bob-plugins)` with a row for
   `obsidian_plan_review/obsidian_plan_review.md`.
2. Move the study's "Public research edition" line from the end to just below the title.
   Link the
   [plan reader docs](https://github.com/bobs-org/bob-plugins/blob/master/docs/agent-plan-reader.md).
   The docs already link the study. Keep "All topics" last.
3. In the bob-plugins README, add a `Public background:` bullet under Documentation that
   links `#bobs-orgbob-plugins` in the index.
4. In the dev README's "Public repository research" section, add a **bob-plugins**
   bullet and change "six public repositories" to "seven".

`202612/mac_gateway_for_agent_card.md` gets no row. It answers a question about Bryan's
own machines at one point in time, and the memory note keeps such reports out of the
index.

> [!decision] sase_bob_study Write
> `202612/bob_sase_agent_loop/bob_sase_agent_loop_public_design.md`, a condensed public
> edition of `bob_sase_agent_loop.md` in the same folder. Use
> `snipstop_shared_snippet_engine/snipstop_public_design.md` as the model. Open with a
> link to the implementation, month and "Public research edition". End with related
> studies and `[All topics](../public_repositories.md)`. Explain the decisions that
> sase-bob still follows and the alternatives that lost, checked against today's code.
> Use made-up examples. Leave out hostnames, live vault counts, the machine inventory,
> and screenshots, and don't link the unsanitized original. Add its row under the
> existing sase-bob heading, one link each in `docs/macro.md` and `docs/dispatch.md`,
> and name it in the README's `Public background` bullet and the dev README's
> **sase-bob** bullet. The original report stays as it is.

> [!decision] sase_bob_study = no Leave dev-o open. Nothing else in this phase changes.

> [!decision] update_links_note Through `/sase_memory_write`, add these rows to the
> Repositories table, then run `sase memory init`. Confirm each branch and location
> first. Change nothing else in the note.
>
> | Repository             | Open with                                | Branch   | Link locations                                                                                          |
> | ---------------------- | ---------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------- |
> | `bbugyi200/snipstop`   | `sase repo open snipstop`                | `main`   | README **Public background:** bullet; hand-written `docs/*.md`, never generated `docs/cli-reference.md` |
> | `bobs-org/bob-cli`     | `sase repo open bob-cli`                 | `master` | README **Public background:** bullet; `docs/*.md`, never generated `docs/reference/cli/` pages          |
> | `bobs-org/bob-plugins` | `sase repo open gh:bobs-org/bob-plugins` | `master` | README **Documentation**; hand-written `docs/*.md`                                                      |
> | `bobs-org/sase-bob`    | `sase repo open sase-bob`                | `main`   | README **Public background** bullet; `docs/*.md`                                                        |

**Done when** every link target exists on the remote or in this phase's diff, fragments
match, no private detail is added, and `git diff --check` and each repository's
formatter and docs check pass. Even the bob-plugins README edit requires
`bob plugins sync`. Use the tested checkout and the same overwrite rules as
`starts_notice`.

## Landing

The land agent does this in order:

1. Confirm that all six phases are closed and that their commits are on each
   repository's default branch.
2. Confirm that sase-bob's CI no longer fails research tests. Other known failures may
   remain (dev-1m, dev-1n, dev-2l).
3. Re-read the task beads. Close only verified work with a note naming the commits and
   checks. Verify dev-2j and dev-15 separately. Each of dev-3p and dev-2q needs both
   halves.
4. Check dev-23's plan reader links, dev-y's table updates and dev-o's public edition
   and links. Each needs its memory row to close. Leave incomplete or declined tasks
   open and note what remains. Leave dev-3i snoozed.
5. **Record the return on `dev-43` before closing this epic**:

   ```bash
   sase bead return dev-43 -o done \
     -s 'Built dev-2j, dev-3p, dev-2q and dev-23, plus the related dev-15.' \
     -v 'Run bob agents show -a STEM on a dispatched agent and look for its owner. In sase-bob, set SASE_PYTHON_PATH and SASE_CORE_WHEEL, then run just install-venv: nothing compiles.' \
     -e "$PLAN_REF" -e "$COMMIT_URL"
   ```

   Use this plan's ref and one commit URL per repository (repeat `-e`). Adjust the
   summary and checks to what landed, including dev-y and dev-o. If approved work is
   missing, report `-o partial` and finish it before landing. Record the final return
   while dev-43 is still open.

6. After all approved work is verified and the return succeeds, close this epic. That
   can close `dev-43` automatically. Re-read it and only if still open run
   `sase bead close dev-43 --note "<what you verified>"`.

With an older `bob` build, sase-bob keeps probing and Obsidian's notice stays as it is.
Mention this in the closing note. Macs can get CI builds before the daily release
(`decisions:mac-bob-comes-from-ci-builds`).
