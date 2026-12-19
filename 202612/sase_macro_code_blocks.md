---
tier: legend
title: "Migrate Bob tasks from #agent_* tags to task-owned sase blocks"
goal:
  "Retire #agent_plan and #agent_research in favor of plain #agent plus a reusable Zone
  3 sase code block with resident sase lsp parity across Obsidian and Bob Mac Capture,
  declarative task_dispatch compilation with {{ bead_id }} and +project overrides, and
  scoped Snipstop expansion."
research: file:explicit:36a4181de244f1effd8b84b5
phases:
  - id: sase-core-dispatch
    title:
      SASE core language, LSP context, static analyzer, and task_dispatch compilation
    depends_on: []
    size: xlarge
    description:
      "sase-core-dispatch: Deliver Phase 1 across sase-core, sase, and
      sase-research-artifacts — add {{ bead_id }} (RunNeedsBead + SaseBlock),
      per-document project/bob_block context in sase_macro_lsp, task_dispatch
      frontmatter validation, analyze_sase_block + PyO3 binding, sase-core ratchet, sase
      bead work sase_block compilation, and declarative task_dispatch + bead_id on
      research_swarm.md."
  - id: bob-cli-foundation
    title:
      Bob CLI container fence scanner, Zone 3 SaseBlock anatomy, requests v2, write
      guard, capture rev 52, and glossary
    depends_on: []
    size: xlarge
    description:
      "bob-cli-foundation: Deliver Phase 2 in bob-cli — replace markdown.rs fenced_lines
      with a container-aware scanner, add SaseBlock as Zone 3 across
      anatomy/layout/tidy/move/split/merge with shared fixtures, bump agents requests to
      emit sase_block + exact digests, extend refuse_added_for_agent, add capture rev 52
      (%sase:, child fence, %sase!, @route+id), and author the glossary:sase-block
      strand."
  - id: sase-bob-bridge
    title:
      sase-bob reader, static +project/exposure checks, $(...) policy, and dual-read
      rollout
    depends_on:
      - sase-core-dispatch
      - bob-cli-foundation
    size: large
    description:
      "sase-bob-bridge: Deliver Phase 3 in sase-bob — upgrade BobClient for sase_block
      requests (fail-closed on mismatch), add optional sase_block field on bob beads,
      run analyze_sase_block before qualify_exposure to resolve +project overrides and
      dynamic output stores, enforce the $(...) policy, verify exact block digests at
      launch admission, and retain #agent_plan/#agent_research as deprecated dual-read
      fallbacks."
  - id: obsidian-surfaces
    title:
      "Obsidian bob-sase LSP plugin, #agent capsule mark, bob-snippets sase scope, and
      chezmoi config"
    depends_on:
      - sase-bob-bridge
    size: xlarge
    description:
      "obsidian-surfaces: Deliver Phase 4a across bob-plugins and chezmoi — build the
      bob-sase plugin (resident sase lsp peer, per-fence virtual documents, CM6
      tokens/completion/diagnostics/hover, at-rest recipe card, mobile fallback), add
      the violet #agent capsule mark and Task Card actions in bob-ledger-tools, activate
      sase-scope Snipstop expansion in bob-snippets, fix forw and register bob-sase in
      chezmoi, and deploy via bob plugins sync."
  - id: mac-capture-sase
    title: Bob Mac Capture resident sase lsp, preload/diff UX, and sase-scope Snipstop
    depends_on:
      - sase-bob-bridge
    size: xlarge
    description:
      "mac-capture-sase: Deliver Phase 4b in bob-mac-capture — gate capture grammar rev
      52, run lazy resident SaseLspClient over bob SaseBlockPayload spans, add Cmd+E/Tab
      existing-block preload, Shift+Enter fence promotion, BlockDiffCard Zone 3 preview,
      and sase-scope Snipstop expansion, benchmarked against capture latency budgets and
      verified via exact-SHA macOS CI."
  - id: migrate-and-retire
    title:
      "Dry-run vault migration and hard retirement of #agent_plan and #agent_research"
    depends_on:
      - obsidian-surfaces
      - mac-capture-sase
    size: large
    description:
      "migrate-and-retire: Deliver Phase 5 across the vault, bob-cli, chezmoi,
      bob-plugins, sase-bob, and sase — run a gated dry-run-first vault migration of
      open #agent_plan/#agent_research tasks preserving linker=true and history
      suppression, then replace both tags with teaching refusals and delete the legacy
      work_research.py regex rewriter."
decisions:
  fence_syntax:
    ask:
      Which Markdown fence shape should bob-cli emit canonically for Zone 3 sase blocks?
    choices:
      bare:
        Emit bare tab-indented fences, reading bullet fences tolerantly and normalizing
        in tidy
      bullet:
        Emit bullet-prefixed fences and preserve the bullet prefix through bob task tidy
    default: bare
    why: Matches bob-chips's bob-copy/bob-run idiom and keeps pure tab indentation.
    answer: bare
  snipstop_sase_scope:
    ask:
      How should the 17 scopes.sase Snipstop snippets work in Obsidian and Bob Mac
      Capture?
    choices:
      keep_scoped:
        "Keep all 17 in scopes.sase, fix forw, and load --scope sase with #{project} in
        sase blocks"
      promote_non_project:
        "Move 12 non-#{project} triggers to global scope and keep 5 #{project} triggers
        in scopes.sase"
    default: keep_scoped
    why:
      Enables all 17 on Tab inside sase blocks without polluting global prose pickers.
    answer: keep_scoped
  obsidian_block_fold:
    ask:
      How should bob-sase render at-rest sase blocks in Obsidian Reading View and
      unfocused Live Preview?
    choices:
      inline_short:
        Show 1-6 line blocks inline in a compact highlighted card; fold blocks over 6
        lines
      always_collapsed:
        Collapse every at-rest block to one summary bar; expand on click or caret entry
    default: inline_short
    why:
      Keeps 1-line recipes glanceable at one row while folding long multi-line prompts.
    answer: inline_short
  command_substitution_policy:
    ask:
      How should sase-bob handle $(...) shell command substitution inside a task's sase
      block?
    choices:
      gate_confirm:
        Refuse unattended auto-launch and require explicit human launch-gate
        confirmation
      forbid:
        Refuse any sase block containing $(...) at intake with an actionable diagnostic
    default: gate_confirm
    why:
      Blocks silent shell execution from synced vault edits while allowing gated opt-in.
    answer: gate_confirm
  bob_cli_decision_records:
    ask:
      Record superseding bob-cli decision records for Zone 3 sase blocks and @route+id
      capture mutation?
    default: false
    why:
      Original task asked for glossary:sase-block only; off files memory task beads
      instead.
    answer: true
proposed_by: bbugyi200.athena.research.7c.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 15:50:02
status: wip
---

- **PROMPT:**
  [prompts/202612/sase_macro_code_blocks.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/sase_macro_code_blocks.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                     | Why                                                                                                       |
| ------------ | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/sase_macro_code_blocks/sase_macro_code_blocks__final.md][1] | Consolidated research swarm report defining architecture, six requirement adjustments, and phased rollout |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/sase_macro_code_blocks/sase_macro_code_blocks__final.md

<!-- sase:links:end -->

# Legend Plan: Task-Owned `sase` Code Blocks (`^sase-macro-code-blocks`)

## Research Lineage and Scope

This legend implements the recommended solution and six deliberate requirement
adjustments from the consolidated research report
`research:202612/sase_macro_code_blocks/sase_macro_code_blocks__final.md` (archived
snapshot `file:explicit:36a4181de244f1effd8b84b5`, produced by `research.7c.final` for
`~/bob/sase_bob.md#^sase-macro-code-blocks`).

The core architectural separation is:

- **`#agent`** is the single-use arming switch on the task line (consumed on claim by
  `bob agents bind`; a `sase` block without `#agent` is an inert draft that creates no
  bead and launches nothing).
- **The Zone 3 ` ```sase ` block** is the task's reusable launch recipe (`+project`
  override, `%m:`, `%e:`, `%q:`, `%dispatch:`, `#plan`, `#commit`, `#pr:`,
  `#research_swarm(...)`, `{{ bead_id }}`, and framing text), preserved across claim and
  redo.
- **The bound agent link** (`[[agents/...|🤖 <id>]]`) records what happened.

The work spans eight repositories — `sase-core`, `sase`, `sase-research-artifacts`,
`bob-cli`, `sase-bob`, `bob-plugins`, `bob-mac-capture`, and `chezmoi` — executed
strictly **readers before writers** so no older `sase-bob` binary can ever ignore a
`sase` block and run a research or planning request as direct code modification.

## Codebase Verification and Deltas vs. Research Report

Every load-bearing claim in the report was verified directly against live checkouts via
`sase repo open`. Where the code moved forward or surfaced additional requirements
beyond the report, this plan follows the live code:

1. **Moved HEADs (2026-12-19):** `sase` (`411b27cac6`), `bob-cli` (`0fd86da8`),
   `sase-bob` (`960159a`), `bob-plugins` (`9c9f9a50` — `bob-snippets` shipped and
   documented), and `chezmoi` (`3e3ceda9` — `bob-snippets` added to `plugins.sync`)
   advanced past the report's pinned commits (`sase-core` `b8e25f7b`,
   `sase-research-artifacts` `b9aecfc`, `bob-mac-capture` `7087c52b` match).
2. **Corrected `sase-core` LSP file path:** The report's table T8 cited
   `sase_macro_lsp/src/jinja.rs`; in live `sase-core`, `JinjaScopeKind` dispatch lives
   in `crates/sase_macro_lsp/src/server/jinja.rs`.
3. **Required `sase-core` frontmatter schema update:** Verified
   `crates/sase_core/src/editor/frontmatter.rs` validates a closed list of known macro
   frontmatter keys (`description`, `input`, `macros`, etc.), wrapped by
   `sase/src/sase/macro/frontmatter_schema.py`. Adding `task_dispatch:` to
   `research_swarm.md` therefore requires registering `task_dispatch` in
   `frontmatter.rs` and `sase`'s `PromptFrontmatter` / workflow loader so
   `validate_frontmatter` and `sase lsp` accept it cleanly.
4. **Required `chezmoi` `bob/config.yml` updates (missed in the report's rollout
   list):**
   - `home/dot_config/bob/config.yml` lines 351–365 enforce an explicit `plugins.sync:`
     allowlist (`bob plugins sync` skips unlisted plugins and refuses them under `-p`).
     Deploying `bob-sase` in Phase 4a requires adding `bob-sase` to `plugins.sync` and
     running `chezmoi update -a --force` before `bob plugins sync`.
   - `home/dot_config/bob/config.yml` lines 303–310 explicitly list `agent_plan` and
     `agent_research` under `tags:`. Phase 5 (`migrate-and-retire`) must remove both
     entries alongside the `bob-cli` retirement.
5. **Verified `bob-cli` mechanics:** `src/native/markdown.rs` (`fence_marker`, lines
   15–27) rejects `\t` indentation; `src/native/task_block_layout.rs` (`Zone`, lines
   86–93) has 6 zones (`CancelLog`, `ManagedLinks`, `Reqs`, `Authored`, `Drawers`,
   `Logs`) so inserting `Zone::SaseBlock` creates 7 zones;
   `src/native/capture_language/mod.rs:137` is at `GRAMMAR_REVISION = 51` (bump to
   `52`); `src/native/capture_language/directive.rs:126` matches `"%s"` by prefix
   (`%sase:` and `%sase!` must pre-carve before `%s`).
6. **Verified `sase-bob` fail-closed contract & task-type schema:**
   `src/bob_sase/bob_client.py` pins `"agents requests"` to `schema_version: (1,)`
   (bumping `bob agents requests` to `schema_version: 2` when `sase_block` lands makes
   any un-upgraded `sase-bob` fail closed with `BobSchemaVersionError` rather than
   silently mis-dispatching); `sase-core/crates/sase_core/src/task_type/values.rs`
   validates `string` task-type fields with optional `max_length`/`pattern` and allows
   multi-line UTF-8, so an optional `sase_block` field on `bob` beads fits without
   changing core field semantics.
7. **Verified `chezmoi` Snipstop state:** `home/dot_config/snipstop/snippets.yml` lines
   137–162 hold exactly 17 `scopes.sase` entries, with `forw` carrying both bugs
   (`wait_chats` instead of `wait.chats`, `{% endif %}` instead of `{% endfor %}`).
   `bob-plugins/plugins/bob-snippets/src/010-load.js` (`SNIPPETS_QUARANTINE_RE`,
   `SNIPPETS_AST_VETO_NEEDLES`) and
   `bob-mac-capture/Sources/CaptureCore/CaptureSnippetProseGuard.swift`
   (`isInsideCode` + Layer B non-`.neutral` veto) confirm the code-fence veto must be
   carved out specifically for `sase` blocks.

## Governing Decisions and Adopted Baselines

Every child epic and phase worker MUST abide by each target repository's `AGENTS.md` and
these governing decision records:

- **`sase`:** `decisions:rust-core-required`, `decisions:project-labels-never-keys`,
  `decisions:single-turn-agents`, `decisions:host-owned-completion`,
  `decisions:global-install-is-human-only`, `decisions:guarded-recipes`.
- **`bob-cli`:** `decisions:task-block-anatomy`,
  `decisions:mac-capture-is-a-thin-client`,
  `decisions:capture-keystrokes-have-latency-budgets`,
  `decisions:capture-percent-o-tags-tasks`, `decisions:capture-tags-existing-tasks`,
  `decisions:capture-task-directives-are-line-owned`,
  `decisions:capture-sigils-say-where-what-how`,
  `decisions:capture-bullets-mirror-the-task-block`,
  `decisions:task-card-tags-toggle-catalog`, `decisions:q-and-ctrl-bracket-mirror-esc`,
  `decisions:bob-cli-releases-ride-a-daily-train`.

Adopted architectural and safety baselines from the report (not re-opened in child
epics):

- **Zone 3 placement:** Direct-child `sase` block sits after Cancel Log and Managed
  Links, before Requirements; depth >= 2 fences stay inert prose.
- **Malformed/duplicate blocks fail closed:** Multiple direct `sase` blocks or an
  unclosed `sase` fence on an `#agent` task set `state: "invalid"` and produce one
  actionable `⚠️ AGENT:` refusal row — never falling back to bare `#agent` work.
- **Jinja bead variable & auto-wrap:** First-class `{{ bead_id }}` (`RunNeedsBead` +
  `SaseBlock` scope in `sase-core`); modifier-only blocks auto-wrap
  `#bd/work_task:{{ bead_id }}` unless a `task_dispatch:` or `work_task_bead` macro is
  already invoked.
- **Declarative `task_dispatch:` & v1 multi-segment boundary:** Support full
  `#research_swarm(...)` inputs via `task_dispatch:` frontmatter + optional `bead_id`
  input on `research_swarm.md`; refuse raw top-level `---` and `%{...|...}` in v1 (while
  allowing `task_dispatch:` macros that expand to `---`).
- **Fail-closed `+project` override:** At most one leading `+project` (or VCS ref),
  resolved before `qualify_exposure`; unknown, disabled, or multi-project targets refuse
  (`Hold`) without falling back to the note's project or home.
- **Obsidian packaging:** Dedicated `bob-sase` plugin in `bob-plugins` (preserving
  `bob-ledger-tools`'s zero-SASE boundary) plus compact violet `#agent` capsule mark in
  `bob-ledger-tools` reusing `--bob-anatomy-glyph-agent`.
- **Dual-read transition before retirement:** One dual-read phase where `#agent_plan`
  and `#agent_research` still work (refusing if combined with a `sase` block), followed
  by gated dry-run vault migration and hard teaching refusal.

## Decisions and Branch Guidance

> [!decision] fence_syntax = bare `bob-cli` canonical writers (`capture`, `tidy`,
> `move`, `merge`) emit bare child-indented fences (`\t```sase`, or a longer
> backtick/tilde run when payload contains backticks), matching `bob-chips`'s
> `bob-copy`/`bob-run` serialization. The container-aware reader still tolerantly
> recognizes direct-child `\t- ```sase` fences as `SaseBlock`, and `bob task tidy`
> normalizes `\t- ```sase` to bare `\t```sase`.

> [!decision] fence_syntax = bullet `bob-cli` canonical writers emit bullet-prefixed
> fences (`\t- ```sase` with body/closer aligned to the opening fence column) and keep
> that bullet prefix through `bob task tidy`. The container-aware reader still
> tolerantly recognizes bare `\t```sase` fences as `SaseBlock` and normalizes them to
> `\t- ```sase` in `bob task tidy`.

> [!decision] snipstop_sase_scope = keep_scoped Keep all 17 SASE entries in
> `chezmoi/home/dot_config/snipstop/snippets.yml` under `scopes.sase` (fixing `forw`:
> `wait_chats` -> `wait.chats`, `{% endif %}` -> `{% endfor %}`). In `bob-snippets` and
> `bob-mac-capture`, carve out `sase` blocks / `SaseBlockPayload` spans from code-fence
> vetoes, load a cached `snipstop export --scope sase` snapshot for those spans, and
> bind `#{project}` at expansion time from the block's leading `+project` tag or the
> enclosing note's inferred project.

> [!decision] snipstop_sase_scope = promote_non_project Move the 12 non-`#{project}`
> entries (`"n"`, `forw` [fixed], `q`, `qp`, `r`, `repr`, `rs`, `rsa`, `saf`, `sas`,
> `w`, `work`) from `scopes.sase` to global scope in
> `chezmoi/home/dot_config/snipstop/snippets.yml`, leaving only the 5 `#{project}`
> entries (`bd`, `epic`, `repic`, `s`, `wb`) in `scopes.sase` (served via `sase lsp`
> inside `sase` blocks). Still carve out `sase` blocks / `SaseBlockPayload` spans from
> code-fence vetoes in `bob-snippets` and `bob-mac-capture` so global triggers expand on
> `Tab` inside `sase` blocks.

> [!decision] obsidian_block_fold = inline_short In `bob-sase`, Reading View and
> unfocused Live Preview render 1–6 line `sase` blocks inline inside a compact
> semantic-highlighted recipe card (`0.88em` monospace, tight `4px 10px` padding,
> monochrome `< >` mark, effective project badge `↳ <note-project>` vs. `+override ↗`,
> `Public` badge when public, and diagnostic indicator dot). Blocks longer than 6 lines
> fold behind a disclosure chevron showing the first line and line count.

> [!decision] obsidian_block_fold = always_collapsed In `bob-sase`, Reading View and
> unfocused Live Preview collapse every at-rest `sase` block to a compact single-row
> summary bar showing the `< >` mark, effective project badge, primary macro/model
> summary, visibility/diagnostic pill, and line count; clicking the bar or entering the
> fence in Live Preview expands the semantic-highlighted editor/card.

> [!decision] command_substitution_policy = gate_confirm When `analyze_sase_block` sets
> `has_command_substitution = true`, `sase-bob` refuses unattended auto-launch and
> routes the task through an explicit human launch gate displaying the raw `sase` block
> text and exact `block_digest` for confirmation before `sase bead work` executes.

> [!decision] command_substitution_policy = forbid When `analyze_sase_block` sets
> `has_command_substitution = true`, `sase-bob` refuses the task at intake with an
> actionable `⚠️ AGENT:` diagnostic explaining that `$(...)` shell substitution is
> forbidden inside vault `sase` blocks, creating no bead and raising no launch gate.

> [!decision] bob_cli_decision_records During `bob-cli-foundation`, authorize the
> `bob-cli` child epic to follow `/sase_memory_write` to author superseding `bob-cli`
> decision records updating `decisions:task-block-anatomy` (7 writer zones including
> Zone 3 `SaseBlock`) and `decisions:capture-tags-existing-tasks` (narrow `@route+id`
> `%sase:` / child fence / `%sase!` mutation), in addition to the explicitly requested
> `sase/memory/glossary/sase-block.md` strand.

> [!decision] bob_cli_decision_records = no During `bob-cli-foundation`, author only the
> explicitly requested `bob-cli` `sase/memory/glossary/sase-block.md` strand (via
> `/sase_memory_write`, quoting `^sase-macro-code-blocks` line 25). Do not edit
> `bob-cli`'s `decisions:task-block-anatomy` or `decisions:capture-tags-existing-tasks`;
> instead, capture the two stale-claim updates as `PROPOSED FOLLOW-UP:` notes (filed as
> `memory` task beads via `/sase_new_task` at legend land).

---

## Phase Architecture and Execution Order

```text
sase-core-dispatch (XL) ──┐
                          ├──► sase-bob-bridge (L) ──┬──► obsidian-surfaces (XL) ──┐
bob-cli-foundation (XL) ──┘                          └──► mac-capture-sase (XL)  ──┼──► migrate-and-retire (L)
```

Phases 1 and 2 run in parallel because `bob-cli` has zero SASE imports and
`sase-core`/`sase`/`sase-research-artifacts` have zero Bob dependencies. Phase 3
(`sase-bob-bridge`) gates both desktop authoring epics (`obsidian-surfaces` and
`mac-capture-sase`) so the dispatch reader understands `sase_block` before any UI writes
it or any vault task migrates. Phases 4a and 4b run in parallel, and Phase 5
(`migrate-and-retire`) runs once every reader and authoring surface is live.

---

### Phase 1: `sase-core-dispatch` (`size: xlarge`, `depends_on: []`)

**Repositories:** `sase-core` (`gh:sase-org/sase-core`), `sase` (`sase`),
`sase-research-artifacts` (`gh:sase-org/sase-research-artifacts`). Open each via
`sase repo open` and read its `AGENTS.md`.

**Child-epic scope and deliverables:**

1. **`sase-core` (`crates/sase_core`, `crates/sase_core_py`, `crates/sase_macro_lsp`):**
   - **Jinja `{{ bead_id }}` & `SaseBlock` scope:** Add
     `JinjaAvailabilityRule::RunNeedsBead` and `JinjaScopeKind::SaseBlock` in
     `crates/sase_core/src/editor/jinja/wire.rs`, register `bead_id` (`str`,
     `JinjaCompletionSource::Sase`, `RunNeedsBead`) in
     `crates/sase_core/src/editor/jinja/catalog.rs`, and ensure `SaseBlock` marks
     `bead_id` available at top priority with hover docs and zero undefined-variable
     diagnostics on untagged drafts.
   - **Per-document LSP context:** Extend
     `crates/sase_macro_lsp/src/server/initialize.rs`,
     `crates/sase_macro_lsp/src/server/jinja.rs`, and document tracking so non-file
     virtual URIs (e.g.
     `sase-block://<vault-path>#<line>?project=<inferred>&bob_block=1`) supply
     per-document `project` and `JinjaScopeKind::SaseBlock` (resolving `#{project}`
     Snipstop completions and project macros from leading `+project` or URI `project`
     without spawning one server per project).
   - **Macro `task_dispatch` frontmatter schema:** Add `task_dispatch` (`prompt_input`,
     `bead_input`, `delivery_kind`, `output_stores`, `plan_arg`, `linker_args`) to
     `crates/sase_core/src/editor/frontmatter.rs` with full validation and tests so
     `validate_frontmatter` and `sase lsp` accept it cleanly.
   - **Static block analyzer (`analyze_sase_block`):** Implement
     `sase_core::editor::sase_block::analyze_sase_block` (pure free function over
     `*Wire` structs, no `macro_rules!`) extracting `project_refs` (flagging `>1`
     distinct projects as `multiple_projects_in_sase_block`), resolved top-level
     `macros` (including `task_dispatch` metadata, `work_task_bead`, and planning
     markers `#plan`/`#tale`/`#epic`/`#if_so_plan`), `directives` (`%m`/`%model`, `%id`,
     `%clan`, `%dispatch`, `%wait`, top-level `---`, `%{...|...}`),
     `has_command_substitution` (unescaped `$(...)` outside literal comments/code), and
     syntax/arg/enum `diagnostics`. Bind via `crates/sase_core_py/src/editor_content/`
     (or sibling editor binding domain), register in `register_<domain>`, and add
     round-trip PyO3 tests.
   - **Verify:** `sase tool run check` in `sase-core` (never bare `cargo`).

2. **`sase` (`src/sase/`):**
   - **Ratchet core pin:** Update `sase-core-revision.txt` past the landed `sase-core`
     commit (`just ratchet-core-revision`) and add thin Python adapters over
     `require_rust_binding("analyze_sase_block")` per `decisions:rust-core-required`.
   - **Frontmatter & workflow metadata:** Parse optional `task_dispatch:` on
     macro/workflow frontmatter (`src/sase/macro/prompt_frontmatter.py`,
     `frontmatter_schema.py`, workflow models).
   - **Runtime `bead_id` Jinja binding:** Inject `"bead_id"` in
     `src/sase/axe/run_agent_exec.py` (`_build_named_args`, from `SASE_BEAD_ID` / bead
     context) and during pre-macro Jinja rendering of `sase_block` in `sase bead work`,
     keeping task title/requirements/notes fenced outside Jinja evaluation.
   - **`sase bead work` `sase_block` compilation:** Extend
     `src/sase/bead/cli_work_task.py` and `src/sase/bead/work_prompt.py` (plus a clean
     `work_sase_block.py` module, keeping `work_research.py` intact until Phase 5 for
     legacy `#agent_research` fallback) to compile
     `issue.task_type_fields["sase_block"]` into the three shapes:
     1. _Empty or modifier/rollover block:_ `+<effective_project>`,
        `%id(!<bead_id>, bead=<bead_id>)`, `%m:<explicit or size-default>`,
        `#bd/work_task:<bead_id>`, rendered block (stripping duplicate `+project`, never
        duplicating `#plan` via `phase_requires_plan`).
     2. _Declared `task_dispatch:` swarm:_ Expand with `bead_id=<bead_id>` and
        `prompt=<user framing + fenced Bob task brief>` (auto-supplying `prompt` when
        omitted), prefix `+<effective_project>` per segment, refuse user `%id`/`%clan`
        or separate top-level `#plan` + `#research_swarm`.
     3. _Explicit `work_task_bead` macro (`#bd/work_task:{{ bead_id }}` or
        `#bob(...)`):_ Emit `+<effective_project>`, `%id(!<bead_id>, bead=<bead_id>)`,
        size-default `%m:` only if unset, and rendered block without double-wrapping.
        Refuse raw top-level `---` and `%{...|...}` in v1 with a teaching error.
   - **Verify:** Read `sase/memory/lint_and_test.md` in `sase` and pass
     `sase tool run check`.

3. **`sase-research-artifacts`
   (`src/sase_research_artifacts/xprompts/research_swarm.md`):**
   - Add optional input `bead_id: { type: word, default: null }` and the
     `task_dispatch:` frontmatter block (`prompt_input: prompt`, `bead_input: bead_id`,
     `delivery_kind: research`, `output_stores: [research, agents]`, `plan_arg: plan`,
     `linker_args: [linker, image, diagrams, audio]`).
   - When `bead_id` is supplied, natively set clan
     `research.{{ bead_id | replace('.', '_') }}`, emit
     `%id(!research.<slug>.final, bead={{ bead_id }})` on `.final`, and emit the
     canonical bead-return/report delivery instructions on `.linker` (when `run_linker`)
     or `.final` (otherwise), with full prompt-expansion tests covering default flags,
     `linker=true`, `gemini=true, grok=true, image=true`, `plan=true`, and
     `:: framing text`.
   - **Verify:** `sase tool run check` (and `just test-wheel`) in
     `sase-research-artifacts`.

---

### Phase 2: `bob-cli-foundation` (`size: xlarge`, `depends_on: []`)

**Repository:** `bob-cli` (`bob-cli`). Open via `sase repo open bob-cli` and read
`AGENTS.md`, `sase/memory/cli_rules.md`, and `sase/memory/docs.md`. Keep `bob-cli` 100%
SASE-free (zero SASE imports, opaque UTF-8 payload).

**Child-epic scope and deliverables:**

1. **Container-aware fence scanner (`src/native/markdown.rs`):**
   - Replace `fence_marker` / `fenced_lines` with a single-pass container-aware fence
     scanner supporting leading `\t`, spaces, and list markers (`[-*+]|\d+[.)]`),
     enforcing CommonMark §4.5 backtick info-string validation, matching closers by
     compatible container indentation without stripping interior list markers, and
     recording
     `(open_line, close_line, content_indent_col, marker_char, marker_len, info, owner_task_line, is_direct_child)`.
   - Wire masked interior line ranges into `note_tasks::scan`,
     `task_reqs::note_req_forest`, `task_children`, `task_anatomy`, `task_block_layout`,
     `agents/requests`, and `agent_tags`. Add regression fixtures proving decoy
     `- [ ] #task ... #agent ^trap` lines inside fences at depth 0, 1, and 2 leak zero
     tasks and preserve sibling reqs.
2. **Zone 3 `SaseBlock` anatomy, layout, and task operations:**
   - Add `TaskChildKind::SaseBlock` (`task_children.rs`), `AnatomyRole::SaseBlock`
     (`role: "sase-block"` in `task_anatomy.rs`), `Zone::SaseBlock` between
     `Zone::ManagedLinks` and `Zone::Reqs` in `task_block_layout.rs` (7 zones total),
     monochrome `< >` stroke glyph metadata, and shared conformance vectors in
     `tests/fixtures/task_anatomy/vectors.json` and `tests/fixtures/task_reqs/`.
   - Honor `fence_syntax` decision (`bare` canonical `\t```sase` with tolerant
     `\t- ```sase` read + `tidy` normalization, or `bullet` canonical `\t- ```sase`).
     Recognize info string `sase` ASCII case-insensitively on read, write lowercase
     `sase`, dynamically widen fence markers when payload contains backticks, omit empty
     blocks, and enforce depth-1-only ownership.
   - Ensure `first-req scoop` never moves `SaseBlock` into `- **Notes**`; preserve
     byte-for-byte in `bob task move` and `archive`; keep on original owner in `split`;
     adopt/keep or refuse conflicting non-identical blocks in `merge`.
3. **Requests v2 contract, digests, bind preservation, and signed-agent write guard:**
   - Bump `bob agents requests` JSON to `schema_version: 2` (so older `sase-bob`
     binaries fail closed with `BobSchemaVersionError` instead of ignoring
     `sase_block`), emitting
     `"sase_block": {"state": "absent"|"present"|"invalid", "text": ..., "line": ..., "revision": "sha256:...", "diagnostics": [...]}`
     with codes `unclosed_sase_block`, `duplicate_sase_block`,
     `ambiguous_sase_block_indent`.
   - Exclude `sase_block` lines from `snapshot.notes`; include exact
     `sase_block.revision` (whitespace-preserving) in `block_digest` and
     `intent_digest`; preserve the `sase` block untouched on `bob agents bind`.
   - Extend `src/native/agent_tags.rs` (`refuse_added_for_agent` / `refuse_added_when`)
     to refuse creating, editing, or deleting any direct-child `sase` block when
     `agent.name_env` resolves (whether or not `#agent` is present), while still
     allowing byte-identical task moves and `--origin dispatch` tag consumption.
4. **Capture language rev 52 (`src/native/capture_language/`, `capture_parse.rs`,
   `capture.rs`):**
   - Bump `GRAMMAR_REVISION` from `51` to `52`.
   - Pre-carve `%sase:` (consuming the rest of that physical line as raw
     `SaseBlockPayload`) and `%sase!` before `%s` prefix matching in `directive.rs`.
   - Scan child ` ```sase ` fences as bounded spans in `draft.rs`
     (`split_capture_draft`) before `@@` stripping and blank-line item splitting; refuse
     combining `%sase:` and a child fence on one item (`duplicate_sase_block`).
   - Extend `@route+id` capture targets so `%sase:` / child fence / `%sase!` (optionally
     paired with `%o:agent`) mutates only Zone 3 `sase` block (and `#agent` when
     requested), bypassing Ensure Next and preserving lane, status, dates, links, and
     ledger under stale-file revision checks.
   - Emit `SaseBlockPayload` UTF-8 span offsets in `capture-parse`, and return
     `existing_sase_block` + `inferred_route` for resolved `@route+id` targets in
     `capture --dry-run`.
5. **Memory & release notes:**
   - Author and republish `sase/memory/glossary/sase-block.md` in `bob-cli` through
     `/sase_memory_write` (explicitly requested by `^sase-macro-code-blocks`).
   - Follow `bob_cli_decision_records` decision for `decisions:task-block-anatomy` and
     `decisions:capture-tags-existing-tasks`.
   - Never edit `Cargo.toml` versions or `CHANGELOG.md`
     (`decisions:bob-cli-releases-ride-a-daily-train`); use Conventional Commit `!` for
     the `agents requests` schema v2 break and verify full `bob-cli` test/lint/docs
     checks.

---

### Phase 3: `sase-bob-bridge` (`size: large`, `depends_on: [sase-core-dispatch, bob-cli-foundation]`)

**Repository:** `sase-bob` (`sase-bob`). Open via `sase repo open sase-bob`.

**Deliverables:**

1. **Client & task-type schema upgrade (`bob_client.py`, `models.py`,
   `task_types.py`):**
   - Update `CONTRACTS["agents requests"]` to accept `(1, 2)` during transition
     (requiring `schema_version: 2` when `sase_block` dispatch is active) and parse
     structured `AgentRequest.sase_block` (`state`, `text`, `line`, `revision`,
     `diagnostics`).
   - Add optional `sase_block` (and `sase_block_digest`) data fields to `bob`'s
     `task_type_spec` and `bob_task_fields()` in `src/bob_sase/task_types.py`.
2. **Static analysis, `+project` override, dynamic stores, and fail-closed exposure
   (`scan.py`, `intake.py`, `claim.py`, `commands.py`):**
   - Refuse `sase_block.state == "invalid"` immediately with an actionable `⚠️ AGENT:`
     refusal row (`unclosed_sase_block`, `duplicate_sase_block`,
     `ambiguous_sase_block_indent`) — never drafting a bead or falling back to bare
     `#agent`.
   - Call `sase_core` `analyze_sase_block` on `sase_block.text` before routing/exposure.
     Refuse syntax/arg diagnostics, `multiple_projects_in_sase_block`, raw top-level
     `---` / `%{...|...}`, or unknown/disabled `+project` targets (`Hold`; never fall
     back to the note's project or home).
   - Resolve effective project from the explicit `+project` override (when present) else
     today's `parent_chain` walk; derive required output stores dynamically (`beads`,
     `agents`, plus `research` for `delivery_kind: research`, `plans` + default size
     `large` + `delegated_parent_close` when `#plan`/`#tale`/`#epic`/`#if_so_plan` or
     `plan=true`, `primary` unless pure research); run `qualify_exposure` against the
     effective project, derived stores, and vault `parent_chain` (`private_sources`,
     `public_ok`, `dispatch_ok`).
   - Enforce the `command_substitution_policy` decision (`gate_confirm` vs. `forbid`)
     when `has_command_substitution` is true.
3. **Drafting, exact digest admission, and dual-read transition (`draft.py`,
   `launch_gate.py`, `sase_api.py`):**
   - Persist `sase_block` and `sase_block_digest` on drafted `bob` beads (`draft.py`),
     and verify the approved `sase_block_digest` in `launch_gate.py` /
     `approved_launch.py` before invoking `sase bead work` so post-approval vault edits
     cannot race launch admission.
   - Keep `#agent_plan` and `#agent_research` working as deprecated dual-read fallbacks
     (refusing if either legacy tag is combined with a `sase` block on the same task).
4. **Verification & deployment readiness:**
   - Pass `sase-bob` lint, typecheck, privacy-proof, and unit/integration test suites.
   - If host-level `sase` / `sase-bob` / `bob` upgrades are needed on `athena` before
     Phases 4a/4b deploy writers, propose them through `/sase_gate` per
     `decisions:global-install-is-human-only` and
     `decisions:bob-cli-releases-ride-a-daily-train` (never run raw global installs from
     an agent).

---

### Phase 4a: `obsidian-surfaces` (`size: xlarge`, `depends_on: [sase-bob-bridge]`)

**Repositories:** `bob-plugins` (`gh:bobs-org/bob-plugins`) and `chezmoi` (`chezmoi`).
Open each via `sase repo open` and read its `AGENTS.md`.

**Child-epic scope and deliverables:**

1. **New `bob-sase` plugin (`bob-plugins/plugins/bob-sase/`):**
   - Structured with `src/fragments.json` (each hand-edited fragment `<= 1,000` lines,
     built via `npm run build` / verified by `npm run build:check`).
   - **Lazy resident `sase lsp` stdio peer:** Resolves `sase` (plugin setting ->
     `~/.local/bin/sase` / Homebrew -> `PATH`), spawns `sase lsp` only when an open note
     contains a ` ```sase ` fence, negotiates `snippetSupport: true`, caches
     `semanticTokensProvider.legend` and `experimental.sase.projectTagPalette` (all 18
     accent slots, using display labels per `decisions:project-labels-never-keys`),
     restarts with bounded backoff, and degrades cleanly on Obsidian Mobile or hosts
     without `sase` to a zero-dependency lexical highlighter.
   - **Per-fence virtual documents:** Projects only the dedented interior of each
     direct-child ` ```sase ` fence as
     `sase-block://<vault-path>#<open-line>?project=<inferred>&bob_block=1`
     (`languageId: "sase"`), mapping UTF-16 `(line, character)` coordinates to CM6
     offsets and re-indenting multi-line completions with the fence's tab prefix.
   - **CM6 editor parity:** Semantic tokens, floating completion popover on
     `# ! / % . @ : ( , + < = { |` and `Ctrl+Space` (`Tab`/`Enter` accept with `$1`
     tabstops, `Ctrl+N`/`Ctrl+P`/arrows navigate, `Esc`/`Ctrl+[` dismiss per
     `decisions:q-and-ctrl-bracket-mirror-esc`), diagnostics underlines, hover docs,
     `textDocument/onTypeFormatting` spacer collapse, and `textDocument/codeAction`
     quick fixes.
   - **At-rest & Reading View card
     (`registerMarkdownCodeBlockProcessor("sase", ...)`):** Implement the selected
     `obsidian_block_fold` branch (`inline_short` vs. `always_collapsed`), effective
     project badge (`↳ <note-project>` vs. `+override ↗`), `Public` visibility pill,
     diagnostic dot, and click-to-caret mapping in Live Preview.
2. **Concise `#agent` capsule mark & Task Card updates
   (`bob-plugins/plugins/bob-ledger-tools/` + `docs/task-tag-marks.md`):**
   - Extend `bob-task-tag-marks` with a compact violet-washed `#agent` capsule
     (`border-radius: 999px`, `font-size: 0.8em`,
     `--bob-agent-tag-ink: color-mix(in srgb, var(--color-purple, #a882ff) 78%, var(--text-normal))`,
     12% wash fill, 32% hairline border, fading 40% / `opacity: 0.75` on closed tasks)
     reusing the existing `--bob-anatomy-glyph-agent` stroke robot mask in `styles.css`
     — verified legible over Blocked `[?]`, WIP `[/]`, and Next `[*]` line tints, with
     tooltip `#agent · armed for SASE dispatch\nSpace g to toggle` (no `::` for Dataview
     safety), Live Preview reveal on cursor touch, and Reading View in-place
     `a.tag.bob-agent-tag-mark` styling.
   - Update Task Card shared anatomy twin/vectors for Zone 3 `SaseBlock`, keep `g` ->
     `agent` in Task Card Tags, add `Edit sase block` on Task Card Delegate
     (inserting/focusing Zone 3 ` ```sase `), and make `Plan`/`Research` presets
     preserve compatible prose/directives with undoable preview rather than clobbering
     existing blocks.
3. **`bob-snippets` `sase`-fence integration (`bob-plugins/plugins/bob-snippets/`):**
   - Carve out direct-child ` ```sase ` fences from `SNIPPETS_AST_VETO_NEEDLES`
     (`010-load.js`, `040-prose-guard.js`).
   - Follow `snipstop_sase_scope`: under `keep_scoped`, load a cached `--scope sase`
     snapshot (`050-store.js`) when inside a `sase` fence and resolve `#{project}` from
     the block's leading `+project` or inferred note project (lifting
     `SNIPPETS_QUARANTINE_RE` only for `#{project}` when bound).
4. **`chezmoi` config, Snipstop fix, and plugin sync (`chezmoi` + `bob-plugins`):**
   - Fix `forw` in `home/dot_config/snipstop/snippets.yml` (`wait_chats` ->
     `wait.chats`, `{% endif %}` -> `{% endfor %}`), keeping or relocating entries per
     `snipstop_sase_scope`.
   - Add `bob-sase` to `plugins.sync` in `home/dot_config/bob/config.yml`, and
     optionally add Neovim Markdown tree-sitter `sase` fence injection if clean.
   - Run `npm ci` (if lockfile changed), `npm run build:check`, `npm run docs:check`,
     `npm test` in `bob-plugins`; commit `chezmoi` and run `chezmoi update -a --force`;
     then deploy via `bob plugins sync` (following `bob-plugins/AGENTS.md`
     overwrite-refusal rules; never force `-F`).

---

### Phase 4b: `mac-capture-sase` (`size: xlarge`, `depends_on: [sase-bob-bridge]`)

**Repository:** `bob-mac-capture` (`gh:bobs-org/bob-mac-capture`). Open via
`sase repo open gh:bobs-org/bob-mac-capture` and read `AGENTS.md`.

**Child-epic scope and deliverables:**

1. **Grammar gate & Bob JSON decoding (`Sources/CaptureCore/`):**
   - Add `saseBlockRevision = 52` and `supportsSaseBlocks(_:)` to
     `CaptureGrammarGate.swift`.
   - Decode `SaseBlockPayload` UTF-8 span ranges from `bob capture-parse` and
     `existing_sase_block` / `inferred_route` from `bob capture --dry-run` with zero Bob
     capture grammar reimplementation (`decisions:mac-capture-is-a-thin-client`).
2. **Lazy resident `SaseLspClient.swift`:**
   - Mirror `SnipstopCatalogStore.swift` / `SnipstopProcessClient.swift`: lazily launch
     one resident `sase lsp` stdio peer process on first `SaseBlockPayload` span, send
     virtual document `didOpen`/`didChange` over only the dedented payload span
     (`sase-block://capture?...&project=<inferred>&bob_block=1`), apply semantic
     tokens + 18-hue `projectTagPalette`, and feed completion/hover/diagnostics rows
     into Capture's menu within `decisions:capture-keystrokes-have-latency-budgets` (p95
     menu <= 50 ms, local filter <= 16 ms, zero overhead on non-`sase` lines).
   - Preserve `Esc`/`Ctrl+[` dismissal (`decisions:q-and-ctrl-bracket-mirror-esc`) and
     graceful degradation when `sase` is unavailable.
3. **Editing UX & `BlockDiffCard.swift` (`Sources/BobMacCapture/`):**
   - Show the existing highlighted `sase` block with a quiet `⌘E Edit sase block` hint
     when `@route+id` resolves; `⌘E` (or `Tab` on empty `%sase:`) preloads the block
     (single-line `%sase:` or multiline ` ```sase `) with caret at end.
   - Promote `%sase: <text>` to a child ` ```sase ` fence on `Shift+Enter`; render exact
     before/after Zone 3 diffs in `BlockDiffCard.swift`.
4. **Snipstop `sase` span integration:**
   - Update `CaptureSnippetProseGuard.swift` (Layer A + Layer B) to carve out
     `SaseBlockPayload` spans from `isInsideCode` and non-`.neutral` vetoes, and update
     `SnipstopCatalogStore.swift` per `snipstop_sase_scope` (loading cached
     `--scope sase` with `#{project}` bound when `keep_scoped`, single-line filtered on
     `%sase:` tails and multiline allowed inside ` ```sase ` fences).
5. **Mandatory verification (`bob-mac-capture/AGENTS.md`):**
   - Run `just portable-check` and `just docs-check`.
   - Best-effort scratch compile on Mac (`bundle.sh` + `just typecheck-tests`, then
     delete scratch copy; never touch Bryan's checkout or run `just install`) and
     capture before/after latency benchmarks on the reference Mac against
     `decisions:capture-keystrokes-have-latency-budgets`.
   - Run `Scripts/macos-ci-check` before landing and watch the exact-SHA macOS GitHub
     Actions run to green via `/sase_monitor` (never close while macOS Build is
     unverified).

---

### Phase 5: `migrate-and-retire` (`size: large`, `depends_on: [obsidian-surfaces, mac-capture-sase]`)

**Repositories / Surfaces:** Bob vault (gated dry-run-first), `bob-cli`, `chezmoi`,
`bob-plugins`, `sase-bob`, and `sase`.

**Deliverables:**

1. **Dry-run-first vault migration:**
   - Inspect all open vault tasks carrying `#agent_plan` or `#agent_research` via `bob`
     (dry-run preview first, verifying `linker=true` preservation on research tasks and
     baseline suppression so closed/historical tasks never re-launch).
   - Present the exact diff summary through `/sase_gate` before applying the vault
     migration converting `#agent_plan` -> `#agent` + Zone 3 `#plan` block and
     `#agent_research` -> `#agent` + Zone 3 `#research_swarm` (or
     `#research_swarm(linker=true)`) block.
2. **Hard retirement with teaching errors:**
   - **`bob-cli`:** Remove `#agent_plan` and `#agent_research` from accepted `%o:` tags
     and emit a clear teaching refusal (e.g., suggesting `%o:agent %sase: #plan` /
     `%o:agent %sase: #research_swarm`).
   - **`chezmoi`:** Remove `agent_plan` and `agent_research` from `tags:` in
     `home/dot_config/bob/config.yml` and run `chezmoi update -a --force`.
   - **`bob-plugins`:** Remove `#agent_plan` / `#agent_research` from Task Card Tags
     (`bob-ledger-tools`) and deploy via `bob plugins sync`.
   - **`sase-bob`:** Remove the deprecated `#agent_plan` / `#agent_research` dual-read
     fallback and require `schema_version: 2` on `bob agents requests`.
   - **`sase`:** Delete the legacy `%clan`/`%id` regex-rewriting path in
     `src/sase/bead/work_research.py` (keeping only clean declarative `task_dispatch:`
     dispatch) and verify `sase tool run check`.
3. **End-to-end acceptance proof:**
   - Verify round-trip across all four surfaces (vault file, `bob capture` / Mac
     Capture, Obsidian `bob-sase` + `bob-ledger-tools`, and `sase-bob` ->
     `sase bead work`) covering bare `#agent`, modifier-only `%m:@xlarge #plan`,
     `+project` override (including private-to-public refusal), `{{ bead_id }}`
     substitution, `#research_swarm(gemini=true, grok=true, image=true)`, `$(...)`
     policy enforcement, and signed-agent write refusal on `sase` blocks.
