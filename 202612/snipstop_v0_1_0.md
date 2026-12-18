---
tier: epic
title: Ship bbugyi200/snipstop v0.1.0 shared snippet engine and CLI
goal: "Extract sase-core's pure-Rust snippet engine into the standalone public
  repository bbugyi200/snipstop (snipstop-core library + snipstop CLI) with scoped YAML
  1.2 configuration, atomic keep-sorted editing, UTF-16 Capture JSON and VS Code
  exports, deterministic sase.yml migration, golden vectors, Diátaxis docs, CI, and
  release automation.

  "
decisions:
  package_name:
    ask: Which public repository, crate, and binary name should this project use?
    choices:
      snipstop:
        Publish bbugyi200/snipstop (snipstop-core + snipstop) to crates.io, Homebrew,
        and GitHub
      snippy:
        Publish bbugyi200/snippy (snippy-core + snippy) on GitHub only, skipping
        crates.io and Homebrew
    default: snipstop
    why:
      snipstop and snipstop-core are clear on crates.io, PyPI, Homebrew, and macOS
      snippet apps
    answer: snipstop
  config_format:
    ask: Which configuration file format should store the shared snippet catalog?
    choices:
      yaml:
        Store ~/.config/<name>/snippets.yml as YAML 1.2 (serde-saphyr), keeping
        keep-sorted markers
      toml:
        Store ~/.config/<name>/snippets.toml via toml_edit, converting YAML templates on
        migration
    default: yaml
    why:
      YAML 1.2 matches sase.yml and bob/config.yml and prevents n/no/on/off boolean
      coercion
    answer: yaml
  sase_scope_location:
    ask:
      Where should SASE-only triggers live in the shared schema and migrate --from-sase
      output?
    choices:
      scopes_sase:
        Put SASE-only triggers under scopes.sase in snippets.yml so zero static snippets
        stay in sase.yml
      keep_in_sase:
        Migrate only portable global triggers into snippets.yml and leave SASE-only
        triggers in sase.yml
    default: scopes_sase
    why:
      keeps every static snippet in one call graph while isolating SASE triggers under
      --scope sase
    answer: scopes_sase
  macro_promotion:
    ask:
      Promote zero-input prose macros (bea, beau, nvim, perf, rchat) during migrate
      --from-sase?
    default: true
    why:
      shares prose prompts with Capture and CLI while keeping parameterized macros in
      SASE overlay
    answer: true
  capture_tab_mode:
    ask:
      What default settings.capture.tab_mode should snippets.yml and Capture JSON export
      declare?
    choices:
      all:
        Enable prose-guarded direct Tab for eligible multi-char triggers by default,
        plus Ctrl-G S
      allowlist:
        Require explicit per-trigger allowlisting for Capture Tab so Ctrl-G S is the
        primary entry
    default: all
    why:
      preserves SASE Tab muscle memory while sigil and single-letter guards prevent Bob
      collisions
    answer: all
phases:
  - id: repo-bootstrap
    title: Bootstrap public snipstop repository and Rust workspace
    depends_on: []
    size: small
    description:
      "repo-bootstrap: gate public repo creation via sase project create and commit the
      two-crate Rust workspace skeleton."
  - id: core-engine
    title: Extract and extend snipstop-core engine and golden vectors
    depends_on:
      - repo-bootstrap
    size: medium
    description:
      "core-engine: extract and extend snipstop-core catalog, variables, session,
      lookup, and golden_vectors.json."
  - id: config-io-export
    title: Implement config, atomic editor, exporters, migration, and schema
    depends_on:
      - core-engine
    size: medium
    description:
      "config-io-export: add YAML 1.2 config, atomic keep-sorted editor,
      JSON/VSCode/Markdown exporters, migrator, and schema."
  - id: cli-binary
    title: Build standalone snipstop CLI and acceptance tests
    depends_on:
      - config-io-export
    size: medium
    description:
      "cli-binary: build the 15-verb snipstop CLI, terminal styling, smoke tests, and
      live sase.yml dry-run verification."
  - id: docs-ci-release
    title: Add Diátaxis docs, generated CLI reference, CI, and release automation
    depends_on:
      - cli-binary
    size: medium
    description:
      "docs-ci-release: add README, Diátaxis docs, generated CLI reference,
      cross-platform CI, and release-plz workflows."
proposed_by: bbugyi200.athena.research.75.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 08:23:56
status: wip
---

- **PROMPT:**
  [prompts/202612/snipstop_v0_1_0.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/snipstop_v0_1_0.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                     | Why                                                                                                                     |
| ------------ | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine__final.md][1] | Lead research report defining the snipstop architecture, config schema, migration partition, wire contract, and rollout |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine__final.md

<!-- sase:links:end -->

# Plan: Ship `bbugyi200/snipstop` v0.1.0 (Shared Composable Snippet Engine & CLI)

## Overview

This epic implements **Phase 1** of the consolidated research report
`research:202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine__final.md`:
extracting the pure-Rust snippet engine already isolated inside `sase-org/sase-core`
into a standalone public two-crate Rust repository (`bbugyi200/snipstop`, containing
library crate `snipstop-core` and CLI binary `snipstop`), backed by a scoped XDG YAML
1.2 catalog, an atomic comment- and `# keep-sorted`-preserving editor, a versioned
UTF-16 JSON wire export for `bobs-org/bob-mac-capture`, a VS Code `.code-snippets`
export for Neovim/editors, a deterministic `sase.yml` migrator, cross-language golden
vectors, Diátaxis documentation, cross-platform CI, and automated `release-plz` + binary
release workflows.

This epic is the **first independently landable epic** of a four-epic rollout. It
delivers a complete, tested, publishable v0.1.0 repository and CLI without modifying
`sase-core`, `sase`, `chezmoi`, or `bob-mac-capture` yet. Subsequent integration epics
are sequenced in [Follow-up Epics](#follow-up-epics) below.

## Verified Ground Truth & Code Discrepancies

All load-bearing claims from the research report were verified against the target
repositories (`sase-org/sase-core`, `sase-org/sase`, `chezmoi`,
`bobs-org/bob-mac-capture`, and `bobs-org/bob-cli`). Key verified facts and code-level
nuances that directly govern this epic:

1. **Extraction seam in `sase-core`:** `crates/sase_core/src/snippet_catalog.rs` (1,099
   lines), `snippet_session.rs` (1,242 lines), and `snippet_variables.rs` (216 lines)
   total 2,557 lines under `edition = "2021"` and `rust-version = "1.89"`.
   `serde-saphyr` also targets YAML 1.2 with MSRV `1.89`, so keeping
   `rust-version = "1.89"` on `snipstop-core` preserves exact toolchain compatibility
   for `sase-core` in Epic 2.
2. **Literal `#[a__b]` bug confirmed:** `snippet_catalog.rs` currently imports
   `find_matching_bracket_for_args` and `parse_macro_reference_body` from
   `crate::editor::macro_args`, where `parse_macro_calls` rewrites `__` to `/` (line
   77), breaking literal `#[a__b]` resolution. `snipstop-core` implements its own
   decoupled bracket/argument parser and resolves `#[a__b]` literally.
3. **Live `sase.yml` corpus details (code-verified nuances):**
   - `chezmoi/home/dot_config/sase/sase.yml` contains **124** `ace.snippets` entries
     (`100` single-line portable + `2` multiline code fences `cb`/`cbb` + `22`
     SASE-only) and **6** `macros:` entries with `snippet:` (`bea`, `beau`, `nvim`,
     `perf`, `rchat`, and `prs/compare -> prs`).
   - **Code detail vs. report:** `prs/compare` declares its typed parameters under
     singular **`input:`** (not plural `inputs:`). `migrate --from-sase` MUST inspect
     both `input` and `inputs` keys on `macros:` entries to distinguish zero-input prose
     macros from parameterized macros.
   - **Code detail vs. report:** Among the 102 portable `ace.snippets` entries, **38**
     use tabstops (`36` single-line + `2` multiline `cb`/`cbb`).
   - **Code detail vs. report:** `sase_core::snippet_session::plan_snippet_expansion`
     currently tracks only zero-width scalar offsets and appends `$0` at the end even
     when the last numbered stop already ends at `text.chars().count()`. `snipstop-core`
     adds `PlannedStop { index, location, length }`,
     `OffsetEncoding::{Scalar, Utf8, Utf16}`, and coalesced exit-stop semantics while
     preserving a backwards-compatible scalar wrapper for `sase-core`.
   - **Code detail vs. report (for Epic 3 awareness):** `CaptureSnippetResolver.swift`
     currently resides at `Sources/BobMacCapture/CaptureSnippetResolver.swift` (AppKit
     target) rather than `Sources/CaptureCore/`. Epic 1's `fixtures/golden_vectors.json`
     and `schema_version: 1` UTF-16 JSON wire format remain unchanged and ready for
     `CaptureCore` in Epic 3.
4. **Public repository hygiene:** `bbugyi200/snipstop` is a public repository. Zero
   personal trigger names (`hi`, `iagree`, `logp`, `rctxp`, `rchat`, `bea`, `beau`),
   personal vault paths (`~/bob`), or private plugins (`sase-google`) may appear in its
   source code, checked-in tests, fixtures, or docs. `migrate --from-sase` uses general
   structural classification plus explicit `--sase` / `--global` CLI overrides; live
   verification against `chezmoi`'s `sase.yml` runs externally as a Phase 4 acceptance
   check only.

## Adopted Report Defaults (Remaining Open Questions)

The top 5 reviewer decisions are embedded in frontmatter `decisions:`. The remaining 9
open questions from the research report adopt the report's recommended defaults
directly:

| Report Q | Topic                          | Adopted baseline                                                                                                                                                                 |
| -------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Q2       | Default Git branch             | `main` from initial commit (checked in `repo-bootstrap` and CI/release triggers).                                                                                                |
| Q4       | Chezmoi write behavior         | Optional `settings.chezmoi` (default `false` in schema/`init`; writes plain `~/.local/share/chezmoi/home/dot_config/...` atomically + scoped `chezmoi apply`, refusing `.tmpl`). |
| Q7       | Multiline fences (`cb`, `cbb`) | Kept in global `snippets:` for SASE, CLI, and Neovim; excluded from `--profile capture` via `single_line: true` (reported by `check --profile capture`).                         |
| Q9       | Em dash (`--` → `—`)           | Support opt-in `match: suffix` in `snipstop-core` (plus `--add-em-dash` in `migrate`), while Epic 3 keeps `--` → `—` hardcoded in `CaptureCore` as zero-install fallback.        |
| Q10      | Mac Capture boundary           | Warm UTF-16 JSON snapshot (`export --profile capture --format json --offsets utf16`) + `fixtures/golden_vectors.json` keeping `bob-mac-capture` pure Swift; no Rust FFI crate.   |
| Q11      | Capture `Escape` behavior      | Owned by Epic 3: closes `Ctrl-G S` if open, otherwise hides panel while retaining the active tabstop session with the draft.                                                     |
| Q12      | `#{project}` in Capture v1     | Not inferred from `@route` in v1; `--profile capture` excludes entries with non-empty transitive `required_vars` and reports them in `check --profile capture`.                  |
| Q13      | Template syntax additions      | Support `${1:default}` placeholder defaults (single-visit for repeated `$1`) AND fix literal `#[a__b]` trigger resolution.                                                       |
| Q14      | Standalone TUI (`browse`)      | Deferred to Follow-up Epic 4; Epic 1 ships the complete non-interactive CLI.                                                                                                     |

**Memory carve-out:** Epic 1 makes zero edits to SASE memory files or any `AGENTS.md`.
Removing the obsolete manual-mirror mandate in `chezmoi/home/dot_config/sase/AGENTS.md`
belongs to Follow-up Epic 4 under an explicit `/sase_memory_write` decision once Neovim
switches to `snipstop export --format vscode`.

## Decision Branches

> [!decision] package_name = snipstop Create `bbugyi200/snipstop` with library crate
> `snipstop-core`, binary `snipstop`, env var `SNIPSTOP_CONFIG`, project overlay
> `.snipstop.yml`, XDG dir `snipstop/`, crates.io trusted publishing in
> `release-plz.toml`, `[package.metadata.binstall]`, and optional
> `bbugyi200/homebrew-tap` formula automation.

> [!decision] package_name = snippy Create `bbugyi200/snippy` with library crate
> `snippy-core`, binary `snippy`, env var `SNIPPY_CONFIG`, project overlay
> `.snippy.yml`, and XDG dir `snippy/`. Set `git_only = true` and `publish = false` in
> `release-plz.toml`, omit crates.io trusted publishing and Homebrew tap automation, and
> distribute via GitHub Release archives and `cargo install --git` / `cargo binstall`.

> [!decision] config_format = yaml Store the catalog at
> `${XDG_CONFIG_HOME:-~/.config}/<name>/snippets.yml`. Parse as strict YAML 1.2 with
> `serde-saphyr` so unquoted keys like `n`, `no`, `on`, `off`, and `yes` remain string
> triggers. Implement `yaml_edit.rs` as a line-aware, comment- and
> `# keep-sorted`-preserving atomic YAML editor with automatic key quoting (`"--"`,
> `"no"`, `"on"`, `"off"`, etc.) and `|-` multiline block scalars.

> [!decision] config_format = toml Store the catalog at
> `${XDG_CONFIG_HOME:-~/.config}/<name>/snippets.toml`. Parse and edit with `toml_edit`
> preserving comments and key ordering in `toml_edit.rs` instead of `yaml_edit.rs`.
> Update `schemas/snippets.schema.json`, `init`, `migrate --from-sase`, and docs to emit
> TOML tables (`[settings]`, `[snippets]`, `[scopes.sase]`).

> [!decision] sase_scope_location = scopes_sase Include top-level `scopes:`
> (`scopes.sase`, `scopes.capture`, …) in the config schema with downward-only call
> invariants (`Global` may never call `Named(scope)`). `migrate --from-sase` emits
> SASE-only triggers under `scopes.sase:` so zero static snippets remain in `sase.yml`.

> [!decision] sase_scope_location = keep_in_sase Still support `scopes:` in the engine
> for general users, but have `migrate --from-sase` omit SASE-only triggers from
> `snippets.yml` (reporting them as retained in `sase.yml`) unless
> `--include-sase-scope` is explicitly passed.

> [!decision] macro_promotion `migrate --from-sase` promotes zero-input `macros:`
> entries with `snippet:` (neither `input:` nor `inputs:` present) by default
> (`--include-zero-input-macros` defaults `true`) and skips parameterized macros
> (`prs/compare`) with reason `parameterized_macro_overlay`.

> [!decision] macro_promotion = no `migrate --from-sase` defaults
> `--include-zero-input-macros` to `false`, migrating only `ace.snippets` entries and
> reporting all `macros:` entries with `snippet:` as retained in SASE's macro overlay.

> [!decision] capture_tab_mode = all Default `settings.capture.tab_mode` to `all` in the
> config schema, `init`, `migrate`, and the `schema_version: 1` Capture JSON export,
> marking multi-character global word triggers and `match: suffix` triggers as
> `direct_tab: true` (while single-letter word triggers default to `direct_tab: false`
> unless explicitly allowlisted).

> [!decision] capture_tab_mode = allowlist Default `settings.capture.tab_mode` to
> `allowlist` in the config schema, `init`, `migrate`, and the Capture JSON export,
> setting `direct_tab: true` only for `match: suffix` entries and triggers listed in
> `settings.capture.allowlist`.

---

## Phase 1: `repo-bootstrap` — Bootstrap Public Repository & Rust Workspace

**Size:** `small` | **Depends on:** none

### Objective

Create the new public GitHub repository `bbugyi200/<name>`, register it as an enabled
SASE project so subsequent phases can open it cleanly via `/sase_repo`, verify its
default branch is `main`, and commit the minimal compiling two-crate Rust workspace.

### Implementation Steps

1. **Preview and gate repository creation:**
   - Record `/sase_project` usage (`sase skill use sase_project --reason "..."`) and run
     `sase project create gh:bbugyi200/<name> --visibility public --description "One composable snippet engine for SASE, Bob Mac Capture, and the terminal" --check`.
   - If the repository does not yet exist on GitHub, stage a `/sase_gate` turn (schema
     version 3, `turn.workspace: inherit`) with options `create` and `reject`:
     - `create` executes
       `sase project create gh:bbugyi200/<name> --visibility public --description "One composable snippet engine for SASE, Bob Mac Capture, and the terminal" --yes --json`
       (omitting `--setup` so the project registers cleanly without requiring
       interactive `sase init` mid-epic).
     - `reject` emits `{"status":"rejected"}` and stops cleanly
       (`branches.reject.prompt: null`).
     - `turn.next` resumes in the same session to verify the default branch and commit
       the workspace scaffold.
   - If the repository already exists and is registered (idempotent retry), confirm via
     `sase project show <name>` and proceed directly.
2. **Open the repository and verify branch:**
   - Run `sase repo open <name> -r "Bootstrap Rust workspace skeleton"`.
   - Confirm the repository's default branch is `main`; rename and update the GitHub
     default branch if GitHub initialized a different name.
3. **Create workspace scaffold:**
   - `Cargo.toml`: workspace root (`resolver = "2"`, members `crates/<name>-core`,
     `crates/<name>`, `version = "0.1.0"`, `edition = "2021"`, `rust-version = "1.89"`,
     `license = "MIT OR Apache-2.0"`,
     `repository = "https://github.com/bbugyi200/<name>"`, workspace dependencies
     including `serde`, `serde_json`, `serde-saphyr` [or `toml_edit` per
     `config_format`], `schemars`, `thiserror`, `sha2`, `hex`, `tempfile`, `clap`,
     `clap_complete`, `similar` [for unified diffs], and `[profile.release]` with
     `lto = "thin"`, `codegen-units = 1`).
   - `rust-toolchain.toml`: pinned stable channel with `rustfmt` and `clippy`
     components.
   - `LICENSE-MIT`, `LICENSE-APACHE`, `.gitignore`, `deny.toml` (permissive license
     allowlist
     - advisory/ban checks).
   - `crates/<name>-core/Cargo.toml` and `crates/<name>-core/src/lib.rs` (zero TTY,
     `clap`, or network dependencies; compiles with module declarations ready for Phase
     2).
   - `crates/<name>/Cargo.toml` and `crates/<name>/src/main.rs` (minimal `--version` /
     `--help` entrypoint; include `[package.metadata.binstall]` when
     `package_name = snipstop`).
   - `justfile` with initial `fmt`, `fix`, `lint`, `test`, and `check` recipes.

### Verification

- `just check` (`cargo fmt --all -- --check`,
  `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`)
  exits `0` inside the opened `<name>` checkout.
- `git branch --show-current` equals `main`.
- Commit the opened `<name>` repository via `/sase_final`.

---

## Phase 2: `core-engine` — Core Composition, Variables, Session & Golden Vectors

**Size:** `medium` | **Depends on:** `repo-bootstrap`

### Objective

Extract `sase-core`'s 2,557-line snippet engine into `crates/<name>-core` with clean
module boundaries, fix the `#[a__b]` literal resolution bug, add scoping and transitive
variable analysis, add `${1:default}` placeholders and `match: suffix`, add
UTF-8/UTF-16/scalar expansion planning with coalesced `$0`, add fuzzy lookup, and author
the canonical cross-language `fixtures/golden_vectors.json` test suite.

### Implementation Steps

1. **Inspect extraction sources read-only:**
   - Open `gh:sase-org/sase-core` via `/sase_repo` (read-only) and review
     `crates/sase_core/src/snippet_catalog.rs`, `snippet_session.rs`,
     `snippet_variables.rs`, and `editor/macro_args.rs` (argument/bracket rules only).
   - Open `<name>` via `/sase_repo`.
2. **Implement `crates/<name>-core/src/variables.rs`:**
   - Extract `substitute_snippet_variables` (`#{[A-Za-z_][A-Za-z0-9_]*}` with `$` → `\$`
     escaping on substituted values).
   - Add `extract_direct_variables(template: &str) -> BTreeSet<String>` and graph-level
     transitive `required_vars` propagation across `#[...]` call edges (so `repic`
     calling `#[epic]` inherits `project`, T5).
3. **Implement `crates/<name>-core/src/catalog.rs`:**
   - Define `MatchMode` (`Word` default `[A-Za-z0-9_]+`, `Suffix` non-empty
     non-whitespace punctuation without control chars), `SnippetScope` (`Global`,
     `Named(String)`), `SnippetDefinition`, `ComposedCatalog`, `SnippetCall`,
     `SnippetDiagnostic`, and trigger validation.
   - Write a self-contained bracket/argument parser for `#[trigger]`,
     `#[trigger(a, b)]`, and `#[trigger:val]` preserving quoting, escaping, and nested
     brackets while resolving `#[a__b]` **literally** to trigger `a__b` (never rewriting
     `__` to `/`).
   - Implement composition with cycle detection, explicit **recursion depth cap** (32)
     and **expanded output size cap** (64 KiB) to neutralize amplification bombs, and
     runtime initial-capital alias generation (honoring global `capitalize_aliases` and
     per-entry `capitalize: false`, skipping non-letter triggers like `--`).
   - Enforce static invariants in `diagnostics`: `invalid_trigger`, `missing_target`,
     `direct_cycle`, `indirect_cycle`, `scope_violation` (forbidding `Global` entries
     from calling any `Named(scope)` entry directly or via alias), and
     `unguarded_variable` (flagging `Global` entries with non-empty transitive
     `required_vars`).
   - Provide a backwards-compatible helper
     `compose_snippet_catalog(&BTreeMap<String, String>)` matching `sase-core`'s flat
     catalog entry point for clean Epic 2 adoption.
4. **Implement `crates/<name>-core/src/session.rs`:**
   - Define `OffsetEncoding::{Scalar, Utf8, Utf16}`,
     `PlannedStop { index, location, length }`, and
     `RichExpansionPlan { text, stops, exit, encoding }`.
   - Parse bare `$N`, escaped `\$`, and `${N:default}` (with `\\`, `\}`, `\$` escaping
     inside default text; single-visit semantics for repeated `$N`).
   - Implement **coalesced exit stop**: when no explicit `$0` precedes the end and the
     final numbered stop ends at `exit`, omit a duplicate trailing stop so `Tab`
     finishes cleanly without a dead keypress.
   - Support continuation-line indentation updating `location` accurately for `Scalar`,
     `Utf8`, and `Utf16` encodings.
   - Extract the nested `SnippetSessionState` (`SNIPPET_SESSION_SCHEMA_VERSION = 1`,
     `MAX_SESSION_DEPTH = 8`, `expand`, `advance`, `retreat`, `apply_edit`, `clear`,
     `apply_session_event`), extending `SnippetStop` with
     `#[serde(default)] pub length: usize` and preserving a flat scalar compatibility
     helper `plan_snippet_expansion` for Epic 2.
5. **Implement `crates/<name>-core/src/lookup.rs`:**
   - Implement ordered lookup: exact match → generated alias → unique prefix → bounded
     edit distance ("did you mean", up to 3 suggestions).
6. **Create `fixtures/golden_vectors.json` and tests:**
   - Author canonical synthetic cross-language test vectors covering: plain text,
     multi-stop `$1`/`$2`/`$0`, `${1:default}` defaults and escapes, coalesced vs.
     distinct exit stops, supplementary-plane emoji & ZWJ sequences (`🧭 $1 → $2.`
     verifying Scalar `[2, 5, 6]`, UTF-16 `[3, 6, 7]`, and UTF-8 offsets),
     `match: suffix` (`--` → `—`), literal `#[a__b]` resolution, nested session
     push/advance/retreat/sticky edit remapping, and scope/variable diagnostics.
   - Add unit tests asserting every vector in `fixtures/golden_vectors.json`, plus
     fuzz-style property tests covering cyclic/deep/amplifying graphs and random
     Unicode + emoji UTF-16 offset invariance (`offset <= text.encode_utf16().count()`).

### Verification

- `just check` passes with zero warnings inside the opened `<name>` checkout.
- All golden vectors and Unicode/graph stress tests pass.
- Commit the opened `<name>` repository via `/sase_final`.

---

## Phase 3: `config-io-export` — Config, Atomic Editor, Exporters, Migration & Schema

**Size:** `medium` | **Depends on:** `core-engine`

### Objective

Build the complete configuration, persistence, export, migration, and JSON Schema layer
in `crates/<name>-core` so `snipstop` can load scoped catalogs, perform comment- and
`# keep-sorted`-preserving atomic edits (including inbound call-site rewrites on `mv`),
emit `schema_version: 1` Capture JSON / VS Code / Markdown exports, and
deterministically migrate legacy `sase.yml` files.

### Implementation Steps

1. **Inspect legacy SASE persistence conventions read-only:**
   - Open `sase` via `/sase_repo` (read-only) and review
     `src/sase/macro/snippet_config_yaml.py` and `src/sase/macro/write_targets.py` for
     `# keep-sorted` insertion, blank-line gap preservation, SHA-256 stale-write checks,
     and chezmoi plain-file redirection rules.
   - Open `<name>` via `/sase_repo`.
2. **Implement `crates/<name>-core/src/config.rs`:**
   - Resolve config path identically on Linux and macOS: explicit `--config` →
     `$SNIPSTOP_CONFIG` (or `$SNIPPY_CONFIG`) →
     `${XDG_CONFIG_HOME:-~/.config}/<name>/snippets.yml` (or `.toml` per
     `config_format`).
   - Deserialize strictly as YAML 1.2 via `serde-saphyr` (verifying unquoted `n`, `no`,
     `on`, `off`, `yes` stay string keys) into typed `ConfigFile` (`version: 1`,
     `settings`, `snippets`, `scopes`) deriving `schemars::JsonSchema`.
   - Support shorthand string entries (`fe: "for example"`) and object entries
     (`{ body, match, capitalize, description, direct_tab }`), plus
     `settings.capitalize_aliases` (default `true`), `settings.chezmoi` (default
     `false`), and `settings.capture` (`tab_mode: all | allowlist | off`, default per
     `capture_tab_mode`, plus `allowlist`).
   - Support explicit **opt-in** project overlay (`.<name>.yml` loaded ONLY when
     `project_dir: Option<&Path>` is explicitly passed; never auto-discovered from cwd).
   - Implement `HostProfile::Capture` (`--profile capture`): loads `snippets:` +
     optional `scopes.capture:`, enforces `single_line: true`, enforces
     `required_vars.is_empty()`, marks single-letter `match: word` triggers as
     `direct_tab: false` unless explicitly allowlisted, honors
     `settings.capture.tab_mode`, and returns a structured `ProfileFilterReport` naming
     every omitted global entry and its exact reason.
   - Support optional chezmoi source-file write redirection: when
     `settings.chezmoi == true` and the target path lives under `$HOME` with an existing
     plain source file at `~/.local/share/chezmoi/home/dot_config/...`, write atomically
     to that source file (refusing `.tmpl` files with a clear error) and run scoped
     `chezmoi apply <target>`.
3. **Implement `crates/<name>-core/src/yaml_edit.rs`** (or `toml_edit.rs` per
   `config_format`):
   - Line-aware minimal-diff mutator for `snippets:` and `scopes.<name>:` sections:
     preserves comments, `# keep-sorted start/end` blocks, blank-line conventions, and
     unrelated formatting; emits `|-` strip-chomped scalars for multiline templates and
     quotes YAML-ambiguous/punctuation keys (`"--"`, `"no"`, `"on"`, `"off"`, `"yes"`,
     `"true"`, `"false"`, `"null"`).
   - Implement SHA-256 content-digest guard + atomic write (write temp file in parent
     directory, `sync_all`, atomic rename) returning a typed `ConfigConflictError` on
     digest mismatch.
   - Implement graph-aware mutations with unified diff previews (`--dry-run`):
     - `plan_upsert` (pre-validates candidate graph, scope invariants, and trigger
       syntax).
     - `plan_remove` (blocks when inbound `#[...]` callers exist unless `force = true`).
     - `plan_move` (renames trigger AND rewrites all inbound `#[old]` / `#[Old]` call
       sites across global and scoped templates preserving arguments and casing; or
       moves an entry across scopes after checking downward-only scope invariants).
4. **Implement `crates/<name>-core/src/export.rs`:**
   - `export_json` (`schema_version: 1`): emits deterministic JSON containing
     `schema_version`, `profile`, `revision` (`sha256:<hex>`), `tab_mode`, and sorted
     `entries` (`trigger`, `canonical`, `match`, `text`, `stops_utf16` / `stops_utf8` /
     `stops_scalar`, `exit_utf16` / `exit_utf8` / `exit_scalar`, `direct_tab`,
     `description`). Enforces UTF-16 offset bounds assertions in tests.
   - `export_vscode`: emits valid VS Code `.code-snippets` JSON converting `$N` and
     `${N:default}`, escaping literal `$` as `\$`, ready for Neovim `LuaSnip` and VS
     Code.
   - `export_markdown`: emits clean Markdown table documentation of a resolved catalog.
5. **Implement `crates/<name>-core/src/migrate.rs`:**
   - Parse legacy `sase.yml` (`ace.snippets` and, per `macro_promotion`, zero-input
     `macros:` with `snippet:` checking **both** singular `input:` and plural `inputs:`
     so parameterized macros like `prs/compare` are cleanly skipped as
     `parameterized_macro_overlay`).
   - Classify triggers deterministically using general structural rules only (zero
     personal trigger names in code): transitive `required_vars` → `scopes.sase`, Jinja
     `{%`/`{{` → `scopes.sase`, SASE `%directive` or standalone `#macro` outside
     backticks → `scopes.sase`, multiline Markdown fences without SASE syntax → global
     `snippets:`, plus caller `--sase` / `--global` overrides and optional
     `--add-em-dash` (`"--"` → `"—"`).
   - Emit valid formatted `snippets.yml` with `# yaml-language-server` header and
     `# keep-sorted start/end` markers plus a structured `MigrationReport`.
6. **Generate `schemas/snippets.schema.json`:**
   - Emit deterministic JSON Schema via `schemars` and add a workspace test verifying
     `schemas/snippets.schema.json` matches the live schema output byte-for-byte.

### Verification

- `just check` passes with unit tests covering YAML 1.2 boolean-like keys (`n`, `no`,
  `on`, `off`), `# keep-sorted` round-trips, SHA-256 concurrent-write conflicts, `mv`
  inbound call-site rewriting, `--profile capture` filtering, `vscode` export escaping,
  synthetic `sase.yml` migration (with both `input:` and `inputs:` macros), chezmoi
  plain-file vs `.tmpl` handling, and JSON Schema zero-drift validation.
- Commit the opened `<name>` repository via `/sase_final`.

---

## Phase 4: `cli-binary` — Standalone CLI, Terminal Styling & Acceptance Suite

**Size:** `medium` | **Depends on:** `config-io-export`

### Objective

Implement the complete standalone native CLI (`crates/<name>/`) with all 15 verbs,
editorial terminal styling, strict `NO_COLOR` / non-TTY / `--json` contracts, documented
exit codes, packaged clean-`HOME` smoke tests, and live dry-run acceptance verification
against the real SASE catalog and `bob capture-parse`.

### Implementation Steps

1. **Open `<name>` via `/sase_repo`.**
2. **Implement CLI command surface (`crates/<name>/src/main.rs` & `commands/`):**
   - Global flags: `-c/--config <PATH>`, `--project-dir <ROOT>`, `--no-color`, `--json`.
   - Default action with no subcommand runs `list`.
   - Subcommands:
     - `list [QUERY] [-s/--scope SCOPE] [-p/--profile PROFILE] [-d/--search-body] [--aliases]`
     - `show <TRIGGER> [-s/--scope SCOPE]` (raw, composed, preview, aliases, `match`,
       transitive `required_vars`, `CALLS`, `CALLED BY`, source layer)
     - `expand <TRIGGER> [ARGS...] [-s/--scope SCOPE] [--var KEY=VAL]... [--copy]` (raw
       stdout with **no trailing newline**; clipboard copy via native platform utility
       when `--copy` is set)
     - `render [FILES...] [-s/--scope SCOPE] [--var KEY=VAL]...` (Unix filter expanding
       inline `#[trigger]` / `#[trigger(args)]` from stdin or files)
     - `add <TRIGGER> [BODY] [--scope SCOPE] [--match word|suffix] [--no-capitalize] [--description TEXT] [--force] [--dry-run] [--expected-digest SHA]`
       (supports `-` stdin body)
     - `edit <TRIGGER> [--scope SCOPE] [--dry-run]` (`$VISUAL`/`$EDITOR` on scratch
       copy, validates before applying, re-prompts interactively or fails cleanly
       non-interactively)
     - `rm <TRIGGER> [--scope SCOPE] [--force] [--dry-run]`
     - `mv <OLD> <NEW> [--from-scope SCOPE] [--to-scope SCOPE] [--dry-run]`
     - `check [-s/--scope SCOPE] [-p/--profile PROFILE] [--strict]`
     - `graph [TRIGGER] [-s/--scope SCOPE] [--format ascii|mermaid|json]`
     - `export [--format json|vscode|markdown] [-s/--scope SCOPE] [-p/--profile PROFILE] [--offsets utf16|utf8|scalar] [-o/--output PATH]`
     - `migrate --from-sase <PATH> [--sase TRIGGERS] [--global TRIGGERS] [--add-em-dash] [--include-zero-input-macros] [-o/--output PATH] [--dry-run]`
     - `init [--force] [--path PATH]` (writes a clean synthetic starter catalog with
       zero personal paths)
     - `doctor` (checks config, schema version, chezmoi link, and host integration
       status)
     - `completions <SHELL>` (`bash`, `zsh`, `fish`, `elvish`, `powershell`)
   - Enforce documented exit codes everywhere: `0` ok, `1`
     check/validation/refused-delete failure, `2` usage/not-found/IO/parse error, `3`
     concurrent-write SHA-256 digest conflict.
   - Add a deterministic CLI-reference Markdown renderer over the `clap::Command` tree
     for Phase 5's `just docs-gen` / `just docs-check`.
3. **Implement `crates/<name>/src/style.rs`:**
   - Editorial hairline tables (thin rules, zero heavy ASCII box cages), semantic token
     highlighting (bold triggers, dim scope pills, warm amber `$1`/`${1:…}` tabstops,
     cyan `#[call]` splices, magenta `#{var}` tokens, `↵` newline glyphs in compact
     rows), colored unified diffs, and strict `NO_COLOR` / non-TTY plain output
     compliance.
4. **Add comprehensive CLI integration tests (`crates/<name>/tests/`):**
   - Clean-`HOME` end-to-end smoke tests exercising every subcommand (`init`, `add`,
     `list`, `show`, `expand`, `render`, `edit` via fake `$EDITOR` script, `mv` with
     inbound caller rewriting, `rm` blocked vs `--force`, `check`, `graph`, `export`,
     `migrate`, `doctor`, `completions`).
   - Concurrent-write digest conflict test asserting exit code `3`.
   - `NO_COLOR` and piped non-TTY tests verifying zero ANSI escape sequences and exact
     no-trailing-newline `expand` stdout.
   - `--json` contract tests across every verb.
5. **Run external live-corpus dry-run acceptance check (read-only; nothing committed to
   `<name>`):**
   - Open `chezmoi` read-only via `/sase_repo`.
   - Run the compiled binary:
     `migrate --from-sase <chezmoi>/home/dot_config/sase/sase.yml --sase x,hi,iagree,logp,rctxp,rchat --add-em-dash -o <temp>/snippets.yml`
     (adjusting flags if non-default decisions were selected).
   - Verify exact partition (`105` single-line global + `2` multiline global
     `cb`/`cbb` + `23` `scopes.sase`, `prs/compare` skipped as parameterized macro
     overlay), `check --scope sase` exits `0`, `check --profile capture` exits `0`
     reporting `cb`/`cbb` as multiline-filtered,
     `export --profile capture --format json --offsets utf16` emits `105` canonical
     entries (`209` spellings) with valid UTF-16 bounds, and every exported single-line
     expansion parses cleanly through `bob capture-parse -f json` with zero diagnostics
     or item splits. Remove `<temp>`.

### Verification

- `just check` passes with zero warnings inside the opened `<name>` checkout.
- Live-corpus dry-run and `bob capture-parse` acceptance check passes completely.
- Commit the opened `<name>` repository via `/sase_final`.

---

## Phase 5: `docs-ci-release` — Documentation, CI & Release Automation

**Size:** `medium` | **Depends on:** `cli-binary`

### Objective

Complete the public repository with crisp Diátaxis documentation, auto-generated CLI
reference and schema drift checks, cross-platform GitHub Actions CI (Linux + macOS +
MSRV `1.89` + `cargo-deny`), and `release-plz` + binary archive + binstall/Homebrew tap
release workflows ready to tag `v0.1.0`.

### Implementation Steps

1. **Inspect workflow conventions read-only:**
   - Open `bob-cli` and `gh:sase-org/sase-core` via `/sase_repo` (read-only) to reuse
     their exact pinned GitHub Actions SHAs (`actions/checkout`, `Swatinem/rust-cache`,
     `taiki-e/install-action`, `taiki-e/upload-rust-binary-action`) and `release-plz`
     patterns.
   - Open `<name>` via `/sase_repo`.
2. **Write `README.md` and `docs/`:**
   - `README.md`: crisp 60-second walkthrough (problem statement, install via Homebrew /
     `cargo binstall` / `cargo install` / GitHub Releases, quickstart commands, Mermaid
     architecture diagram, link index to `docs/`). Zero personal paths or private repos.
   - `docs/quickstart.md`
   - `docs/syntax.md` (tabstops `$1`, `${1:default}`, `$0`, coalesced exit stops,
     `#[trigger(args)]` composition, literal `#[a__b]`, `#{var}`,
     `match: word | suffix`, capitalized aliases, explicit differences from VS Code
     snippets)
   - `docs/scopes-and-profiles.md` (`snippets:` vs `scopes:`, downward-only references,
     transitive `required_vars`, `--profile capture`, opt-in `--project-dir`,
     `settings.chezmoi`)
   - `docs/cli-reference.md` (auto-generated from `clap` command tree; checked
     drift-free in CI)
   - `docs/integrations.md` (SASE / `sase-core`, Bob Mac Capture warm UTF-16 JSON
     snapshot, Neovim `LuaSnip` / VS Code `.code-snippets`, shell completions)
   - `docs/wire-contract.md` (`schema_version: 1` JSON export schema, UTF-16 offset
     guarantees, `revision` digest, fallback rules)
3. **Finalize `justfile`:**
   - `fmt`, `fix`, `lint`, `test`, `schema` (regenerate `schemas/snippets.schema.json`),
     `docs-gen` (regenerate `docs/cli-reference.md`), `docs-check` (assert schema and
     `docs/cli-reference.md` are drift-free and internal doc links resolve), `deny`
     (`cargo deny check`), and `check` (canonical local + CI gate).
4. **Add `release-plz.toml` and `.github/workflows/`:**
   - `release-plz.toml`: Conventional Commits changelog groups (`Breaking`, `Added`,
     `Fixed`, `Performance`, `Reverted`), publishing `<name>-core` then `<name>` to
     crates.io via trusted publishing (or `git_only = true`, `publish = false` when
     `package_name = snippy`), tagging `v{{ version }}` on the CLI crate and
     `<name>-core-v{{ version }}` on the core crate.
   - `.github/workflows/ci.yml`: triggers on `push` to `main` and `pull_request`:
     - `lint-and-drift` (`ubuntu-latest`): `cargo fmt --all -- --check`,
       `cargo clippy --workspace --all-targets -- -D warnings`, `just docs-check`,
       `cargo deny check`.
     - `test` (`ubuntu-latest` + `macos-latest`):
       `cargo test --workspace --no-fail-fast`.
     - `msrv` (`ubuntu-latest`, toolchain `1.89`):
       `cargo check --workspace --all-targets` and `cargo test --workspace`.
   - `.github/workflows/release.yml`: `release-plz` PR + release/publish workflow with
     `id-token: write` for crates.io trusted publishing (when
     `package_name = snipstop`), chaining into `release-binaries.yml` on new release
     tags.
   - `.github/workflows/release-binaries.yml`: reusable `workflow_call` +
     `workflow_dispatch` using pinned `taiki-e/upload-rust-binary-action` building
     archives, SHA-256 checksums, and shell completions for `aarch64-apple-darwin`,
     `x86_64-apple-darwin`, `x86_64-unknown-linux-gnu`, and `aarch64-unknown-linux-gnu`,
     smoke-testing `<name> --version`, plus a conditional Homebrew tap formula update
     job for `bbugyi200/homebrew-tap` (gated on `package_name = snipstop` and presence
     of `secrets.HOMEBREW_TAP_TOKEN` so releases never fail before tap credentials are
     set).

### Verification

- `just check` passes cleanly inside `<name>`.
- `cargo package --list -p <name>-core` and `cargo package --list -p <name>` succeed
  with clean file lists (plus `cargo package --workspace --no-verify --allow-dirty` dry
  check).
- Hygiene audit confirms zero personal paths, hostnames, or personal trigger names
  anywhere in tracked files (`git grep`).
- Commit the opened `<name>` repository via `/sase_final` and note the optional human
  post-epic follow-ups (configuring crates.io trusted publishing, `HOMEBREW_TAP_TOKEN`,
  and optional `sase project add gh:bbugyi200/<name> --setup` if dedicated sidecars are
  desired).

---

## Follow-up Epics (Out of Scope Here)

Once Epic 1 lands and tags `v0.1.0`, schedule these three independent follow-up epics:

1. **Epic 2 — Rewire `sase-core`, `sase`, and `chezmoi` catalog (`+sase` / `chezmoi`):**
   Depend on `snipstop-core` in `sase-core`, replace both Python `sase.snippet.catalog`
   and Rust `macro_catalog::loader_sources::load_user_snippets` +
   `sase_macro_lsp::catalog_cache`, retarget SASE TUI (`gt`/`gT`/`gX`) and
   `sase snippet` mutations to `snipstop-core`'s atomic writer with a Scope toggle,
   commit `~/.config/snipstop/snippets.yml` in `chezmoi`, and retire `ace.snippets` /
   `ace.snippet_config_path` from `sase.yml` (keeping the read-only runtime macro
   overlay for parameterized macros like `prs/compare -> prs`, plus a one-release
   `sase doctor` migration hint).
2. **Epic 3 — Integrate `bobs-org/bob-mac-capture` (Swift / macOS):** Move and
   generalize `CaptureSnippetResolver` (currently in
   `Sources/BobMacCapture/CaptureSnippetResolver.swift`) into `CaptureCore` alongside
   `SnipstopExecutableResolver`, `SnipstopCatalogStore`, and pure-Swift
   `CaptureSnippetSession` verified against `fixtures/golden_vectors.json` under Linux
   `just portable-check`; wire prose-safe `Tab`/`Shift-Tab`, single-step `⌘Z` Undo, the
   calm `⇥ 1/N` footer capsule, the `Ctrl-G S` (`Insert Snippet…`) auxiliary card,
   `Escape` session retention, zero-install `--` → `—` fallback, and macOS hosted
   AppKit + `bench_capture` signpost latency gates.
3. **Epic 4 — Retire Neovim Manual Mirror, Public Research Links & Optional TUI
   (`chezmoi` / `snipstop`):** Load `snipstop export --format vscode` via
   `luasnip.loaders.from_vscode`, prune duplicated static prose snippets from
   `chezmoi/home/dot_config/nvim/lua/bb_utils/_snip_utils.lua`, remove the obsolete
   manual-mirror rule in `chezmoi/home/dot_config/sase/AGENTS.md` (under an explicit
   `/sase_memory_write` decision), add two-way public research links per
   `public_research_links.md`, and evaluate an optional `snipstop browse` (`ratatui`)
   TUI.
