---
tier: epic
title: Migrate open Bob delegations and retire the two legacy agent tags
goal:
  "Review and apply the exact vault conversion without relaunching history. Accept only
  #agent for new requests, teach the recipe replacements for #agent_plan and
  #agent_research, and verify declarative dispatch end to end."
phases:
  - id: vault-cutover
    title: Review the live vault diff and verify migration under the dual readers
    size: medium
    expect_commit: false
    depends_on: []
    description:
      "vault-cutover: Run the dry run and exact-diff human gate, verify the approved
      result and history suppression. Only Bob operations and disposable rehearsal data
      are involved, so no source commit is expected."
  - id: requests-v2
    title: Require Bob requests v2 across the bridge and its test doubles
    size: medium
    depends_on:
      - vault-cutover
    description:
      "requests-v2: Pin every agents requests path in sase-bob to schema 2, migrate
      successful fixtures and retain explicit rejection coverage for other versions."
  - id: retire-intake
    title: Refuse retired tags at intake, claim and launch
    size: medium
    depends_on:
      - requests-v2
    description:
      "retire-intake: Remove live legacy mode selection from sase-bob, keep recipe modes
      and historical delivery, and port the real dispatch proofs."
  - id: request-safety
    title: Make Bob identify and refuse retired requests in either tag order
    size: medium
    depends_on:
      - retire-intake
    description:
      "request-safety: Keep retired spellings visible to the v2 reader for refusal,
      guard binding and prove mixed tags cannot launch as bare requests."
  - id: retire-capture
    title: Retire both tags from Bob capture and the writable catalog
    size: medium
    depends_on:
      - request-safety
    description:
      "retire-capture: Teach both replacements across capture and config, update Rust
      catalog vectors, help and docs, and verify capture performance."
  - id: declarative-swarms
    title: Remove SASE's legacy research prompt rewriter
    size: medium
    depends_on:
      - retire-intake
    description:
      "declarative-swarms: Remove work_research.py's legacy launch path, keep shared
      swarm data and validation, and verify task_dispatch through bead work."
  - id: tag-config
    title: Remove the obsolete entries from the managed Bob configuration
    size: small
    depends_on:
      - retire-capture
    description:
      "tag-config: Update chezmoi's capture.tags and comments, check the resulting
      catalog, and arrange the required post-commit apply before plugin deployment."
  - id: obsidian-tags
    title: Retire both tags in Task Card and deploy the updated plugins
    size: medium
    depends_on:
      - tag-config
    description:
      "obsidian-tags: Confirm the committed config is applied, update bob-ledger-tools
      and bob-navigation-hotkeys including cached catalogs and fixtures, and sync."
  - id: mac-capture
    title: Prove Mac Capture follows the new Bob catalog and teaching errors
    size: medium
    depends_on:
      - retire-capture
    description:
      "mac-capture: Update the current Mac task-tag examples and add coverage from the
      new Bob responses while keeping the app a thin client. Verify macOS CI."
  - id: round-trip
    title: Verify the deployed surfaces and the complete synthetic dispatch matrix
    size: medium
    expect_commit: false
    depends_on:
      - obsidian-tags
      - mac-capture
      - declarative-swarms
    description:
      "round-trip: Run the joined acceptance and final read-only vault checks on the
      landed revisions. This is verification and evidence only, with no source commit
      expected."
proposed_by: bbugyi200.athena.dev-z.6
proposed_with: codex/gpt-6.3-astra
parent_bead: dev-z.6
create_time: 2026-12-21 07:31:49
status: wip
---

- **PROMPT:**
  [prompts/202612/retire_bob_agent_tags.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/retire_bob_agent_tags.md)
- **PARENT:**
  [202612/sase_macro_code_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

# Retire Bob's two legacy agent tags

Complete `dev-z.6`, Phase 5 of `plan:202612/sase_macro_code_blocks.md`. The deliverable
is one way to request work. A task's `#agent` arms it once. A bare indented Zone 3
`sase` fence supplies its reusable recipe. A recipe alone stays inert. Keep all five
parent decisions, including scoped Snipstop, inline short blocks, and individual
confirmation for command substitution. The two authorized Bob decision records already
landed in Phase 2. No memory changes are in scope.

## Evidence and order

The December 21 planning probe used Bob `12682e39` and sase-bob `490f3ba`.
`bob agents requests -f json` returned a successful v2 report with zero requests and
zero warnings. `sase bob scan --dry-run -f json` independently reported zero tagged
tasks. Intake was on. Repeat both checks at cutover before asking for approval.
`bob tags -f json` still lists both old names. The only phase note records the earlier
Obsidian deployment. Its Delegate presets already write recipes and must survive this
change.

Keep the dual readers for the reviewed conversion. Then retire intake before removing
producer and compiler behavior. The CLI and UI changes share Rust vectors, so update Bob
first. The compiler can change independently of those writers once the bridge no longer
creates tag-only planning or research work. Recheck the actual installed reader and CLI
revisions separately from the commits. Use an explicit human gate for any required
global installation. Never let an old reader silently interpret a recipe as direct work.

Open each checkout with `/sase_repo` and use only its returned path. Read its
`AGENTS.md` and relevant memory through `/sase_memory_read`. Read parent artifacts
through audited commands. Use `obsidian.md` for vault operations, `tailnet.md` for Mac
checks and `public_research_links.md` for covered public docs. Keep private task text,
locators, paths, diffs, gate inputs and ledger identities out of public reports,
fixtures, commits and bead notes.

## 1. Vault cutover

This is a one-time operation. Do not ship a new migration command for an empty vault
diff.

1. Check `bob --version`, `sase version`, `bob vault-sync status --json`,
   `sase bob dispatch status -f json` and the two read-only probes above on the
   configured writer. Verify the installed v2 reader, block analyzer, declarative
   research macro and effective legacy `bob_sase.research.linker` setting. Distinguish
   open tags from already bound work. Check for pending legacy drafts, reservations and
   approvals separately, using the bridge's ledger interfaces and reporting only counts.
   Preserve existing authority, trip state and already running deliveries. Never
   auto-approve a launch.
2. Require successful, complete, warning-free enumeration. Include blocked, Next and
   in-progress tasks. Bob's `agents/requests.rs` returns the **first** tag only and
   filters all family tags out of snapshot metadata. If any requests exist, use Bob's
   own `agent_tags::line_tag_spans` and task scan to check every live request line for
   hidden second tags. Skip closed, cancelled, archived and fenced examples. Hold mixed,
   ambiguous, already reserved or conflicting recipes for explicit resolution. Never
   overwrite a recipe or assume a first-tag match proves a safe edit.
3. For each unambiguous open old tag, change just that token to `#agent` and add a bare
   direct-child fence after Cancel Log and managed links, before requirements. Use
   `#plan` for planning, `#research_swarm` for ordinary research and
   `#research_swarm(linker=true)` when the old effective intent includes a linker. A
   pinned generation takes precedence over a later default. Preserve all other bytes,
   IDs, links, lanes, dates, ordering and ledger entries. Rehearse both linker settings,
   both modes, duplicate lines, idless tasks, existing blocks, decoys and closed tasks
   on synthetic data. Check the second preview has no remaining edits.
4. If there is work, prepare a disposable Bob-side driver against the opened bob-cli
   revision using `task_block_layout::set_sase_block`, guarded `vault_rewrite` and the
   normal agent-signature protections. Do not use global search/replace, a series of
   visible intermediate edits or a signature bypass. A reviewed human command must
   perform the writes. Preflight note revisions, block and intent digests, occurrence,
   effective linker and the whole candidate set again under the bridge writer lock and
   Bob's normal sync transaction. Group edits by note. Abort on drift and regenerate the
   preview. Keep a recoverable preimage until verified.
5. In `sase-bob`, `Intake._skip_baselined` matches `(locator, occurrence)`. Idless
   locators and twin numbering can change. Compare pre/post keys for every affected
   note, including untouched siblings. Preserve suppressions across the change under the
   writer lock, protecting new keys before exposing new bytes. Use the ledger API and
   verify against a rescan before releasing the lock. Reject collisions or an unprovable
   mapping. Never reset the baseline, globally suppress unrelated requests or re-arm a
   previously consumed generation. On interruption keep intake safely fenced until
   reconciliation. Prove in a scratch ledger across two ticks and restart that baselined
   tasks stay suppressed until deliberate removal and re-addition, and untouched history
   creates no launch.
6. Use `/sase_gate` for a human gate turn (`auto: false`). Show the exact diff summary
   and a private review of affected changes, counts by replacement, suppressed and held
   counts, expected revisions and any effect on dispatch. Bind approval to that exact
   preview and pinned commands, with a no-op reject option. Bundle verified resources
   that can run independently of the preparing agent's checkout. Even for zero changes,
   show **0 tasks, 0 files, 0 writes** and have acceptance recheck the empty diff
   without touching vault, ledger or intake. A stale preview needs another review.
   Rejection or unresolved conflicts cannot authorize retirement. Arrange a verification
   successor for approval and safe recovery for failure. After staging, finish through
   `/sase_final`.
7. The successor verifies the fresh inventory, unchanged history, preserved recipes and
   suppression, sync health and zero outstanding conversions. Record only aggregate
   evidence. Recheck before removing the dual reader. If new candidates appear, repeat
   the reviewed procedure. Do not turn a scanner failure into an empty migration.

## 2. Requests v2 in `sase-bob`

In `src/bob_sase/bob_client.py` change only the `agents requests` contract from `(1, 2)`
to `(2,)`. Cover collection, task, note/line, attachment and image paths, including
versioned error envelopes. Remove model decoding that silently turns a missing v1 field
into an absent recipe. Keep required v2 state, diagnostics and exact revision
validation. Check doctor/status messages, `docs/bob-contracts.md`, fake Bob, recorded
envelopes and unit builders. Use actual v2 shapes for successes. Missing, 0, 1 and
future versions, missing block state and digest drift must fail closed before writes.
Other verbs retain their versions. Run `sase tool run check`.

## 3. Retire intake in `sase-bob`

Immediately before cutover, rerun the reviewed inventory checks from step 1. If drift
requires writes, repeat the diff gate. Check the writer uses the new refusal logic
before switching its Bob CLI or SASE compiler. Verify the installed libraries and any
long-running dispatch process separately. Until the matching CLI is active, treat the
first-tag-only reader as unsafe for mixed requests. Coordinate the switch under the
writer lock or a reviewed temporary intake pause, restoring only a pause made by this
operation. Avoid any production pause during development.

- Keep decoding old mode strings solely to give per-task refusals. In `sase_block.py`,
  `scan.py` and `intake.py` classify the **original** request before routing, mode
  overrides or fallback, with or without a recipe. Produce one stable, actionable
  `⚠️ AGENT:` row per affected live task. Teach `#agent` plus a `sase` block containing
  `#plan` or `#research_swarm`. Preserve a conflicting block for human resolution.
  Repeat ticks must neither duplicate the row nor poison unrelated requests. Keep
  refusal text free of vault data and clear the row after a valid correction.
- Trace `visibility.dispatch_mode`, `task_types.request_tag_mode`, preview, mirror,
  claim, draft recovery, reactions, grant and gate admission. Remove all ways a retired
  tag enables work, including “later epic” prompts, synthetic tag suggestions and stale
  retries. Retain explicit manual claim modes, stored history, return/harvest and
  ordinary `#agent`. A missing recipe cannot turn a previous research reservation into a
  direct worker. Hold incompatible unlaunched generations with recovery guidance.
  Preserve recipe-derived plan/research sizing, linker and exposure checks, exact digest
  admission and per-request shell gates. Update active config help and docs. Never let a
  historical linker default override an authored block.
- Convert positive tests in `tests/e2e/real_sase_{plans,research,routes,privacy}.py` to
  `#agent` with real fences, including both linker paths. Replace `_prove_dual_read`
  with negative cases and a healthy control. Cover rejected tags with and without
  blocks, no new reservations, beads, grants, gates or submissions, stale approvals,
  retry and recovery. Keep the existing privacy and delivery assertions. Run
  `sase tool run check` and the source-backed `just e2e` described below.

## 4. Bob request and bind safety

In `bob-cli/src/native/agent_tags.rs` separate recognized legacy spellings from the
single active tag. Keep exact case-insensitive matching, punctuation and Markdown masks,
reserved type protection and signed-write checks. In `agents/requests.rs`, keep the v2
wire shape. If **any** recognized retired tag occurs on the line, surface its old `mode`
as the refusal signal in preference to `agent`, even when it comes second. Preserve the
actual `sase_block` record. Check list and targeted reads, blocked tasks, both tag
orders, code/link decoys, mixed case, both old tags together, near misses and historical
reads. Older Bob v2 builds cannot expose a second tag reliably. Verify the matching Bob
build on the writer before claiming mixed-tag protection is deployed.

Guard `agents/bind.rs` before mutation so stale or direct bind requests cannot infer a
mode from or consume a retired tag. Audit anchor and replay paths, keeping legitimate
refusal writes and idempotent already-bound history working. Preserve explicit
plan/research mode metadata for valid block dispatch. Test unchanged note bytes and
agent store on refusal, one-shot `#agent` consumption and exact recipe retention. Update
help and docs, run Bob's checks and exercise both mixed orders against the new bridge
with the debug binary. Keep Bob free of SASE imports and grammar.

## 5. Bob capture and catalog

- In `task_tags.rs`, `config/capture.rs`, `tags.rs`, `task_tag_policy.rs` and the
  capture language and completion modules remove both spellings from the built-ins,
  unlisted accepted names, accelerators, suggestions, auto-apply, writable task-line
  edits and near-match rewrites. Reserve them against resurrection as configured
  personal tags or types. Tolerate stale config without breaking unrelated tags.
  Preserve `agent` with accelerator `a`, `off`, `on`, `hide`, custom entries and clock
  aliases.
- Reject `%o:agent_plan` and `%o:agent_research` with a stable teaching diagnostic
  showing `%o:agent %sase: #plan` and `%o:agent %sase: #research_swarm`, respectively.
  Cover raw active tag spellings, existing-task edits, parse, preview and submit. Place
  the recipe last in examples because it consumes the rest of the line. Never silently
  rewrite a draft or arm a task. Preserve opaque payloads, ordinary prose and
  signed-agent guards. Test atomic failure in a batch.
- Increment the capture grammar for this breaking change (52 to 53 on the inspected
  base), preserving capture schema 1 and requests schema 2. Update affected current
  vectors including `tests/fixtures/task_line_tags` and `capture_sase`, config samples,
  CLI help, active guides and generated reference using Bob's docs workflow. Keep
  versioned history accurate. Check `bob tags -f json` with absent, stale and current
  config.
- Read `cli_rules.md` and `docs.md` as applicable. For both Bob phases run `just check`,
  `just docs-check` and `git diff --check`. For capture compare release builds
  before/after with `scripts/dev/bench_capture` on the reference Mac. Record the
  affected parse, TAGS menu, rewrite and preview lanes. Respect the frozen budgets and
  investigate and fix regressions over 20%. Mark breaking commits with `!`. Leave
  release versions and `CHANGELOG.md` to the daily train.

## 6. Declarative swarms in `sase`

Move the still-shared `ResearchPromptPlan` and `safe_clan_summary_text` to a
dependency-neutral module such as `work_types.py`. Update `work.py`,
`work_sase_block.py`, `work_sase_swarm.py` and their tests. Remove `work_research.py`,
its obsolete exports, and the special macro lookup and regex expansion branch in
`cli_work_task.py`. Use the existing declared `task_dispatch` compiler for all recipe
swarms. A stored research bead without a usable recipe must fail before claim or launch
with an actionable recovery message. Never send it to the generic single-worker branch.
Retain normal blockless direct work, planner sizing, manual claim history and delivery
of already running swarms.

Port useful cases from `test_cli_work_research_task.py` and
`test_work_sase_block_cli.py` to the declared compiler. Check dry-run and captured
launch parity, quoted hostile title, description and feedback, missing macro/metadata,
project prefixes, deterministic clan and lead, optional linker, correct bead ownership,
partial launch selection, environment, rollback and report return. Exercise the actual
`sase-research-artifacts` macro. Read `macros.md`, `sase_flags.md` and
`lint_and_test.md`. Run focused tests and `sase tool run check`. Confirm no legacy
rewrite, import or test-only stub remains.

## 7. Managed tags

In `chezmoi/home/dot_config/bob/config.yml` remove both `capture.tags` entries and fix
the built-ins comment. Preserve the other tag order, accelerators, plugin allowlist and
snippets. Check the staged config with `BOB_CONFIG_FILE` and the new Bob binary. After
the host lands the commit, run `chezmoi update -a --force` through a post-commit
successor or as the first dependent deployment step. Verify the applied catalog before
sync.

## 8. Obsidian Task Card

Open `gh:bobs-org/bob-plugins`. Update `bob-ledger-tools` fragment
`279c-plugin-task-tags-api.js` and the checked-in fallback config/report from the new
Bob. Filter stale desktop responses and persisted last-good data as well as the offline
fallback. Inspect the reserved-name list in `279a-plugin-pomodoro-theme-expansion.js` so
old tags cannot become themes. Update `bob-navigation-hotkeys`'s
`018-task-line-tags-twin.js`, matching copies, shared fixtures, stage and commit paths.
Cover stale catalog and batch edits. Keep Delegate's intentional legacy cleanup while
arming, the Plan/Research merge confirmation, Tags `g`, and the violet capsule. Keep
SASE parsing out of ledger tools. Update current user docs.

Follow the plugin build rules. Use `npm ci`, edit source fragments, run `npm run build`,
`npm run build:check`, `npm run docs:check`, `npm test` with `BOB_CLI_DIR` pointing at
the opened CLI and `BOB_SASE_INTEGRATION=1`, then the Task Card, Delegate and
`test:e2e:sase` scratch checks. Deploy the changed bundles via `bob plugins sync` using
the verified source. Follow the documented overwrite-refusal procedure, never force.
Verify a second dry run and deployed-vault smoke.

## 9. Mac Capture acceptance

Open `gh:bobs-org/bob-mac-capture`. Production Swift relies on Bob. The existing
task-tag fixtures record grammar 50, and `docs/task-tags.md` still teaches `%o:p` for
planning. Correct current examples. Use `Scripts/generate-task-tag-fixtures.sh` with the
explicit new Bob binary to cover the reduced catalog and both teaching errors. Preserve
valid older-client evidence as explicitly versioned fixtures. Exercise CaptureCore and
hosted menu behavior, including signed cases, no obsolete expansion and the recipe
preview. Preserve the grammar-52 minimum for existing SASE block support and prove the
new grammar works. Keep any grammar-52-only fixture generator and its pinned inputs
consistent. No separate tag policy in Swift.

Run `just portable-check` and `just docs-check`. Compile affected targets, including a
scratch Mac build with `bundle.sh` and `just typecheck-tests` for hosted changes per
`AGENTS.md`. Remove scratch copies. Never install or use the user's working checkout.
Run `Scripts/macos-ci-check` before landing and use `/sase_monitor` to watch the pushed
SHA's macOS Build through success before closing.

## 10. Round-trip evidence and landing

Use `sase-bob/tests/e2e/README.md` to build the matched source environment. Open `sase`,
`sase-core`, `sase-research-artifacts`, `bob-cli`, `chezmoi` and `sase-bob` through
`/sase_repo`. Build `cargo build --locked --bin bob`, use the absolute debug binary as
`BOB_E2E_BIN`, set `BOB_E2E_RESEARCH_CAPTURE` to the opened chezmoi hook, and use
`SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` for source setup. Install the research
provider in that isolated venv. Run the full `just e2e` including real block, plan,
research, privacy, authority, claim and redo proofs. Check that required cases actually
ran. Intercept final worker submission in the sandbox. Never dispatch a live vault task
as a test.

Trace matched synthetic examples from vault bytes and Bob capture through Mac preview
and Obsidian `bob-sase` / Task Card, back to requests v2, bridge draft, bind and
`sase bead work` rendering. Compare exact dedented payloads, digests, effective project,
mode, stores and launch count. Use the phase proofs for desktop interactions and repeat
on the joined revisions where behavior crosses a boundary.

| Case                                                  | Evidence                                                                                                                 |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Bare `#agent`, unarmed recipe, bind and redo          | One direct worker, zero for draft alone, single tag consumption and unchanged recipe                                     |
| `%m:@xlarge #plan` and `{{ bead_id }}`                | Correct explicit model, one plan marker, correct drafted ID, no duplicate wrapper                                        |
| Allowed `+project` and private-to-public override     | Correct target and stores, or Hold with no leakage, fallback, bead or launch                                             |
| `#research_swarm(gemini=true, grok=true, image=true)` | Native expansion, owned final and linker delivery, plus default and explicit linker cases                                |
| `$(...)`, digest edit, invalid or duplicate block     | Individual confirmation under both authorities, no grant or early execution, stale and malformed inputs held             |
| Signed edits and both retired tags                    | Creation, edit and deletion refused, actionable replacements, zero unintended writes or launches, no historical relaunch |

Recheck live inventories, installed versions, plugin deployment, applied config and sync
status. Address any drift with the same review procedure. Keep a per-repository revision
and test summary including the gate result, counts and any deployment gaps. The child
epic land agent verifies all dependencies and delivers this evidence for the host's
delegated completion of `dev-z.6`. Never close `dev-z` or any ancestor from a phase.

## Operating rules

- Follow Bob's `decisions:task-block-anatomy`, `decisions:task-owned-sase-blocks`,
  `decisions:task-lanes-are-sticky`, `decisions:capture-percent-o-tags-tasks`,
  `decisions:capture-tags-existing-tasks`, `decisions:capture-edits-sase-blocks`,
  `decisions:capture-task-directives-are-line-owned`,
  `decisions:capture-sigils-say-where-what-how`,
  `decisions:capture-bullets-mirror-the-task-block`,
  `decisions:task-tags-expand-unique-matches`,
  `decisions:task-card-tags-toggle-catalog`, `decisions:q-and-ctrl-bracket-mirror-esc`,
  `decisions:mac-capture-is-a-thin-client`,
  `decisions:capture-keystrokes-have-latency-budgets`,
  `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:release-bumps-merge-back`.
- Follow SASE's `decisions:rust-core-required`, `decisions:project-labels-never-keys`,
  `decisions:single-turn-agents`, `decisions:gates-never-block`,
  `decisions:handoffs-end-through-host-completion`, `decisions:host-owned-completion`,
  `decisions:global-install-is-human-only`, `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`. Use `/sase_monitor` for long jobs and
  `/sase_final` for host-owned completion. Wait for staging commands to exit.
- Workers read their assigned bead and notes, check landed work and run
  `sase bead epic-symbols` for their own ID before closure. Resolve or re-key leftovers.
  Record unrelated findings and failures reproduced identically on clean base as
  `PROPOSED FOLLOW-UP:` notes on the assigned phase, citing existing tasks where
  applicable. Do not assume earlier failures persist. Close only the assigned phase with
  verification evidence. Never hand-edit status, create follow-up beads or close an
  ancestor.
