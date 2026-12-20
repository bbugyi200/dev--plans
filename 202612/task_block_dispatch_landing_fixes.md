---
tier: epic
title: Fix block-scan, block-analysis and host-compile gaps left by the task block
  dispatch epic
goal: Make the landed SASE block analyzer, LSP and bead-work compiler agree with the
  macro grammar, never panic, use core task_dispatch validation, and refuse every
  rendered change to approved launch controls.
parent_bead: dev-z.1.1
phases:
- id: core-fixes
  title: Fix block scan payloads, call validation and override diagnostics in sase-core
  size: medium
  depends_on: []
  description: 'core-fixes: Make parse_tag_at check for its + precondition, validate
    block calls with their : and :: payloads, require #bob to resolve, flag repeated
    leading overrides, and expose validate_task_dispatch through PyO3, with Rust,
    LSP and binding tests.'
- id: host-dispatch
  title: Re-pin sase to the fixed core and validate task_dispatch through it
  size: medium
  depends_on:
  - core-fixes
  description: 'host-dispatch: Ratchet sase-core-revision.txt past core-fixes, replace
    the Python task_dispatch validator with a thin adapter over the core binding,
    fix invalid fixtures, add loader-level plugin, override and absence tests, and
    extend jinja_assist scope typing and catalog parity for bead_id.'
- id: host-block-compile
  title: Align bead-work block compilation with the analyzer and lock rendered controls
  size: medium
  depends_on:
  - host-dispatch
  description: 'host-block-compile: Bind worker framing as the bead argument, reconcile
    analyzer and macro-grammar call extents in the swarm and single-worker paths,
    reject rendered directive changes, add the plan''s literal example and preservation
    tests, and rerun the host and plugin checks.'
proposed_by: bbugyi200.athena.dev-z.1.1.land
proposed_with: claude/opus
create_time: 2026-12-19 21:50:50
status: done
bead_id: dev-z.1.1.11
---

- **PROMPT:** [prompts/202612/task_block_dispatch_landing_fixes.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/task_block_dispatch_landing_fixes.md)
- **PARENT:** [202612/task_block_dispatch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch.md)
- **BEAD:** [dev-z.1.1.11](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-z/dev-z.1.1.11.md)

# Fix block-scan, block-analysis and host-compile gaps left by the task block dispatch epic

This child epic finishes work the `dev-z.1.1` land agent found incomplete while
verifying `plan:202612/task_block_dispatch.md`. All ten phases of that plan landed:

- sase-core: `c23f4e79`, `98f2474e`, `6433633c`, `7ec015d8`, `c971c17c`.
- sase: `f73ccb2003`, `33968893bb`, `3f2f0ccef1`, `aabfcc85a8`, `b8b793ccbb`. It is
  pinned to core `c971c17c`.
- sase-research-artifacts: `4108508`, `793471e`.

The land agent reproduced the defects below through the built `sase_core_rs` binding.
Each one comes from that epic's commits. Read the land note on `dev-z.1.1`
(`sase bead read dev-z.1.1 -r "<why>"`) for the triage record. Do not redo the follow-up
triage it settled (`dev-10`, `dev-11`, `dev-u`).

Open each repository with `/sase_repo` from the host checkout and work only in the
printed root:

- `sase repo open gh:sase-org/sase-core -r "<specific reason>"`
- `sase repo open sase -r "<specific reason>"`
- `sase repo open gh:sase-org/sase-research-artifacts -r "<specific reason>"`

Follow each repository's `AGENTS.md`. For host work, read `lint_and_test.md`,
`macros.md` and `symvision.md` with `/sase_memory_read -p sase`.

Governing decisions:

- `decisions:rust-core-required`: shared parsing and validation live in sase-core. The
  host keeps thin adapters.
- `decisions:guarded-recipes` and `decisions:check-full-is-explicit`: run
  `sase tool run check` and never `just check-full`.
- `decisions:single-turn-agents`, `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`: route long commands through
  `/sase_monitor` and finish through `/sase_final`.
- `decisions:global-install-is-human-only`: use local environments only.
- `decisions:project-labels-never-keys`: keep display names distinct from storage keys
  in any project diagnostic text.

## Reproduced defects

1. **Tag check without its precondition.**
   - `parse_tag_at(text, plus)` (`crates/sase_core/src/project_tag/scan.rs`) assumes
     `text[plus] == '+'` and slices `text[plus + 1..]`.
   - `editor/sase_block/scan.rs::is_line_action` calls it at every payload line start,
     and `project_tag/prompt_start.rs::clan_summary_end` calls it at every summary line
     start. Neither caller checks for `+`.
   - Result: the block scanner clips `#research_swarm:: Compare, x ]] (y)\nmore lines`
     after the first line, because `ore` parses as a tag.
   - It drops the whole body of `#research_swarm::\nbody text`.
   - It panics on a continuation line that starts with a multibyte character. Both of
     these panic with `PanicException ... is not a char boundary`:
     - `analyze_sase_block("#research_swarm:: a\n日本語")`
     - `project_tag_scan("%clan(x):: summary line\n日本語 more\n+sase do it")`
2. **Calls validated without their payload.**
   - `editor/sase_block/analyze.rs::parsed_call` validates a call with the wire `args`.
     `scan.rs::call_wire` deliberately moves the `: ` / `::` payload out of those args
     into `framing`.
   - Result: `#bd/work_task: dev-7` reports a false `missing_required_arg` for
     `bead_id`, while `#bd/work_task:dev-7` and `#bd/work_task(dev-7)` are clean. A
     `#name(a=1):: text` call loses its trailing positional.
3. **`#bob` is a worker by name only.** It counts as an explicit worker and is exempt
   from `unknown_macro` even when the supplied catalog has no `bob`. The parent plan
   asks that the _resolved_ workflow be recognized.
4. **Repeated leading overrides of one project are not flagged.**
   - Leading overrides are deduplicated by identity, so `+dev +notes` (two aliases of
     one project) emits no `multiple_leading_overrides`.
   - Meanwhile `sase_macro_lsp/src/server/documents.rs` sees `leading.len() != 1` and
     silently disables catalogs.
   - The parent plan says "enforce at most one leading override".
5. **Python reimplements the core task_dispatch validator.**
   - `src/sase/macro/task_dispatch.py` hand-validates (`_parse_task_dispatch`,
     `_validate_task_dispatch`) instead of using the core validator. The parent plan
     says "Use core validation".
   - Test fixtures in `tests/test_macro_sase_block.py` and
     `tests/test_bead/test_work_sase_block.py` build declarations the loader would
     reject (for example `output_stores=("artifacts",)`).
   - The loader-level plugin discovery, override and absence tests the plan asked for
     are missing.
   - `macro/jinja_assist.py` scope typing and the catalog parity tests were not extended
     for `bead_id`.
6. **Call-extent disagreement between the two grammars.**
   - `src/sase/bead/work_sase_swarm.py::_parse_call_arguments` re-parses
     `rendered_block[call.start:]` with the Python grammar. It fails closed ("the
     analyzer and macro grammar disagree about the call extent") whenever the extents
     differ.
   - Rust trims trailing whitespace and clips a payload at a top-level action line;
     Python does neither. So a block ending in a blank line or trailing spaces is
     refused.
   - The single-worker compiler (`work_sase_block.py`) has no extent check. A `::`
     payload followed by a bare `#plan` or `%x` line counts as top-level for the
     analyzer, but the Python launcher would bind that line into the macro's text.
7. **Rendered directives are only partly checked.**
   - `work_sase_block.py::_verify_rendered_invariants` compares project refs, identity
     directives, `%repeat`, the macro signature, stores, plan/linker and model facts.
   - A Jinja value or command output that adds or changes `%dispatch`, `%wait`, `%queue`
     or `%effort` passes and reaches the launched prompt. This breaks the parent plan's
     "reject changes to the approved route".

## core-fixes

Work in the opened sase-core root.

### Tag precondition

- Make `parse_tag_at` return `None` unless `plus < text.len()` and the byte at `plus` is
  `b'+'`. This fixes the panic and the false tag matches at every call site.
- Also guard the call in `editor/sase_block/scan.rs::is_line_action` with
  `token.starts_with('+')`, so the intent is explicit.
- Do not change what counts as a line action otherwise. The core test
  `framing_line_payload_is_not_a_top_level_plan_call` (a bare `#plan` line after a `::`
  payload is a top-level call) stays green.

Add block-scan tests for:

- prose continuation lines (the `more lines` case), checking both lines in `framing`;
- `#research_swarm::\nbody text`, where the body is kept;
- a blank-line continuation;
- continuation lines that start with `日`, `é` or an emoji: no panic, correct byte
  ranges, and UTF-16 ranges after the multibyte text.

Add `project_tag` tests where `%clan(x):: summary line\n日本語 more\n+sase do it` does
not panic and the summary ends at the `+sase` line. Add a PyO3 round trip of
`analyze_sase_block` with a multibyte continuation line.

### Payload-aware call validation

- In `editor/sase_block/analyze.rs::parsed_call`, when the call has `framing`, append
  the framing as the trailing positional `ParsedMacroArg`. This matches the Python
  grammar, which binds `: ` / `::` text as the next positional.
- Keep the wire unchanged: `args` still excludes the framing, and `framing` still
  carries its text and ranges. The host and editor read both.
- Use the argument's name span, not its value span, for name diagnostics where the wire
  provides it.
- Keep the dispatch prompt relaxation (`entry_for_validation`) unchanged. Ordinary
  macros stay strict.

Test that:

- `#bd/work_task: dev-7` has no diagnostic;
- `#name(a=1):: text` binds the positional;
- a required-text macro written with `: text` is clean;
- `#research_swarm:: Compare` and a bare `#research_swarm` still pass through the
  relaxed prompt;
- a genuinely missing argument is still reported.

### Resolved `#bob` worker

- In a pass with a non-empty macro catalog, treat `bob` as an explicit worker only when
  it resolves in that catalog. Otherwise it gets the ordinary `unknown_macro` diagnostic
  and is not a worker.
- The discovery pass, where `macros` is empty, keeps its current behavior.
- Test a resolved `bob` workflow without the `work_task_bead` tag (still a worker), an
  unresolved `#bob(...)` in a populated catalog, and the discovery pass.

### Repeated leading overrides

- Emit `multiple_leading_overrides` on every leading override after the first, whether
  or not it resolves to the same identity. `multiple_projects_in_sase_block` stays
  specific to distinct identities.
- In `sase_macro_lsp`, keep catalogs disabled for more than one leading override, but
  make sure the document shows the analyzer's `multiple_leading_overrides` diagnostic.
  Users must never see catalogs disappear silently.
- Add an analyzer test for `+dev +notes` where both names alias one target, and a
  `tests/virtual_documents.rs` case asserting the diagnostic is present.

### validate_task_dispatch binding

- Bind the existing core `parse_task_dispatch` + `validate_task_dispatch` as the Python
  function `validate_task_dispatch`.
  - Put it in the binding domain that already binds `macro_catalog`. Find it with
    `rg -l` on a sibling function under `crates/sase_core_py/src/*/`.
  - Follow the AGENTS.md "Add a core function and expose it to Python" recipe:
    `#[pyfunction]`, `#[pyo3(name = "validate_task_dispatch")]`, request `*Wire`
    deserialization, `PyValueError` mapping and `serialize_to_py`.
  - Register it in that domain's `register_<domain>`.
- The request carries:
  - the raw `task_dispatch` value (any JSON/YAML value);
  - the macro's input hints: name, type, required/default (including `null`), and
    repeatable, in the shape `MacroInputHint` already uses.
- It returns the normalized `TaskDispatchWire`, or raises with the same messages the
  catalog loader reports.
- Keep the wire additive. Do not edit versions or changelogs.
- Round-trip tests in that domain's `tests.rs`:
  - the exact parent-plan declaration, with short and long input forms;
  - a nullable `diagrams`;
  - misspelled keys, missing and duplicate inputs, conflicting roles and unsupported
    stores;
  - non-mapping values;
  - an absent declaration, which is not an error at the adapter level.

### Verify

1. Run `just test -p sase_core sase_block`, `just test -p sase_core project_tag`, the
   `sase_core_py` filters for `analyze_sase_block` and `validate_task_dispatch`, and
   `just test -p sase_macro_lsp`.
2. Run `sase tool run check` in sase-core.
   - Check `sase bead list -T flake` before treating a load-only failure as yours.
   - The `query_cache` timing flake is `dev-11`.

## host-dispatch

Work in the opened sase root after core-fixes has landed on sase-core `master`.

### Re-pin and build

1. Run `just ratchet-core-revision`.
2. Confirm `sase-core-revision.txt` names a published revision that contains the
   core-fixes commit: `git merge-base --is-ancestor <core-fixes sha> <pinned sha>` in
   the opened core root.
3. Build the local extension from a matching core checkout, with `SASE_CORE_DIR` set to
   the opened core root.
   - Agent-opened sase checkouts carry their own `sase/repos/linked/sase-core`, which
     can lag. Check its `git log -1` before trusting `just install-venv`.
   - Never pin an uncommitted tree or change release version pins.
4. Confirm that `require_rust_binding("validate_task_dispatch")` and
   `require_rust_binding("analyze_sase_block")` load from the host test environment.

### Core validation adapter

- Replace `_parse_task_dispatch` and `_validate_task_dispatch` in
  `src/sase/macro/task_dispatch.py` with a thin adapter over the binding.
  - Keep the public `TaskDispatch` dataclass (with `to_mapping`) and
    `task_dispatch_from_mapping(mapping, inputs, *, source_path=None)`.
  - Convert `InputArg` to the binding's input hints.
  - Raise `MacroValidationError` with the source path and the core message.
- Loaders must keep routing that error to `record_load_issue` and skipping the macro,
  never downgrading it to a macro without dispatch.
- Delete the Python-only helpers that no caller needs any more, and keep Symvision
  clean. Test references never keep a public symbol alive.
- Replace the invalid `TaskDispatch(...)` fixtures in `tests/test_macro_sase_block.py`
  and `tests/test_bead/test_work_sase_block.py` with declarations the loader accepts.
  Rejection cases that need them stay explicit.

### Loader tests

Add loader-level tests that run through the real loader entry points:

- A plugin macro with `task_dispatch` is discovered with its metadata.
- A project or user macro that shadows that plugin macro keeps the winner's declaration
  or its absence.
- A macro without the field loads with `task_dispatch is None`.
- A malformed declaration is a recorded load issue, not a silently undeclared macro.
- Namespaced copies keep the declaration.

### Jinja scope typing

- Extend `src/sase/macro/jinja_assist.py` so that `JinjaScopeKind` and any availability
  typing mirror the core wire values, including `sase_block` and the bead-bound rule.
  Docstrings should describe `bead_id` the way the core does.
- Extend `tests/test_macro_jinja_catalog_parity.py`:
  - `bead_id` is a catalog `Sase` `str` variable;
  - with a bound bead, `_build_named_args` names equal the catalog names;
  - unbound, `bead_id` is absent. Clear `SASE_BEAD_ID`, `SASE_PHASE_BEAD_ID` and
    `SASE_ARTIFACTS_DIR` explicitly so the tests are environment-independent.
- In `axe/run_agent_exec.py::_build_named_args`, pass the run context's artifacts
  directory to `resolve_assigned_bead_id` when the context carries one, and keep the
  existing precedence.

### Verify

Run the focused suites, then `sase tool run check` in sase.

- When `sase/repos/linked/sase-bob` is absent, the symvision stage fails on the five
  known sase-bob URI pragma errors (`dev-10`).
  - Continue past it with `-k` and confirm that every other stage, the scoped tests and
    Symvision for the files you touched pass.
  - Do not fix `dev-10` here.
- Tests that `git rebase --continue` need `GIT_EDITOR` unset or `true` (`dev-u`).

## host-block-compile

Work in the opened sase root on top of host-dispatch.

### Worker framing as bead argument

- In `src/sase/bead/work_sase_block.py::_validate_explicit_worker`, when a non-`bob`
  worker has `framing` and no positional argument, treat the stripped framing text as
  its positional bead argument.
- `#bd/work_task: dev-7` on task `dev-7` compiles once, without adding a default worker.
- `#bd/work_task: dev-8` on `dev-7` is refused before any mutation.
- Keep the named `bead_id` and `#bob` handling.

### Call extents

The analyzer's extent is authoritative. Divergence must either be harmless or refused,
never launched silently.

- **Swarm path.** `work_sase_swarm.py::_parse_call_arguments` parses
  `rendered_block[call.start:call.end]`. It fails closed only when the Python grammar
  does not consume exactly that slice as one inline reference.
  - Lines after the analyzer extent stay surrounding controls, under the existing rules.
  - With core-fixes in place, multi-line prose framing is carried whole into the
    declared prompt slot.
  - Blocks ending in blank lines or trailing spaces compile.
- **Single-worker path.** For every resolved call with `framing`, compare the analyzer
  extent with the Python grammar's extent over `rendered_block[call.start:]`, ignoring
  trailing whitespace.
  - If Python would bind more, a top-level action line follows a `::` / `: ` payload.
    Raise `SaseBlockCompileError` before cleanup, claim or checkpoint.
  - Name the line in the error and tell the author to move it before the call.
  - Never launch text whose macro binding differs from what was analyzed.

Test:

- multi-line prose framing, with full framing in the prompt slot;
- trailing blank lines and trailing spaces;
- a `%wait:` or bare `#plan` line after a `::` payload, refused on the single-worker
  path and treated as a surrounding control on the swarm path, under the existing
  `%dispatch`/conflict rules;
- multibyte continuation lines.

### Rendered directive invariants

Extend `_verify_rendered_invariants`:

- Reject rendering that adds or removes any top-level directive. Compare the multisets
  of canonical directive names between the authored and rendered analyses.
- Reject rendering that changes the value of a directive whose authored raw text holds
  no Jinja (`{{` or `{%`).

This covers `%dispatch`, `%wait`, `%queue`, `%effort` and the other controls, and keeps
the existing identity, `%repeat`, model, project and fan-out checks.

Add zero-mutation refusal tests in which a Jinja value and command output inject
`%dispatch:<machine>` and `%wait:<name>`. Mirror the existing project-tag and `---`
injection tests. Keep dry runs free of substitution execution.

### Literal and preservation tests

- **Literal example.** Add the parent plan's literal example. Configure the project
  catalog so `+dev` is the canonical prefix. For a block with `+dev %m:@xlarge #plan` on
  task `dev-7`, assert exactly this ordered content, with no duplicate controls:

  ```text
  +dev
  %id(!dev-7, bead=dev-7)
  %m:@xlarge
  #bd/work_task:dev-7
  #plan
  ```

- **Preservation.** Add positive tests that `%effort`, `%q`, `%dispatch`, `%wait`, a
  rollover macro and trailing prose survive single-worker compilation unchanged and in
  order.

### Verify

1. Run `tests/test_bead/test_work_sase_block.py`,
   `tests/test_bead/test_work_sase_swarm.py`, `tests/test_cli_work_task.py`-style
   suites, and the legacy `test_cli_work_research_task.py`.
2. Run `tests/test_bead/test_work_sase_swarm_real_plugin.py` with `PYTHONPATH` set to
   the opened plugin's `src`. It skips against the older PyPI plugin, so a skip is not a
   pass.
3. Run `sase tool run check` in sase, handled as in host-dispatch.
4. In the opened sase-research-artifacts root, set
   `SASE_RESEARCH_ARTIFACTS_SASE_SOURCE_DIR` and
   `SASE_RESEARCH_ARTIFACTS_SASE_CORE_SOURCE_DIR` to the opened host and core roots. Run
   `sase tool run check` and `just test-wheel` to prove the plugin still passes against
   the re-pinned host.

## Verification and landing

- Each phase worker verifies its own changes and checks `sase bead epic-symbols` for its
  phase. It closes only its own phase.
- Record out-of-scope discoveries, and failures that reproduce unchanged on a clean
  base, as `PROPOSED FOLLOW-UP:` notes. Do not create beads or alter memory.
- The child land agent verifies:
  - the final sase pin contains every core-fixes commit;
  - the three repositories' `sase tool run check` results, the wheel test and the
    real-plugin proof;
  - every defect listed above is fixed and has a regression test.
- After the child epic lands, its land agent resumes the interrupted `dev-z.1.1` landing
  through this plan's `parent_bead` link, following the `dev-z.1.1` land note.
