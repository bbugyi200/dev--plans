---
tier: epic
title: Cut over sase-core, sase, and sase-nvim onto snipstop-core
goal:
  Embed snipstop-core at the frozen CONTRACT MANIFEST revision in sase-core, replace all
  legacy Rust/LSP/Python snippet engines and parsers with exclusive
  ~/.config/snipstop/snippets.yml authority, ship the TUI Scope toggle,
  Capture-eligibility badges, stale-digest conflict recovery, and sase doctor
  retired-config check, update docs and sase-nvim smoke fixtures, and publish ROLLOUT
  MANIFEST · sase-cutover on dev-q.3.
phases:
  - id: core-engine
    title: Embed snipstop-core and replace sase-core snippet engine
    size: medium
    depends_on: []
    description:
      "core-engine: add snipstop-core at the frozen CONTRACT MANIFEST git revision in
      sase-core, run cargo hakari, replace snippet_catalog.rs, snippet_session.rs, and
      snippet_variables.rs with thin snipstop-core adapters, expose rich PlannedStop
      lengths and atomic scoped YAML load/plan/apply/render/lookup PyO3 bindings, and
      pass sase tool run check."
  - id: core-loaders-lsp
    title: Cut over Rust loaders and sase-macro-lsp onto snipstop-core
    size: medium
    depends_on:
      - core-engine
    description:
      "core-loaders-lsp: rewire macro_catalog::loader_sources::load_user_snippets and
      load_editor_snippet_catalog exclusively onto snipstop-core plus opt-in project
      .snipstop.yml and read-only macro overlay, replace sase_macro_lsp::catalog_cache
      with atomic (context, revision) snapshots, switch lsp_convert.rs to
      to_vscode_snippet_body, add suffix trigger completion, and pass sase tool run
      check."
  - id: sase-catalog-cli-doctor
    title: Cut over sase Python catalog, session, CLI, and sase doctor
    size: medium
    depends_on:
      - core-loaders-lsp
    description:
      "sase-catalog-cli-doctor: ratchet sase-core-revision.txt, update
      validate_sase_core_rs, delete snippet_config_yaml.py and duplicate Python parsers,
      rewire snippet catalog/mutation/session/watcher/prompt-bar expansion onto
      snipstop-core, add --scope to sase snippet CLI, remove ace.snippets and
      ace.snippet_config_path defaults/schema, add checks_config_retired.py check, and
      pass sase tool run check."
  - id: sase-tui-ux
    title: Add TUI Scope toggle, capability badges, and conflict/retry UX
    size: medium
    depends_on:
      - sase-catalog-cli-doctor
    description:
      "sase-tui-ux: upgrade gt, gT, and gX modals with a focusable Scope toggle, smart
      Scope default preserving explicit overrides, plain-word capability badges,
      stale-digest conflict recovery retaining body/caret/scope with Reload and Review
      diff, targeted chezmoi apply partial-failure retry UX, preserved macro authoring
      in gX, updated help popups, and refreshed TUI PNG snapshots."
  - id: docs-nvim-parity
    title: Update sase docs, cut over sase-nvim smoke tests, and prove parity
    size: medium
    depends_on:
      - sase-tui-ux
    description:
      "docs-nvim-parity: update all sase snippet docs and regenerate generated
      CLI/config/footprint docs, update sase-nvim README and headless LSP smoke fixtures
      to seed Snipstop config instead of ace.snippets, verify headless Neovim smoke
      tests and byte-for-byte parity across all three repos, and record verified SHAs
      and digests for ROLLOUT MANIFEST · sase-cutover."
proposed_by: bbugyi200.athena.dev-q.3
proposed_with: agy/gemini-4-neon-xhigh
parent_bead: dev-q.3
create_time: 2026-12-18 11:39:34
status: wip
---

- **PROMPT:**
  [prompts/202612/sase_cutover.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/sase_cutover.md)
- **PARENT:**
  [202612/snipstop_migration_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

# Cut Over `sase-core`, `sase`, and `sase-nvim` onto `snipstop-core`

Child epic for umbrella phase **`dev-q.3`** (`sase-cutover`, parent epic `dev-q`, plan
`plan:202612/snipstop_migration_umbrella.md`).

This child epic builds and lands tested, **inert** code across three repositories —
`gh:sase-org/sase-core`, `sase`, and `gh:sase-org/sase-nvim` — so every SASE surface
(TUI prompt bar, `gt`/`gT`/`gX` authoring & browsing, `sase snippet` CLI,
`sase editor helper-bridge snippet-catalog`, `sase-macro-lsp`, and `sase-nvim`) runs
exclusively on `snipstop-core` and `~/.config/snipstop/snippets.yml` with zero legacy
snippet engines, zero dual-engine feature flags, zero `chezmoi` mutations, and zero
global binary installs.

```mermaid
flowchart LR
  P1["1. core-engine · M<br/>sase-core"] --> P2["2. core-loaders-lsp · M<br/>sase-core"]
  P2 --> P3["3. sase-catalog-cli-doctor · M<br/>sase"]
  P3 --> P4["4. sase-tui-ux · M<br/>sase"]
  P4 --> P5["5. docs-nvim-parity · M<br/>sase + sase-nvim"]
  P5 --> LAND["Land · dev-q.3<br/>ROLLOUT MANIFEST"]
```

---

## Frozen Contract & Verified Baseline (2026-12-18)

### `CONTRACT MANIFEST` (from closed `dev-q.1`)

- **`dev_p_status`:** `closed (done)`
- **`snipstop_sha`:** `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5`
- **`golden_vectors_sha`:** `sha256:53274ffaad6297a3` (13 expansion, 3 session, 3
  catalog)
- **`crates_io_0_1`:** `unpublished`
- **`sase_core_dep`:**
  ```toml
  snipstop-core = { git = "https://github.com/bbugyi200/snipstop", rev = "021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5" }
  ```
- **`corpus_dry_run`:** `sase=260` (`sha256:e01c04072ff922f0`), `capture=221`
  (`sha256:5da08be5e38eda24`), `diagnostics=0` (113 global + 17 `scopes.sase` static
  entries; adding 1 read-only parameterized macro projection such as `prs/compare → prs`
  yields 261 effective SASE spellings).

### Live Repository `HEAD`s Verified Before Planning

| Repository selector (`+dev`)    | Verified `HEAD` SHA                        | Notes                                                                                   |
| ------------------------------- | ------------------------------------------ | --------------------------------------------------------------------------------------- |
| `snipstop` (read-only contract) | `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5` | Exact `CONTRACT MANIFEST` SHA                                                           |
| `gh:sase-org/sase-core`         | `d9d2a2f10f2182a470327bc91dba71a2db55f201` | MSRV `1.89`, `cargo hakari` (`sase_workspace_hack`), `git_only = true`                  |
| `sase`                          | `3bc853335bfe1a433257d810594b02191cb2f246` | `sase-core-revision.txt` at `1185cadcd98db09adf8b8440192869423dfce309`                  |
| `gh:sase-org/sase-nvim`         | `b0b48f43e63c6be6c2d117d2c8cbe1f815176df9` | `tests/lsp_snippet_smoke.lua` and `tests/lsp_placeholder_smoke.lua` seed `ace.snippets` |

### Inherited Umbrella Decisions & Governing SASE Decisions

- **Umbrella `dev-q` decisions (final — do not re-ask):**
  - `child_plans = auto`
  - `sase_core_dep = auto_git_or_crates` (resolved to the pinned public HTTPS git rev
    above)
  - `mac_offline_policy = retire_now` (recorded in `ROLLOUT MANIFEST · sase-cutover` for
    `rollout-sase`)
- **Governing SASE decisions (from `sase` `roster:decisions`):**
  - `decisions:rust-core-required` — shared backend logic lives in `sase-core` with zero
    Python fallback and zero dual-engine feature flag or env-var switch.
  - `decisions:guarded-recipes` — run `sase tool run check` inside `sase-core` and
    `sase`, never bare `just check`.
  - `decisions:check-full-is-explicit` — `sase tool run check` is the verification gate;
    do not run `just check-full`.
  - `decisions:global-install-is-human-only` — Build Track stays strictly inert; never
    run global `just install` or `sase update`.

---

## Rules Every Phase Inherits

1. **Stay in `+dev`; open all target repos via `/sase_repo`.**
   - Writable fence for this child epic: **`gh:sase-org/sase-core`**, **`sase`**, and
     **`gh:sase-org/sase-nvim`** ONLY.
   - Read-only reference repos when needed: `snipstop` (to inspect frozen APIs or
     `fixtures/golden_vectors.json`).
   - **Never** modify `chezmoi`, **never** install global binaries, and **never** create
     beads in external project stores.
   - Read each opened repo's `AGENTS.md` when `sase repo open` prints one.
2. **Public hygiene.** Report structural counts, commit SHAs, and SHA-256 prefixes only.
   Every test, fixture, doc example, commit message, and bead note uses synthetic
   triggers (`demo`, `greet`, `todo`, `a__b`, `__snipstop_probe`) only — zero personal
   trigger names, snippet bodies, host inventory logs, or private vault paths.
3. **No `sase/memory/` mutations.** Never edit any `sase/memory/` file in any
   repository. Record any discovered memory drift as
   `PROPOSED FOLLOW-UP: [memory] <repo>:<path> · <correction>` on your phase bead.
4. **No standalone beads.** Phase workers record discovered follow-ups as
   `PROPOSED FOLLOW-UP: <summary — detail>` notes on their own phase bead.
5. **Commit opened repos cleanly through `/sase_final`.** Every repo you edit is
   committed with a Conventional Commit message via `/sase_final` (never hand-edit
   `version` fields or `CHANGELOG.md` in `sase-core`).
6. **Local `sase-core` build inside `sase` checkouts.** When verifying `sase` against
   freshly landed `sase-core` commits from `+dev`, open both repos via `/sase_repo` and
   pass `SASE_CORE_DIR="<printed-sase-core-path>"` to `just install-venv` /
   `just rust-install` so `sase/.venv` builds the new `sase_core_rs` wheel.

---

## Phases

### Phase 1 — Embed `snipstop-core` and Replace `sase-core` Snippet Engine (`core-engine`)

**Size:** `medium` · **`depends_on: []`** · **Writable repo:** `gh:sase-org/sase-core`

#### Scope & Implementation

1. **Add `snipstop-core` dependency & update `sase_workspace_hack`:**
   - Open `gh:sase-org/sase-core` via `/sase_repo` and read its `AGENTS.md`.
   - Add to `[workspace.dependencies]` in `Cargo.toml`:
     ```toml
     snipstop-core = { git = "https://github.com/bbugyi200/snipstop", rev = "021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5" }
     ```
   - Add `snipstop-core = { workspace = true }` to `crates/sase_core/Cargo.toml` (and
     `crates/sase_macro_lsp/Cargo.toml`, or re-export
     `snipstop_core::export::to_vscode_snippet_body` through `sase_core`).
   - Run `cargo hakari generate && cargo hakari manage-deps` so
     `crates/sase_workspace_hack` passes `./scripts/check.sh features`.
   - Do **not** edit `version` fields, path-dependency versions, or `CHANGELOG.md`.

2. **Replace legacy Rust snippet engine (~2,557 lines) with thin `snipstop-core`
   adapters:**
   - `crates/sase_core/src/snippet_variables.rs`: delegate `PROJECT_SNIPPET_VARIABLE`,
     `substitute_snippet_variables`, and `extract_direct_variables` directly to
     `snipstop_core::variables`.
   - `crates/sase_core/src/snippet_catalog.rs`: delegate `ComposedSnippetCatalog`,
     `SnippetTriggerValidation`, `SnippetCall`, `SnippetSourceSpan`,
     `SnippetCallStatus`, `SnippetDiagnostic`, `validate_snippet_trigger`,
     `is_valid_snippet_trigger`, and `compose_snippet_catalog` directly to
     `snipstop_core::catalog`, and expose `MatchMode`, `SnippetScope`,
     `SnippetDefinition`, `ComposedCatalog`, `compose_catalog`, and
     `validate_trigger_for_mode`.
   - `crates/sase_core/src/snippet_session.rs`: delegate core planning and session state
     transitions to `snipstop_core::session` (`plan_snippet_expansion`,
     `plan_rich_snippet_expansion`, `OffsetEncoding`, `PlannedStop`,
     `RichExpansionPlan`, `SnippetStop`, `SnippetSpan`, `SnippetSessionState`, `expand`,
     `expand_rich`, `advance`, `retreat`, `apply_edit`, `clear`).
   - Preserve wire compatibility of `apply_snippet_session_event` while adding rich stop
     length (`${1:default}`) support:
     - Keep `SnippetStop.length` defaulting to `0` (`#[serde(default)]`) so legacy
       `{offset, session}` payloads still deserialize.
     - Support both legacy `plan` / `expand` events and rich planning/expansion: add
       `plan_rich` (calling `plan_rich_snippet_expansion` with `OffsetEncoding::Scalar`
       after `substitute_snippet_variables`) and `expand_rich` (accepting
       `stops: Vec<PlannedStop>` and delegating to
       `snipstop_core::session::expand_rich`), and include additive `#[serde(default)]`
       fields on `SnippetSessionEventResult`: `cursor_length: Option<usize>` (populated
       on `expand`/`expand_rich`, `advance`, `retreat` from the current stop's
       `.length`) and `stops: Vec<PlannedStop>` (populated on `plan_rich`).
   - Retain zero dual-engine switches or fallback paths
     (`decisions:rust-core-required`).

3. **Add `crates/sase_core/src/snipstop_bridge.rs` and PyO3 bindings in
   `crates/sase_core_py/src/editor_completion/mod.rs`:**
   - Define `pub const SNIPSTOP_WIRE_SCHEMA_VERSION: u32 = 1;` and flat serde `*Wire`
     request/response structs plus a `thiserror` error enum (no `macro_rules!`, no root
     `lib.rs` re-export bloat, no new `core_*` aliases in `prelude.rs` — import by
     `sase_core::snipstop_bridge::*` per `sase-core/AGENTS.md`).
   - Expose and register in `register_editor_completion`:
     - `snipstop_wire_schema_version() -> u32`
     - `validate_snippet_trigger_for_mode(trigger: str, match_mode: str = "word") -> dict`
     - `resolve_snipstop_config_path(explicit: str | None = None) -> dict` (returns
       `path`, `source`, `exists`, `parent_dir`)
     - `resolve_snipstop_write_target(read_path: str, use_chezmoi: bool) -> dict`
       (returns `read_path`, `write_path`, `apply_target`, `via_chezmoi`)
     - `snipstop_content_digest(text_or_bytes) -> str`
     - `load_snipstop_catalog(request: dict) -> dict` — wraps
       `snipstop_core::config::LoadedCatalog::load` with `scope = Some("sase")` and
       optional explicit `project_dir` (never walking parent dirs). Returns:
       `schema_version`, `config_path`, `config_exists`, `project_overlay_path`,
       `revision_digest`, `config_digest` (SHA-256 of primary `write_path` bytes for
       conflict guards), `project_overlay_digest`, `settings` (`capitalize_aliases`,
       `chezmoi`, `capture_tab_mode`), `entries` (each carrying `trigger`,
       `raw_template`, `composed_template`, `scope`, `origin`, `match_mode`,
       `capitalize`, `description`, `direct_tab`, `source_path`, `aliases`, `outbound`,
       `inbound`, `calls`, `required_vars`, `capture_eligible`, `capture_field_count`,
       `capture_omission_reason`), `composed_templates`, `alias_provenance`, and
       `diagnostics` (from `all_diagnostics`).
       - Compute `capture_eligible`, `capture_field_count` (count of positive
         `index >= 1` stops from `plan_rich_snippet_expansion`), and
         `capture_omission_reason` (`"scoped"`, `"multiline"`, `"required_vars"`,
         `"invalid_trigger"`, `"scope_violation"`, `"cycle"`, or `None`) directly from
         `snipstop-core` so SASE's TUI badges match Capture's exact filter!
     - `plan_snipstop_upsert(request: dict) -> dict`,
       `plan_snipstop_delete(request: dict) -> dict`,
       `plan_snipstop_move(request: dict) -> dict` — wrap
       `snipstop_core::yaml_edit::{plan_upsert_file, plan_remove_file, plan_move_file}`
       returning `read_path`, `write_path`, `apply_target`, `via_chezmoi`,
       `use_chezmoi`, `before_digest`, `after_digest`, `unified_diff`,
       `rewritten_callers`, `inbound_callers`, `diagnostics`.
     - `apply_snipstop_upsert(request: dict) -> dict`,
       `apply_snipstop_delete(request: dict) -> dict`,
       `apply_snipstop_move(request: dict) -> dict` — plan, enforce `expected_digest`
       (returning a structured conflict error carrying `path`, `expected`, `actual` —
       never silently overwriting!), execute
       `apply_text_atomically(&plan.write_path, &plan.after_text, Some(guard))?`, and
       **separately** run `run_chezmoi_apply(target)` when `plan.via_chezmoi`: if
       `run_chezmoi_apply` fails after the atomic source write succeeded, return `Ok`
       with `source_saved: true`, `written_digest`, `via_chezmoi: true`,
       `chezmoi_applied: false`, `apply_target`, and `apply_error: Some(detail)` so
       callers can show `"Source saved · apply failed"` with one-key retry!
     - `retry_snipstop_chezmoi_apply(target: str) -> dict` — calls
       `snipstop_core::config::run_chezmoi_apply` and returns `{applied: true}` or
       structured error.
     - `render_snipstop_entry_yaml(trigger: str, body: str, match_mode: str = "word", ...) -> list[str]`
       — wraps `snipstop_core::yaml_edit::render_snippet_entry_lines`.
     - `snipstop_lookup_trigger(request: dict) -> dict` — wraps
       `snipstop_core::lookup::lookup_trigger`.
   - Keep existing PyO3 functions (`compose_snippet_catalog`,
     `validate_snippet_trigger`, `apply_snippet_session_event`,
     `load_editor_snippet_catalog`, `editor_snippet_catalog_wire_schema_version`) intact
     and registered.

#### Verification

- Add Rust unit tests in `crates/sase_core/src/snipstop_bridge.rs` (or sibling
  `tests.rs`) and PyO3 round-trip tests in
  `crates/sase_core_py/src/editor_completion/tests/snippets.rs` covering:
  - `${1:default}` rich stop offsets & selection lengths (`plan_rich`, `expand_rich`,
    `advance`, `retreat`, `apply_edit`, nested sessions);
  - `MatchMode::Suffix` (`--` → `—`) validation and composition;
  - `load_snipstop_catalog` Capture-eligibility flags (`Capture ✓ · N fields`, multiline
    omission, `scopes.sase`, `#{project}` required vars);
  - `plan_snipstop_*` and `apply_snipstop_*` upsert, cross-scope move with caller
    rewriting, delete with inbound-caller guard, stale-digest conflict rejection, and
    partial chezmoi-apply failure returning
    `source_saved: true, chezmoi_applied: false`;
  - symlinked `TMPDIR` path safety (macOS parity per `sase-core/AGENTS.md`).
- Run `just fmt` and `sase tool run check` in `sase-core` until 100% green.
- Commit `gh:sase-org/sase-core` via `/sase_final` and close this phase bead.

---

### Phase 2 — Cut Over Rust Loaders and `sase-macro-lsp` onto `snipstop-core` (`core-loaders-lsp`)

**Size:** `medium` · **`depends_on: [core-engine]`** · **Writable repo:**
`gh:sase-org/sase-core`

#### Scope & Implementation

1. **Rewire `sase_core::macro_catalog` snippet loading exclusively onto
   `snipstop-core`:**
   - In `crates/sase_core/src/macro_catalog/loader_sources.rs` and `entries.rs`:
     - Replace `CatalogLoader::load_user_snippets` (which currently reads `ace.snippets`
       from `sase.yml` / `sase_*.yml` / `sase/sase.yml`) with a `snipstop-core` loader
       calling `snipstop_core::config::LoadedCatalog::load` with `scope: Some("sase")`.
     - **Opt-in project `.snipstop.yml` policy (security boundary):** pass `project_dir`
       ONLY when an explicit project workspace is resolved (via `request.project`
       matching `known_workspaces`, or `root_dir` matching a known workspace or explicit
       SASE project root containing `.sase` / `sase/sase.yml`) AND
       `<project_dir>/.snipstop.yml` exists directly at that root. Never walk parent or
       untrusted arbitrary working directories.
     - **Exclusive catalog authority:** never read or merge `ace.snippets` from
       `sase.yml`, overlays, defaults, or plugins.
     - Keep read-only `macros:` `snippet:` projection (`snippet: true` or
       `snippet: <trigger>`, e.g., `prs/compare → prs`) as the base layer; overlay
       `snipstop-core` definitions (`snippets` + `scopes.sase` + opt-in project
       `.snipstop.yml`) on top so Snipstop definitions win on trigger collisions;
       compose the combined catalog through `snipstop_core::catalog::compose_catalog`
       respecting `config.settings.capitalize_aliases`, per-entry `capitalize`, and
       `MatchMode::Suffix` (`--` → `—`).
     - Add additive backward-compatible `#[serde(default)]` fields on wire types in
       `crates/sase_core/src/host_bridge.rs`:
       - `EditorSnippetCatalogResponseWire.revision: Option<String>` (SHA-256 combining
         `LoadedCatalog::revision_digest` and the macro overlay digest)
       - `EditorSnippetEntryWire.match_mode: String` (default `"word"`, or `"suffix"`)
       - `EditorSnippetEntryWire.scope: Option<String>` (`"global"`, `"sase"`, or `None`
         for macro)
     - Populate `source_path_display` with the resolved Snipstop file display path
       (never `"ace.snippets"`).

2. **Support `MatchMode::Suffix` (`--` → `—`) in editor completion:**
   - Update `crates/sase_core/src/editor/token.rs`,
     `crates/sase_core/src/editor/completion/trigger_context.rs`, and
     `crates/sase_core/src/editor/completion/assist_candidates.rs`:
     - Keep `is_snippet_trigger_token` recognizing word tokens (`[A-Za-z0-9_]+`) AND
       recognize punctuation-suffix endings (e.g., tokens ending in non-alphanumeric
       punctuation such as `--` or `word--`) as `CompletionContextKind::SnippetTrigger`
       without stealing higher-priority macro (`#`), directive (`%`), path (`/`),
       placeholder (`<`), or `+project` contexts.
     - In `build_snippet_completion_candidates`:
       - For `match_mode == "word"`, preserve case-insensitive prefix matching over the
         full token range.
       - For `match_mode == "suffix"`, match when `token.ends_with(&entry.trigger)` (or
         `entry.trigger.starts_with(token)` for standalone punctuation prefix) and set
         the candidate's `replacement` range to cover ONLY the trailing suffix bytes so
         completing `word--` replaces `--` with `—` (yielding `word—`) rather than
         deleting `word`.

3. **Eliminate LSP deletion resurrection in `sase_macro_lsp::catalog_cache`:**
   - In `crates/sase_macro_lsp/src/catalog_cache.rs`:
     - **Delete `merge_snippet_entries`!** Never union helper and Rust snippet rows
       across reloads.
     - Store
       `{ entries: Arc<Vec<EditorSnippetEntryWire>>, revision: Option<String>, refreshed_at: Instant }`
       in `CachedSnippetCatalog` keyed by `(context_key, revision)` (replacing any prior
       revision for that context atomically on refresh — including when the refreshed
       catalog has 0 entries so deleting the last snippet never leaves stale entries
       behind!).
     - When `prefer_rust_catalog` is enabled, treat the Rust
       `load_editor_snippet_catalog` response as the sole authoritative snapshot (do not
       union with helper rows); only invoke the helper bridge when `prefer_rust_catalog`
       is `false` (test bridges) or if the Rust loader returns an explicit error.
     - Add cheap config-change freshness detection (comparing current resolved Snipstop
       file stat/digest against the cached revision) so saving or deleting a trigger in
       `snippets.yml` reflects immediately on the next completion request rather than
       serving a deleted trigger for 30 seconds.

4. **Upgrade `sase_macro_lsp::lsp_convert` to `to_vscode_snippet_body`:**
   - In `crates/sase_macro_lsp/src/lsp_convert.rs`:
     - Replace the hand-rolled `sase_template_to_lsp_snippet` implementation with
       `snipstop_core::export::to_vscode_snippet_body` so braced `${1:default}`
       placeholders pass through intact instead of being escaped, escaped `\$1` stays
       literal, and non-placeholder `$foo` escapes cleanly to `\$foo`.
     - Update `first_tabstop_is_immediately_inside_angles` to also detect braced
       `${1:...}` / `${0:...}` immediately inside `<...>`.

#### Verification

- Update all snippet tests across `crates/sase_core` and `crates/sase_macro_lsp`
  (`macro_catalog/tests/snippets.rs`, `editor/completion/tests/assist_candidates.rs`,
  `host_bridge.rs`, `catalog_cache.rs`, `lsp_convert.rs`, `server/tests/snippets.rs`,
  `tests/integration/jsonrpc_*.rs`) to use Snipstop `snippets.yml` fixtures (setting
  `SNIPSTOP_CONFIG` in test envs where needed) and add dedicated regression tests
  proving:
  1. Deleting a trigger from `snippets.yml` removes it on reload in
     `sase_macro_lsp::catalog_cache` with zero ghost resurrection (even when emptying
     the catalog).
  2. `${1:default}` templates emit unescaped `${1:default}` in LSP `textEdit.newText`.
  3. Suffix `--` → `—` completes both standalone `--` and `word--` replacing only `--`.
  4. Legacy `ace.snippets` in `sase.yml` is ignored and never merged.
- Run `just fmt` and `sase tool run check` in `sase-core` until 100% green.
- Commit `gh:sase-org/sase-core` via `/sase_final` and record the landed 40-char
  `sase-core` SHA on this phase bead before closing.

---

### Phase 3 — Cut Over `sase` Python Catalog, Session, CLI, and `sase doctor` (`sase-catalog-cli-doctor`)

**Size:** `medium` · **`depends_on: [core-loaders-lsp]`** · **Writable repo:** `sase`

#### Scope & Implementation

1. **Ratchet `sase-core` pin and update `tools/validate_sase_core_rs`:**
   - Open `gh:sase-org/sase-core` (read-only for building wheel) and `sase` via
     `/sase_repo`; read `sase/AGENTS.md` and consult `sase`'s `cli_rules.md` and
     `lint_and_test.md` via `sase memory read` from inside the `sase` checkout.
   - Run `just ratchet-core-revision` in `sase` so `sase-core-revision.txt` pins Phase
     2's landed `sase-core` commit.
   - Install/rebuild the local venv against the opened `sase-core` checkout:
     `SASE_CORE_DIR="<sase-core-path>" just install-venv`.
   - Update `tools/validate_sase_core_rs`: add every new Phase 1 PyO3 binding to
     `REQUIRED_BINDINGS`, add `EXPECTED_SNIPSTOP_WIRE_SCHEMA_VERSION = 1`, and add a
     behavioral probe verifying `load_snipstop_catalog`, `plan_snipstop_upsert`, and
     rich `${1:default}` stop lengths in `apply_snippet_session_event`.

2. **Upgrade Python Rust facades & delete duplicate Python YAML parsers:**
   - Upgrade `src/sase/core/snippet_catalog_facade.py` with typed wrappers for
     `load_snipstop_catalog`, `validate_snippet_trigger_for_mode`,
     `resolve_snipstop_config_path`, `resolve_snipstop_write_target`,
     `snipstop_content_digest`, `plan_snipstop_{upsert,delete,move}`,
     `apply_snipstop_{upsert,delete,move}`, `retry_snipstop_chezmoi_apply`,
     `render_snipstop_entry_yaml`, and `snipstop_lookup_trigger`.
   - Upgrade `src/sase/core/snippet_session_facade.py`: add `length: int = 0` to
     `_SnippetStop`, expose `plan_rich_snippet_expansion` /
     `expand_rich_snippet_session`, and return `cursor_length: int | None` on
     `_SnippetSessionTransition` so TUI callers can select `${1:default}` text!
   - **Delete** `src/sase/macro/snippet_config_yaml.py` and
     `tests/macro/test_snippet_config_yaml.py`.
   - Remove all duplicate Python YAML snippet parsers/formatters
     (`existing_snippet_names` in `_prompt_bar_save_macro_snippets.py`, `ace.snippets`
     reads in `src/sase/macro/save_index.py` and `src/sase/macro/snippet_targets.py`,
     etc.), routing YAML inspection and rendering through the Rust facade.

3. **Rewire `src/sase/snippet/`, editor helper, watcher, and prompt-bar expansion:**
   - Update `src/sase/snippet/models.py`: extend `SnippetEntry`,
     `SnippetSourceContribution`, and `SnippetMutationOutcome` with `scope`
     (`"global" | "sase"`), `match_mode` (`"word" | "suffix"`),
     `capture_eligible: bool`, `capture_field_count: int`,
     `capture_omission_reason: str | None`, `source_digest: str`, `source_saved: bool`,
     `chezmoi_applied: bool`, `apply_error: str | None`, and `unified_diff: str`.
   - Add pure shared helpers (e.g., `src/sase/snippet/scope.py`):
     - `infer_default_snippet_scope(template: str, composed_template: str | None = None) -> Literal["global", "sase"]`:
       returns `"sase"` when the composed template contains `#{var}` tokens, SASE
       `%`/`#` directives (excluding resolved global `#[...]` snippet calls), or
       non-fence multiline bodies (`\n`); returns `"global"` otherwise.
     - `snippet_capability_badge(entry: SnippetEntry) -> str`: returns the exact
       plain-word labels required by the umbrella UX spec:
       - `"Macro · read only"` for macro-derived projections;
       - `"SASE only"` for `scope == "sase"`;
       - `"Global · Capture skips multiple lines"` for global multiline entries;
       - `"Capture ✓ · N fields"` (or `"Capture ✓ · 1 field"` / `"Capture ✓"` when
         `N == 0`) for Capture-eligible single-line globals.
   - Rewire `src/sase/snippet/catalog.py` (`load_snippet_catalog`) exclusively onto
     `load_snipstop_catalog` (`scope="sase"`, explicit opt-in project workspace only)
     overlaid on read-only `macros:` `snippet:` entries. Zero reading or merging of
     `ace.snippets`!
   - Rewire `src/sase/snippet/mutation.py` (`add_snippet`, `update_snippet`,
     `delete_snippet`, `move_snippet`, `upsert_snippet_at_path`) to accept
     `scope: Literal["global", "sase"] | None = None`, delegate planning/apply to Rust
     `snipstop-core` atomic YAML writers with SHA-256 `expected_digest` conflict
     checking (`SnippetConflictError` carrying `path`, `expected`, `actual`), and
     surface partial chezmoi-apply results without losing the saved digest.
   - Rewire `src/sase/macro/snippet_targets.py` to discover Snipstop targets
     (`~/.config/snipstop/snippets.yml` and explicit project `.snipstop.yml`), removing
     `ace.snippet_config_path` resolution.
   - Update `src/sase/integrations/_editor_helper_snippets.py` and
     `editor_helper_entries` to include `match_mode`, `scope`, and real Snipstop
     `source_path_display`.
   - Update `src/sase/ace/tui/prompt_catalog.py`,
     `src/sase/ace/tui/actions/_startup_watchers.py`, and
     `src/sase/ace/tui/actions/_state_init_late.py`:
     - Watch the parent directory of the resolved Snipstop config (`~/.config/snipstop/`
       or `$SNIPSTOP_CONFIG`'s parent) and any explicit project `.snipstop.yml` parent
       dir off the UI thread so atomic rename/create/delete reloads cleanly
       (`snippets.yml` and `.snipstop.yml` recognized in
       `prompt_source_change_touches_config`, `prompt_source_watch_paths`, and
       `_prompt_source_token`).
     - Remove cold-start `ace.snippets` / `ace.snippet_config_path` reads from
       `_state_init_late.py` (initialize `_user_snippets = {}` and drop
       `_snippet_config_path`).
   - Update `src/sase/ace/tui/widgets/_snippets.py`:
     - Support both `Word` and `MatchMode::Suffix` (`--` → `—`) expansion on `Tab`
       (checking word trigger first, then longest active suffix trigger ending at
       cursor).
     - Use `plan_rich_snippet_expansion` + `expand_rich_snippet_session` and select
       `[offset, offset + length]` via `TextArea.selection` whenever a tabstop has
       `length > 0` (`${1:default}`), both on initial expand and on `Tab`/`Shift-Tab`
       advance/retreat!

4. **Upgrade `sase snippet` CLI (`parser_snippet.py`, `snippet_handler.py`,
   `src/sase/snippet/cli_*.py`):**
   - Add `-s/--scope` (`global`, `sase`, options alphabetically sorted per
     `cli_rules.md`) to:
     - `sase snippet add` (defaults via `infer_default_snippet_scope` when omitted),
     - `sase snippet delete` (disambiguates scope when deleting),
     - `sase snippet list` (optional filter by `global` | `sase` | `macro`),
     - `sase snippet show` (displays Scope and plain-word capability badge in rich,
       markdown, and json output).
   - Update CLI descriptions and examples to reference `~/.config/snipstop/snippets.yml`
     (removing `ace.snippets` / `ace.snippet_config_path` prose).

5. **Retire `ace.snippets` / `ace.snippet_config_path` config keys & add `sase doctor`
   check:**
   - Remove `ace.snippets` and `ace.snippet_config_path` from
     `src/sase/default_config.yml` and `src/sase/config/sase.schema.json`.
   - Add `check_config_retired_ace_snippets` in
     `src/sase/doctor/checks_config_retired.py` (registered in
     `src/sase/doctor/checks_config.py` under `id="config.retired_ace_snippets"`):
     - Scans raw non-default config layers (`load_config_layers()`) for non-empty
       `ace.snippets` or non-empty `ace.snippet_config_path`.
     - Checks whether the resolved Snipstop config file (`snippets.yml`) exists.
     - If retired key(s) exist and `snippets.yml` is **absent**: returns `status="WARN"`
       with actionable migration hint (`snipstop migrate --from-sase --add-em-dash`)
       stating that `ace.snippets` is retired and no longer loaded.
     - If retired key(s) exist and `snippets.yml` is **present**: returns non-fatal
       `status="WARN"` noticing that legacy keys are ignored because Snipstop is
       authoritative (zero silent merging) and can be safely removed.
     - If neither retired key exists: returns `status="OK"`.
   - Perform minimal import/call-site wiring in existing TUI modals so no deleted
     `snippet_config_yaml` import breaks while Phase 4 delivers the full TUI UX.

#### Verification

- Update and add tests across `tests/snippet/`, `tests/main/test_snippet_cli_*.py`,
  `tests/test_snippet_mutation.py`, `tests/macro/test_snippet_targets.py`,
  `tests/ace/tui/widgets/test_*snippet*.py`, and
  `tests/doctor/test_checks_config_retired.py` (covering `--scope`, `${1:default}`
  selection, `--` suffix expansion, atomic parent-dir watcher reload, both
  `snippets.yml`-absent and `snippets.yml`-present doctor branches, and zero
  `ace.snippets` merging).
- Run `just fix` and `sase tool run check` in `sase` until 100% green.
- Commit `sase` via `/sase_final` and close this phase bead.

---

### Phase 4 — Add TUI Scope Toggle, Capability Badges, and Conflict/Retry UX (`sase-tui-ux`)

**Size:** `medium` · **`depends_on: [sase-catalog-cli-doctor]`** · **Writable repo:**
`sase`

#### Scope & Implementation

1. **Read `sase` TUI & ACE guidelines first:**
   - Open `sase` via `/sase_repo` and read `ace.md`, `tui.md`, `tui_perf.md`,
     `tui_screenshot.md`, and `lint_and_test.md` via `sase memory read` from inside the
     `sase` checkout. Keep all disk I/O off the Textual event loop!

2. **Upgrade `gT` Snippets Panel (`src/sase/ace/tui/modals/snippets_panel*.py`,
   `src/sase/ace/tui/snippets_panel_catalog.py`):**
   - **Capability badges & metadata (`snippets_panel_rendering.py`):**
     - Render plain-word capability badges (words as well as color) on rail/cards using
       `snippet_capability_badge`: `Capture ✓ · N fields` (or `Capture ✓`),
       `Global · Capture skips multiple lines`, `SASE only`, and `Macro · read only`.
     - Display resolved destination path (`~/.config/snipstop/snippets.yml` or explicit
       project `.snipstop.yml`) in details and preserve jump-to-source (`e` /
       open-source) on `Macro · read only` projections.
     - Update `_TABSTOP_RE` in `snippets_panel_rendering.py` to highlight braced
       `${1:default}` placeholders cleanly alongside `$1` and `${1}`.
   - **Focusable Scope toggle & smart default (`snippets_panel_add.py`):**
     - Add one focusable **Scope** toggle (`Global · shared with Capture` vs.
       `SASE only`) in `SnippetFormModal` (focusable via `Tab`/`Shift-Tab`, toggleable
       via `Space`/`Enter`/left-right or dedicated binding).
     - Wire smart Scope default via `infer_default_snippet_scope`: as the user edits the
       template body on Add, automatically update Scope (`SASE only` for `#{var}`, SASE
       directives, or non-fence multiline; `Global` otherwise) until the user explicitly
       toggles Scope — once explicitly chosen, always preserve the user's override!
     - Show resolved destination path and live capability badge preview inside the form.
       On Edit, changing Scope saves via `move_snippet` (rewriting inbound callers
       atomically via `snipstop-core`).
   - **Stale-digest conflict safety (`snippets_panel_actions.py`,
     `snippets_panel_write.py`):**
     - On `SnippetConflictError` (concurrent disk edit), **never** silently overwrite
       and **never** drop the user's work: retain the user's draft body, caret/cursor
       position, and chosen scope, and present a conflict dialog offering **Reload**
       (loads fresh disk content + digest) or **Review diff** (renders the unified diff
       between current disk content and the user's draft before deciding to reload or
       retry with the fresh digest).
   - **Partial `chezmoi apply` retry UX:**
     - When `outcome.source_saved` is `True` and `outcome.chezmoi_applied` is `False`
       (`settings.chezmoi: true` wrote the source file cleanly but targeted
       `chezmoi apply` failed), update the loaded digest so the user never hits a false
       conflict, display `"Source saved · apply failed"` with the error detail, and
       offer a one-key retry action invoking
       `retry_snipstop_chezmoi_apply(outcome.apply_target)` off the UI thread.

3. **Upgrade `gt` Snippet Pane Flow (`_prompt_bar_snippet_location*.py`,
   `_prompt_bar_snippet_pane.py`, `_prompt_bar_save_macro_snippets.py`,
   `snippet_name_modal.py`, `snippet_save_confirm_modal.py`, `_prompt_stack_targets.py`,
   `save_location_choices.py`, `_save_location_choice_format.py`):**
   - Replace `ace.snippets` destination copy/paths with Snipstop destinations
     (`~/.config/snipstop/snippets.yml` and explicit project `.snipstop.yml`).
   - Add one focusable **Scope** field (`Global · shared with Capture` vs. `SASE only`)
     with smart Scope default (preserving explicit user override) and live capability
     badge in `SnippetNameModal` and `SnippetSaveConfirmModal`, carrying `scope` and
     `source_digest` on `SnippetNameResult` / `SnippetPaneTarget` /
     `SnippetSaveConfirmState`.
   - Render `SnippetSaveConfirmModal` YAML preview via Rust
     `render_snipstop_entry_yaml`, enforce SHA-256 `expected_digest` on save, retain
     draft body, caret position, and scope on conflict with **Reload** and **Review
     diff**, and surface `"Source saved · apply failed"` with one-key retry.

4. **Upgrade `gX` Unified Save Modal (`unified_macro_save_modal.py`,
   `unified_macro_save_preview.py`, `unified_macro_save_support.py`,
   `_prompt_bar_save_macro.py`):**
   - Keep **macro** authoring 100% preserved and unchanged.
   - In **snippet** mode (`Ctrl+X`): target Snipstop destinations, add the focusable
     **Scope** toggle with smart Scope default (preserving explicit override) and live
     capability badge, render YAML preview via Rust `render_snipstop_entry_yaml`, and
     wire stale-digest conflict recovery (retaining body/caret/scope with Reload /
     Review diff) plus `"Source saved · apply failed"` one-key retry.

5. **Update `?` help popups & TUI PNG visual snapshots:**
   - Update `snippets_panel_help_modal.py` and relevant help-modal bindings per
     `sase/memory/ace.md` to document the Scope toggle and conflict/retry keys.
   - Add/update Textual pilot tests covering: Scope toggle + smart default + explicit
     override preservation across `gt`/`gT`/`gX`, all 4 capability badges, stale-digest
     conflict retention (body + caret + scope + Reload / Review diff),
     `"Source saved · apply failed"` one-key retry, and preserved macro authoring in
     `gX`.
   - Run targeted `just fix-tui-screenshots` on all affected visual snapshot suites
     (`tests/ace/tui/visual/test_ace_png_snapshots_snippet*.py`,
     `test_ace_png_snapshots_macro_save.py`,
     `test_ace_png_snapshots_save_location_picker.py`,
     `test_ace_png_snapshots_prompt_stack.py`), inspect
     `.pytest_cache/sase-visual/latest-report.json` and every golden diff per
     `sase/memory/lint_and_test.md`, and verify `--check` passes with exact pixel
     equality.

#### Verification

- Run `just fix` and `sase tool run check` in `sase` until 100% green.
- Confirm targeted `just fix-tui-screenshots --check -- ...` passes with zero drift.
- Commit `sase` (including inspected PNG goldens) via `/sase_final` and close this phase
  bead.

---

### Phase 5 — Update `sase` Docs, Cut Over `sase-nvim` Smoke Tests, and Prove Parity (`docs-nvim-parity`)

**Size:** `medium` · **`depends_on: [sase-tui-ux]`** · **Writable repos:** `sase`,
`gh:sase-org/sase-nvim`

#### Scope & Implementation

1. **Update all snippet documentation in `sase/docs/`:**
   - Open `sase`, `gh:sase-org/sase-nvim`, `gh:sase-org/sase-core` (read-only for LSP
     binary), and `snipstop` (read-only for contract/golden vectors) via `/sase_repo`.
     Read `sase`'s `docs_writing.md` via `sase memory read`.
   - Run `just fix` in `sase` to regenerate CLI reference
     (`docs/reference/cli/snippet.md`), config reference/tables
     (`docs/reference/config/tui.md`, `needs-description.md`), and
     `src/sase/footprint/catalog.jsonl`.
   - Update every hand-written snippet doc page in `sase/docs/` (preserving page
     locations — never moving pages between tabs — and leaving dated blog posts
     untouched):
     - `docs/reference/tui/snippets.md`
     - `docs/reference/tui/prompt-completion-panels.md`
     - `docs/reference/config/ace-prompts.md` (document retirement of `ace.snippets` and
       `ace.snippet_config_path` and point to `~/.config/snipstop/snippets.yml` +
       `sase doctor`)
     - `docs/reference/config/ace-behavior.md`
     - `docs/reference/macros/fields.md`
     - `docs/reference/macros/cli-and-editor.md`
     - `docs/reference/integrations/editor.md`
     - `docs/contribute/integration-apis.md`
     - `docs/guides/setup-completion-editor.md`
     - Sweep `rg "ace\.snippets|snippet_config_path" docs/` to verify every remaining
       reference is either a retirement note or a redirect stub, never an active
       authoring instruction.
   - Keep strictly synthetic triggers (`demo`, `greet`, `todo`, `a__b`) in all docs. Run
     `just fix`, `just docs-check`, and `sase tool run check` in `sase`.

2. **Cut over `gh:sase-org/sase-nvim` README & headless LSP smoke tests:**
   - Update `README.md`: replace `ace.snippets` authoring instructions and smoke check
     steps with `~/.config/snipstop/snippets.yml` / `.snipstop.yml`, document
     `${1:default}` braced placeholder expansion and `--` suffix completion, and retain
     read-only macro `snippet: true` / `snippet: <trigger>` overlay docs.
   - Update `tests/lsp_snippet_smoke.lua` and `tests/lsp_placeholder_smoke.lua`:
     - Seed an isolated temporary Snipstop config via
       `vim.env.SNIPSTOP_CONFIG = root .. "/snippets.yml"` (YAML 1.2 `version: 1`,
       `snippets:`, `scopes: { sase: ... }`) instead of `ace.snippets` in
       `sase/sase.yml`.
     - Verify in `tests/lsp_snippet_smoke.lua`:
       1. Word trigger completion (`user_smoke` → `"User $1 done$0"`).
       2. Braced default placeholder completion (`greet_smoke` → `"Hello, ${1:team}!$0"`
          unescaped in `textEdit.newText`).
       3. Suffix trigger completion (`--` → `"—"`).
       4. Macro `snippet: true` overlay (`xp_smoke` → `"Macro body$0"`,
          `detail == "macro"`).
       5. Legacy `ace.snippets` left in `root/sase/sase.yml` is NOT returned.
     - Verify in `tests/lsp_placeholder_smoke.lua`:
       1. `nvim_placeholder_probe: '`<$1>`$0'` seeded in `SNIPSTOP_CONFIG` triggers
          `editor.action.triggerSuggest` on acceptance.
   - Run the headless Neovim smoke suite pointed at the freshly built `sase-macro-lsp`
     (`SASE_MACRO_LSP_CMD`) and `sase/.venv/bin/sase`
     (`SASE_MOBILE_HELPER_BRIDGE_COMMAND`):
     - `nvim --headless -u NONE -c 'luafile tests/lsp_snippet_smoke.lua' -c 'qa'`
     - `nvim --headless -u NONE -c 'luafile tests/lsp_placeholder_smoke.lua' -c 'qa'`
     - Plus existing `tests/lsp_config.lua` and other relevant Lua tests.

3. **Execute cross-repo parity & cleanliness proof:**
   - Assert zero legacy snippet engine artifacts remain across all three repos
     (`snippet_config_yaml.py` deleted, zero `ace.snippets` runtime loading, zero
     dual-engine flags).
   - Run an isolated temp-dir parity script proving byte-for-byte identical composed
     expansions and counts across `snipstop-core`, `sase-core`
     (`load_editor_snippet_catalog`), and `sase` (`load_snippet_catalog` +
     `editor_helper_entries`) on:
     1. A comprehensive synthetic fixture covering `snippets`, `scopes.sase`, opt-in
        `.snipstop.yml`, capitalized aliases, `#[...]` composition, `#{project}`,
        `${1:default}`, `--` suffix, and a read-only parameterized macro projection.
     2. An isolated read-only temp-dir dry run against the migrated catalog (matching
        `CONTRACT MANIFEST`: `260` static SASE spellings + `1` read-only macro
        projection = `261` effective SASE spellings, `0` diagnostics) — recording
        **counts and SHA-256 prefixes ONLY** (never any trigger name or body!).
   - Append a structured note on this phase bead with the verified 40-char `HEAD` SHAs
     of `sase-core`, `sase`, and `sase-nvim` (after/alongside commit), the parity counts
     and SHA-256 prefixes, and verification summary for the Land Agent.
   - Commit `sase` and `gh:sase-org/sase-nvim` via `/sase_final` and close this phase
     bead.

---

## Land Agent

After all 5 phases (`core-engine`, `core-loaders-lsp`, `sase-catalog-cli-doctor`,
`sase-tui-ux`, `docs-nvim-parity`) are `CLOSED` (`done`):

1. **Verify landed state & repo fence:**
   - Open `gh:sase-org/sase-core`, `sase`, and `gh:sase-org/sase-nvim` read-only via
     `/sase_repo` and record each repository's exact landed 40-char `HEAD` SHA on
     `origin/master` / `origin/main`.
   - Confirm zero Build-Track mutations landed in `chezmoi`, zero global installs ran,
     and zero `sase/memory/` files were edited.
2. **Forward follow-ups to `dev-q.3` (do NOT create standalone task beads):**
   - Collect every `PROPOSED FOLLOW-UP:` note across the 5 child phase beads and record
     each one on `dev-q.3` via `sase bead note dev-q.3 'PROPOSED FOLLOW-UP: ...'` so the
     umbrella `dev-q` land agent triages them centrally.
3. **Post `ROLLOUT MANIFEST · sase-cutover` on `dev-q.3`:** Post the exact contract
   block required by `plan:202612/snipstop_migration_umbrella.md` via
   `sase bead note dev-q.3`:
   ```text
   ROLLOUT MANIFEST · sase-cutover
   landed:             sase-core@<40-char SHA>, sase@<40-char SHA>, sase-nvim@<40-char SHA>
   digests:            golden_vectors=sha256:53274ffaad6297a3, sase_parity=<count> (sha256:<prefix>)
   patch_artifact:     none
   install_steps:      athena -> apollo -> mac (best-effort): non-interactive SASE + sase-core + sase-macro-lsp + sase-nvim upgrade at landed SHAs with SASE_GLOBAL_INSTALL_BYPASS
   activation_steps:   reconcile sase.yml ace.snippets digest against SEED MANIFEST; after athena & apollo pass parity, remove ace.snippets, ace.snippet_config_path, and the 5 promoted prose macros from chezmoi/home/dot_config/sase/sase.yml immediately per mac_offline_policy=retire_now, run chezmoi just check, commit, and run chezmoi update -a --force
   live_checks:        sase core health (ok); sase doctor -C config.retired_ace_snippets (OK after retirement, non-fatal WARN before); sase snippet list -f json count/digest parity match (zero diagnostics)
   rollback:           reinstall previous sase/sase-core/sase-nvim revisions and restore sase.yml from git if retirement already committed; snippets.yml remains intact and non-destructive
   ```
4. **Close the child epic bead and close `dev-q.3`** with a concise verification note
   citing all three landed SHAs and `ROLLOUT MANIFEST · sase-cutover`. Do **not** close
   parent umbrella epic `dev-q`.

---

## Out of Scope

- Live `chezmoi` commits, retiring `ace.snippets` in `home/dot_config/sase/sase.yml`, or
  global host installs (`rollout-seed` and `rollout-sase` own those behind human
  `/sase_gate` turns).
- `bob-mac-capture` Swift/AppKit work (`dev-q.4`), `snipstop` VS Code exporter upgrades
  or Neovim `LuaSnip` cutover (`dev-q.5`), and public research links (`dev-q.6`).
- Any legacy `ace.snippets` runtime importer or dual-engine feature flag
  (`decisions:rust-core-required`).
- Any `sase/memory/` edits (Rule 3).
