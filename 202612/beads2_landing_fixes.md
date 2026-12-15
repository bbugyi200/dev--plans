---
tier: tale
size: medium
title:
  "Land beads-2: fix the epic-caused gaps in bob-cli, bob-plugins, and bob-sase, then
  close the epic"
goal:
  Bound agent links never leak into titles or copies. Work Log and archive writes stay
  consistent. sase bob status, the fan-out bind rule, and the install docs tell the
  truth. Epic beads-2 is closed and its plan is marked done.
proposed_by: bbugyi200.athena.beads-2.land
proposed_with: claude/opus
bead: beads-2
status: done
---

- **PARENT:**
  [202612/bob_sase_agent_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)
- **BEAD:**
  [beads-2](https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md)
- **AGENTS:**
  - [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md)
- **COMMITS:**
  - [16ee88d](https://github.com/bobs-org/bob-cli/commit/16ee88dc751b5421ebb115231520ba8c46091bb7)
    — fix(agents): indent childless Work Logs by the note's unit, drop agent links from
    titles and copies, and re-point agent notes on archive

# Land beads-2: fix the epic-caused gaps, then close the epic

## Why this tale exists

Epic `beads-2` ("Bob → SASE agent loop, epic 1: named agents on Bob tasks", plan
`plan:202612/bob_sase_agent_identity.md`) has all ten phases closed. Its land agent
verified the shipped work:

| Repo        | Commits                                        |
| ----------- | ---------------------------------------------- |
| sase        | `5e1b281a63`                                   |
| bob-cli     | `8e9839b5`, `623e6bc5`, `39ed6113`, `f79b2674` |
| bob-sase    | `a476533`, `848b27e`, `97180b4`                |
| bob-plugins | `0e1378b8`                                     |
| chezmoi     | `28fb931d`                                     |
| dev         | `6e70640`                                      |

The land audit also found the gaps below. **This epic caused them.** Some were proposed
as phase follow-ups; the rest came out of the audit. They remain epic work.

Follow-ups the epic did not cause are already triaged. The outcomes are recorded as a
note on `beads-2`: new tasks `beads-6`…`beads-f`, a +1 on `beads-4`, and a DISCOVERED
ISSUE on `beads-1`. **Do not refile them.**

This tale has no land agent of its own. Its final section closes `beads-2`, in the same
turn as the last code change.

## Rules for every repo

- **Open each repo with `/sase_repo` and work only under the printed path:**
  - `sase repo open bob-cli`
  - `sase repo open gh:bobs-org/bob-plugins`
  - `sase repo open gh:bobs-org/bob-sase`

  Read the repo's `AGENTS.md` before editing (bob-sase has none; follow its README and
  `sase/sase.yml`).

- **Never touch Bryan's live vault (`~/bob`).** Never run `bob plugins sync`. Every
  vault test uses a temp fixture vault through `BOB_DIR`.
- **bob-cli:**
  - Do not edit the `Cargo.toml` version or `CHANGELOG.md`.
  - Cite governing decisions as `decisions:<keyword>`.
  - Do not edit anything under `sase/memory/`.
- **No memory edits in any repo.**
- **Commits are made by the host at turn end** for every repo you opened. Use
  conventional-commit wording in your summaries.
- **Pre-existing failures are not this tale's work.** `beads-3` (bob-cli glossary docs
  drift), `beads-4` (bob-cli `highlights_ref` diagram flake), and `beads-d` (bob-plugins
  unit tests ENOENT in external checkouts) may fail. Confirm each fails the same way on
  a clean base, then note it in the close note.

## Part A: bob-cli

### A1. Work Log indent on childless tasks

`bob agents bind` (`src/native/agents/bind.rs:272`) calls
`capture_work_log::write_work_log_group`. When the task has no children and no Work Log
marker, the no-child branch (`src/native/capture_work_log.rs:87-100`) indents with
`child_indent_unit(task_indent)` (`:252-258`). That function:

- returns `INDENT_UNIT = "\t"` (`:12`) whenever the parent indent is empty or contains a
  tab;
- otherwise reuses a non-empty space indent whole, as if it were one unit.

The result: a top-level childless task in a two-space note gets a tab-indented
`🛠️ **WORK LOG**` header and entry, and deeper tasks are over-indented. Tasks with
children are unaffected, because their first child's indent is copied.

**Fix:**

- In the no-child branches, infer the note's indent unit with
  `capture::sub_bullet::dominant_indent_unit(&spans)`
  (`src/native/capture/sub_bullet.rs:778`).
- Fall back to `"\t"` only when the note has no indented lines.
- Child indent = task indent + unit.
- Pomodoro close shares the helper (`capture_pomodoro_close/linked_tasks.rs:832`). Keep
  it correct, and update its tests if their expectations encoded the bug.

**Tests (fixture vaults):**

- A childless top-level task in a two-space note binds with a 2-space header and a
  4-space entry.
- A nested childless task in a four-space note is indented by exactly one unit per
  level.
- A tab-indented note still gets tabs.
- Bind replay stays byte-identical.

### A2. Agent links out of every remaining derived title and copy

The epic plan requires: "Titles, walk cards, and similar-task matching never read
`🤖 <name>`." `display_title`, `normalize_title`, the three `title_for_mint` copies, and
block-ID minting already strip agent links.

These still carry `[[agents/…|🤖 name]]`:

- `note_tasks::clean_description`
  - `bob capture-tasks -f json` `text` shows it.
  - `bob task merge` copies a bound **source** task into the target's requirement via
    `task_merge/payload.rs:347` (written at `:765`). The requirement then carries the
    link, and the chip renders on it.
- `capture_pomodoro_close::close_task_text` (`capture_pomodoro_close/mod.rs:9`)
- `task_split/plan.rs::clean_split_title` (`:1497`)
- `bob freshness` JSON `queue[].text` (`freshness/cli.rs:421`), if it is derived from
  the description.

**Fix:**

- Use `agents::links::strip_agent_links_in(text, folder)`
  (`src/native/agents/links.rs:97`) with the configured `agents.folder`.
- Strip inside `clean_description` itself only after auditing its callers. **No caller
  that writes text back to the task's own line may lose the link.** If such callers
  exist, strip at the title and copy surfaces instead.
- The bound source line keeps its link. Merge still cancels the source.

**Tests:**

- Merging a bound source task gives a target requirement without the link, while the
  cancelled source keeps it.
- capture-tasks JSON `text`, split titles, and the pomodoro close text exclude the link.
- The existing `the_bound_link_survives_move_merge_and_split` still passes.

**Docs:** say that copies drop the agent link and the task line keeps it, in:

- `docs/task-merge.md`
- the agent-links paragraph of `docs/agents.md` (around `:239-242`)

### A3. Archive re-points agent notes

After `bob task archive` (the `collect_done` path), the archived block lives in a
`done/` note, but the agent note keeps a stale `task: "[[work#^id]]"` and
`parent: "[[work]]"`. The cause:

- Only `task_move/plan.rs:1227-1246` calls `agents::residence::plan_agent_residence`
  (`src/native/agents/residence.rs:32`).
- `collect_done/link_repair.rs:444` skips frontmatter on purpose.
- Capture routing and `bob task restore` already share the move engine.

**Fix:** in the `collect_done` planner, for each moved root task whose line carries an
agent link:

- build the same `MovedBoundTask` input the move engine builds (archive path, the
  block's line in the archive's new contents, block ID);
- call `plan_agent_residence`;
- apply its frontmatter edits in the same transaction;
- surface its warnings.

Mirror move semantics: `task:` becomes `[[<archive note>#^id]]` and `parent:` becomes
`[[<archive note>]]`.

**Tests:**

- Archiving a bound done task re-points both fields.
- Replay is a no-op.
- A bound task restored from the archive comes back pointing at its live note. Add this
  test only if restore does not already cover it.

**Docs:** extend the residence paragraph in `docs/agents.md` to name archive.

### A4. Agent-chip display contract in bob-cli docs

Other bob-plugins marks cite a bob-cli docs page as their display contract. Agent chips
are documented only in bob-plugins `docs/agent-chips.md`.

Add a short "Agent chip" section to `docs/agents.md` covering:

- the state → label table:
  - `running` → `● 12m`
  - `review` → `✓ review · <n>`
  - `review_thin` → `✓ review · no evidence` (amber)
  - `declined` → `⊘ declined`
  - `failed` → `✕ failed`
  - `unknown` → `? unknown`
  - `claimed`/`queued`/`held` → `◌ <word>`
  - `needs_you` → `? asks you`
- the neutral `⋯ no status` chip for missing, unindexed, or damaged notes;
- closed-owner suppression;
- the rule that the plugin reads frontmatter through the metadata cache only.

Link the bob-plugins page. Stay within the docs word budgets.

### bob-cli verification

- `just check` (fmt, clippy gate, full tests)
- `just docs-check`

## Part B: bob-plugins (title helpers strip agent links)

bob-plugins derives task titles itself, from raw task lines. Outside the three
agent-chip fragments, no plugin code knows about `agents/` links.

Add an agent-link stripper that matches bob-cli `strip_agent_links_in`:

- drop each non-embed `[[agents/…]]` or `[[agents/…|alias]]` link, plus the whitespace
  before it;
- the folder defaults to `agents`, bob-cli's `agents.folder` default.

Each plugin is its own bundle. Use a shared fragment if `src/fragments.json` supports
sharing one across plugins; otherwise give each plugin a small copy. Call the stripper
at the top of these helpers:

1. **block-id-prompt `cleanTaskDisplayText`** (`030-tasks-and-dependencies.js:185`). It
   feeds:
   - the task-link picker (`031:333`, `088:297,318-324`, which today shows "🤖 x");
   - the task-link modal (`080:403`, which shows the raw wikilink);
   - the pomodoro link picker (`122:85`);
   - the inbox route (`124:211`);
   - the pomodoro task title (`129:444`);
   - `api.taskLinks` `displayText` (`132:449`).
2. **bob-navigation-hotkeys `cleanTaskDisplayText`**
   (`020-config-load-and-tasks.js:427`). It feeds:
   - the Task Card header (`320:4`, `330:118`);
   - the blocks stage (`302:37`, `084:365,755`);
   - the tie stage (`306:130,426`);
   - card relations (`312:207`);
   - the inbox route (`655:661`);
   - project-promotion successor digests (`667:702-734`). Binding an agent must not
     change a task's digest identity.
3. **bob-ledger-tools `dependencyCleanTaskText`** (`140-dependency-model.js:546`, 12
   call sites). It covers:
   - dependency render;
   - block, keep-moving, frees, and unblocked marks;
   - relation chips;
   - `148-task-link-marks.js` titles.
4. **bob-ledger-tools `pomodoroClockTaskLabel`** (`036-pomodoro-clock.js:266`). Today it
   leaves `x]]` in the label.
5. **`promptBlockIdCleanHeadline`** (`015:146` in block-id-prompt and nav-hotkeys), the
   block-ID suggestions.
6. **The walk-card / freshness title path in bob-ledger-tools (`api.freshness`).**
   bob-cli `docs/freshness.md:22-27` says the plugin runs its own JS copy. Strip there
   too.

**Leave alone:** the agent-chip fragments (`142m`, `271j`, `271k`) must still tokenize
the raw line.

**Constraints:**

- Respect the 1000-line fragment limit.
- Add `node:test` vectors for every helper above: bound and unbound lines, embeds left
  alone, and a non-`agents/` wikilink kept.
- Rebuild with `node scripts/build-plugins.mjs`, and commit built outputs as the repo's
  AGENTS.md requires.
- Mention the rule in `docs/agent-chips.md`.

**Verification:**

- `node --test` on the new and touched test files, plus
  `scripts/test-ledger-tools-agent-chips.cjs`
- `npm run build:check`
- the perf test suite
- `npm run docs:check`

## Part C: bob-sase

### C1. `sase bob status` / `doctor` report a "problem" on every host today

**What is wrong:**

- `cli.py:261-263` counts `error + warn` as problems, so status prints
  `1 problem found; run sase bob doctor` when doctor has 0 errors.
- The bob row always draws ✓ (`cli.py:208`), so the problem is invisible in status.
- Doctor's `bob.version` warning says "bob 0.9.1+17.g2a10fd6 is older than 0.10.0, the
  first release expected to ship `bob agents`". That is false for post-release dev
  builds, which already have every `bob agents` verb. (`BOB_AGENTS_RELEASE = "0.10.0"`
  is at `bob_client.py:46`.)

**Fix:**

- Status prints `N problem(s) found` only for errors, and
  `N warning(s); run sase bob doctor` for warnings only.
- The bob row shows its real check glyph.
- When the version is below `BOB_AGENTS_RELEASE`, probe the capability, for example
  `bob agents --help` listing `requests`, `bind`, `update`, `list`, `show`. Warn only
  when verbs are missing, and name them.

**Tests:**

- Update `test_cli.py:117` (`test_status_with_todays_bob`) and `:353`
  (`test_status_surfaces_macro_problems`).
- Add a fake bob reporting `bob 0.9.1+17.g2a10fd6` with every verb present. Doctor
  reports 0 warnings and status reports nothing.
- Add the same old version with `bind` missing. Doctor warns, naming `bind`.

### C2. README "Install" section

`README.md:116-122` recommends
`uv tool install sase --with "bob-sase @ git+https://github.com/bobs-org/bob-sase"`.
That command:

- rebuilds the whole sase tool environment and drops other editable plugins;
- is later dropped by sase's install-dev (tracked as `beads-e`).

Document the path hosts actually use:

1. Clone bob-sase to a durable checkout.
2. Make it reachable as the sibling `<sase checkout>/../bob-sase`, which sase's
   install-dev keeps as an editable durable sibling. A symlink from the sase checkout's
   parent directory to the clone works.
3. Run sase's install-dev once with `--with bob-sase`. Later syncs keep it.

Warn about the `uv tool install … --with git+…` and `sase plugin install <git-url>`
pitfalls. Keep host names and personal paths out of the README.

### C3. Fan-out lead rule must apply only to fan-out swarms

`fanout.py` `decide(agent, clan)` applies the `<clan>.final` lead rule to **every** SASE
clan. Epic and bead clans (`agent_meta.json` `clan_tribe: "epic"`, for example
`beads-2.land` in clan `beads-2`) and chop clans (`clan_tribe: "chop"`) therefore never
bind. The skip is journaled only at `info` (`macro_steps.py:136-139`), which status and
doctor ignore (`journal.py:162`).

Every research swarm member observed has `clan_tribe: "research"` and clan
`research.<id>` (for example `research.6t.final` in clan `research.6t`).

**Fix:**

- Apply the lead rule only when the launch is a fan-out swarm. Keep a small set of
  fan-out tribes, initially `{"research"}`. When `clan_tribe` is absent (older SASE),
  treat a clan named `research.<id>` as a swarm.
- Every other clan binds as a single launch.
- Thread `clan_tribe` through `resolve_launch`.
- Update the `fanout.py` docstring and `docs/macro.md`.

**Tests:**

- An epic-clan member binds.
- A chop-clan member binds.
- A research swarm still binds exactly once (only `.final`).
- With no tribe, a `research.<id>` clan still binds once.

### C4. Failure post-step error summary

The epic plan says the `finally: true` post-step sets `failed` "with the error summary".
`_fail` (`macro_steps.py:349-380`) always sends the fixed event
`run ended without a return`.

**Check what the installed sase exposes to a `finally` post-step:**

- the workflow context in `src/sase/macro/workflow_executor.py` (the `hit_failure`
  handling around `:248-257`);
- the embedded post-step template variables;
- any error or exit record in the run's artifacts dir.

**Then:**

- If an error summary is available, append a ≤240-char single-line summary to the event.
  Cover it with a test through the existing WorkflowExecutor contract tests.
- If nothing is available, keep the fixed event and state the limitation in
  `docs/macro.md`. Add a `sase bead note beads-c "…"` explaining what SASE would need to
  expose; `beads-c` already tracks host-attested run facts.

### bob-sase verification

- `sase tool run check` in the bob-sase checkout: ruff, ruff format --check, mypy
  --strict, pytest at ≥90% coverage.

## Part D: Close out epic beads-2 (final step; do this in the same turn)

1. **Epic symbols.** Run `sase bead epic-symbols beads-2`. When planned there were none.
   Resolve any listed entry by wiring it up, privatizing it, adding a non-test pragma,
   or deleting it (the Symvision epic-whitelist policy). Re-key one to an open bead only
   if a still-open later bead needs it.
2. **Close the epic.** Never use `--force`.

   ```bash
   sase bead close beads-2 --note "<verification>"
   ```

   The note must cover:
   - **Land verification.** All 10 phases were verified against the plan and their
     commits (sase `5e1b281a63`; bob-cli `8e9839b5` `623e6bc5` `39ed6113` `f79b2674`;
     bob-sase `a476533` `848b27e` `97180b4`; bob-plugins `0e1378b8`; chezmoi `28fb931d`;
     dev `6e70640`).
   - **Decisions honored.** The repo is public. Agents end with a `bob-return` block.
     Bind raises `[ ]`/`[*]` to `[/]` and leaves `[?]` alone. `%a` shipped at
     grammar 49.
   - **Integration.** Post-start commits were checked: bob-cli's task-instants work,
     including `749f0383` pinning birth minutes through bind; sase `a3d994cc75`, the
     gate `$0` guard; and bob-plugins task-instants stamping. There were no conflicts.
   - **Follow-up triage.** It is recorded in the beads-2 note: `beads-6`…`beads-f`, a +1
     on `beads-4`, and the `beads-1` DISCOVERED ISSUE.
   - **This tale's fixes.** List A1–A4, B, and C1–C4, with each repo's resulting commit
     or "committed at turn end", and the verification results. Include any pre-existing
     failures confirmed on a clean base.

3. **Symvision.** Run `just symvision` in the dev repo if that recipe exists. When
   planned, dev had no Justfile; if it still has none, say so in your final response.
4. **Mark the plan done.** Set `status: done` in the frontmatter of the epic's plan file
   (the PLAN path printed by `sase bead read beads-2 -r "<why>"`, i.e.
   `202612/bob_sase_agent_identity.md` in the plans sidecar).
5. **No parent.** `beads-2` has no `parent_bead`, so there is no ancestor to close.
6. **Report Bryan's manual steps in your final response.** They write live state, so do
   not attempt them:
   - Finish the Mac install-dev tail: run `acei` or `just install-dev -y` from a Mac
     terminal, or `sase scheduler start`.
   - Cancel the stale gate `custom-949f1d43`.
   - After the bob-cli train ships 0.10.0, update bob on each host and run
     `bob plugins sync`.
   - Then run the pilot checklist in the `beads-2.10` close note.
