---
tier: epic
title: Complete the Snipstop migration across SASE, Bob Mac Capture, and Neovim
goal:
  One shared ~/.config/snipstop/snippets.yml catalog powers SASE, Bob Mac Capture, and
  Neovim LuaSnip with zero snippet downtime; three parallel xlarge child epics land
  tested, inert code unattended and four cumulative rollout gates own every host install
  and live chezmoi cutover
decisions:
  child_plans:
    ask:
      Should each xlarge phase's child epic plan auto-approve with its defaults under
      standard autonomy?
    choices:
      auto:
        Child epics start immediately and land inert; human review focuses on the four
        live rollout gates
      review:
        Each xlarge planner narrows to %auto:tale so its child epic pauses at
        EpicApproval for review
    default: auto
    why:
      No child epic can mutate live $HOME or global installs without a rollout gate,
      matching sase-1yx.
    answer: auto
  sase_core_dep:
    ask:
      May sase-core pin snipstop-core by public HTTPS git revision if v0.1.0 is not yet
      on crates.io?
    choices:
      auto_git_or_crates:
        Use crates.io "0.1" when published, otherwise pin public HTTPS git rev at the
        contract SHA
      crates_io_only:
        Pause sase-cutover behind a human gate until snipstop-core 0.1.0 is published on
        crates.io
    default: auto_git_or_crates
    why:
      sase-core has publish = false (git_only = true), keeping builds and Docker wheels
      unattended.
    answer: auto_git_or_crates
  mac_offline_policy:
    ask:
      If the Mac is asleep during rollout-sase, should ace.snippets remain in sase.yml
      until the Mac updates?
    choices:
      keep_fallback:
        Keep ace.snippets (ignored by upgraded SASE) until Mac updates, then sweep in
        rollout-finish
      retire_now:
        Remove ace.snippets from sase.yml as soon as athena and apollo pass 261-spelling
        parity
    default: keep_fallback
    why:
      Prevents a sleeping Mac from losing SASE snippets if chezmoi runs before sase
      upgrades.
    answer: retire_now
phases:
  - id: contract
    title: Contract · wait for dev-p, harden snipstop-core, and freeze contract manifest
    depends_on: []
    size: medium
    expect_commit: false
    description:
      "contract: wait for dev-p to close via /sase_monitor, verify or patch the
      out-of-order $2/$1 exit-coalescing bug and interactive UTF-16 session + ZWJ golden
      vectors in snipstop, dry-run live corpus parity (261 SASE / 209 Capture
      spellings), probe crates.io and host reachability, and post CONTRACT MANIFEST."
  - id: rollout-seed
    title: Go live 1 · install snipstop and seed additive snippets.yml
    depends_on:
      - contract
    size: small
    expect_commit: false
    description:
      "rollout-seed: generate and verify home/dot_config/snipstop/snippets.yml in a
      scratch chezmoi clone, gate installing snipstop across reachable hosts and
      committing snippets.yml additively (leaving sase.yml untouched), and post SEED
      MANIFEST."
  - id: sase-cutover
    title: Epic 1 · cut over sase-core, sase, and sase-nvim onto snipstop-core
    depends_on:
      - contract
    size: xlarge
    description:
      "sase-cutover: plan and land a child epic across sase-core, sase, and sase-nvim
      only; embed snipstop-core, replace legacy Rust/LSP/Python snippet engines and
      parsers, add TUI Scope toggle + Capture-eligibility badge + stale-digest safety,
      add sase doctor retired-config check, update docs and sase-nvim smoke fixtures,
      and emit ROLLOUT MANIFEST."
  - id: capture-integration
    title: Epic 2 · integrate snipstop into bob-mac-capture (Swift and AppKit)
    depends_on:
      - contract
    size: xlarge
    description:
      "capture-integration: plan and land a child epic in bob-mac-capture only; build
      pure-Swift CaptureCore resolver, background UTF-16 snapshot store, and
      CaptureSnippetSession replaying golden_vectors.json, wire prose-safe Tab/Shift-Tab
      with bob capture-parse veto, single-step Undo, 1/N footer pill, Ctrl-G S card,
      signposts, docs, green macos-26 CI, and emit ROLLOUT MANIFEST."
  - id: neovim-cutover
    title: Epic 3 · upgrade VS Code export and prepare Neovim LuaSnip cutover
    depends_on:
      - contract
    size: xlarge
    description:
      "neovim-cutover: plan and land a child epic upgrading snipstop export --format
      vscode (--vscode-scope, --exclude, default suffix omission, single-visit repeated
      stops, atomic --output), verifying LuaSnip load_standalone + _snip_utils.lua prune
      (keeping cb/cbb visual wrap and --) + 5-shim deletion in a scratch chezmoi clone,
      registering a git format-patch artifact, and emitting ROLLOUT MANIFEST."
  - id: public-links
    title: Public links · publish synthetic public research edition and reciprocal links
    depends_on:
      - sase-cutover
      - capture-integration
      - neovim-cutover
    size: medium
    description:
      "public-links: author a sanitized synthetic public research edition in
      dev--research, register bbugyi200/snipstop in 202612/public_repositories.md, add
      reciprocal links in snipstop README/docs and dev README, and pass all four
      public_research_links.md checks."
  - id: rollout-sase
    title: Go live 2 · upgrade SASE onto snipstop and retire ace.snippets
    depends_on:
      - sase-cutover
      - rollout-seed
    size: medium
    expect_commit: false
    description:
      "rollout-sase: cumulative gate reconciling any post-seed sase.yml edits into
      snippets.yml, upgrading sase, sase-core, sase-macro-lsp, and sase-nvim across
      reachable hosts, verifying 261-spelling parity, and retiring ace.snippets plus the
      5 promoted prose macros (or retaining fallback if Mac is asleep under
      mac_offline_policy)."
  - id: rollout-capture
    title: Go live 3 · sign and install Bob Mac Capture with snipstop on Mac
    depends_on:
      - capture-integration
      - rollout-seed
    size: small
    expect_commit: false
    description:
      "rollout-capture: cumulative Mac-only gate (parallel-safe with rollout-sase)
      preflighting install.sh --check-signing, ensuring snipstop and snippets.yml on
      Mac, building/signing/installing Bob Mac Capture.app, and verifying signpost
      latency budgets and missing-binary em-dash fallback with graceful sleep/keychain
      deferral."
  - id: rollout-finish
    title: Go live 4 · activate Neovim export, remove 5 shims, and run end-to-end proof
    depends_on:
      - neovim-cutover
      - public-links
      - rollout-sase
      - rollout-capture
    size: medium
    expect_commit: false
    description:
      "rollout-finish: cumulative final gate refreshing installed snipstop to the
      neovim-cutover SHA, applying the verified chezmoi patch artifact (LuaSnip
      load_standalone, _snip_utils.lua prune, 5-shim deletion) plus any deferred Mac or
      sase.yml sweep, and executing the cross-host create/edit/scope/delete acceptance
      proof."
proposed_by: bbugyi200.athena.research.79.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 09:48:37
status: wip
---

- **PROMPT:**
  [prompts/202612/snipstop_migration_umbrella.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/snipstop_migration_umbrella.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                               | Why                                                                                                                                                      |
| ------------ | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/snipstop_migration_umbrella/snipstop_migration_umbrella__final.md][1] | Consolidated research report recommending this two-track +dev umbrella epic, three parallel xlarge child epics, and additive multi-host chezmoi cutover. |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/snipstop_migration_umbrella/snipstop_migration_umbrella__final.md

<!-- sase:links:end -->

# Complete the Snipstop Migration Across SASE, Bob Mac Capture, and Neovim

`dev-p` is shipping `bbugyi200/snipstop` v0.1.0—the standalone Rust snippet engine and
CLI. This `+dev` umbrella epic completes the entire migration across every consumer
repository (`sase-core`, `sase`, `sase-nvim`, `bob-mac-capture`, `snipstop`, `chezmoi`,
`dev--research`, and `dev`) and every host (`athena`, `apollo`, and the Mac) so one
single source of truth (`~/.config/snipstop/snippets.yml`) drives SASE prompts, Bob Mac
Capture, and Neovim `LuaSnip` with zero snippet downtime.

**Two tracks, modeled on `sase-1yx` and adapted to a three-way parallel repo diamond:**

- **Build Track (unattended, inert):** After Phase 1 (`contract`) freezes `snipstop`,
  three `xlarge` child epics (`sase-cutover`, `capture-integration`, `neovim-cutover`)
  plan and land tested, inert code concurrently across 100% disjoint writable
  repositories, followed by `public-links` (`medium`). Nothing on the Build Track
  installs global binaries, installs `Bob Mac Capture.app`, or commits live
  `chezmoi/home/` changes.
- **Live Track (four cumulative human gates):** Four calm, plainly titled `/sase_gate`
  phases (`rollout-seed`, `rollout-sase`, `rollout-capture`, `rollout-finish`) own every
  global binary install, `~/Applications` bundle update, and `chezmoi` commit +
  `chezmoi update -a --force`. Because `rollout-seed` adds `snippets.yml` without
  touching `sase.yml`, un-upgraded or sleeping hosts never lose snippets, and SASE
  deletes all legacy engine code in one clean pass with zero runtime merging.

```mermaid
flowchart LR
  subgraph PRE["Foundation"]
    devp["dev-p · v0.1.0<br/>(running)"] ==>|"wait close"| con["contract · M<br/>freeze snipstop SHA"]
  end
  subgraph BUILD["Build Track · unattended, inert"]
    e1["sase-cutover · XL<br/>sase-core, sase, sase-nvim"]
    e2["capture-integration · XL<br/>bob-mac-capture"]
    e3["neovim-cutover · XL<br/>snipstop export + chezmoi patch"]
    pub["public-links · M<br/>public edition & index"]
    con --> e1
    con --> e2
    con --> e3
    e1 --> pub
    e2 --> pub
    e3 --> pub
  end
  subgraph LIVE["Live Track · cumulative /sase_gate"]
    g1{{"Go live 1 · S<br/>rollout-seed"}}
    g2{{"Go live 2 · M<br/>rollout-sase"}}
    g3{{"Go live 3 · S<br/>rollout-capture"}}
    g4{{"Go live 4 · M<br/>rollout-finish"}}
    con --> g1
    g1 --> g2
    g1 --> g3
    e1 --> g2
    e2 --> g3
    e3 --> g4
    pub --> g4
    g2 --> g4
    g3 --> g4
  end
```

---

## Where Things Stand (Verified 2026-12-18)

Every load-bearing claim from the lead research report
(`research:202612/snipstop_migration_umbrella/snipstop_migration_umbrella__final.md`,
snapshot `file:explicit:2304522beb0cd42f06dc0e57`) was checked against live beads and
opened repositories (`snipstop`, `sase`, `chezmoi`, `sase--plans`, `dev`).

### Live repository & bead ground truth

1. **`dev-p` predecessor state:** `dev-p.1`–`dev-p.3` are `CLOSED` at
   `bbugyi200/snipstop` commit `2818e27`; `dev-p.4` (CLI binary) and `dev-p.5`
   (docs/CI/release) are `IN_PROGRESS`. Epic `depends_on` accepts sibling phase slugs
   only, so Phase 1 (`contract`) waits for `dev-p` via `/sase_monitor` rather than
   re-nesting or duplicating `dev-p`.
2. **Three verified post-`dev-p.3` contract gaps at `snipstop 2818e27`:**
   - `crates/snipstop-core/src/session.rs:126` checks `stops.values().any(...)` instead
     of checking the last stop in visit order (`stops.last_key_value()`), dropping the
     final `index: 0` exit stop on out-of-order templates such as `"$2 / $1"` (already
     logged as Note #1 on `dev-p`).
   - `fixtures/golden_vectors.json` (126 lines) has 8 static expansion cases and 3
     catalog cases, with zero interactive UTF-16 `session` edit/advance/retreat/nesting
     traces and zero ZWJ emoji (`👨‍👩‍👧‍👦`) vectors.
   - `crates/snipstop-core/src/export.rs:156` (`VsCodeSnippet`) omits `scope`, exports
     `MatchMode::Suffix` (`--` → `—`) unconditionally, and mirrors repeated `$1` stops
     instead of emitting Snipstop's single-visit literal semantics.
   - `contract` verifies whether `dev-p.4`/`dev-p.5` already resolved the first two and
     lands one surgical commit in `snipstop` if not; `neovim-cutover` is the sole
     Build-Track writer of `export.rs` after `contract` freezes.
3. **`sase-core`, `sase`, and `sase-nvim` footprint:**
   - `sase-core` declares `publish = false` / `git_only = true` (`release-plz.toml`),
     uses `cargo hakari` (`sase_workspace_hack`), and builds manylinux wheels in Docker
     without private auth. `bbugyi200/homebrew-tap` does not exist yet (404).
   - `sase` carries `sase-core-revision.txt`,
     `src/sase/doctor/checks_config_retired.py`,
     `src/sase/macro/snippet_config_yaml.py`, `src/sase/snippet/`, ~30 Python snippet
     modules, and ~18 snippet doc pages.
   - `sase-org/sase-nvim` seeds `ace.snippets` into `sase/sase.yml` in its headless LSP
     smoke tests (`tests/lsp_snippet_smoke.lua`, `tests/lsp_placeholder_smoke.lua`) and
     `README.md`, so `sase-cutover` must include `sase-nvim` in its repo fence.
   - `sase_macro_lsp::catalog_cache` currently unions helper and Rust rows (resurrecting
     deleted triggers across reloads), and `lsp_convert.rs` escapes braced
     `${1:default}` placeholders.
4. **Corpus & Bob Capture grammar verification (from research):**
   - Live `sase.yml` migration yields **260/260 byte-identical spellings** (`107` global
     - `23` `scopes.sase` static entries + `1` read-only parameterized
       `prs/compare → prs` macro projection + `--` suffix = **261 effective SASE
       spellings**, **209 Capture spellings** across `105` single-line globals).
   - Across 2,090 Capture drafts verified against `bob capture-parse -f json`, bare `--`
     is `pomodoro_shift`, `--3` is a counted shift, `🧭 @demo` shifts UTF-8 `[5, 10)` to
     AppKit UTF-16 offset `3`, `[[My demo]]` embeds `demo` inside a wiki-link despite a
     leading space, and `14` Capture spellings carry only an exit stop (`index: 0`) with
     zero positive numbered fields.
5. **Neovim `LuaSnip` & `chezmoi` ground truth:**
   - Installed `LuaSnip` `from_vscode.lazy_load` requires a `package.json` manifest and
     registers **0 rows** on bare `.code-snippets` files; `from_vscode.load_standalone`
     with `lazy = true` and `fs_event_providers = { autocmd = true, libuv = true }`
     accepts a missing path at startup, respects per-snippet `"scope"`, and hot-reloads
     atomic replacements without duplicates.
   - `chezmoi/home/dot_config/nvim/lua/bb_utils/_snip_utils.lua` contains visual-wrap
     code fences (`cb`, `cbb` via `get_visual()`), `--` (`priority = 1001` fenced
     section), dynamic autosnippets (`@e`, `@u`, `@@u`, `@U`, `@@U`), and local-only
     helpers that must be preserved.
   - `chezmoi/home/dot_config/sase/` contains **five identical 189-byte manual-mirror
     shims** (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `OPENCODE.md`, `QWEN.md`) and no
     `memory/` tree. Verified against `sase/src/sase/finalizers/commit_memory_guard.py`
     (`_classify_changed_path` returns `"other"` for all five paths): deleting all five
     in `rollout-finish` requires **no** `sase/memory/` edit and **no** memory Plan
     Decision.
   - `chezmoi/AGENTS.md` mandates `chezmoi update -a --force` after every commit, which
     is why Build-Track phases never commit to `chezmoi`.

### Code discrepancy caught vs. research report (`child_plans = review`)

The research report (following `sase-1yx`) proposed implementing `child_plans = review`
by setting `autonomy.roles.epic_phase: tale` during Phase 1 (`contract`) and restoring
it in the land agent. **Live SASE code contradicts that mechanism:**

- `sase/src/sase/bead/work_prompt.py:172-197` evaluates
  `role_auto_directive(EPIC_PHASE_ROLE)` **once when `sase bead work` launches this
  umbrella epic**, baking `%auto` (`standard`, which auto-approves `epic_plan` gates)
  into every phase worker's launched prompt before `contract` ever runs. Editing
  `autonomy.roles.epic_phase` inside `contract` would **not** pause the already-launched
  `sase-cutover`, `capture-integration`, or `neovim-cutover` proposals, and would mutate
  shared config unnecessarily.
- **Code-aligned implementation:**
  `sase/src/sase/axe/run_agent_successor_inprocess.py:117` and
  `sase/src/sase/autonomy/record.py:369` allow an in-process successor to strictly
  narrow `standard` → `%auto:tale` (where `tale` is
  `tales ✓ · epics ✋ · questions ✋`), and
  `sase/src/sase/main/plan_propose_handler.py:281-286` pauses `epic` proposals under
  `%auto:tale` at the native `EpicApproval` gate. Therefore, under
  `child_plans = review`, each `xlarge` planner hands its validated plan file to a
  narrowed `%auto:tale` `sase pipe` turn solely to run `sase plan propose`, with zero
  config mutation, zero impact on unrelated epics, and zero teardown at land.

### Adopted requirement adjustments & frozen `dev-p` calls

Adopted from the lead research report without relitigation:

- **A1:** Leave `dev-p` (v0.1.0) running as the un-nested predecessor; wait and freeze
  contracts in `contract`.
- **A2:** Run `sase-cutover`, `capture-integration`, and `neovim-cutover` **in
  parallel** immediately after `contract` across disjoint writable repositories.
- **A3:** Keep `sase-cutover` inert, include `sase-org/sase-nvim` in its fence, and
  split live `chezmoi` rollout into additive `rollout-seed` + digest-reconciled
  `rollout-sase` (no legacy `ace.snippets` runtime importer in `sase-core`, no dual
  engine feature flag).
- **A4:** Give Neovim a full `xlarge` child epic (`neovim-cutover`), move `public-links`
  to a post-build `medium` phase, and omit standalone `snipstop browse` (`ratatui` TUI)
  from this migration umbrella (`decisions:corpus-before-mechanism`).
- **A5:** Delete all five `chezmoi/home/dot_config/sase/*.md` shims together in
  `rollout-finish` without `/sase_memory_write`.
- **A6:** Publish a sanitized synthetic public research edition in `dev--research`
  before adding reciprocal links in `public-links`.

**Frozen `dev-p` product calls (carry forward unchanged):** `snipstop` /
`snipstop-core`, YAML 1.2 at `~/.config/snipstop/snippets.yml`, `settings.chezmoi: true`
in Bryan's dotfiles (public default `false`), `scopes.sase` for SASE-only triggers, 5
zero-input prose macros promoted + `prs/compare → prs` retained on SASE's read-only
macro overlay, `settings.capture.tab_mode: all` behind the prose-safe guard, `--` → `—`
as `match: suffix` + hardcoded zero-install Capture fallback, pure-Swift `CaptureCore`
over warm UTF-16 JSON (`schema_version: 1`), `Escape` hiding Capture while retaining the
draft's active tabstop session, `${1:default}` placeholders, literal `#[a__b]` calls,
and MSRV `1.89`.

---

## The Experience (Intuitive, Reliable, Beautiful)

### SASE TUI (`gt` / `gT` / `gX`) & CLI (`sase snippet`)

- **One focusable Scope field** in `gt` / `gT` / `gX` (`Global · shared with Capture`
  vs. `SASE only`) showing the resolved destination path
  (`~/.config/snipstop/snippets.yml` or explicit project `.snipstop.yml`) in details.
- **Smart Scope default:** automatically defaults to `SASE only` when the composed
  template uses `#{var}`, `%`/`#` SASE directives, or non-fence multiline bodies, and
  `Global` otherwise—always preserving explicit user overrides.
- **Capability badges using words as well as color:**

| Badge text                              | When shown                                                                               |
| --------------------------------------- | ---------------------------------------------------------------------------------------- |
| `Capture ✓ · N fields` (or `Capture ✓`) | Global single-line trigger eligible in Bob Mac Capture                                   |
| `Global · Capture skips multiple lines` | Global multiline trigger (active in SASE & Neovim, skipped by Capture)                   |
| `SASE only`                             | Entry under `scopes.sase`                                                                |
| `Macro · read only`                     | Projected parameterized `macros:` entry (e.g., `prs/compare → prs`), with jump-to-source |

- **Conflict & partial-apply safety:** Atomic writes check the file's SHA-256 digest
  before saving. On a concurrent edit conflict, the modal retains the user's body,
  caret, and scope and offers **Reload** or **Review diff**—never silently overwriting.
  When `settings.chezmoi: true` saves source cleanly but targeted `chezmoi apply` fails,
  SASE reports `"Source saved · apply failed"` with one-key retry.

### Bob Mac Capture (`Tab`, `Shift-Tab`, `⌘Z`, `⇥ 1/N`, `Ctrl-G S`)

- **Warm, silent, zero-I/O typing:** Sub-10 µs in-memory lookup off an immutable
  background-refreshed UTF-16 snapshot (`schema_version: 1`); zero per-keystroke
  subprocesses or disk reads; zero error chrome inside the draft; silent `--` → `—`
  fallback when `snipstop` or `snippets.yml` is absent.
- **Strict key-priority order (`Tab` / `Shift-Tab`):**
  1. IME marked text, armed type leads, record cards, active completions, and reopen
     chips always win first.
  2. Exact prose-guarded trigger or `--` suffix expansion (including nested child
     triggers inside an active field, up to depth 8).
  3. Active field advance (`Tab`) / retreat (`Shift-Tab`, consuming at field 1).
  4. Existing bullet indent/outdent and focus traversal (only when no session is
     active).
- **Prose-safe guard:** Requires direct `Tab`, collapsed caret, left **and** right
  lexical prose boundaries, plus an exact-current-draft `bob capture-parse` UTF-8→UTF-16
  semantic-span veto protecting bare `--` (`pomodoro_shift`), counted `--3`,
  `[[My demo]]` wiki-links, `@routes`, `#tags`, `%directives`, `/paths`, inline code,
  and unfinished links while parsing settles.
- **Calm visual feedback & Undo:** Zero literal `$1` markers ever painted; single-step
  `⌘Z` Undo (`breakUndoCoalescing()` on both sides restores literal trigger + selection
  in one press); quiet `⇥ 1/N` footer capsule (and VoiceOver `"Field 1 of N"`) shown
  **only** when positive numbered stops (`index >= 1`) remain; `Escape` hides the panel
  while preserving the active tabstop session (clearing on submit, discard, or stash).
- **`Ctrl-G S` (`Edit → Insert Snippet…`):** 5-row searchable card in the existing
  auxiliary slot preserving panel height and the draft's eye line; exact → prefix → body
  ranking with capitalized-variant preview; `Return`/`Tab` inserts into the draft
  without submitting; `Escape` dismisses cleanly.
- **Latency budgets (enforced via `os_signpost` + `Scripts/capture-perf-report`):** warm
  `Tab` ≤ 16 ms, keystroke-to-paint p95 ≤ 50 ms and ≤ 20% delta vs. baseline, picker
  open ≤ 100 ms.

### Neovim (`LuaSnip`)

- `from_vscode.load_standalone({ path = export_path, lazy = true, fs_event_providers = { autocmd = true, libuv = true } })`
  hot-reloads atomic `.code-snippets` exports without duplicates and stays silent when
  the export file or binary is absent.
- Exported snippets carry `"scope": "markdown,codecompanion,bugged,yaml"`, omit
  `MatchMode::Suffix` (`--`), and exclude `cb`, `cbb` (`get_visual()` visual wrapping),
  and reserved Lua-dynamic triggers so `_snip_utils.lua` keeps visual code fences,
  `---/---` (`priority = 1001`), and autosnippets (`@e`, `@u`, `@@u`, `@U`, `@@U`)
  intact with zero global-filetype leakage or `sase-macro-lsp` completion duplicates.

### Live Rollout Gates (`Go live 1`–`4`)

- Four plainly titled cumulative `/sase_gate` cards (`Go live 1`–`4`) with indefinite
  timeout (omit `gate_timeout_seconds`), repeatable read-only `show_status` /
  `show_diff` operations, graceful sleeping-Mac / locked-keychain deferral, and one ✅
  confirmation ending with a concrete 30-second "try this now" check.

### Reliability invariants (exit-test targets)

1. **Exclusive catalog authority:** Once switched to `~/.config/snipstop/snippets.yml`,
   SASE never merges `ace.snippets` entries (preventing deleted triggers from
   resurrecting), and `sase_macro_lsp` replaces full snapshots atomically by
   `(context, revision)`.
2. **Zero-downtime multi-host cutover:** Additive `snippets.yml` seeding precedes any
   binary upgrade or `sase.yml` deletion, and post-seed `sase.yml` edits are reconciled
   by SHA-256 digest before retirement.
3. **Single frozen contract:** Every consumer builds against the exact `snipstop` commit
   SHA and `golden_vectors.json` SHA-256 recorded in `CONTRACT MANIFEST`.
4. **Atomic crash-safe writes & reloads:** Every YAML save and VS Code export writes a
   sibling temp file, fsyncs, and atomically renames; parent-directory watchers handle
   atomic replacement cleanly without ghost triggers.
5. **Prose safety & single-step Undo:** Capture never mutates syntax tokens (`--`
   `pomodoro_shift`, `--3`, wiki-links, `@routes`, `#tags`, `%directives`, `/paths`,
   code spans) and every expansion reverses in one `⌘Z`.
6. **Public hygiene:** Zero personal trigger names, snippet bodies, host inventory logs,
   or private `~/bob` vault paths appear in any `+dev` plan, bead, commit, gate, or
   public repository (`snipstop`, `sase*`, `bob-mac-capture`, `dev--research`).

---

## Rules Every Phase Inherits

1. **Stay in `+dev`; open all other repos via `/sase_repo`.**
   - Repo selectors from `+dev`: `snipstop`, `sase`, `gh:sase-org/sase-core`,
     `gh:sase-org/sase-nvim`, `gh:bobs-org/bob-mac-capture`, `chezmoi`, and `research`.
   - Never create beads in external project stores. Treat `dev-p` as strictly read-only.
   - Read each opened repo's `AGENTS.md` when `sase repo open` prints one.
2. **Public hygiene.** Report counts, commit SHAs, and SHA-256 prefixes only. Tests,
   fixtures, examples, and public docs use synthetic triggers (`demo`, `greet`, `a__b`,
   `__snipstop_probe`) only.
3. **Re-verify before planning.** Each `xlarge` child-epic planner reads
   `CONTRACT MANIFEST` and live repository `HEAD`s before splitting coding phases rather
   than trusting pre-`dev-p.5` assumptions.
4. **Build Track lands inert; Live Track owns installs and `chezmoi/home/` commits.**
   - Every `xlarge` phase closes with a structured `ROLLOUT MANIFEST` note on its own
     phase bead.
   - Never commit live changes to `chezmoi` on the Build Track; `neovim-cutover`
     prepares and verifies its `chezmoi` diff in an isolated scratch clone and registers
     a `git format-patch` artifact (`file:explicit:<id>`).
5. **Gates are the only human interface.**
   - Never call `/sase_questions` inside phase workers and never assign manual steps in
     prose.
   - Omit `gate_timeout_seconds`, declare `branches.failed`, use
     `SASE_GLOBAL_INSTALL_BYPASS='<reason>'` + non-interactive flags inside approved
     gate commands, and emit one schema-validated JSON object on stdout.
   - Never end a turn to wait for a command, CI run, or predecessor bead: use
     `/sase_monitor` (`-w 0` for pure waits).
6. **Repo-native verification.**
   - `snipstop`, `sase-core`, `sase`: `sase tool run check` (with
     `cargo hakari generate && cargo hakari manage-deps` when `sase-core` dependencies
     change, plus `just docs-check`).
   - `sase-nvim`: its headless Neovim LSP smoke suite (`tests/lsp_snippet_smoke.lua`,
     `tests/lsp_placeholder_smoke.lua`).
   - `bob-mac-capture`: `just portable-check`, `just docs-check`,
     `Scripts/macos-ci-check`, best-effort scratch Mac build, and `/sase_monitor` on
     exact-SHA `macos-26` GitHub Actions to green.
   - `chezmoi`: `just check` (`stylua`, `llscheck`, `luacheck`, `busted`, `prettier`,
     `keep-sorted`).
7. **No `sase/memory/` mutations.** Never edit any `sase/memory/` file in any
   repository. Record discovered memory drift as
   `PROPOSED FOLLOW-UP: [memory] <repo>:<path> · <correction>` on your phase bead for
   land-agent triage via `/sase_new_task`.

---

## Manifest Contracts (Cross-Phase Handoffs)

### `CONTRACT MANIFEST` (posted on `contract` phase bead)

```text
CONTRACT MANIFEST · snipstop-migration
dev_p_status:       closed (<resolution>)
snipstop_sha:       <40-char SHA on bbugyi200/snipstop main>
golden_vectors_sha: sha256:<prefix> (<N> expansion, <M> session, <K> catalog)
crates_io_0_1:      published | unpublished
sase_core_dep:      snipstop-core = "0.1" | { git = "https://github.com/bbugyi200/snipstop", rev = "<sha>" }
corpus_dry_run:     sase=<count> (sha256:<prefix>), capture=<count> (sha256:<prefix>), diagnostics=0
hosts_reachable:    athena=<ok|down>, apollo=<ok|down>, mac=<ok|asleep>
```

### `SEED MANIFEST` (posted on `rollout-seed` phase bead)

```text
SEED MANIFEST · rollout-seed
status:             live | deferred
snipstop_sha:       <40-char SHA installed>
hosts_installed:    athena=<ver|skipped>, apollo=<ver|skipped>, mac=<ver|asleep|skipped>
chezmoi_sha:        <40-char SHA on bbugyi200/dotfiles master | deferred>
snippets_yml_sha:   sha256:<prefix>
sase_ace_digest:    sha256:<prefix> (baseline ace.snippets + 5 prose macros before retirement)
```

### `ROLLOUT MANIFEST` (posted on each `xlarge` phase bead by its child epic)

```text
ROLLOUT MANIFEST · <phase-id>
landed:             <repo>@<40-char SHA>, ...
digests:            golden_vectors=sha256:<prefix>, ...
patch_artifact:     file:explicit:<id> | none
install_steps:      ordered per-host commands (athena; apollo; mac best-effort)
activation_steps:   exact chezmoi / config steps owned by the corresponding rollout gate
live_checks:        aggregate-only commands and exact pass criteria
rollback:           exact non-destructive rollback steps
```

---

## Decisions

### `child_plans`

> [!decision] child_plans = auto Nothing changes. Each `xlarge` phase (`sase-cutover`,
> `capture-integration`, `neovim-cutover`) runs under `standard` autonomy: its child
> epic plan auto-approves with planner defaults and builds inert code unattended while
> human attention focuses on the four live rollout gates.

> [!decision] child_plans = review Because `sase bead work` bakes `%auto` into all phase
> segments at umbrella launch (`src/sase/bead/work_prompt.py:172`), each `xlarge`
> planner validates its child epic plan (`sase plan validate`) and then runs
> `sase pipe '%auto:tale Run sase plan propose <plan> and finish through /sase_final.' --reason 'Narrow autonomy to tale so child epic pauses at EpicApproval' --model '@xsmall'`
> so its proposal waits natively at `EpicApproval` without modifying global or `+dev`
> config (falling back to a custom `/sase_gate` plan-review gate before proposing if
> session narrowing is unavailable).

### `sase_core_dep`

> [!decision] sase_core_dep = auto_git_or_crates `contract` probes crates.io for
> `snipstop-core 0.1.x`. If published, `CONTRACT MANIFEST` records
> `snipstop-core = "0.1"`; otherwise it pins
> `snipstop-core = { git = "https://github.com/bbugyi200/snipstop", rev = "<sha>" }`.
> `sase-cutover` uses that exact spec immediately with no human pause.

> [!decision] sase_core_dep = crates_io_only If `snipstop-core 0.1.x` is not yet live on
> crates.io when `contract` probes, `contract` stages a custom `/sase_gate` ("Wait for
> crates.io `snipstop-core 0.1.0` publish" with a repeatable `check_crates_io`
> operation) before recording `CONTRACT MANIFEST`, holding `sase-cutover` until
> crates.io resolves `0.1.0`.

### `mac_offline_policy`

> [!decision] mac_offline_policy = keep_fallback If `mac` is asleep or unreachable
> during `rollout-sase`, the gate upgrades `athena` and `apollo` and verifies
> 261-spelling parity, but leaves `ace.snippets` intact in
> `chezmoi/home/dot_config/sase/sase.yml` (upgraded SASE ignores it). `rollout-finish`
> sweeps `ace.snippets` removal once the Mac upgrades.

> [!decision] mac_offline_policy = retire_now Once `athena` and `apollo` pass
> 261-spelling parity during `rollout-sase`, the gate removes `ace.snippets` and the 5
> promoted prose macros from `sase.yml` immediately even if `mac` is offline, noting
> that the Mac should upgrade `sase` alongside its next `chezmoi update`.

---

## Phases

### Phase 1 — Contract · wait for `dev-p`, harden `snipstop-core`, and freeze contract manifest (`contract`)

**Size:** `medium` · **`expect_commit: false`** · **`depends_on: []`** · **Writable
fence:** `snipstop` _(only if contract hardening patch is needed)_.

1. **Wait for `dev-p`:** Run `sase bead read dev-p -r "Check v0.1.0 completion"`.
   - If `dev-p` is not `closed`, add a prerequisite edge on your own phase bead
     (`sase bead dep add <your-phase-bead> dev-p`) and hand off via `/sase_monitor`
     (`-w 0`, `--start-status 'WAITING dev-p'`, `--stop-status 'WAITED dev-p'`,
     `--label 'dev-p prerequisite'`, polling `sase bead read dev-p -N -f json`). Never
     poll inline or duplicate `dev-p.4`/`dev-p.5`.
   - When `dev-p` closes, verify its resolution is `done` (not `canceled`); if
     `canceled`, record a `DISCOVERED ISSUE:` note on the umbrella epic and stop.
2. **Verify and harden `bbugyi200/snipstop`:** Open `snipstop` via `/sase_repo`. Verify
   `snipstop migrate --from-sase`,
   `snipstop export --profile capture --format json --offsets utf16`
   (`schema_version: 1`), `snipstop export --format vscode`, atomic `yaml_edit`, MSRV
   `1.89`, and `just check`. Inspect `crates/snipstop-core/src/session.rs` and
   `fixtures/golden_vectors.json`:
   - **Out-of-order exit coalescing:** If
     `plan_rich_snippet_expansion("$2 / $1", "", false, OffsetEncoding::Utf16)` still
     omits the final `index: 0` stop at offset `3`, patch `session.rs` to check
     `stops.last_key_value()` (last stop in numeric visit order) instead of
     `stops.values().any(...)`, keeping `"$1"` single-stop coalescing intact and adding
     regression unit tests.
   - **Interactive UTF-16 session + ZWJ golden vectors:** If
     `fixtures/golden_vectors.json` still lacks an interactive `session` trace array or
     ZWJ emoji (`👨‍👩‍👧‍👦`) vectors, append deterministic UTF-16 event traces (`expand_rich`,
     `apply_edit`, `advance`, `retreat`, nested child expansion, `exit`, `cancel`) plus
     ZWJ vectors and assert 100% replay in `tests/golden_vectors.rs`.
   - If either patch was applied, run `sase tool run check` in `snipstop` and commit via
     `/sase_final`. If `dev-p.4`/`dev-p.5` already fixed both, leave `snipstop` clean.
3. **Dry-run corpus & probe environment:**
   - Probe crates.io for `snipstop-core 0.1.x` and apply `sase_core_dep` (staging a wait
     gate only if `sase_core_dep = crates_io_only` and crates.io lacks `0.1.0`).
   - Open `chezmoi` read-only via `/sase_repo`. In a temp directory, run
     `snipstop migrate --from-sase --add-em-dash` against
     `home/dot_config/sase/sase.yml` plus `snipstop check --scope sase` and
     `snipstop check --profile capture`. Verify exact structural counts (`107` global +
     `23` `scopes.sase` + `1` read-only `prs` overlay = `261` SASE spellings / `209`
     Capture spellings, zero diagnostics). Record counts and SHA-256 prefixes only—never
     trigger names or bodies.
   - Probe `athena`, `apollo`, and `mac` reachability (read-only).
4. **Record `CONTRACT MANIFEST`** on this phase bead and close it.

**Exit:** `dev-p` is `closed` (`done`), `snipstop` passes `just check` with both
contract invariants proven, dry-run parity is clean, and `CONTRACT MANIFEST` is posted.

---

### Phase 2 — Go live 1 · install `snipstop` and seed additive `snippets.yml` (`rollout-seed`)

**Size:** `small` · **`expect_commit: false`** · **`depends_on: [contract]`** ·
**Writable fence:** `chezmoi` _(gated additive `snippets.yml` only)_ and host `snipstop`
installs.

1. Read `CONTRACT MANIFEST`. Verify `snipstop_sha` is on `origin/main` and identify the
   install source (matching GitHub Release tarball with SHA-256 verification, falling
   back to
   `cargo install --git https://github.com/bbugyi200/snipstop --rev <sha> snipstop --locked`).
2. In an isolated temp clone of `chezmoi` (do not touch the live checkout yet), run
   `snipstop migrate --from-sase --add-em-dash` to produce
   `home/dot_config/snipstop/snippets.yml` with `# yaml-language-server` schema header,
   `settings.chezmoi: true`, `settings.capture.tab_mode: all`, and `# keep-sorted`
   blocks. Leave `home/dot_config/sase/sase.yml` 100% untouched. Verify `chezmoi`'s
   `just check`, `snipstop check --scope sase`, and `snipstop check --profile capture`.
3. Stage `/sase_gate` (**"Go live 1: Install `snipstop` and seed additive
   `snippets.yml`"**; omit `gate_timeout_seconds`; `branches.failed`; repeatable
   `show_status` and `show_diff` operations showing structural counts and header/schema
   diff without leaking personal snippet bodies in gate prose).
4. **On approve:**
   - Install `snipstop` at `snipstop_sha` on `athena`, `apollo`, and best-effort `mac`
     (non-interactive, using `SASE_GLOBAL_INSTALL_BYPASS` where required).
   - Commit **only** additive `home/dot_config/snipstop/snippets.yml` in `chezmoi` and
     run `chezmoi update -a --force` (`chezmoi/AGENTS.md`).
   - Verify `snipstop check --scope sase` and `snipstop check --profile capture` on each
     updated host.
   - Post `SEED MANIFEST` (recording `snippets_yml_sha` and the baseline `sase.yml`
     `ace.snippets` + 5-macro SHA-256 digest), send one ✅ notification ending with
     `"Try: snipstop list --scope sase | head"`, and close the phase.
5. **On reject:** Post `SEED MANIFEST` with `status: deferred` and close the phase so
   `rollout-sase` and `rollout-capture` carry it forward cumulatively.

**Exit:** Either `snipstop` + additive `snippets.yml` are live with `sase.yml` intact
and `SEED MANIFEST` recorded, or deferral is recorded for cumulative carry-forward.

---

### Phase 3 — Epic 1 · cut over `sase-core`, `sase`, and `sase-nvim` onto `snipstop-core` (`sase-cutover`)

**Size:** `xlarge` · **`depends_on: [contract]`** · **Writable fence:**
`gh:sase-org/sase-core`, `sase`, and `gh:sase-org/sase-nvim` ONLY _(zero `chezmoi`
edits)_.

**Child-epic planning directive:** Read `CONTRACT MANIFEST` and live `HEAD`s of all
three repos first. Follow `child_plans` (`auto` vs. `review`). Author one child epic
plan (~4–5 `medium` phases) implementing every seam below:

1. **`sase-core` engine delegation:**
   - Add `snipstop-core` using `CONTRACT MANIFEST`'s exact `sase_core_dep` spec and run
     `cargo hakari generate && cargo hakari manage-deps`.
   - Replace `crates/sase_core/src/snippet_catalog.rs`, `snippet_session.rs`, and
     `snippet_variables.rs` (~2,557 lines) with thin adapters over `snipstop-core`
     (retaining zero dual-engine flags per `decisions:rust-core-required`).
   - Preserve existing PyO3 signatures while exposing rich `PlannedStop` lengths,
     `snipstop-core` diagnostics, and atomic scoped YAML mutation/check bindings.
2. **Rust loaders & `sase-macro-lsp`:**
   - Rewire `macro_catalog::loader_sources::load_user_snippets` and
     `sase_macro_lsp::catalog_cache` to load `~/.config/snipstop/snippets.yml`
     (`scopes: ["sase"]`) + explicit opt-in project `.snipstop.yml` (never walking
     untrusted working directories) + read-only `macros:` `snippet:` overlay
     (`prs/compare → prs`). Never merge legacy `ace.snippets` once switched.
   - Fix `sase_macro_lsp::catalog_cache` to replace full snapshots atomically keyed by
     `(context, revision)` so deleted triggers never resurrect across reloads.
   - Use `snipstop_core::export::to_vscode_snippet_body` in `lsp_convert.rs` so braced
     `${1:default}` placeholders and suffix `--` → `—` render cleanly in LSP
     completions.
3. **Python catalog, CLI, TUI & `sase doctor`:**
   - Advance `sase/sase-core-revision.txt` past the landed `sase-core` commit.
   - Delete `src/sase/macro/snippet_config_yaml.py` and duplicate Python parsers; watch
     `snippets.yml`'s parent directory off the UI thread so atomic rename/create/delete
     reloads cleanly.
   - Add `--scope` to `sase snippet` CLI (`parser_snippet.py`, `snippet_handler.py`).
   - Upgrade `gt` / `gT` / `gX` modals (`snippets_panel*.py`, `snippet_name_modal.py`,
     `snippet_save_confirm_modal.py`) with the focusable **Scope** toggle, smart Scope
     default, plain-word capability badges, stale-digest conflict dialog (retaining
     draft body/caret/scope with Reload / Review diff), preserved macro authoring in
     `gX`, and targeted `chezmoi apply` when `settings.chezmoi: true` with clear
     `"Source saved · apply failed"` retry UX.
   - Remove `ace.snippets` and `ace.snippet_config_path` from defaults and JSON schema,
     and add a `src/sase/doctor/checks_config_retired.py` check: actionable migration
     hint when `snippets.yml` is absent, non-fatal ignored-key notice when
     `snippets.yml` is present, and zero silent merging.
4. **Docs, `sase-nvim` smoke fixtures & parity proof:**
   - Update all ~18 snippet doc pages in `sase/docs/`.
   - Update `sase-org/sase-nvim` (`README.md`, `tests/lsp_snippet_smoke.lua`,
     `tests/lsp_placeholder_smoke.lua`) to seed Snipstop config instead of
     `ace.snippets`, and verify the headless Neovim LSP smoke suite passes.
   - Prove byte-for-byte 261-spelling parity on isolated temp fixtures, pass
     `sase tool run check` and `just docs-check` across all three repos, and post
     **`ROLLOUT MANIFEST · sase-cutover`** on this phase bead.

**Exit:** All three repos pass checks cleanly, zero legacy snippet engine or dual-engine
flag remains, `sase-nvim` smoke tests pass, and `ROLLOUT MANIFEST · sase-cutover` is
recorded.

---

### Phase 4 — Epic 2 · integrate `snipstop` into `bob-mac-capture` (`capture-integration`)

**Size:** `xlarge` · **`depends_on: [contract]`** · **Writable fence:**
`gh:bobs-org/bob-mac-capture` ONLY _(parallel with `sase-cutover` and
`neovim-cutover`)_.

**Child-epic planning directive:** Read `CONTRACT MANIFEST` and live `HEAD` of
`bob-mac-capture` first. Follow `child_plans` (`auto` vs. `review`). Author one child
epic plan (~4–5 `medium` phases) implementing every seam below:

1. **Pure-Swift `CaptureCore` resolver & background snapshot store:**
   - Move `CaptureSnippetResolver` from `Sources/BobMacCapture/` into pure-Swift
     `Sources/CaptureCore/`.
   - Add `SnipstopExecutableResolver` (Settings override + `~/.cargo/bin`, `~/bin`,
     `/opt/homebrew/bin`, `/usr/local/bin`; never spawn a login shell) and
     `SnipstopCatalogStore` running
     `snipstop export --profile capture --format json --offsets utf16` off the main
     thread on launch, Settings Recheck, parent-dir watch, and dirty re-show (bounded
     bytes/timeout, single in-flight generation, strict UTF-16/surrogate validation,
     last-good stale retention on syntax error, silent `--` → `—` fallback when binary
     or config is absent).
   - Vendor `CONTRACT MANIFEST`'s exact `fixtures/golden_vectors.json` into
     `Tests/CaptureCoreTests/Fixtures/`.
2. **Pure-Swift `CaptureSnippetSession` & prose-safe guard:**
   - Replay 100% of `golden_vectors.json` expansion + interactive UTF-16 session traces
     (depth-8 nested stack, `${1:default}`, coalesced last-visited exit, UTF-16 edit
     delta remapping, ZWJ emoji) under Linux `just portable-check`.
   - Enforce `direct_tab` + collapsed caret + left/right lexical prose boundaries +
     exact-current-draft `bob capture-parse` UTF-8→UTF-16 semantic-span veto (protecting
     bare `--` `pomodoro_shift`, counted `--3`, `[[My demo]]` wiki-links, `@routes`,
     `#tags`, `%directives`, `/paths`, inline code, and unfinished links while parsing
     settles).
3. **AppKit key chain, Undo, `⇥ 1/N` pill & `Ctrl-G S` card:**
   - Wire `CaptureKeyCommandRouter` and `CapturePanelController` strictly honoring the
     key-priority order (`IME`/cards/completions → snippet/em-dash → active stop
     advance/retreat → bullet indent/focus).
   - Implement single-step `⌘Z` Undo (`breakUndoCoalescing()` on both sides), zero
     literal `$1` painted, `Escape` hiding panel while preserving active draft session
     (clearing on submit, discard, or stash), quiet `⇥ 1/N` footer capsule + VoiceOver
     `"Field k of N"` shown **only** when positive numbered fields (`index >= 1`)
     remain, and `Ctrl-G S` (`Edit → Insert Snippet…`) 5-row searchable card in the
     existing auxiliary slot preserving panel height and draft eye line.
4. **Signposts, docs & macOS CI:**
   - Add `os_signpost` intervals (`Signposts.swift`) covering warm `Tab`, paint, and
     picker open.
   - Update `docs/{keyboard,capture-panel,settings,typing-tips}.md`.
   - Pass `just portable-check`, `just docs-check`, `Scripts/macos-ci-check`,
     best-effort scratch Mac build, and `/sase_monitor` on exact-SHA `macos-26` GitHub
     Actions to green.
   - Post **`ROLLOUT MANIFEST · capture-integration`** on this phase bead.

**Exit:** 100% `golden_vectors.json` replay passes on Linux and `macos-26` CI is green
at the exact landed SHA, with `ROLLOUT MANIFEST · capture-integration` recorded.

---

### Phase 5 — Epic 3 · upgrade VS Code export and prepare Neovim `LuaSnip` cutover (`neovim-cutover`)

**Size:** `xlarge` · **`depends_on: [contract]`** · **Writable fence:** `snipstop` _(VS
Code exporter upgrade)_ + registered `file:explicit:<id>` `git format-patch` artifact
_(zero Build-Track commits to `chezmoi`, parallel with `sase-cutover` and
`capture-integration`)_.

**Child-epic planning directive:** Read `CONTRACT MANIFEST` and live `HEAD`s of
`snipstop` and `chezmoi` first. Follow `child_plans` (`auto` vs. `review`). Author one
child epic plan (~3 phases) implementing every seam below:

1. **`snipstop` VS Code exporter upgrade (`small` or `medium`):**
   - Extend `VsCodeSnippet` and `snipstop export --format vscode` with:
     - `--vscode-scope <LANGS>` emitting per-entry `"scope"` strings;
     - `--exclude <TRIGGERS>` omitting specified triggers;
     - default omission of `MatchMode::Suffix` (`--` → `—`), with `--include-suffix`
       opt-in;
     - single-visit normalization of repeated `$N` placeholders (first occurrence
       editable, later defaults emitted as literal text matching Snipstop semantics);
     - atomic `--output <PATH>` write via sibling temp file + rename.
   - Regenerate CLI reference/docs if needed, pass `sase tool run check` (`just check`),
     and commit `snipstop`.
2. **Scratch `chezmoi` `LuaSnip` cutover & 5-shim cleanup (`medium`):**
   - Work in an isolated disposable clone of `chezmoi` (never modify the live checkout):
     - Configure
       `luasnip.loaders.from_vscode.load_standalone({ path = export_path, lazy = true, fs_event_providers = { autocmd = true, libuv = true } })`
       in `home/dot_config/nvim/lua/plugins/luasnip.lua`.
     - Add `run_onchange_after_export_snipstop_nvim.sh.tmpl` plus debounced async
       regeneration on `snippets.yml` save/`FocusGained` running
       `snipstop export --format vscode --vscode-scope markdown,codecompanion,bugged,yaml --exclude cb,cbb,... --output <cache>`
       (writing `{}` on empty catalog so deletions clear cleanly and staying silent if
       `snipstop` is missing).
     - Prune the ~30 equivalent static prose entries from
       `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua` while preserving `cb` and
       `cbb` (`get_visual()` visual wrapping), `--` (`priority = 1001` fenced section),
       dynamic autosnippets (`@e`, `@u`, `@@u`, `@U`, `@@U`), and local-only helpers.
     - Delete all five manual-mirror shims under `home/dot_config/sase/`: `AGENTS.md`,
       `CLAUDE.md`, `GEMINI.md`, `OPENCODE.md`, `QWEN.md`.
3. **Headless Neovim + LSP non-duplication proof & patch registration (`small`):**
   - Run `chezmoi`'s full `just check` (`stylua`, `llscheck`, `luacheck`, `busted`,
     `prettier`, `keep-sorted`) on the scratch clone.
   - Run headless Neovim verification in a disposable `$HOME` proving: scoped loading in
     `markdown`/`codecompanion`/`bugged`/`yaml`, zero global-filetype leakage (e.g.,
     `python`/`rust`/`lua`), live atomic reload without duplicates, `cb`/`cbb` visual
     wrapping, `---/---` on `--`, missing-binary safety, and non-duplication with
     `sase-macro-lsp` in SASE prompt buffers.
   - Export `git format-patch` from the scratch clone, register it via
     `sase artifact create` (`file:explicit:<id>`), and post
     **`ROLLOUT MANIFEST · neovim-cutover`** naming both the upgraded `snipstop` SHA and
     the immutable `file:explicit:<id>` patch ref.

**Exit:** `snipstop` exporter upgrade passes `just check`, scratch `chezmoi` patch
passes `just check` + headless Neovim proof, `chezmoi` itself remains untouched, and
`ROLLOUT MANIFEST · neovim-cutover` is recorded.

---

### Phase 6 — Public links · publish synthetic public research edition and reciprocal links (`public-links`)

**Size:** `medium` · **`expect_commit: true`** _(default)_ ·
**`depends_on: [sase-cutover, capture-integration, neovim-cutover]`** · **Writable
fence:** `research` (`dev--research`), `snipstop` _(docs only)_, `dev` (`README.md`).

1. Read `public_research_links.md` via `sase memory read` and read the existing design
   context via `sase artifact read`
   (`research:202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine.md`
   plus the landed CLI flags/docs in `snipstop`).
2. Author `202612/snipstop_shared_snippet_engine/snipstop_public_design.md` in
   `dev--research`:
   - Opens with
     `[bbugyi200/snipstop](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/lib.rs) · 2026-12 · Public research edition`.
   - Explains the shared-engine design, alternatives considered, cross-language UTF-16
     golden vectors, scoped YAML 1.2 catalog, and VS Code export using **strictly
     synthetic examples** (zero personal trigger names, zero `~/bob` paths, zero
     hostnames, zero machine inventory, zero `research:` refs).
   - Ends with `[All topics](../public_repositories.md)`.
3. Add `## [bbugyi200/snipstop](https://github.com/bbugyi200/snipstop)` with its
   `Research | What it covers` table to `dev--research/202612/public_repositories.md`.
4. Add a `Public background:` route in `bbugyi200/snipstop/README.md` (linking
   `#bbugyi200snipstop`) and contextual links in `bbugyi200/snipstop/docs/`
   (hand-written pages only, never generated `cli-reference.md`), using full
   `https://github.com/bbugyi200/dev--research/blob/main/...` URLs.
5. Add a `bbugyi200/snipstop` bullet to `## Public repository research` in
   `dev/README.md` (matching the style of Roost, nut, and dotfiles).
6. Run all four `public_research_links.md` checks (`git ls-tree`/diff case-sensitive
   target check, GitHub heading fragment match, zero private destination/host/path/log
   leakage, `git diff --check` + `just docs-check` in `snipstop`), then commit all three
   modified repositories via `/sase_final`.

**Exit:** All four `public_research_links.md` checks pass and reciprocal links across
`dev--research`, `snipstop`, and `dev` are committed.

---

### Phase 7 — Go live 2 · upgrade SASE onto `snipstop` and retire `ace.snippets` (`rollout-sase`)

**Size:** `medium` · **`expect_commit: false`** ·
**`depends_on: [sase-cutover, rollout-seed]`** · **Writable fence:** `chezmoi` _(gated
`sase.yml` + reconciled `snippets.yml`)_ and host SASE installs.

1. Read `ROLLOUT MANIFEST · sase-cutover` and `SEED MANIFEST`. If `rollout-seed` was
   deferred, fold its additive `snipstop` install + `snippets.yml` seed into this
   cumulative gate.
2. **Pre-retirement digest reconciliation:** Hash current `ace.snippets` + the 5
   promoted prose macros in `chezmoi/home/dot_config/sase/sase.yml` and compare against
   `SEED MANIFEST`'s `sase_ace_digest`. If any post-seed edits occurred in `sase.yml`,
   reconcile them into `snippets.yml` in a scratch clone first so zero user edits are
   ever lost.
3. Stage `/sase_gate` (**"Go live 2: Upgrade SASE onto Snipstop and retire
   `ace.snippets`"**; query `(update_sase AND retire_sase_yml) OR reject`; omit
   `gate_timeout_seconds`; `branches.failed`; repeatable `show_status` and `show_diff`
   operations).
4. **On approve:**
   - Upgrade `sase`, `sase-core`, `sase-macro-lsp`, and `sase-nvim` across reachable
     hosts (`athena`, `apollo`, best-effort `mac`) non-interactively with
     `SASE_GLOBAL_INSTALL_BYPASS`.
   - Verify `sase core health`, `sase doctor` (zero fatal errors), and 261-spelling
     digest parity on every upgraded host.
   - Apply `mac_offline_policy`:
     - If all hosts upgraded (or `mac_offline_policy = retire_now`), commit `sase.yml`
       cleanup in `chezmoi` (removing `ace.snippets`, `ace.snippet_config_path`, and the
       5 promoted prose macros while keeping `prs/compare → prs`), run `chezmoi`'s
       `just check`, and run `chezmoi update -a --force`.
     - If `mac` is asleep and `mac_offline_policy = keep_fallback`, retain
       `ace.snippets` in `sase.yml` and record `deferred_sase_yml_retirement: true` on
       this phase bead for `rollout-finish`.
   - Send one ✅ confirmation ending with
     `"Try: open sase tui, press gT, check Scope toggle and Capture ✓ badge"` and close
     the phase.
5. **On reject or failed live check:** On reject, mark deferred for cumulative carry in
   `rollout-finish`. On failed live check, do **not** delete `ace.snippets`, restore the
   previous SASE install if needed, raise one 🚨 via `sase notify`, and stage one
   "Repair and retry" gate.

**Exit:** Reachable hosts run upgraded SASE on `snippets.yml` with verified 261-spelling
parity and clean `sase.yml` (or recorded sleeping-Mac deferral).

---

### Phase 8 — Go live 3 · sign and install Bob Mac Capture with `snipstop` on Mac (`rollout-capture`)

**Size:** `small` · **`expect_commit: false`** ·
**`depends_on: [capture-integration, rollout-seed]`** · **Writable fence:** Mac app &
binary installs only _(zero `chezmoi` edits; parallel-safe with `rollout-sase`)_.

1. Read `ROLLOUT MANIFEST · capture-integration` and `SEED MANIFEST`.
2. **Non-mutating preflight:** Probe `ssh mac` reachability and run
   `./Scripts/install.sh --check-signing` on the Mac checkout, reporting exact readiness
   (`ready`, `exit 77`/`78` locked keychain with unlock instruction, or `mac asleep`)
   upfront inside the gate card.
3. Stage `/sase_gate` (**"Go live 3: Install Bob Mac Capture with Snipstop on Mac"**;
   omit `gate_timeout_seconds`; `branches.failed`; repeatable `show_status` operation
   re-running the reachability + signing preflight).
4. **On approve:**
   - If the Mac is unreachable or keychain returns `77`/`78`, return structured
     `{"status": "deferred_mac_offline" | "keychain_locked", ...}` without partial
     mutation and record deferral for retry or sweep in `rollout-finish`.
   - Otherwise, ensure `snipstop` (at `CONTRACT MANIFEST` SHA) and `snippets.yml` exist
     on the Mac (cumulative if `rollout-seed` skipped the sleeping Mac), install
     `Bob Mac Capture.app` via `./Scripts/install.sh --target ~/Applications`, run
     `Scripts/capture-perf-report` verifying all signpost budgets (warm `Tab` ≤ 16 ms,
     keystroke-to-paint p95 ≤ 50 ms and ≤ 20% delta vs. baseline, picker open ≤ 100 ms),
     and verify binary-aside `--` → `—` fallback.
   - Send one ✅ confirmation ending with
     `"Try: open Capture, press Ctrl-G S, and expand a snippet with Tab + ⌘Z"` and close
     the phase.
5. **On reject:** Record deferral for `rollout-finish` and close the phase.

**Exit:** Either `Bob Mac Capture.app` is signed, installed, and verified within latency
budgets on the Mac, or structured deferral is recorded for `rollout-finish`.

---

### Phase 9 — Go live 4 · activate Neovim export, remove 5 shims, and run end-to-end proof (`rollout-finish`)

**Size:** `medium` · **`expect_commit: false`** ·
**`depends_on: [neovim-cutover, public-links, rollout-sase, rollout-capture]`** ·
**Writable fence:** `chezmoi` _(gated)_ and host `snipstop` refresh.

1. Read `ROLLOUT MANIFEST · neovim-cutover` (fetching its `file:explicit:<id>` patch ref
   and upgraded `snipstop` SHA) plus all earlier rollout phase notes to collect any
   deferred items (`rollout-seed`, `rollout-sase` Mac upgrade / `sase.yml` sweep, or
   `rollout-capture`).
2. Test-apply the `file:explicit:<id>` patch cleanly in a temp `chezmoi` clone
   (`git am --3way`) and verify `just check` passes before staging the gate.
3. Stage `/sase_gate` (**"Go live 4: Activate Neovim LuaSnip export, remove 5 shims, and
   run end-to-end proof"**; omit `gate_timeout_seconds`; `branches.failed`; repeatable
   `show_diff` reading the `file:explicit:<id>` patch and `show_status` showing host
   readiness + any carried-forward items).
4. **On approve:**
   - Refresh installed `snipstop` to `neovim-cutover`'s SHA across reachable hosts.
   - Apply `neovim-cutover`'s `file:explicit:<id>` patch to `chezmoi` (`git am --3way`),
     fold in any deferred `sase.yml` `ace.snippets` retirement once `mac` is upgraded,
     run `chezmoi`'s `just check`, commit `chezmoi`, and run `chezmoi update -a --force`
     (sweeping any deferred `rollout-capture` install if `mac` is now awake and
     unlocked).
   - **Execute the cross-host lifecycle acceptance proof** using a disposable synthetic
     trigger (`__snipstop_probe → Hello, ${1:team}!`), cleaning up on every exit path:
     1. Create via SASE authoring (`sase snippet`), confirming alias + `${1:team}`
        default selection + exit across SASE, `sase-macro-lsp`, Capture JSON/session,
        and headless Neovim prose buffers (`markdown`), with zero leakage into `python`
        buffers and intact `cb`/`cbb` visual wrap + `--` (`---/---`).
     2. Edit via `snipstop` CLI while verifying atomic reload and draft/session safety.
     3. Verify stale-digest conflict rejection leaves the catalog uncorrupted.
     4. Move scope `Global` ↔ `SASE`, confirming Capture and ordinary Markdown drop
        `SASE`-scoped triggers while SASE keeps them.
     5. Rename via `snipstop mv`, then delete via `snipstop rm`.
     6. Confirm zero ghost resurrection across reloads and zero retired-key or health
        warnings (`snipstop doctor`, `sase doctor`).
   - Record full aggregate measurements on this phase bead, send one final ✅ summary,
     and close the phase.
5. **On reject:** Record deferral on this phase bead so the land agent captures exact
   remaining live steps in the closing report.

**Exit:** Neovim `LuaSnip` runs on `snipstop export --format vscode`, all 5
manual-mirror shims are gone, any deferred Mac items are swept or explicitly recorded,
and the cross-host lifecycle proof is green.

---

## Land Agent (`@xlarge`)

Because this epic has 9 phases (above `bead.big_epic_phase_threshold`), the land agent
runs at `@xlarge`:

1. **Triage follow-ups:** Review every `PROPOSED FOLLOW-UP:` note across all 9 phases
   and nested child epics and file warranted follow-ups via `/sase_new_task` (filing
   `[memory]` items as `memory` task beads).
2. **Publish closing report:** Write `202612/snipstop_migration_closing_report.md` in
   `dev--research` (strictly synthetic public hygiene; zero personal triggers or private
   vault paths), including:
   - one `/mermaid_diagrams` status figure showing each phase/child epic as built &
     live, deferred, or skipped;
   - an aggregate parity and latency table (SASE 261 spellings, Capture 209 spellings,
     signpost p95 measurements, lifecycle proof verdict);
   - optional human post-migration follow-up notes (crates.io trusted publishing for
     `snipstop-core`/`snipstop`, creating `bbugyi200/homebrew-tap` +
     `HOMEBREW_TAP_TOKEN`, and optional `sase project add gh:bbugyi200/snipstop --setup`
     if dedicated sidecars are later desired).
   - Register the report with `sase artifact create` and commit `research` via
     `/sase_final`.
3. **Close this umbrella epic** with a concise completion note citing the closing
   report.

---

## Out of Scope

- **`dev-p` v0.1.0 work:** `dev-p.4` (CLI) and `dev-p.5` (docs/CI/release) finish inside
  `dev-p`; this epic waits for `dev-p` rather than duplicating or re-nesting it.
- **Standalone `snipstop browse` (`ratatui` TUI):** Omitted by default
  (`decisions:corpus-before-mechanism`); `snipstop list`/`show`/`graph`/`check`, SASE's
  `gT` panel, and Capture's `Ctrl-G S` card cover every active workflow. File as a
  separate future task only if daily use reveals a concrete discovery gap.
- **Legacy `ace.snippets` runtime importer or dual-engine dispatcher flag in
  `sase-core`:** Rejected in favor of additive `snippets.yml` seeding and exclusive
  catalog authority (`decisions:rust-core-required`).
- **Human registry / account setup:** crates.io trusted publishing,
  `bbugyi200/homebrew-tap`, and `sase init` for `snipstop` are documented as optional
  post-migration notes rather than blocking automation.
- **`sase/memory/` mutations:** Zero SASE memory notes are edited in this epic (Rule 7).

---

## Sources

- Lead consolidated research report:
  `research:202612/snipstop_migration_umbrella/snipstop_migration_umbrella__final.md`
  (audited read via snapshot `file:explicit:2304522beb0cd42f06dc0e57`).
- Predecessor epic and plan: `dev-p` and `plan:202612/snipstop_v0_1_0.md`.
- Umbrella structural reference: `sase-1yx` (`bob_loop_umbrella.md` via
  `gh:sase-org/sase--plans`).
- Reference memories: `sase_sizes.md`, `sase_beads.md`, `public_research_links.md`,
  `sase_artifacts.md`.
- Live code verified on 2026-12-18:
  - `bbugyi200/snipstop` (`2818e27`): `crates/snipstop-core/src/session.rs:126`,
    `crates/snipstop-core/src/export.rs:156`, `fixtures/golden_vectors.json`
  - `sase-org/sase`: `src/sase/bead/work_prompt.py:172`,
    `src/sase/axe/run_agent_successor_inprocess.py:117`,
    `src/sase/autonomy/record.py:369`, `src/sase/main/plan_propose_handler.py:281`,
    `src/sase/finalizers/commit_memory_guard.py:87`,
    `src/sase/axe/commit_expectation_plan.py:1`,
    `src/sase/doctor/checks_config_retired.py`, `sase-core-revision.txt`
  - `bbugyi200/dotfiles` (`chezmoi`): `AGENTS.md`,
    `home/dot_config/sase/{AGENTS,CLAUDE,GEMINI,OPENCODE,QWEN}.md`,
    `home/dot_config/nvim/lua/plugins/luasnip.lua`,
    `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua`
  - `bbugyi200/dev`: `README.md`, `sase/sase.yml`
