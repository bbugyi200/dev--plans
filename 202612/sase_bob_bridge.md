---
tier: epic
title:
  sase-bob sase_block reader, static exposure checks, $(...) gate, and dual-read rollout
goal:
  "Deliver Phase 3 (dev-z.3) in sase-bob so BobClient reads v2 sase_block requests
  fail-closed, static analysis resolves +project overrides and dynamic output stores
  before qualify_exposure, $(...) blocks require explicit human gate confirmation even
  under approved launch authority, launch admission verifies exact block digests, and
  legacy #agent_plan/#agent_research tags keep working as deprecated dual-read
  fallbacks."
phases:
  - id: sase-bob-contracts-and-schema
    title:
      Upgrade BobClient v2 requests, SaseBlock models, bob bead fields, and analyzer
      adapter
    size: medium
    depends_on: []
    description:
      'sase-bob-contracts-and-schema: Upgrade BobClient CONTRACTS["agents requests"] to
      accept schema versions (1, 2) with fail-closed validation on v2 sase_block fields
      and unsupported versions, add SaseBlock/SaseBlockDiagnostic models with exact
      sha256 verification, add optional sase_block and sase_block_digest data fields on
      bob task_type_spec and bob_task_fields, add the lazy sase.macro.sase_block adapter
      and capability check in sase_api.py and health.py, and update fixtures and unit
      tests.'
  - id: sase-bob-static-analysis-and-routing
    title:
      Add sase_block static analysis, +project override, dynamic stores, and exposure
      checks
    size: medium
    depends_on:
      - sase-bob-contracts-and-schema
    description:
      "sase-bob-static-analysis-and-routing: Add bob_sase.sase_block two-pass static
      analysis over analyze_sase_block before qualify_exposure, enforce dual-read
      exclusivity against #agent_plan/#agent_research, fail closed on invalid blocks or
      unknown/disabled/multi +project overrides, generalize VisibilityResolver for
      dynamic output_stores tuples, wire derived mode/size/stores/cmdsub flags through
      scan, intake, commands (scan/preview), and claim, and add full unit test coverage."
  - id: sase-bob-draft-gate-and-admission
    title:
      Persist sase_block on beads, gate $(...) confirmation, and verify digests at
      launch
    size: medium
    depends_on:
      - sase-bob-static-analysis-and-routing
    description:
      "sase-bob-draft-gate-and-admission: Add dispatch ledger v10 columns
      (sase_block_digest, requires_cmdsub_gate, bead_size), persist sase_block and
      sase_block_digest on drafted/redo bob beads with derived size and research_linker,
      enforce command_substitution_policy = gate_confirm by routing $(...) blocks
      through individual human launch gates with a role:preview raw-block resource even
      under approved launch authority, verify exact vault and bead block digests at both
      gate launch and approved-launch grant admission, and verify harvest privacy."
  - id: sase-bob-e2e-privacy-and-docs
    title:
      Add real-binary E2E and privacy proofs for sase_block dispatch and update docs
    size: medium
    depends_on:
      - sase-bob-draft-gate-and-admission
    description:
      "sase-bob-e2e-privacy-and-docs: Update e2e/privacy.py for v2 sase_block envelopes,
      add real-bob and real-sase E2E tests covering modifier/plan/research_swarm
      sase_blocks, +project private-to-public refusal, malformed blocks, $(...) gate
      confirmation, post-approval edit race refusal, and dual-read fallbacks, run both
      sase tool run check and debug-bob just e2e, and update docs/bob-contracts.md,
      docs/dispatch.md, and docs/commands.md."
proposed_by: bbugyi200.athena.dev-z.3
proposed_with: agy/gemini-4-neon-high
parent_bead: dev-z.3
create_time: 2026-12-20 06:52:53
status: wip
---

- **PROMPT:**
  [prompts/202612/sase_bob_bridge.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/sase_bob_bridge.md)
- **PARENT:**
  [202612/sase_macro_code_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

# Epic Plan: `sase-bob` Bridge for Task-Owned `sase` Blocks (`dev-z.3`)

## Context and Scope

This epic delivers Phase 3 (`sase-bob-bridge`, bead `dev-z.3`) of legend `dev-z`
(`plan:202612/sase_macro_code_blocks.md`, backed by research snapshot
`file:explicit:36a4181de244f1effd8b84b5`).

Upstream prerequisites are already landed and verified:

- **Phase 1 (`dev-z.1`):** `sase-core` (`5e5996f3`), `sase` (`3f42b610`), and
  `sase-research-artifacts` (`793471ec`) ship
  `sase.macro.sase_block.analyze_sase_block(text, *, project=None, include_macros=True, project_targets=None, macros=None, include_aliases=True) -> SaseBlockAnalysis`,
  `sase_block` compilation in `sase bead work` (`work_sase_block.py` /
  `work_sase_swarm.py`), and `task_dispatch:` on `#research_swarm`.
- **Phase 2 (`dev-z.2`):** `bob-cli` (`050bd1a0` + isolation landing fix) ships
  `bob agents requests` `schema_version: 2` emitting structured `sase_block`
  (`state: "absent" | "present" | "invalid"`, `text`, `line`, `revision: "sha256:..."`,
  `diagnostics: [{code, line, message}]`), exact UTF-8 SHA-256 payload hashing
  (`sha256:<64-hex>` over dedented block interior), digest framing mixed into `digest`
  and `intent_digest`, and bind tag preservation.

### Target Repository and Workspace Setup

All code, fixture, test, and doc changes live in **`sase-bob`**. Every phase worker
MUST:

1. Open `sase-bob` via `sase repo open sase-bob -r "<reason>"` and edit ONLY the printed
   checkout path.
2. When initializing `.venv` in `sase-bob` so `sase.macro.sase_block` and
   `sase.bead.work_sase_block` from Phase 1 are importable inside `.venv`, open `sase`
   and `sase-core` via `sase repo open sase -r "<reason>"` and
   `sase repo open gh:sase-org/sase-core -r "<reason>"`, then run:
   ```bash
   SASE_PYTHON_PATH="<opened-sase-path>" \
   SASE_RUST_CORE_PATH="<opened-sase-core-path>" \
     just install-venv
   ```
3. Run `sase tool run check` in the `sase-bob` checkout (runs `ruff check`,
   `ruff format --check`, `mypy --strict`, and `pytest --cov` with `branch = true` and
   `fail_under = 90`). Never run bare `just check`.
4. Never run raw global installs (`decisions:global-install-is-human-only`,
   `decisions:bob-cli-releases-ride-a-daily-train`).

### Governing Decisions (Final)

- **`command_substitution_policy = gate_confirm` (final from `dev-z`):** When
  `analyze_sase_block` sets `has_command_substitution = True`, `sase-bob` refuses
  unattended auto-launch (never grants to `approved_launch`) and routes the task through
  an explicit individual human launch gate displaying the raw `sase` block text and
  exact `sase_block_digest` and `block_digest` for confirmation before `sase bead work`
  executes.
- **`decisions:rust-core-required`:** All `sase` block semantic analysis goes through
  `sase.macro.sase_block.analyze_sase_block` (backed by `sase_core_rs`), never Python
  regex re-parsing.
- **`decisions:project-labels-never-keys`:** Never leak SASE directory keys
  (`gh_owner__repo`) into refusal rows, preview output, or gate bodies.
- **No vault text in the ledger:** Never store `sase_block.text` in `dispatch.sqlite`;
  persist only opaque `sase_block_digest` (`sha256:...`), `requires_cmdsub_gate`, and
  `bead_size`.
- **Dual-read transition:** Retain `#agent_plan` and `#agent_research` as deprecated
  fallbacks throughout Phase 3, refusing whenever either legacy tag is combined with a
  non-absent `sase` block on the same task.

---

## Phase 1: `sase-bob-contracts-and-schema`

### Objective

Upgrade the `bob-cli` wire contract, typed request models, `bob` task-type schema, and
lazy `sase` analyzer adapter so `sase-bob` speaks `bob agents requests` v2 fail-closed
and validates `sase_block` bead fields without breaking existing v1 unit fixtures.

### Concrete Changes

1. **`src/bob_sase/models.py`:**
   - Add `SASE_BLOCK_STATES = frozenset({"absent", "present", "invalid"})` and
     `SASE_BLOCK_DIAGNOSTIC_CODES = frozenset({"unclosed_sase_block", "duplicate_sase_block", "ambiguous_sase_block_indent"})`.
   - Add pure helper `sase_block_digest(text: str) -> str` returning
     `f"sha256:{hashlib.sha256(text.encode('utf-8')).hexdigest()}"` (matching
     `bob-cli/src/native/note_tasks/sase_blocks.rs`).
   - Add frozen dataclasses
     `SaseBlockDiagnostic(code: str, line: int | None, message: str)` and
     `SaseBlock(state: SaseBlockState, text: str | None = None, line: int | None = None, revision: str | None = None, diagnostics: tuple[SaseBlockDiagnostic, ...] = ())`:
     - `SaseBlock.absent()` classmethod returning `SaseBlock(state="absent")`.
     - Properties: `is_absent`, `is_present`, `is_invalid`.
     - Strict `SaseBlock.from_json(value, context)`:
       - Reject non-mapping or unknown `state` with `BobContractError`.
       - When `state == "present"`: require non-empty `str` `text`, require `revision`
         matching `^sha256:[0-9a-f]{64}$`, and verify
         `sase_block_digest(text) == revision` (fail closed on mismatch with
         `BobContractError`). Keep `text` out of any error message (`repr` must not leak
         raw text or should stay redacted/safe).
       - When `state == "invalid"`: require `text is None`, `revision is None`, and
         non-empty `diagnostics` list parsed into `SaseBlockDiagnostic`.
       - When `state == "absent"`: require `text is None`, `revision is None`, and empty
         `diagnostics`.
   - Extend `AgentRequest`:
     - Add `sase_block: SaseBlock = field(default_factory=SaseBlock.absent)` and
       `schema_version: int = 1`.
     - Update
       `AgentRequest.from_json(value, context="request", *, schema_version: int = 1)`:
       - When `schema_version >= 2`: **require** the `"sase_block"` key (missing or
         `None` raises `BobContractError` — fail closed!).
       - When `schema_version == 1`: if `"sase_block"` is omitted or `None`, default to
         `SaseBlock.absent()`; if present, parse strictly with `SaseBlock.from_json`.
   - Update `RequestsReport.from_json` to pass `schema_version=schema_version` into
     `AgentRequest.from_json`.

2. **`src/bob_sase/bob_client.py`:**
   - Update
     `CONTRACTS["agents requests"] = Contract("agents requests", (1, 2), writes=False)`.
   - Pass the validated `version` returned by `self._run_json("agents requests", ...)`
     into `AgentRequest.from_json(data["request"], "request", schema_version=version)`
     in `request_for_task`, `request_for_note_line`, and `request_image`.
   - Update `check_schema_version` message/hint handling if needed so unsupported
     versions (`0`, `>= 3`) still raise a clear teaching `BobSchemaVersionError`.

3. **`src/bob_sase/task_types.py`:**
   - Add `SASE_BLOCK_DIGEST_PATTERN: Final = "^sha256:[0-9a-f]{64}$"`.
   - Add two optional `"data"` fields to `task_type_spec()["fields"]`:
     - `sase_block`: `required=False`, `type="string"`, `label="SASE block"`,
       `help="Task-owned SASE launch recipe stored as exact UTF-8"`.
     - `sase_block_digest`: `required=False`, `type="string"`,
       `pattern=SASE_BLOCK_DIGEST_PATTERN`, `label="SASE block digest"`,
       `help="SHA-256 digest of the exact sase_block payload (sha256:<64-hex>)"`.
   - Extend
     `bob_task_fields(..., sase_block: str | None = None, sase_block_digest: str | None = None) -> dict[str, str]`:
     - Enforce pairing: if either `sase_block` or `sase_block_digest` is provided
       without the other, or if `sase_block` is empty, or if
       `sase_block_digest != sase_block_digest_fn(sase_block)`, raise `ValueError`.
     - When both are valid, stamp `"sase_block"` and `"sase_block_digest"` in the
       returned dict.

4. **`src/bob_sase/sase_api.py` & `src/bob_sase/health.py`:**
   - Add lazy `sase.macro.sase_block` wrapper in `sase_api.py` (never importing `sase`
     at module top level):
     - Typed dataclasses `SaseBlockAnalysisDiagnostic`, `SaseBlockProjectRefFacts`,
       `SaseBlockMacroFacts`, `SaseBlockDirectiveFacts`, `SaseBlockAnalysisFacts`
       (mirroring the exact fields of `sase.macro.sase_block.SaseBlockAnalysis` without
       leaking `sase` types into `bob_sase` module imports).
     - `SaseBlockAnalyzer` Protocol with
       `analyze(text: str, *, project: str | None = None, include_macros: bool = True, project_targets: Sequence[Mapping[str, Any]] | None = None, macros: Any | None = None) -> SaseBlockAnalysisFacts`.
     - `SaseBlockAnalyzerImpl` calling `sase.macro.sase_block.analyze_sase_block(...)`
       (translating `ImportError` / missing binding into a distinct
       `SaseBlockAnalyzerUnavailableError(SaseApiError)` and unexpected exceptions into
       `SaseApiError("analyze_sase_block", exc)` without echoing block text).
     - `FakeSaseBlockAnalyzer` for unit tests (in `sase_api.py` or `tests/fakes/`).
     - `SaseBlockSupport(available: bool)` and `detect_sase_block_support()` helper.
   - Update `health.py`:
     - In `collect(..., deep=True)` / doctor checks, add `sase_block.analyzer` check
       (reporting `ok` when `sase.macro.sase_block.analyze_sase_block` is available,
       `warn` otherwise) and note when `bob agents requests` reports `schema_version: 1`
       vs `2` (warn when still v1, ok on v2).

5. **Fixtures and Unit Tests:**
   - Keep `tests/fixtures/bob/agents_requests_v2.json` as a valid v2 fixture (with
     `sase_block` entries covering `absent`, `present`, and `invalid`, matching the
     exact `bob-cli` wire format from `dev-z.2`) and add
     `tests/fixtures/bob/agents_requests_v3.json` (`schema_version: 3`) for the
     future-version `BobSchemaVersionError` tests in `tests/test_bob_client.py` and
     `tests/test_cli.py`.
   - Add thorough unit and `contract` tests in `tests/test_models.py`,
     `tests/test_bob_client.py`, `tests/test_task_types.py`, `tests/test_sase_api.py`,
     and `tests/test_cli.py`.

### Verification

- Run `sase tool run check` in `sase-bob` (ruff, mypy --strict, pytest with >=90% branch
  coverage, including `contract` tests against the `.venv` built from Phase 1 `sase` +
  `sase-core`).

---

## Phase 2: `sase-bob-static-analysis-and-routing`

### Objective

Implement two-pass static analysis of `sase_block` before `qualify_exposure`,
fail-closed `+project` override resolution, dynamic output-store visibility checks,
dual-read conflict detection, and `$(...)` detection across `scan`, `intake`,
`commands`, and `claim`.

### Concrete Changes

1. **New module `src/bob_sase/sase_block.py`:**
   - Define `ResolvedSaseBlock` (frozen dataclass):
     - `present: bool`
     - `digest: str | None` (`sha256:...` when present)
     - `mode: str` (`"direct" | "plan" | "research"`)
     - `size: str` (`"medium" | "large"`)
     - `output_stores: tuple[str, ...]`
     - `plan_requested: bool`
     - `linker_requested: bool`
     - `has_command_substitution: bool`
     - `explicit_project: SaseProject | None`
     - `explicit_project_raw: str | None` (display-safe target token, never a key)
   - Implement
     `project_target_wires(projects: Sequence[SaseProject]) -> list[dict[str, Any]]`:
     - Build `ProjectTagTargetWire` dicts (`key`, `name`, `aliases`, `workflow_type`,
       `state="enabled"`, `workspace_dir=None`) from the enabled `projects` list so Pass
       1 resolves strictly against the same enabled project catalog as `route_request`
       and never reads `~/.sase/projects/` during unit tests.
   - Implement
     `analyze_request_sase_block(request: AgentRequest, *, projects: Sequence[SaseProject], config: BobSaseConfig, analyzer: SaseBlockAnalyzer | None = None, capabilities: Any | None = None) -> tuple[Route | None, ResolvedSaseBlock | None, list[Refusal]]`
     (or split cleanly into `preflight_sase_block` + `resolve_sase_block_route` +
     `analyze_sase_block_semantics` so `scan.py`, `intake.py`, `commands.py`, and
     `claim.py` share one exact code path):
     1. **Dual-read guard:** If `request.mode in ("agent_plan", "agent_research")` and
        `not request.sase_block.is_absent`: refuse with code
        `legacy_tag_with_sase_block`
        (`"cannot combine #agent_plan/#agent_research with a sase block · use #agent instead, or remove the sase block"`).
     2. **Invalid block guard:** If `request.sase_block.is_invalid`: refuse immediately
        using the first Bob diagnostic code (`unclosed_sase_block`,
        `duplicate_sase_block`, `ambiguous_sase_block_indent`, else
        `invalid_sase_block`) with actionable message and fix — never falling back to
        bare `#agent`!
     3. **Absent block:** Return existing legacy behavior
        (`mode = dispatch_mode(request.mode)`, `size = mode_size(mode)`,
        `output_stores = MODE_STORES[mode]`, `has_command_substitution = False`,
        `explicit_project = None`).
     4. **Present block — Pass 1 (`include_macros=False`):**
        - Call
          `analyzer.analyze(text, include_macros=False, project_targets=project_target_wires(projects))`.
        - If `SaseBlockAnalyzerUnavailableError`: refuse with capability code
          `sase_block_analyzer_unavailable` (deferred as host readiness hold in intake,
          never falling back!).
        - Check Pass 1 project-override errors (`multiple_projects_in_sase_block`,
          `multiple_leading_overrides`, `misplaced_project_override`,
          `ambiguous_project_override`, `disabled_project_override`,
          `unresolved_project_override`) and syntax diagnostics -> refuse fail-closed
          without falling back to `parent_chain` or home.
        - If `top_level_project_refs` is non-empty: resolve `explicit_project_identity`
          against `projects` (`find_projects`). If 0 matches -> refuse
          `sase_block_unknown_project`; if >1 matches -> refuse `ambiguous_route`; else
          produce
          `Route(project, via="sase_block", note=residence_stem(request), value=display_token)`.
        - If `top_level_project_refs` is empty: call existing
          `route_request(request, projects, config.routes)`.
     5. **Present block — Pass 2 (`project=route.project.key`, `include_macros=True`):**
        - Call
          `analyzer.analyze(text, project=route.project.key, include_macros=True, project_targets=project_target_wires(projects))`.
        - Refuse any error diagnostic from `analysis.errors` (including syntax errors,
          unknown directives/macros/args, invalid enums, raw top-level `---`,
          `%{...|...}`, identity `%id`/`%clan`, `%repeat`, etc.), using safe, sanitized
          messages (never leaking project keys or raw vault text).
        - Refuse semantic composition violations matching `work_sase_block.py` /
          `work_sase_swarm.py`:
          - `analysis.has_unresolved_controls` (`sase_block_unresolved_controls`)
          - `len(analysis.dispatch_macros) > 1` (`sase_block_multiple_swarms`)
          - `analysis.dispatch_macros` combined with `analysis.worker_macros` or
            `analysis.planning_markers` (`sase_block_invalid_composition`)
          - `len(analysis.worker_macros) > 1` (`sase_block_competing_workers`)
          - any identity directive (`%id`, `%clan`) or `%repeat`
            (`sase_block_forbidden_directive`)
        - Derive execution metadata:
          - `is_research_swarm = bool(analysis.dispatch_macros) and all(m.task_dispatch and m.task_dispatch.delivery_kind == "research" for m in analysis.dispatch_macros)`
          - `plan_requested = analysis.plan_requested is True`
          - `linker_requested = analysis.linker_requested is True`
          - `effective_mode`: `"research"` if `is_research_swarm`, else `"plan"` if
            `plan_requested`, else `"direct"`.
          - `size`: `"large"` if `plan_requested` else `"medium"`.
          - `output_stores`: `analysis.output_stores` (non-empty tuple always containing
            `"beads"` and `"agents"`, plus `"research"` for research dispatch, `"plans"`
            when `plan_requested`, and `"primary"` unless pure research).
          - `has_command_substitution = analysis.has_command_substitution`.
        - Check mode & capability prerequisites:
          - If `is_research_swarm`: require `config.modes.research`,
            `config.enforcement.enabled`, `enforcement.ready`, `research.ready`, and
            `research_swarm_macro` (or declared macro already resolved in Pass 2).
          - If `plan_requested` (including `#research_swarm(plan=true)`): require
            `config.modes.plan`, `config.enforcement.enabled`, `enforcement.ready`, and
            `plan.ready` (`delegated_parent_close`).

2. **`src/bob_sase/visibility.py`:**
   - Add
     `VisibilityResolver.for_stores(self, project: SaseProject, stores: Sequence[str]) -> StoreVisibility`:
     - Fail-closed aggregation across any ordered non-empty tuple of store names
       (`beads`, `plans`, `research`, `agents`, `primary`): `unknown` if any store is
       `unknown`, `public` if none is `unknown` and at least one is `public`, `private`
       only if every required store is proven `private`.
     - Memoize by `(project.key, tuple(stores))` and refactor `for_project_mode` to
       delegate to `for_stores(project, MODE_STORES[canonical])`.
   - Extend `resolve_store_visibility(visibility, project, mode=None, *, stores=None)`
     so `VisibilityResolver` uses `for_stores(project, stores)` when `stores` is
     supplied while test doubles accepting `(project,)` or `(project, mode)` continue to
     work.

3. **`src/bob_sase/scan.py`:**
   - Extend
     `RouteVia = Literal["sase_block", "override", "sase_project", "stem", "alias"]`.
   - Extend `qualify_exposure(..., stores: Sequence[str] | None = None)` to pass
     `stores` into `VisibilityResolver.for_stores` when present.
   - Extend `ScanItem` with optional metadata: `effective_mode: str | None = None`,
     `sase_block_digest: str | None = None`, `output_stores: tuple[str, ...] = ()`,
     `requires_cmdsub_gate: bool = False`, surfaced cleanly in `ScanItem.to_json()`.
   - Update `classify(...)`, `recheck_destination(...)`, and `scan(...)` to accept an
     optional `analyzer: SaseBlockAnalyzer | None = None`, invoke the unified
     `sase_block` analysis + routing before `qualify_exposure`, and detect
     `mode_capabilities` for both legacy tags and `sase_block`-derived plan/research
     modes.

4. **`src/bob_sase/intake.py`:**
   - Update `Intake` to accept optional `analyzer: SaseBlockAnalyzer | None = None`, run
     `classify` / `sase_block` analysis in `_qualify`, and defer (do not anchor or write
     a refusal row) on `sase_block_analyzer_unavailable` alongside existing
     `_CAPABILITY_REFUSALS`.
   - Add actionable, vault-text-free `_ROW_COPY` entries for all `sase_block` refusal
     codes (`unclosed_sase_block`, `duplicate_sase_block`,
     `ambiguous_sase_block_indent`, `invalid_sase_block`, `legacy_tag_with_sase_block`,
     `multiple_projects_in_sase_block`, `sase_block_unknown_project`,
     `sase_block_unresolved_controls`, `sase_block_invalid_composition`,
     `sase_block_forbidden_directive`, `sase_block_diagnostic`, etc.).
   - Extend `Qualified` with `size: str`, `sase_block_digest: str | None = None`,
     `requires_cmdsub_gate: bool = False`, `research_linker: bool = False`, and
     `output_stores: tuple[str, ...] = ()`.
   - Add `sase_block` capability check when probing `detect_mode_capabilities` so a task
     with `#agent` + `#plan` or `#agent` + `#research_swarm` probes the required plan
     and research SASE capabilities even when no `#agent_plan` / `#agent_research` tag
     is present on any task in the tick!

5. **`src/bob_sase/commands.py` & `src/bob_sase/claim.py`:**
   - Update `run_scan` / `_print_scan` and `_preview_request` / `_print_preview` to
     reflect `sase_block` overrides, derived mode/size/stores, and `$(...)`
     confirmation-gate indicator without exposing project keys or raw block text.
   - Update `claim.py` (`_read_and_check_task` / `_resolve_route_and_privacy`): if the
     claimed task carries an invalid `sase_block`, refuse (`invalid_sase_block`); if it
     carries a present `sase_block` with a `+project` override, resolve it via the same
     `sase_block` route helper so a mismatch with `caller.facts.project_key` refuses
     with `project_mismatch`, and check exposure against the derived `output_stores`.

6. **Unit Tests:**
   - Add `tests/test_sase_block.py` covering every diagnostic, `+project` override
     (valid, unknown, disabled, ambiguous, multi-project, misplaced, private-to-public
     refusal), dynamic output stores (`direct`, `plan`, pure `research`, `research` +
     `plan=true`), `$(...)` detection, dual-read refusal, and missing analyzer
     fail-closed behavior.
   - Extend `tests/test_visibility.py`, `tests/test_scan.py`, `tests/test_intake.py`,
     `tests/test_claim.py`, and `tests/test_preview_area_check.py`.

### Verification

- Run `sase tool run check` in `sase-bob`.

---

## Phase 3: `sase-bob-draft-gate-and-admission`

### Objective

Persist `sase_block` and `sase_block_digest` onto drafted/redo `bob` beads, enforce
`command_substitution_policy = gate_confirm` across both `gate` and `approved` launch
authorities, and enforce exact `sase_block` digest verification at launch and grant
admission.

### Concrete Changes

1. **Dispatch Ledger Migration v10 (`src/bob_sase/ledger/schema.py`, `rows.py`,
   `store.py`):**
   - Append `_V10` migration (never edit `_V1`–`_V9`):
     - `ALTER TABLE requests ADD COLUMN sase_block_digest TEXT`
     - `ALTER TABLE requests ADD COLUMN requires_cmdsub_gate INTEGER NOT NULL DEFAULT 0`
     - `ALTER TABLE requests ADD COLUMN bead_size TEXT`
     - `ALTER TABLE requests ADD COLUMN research_linker INTEGER NOT NULL DEFAULT 0`
   - Update `Request` dataclass and `Request.from_row` with:
     - `sase_block_digest: str | None = None`
     - `requires_cmdsub_gate: bool = False`
     - `bead_size: str | None = None`
     - `research_linker: bool = False`
     - Helper property `effective_size -> str`:
       `self.bead_size or mode_size(self.mode)`.
   - Extend
     `request_fingerprint(..., sase_block_digest: str | None = None, requires_cmdsub_gate: bool = False)`:
     - When `sase_block_digest is None and not requires_cmdsub_gate`, keep the exact
       existing hash input for backward compatibility with legacy requests/tests; when
       either is set, mix `sase_block_digest or ""` and
       `"1" if requires_cmdsub_gate else "0"` into the SHA-256 fingerprint.
   - Thread `sase_block_digest`, `requires_cmdsub_gate`, `bead_size`, and
     `research_linker` through `Ledger.reserve`, `Ledger.reserve_redo`,
     `Ledger.reserve_attached`, and `_insert_request`.
   - Update `Intake._hand_to` to pass these fields to `request_fingerprint` and
     `ledger.reserve`.

2. **Draft & Claim (`src/bob_sase/draft.py`):**
   - Update `bead_draft` and `bead_redo_draft`:
     - When `request.sase_block_digest is not None`: require
       `line.sase_block.is_present` and
       `line.sase_block.revision == request.sase_block_digest` (else raise / hold
       `CHANGED`), pass `sase_block=line.sase_block.text` and
       `sase_block_digest=line.sase_block.revision` into `bob_task_fields(...)`, use
       `size=request.effective_size`, and use `research_linker=request.research_linker`
       (from `analysis.linker_requested`) instead of `config.research.linker`.
     - When `request.sase_block_digest is None`: retain legacy behavior
       (`config.research.linker`, `mode_size(request.mode)`).
     - Creation reason: `"Bob #agent request (sase block)"` when `sase_block_digest` is
       present, else existing `_creation_reason(mode)`.
   - Fix `Drafter._drifted` and `Drafter._reclaim`:
     - **Critical:** When `request.sase_block_digest is not None`, the task line carries
       `#agent` (`line.mode == "agent"`), NOT `#agent_plan` or `#agent_research`! Check:
       - If not claimed: `line.mode == "agent"` and
         `line.intent_digest == request.intent_digest`.
       - Always: `line.sase_block.is_present` and
         `line.sase_block.revision == request.sase_block_digest`.
       - Re-run `recheck_destination` (which re-runs `analyze_sase_block`) and confirm
         effective mode, `bead_size`, `requires_cmdsub_gate`, `research_linker`, and
         output-store visibility still match the reserved request!
     - When `request.sase_block_digest is None`: also require
       `line.sase_block.is_absent` (adding a `sase` block after reserve is drift ->
       `CHANGED`).
   - Fix `Drafter._adoptable`:
     - Verify `match.fields.get("sase_block_digest") == request.sase_block_digest`.
     - If `request.sase_block_digest is not None`, verify `"sase_block" in match.fields`
       and `sase_block_digest(match.fields["sase_block"]) == request.sase_block_digest`;
       if `None`, verify `"sase_block" not in match.fields`.
   - Fix `Drafter._bind`: pass `size=request.effective_size`.

3. **Launch Gate, `$(...)` `gate_confirm`, and Exact Digest Admission
   (`src/bob_sase/launch_gate.py`, `src/bob_sase/handoff.py`):**
   - **Exact digest verification in `LaunchDesk.recheck` and
     `LaunchDesk._bead_matches`:**
     - Both gate launches (`launch()`) and approved-launch grant admission
       (`_grant_one()`) call `recheck(...)`. Enforce:
       1. Live vault task `line.sase_block` matches `request.sase_block_digest`
          (`is_present` with exact `revision == request.sase_block_digest`, or
          `is_absent` when `request.sase_block_digest is None`).
       2. `_route_drifted` re-runs `recheck_destination` (including
          `analyze_sase_block`) and checks effective mode, `requires_cmdsub_gate`,
          `effective_size`, and dynamic output-store visibility against the reserved
          request.
       3. `_bead_matches` checks:
          - `bead.fields.get("sase_block_digest") == request.sase_block_digest`
          - When `request.sase_block_digest is not None`: `"sase_block" in bead.fields`
            and
            `sase_block_digest(bead.fields["sase_block"]) == request.sase_block_digest`.
          - When `request.sase_block_digest is None`: `"sase_block" not in bead.fields`
            and `"sase_block_digest" not in bead.fields`.
       - Any mismatch returns `CHANGED` and holds the request without launching or
         granting.
   - **Enforce `command_substitution_policy = gate_confirm`:**
     - `LaunchDesk._grant_eligible(request)`: return `False` whenever
       `request.requires_cmdsub_gate` is `True` (unattended approved-launch is strictly
       forbidden for `$(...)` blocks).
     - `LaunchDesk.run_stage()`:
       - Under `authority == "approved"`: still run `_stage_cmdsub_gates()`,
         `_repair_gated()`, and `_launch_approved()` for `requires_cmdsub_gate` requests
         so `$(...)` tasks receive their explicit human launch gate while ordinary
         claims continue through `_grant_claimed()`.
       - Under `authority == "gate"`: never include a `requires_cmdsub_gate` request in
         a batch gate; always stage it as its own individual confirmation gate.
     - Confirmation gate spec (`GateMember` & `gate_spec`):
       - Extend `GateMember` with optional `requires_cmdsub_gate: bool = False`,
         `sase_block_text: str | None = None`, `sase_block_digest: str | None = None`,
         and `block_digest: str | None = None`.
       - When building the `GateMember` in `LaunchDesk._member` for a
         `requires_cmdsub_gate` request: read live `line` via `request_for_task` and
         `bead` via `beads.bead`, verify exact `sase_block_digest` on both `line` and
         `bead` (holding `CHANGED` if either drifted), and populate `sase_block_text`,
         `sase_block_digest`, and `block_digest = line.digest`.
       - In `gate_spec(...)` when `member.requires_cmdsub_gate` is `True`:
         - Title: `f"Confirm $(...) launch {member.bead_id}?"`.
         - `presentation.notes`: destination line, explicit warning that the `sase`
           block contains `$(...)` shell command substitution requiring manual review,
           exact `sase_block_digest`, and exact `block_digest` (NO raw vault links in
           `presentation.notes`!).
         - `resources`: add a `role: "preview"` resource
           (`path: "preview/sase_block.md"`) with
           `presentation.preview = "preview/sase_block.md"` containing the exact
           `sase_block_digest`, `block_digest`, and fenced raw `sase_block_text` (using
           a backtick fence longer than any backtick run inside the text).
         - `payload`: include `"requires_cmdsub_gate": True`,
           `"sase_block_digest": member.sase_block_digest`,
           `"block_digest": member.block_digest`.
         - Validate the generated confirmation gate spec via `validate_gate_spec` in
           contract tests!
     - `LaunchDesk.answer(option, gate_id)`:
       - When `authority == "approved"`: allow answering if and only if every `gated`
         member of `gate_id` has `requires_cmdsub_gate == True`; otherwise keep
         returning `GateOutcome("refused", APPROVED_REFUSED_DETAIL)`.
     - `handoff.py`:
       - Ensure `_drain_counts` and `_revert_result` treat pending `cmdsub` gates
         cleanly (keep `handoff --check`/`--apply` accurate when transitioning
         authority, and never disturb an active `cmdsub` confirmation gate during
         `--revert`).

4. **Redo & Harvest (`src/bob_sase/reactions.py`, `src/bob_sase/harvest.py`):**
   - `reactions.py`:
     - Re-run `sase_block` analysis in `_redo_check`; carry `sase_block_digest`,
       `requires_cmdsub_gate`, `bead_size`, and `research_linker` into `reserve_redo`
       and `bead_redo_draft` (refusing/holding if the `sase_block` became invalid or
       changed destination/visibility).
     - Update `_claim_redo` and `_backfill` to use `made.effective_size` /
       `request.effective_size`.
   - `harvest.py`:
     - Verify `_privacy_leak` continues to scan `bead.description` and
       `gates.presentation(gate_request_id)` cleanly (with raw `sase` block text in the
       `preview` resource, `presentation.notes` remains link-free and never
       false-trips).
     - Verify `sase_block` dispatches in `direct`, `plan`, and `research` (including
       `research_linker=True` from `#research_swarm(linker=true)` / `image=true`) map
       honestly through harvest.

5. **Unit Tests:**
   - Update `tests/test_ledger.py` for schema v10 migration and new columns.
   - Extend `tests/test_draft.py`, `tests/test_launch_gate.py`,
     `tests/test_reactions.py`, `tests/test_harvest.py`, `tests/test_handoff.py`, and
     `tests/test_sase_api.py` (including `validate_gate_spec` contract test on the
     `$(...)` confirmation gate!).

### Verification

- Run `sase tool run check` in `sase-bob`.

---

## Phase 4: `sase-bob-e2e-privacy-and-docs`

### Objective

Prove the complete Phase 3 bridge end-to-end against real `bob` (debug build from
`bob-cli`) and real source `sase` / `sase-core`, including privacy-sentinel proofs and
updated reference docs.

### Concrete Changes

1. **Privacy Sentinel Harness (`tests/e2e/privacy.py`):**
   - Update `BobRequestExpectation` and `collect_bob_request_blobs` to support optional
     expected `sase_block` text on matched `agents requests` v2 records while still
     forbidding private markers from leaking onto any public store, ledger table, log
     line, notification, or mismatched surface.

2. **Real-Binary E2E Suite (`tests/e2e/test_real_sase_blocks.py`):**
   - Add `@pytest.mark.e2e` tests using `RealSaseWorld` + real debug `bob` + real source
     `sase` / `sase-core` proving:
     1. **End-to-end `#agent` + Zone 3 `sase` blocks:** modifier-only (`%m:@xlarge`),
        planning (`#plan`), and declared swarm (`#research_swarm(linker=true)`) settle,
        anchor, draft `bob` beads carrying exact `sase_block` and `sase_block_digest`
        (plus derived `size` and `research_linker`), bind without disturbing Zone 3, and
        compile cleanly through real
        `sase.bead.work_sase_block.compile_sase_block_task_prompt`.
     2. **Fail-closed `+project` override & privacy proof:** a task under a
        `private_sources` note carrying `+public-project` inside its `sase` block is
        refused (`private_source`) with zero private sentinel leakage to any public
        store, ledger, or notification; unknown, disabled, or multi-project overrides
        refuse with `⚠️ AGENT:` rows without falling back; a valid `+private-project`
        override routes to the overridden project.
     3. **Malformed `sase` block fail-closed:** unclosed and duplicate direct `sase`
        blocks produce `⚠️ AGENT:` refusal rows and draft zero beads.
     4. **`$(...)` `gate_confirm` enforcement:** a task with `$(echo hi)` in its `sase`
        block is NOT granted under `launch_authority = approved`, receives an individual
        human confirmation gate whose `preview/sase_block.md` contains the raw block
        text and exact digests, and launches only after answering `launch`.
     5. **Exact digest race guard:** editing the vault `sase` block after staging a gate
        (or mutating the bead field) causes launch admission to hold as `changed` and
        submit zero launches.
     6. **Dual-read transition:** legacy `#agent_plan` and `#agent_research` still work
        end-to-end; combining `#agent_plan` or `#agent_research` with a `sase` block
        writes a `⚠️ AGENT:` refusal row and drafts no bead.

3. **Documentation Updates:**
   - `docs/bob-contracts.md`: document `bob agents requests` schema v1/v2 transition,
     `sase_block` object (`absent | present | invalid`, `revision`, `diagnostics`), and
     fail-closed v2 parsing.
   - `docs/dispatch.md`: document `sase_block` intake & two-pass static analysis,
     `+project` override before `qualify_exposure`, dynamic output stores,
     `command_substitution_policy = gate_confirm` (including under `approved` launch
     authority), exact digest admission re-checks, ledger schema v10, `bob` task-type
     `sase_block`/`sase_block_digest` fields, and dual-read transition.
   - `docs/commands.md`: document `scan --dry-run`, `preview`, and `doctor` reporting
     for `sase_block` tasks.

4. **Deployment Readiness Note (No Global Install):**
   - Do NOT run any global `uv tool install` or `cargo install` command. Record exact
     verification evidence and any host-level upgrade/restart note for the epic land
     agent so `athena` upgrades stay gated through `/sase_gate`.

### Verification

- Run `sase tool run check` in `sase-bob`.
- Build debug `bob` from `sase repo open bob-cli` (`cargo build --locked --bin bob`) and
  run `BOB_E2E_BIN="<debug-bob-path>" just e2e` in `sase-bob` (verifying both the new
  `test_real_sase_blocks.py` suite and existing E2E suites pass).
