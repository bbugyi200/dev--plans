---
tier: epic
title: Upgrade Snipstop VS Code Export and Prepare Neovim LuaSnip Cutover
goal: bbugyi200/snipstop exports scoped, suffix-safe, single-visit VS Code snippets
  atomically, and an immutable git format-patch artifact proven in headless Neovim
  cuts LuaSnip over to snippets.yml, retires the 5 legacy chezmoi SASE mirror shims,
  and hands ROLLOUT MANIFEST · neovim-cutover to dev-q.9 without mutating live chezmoi
  or host installs.
phases:
- id: vscode-exporter
  title: Upgrade snipstop VS Code exporter and atomic --output
  size: medium
  depends_on: []
  description: 'vscode-exporter: extend VsCodeSnippet, VsCodeExportOptions, to_vscode_snippet_body,
    and snipstop export --format vscode in bbugyi200/snipstop with --vscode-scope,
    --exclude, default MatchMode::Suffix omission (+ --include-suffix opt-in), single-visit
    repeated placeholder normalization, atomic --output via write_text_atomic, tests,
    and regenerated CLI docs; pass just check and commit snipstop.'
- id: chezmoi-cutover
  title: Prepare scratch chezmoi LuaSnip cutover and 5-shim cleanup patch
  size: medium
  expect_commit: false
  depends_on:
  - vscode-exporter
  description: 'chezmoi-cutover: verify and export the chezmoi LuaSnip cutover and
    5-shim deletion inside a disposable scratch clone (no repo commit on the Build
    Track), adding config.snipstop load_standalone + debounced async regeneration
    + ghost-free reload + sase-macro-lsp cmp_entry_filter, run_onchange_after_export_snipstop_nvim.sh.tmpl,
    _snip_utils.lua pruning, .chezmoiremove updates, and busted/bashunit tests; pass
    chezmoi just check and register the verified git format-patch artifact.'
- id: headless-proof
  title: Run headless Neovim + sase-macro-lsp proof and finalize patch
  size: small
  expect_commit: false
  depends_on:
  - chezmoi-cutover
  description: 'headless-proof: verification-only phase (no repo commit) that applies
    the registered chezmoi patch with git am --3way in a fresh disposable clone and
    isolated $HOME, reruns chezmoi just check, and proves scoped loading, zero code-filetype
    leakage, multi-generation atomic reload + empty {} clearing without duplicates
    or ghosts, cb/cbb visual wrap + -- (---/---), missing-binary safety, sase-macro-lsp
    non-duplication, and 5-shim removal via chezmoi apply; refines and supersedes
    the patch artifact only if proof uncovers a gap.'
proposed_by: bbugyi200.athena.dev-q.5
proposed_with: agy/gemini-4-neon-xhigh
parent_bead: dev-q.5
create_time: 2026-12-18 11:35:14
status: done
bead_id: dev-q.5.1
---

- **PROMPT:** [prompts/202612/neovim_cutover.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/neovim_cutover.md)
- **PARENT:** [202612/snipstop_migration_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)
- **BEAD:** [dev-q.5.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-q/dev-q.5.1.md)

# Upgrade Snipstop VS Code Export and Prepare Neovim `LuaSnip` Cutover

Child epic for umbrella phase `dev-q.5` (`neovim-cutover` in
`plan:202612/snipstop_migration_umbrella.md`, parent epic `dev-q`).

This epic runs on the **Build Track** in parallel with `dev-q.3` (`sase-cutover`) and
`dev-q.4` (`capture-integration`). Its writable fence is strictly:

1. **`bbugyi200/snipstop`** (VS Code exporter upgrade + atomic `--output` + CLI docs and
   tests), and
2. **One immutable `git format-patch` artifact (`file:explicit:<id>`)** prepared and
   proven in disposable scratch clones of `chezmoi` (`bbugyi200/dotfiles`) with **zero
   commits or mutations to the live `chezmoi` checkout** and **zero host binary
   installs**.

`dev-q.9` (`rollout-finish`, Go live 4) owns refreshing the installed `snipstop` binary,
applying the registered `file:explicit:<id>` patch to `chezmoi` via `git am --3way`,
running `chezmoi update -a --force`, and executing the cross-host `__snipstop_probe`
lifecycle proof.

```mermaid
flowchart LR
  P1["vscode-exporter · M<br/>snipstop export.rs + CLI + atomic -o"]
  P2["chezmoi-cutover · M<br/>scratch clone + LuaSnip + 5 shims + patch"]
  P3["headless-proof · S<br/>git am --3way + headless nvim + LSP proof"]
  LAND["Land Agent<br/>ROLLOUT MANIFEST · neovim-cutover<br/>close child epic & dev-q.5"]

  P1 --> P2 --> P3 --> LAND
```

---

## Verified Baseline (2026-12-18)

All repository heads, contracts, and runtime behaviors below were verified directly
against `dev-q.1` (`CONTRACT MANIFEST`), live checkouts opened via `/sase_repo`, and
local Neovim `0.13.0` + `LuaSnip` v2 + `cmp_luasnip`:

1. **`CONTRACT MANIFEST` (`dev-q.1`, `CLOSED · done`):**
   - `snipstop_sha`: `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5` (verified `HEAD` of
     `bbugyi200/snipstop` `main`).
   - `golden_vectors_sha`: `sha256:53274ffaad6297a3` (13 expansion, 3 session, 3
     catalog).
   - Dry-run migration of `chezmoi/home/dot_config/sase/sase.yml` (`--add-em-dash`):
     `113` global + `17` `scopes.sase`, `0` diagnostics (`260` SASE / `221` Capture
     spellings).
2. **`bbugyi200/snipstop` (`021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5`) export gaps:**
   - `crates/snipstop-core/src/export.rs:156`: `VsCodeSnippet` has
     `{ prefix, body, description }` and omits `scope: Option<String>`.
   - `crates/snipstop-core/src/export.rs:164-218`: `export_vscode_map` and
     `export_vscode` take no export options, include `MatchMode::Suffix` (`--` → `—`)
     unconditionally, and cannot exclude triggers.
   - `crates/snipstop-core/src/export.rs:221-278`: `to_vscode_snippet_body` emits
     repeated `$N` / `${N:default}` / `$0` verbatim, producing VS Code / `LuaSnip`
     linked mirrors instead of Snipstop's single-visit literal semantics
     (`crates/snipstop-core/src/session.rs:80-85`).
   - `crates/snipstop/src/cli.rs:209-220`: `ExportArgs` lacks `--vscode-scope`,
     `--exclude`, and `--include-suffix`.
   - `crates/snipstop/src/commands.rs:806-812`: `export()` writes `--output` with
     non-atomic `fs::write(path, &text)?` instead of `write_text_atomic(path, &text)?`
     (already defined at `commands.rs:1167` wrapping
     `yaml_edit::apply_text_atomically`).
3. **`chezmoi` (`330123250fc8393ab35eb84a2a7df89c260b9a8d`) structural inventory:**
   - `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua`: `61` total triggers:
     - `32` overlap the migrated global catalog: `3` special editor-owned entries (`--`
       `priority = 1001` fenced section `---/---`, plus `cb` and `cbb` using
       `get_visual()`) and `29` plain static prose entries.
     - `1` overlaps `scopes.sase` (a SASE-only directive served by `sase-macro-lsp` in
       SASE prompt buffers).
     - `28` are editor-local entries absent from `sase.yml` (including the 5 dynamic
       autosnippets `@e`, `@u`, `@@u`, `@U`, `@@U`, visual/repeat templates, and local
       helpers).
   - `home/dot_config/nvim/luasnippets/{markdown,codecompanion,bugged,yaml}.lua` all
     load `bb.snip.get_markdown_snippets()`.
   - `home/dot_config/nvim/luasnippets/all.lua` defines `6` global triggers, of which
     `1` single-letter trigger overlaps the migrated global catalog with an identical
     expansion; excluding that overlapping trigger from the VS Code export keeps
     `all.lua` as the single definition across all filetypes with zero duplicates in
     prose buffers.
   - `home/dot_config/sase/{AGENTS,CLAUDE,GEMINI,OPENCODE,QWEN}.md` are `5` identical
     189-byte standalone shims (SHA-256
     `b0b86f2ce6eb0f8582ef4164f665945e433f956befd486815317e50d0d15bfb9`) outside
     `sase/memory/`. `home/.chezmoiremove` is the established mechanism in `chezmoi` to
     delete retired target files from `$HOME` during `chezmoi update -a --force`.
   - `home/.chezmoiscripts/` hosts all `run_onchange_after_*.sh.tmpl` hooks, and
     `tests/bash/*_test.sh` tests hooks with `bashunit` + `chezmoi execute-template`.
   - `tests/nvim/smoke_tests.lua` executes `pcall(require, 'config.' .. subpack)` in a
     clean `--embed --headless` Neovim without `lazy.nvim` plugins on `runtimepath`, so
     any new `lua/config/*.lua` module must keep plugin `require(...)` calls lazy.
   - `chezmoi`'s `Justfile` `just check` runs `ruff`, `mypy`, `prettier`, `keep-sorted`,
     `llscheck --checklevel Hint`, `luacheck --no-global`,
     `busted -p _test ./tests/nvim`, `busted ./tests/hammerspoon`,
     `bashunit ./tests/bash`, and `pytest`.
4. **Empirical `LuaSnip` v2 + `cmp_luasnip` + `sase-nvim` invariants discovered:**
   - **Linux `inotify` multi-rename bug in `LuaSnip`'s `PathWatcher`:**
     `luasnip/loaders/fs_watchers.lua:557-622` watches the file inode directly. Under
     atomic replacement (`rename(tmp, target)`), the first replacement fires, but the
     second consecutive atomic replacement is missed unless
     `luasnip.loaders.reload_file` is triggered explicitly (verified empirically in
     headless Neovim 0.13). Watching parent directories via `vim.uv.new_fs_event()` plus
     `BufWritePost`/`FocusGained` and calling `luasnip.loaders.reload_file(export_path)`
     makes unlimited consecutive atomic reloads reliable.
   - **Ghost completions in `cmp_luasnip` after small reloads/deletions:**
     `luasnip/session/snippet_collection/init.lua:222` defers physical pruning until
     `invalidated_count > 100`, `cmp_luasnip/init.lua:86` does not skip
     `snip.invalidated`, and `from_vscode.load_standalone` only emits
     `refresh_notify("all")` rather than notifying scoped filetypes. Calling
     `snippet_collection.clean_invalidated({})`, `refresh_notify(ft)` for each scoped
     filetype, and `cmp_luasnip.clear_cache()` (when loaded) eliminates ghost entries
     and duplicates immediately, including after an empty `{}` reload.
   - **`sase-macro-lsp` completion overlap in SASE prompt buffers:**
     `sase-nvim/lua/sase/lsp.lua:181-208` attaches `sase-macro-lsp` to
     `sase_prompt_*.md`, `sase_ace_prompt_*.md`, and `sase/macros/*` (`ft=markdown`),
     serving Snipstop snippets through `nvim_lsp`. Because `cmp.lua` enables both
     `nvim_lsp` and `luasnip` in `group_index = 1`, `cmp.lua`'s `luasnip` source needs
     an `entry_filter` that suppresses exported Snipstop triggers whenever
     `sase-macro-lsp` is attached while leaving Lua-only snippets (`cb`, `cbb`, `--`,
     autosnippets, local helpers, `all.lua`) active.

---

## Inherited Rules (Mandatory for Every Phase)

1. **Stay in `+dev`; open other repos exclusively via `/sase_repo`** (`snipstop`,
   `chezmoi`, `gh:sase-org/sase-nvim`). Never create beads in external stores. Never
   modify `dev-p` or `dev-q.1`.
2. **Public hygiene (zero personal leakage):** Never write personal trigger names,
   personal snippet bodies, host inventory logs, or private vault paths in any bead
   note, commit message, test fixture, doc page, or `+dev` file. Use structural counts,
   commit SHAs, SHA-256 prefixes, and synthetic triggers (`demo`, `greet`, `a__b`,
   `__snipstop_probe`) only (plus the editor capability triggers `cb`, `cbb`, `--`,
   `@e`, `@u`, `@@u`, `@U`, `@@U` already established by the umbrella plan).
3. **Zero live `chezmoi` commits & zero host installs:** Never modify the opened
   `chezmoi` checkout or run `chezmoi apply` against real `$HOME`. All `chezmoi` work
   and verification runs inside disposable scratch clones and disposable `$HOME`
   directories.
4. **No `sase/memory/` edits:** Never edit any `sase/memory/` file in any repository.
   Deleting the 5 standalone shims under `chezmoi/home/dot_config/sase/` does not touch
   `sase/memory/` and needs no `/sase_memory_write`.
5. **No bead creation in phases:** Phase workers record any discovered follow-ups as
   `PROPOSED FOLLOW-UP: <one-line summary — detail>` notes on their own phase bead.
   Phase workers close only their own phase bead — never the child epic, `dev-q.5`, or
   `dev-q`.
6. **Parent epic decisions are final:** Honor `child_plans = auto`,
   `sase_core_dep = auto_git_or_crates`, and `mac_offline_policy = retire_now`. Never
   call `/sase_questions`.

---

## Phases

### Phase 1 — Upgrade `snipstop` VS Code exporter and atomic `--output` (`vscode-exporter`)

**Size:** `medium` · **`expect_commit: true`** _(default — commits `bbugyi200/snipstop`;
primary `+dev` stays clean)_ · **`depends_on: []`** · **Writable fence:** `snipstop`
ONLY.

1. **Open `snipstop` via `/sase_repo`** and confirm `HEAD` includes `CONTRACT MANIFEST`
   SHA `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5`. Keep MSRV `1.89` compatibility intact
   and preserve every existing public signature in `snipstop-core` so parallel consumers
   (`sase-cutover` calling `to_vscode_snippet_body`) remain source-compatible.
2. **Extend `crates/snipstop-core/src/export.rs`:**
   - Add `#[serde(skip_serializing_if = "Option::is_none")] pub scope: Option<String>`
     to `VsCodeSnippet`.
   - Introduce `pub struct VsCodeExportOptions`:
     ```rust
     #[derive(Debug, Clone, Default, PartialEq, Eq)]
     pub struct VsCodeExportOptions {
         pub scope: Option<String>,
         pub exclude: BTreeSet<String>,
         pub include_suffix: bool,
     }
     ```
   - Add `export_vscode_map_with_options(loaded, variables, options)` and
     `export_vscode_with_options(loaded, variables, options)` (with existing
     `export_vscode_map` / `export_vscode` delegating via
     `&VsCodeExportOptions::default()`):
     - **Default suffix omission:** Skip entries with
       `def.match_mode == MatchMode::Suffix` unless `options.include_suffix` is `true`.
     - **Trigger exclusion:** If `options.exclude.contains(canonical)`, omit the entire
       snippet entry (canonical and all generated aliases). Otherwise, retain only
       prefixes not in `options.exclude` and omit the entry if no prefixes remain.
     - **Scope emission:** Normalize `options.scope` by trimming comma-separated tokens
       and dropping empty segments; emit `Some("lang1,lang2")` when non-empty and `None`
       (field omitted) when absent or blank.
     - **Empty catalog safety:** When zero entries remain after filtering, serialize
       deterministic `"{}\n"` so downstream `LuaSnip` reloads clear deleted triggers.
   - **Single-visit repeated placeholder normalization in `to_vscode_snippet_body`:**
     - Track `seen_stops: BTreeSet<usize>` across parsed placeholders (matching
       `crates/snipstop-core/src/session.rs:80-85`).
     - First occurrence of index `N` (`0` or `>= 1`): emit `$N` or
       `${N:escaped_default}` as before.
     - Second and subsequent occurrences of index `N`: do **not** emit a linked tabstop;
       emit the unescaped `default` (if any) escaped as literal VS Code snippet text
       (`\` → `\\`, `$` → `\$`, `}` → `\}`), or empty string if bare `$N`.
     - Preserve existing backslash/literal-`$` escaping outside placeholders.
3. **Extend `crates/snipstop/src/cli.rs` and `crates/snipstop/src/commands.rs`:**
   - Add three flags to `ExportArgs`:
     - `--vscode-scope <LANGS>` (`Option<String>`): comma-separated language scopes
       emitted on VS Code `.code-snippets` entries.
     - `--exclude <TRIGGERS>` (`Vec<String>`, parsed via existing `parse_csv_list`,
       supporting both comma-separated and repeated flags): triggers omitted from VS
       Code export.
     - `--include-suffix` (`bool`): opt-in to include `match: suffix` triggers (such as
       `--` → `—`) in VS Code export.
   - Wire `ExportFormat::Vscode` in `commands::export()` to call
     `export_vscode_with_options(&loaded, &vars, &options)`.
   - Replace non-atomic `fs::write(path, &text)?` in `commands::export()` with the
     existing `write_text_atomic(path, &text)?` (`apply_text_atomically`), making
     `--output <PATH>` crash-safe (parent dir creation, sibling temp file, fsync, atomic
     rename, parent dir fsync) for all export formats.
4. **Add comprehensive unit, integration, and CLI tests (synthetic triggers only):**
   - `crates/snipstop-core/src/export.rs` &
     `crates/snipstop-core/tests/config_io_export.rs`:
     - `--vscode-scope` emitted & trimmed vs omitted when `None`/blank.
     - `MatchMode::Suffix` omitted by default and included with `include_suffix: true`.
     - `--exclude` omits canonical trigger + generated aliases, and handles alias-only
       exclusion and all-excluded empty `{}` output.
     - Repeated placeholders: `"$1 / $1"`, `"${1:first} / ${1:second} / $1"`,
       `"$1 and ${1:$5\\}}"`, and repeated `"a$0b$0c"` / `"a${0:end}b${0:tail}"` match
       `plan_rich_snippet_expansion` literal text and single-visit stop order.
   - `crates/snipstop/tests/cli.rs`:
     - CLI acceptance tests for
       `export --format vscode --vscode-scope ... --exclude ... --output <path>`
       (verifying JSON structure, suffix omission vs `--include-suffix`, empty `{}`
       output, atomic overwrite leaving zero sibling temp files, and `--json` metadata
       output).
5. **Regenerate docs & verify:**
   - Run `just docs-gen` to update `docs/cli-reference.md`.
   - Update `docs/integrations.md` (Neovim `LuaSnip` / VS Code section) and
     `docs/syntax.md` (repeated-stop single-visit export note) with synthetic examples
     only.
   - Run `sase tool run check` (`just check`: `fmt`, `lint`, `test`, `docs-check`,
     `deny`) in `snipstop` until 100% green.
6. **Commit & record handoff:**
   - Commit `snipstop` via `/sase_final` (with `bead_action: "close"` or closing the
     phase bead once `sase tool run check` is green; note that the host finalizer
     creates the git commit right after turn end).
   - Record a concise verification note on this phase bead summarizing the new CLI
     flags, `just check` result, and base SHA
     (`021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5`); Phase 2 reads live `snipstop` `HEAD`
     after opening via `/sase_repo` to capture the exact landed 40-char SHA.

**Exit:** `bbugyi200/snipstop` passes `just check` with all 5 exporter upgrades, docs,
and tests landed cleanly; `+dev` remains untouched.

---

### Phase 2 — Prepare scratch `chezmoi` `LuaSnip` cutover and 5-shim cleanup patch (`chezmoi-cutover`)

**Size:** `medium` · **`expect_commit: false`** · **`depends_on: [vscode-exporter]`** ·
**Writable fence:** Disposable scratch clone of `chezmoi` + registered
`file:explicit:<id>` patch artifact ONLY _(zero mutations to live `chezmoi` checkout or
`$HOME`)_.

1. **Inspect live inputs (strictly read-only):**
   - Open `snipstop` and `chezmoi` via `/sase_repo` (read `chezmoi/AGENTS.md`).
   - Record `snipstop` `HEAD` SHA (confirming Phase 1's `--vscode-scope`, `--exclude`,
     `--include-suffix`, and atomic `--output` are present) and `chezmoi` base `HEAD`
     SHA.
   - Build the upgraded `snipstop` binary in `snipstop` (into a temp target or
     `cargo build --release` in `snipstop` — do **not** leave untracked files in
     `snipstop`, and do **not** install into `~/.cargo/bin` or `~/bin`!).
   - Clone `chezmoi` into a disposable scratch directory (`SCRATCH=$(mktemp -d)`):
     `git clone <opened_chezmoi_path> "$SCRATCH/chezmoi"`. Never edit any file inside
     the opened live `chezmoi` checkout.
2. **Compute exact structural pruning & exclusion sets (inside scratch, zero personal
   leakage in plan/commits/notes):**
   - In a temp dir, run the upgraded
     `snipstop migrate --from-sase "$SCRATCH/chezmoi/home/dot_config/sase/sase.yml" --add-em-dash -o <tmp_snippets.yml>`.
   - Cross-check all triggers in `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua` and
     `home/dot_config/nvim/luasnippets/{all,bugged,codecompanion,markdown,yaml}.lua`
     against the migrated global (`snippets:`) and `scopes.sase` catalogs:
     - **Keep in `_snip_utils.lua`:** `cb` and `cbb` (`get_visual()` visual wrap), `--`
       (`priority = 1001` fenced section `---/---`), dynamic autosnippets (`@e`, `@u`,
       `@@u`, `@U`, `@@U`), visual/repeat templates (`%if`, `%ife`, `sb`), and all
       editor-local helpers absent from `sase.yml`.
     - **Prune from `_snip_utils.lua`:** The ~30 plain static prose equivalents owned by
       `snippets.yml` (the 29 plain global equivalents + the 1 `scopes.sase` directive
       served by `sase-macro-lsp` in SASE prompts). If any pruned entry had a Lua-only
       default placeholder string where `sase.yml` had a bare `$N`, record a structural
       count-only `PROPOSED FOLLOW-UP:` note on this phase bead (no personal trigger
       names).
     - **Shared `--exclude` list:** Include `cb`, `cbb`, and any overlapping trigger
       kept in `luasnippets/*.lua` (specifically the 1 single-letter overlap in
       `luasnippets/all.lua` so `all.lua` remains the single definition across all
       filetypes with zero duplicates in prose buffers). Note `--` is already excluded
       by default via `MatchMode::Suffix` omission.
3. **Create `home/dot_config/nvim/lua/config/snipstop.lua` in the scratch clone:**
   - Must be **top-level lazy-safe** (zero `require("luasnip")` or `require("cmp")` at
     module load so `tests/nvim/smoke_tests.lua`'s `require('config.*')` passes without
     lazy plugins installed!).
   - Follow `home/dot_config/nvim/dot_stylua.toml` (tabs, width 100, double quotes) and
     clean LuaCATS annotations so `llscheck --checklevel Hint` and
     `luacheck --no-global` pass with zero warnings.
   - Implement clean, testable helpers:
     - `M.SCOPES = { "markdown", "codecompanion", "bugged", "yaml" }`,
       `M.SCOPE_STRING = "markdown,codecompanion,bugged,yaml"`, and `M.EXPORT_EXCLUDES`
       (the exact shared exclude list).
     - `M.resolve_bin(opts)`: checks explicit override → `vim.fn.executable("snipstop")`
       → fallback probe `~/.cargo/bin/snipstop`, `~/bin/snipstop`,
       `/opt/homebrew/bin/snipstop`, `/usr/local/bin/snipstop` (never spawns a login
       shell; returns `nil` silently when absent).
     - `M.config_path(opts)`: `$SNIPSTOP_CONFIG` →
       `${XDG_CONFIG_HOME:-$HOME/.config}/snipstop/snippets.yml`.
     - `M.export_path(opts)`:
       `vim.fn.stdpath("cache") .. "/snipstop/snippets.code-snippets"` (respecting
       `XDG_CACHE_HOME` and optional `opts.export_path`).
     - `M.read_exported_triggers(path)`: reads `path` JSON via `vim.json.decode` (in
       `pcall`) and returns a set `{ [prefix] = true }` of all active exported prefixes
       (empty table `{}` on empty JSON or missing/invalid file).
     - `M.is_sase_lsp_attached(bufnr)`: checks
       `#vim.lsp.get_clients({ bufnr = bufnr or 0, name = "sase-macro-lsp" }) > 0`.
     - `M.cmp_entry_filter(entry, ctx)`: returns `true` when `sase-macro-lsp` is **not**
       attached; when `sase-macro-lsp` **is** attached, returns `false` if the entry's
       trigger (`word` or `label`) is in the active exported-triggers set, and `true`
       otherwise (preserving `cb`, `cbb`, `--`, autosnippets, local helpers, and
       `all.lua` in SASE prompt buffers!).
     - `M.reload(path)`: refreshes the in-memory exported-triggers set, calls
       `luasnip.loaders.reload_file(path)`, calls
       `require("luasnip.session.snippet_collection").clean_invalidated({})`
       (eliminating <100-invalidation ghost completions in `cmp_luasnip`!), notifies
       each filetype in `M.SCOPES` via `snippet_collection.refresh_notify(ft)`, and
       clears `cmp_luasnip` cache
       (`if package.loaded["cmp_luasnip"] then require("cmp_luasnip").clear_cache() end`).
     - `M.export_async(opts, on_done)`: single-flight debounced (`~150ms`) async
       `vim.system({ bin, "export", "--format", "vscode", "--vscode-scope", M.SCOPE_STRING, "--exclude", table.concat(M.EXPORT_EXCLUDES, ","), "--output", export_path }, ...)`
       invocation. Stays completely silent if `bin` or `config_path` is missing,
       preserves last-good `export_path` on non-zero exit (parse error), and calls
       `M.reload(export_path)` via `vim.schedule` on exit `0`.
     - `M.setup(opts)`:
       - Ensures `export_path`'s parent directory exists (`vim.fn.mkdir(..., "p")`).
       - Calls
         `require("luasnip.loaders.from_vscode").load_standalone({ path = export_path, lazy = true, fs_event_providers = { autocmd = true, libuv = true } })`.
       - Syncs initial `exported_triggers` from `export_path` if present.
       - Registers `BufWritePost` autocmd matching `snippets.yml` (both XDG target and
         chezmoi source path) → debounced `M.export_async`.
       - Registers `FocusGained` autocmd → stats `config_path` and `export_path`:
         re-exports asynchronously if `config_path` is missing export or newer than
         `export_path`, or calls `M.reload` directly if `export_path` was replaced
         externally (e.g., by `chezmoi apply`).
       - Attaches lightweight parent-directory `uv.fs_event` watchers on `config_path`'s
         parent directory (surviving atomic renames of `snippets.yml` by SASE/CLI!) and
         `export_path`'s parent directory (surviving consecutive atomic renames of
         `snippets.code-snippets`!), cleaning handles on `VimLeavePre`.
       - Performs one startup catch-up async export if `config_path` exists and
         `export_path` is absent or older than `config_path`.
4. **Wire `luasnip.lua`, `cmp.lua`, and `_snip_utils.lua` in the scratch clone:**
   - `home/dot_config/nvim/lua/plugins/luasnip.lua`: call
     `require("config.snipstop").setup()` right after `from_lua.load(...)` inside
     `init`.
   - `home/dot_config/nvim/lua/plugins/cmp.lua`:
     - Attach `entry_filter = require("config.snipstop").cmp_entry_filter` on the
       `{ name = "luasnip", group_index = 1 }` source.
     - In `<Tab>` mapping (`cmp.lua:225-243`): when `cmp.visible()` has an `[LSP]`
       snippet entry (`entry.source.name == "nvim_lsp"`) while `sase-macro-lsp` is
       attached and the matching snippet is an exported Snipstop trigger, let
       `cmp.confirm` win so `scopes.sase` / `.snipstop.yml` overrides take precedence
       over global exports without breaking direct `<Tab>` expansion of Lua-only
       snippets (`cb`, `cbb`, `--`, etc.) or ordinary prose buffers.
   - `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua`: remove the ~30 pruned static
     prose entries cleanly, preserving formatting and every kept entry.
5. **Add `home/.chezmoiscripts/run_onchange_after_export_snipstop_nvim.sh.tmpl`:**
   - Guard the source hash with `stat`:
     ```gotemplate
     {{- $src := joinPath .chezmoi.sourceDir "dot_config/snipstop/snippets.yml" -}}
     {{- $hash := "absent" -}}
     {{- if stat $src -}}
     {{-   $hash = include "dot_config/snipstop/snippets.yml" | sha256sum -}}
     {{- end -}}
     ```
     so `chezmoi execute-template` succeeds both before and after `rollout-seed`.
   - Resolve `snipstop` via `command -v snipstop` then `$HOME/.cargo/bin/snipstop`,
     `$HOME/bin/snipstop`, `/opt/homebrew/bin/snipstop`, `/usr/local/bin/snipstop`; exit
     `0` silently if absent or if
     `${SNIPSTOP_CONFIG:-${XDG_CONFIG_HOME:-$HOME/.config}/snipstop/snippets.yml}` does
     not exist.
   - Run
     `"$snipstop_bin" export --format vscode --vscode-scope markdown,codecompanion,bugged,yaml --exclude <exact shared exclude list> --output "${XDG_CACHE_HOME:-$HOME/.cache}/nvim/snipstop/snippets.code-snippets"`.
6. **Delete all 5 manual-mirror shims & update `home/.chezmoiremove`:**
   - `git rm home/dot_config/sase/{AGENTS,CLAUDE,GEMINI,OPENCODE,QWEN}.md`.
   - Append `.config/sase/AGENTS.md`, `.config/sase/CLAUDE.md`,
     `.config/sase/GEMINI.md`, `.config/sase/OPENCODE.md`, and `.config/sase/QWEN.md` to
     `home/.chezmoiremove` so `chezmoi update -a --force` deletes the stale rendered
     targets from `$HOME`.
7. **Add permanent regression tests in the scratch clone:**
   - `tests/nvim/unit_tests.lua`: unit tests (using synthetic triggers only!) for
     `config.snipstop` (scope list, exclude list includes `cb`/`cbb`, `cmp_entry_filter`
     suppresses exported triggers only when `sase-macro-lsp` is attached while
     preserving `cb`/`cbb`/`--`/local triggers, missing binary returns `nil` cleanly,
     `luasnip.lua` calls `config.snipstop.setup`) and `_snip_utils.lua` (preserves `cb`,
     `cbb` with `get_visual`, `--` with `priority = 1001`, and
     `@e`/`@u`/`@@u`/`@U`/`@@U` autosnippets).
   - `tests/bash/snipstop_nvim_export_hook_test.sh`: `bashunit` tests matching
     `bob_vault_sync_reload_hook_test.sh` style proving template rendering succeeds when
     `snippets.yml` is absent AND embeds its SHA-256 when present, exits `0` silently
     when `snipstop` or `snippets.yml` is absent, passes exact `--format vscode`,
     `--vscode-scope`, `--exclude`, and `--output` flags, and writes `{}` cleanly on an
     empty catalog.
8. **Run `chezmoi`'s full `just check` and register the immutable patch artifact:**
   - Run `just fix` (if formatting needed) and `just check` inside `$SCRATCH/chezmoi`
     until every check (`fmt-check`, `lint-keep-sorted`, `lint-py`, `lint-lua`
     [`llscheck` + `luacheck`], `lint-md`, `test-nvim` [`busted`], `test-hammerspoon`,
     `test-bash` [`bashunit`], `test-python`) is 100% green.
   - Commit inside `$SCRATCH/chezmoi` with a clean Conventional Commit message (public
     hygiene: counts only, zero personal trigger names) and export
     `git format-patch -1 --stdout > "$SCRATCH/neovim_luasnip_cutover.patch"`.
   - Smoke-apply the patch in a second clean clone of `chezmoi` (`git am --3way`) to
     confirm zero whitespace/context errors.
   - Register the patch via:
     `sase artifact create -p "$SCRATCH/neovim_luasnip_cutover.patch" -l "Neovim LuaSnip cutover and 5-shim cleanup chezmoi patch" --bead <this-phase-bead>`
   - Verify the opened live `chezmoi` checkout has empty `git status --porcelain` and
     remove `$SCRATCH`.
   - Record `snipstop_sha`, `chezmoi_base_sha`, `patch_artifact` (`file:explicit:<id>`),
     `patch_sha256`, and structural counts (`pruned`, `kept`, `excluded`,
     `shims_deleted=5`) in a phase note, then close this phase bead.

**Exit:** The scratch `chezmoi` patch passes full `just check`, applies cleanly via
`git am --3way`, is registered as `file:explicit:<id>`, and live `chezmoi` is untouched.

---

### Phase 3 — Run headless Neovim + `sase-macro-lsp` proof and finalize patch (`headless-proof`)

**Size:** `small` · **`expect_commit: false`** · **`depends_on: [chezmoi-cutover]`** ·
**Writable fence:** Disposable scratch clone + disposable `$HOME` only (registers a
superseding `file:explicit:<final_id>` artifact ONLY if proof reveals a defect to fix).

1. **Reconstruct clean test environment:**
   - Read Phase 1's `snipstop` SHA and Phase 2's `file:explicit:<id>` patch ref (resolve
     path with `sase artifact path file:explicit:<id>`).
   - Open `snipstop`, `chezmoi`, and `gh:sase-org/sase-nvim` read-only via `/sase_repo`.
   - Build `snipstop` at Phase 1's exact `HEAD` SHA into a temp `--target-dir` (leaving
     `snipstop` clean).
   - Create a disposable scratch clone of `chezmoi` + disposable `$HOME`
     (`HOME="$TMP/home"`, `XDG_CONFIG_HOME="$HOME/.config"`,
     `XDG_CACHE_HOME="$HOME/.cache"`, `XDG_DATA_HOME="$HOME/.local/share"`).
   - Apply the registered patch with `git am --3way` and verify `just check` passes on
     the patched scratch clone.
2. **Execute automated headless Neovim 0.13 + `LuaSnip` + `cmp_luasnip` +
   `sase-macro-lsp` verification suite (strictly synthetic catalog: `demo`, `greet`,
   `a__b`, `__snipstop_probe`, `rep_stop: "${1:first} / ${1:second} / $1"`, `--` suffix,
   `cb`, `cbb`, plus a `scopes.sase` entry `sase_only`):**
   - Point `rtp` at the patched scratch `home/dot_config/nvim` plus read-only local
     `LuaSnip`, `cmp_luasnip`, `nvim-cmp`, and opened `sase-nvim` plugins.
   - Assert every single invariant in headless Neovim:
     1. **Scoped loading & single-visit expansion:** `demo`, `greet`, `a__b`,
        `__snipstop_probe`, and `rep_stop` load in `markdown`, `codecompanion`,
        `bugged`, and `yaml`; `sase_only` (`scopes.sase`) does **not** load in ordinary
        `markdown`; `rep_stop` expands without mirroring repeated `$1`
        (`"first / second / "` with only the first stop editable).
     2. **Zero global-filetype leakage:** `python`, `rust`, and `lua` buffers return `0`
        exported Snipstop triggers.
     3. **Multi-generation atomic reload + empty `{}` clearing without duplicates or
        ghosts:** Run `snipstop export --format vscode ... --output <cache>` across 3
        consecutive catalog mutations (v1 → v2 → v3) and finally an empty catalog
        (`{}`): after **every** atomic replacement, verify `config.snipstop` reloads
        cleanly and both `luasnip.get_snippets("markdown")` and `cmp_luasnip` show
        **exact** active triggers with `0` duplicates and `0` ghost entries.
     4. **Preserved Lua capabilities:** `cb` and `cbb` expand with `LS_SELECT_DEDENT`
        visual selection wrapped inside fenced blocks; `--` expands `---/---`
        (`priority = 1001`) instead of `—`; `@e`, `@u`, `@@u`, `@U`, `@@U` autosnippets
        exist.
     5. **Missing-binary & missing-file safety:** In a fresh headless Neovim with empty
        `PATH` (no `snipstop`) and no `snippets.code-snippets` file,
        `config.snipstop.setup()` and entering a `markdown` buffer emit `0`
        errors/warnings, and running the rendered
        `run_onchange_after_export_snipstop_nvim.sh.tmpl` hook exits `0`.
     6. **`sase-macro-lsp` non-duplication in SASE prompt buffers:** Open a
        `sase_prompt_verify.md` (`ft=markdown`) buffer with `sase-macro-lsp` attached
        (testing with a mock attached `sase-macro-lsp` client AND, when `sase-macro-lsp`
        or `sase lsp` is available on the host, verifying live client attachment via
        `sase-nvim`): assert `config.snipstop.cmp_entry_filter` suppresses 100% of
        exported Snipstop triggers from `cmp_luasnip` while retaining `cb`, `cbb`, `--`,
        and `all.lua` snippets (`0` duplicate `[snip]` + `[LSP]` entries), and verify an
        ordinary `notes.md` buffer without `sase-macro-lsp` keeps all exported Snipstop
        triggers visible in `cmp_luasnip`.
     7. **5-shim removal via `chezmoi apply`:** Pre-seed the disposable
        `$HOME/.config/sase/` with the 5 legacy `*.md` shims and run
        `chezmoi --source "$SCRATCH/chezmoi" --destination "$HOME" apply --force` (with
        `XDG_CONFIG_HOME` + `XDG_CACHE_HOME` pointed at the disposable `$HOME`, and
        upgraded `snipstop` on `PATH` plus a synthetic `snippets.yml`): assert all 5
        `~/.config/sase/*.md` files are removed by `.chezmoiremove` and
        `~/.cache/nvim/snipstop/snippets.code-snippets` is generated atomically by
        `run_onchange_after_export_snipstop_nvim.sh.tmpl`.
3. **Repair loop (only if a check fails):**
   - If any assertion fails due to a patch bug, fix it in `$SCRATCH/chezmoi`, re-run
     `just check` and the entire headless proof suite until 100% green, export a new
     `git format-patch`, register it via
     `sase artifact create --bead <this-phase-bead>`, link
     `sase artifact link add <new_ref> supersedes <old_ref> "fixes headless Neovim proof issue"`,
     and record the final `file:explicit:<final_id>` ref.
4. **Verify cleanliness & record proof summary:**
   - Confirm opened `snipstop`, `chezmoi`, and `sase-nvim` checkouts all have empty
     `git status --porcelain`.
   - Record all 7 proof verdicts, exact `snipstop` SHA, final `file:explicit:<id>` patch
     ref, and patch SHA-256 on this phase bead, then close this phase bead.

**Exit:** All 7 headless Neovim + `sase-macro-lsp` + `chezmoi apply` proof checks pass
against the exact `git am --3way`-applied patch artifact, and all live checkouts remain
clean.

---

## Land Agent

After `vscode-exporter`, `chezmoi-cutover`, and `headless-proof` all close:

1. **Verify deliverables & fence hygiene:**
   - Confirm `snipstop` landed SHA from `vscode-exporter`, final `file:explicit:<id>`
     patch ref and SHA-256 from `headless-proof`, and clean `git status` on `chezmoi`
     (zero Build-Track commits to `chezmoi`).
2. **Roll up follow-ups to `dev-q.5`:**
   - Inspect all `PROPOSED FOLLOW-UP:` notes on the 3 child phase beads and copy each
     one onto `dev-q.5` via `sase bead note dev-q.5 'PROPOSED FOLLOW-UP: ...'` (without
     creating standalone task beads here; umbrella `dev-q`'s `@xlarge` land agent
     triages all follow-ups across `dev-q.1`–`dev-q.9`).
3. **Post `ROLLOUT MANIFEST · neovim-cutover` onto `dev-q.5`:** Use the exact umbrella
   contract schema so `dev-q.9` (`rollout-finish`) can consume it directly (counts,
   SHAs, and SHA-256 prefixes only — zero personal trigger names):

   ```text
   ROLLOUT MANIFEST · neovim-cutover
   landed:             snipstop@<40-char SHA>
   digests:            golden_vectors=sha256:53274ffaad6297a3, chezmoi_base=<40-char SHA>, patch=sha256:<prefix>
   patch_artifact:     file:explicit:<final_id>
   install_steps:      refresh installed snipstop to snipstop@<40-char SHA> on athena, apollo, and best-effort mac (GitHub Release tarball or cargo install --git https://github.com/bbugyi200/snipstop --rev <40-char SHA> snipstop --locked with SASE_GLOBAL_INSTALL_BYPASS)
   activation_steps:   in chezmoi run git am --3way "$(sase artifact path file:explicit:<final_id>)", run just check, commit chezmoi, and run chezmoi update -a --force (generates ~/.cache/nvim/snipstop/snippets.code-snippets via run_onchange_after_export_snipstop_nvim.sh.tmpl and removes all 5 ~/.config/sase/*.md shims via .chezmoiremove)
   live_checks:        snipstop export --format vscode --vscode-scope markdown,codecompanion,bugged,yaml --exclude <shared list> --output ~/.cache/nvim/snipstop/snippets.code-snippets exits 0; headless Neovim proves scoped loading in markdown/codecompanion/bugged/yaml, 0 leakage in python/rust/lua, cb/cbb visual wrap + -- (---/---) intact, 0 duplicates with sase-macro-lsp in sase_prompt_*.md, and all 5 ~/.config/sase/*.md absent; cross-host __snipstop_probe lifecycle proof green
   rollback:           git revert the single chezmoi commit and run chezmoi update -a --force; rm -f ~/.cache/nvim/snipstop/snippets.code-snippets
   ```

4. **Close the child epic and `dev-q.5`:**
   - Run `sase bead epic-symbols dev-q.5` (confirming zero stale entries).
   - Close this child epic bead and close `dev-q.5` with a concise verification note
     citing the landed `snipstop` SHA, final `file:explicit:<id>` patch ref, and proof
     verdicts. **Never close `dev-q`.**

---

## Out of Scope

- **Live `chezmoi` commits or `chezmoi update -a --force` against real `$HOME`:** Owned
  exclusively by `dev-q.9` (`rollout-finish`, Go live 4).
- **Global `snipstop` binary installs on `athena`, `apollo`, or `mac`:** Owned by
  `dev-q.2` (`rollout-seed`) and `dev-q.9` (`rollout-finish`).
- **Editing `sase-core`, `sase`, `sase-nvim`, `bob-mac-capture`, or `dev--research`:**
  Owned by parallel sibling phases (`dev-q.3`, `dev-q.4`, `dev-q.6`).
- **Any `sase/memory/` edits:** Forbidden by umbrella Rule 7.
- **Standalone `snipstop browse` TUI:** Explicitly excluded by the umbrella epic.
