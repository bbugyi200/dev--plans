---
tier: epic
title: Fix remaining sase-core and sase cutover defects for dev-q.3.1
goal: Fix composed capture_field_count, LSP single-visit repeated-stop parity, and
  deletion freshness in sase-core, then ratchet sase-core-revision.txt in sase, verify
  or register snippet.apply_retry in the ACE proc-producer inventory, wire gX stale-digest
  and gt conflict-reload digest refresh, update prompt-completion-panels.md, and prove
  3-layer parity and headless sase-nvim smoke tests so dev-q.3.1 can land with exact
  committed SHAs.
parent_bead: dev-q.3.1
phases:
- id: core-fixes
  title: Fix sase-core capture_field_count, LSP single-visit parity, and deletion
    freshness
  size: small
  depends_on: []
  description: 'core-fixes: fix snipstop_bridge.rs composed capture_field_count and
    SNIPSTOP_WIRE_SCHEMA_VERSION, add single-visit repeated-stop normalization with
    numeric-repeat bracing and braced_tabstop_span boundary check in lsp_convert.rs
    while keeping snipstop-core pinned at 021c9fcc, replace catalog_cache.rs mtime-only
    freshness with a deletion-safe stat snapshot, and pass sase tool run check.'
- id: sase-fixes-parity
  title: Ratchet sase-core, fix sase TUI/proc/doc gaps, and prove parity
  size: small
  depends_on:
  - core-fixes
  description: 'sase-fixes-parity: ratchet sase-core-revision.txt to Phase 1 landed
    sase-core SHA, verify or register snippet.apply_retry in _proc_producer_sites_actions.py
    and inventory tests, wire gX source_digest conflict guard and gt conflict-reload
    digest refresh, preserve unguarded_variable diagnostics and existing sase scope
    in SnippetNameModal, update docs/reference/tui/prompt-completion-panels.md, pass
    sase tool run check and docs-check, and prove 3-layer parity plus headless sase-nvim
    smoke tests.'
proposed_by: bbugyi200.athena.dev-q.3.1.land
proposed_with: agy/gemini-4-neon-xhigh
create_time: 2026-12-19 00:42:53
status: done
bead_id: dev-q.3.1.6
---

- **PROMPT:** [prompts/202612/sase_cutover_land_fixes.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/sase_cutover_land_fixes.md)
- **PARENT:** [202612/sase_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md)
- **BEAD:** [dev-q.3.1.6](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-q/dev-q.3.1.6.md)

# Fix Remaining `sase-core` and `sase` Cutover Defects for `dev-q.3.1`

Repair child epic authored during the landing audit of **`dev-q.3.1`**
(`plan:202612/sase_cutover.md`, parent phase **`dev-q.3`**, umbrella epic **`dev-q`**).

All five original phases of `dev-q.3.1` landed, but source audit and incoming
integration notes (`dev-q.3.1` Notes #1, #2, and #3) uncovered concrete remaining
defects in `gh:sase-org/sase-core` and `sase`. Splitting these into two sequential
`small` phases is required because `sase/sase-core-revision.txt` must pin Phase 1's
actual committed 40-char `sase-core` `origin/master` SHA before Phase 2 verifies `sase`,
re-runs 3-layer parity, and re-runs the headless `sase-nvim` LSP smoke suite.

```mermaid
flowchart LR
  P1["1. core-fixes · S<br/>sase-core"] --> P2["2. sase-fixes-parity · S<br/>sase + parity + nvim smoke"]
  P2 --> LAND["Child Land → Resume dev-q.3.1 → Close dev-q.3"]
```

---

## Inherited Constraints & Decisions

- **Umbrella `dev-q` decisions (final — do not re-ask):** `child_plans = auto`,
  `sase_core_dep = auto_git_or_crates` (pinned `snipstop-core` at
  `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5`), `mac_offline_policy = retire_now`.
- **Governing `sase` decisions:** `decisions:rust-core-required`,
  `decisions:guarded-recipes` (run `sase tool run check`, never bare `just check`),
  `decisions:check-full-is-explicit` (never run `just check-full`),
  `decisions:global-install-is-human-only` (stay inert).
- **Repo fence:**
  - Phase 1 writable repo: **`gh:sase-org/sase-core`** ONLY.
  - Phase 2 writable repo: **`sase`** ONLY (open `gh:sase-org/sase-core`,
    `gh:sase-org/sase-nvim`, `snipstop`, and `chezmoi` read-only via `/sase_repo` only
    as needed for wheel builds, headless smoke tests, and isolated dry-run parity).
  - Never mutate `chezmoi`, never mutate `sase/memory/` in any repo, never run global
    installs, and never create standalone beads in external project stores.
- **Public hygiene:** Use strictly synthetic triggers (`demo`, `greet`, `todo`, `sub`,
  `__snipstop_probe`) in code, tests, docs, commits, and notes. Report only counts,
  commit SHAs, and SHA-256 prefixes from any read-only migrated-catalog dry run — never
  personal trigger names, bodies, or private vault paths.

---

## Phases

### Phase 1 — Fix `sase-core` `capture_field_count`, LSP Single-Visit Parity, and Deletion Freshness (`core-fixes`)

**Size:** `small` · **`depends_on: []`** · **Writable repo:** `gh:sase-org/sase-core`

Open `gh:sase-org/sase-core` via `/sase_repo` and read its `AGENTS.md`. Keep
`snipstop-core` strictly pinned to `CONTRACT MANIFEST` revision
`021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5` (do **not** change `Cargo.toml` pin,
`version` fields, or `CHANGELOG.md`).

1. **Fix composed `capture_field_count` and wire schema version in
   `crates/sase_core/src/snipstop_bridge.rs`:**
   - Around line 310 in `catalog_response`, change:
     ```rust
     let rich = plan_rich_snippet_expansion(
         &definition.template,
         "",
         true,
         OffsetEncoding::Scalar,
     );
     ```
     to plan against `&composed_template` with `normalize_indent = false` (matching
     `snipstop_core::export::export_json`), so a global single-line snippet that calls
     another snippet via `#[sub]` reports the exact same positive tabstop count as Bob
     Mac Capture (`Capture ✓ · N fields`).
   - Around line 365, set `schema_version: SNIPSTOP_WIRE_SCHEMA_VERSION` instead of
     `config::CONFIG_SCHEMA_VERSION`.
   - Add a unit test in `snipstop_bridge.rs` proving `sub: "Hi $1"` +
     `greet: "#[sub] $2$0"` yields `capture_eligible == true` and
     `capture_field_count == 2`.

2. **Deliver LSP single-visit repeated-stop parity and fix `braced_tabstop_span` in
   `crates/sase_macro_lsp/src/lsp_convert.rs` (addresses `dev-q.3.1` Note #1):**
   - Because `sase-core` pins `snipstop-core` at `021c9fcc` (whose
     `to_vscode_snippet_body` still emits linked mirrors for repeated stops), update
     `sase_template_to_lsp_snippet(template: &str) -> String` so repeated `$N` and
     `${N:default}` placeholders normalize to single-visit matching Snipstop's rich
     planner (`plan_rich_snippet_expansion`) and `dev-q.5.1`'s upgraded VS Code
     exporter:
     - First occurrence of stop index `N` stays an LSP tabstop (`$N` or `${N:default}`),
       and later occurrences of the same index become escaped literal text (empty for
       bare `$N`, escaped default text for `${N:default}`).
     - When a bare `$N` tabstop is immediately followed in the emitted output by an
       ASCII digit produced from a flattened repeat (or literal digit after an omitted
       repeat), brace the preceding bare tabstop (`${N}`) so LSP clients / LuaSnip do
       not absorb the digit into the tabstop number (e.g., `$1${1:2} $2!` ->
       `${1}2 $2!`, `$1$1${1:2026}` -> `${1}2026`, `$0${0:5}` -> `${0}5`, `$1${1:}5` ->
       `${1}5`, `${1:first} / ${1:second} / $1` -> `${1:first} / second / `,
       `$1 and ${1:$5\}}` -> `$1 and \$5\}`).
     - Keep `\$` escaped literals, non-placeholder `$foo` -> `\$foo`, and single-use
       `${1:default}` untouched.
   - Fix `braced_tabstop_span` (lines 953–962) so `"${1"` / `"${0"` only matches when
     the byte immediately after `"${1"` / `"${0"` is `':'` or `'}'` (preventing
     `<${10:foo}>` from falsely matching as `$1` and attaching
     `editor.action.triggerSuggest`).
   - Add unit tests in `lsp_convert.rs` covering all repeated-stop / numeric-repeat
     cases above (verifying agreement with `plan_rich_snippet_expansion`) and
     `<${10:foo}>` not retriggering suggest.

3. **Fix deletion/stat freshness in `crates/sase_macro_lsp/src/catalog_cache.rs`:**
   - Currently `snipstop_config_changed_since` returns `false` when
     `std::fs::metadata(&path)` fails (so deleting `snippets.yml` leaves cached triggers
     stale for the 30-second TTL) and `CachedSnippetCatalog.revision` is dead code
     (`#[allow(dead_code)]`).
   - Capture a cheap `SnipstopFileSignature` snapshot (`path`, `exists`, `len`, `mtime`,
     and `ino` on Unix) of the resolved Snipstop config (and optional project
     `.snipstop.yml` when `root_dir` resolves one) inside `CachedSnippetCatalog` when
     storing Rust-loaded snippets, and compare the live stat signature in
     `snippets_stale_or_missing` (comparing `exists`, `len`, `mtime`, `ino`). Keep the
     check cheap (single `fs::metadata` per tracked file, zero YAML parsing on the
     freshness check).
   - Add a regression test in `catalog_cache.rs` proving that deleting `snippets.yml`
     immediately makes `snippets_stale_or_missing` return `true` and a subsequent
     refresh returns 0 Snipstop entries without waiting 30 seconds.

#### Verification

- Run `just fmt` and `sase tool run check` in `gh:sase-org/sase-core` until 100% green.
- Commit `gh:sase-org/sase-core` via `/sase_final` with a Conventional Commit message
  and close this phase bead, noting the exact verification summary.

---

### Phase 2 — Ratchet `sase-core`, Fix `sase` TUI/Proc/Doc Gaps, and Prove Parity (`sase-fixes-parity`)

**Size:** `small` · **`depends_on: [core-fixes]`** · **Writable repo:** `sase`

Open `sase` (writable) and `gh:sase-org/sase-core`, `gh:sase-org/sase-nvim`, `snipstop`,
and `chezmoi` (all read-only) via `/sase_repo`. Read `sase/AGENTS.md` and read `sase`'s
`ace.md`, `docs_writing.md`, `lint_and_test.md`, and `tui.md` via `sase memory read`
from inside the `sase` checkout.

1. **Ratchet `sase-core-revision.txt` and build local `.venv`:**
   - Verify `gh:sase-org/sase-core` `origin/master` contains Phase 1's landed commit,
     then run `just ratchet-core-revision` in `sase` so `sase-core-revision.txt` pins
     Phase 1's exact 40-char SHA.
   - Rebuild the `sase` venv against the opened `sase-core` checkout:
     `SASE_CORE_DIR="<printed-sase-core-path>" just install-venv`.

2. **Verify or register `snippet.apply_retry` in the ACE proc-producer inventory
   (addresses `dev-q.3.1` Note #2 and coordinates with `sase-1zz.6.4.1` Note #3):**
   - Check `src/sase/ace/tui/_proc_producer_sites_actions.py` and
     `tests/ace/tui/test_proc_producer_inventory.py` on current `sase` `origin/master`.
   - Note #3 on `dev-q.3.1` indicates `sase-1zz.6.4.1` may already have landed the
     `snippet.apply_retry` registration to unblock Master Gate. If it is already present
     on `origin/master`, verify its fields accurately describe
     `SnippetsPanelActionsMixin._submit_apply_retry` (`session_worker`,
     `"snippet-apply-retry"`, `"ui_only"`, dedup/exclusive scope
     `snippet-apply-retry:{apply_target}`, `result_kind`), ensure
     `tests/ace/tui/modals/test_snippets_panel_actions.py` also asserts it, and keep all
     AST/inventory/gear-lane tests green.
   - If it is **not** yet present on `origin/master`, register `snippet.apply_retry`
     directly next to `snippet.write` in
     `src/sase/ace/tui/_proc_producer_sites_actions.py`, update
     `tests/ace/tui/test_proc_producer_inventory.py` (assertion +
     `len(PRODUCTION_PRODUCERS)` count), and update
     `tests/ace/tui/modals/test_snippets_panel_actions.py`.

3. **Wire `gX` stale-digest conflict guard (`UnifiedMacroSaveModal`):**
   - In `src/sase/ace/tui/modals/unified_macro_save_support.py`:
     - Add `source_digest: str = ""` (defaulting to `""` for backward compatibility) to
       `UnifiedSaveLocation` and `UnifiedMacroSaveResult`.
     - Populate `source_digest` off-thread in `load_unified_snippet_locations` and
       `ensure_unified_snippet_target_location` using `snipstop_content_digest` on the
       target path's bytes (empty string if the file does not yet exist).
   - In `src/sase/ace/tui/modals/unified_macro_save_modal.py`, pass
     `source_digest=row.source_digest` into `UnifiedMacroSaveResult` when
     `self._mode == "snippet"`.
   - In `src/sase/ace/tui/actions/agent_workflow/_prompt_bar_save_macro_snippets.py`,
     pass `expected_digest=target.source_digest or None` in `_write_snippet_target`.
   - Add a Textual pilot/action test proving a concurrent disk edit while `gX` is open
     raises `SnippetConflictError` and opens `SnippetConflictModal` (retaining body and
     scope) instead of silently overwriting.

4. **Fix `gt` conflict `Reload` digest refresh:**
   - In `src/sase/ace/tui/actions/agent_workflow/_prompt_bar_save_macro_snippets.py`:
     - Pass an optional `on_digest_refreshed: Callable[[str], None] | None = None` (or
       the pane `snapshot`) from `_save_confirmed_snippet_pane` into `save_snippet` and
       `_recover_snippet_conflict`.
     - When `choice == "reload"` in `_recover_snippet_conflict`, refresh the target
       pane's `source_digest` and `loaded_fingerprint` (via
       `snapshot.bar.refresh_snippet_target_disk_state(...)` after reading the fresh
       `SourceFingerprint` off-thread) before notifying
       `"Kept draft for '<trigger>' · digest refreshed"`, so a subsequent save uses the
       refreshed digest instead of hitting the same conflict again.
   - Add a regression test in `tests/ace/tui/actions/test_prompt_save_snippet_pane.py`
     proving `r` (`Reload`) in `SnippetConflictModal` refreshes
     `snippet_target.source_digest` and allows the next save to succeed.

5. **Fix remaining catalog, modal, and doc gaps:**
   - In `src/sase/snippet/catalog.py` (`_compose_hybrid_catalog`), copy
     `unguarded_variable` diagnostics from `snipstop.diagnostics` alongside
     `scope_violation`.
   - In `src/sase/ace/tui/modals/snippet_name_modal.py`, when the typed trigger matches
     an existing catalog entry whose `scope == "sase"` (and the user has not explicitly
     overridden Scope), preserve `"sase"` as the default Scope instead of resetting a
     single-line `scopes.sase` entry to `"global"`. Add a unit test in
     `tests/ace/tui/modals/test_snippet_name_modal.py`.
   - Update `docs/reference/tui/prompt-completion-panels.md` (`## Snippets panel`
     section, missed in `d16f517c08`) to document `${1:default}` braced defaults, the
     focusable Scope toggle, plain-word capability badges, stale-digest **Reload** /
     **Review diff** recovery, and `"Source saved · apply failed"` one-key retry.

6. **Run full verification, 3-layer parity proof, and headless `sase-nvim` smoke
   tests:**
   - Run `just fix`, `just docs-check`, and `sase tool run check` in `sase` until 100%
     green (with `env -u GIT_EDITOR` if needed for unrelated rebase tests; confirm
     `tests/ace/tui/test_proc_producer_inventory.py`,
     `tests/ace/tui/test_proc_gear_lanes.py`, and all snippet/TUI/doctor tests pass).
   - Run an isolated read-only 3-layer parity script comparing `snipstop-core`,
     `sase-core::load_editor_snippet_catalog`, and `sase::load_snippet_catalog` +
     `editor_helper_entries` on:
     1. A synthetic fixture covering `snippets`, `scopes.sase`, opt-in `.snipstop.yml`,
        composed `#[sub]` field counts, capitalized aliases, `${1:default}`, `--`
        suffix, and a read-only macro projection — asserting byte-for-byte identical
        spellings, templates, and `capture_field_count` across all layers.
     2. An isolated temp-dir dry run against the seeded Snipstop catalog from read-only
        `chezmoi/home/dot_config/snipstop/snippets.yml` (plus synthetic `prs` macro
        overlay if applicable) — recording ONLY exact spelling count and SHA-256 prefix
        (never any trigger name or body!).
   - Build `sase_macro_lsp` from the opened `gh:sase-org/sase-core` checkout and run the
     headless `gh:sase-org/sase-nvim` smoke tests (`tests/lsp_snippet_smoke.lua`,
     `tests/lsp_placeholder_smoke.lua`, `tests/lsp_config.lua`) against it +
     `sase/.venv/bin/sase`.
   - Record the verified Phase 1 `sase-core` 40-char SHA, parity spelling count +
     SHA-256 prefix, `sase tool run check` ToolRun ID, and headless Neovim smoke result
     on this phase bead before committing `sase` via `/sase_final` and closing.

---

## Land Agent

When both phases (`core-fixes` and `sase-fixes-parity`) are `CLOSED` (`done`), this
child epic's land agent resumes the interrupted landing of `parent_bead: dev-q.3.1`:

1. Verify all three repos (`gh:sase-org/sase-core`, `sase`, `gh:sase-org/sase-nvim`) on
   `origin/master` and record their exact already-landed 40-char `HEAD` SHAs (confirming
   `sase/sase-core-revision.txt` matches `sase-core`'s landed SHA, `snippet.apply_retry`
   is covered on `sase` master, zero `sase/memory/` edits, zero `chezmoi` Build-Track
   commits, clean public hygiene, and zero `--epic-symbol` rows).
2. Post the finalized **`ROLLOUT MANIFEST · sase-cutover`** block on **`dev-q.3`**
   (matching the exact contract in `plan:202612/sase_cutover.md` and
   `plan:202612/snipstop_migration_umbrella.md`, with all three landed 40-char SHAs and
   verified parity spelling count + SHA-256 prefix). Note that all 5 surviving non-epic
   follow-ups from `dev-q.3.1` were already forwarded to `dev-q.3` during the initial
   landing audit (triage any new follow-ups from this repair epic the same way).
3. Close this child repair epic, then per the parent-plan landing procedure: verify
   `dev-q.3.1` is complete, check `sase bead epic-symbols dev-q.3.1`, close `dev-q.3.1`
   (including confirmation that `dev-q.3.1` Note #2 is covered on `sase` master), set
   `status: done` in `plan:202612/sase_cutover.md`, and close parent phase **`dev-q.3`**
   (leaving umbrella epic **`dev-q`** open for its remaining phases and land agent).
