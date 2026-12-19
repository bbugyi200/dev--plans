---
tier: epic
title: Compile task-owned SASE blocks into bead-bound launches
goal:
  Give editors, intake and bead work one static block contract and launch direct tasks
  and declared research swarms with deterministic owners.
parent_bead: dev-z.1
phases:
  - id: bead-scope
    title: Add bead-aware Jinja assistance to the Rust editor
    size: small
    depends_on: []
    description:
      "bead-scope: Implement RunNeedsBead and SaseBlock in sase-core, including
      completion priority, hover, scope variables and wire tests."
  - id: dispatch-schema
    title: Validate and retain task_dispatch in Rust
    size: medium
    depends_on: []
    description:
      "dispatch-schema: Validate task_dispatch against macro inputs, expose its schema
      to editor consumers and retain the contract through Rust catalog loading and
      resolution."
  - id: block-scan
    title: Scan executable block syntax and preserve source ranges
    size: medium
    depends_on:
      - dispatch-schema
    description:
      "block-scan: Build the pure Rust block scanner for top-level projects, calls,
      arguments, directives, fan-out and command substitution, with literal-zone and
      Unicode fixtures."
  - id: block-api
    title: Resolve block semantics and publish analyze_sase_block
    size: medium
    depends_on:
      - block-scan
    description:
      "block-api: Resolve calls against supplied project and macro catalogs, validate
      dispatch and work roles, and test diagnostics through the registered PyO3 binding."
  - id: virtual-documents
    title: Isolate block scope and project catalogs per LSP document
    size: medium
    depends_on:
      - bead-scope
      - block-api
    description:
      "virtual-documents: Thread URI and leading project context through sase_macro_lsp,
      use the block analyzer and scope for virtual documents, and test interleaved
      projects in one server."
  - id: segment-boundaries
    title: Keep fenced separators inert throughout bead launch
    size: small
    depends_on: []
    description:
      "segment-boundaries: Align sase bead preview, cleanup and launch with fence-aware
      segment boundaries, including forced reuse and preservation of literal examples."
  - id: host-contract
    title: Pin landed core and carry dispatch metadata into the host
    size: medium
    depends_on:
      - virtual-documents
      - segment-boundaries
    description:
      "host-contract: Ratchet sase to the landed core, propagate task_dispatch through
      frontmatter, plugin, macro and workflow loaders, and bind bead_id in the actual
      Jinja execution context."
  - id: swarm-template
    title: Render bead-bound research identities and delivery in the template
    size: medium
    depends_on:
      - host-contract
    description:
      "swarm-template: Declare task_dispatch and append optional bead_id in
      sase-research-artifacts, render owned members and report delivery, and test
      expansion and the installed wheel."
  - id: task-compiler
    title: Compile single-worker blocks and expose the Python analysis API
    size: medium
    depends_on:
      - host-contract
    description:
      "task-compiler: Add the shared Rust-backed Python adapter, render only the block,
      validate its effective project and launch intent, and integrate implicit and
      explicit workers into sase bead work."
  - id: swarm-launch
    title: Connect declared swarms to task preflight and launch
    size: medium
    depends_on:
      - task-compiler
      - swarm-template
    description:
      "swarm-launch: Compile task_dispatch calls by contract, preserve authoritative
      ownership through selection and rollback, and verify the real plugin with the
      pinned host alongside legacy research."
proposed_by: bbugyi200.athena.dev-z.1
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-19 16:01:25
status: wip
---

- **PROMPT:**
  [prompts/202612/task_block_dispatch.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/task_block_dispatch.md)
- **PARENT:**
  [202612/sase_macro_code_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

# Compile task-owned SASE blocks into bead-bound launches

This child epic delivers `sase-core-dispatch` from
`plan:202612/sase_macro_code_blocks.md`. The research snapshot is
`file:explicit:36a4181de244f1effd8b84b5`, especially section 3. No previous phase notes
or implementation were present. The inspected revisions were `sase-core` at `b8e25f7b`,
`sase` at `bddc624aa0` (already pinned to that core) and `sase-research-artifacts` at
`b9aecfc`. The new analyzer, scope and dispatch declaration were absent. Recheck current
revisions before editing.

## Scope and handoff

The input is the exact dedented UTF-8 block interior. Drafts get editor support without
a bead. Only the later bridge may arm work from `#agent`, qualify exposure, store the
block and digest, or verify a human launch approval. Leave the vault, task schema,
legacy tag retirement, clients, deployments and memory untouched. The legend choices
remain bare fences, scoped snippets, short inline cards, `gate_confirm` for `$(...)` and
the approved decision records confined to the Bob CLI phase.

Open only the needed repositories with `/sase_repo` from the host checkout, using
`sase repo open <ref> -r "<specific reason>"` for `gh:sase-org/sase-core`, `sase` and
`gh:sase-org/sase-research-artifacts`. Use the printed roots and follow each
`AGENTS.md`. Read project notes through `/sase_memory_read` with `-p sase`, including
`macros.md` and `lint_and_test.md` for host work. Follow `decisions:rust-core-required`
and `decisions:project-labels-never-keys`. Rust owns shared parsing and validation.
Python supplies the effective catalogs, runs existing template and plugin code, and
orchestrates launch. Keep display names distinct from storage keys.

## Rust language and editor

### bead-scope

In `crates/sase_core/src/editor/jinja/` extend `wire.rs` with `RunNeedsBead` and
`SaseBlock` (snake-case wire values). Register `bead_id` as a `str` from `Sase` in
`catalog.rs`. Update `assist.rs` availability, ranking and hints, `hover.rs` and
`scope_vars.rs`. Describe the ID as the bead bound to the run, drafted for an armed
task. In block scope it comes first among matching built-ins and is known even before
arming. Elsewhere keep it conditional on a bound run and respect the existing pre-run
input rules and declared input shadowing. Test empty and partial completions, hover,
scope lists, serialization and ordinary prompt, repeat, wait and macro behavior.

### dispatch-schema

Make this declaration valid on a macro or workflow with the referenced inputs.

```yaml
task_dispatch:
  prompt_input: prompt
  bead_input: bead_id
  delivery_kind: research
  output_stores: [research, agents]
  plan_arg: plan
  linker_args: [linker, image, diagrams, audio]
```

Add one typed Rust contract and validator. In `editor/frontmatter.rs` register the
field, documentation and ranged diagnostics in the shared validation and hover paths.
Keep macro-only metadata separate from the ad hoc panel's fixed editor controls.
Validate the mapping, required keys, scalar and sequence types, distinct entries,
supported delivery and store names, and referenced inputs in both short and long input
forms. Check the text prompt, optional word bead ID, and boolean plan and linker
controls, including nullable `diagrams`. Reject misspellings, missing inputs,
conflicting roles and malformed declarations. Omission remains valid.

Preserve metadata and tags with the winning definition through `macro_catalog/` parsing,
macro-to-workflow conversion and editor catalog projection. Supply structured inputs and
dispatch information to block analysis without inferring them from a truncated preview.
Keep older payloads readable with absent metadata. Exercise valid and invalid
definitions through core validation, the binding and catalog tests, including a shadowed
plugin and fields without a dispatch declaration.

### block-scan

In `crates/sase_core/src/editor/sase_block/` provide a pure source scan over `*Wire`
values. Reuse `project_tag`, `editor/macro_args.rs`, directive and alternation scanners,
launch segment rules, prompt literal zones and `prompt_command_substitution`. Return
ordered half-open UTF-8 byte ranges for whole calls, arguments, framing, project
references and directives. Keep editor diagnostics convertible to UTF-16. Recognize
leading `+project` and workspace forms such as `#gh:` and `#git:`. Keep unknown targets
visible for refusal. Distinguish nested arguments and line payloads from top-level
actions. Preserve `::` text containing commas, `]]` and parentheses. Recognize
`#bd/work_task:{{ bead_id }}` as one call even though the Jinja expression contains
spaces. Keep its unresolved argument span until the host can bind it.

Report canonical directives and aliases, including `%m`/`%model`, `%id`, `%clan`,
`%dispatch`, `%wait`, effort and queue, and raw segment and alternation spans. Detect
unescaped balanced `$(...)` even inside executable arguments. Exclude literal comments,
code and disabled regions consistently with the execution grammar. Test nested commands,
escapes, Unicode, malformed calls, fenced decoys, a leading `---` and real fan-out.
Never run commands, render Jinja, open projects or allocate names during analysis.

### block-api

Export `sase_core::editor::sase_block::analyze_sase_block` as a free function. Take
source text and caller-supplied catalog snapshots. Allow project discovery before
resolving calls against the effective project's catalog. Return `project_refs`,
`macros`, `directives`, `has_command_substitution` and `diagnostics`. Carry raw ranges,
resolved names, positional and named arguments, tags, `task_dispatch` metadata,
effective plan/linker inputs and model-setting facts. Identify `#plan`, `#tale`, `#epic`
and `#if_so_plan`. Respect overrides, aliases and trust restrictions.

The shipped `bd/work_task` has `work_task_bead`. The actual `bob.yml` workflow at
`sase-bob` revision `960159a` takes a locator and optional mode and lacks that tag.
Recognize this resolved workflow as an explicit worker too. Preserve strict tag lookup
for the default worker. Test a renamed tagged worker and an unrelated macro. A missing
or stale swarm declaration must fail before direct work can be selected.

Reuse editor diagnostics for syntax, unknown directives, missing or duplicate arguments,
bad names, types and enum choices. In a block allow the declared prompt to be omitted
for automatic supply. Keep ordinary macro validation strict. Emit
`multiple_projects_in_sase_block` for distinct targets, resolve aliases by identity and
enforce at most one leading override. Flag unresolved, disabled, misplaced or ambiguous
overrides, competing workers, a separate planner with a dispatch macro, user identity
directives, raw top-level `---` and `%{...|...}` or equivalent fan-out. Explain how to
use a declared swarm or its `plan=true` option. Treat unresolved routing or delivery
controls as unsafe to infer. A command flag is a fact for the bridge's confirmation
gate, never authorization or a blanket ban.

Register `py_analyze_sase_block` under `analyze_sase_block` in
`crates/sase_core_py/src/editor_content/` or the matching editor domain. Use the domain
registration hook, request deserialization, exception mapping and `serialize_to_py`.
Round-trip valid, malformed and multilingual fixtures through the registered module,
including a bare swarm, `plan=true`, implied linker, a second dispatch macro name and an
invalid enum. Keep the wire additive.

### virtual-documents

`crates/sase_macro_lsp/src/server/initialize.rs` currently derives one project and cache
key from the root. Retain that default for regular documents. Parse encoded `project`
and `bob_block=1` on non-file virtual URIs. Cover both
`sase-block://capture?project=dev&bob_block=1` and
`sase-block://vault/note#42?project=dev&bob_block=1`. The latter stores parameters
inside the fragment. Resolve against known projects. Never use URI text as a directory.

Carry the context through `state.rs`, `documents.rs`, `mod.rs` and `jinja.rs`. Recompute
from current text on open and change and drop on close. A valid leading project
overrides the URI inference. Surface invalid targets without borrowing another project.
Preserve the URI in handlers that currently drop it for non-file documents. Use
document-specific configuration in `catalogs.rs`, `completion.rs` and `actions.rs` for
macros, snippets including `#{project}`, hover, definitions, diagnostics, semantic
tokens and fixes. Key cached entries and refreshes by effective project and trusted
root. Preserve server-wide capabilities, palette, spacer behavior and normal file
scopes.

Interleave two virtual URIs with conflicting macro definitions in one server. Change and
clear an override, refresh, close and reopen. Assert disjoint completions and hover,
correct snippet expansion, UTF-16 ranges after emoji, no false unknown `bead_id` or
missing dispatch prompt, and no regressions in ordinary documents.

## Host and plugin

### segment-boundaries

In `sase/src/sase/bead/` the current `cli_work_cleanup_selection.py`,
`cli_work_cleanup_apply.py`, `cli_work_legacy_preview.py` and `cli_work_launch.py` split
on raw newline-delimited `---`. Use the same fence-aware segment contract at each step,
via `split_segments_protecting_fences` or retaining structured segments. Keep empty
selection, ordering, names, environment count and existing epic handling intact. Test
quoted separators and fake `%id` lines inside long fences through preview, cleanup and
launcher capture alongside a real second segment. No change to legacy research rewriting
is needed.

### host-contract

After all Rust work lands, run `just ratchet-core-revision` in `sase`. Verify
`sase-core-revision.txt` contains a published revision including the binding, scope and
LSP changes. Check ancestry and build the local extension from a matching checkout using
`SASE_CORE_DIR` set to the opened core root. Do not pin an uncommitted tree or change
release version pins. Confirm the binding loads from the host test environment.

Carry optional `task_dispatch` through `src/sase/macro/prompt_frontmatter.py` parsing,
round trips and clearing, `frontmatter_schema.py` validation, `models.py`,
`workflow_models.py` and `macro_to_workflow`. Cover `_loader_sources_common.py`,
`loader_sources_plugins.py`, config entries, `workflow_loader_definition.py` and
namespaced copies. Use core validation and report load errors without silently
downgrading malformed metadata. Test plugin discovery, overrides and absence.

In `axe/run_agent_exec.py::_build_named_args` use the existing
`resolve_assigned_bead_id` precedence for the current run. Make the same value available
where runtime templates render. Leave the key absent when unbound, preserve namespace
collision checks and macro input precedence. Extend `macro/jinja_assist.py` scope typing
and catalog parity tests. Exercise a real rendered prompt with and without a bead and
verify ordinary unbound swarm expansions.

### swarm-template

In `src/sase_research_artifacts/xprompts/research_swarm.md` add the exact declaration
above and append `bead_id` with `type: word` and `default: null` after `plan_model` to
preserve positional calls. For an omitted ID preserve `research.{@1}`, defaults,
provider filtering, queue, wait, fork and report behavior. For a supplied ID derive
`research.{{ bead_id | replace('.', '_') }}` once. Use that clan in every reference,
including prose, conditional members and dependencies. Emit
`%id(!<member>, clan=<clan>)` for peers and the single
`%id(!<clan>.final, bead=<original-id>)` with the lead's `%clan`. Keep quoted task text
out of the clan directive's summary argument.

Follow the delivery semantics of `work_research.py` in the template. Without a linker
the lead registers the canonical report, records the structured return with both
`file:explicit:…` and `research:…` evidence and closes only the assigned task. With
`run_linker` the lead registers the intermediate `__final.md` and keeps the task open.
Only the linker publishes the canonical report, registers it, returns evidence and
closes. Avoid duplicate registration when planning also consumes the report. Keep `plan`
independent of `run_linker` and preserve deferred runtime Jinja. Keep the plugin generic
and its `test_no_bob_dependency.py` invariant intact.

Extend `tests/test_macro_loading.py` and packaging coverage. Render full segments for no
ID, a dotted ID, defaults, explicit linker, `gemini=true, grok=true, image=true`,
diagrams and audio separately, `plan=true` alone and combined, model overrides and `::`
framing. Verify owners, waits, provider filtering, flags, exactly one publisher and
parseable repeated evidence options.

### task-compiler

Expose `sase.macro.sase_block.analyze_sase_block` as the shared typed adapter over
`require_rust_binding("analyze_sase_block")` for this compiler and the later bridge.
Allow the bridge to obtain project facts before choosing its catalog, then supply
effective-project analysis with diagnostics, stores, planning and linker facts. Test
both passes without shell, workflow, store or launch effects.

Route a present `issue.task_type_fields["sase_block"]` on a `bob` task through
`bead/work_sase_block.py` from `cli_work_task.py` before legacy mode selection or
default worker lookup. Absent fields preserve existing task and research paths. Require
agreement between an explicit override and the bead's resolved project before stripping
the exact override span and emitting one canonical prefix via `vcs_launch_prefix`.
Reject invalid input with `TaskBeadWorkError` before destructive cleanup, claim or
checkpoint. Never retry an invalid block as ordinary work.

Render the authored block with `issue.id` before macro binding, even when the caller has
a different `SASE_BEAD_ID`. Reuse guarded source rendering and read-only expansion for
preview. Preserve deferred runtime variables and protected text. Reanalyze the rendered
block and reject changes to the approved route, identity, delivery, planning or fan-out
facts. Keep command provenance intact. Static analysis and dry runs must never execute
substitutions. Do not promote generated text to human source. `gate_confirm` and the
exact digest check belong to `dev-z.3`.

Share existing helpers in `work_prompt.py`. Emit one project prefix, one
`%id(!<id>, bead=<id>)` and one effective model. Respect an explicit directive or
model-setting macro, otherwise use the stored model or size default. Preserve effort,
queue, dispatch, waits, rollover macros, feedback and prose. For an empty or
modifier-only block insert the resolved worker, normally `#bd/work_task:<id>`. For
`#bd/work_task:{{ bead_id }}` or `#bob(<locator>)` keep the explicit invocation once.
Reject a conflicting bead ID. Apply `phase_requires_plan` only when no planning marker
exists and align commit expectations with the resulting worker or planner. Use the
actual model in the launch summary. For a block with `+dev %m:@xlarge #plan` on task
`dev-7`, assert the following ordered content and no duplicate controls.

```text
+dev
%id(!dev-7, bead=dev-7)
%m:@xlarge
#bd/work_task:dev-7
#plan
```

Keep declared swarms on a separate path and refuse unsupported launches until the swarm
handler lands. No bridge writes this field during this epic.

Test in `tests/test_bead/` with synthetic issues, including an empty field, an absent
field, `%m:@xlarge #plan` on a large task, other planning markers, model macros,
`#commit`, `#pr:name`, project aliases, explicit workers, stale overrides and invalid or
competing owners. Compare dry run with a captured launch and check refusals have zero
mutations. Leave `work_research.py` functional for legacy research.

### swarm-launch

Dispatch by resolved metadata. Bind original positional, keyword and shorthand arguments
structurally using the existing macro binder. Supply the real task ID in the declared
bead slot and combine any prompt or `::` framing with the fenced task brief in the
declared prompt slot, even when omitted. Keep title, description, requirements, notes
and feedback outside template source. Use fences longer than embedded backtick runs.
Protect the brief through every expansion pass. Include `]]`, Jinja, `$(...)`,
directives, project tags, macros and `---` as literal data in adversarial tests.
Preserve compatible surrounding controls such as `%dispatch` through normal swarm
inheritance. Diagnose conflicts before launch.

Use the existing trusted macro expansion with segment preservation and conditional
filtering. Allow separators from the declared expansion. Prefix each surviving segment
exactly once. Validate concrete unique owners, one bead-bound lead, a consistent clan
and the required publisher using parsed directives. Reject missing or stale contracts,
unowned segments, raw fan-out, conflicting bead inputs, `%id`/`%clan` and separate
`#plan` plus swarm. Suggest `plan=true`. Never patch expanded identity directives with
regex or add a default worker, model or planner.

Feed the ordered result into the existing `ResearchPromptPlan` selection contract or its
shared equivalent. Preserve lead assignment, per-member forced reuse, partial relaunch,
ordered environments, preflight, checkpoint, relocation handling, rollback and
result-count checks. Only the lead gets `SASE_BEAD_ID`. Preserve the generated launch
origin and research commit expectations. Test with a differently named declared fixture
and the real plugin loaded against the pinned host. Capture the launcher without
spawning agents. Compare names, flags, projects, environments and delivery roles with
the template matrix above. Exercise missing plugin, stale plugin, collision, partial
failure, already-running members and legacy `mode=research` with both linker settings
and no block.

With the real plugin, compile `#research_swarm(image=true, plan=true):: Compare options`
for `dev-7.2`. Expect the `research.dev-7_2` clan, a single bead association on
`.final`, a publishing `.linker` waiting for the visual member and an independent
`.plan` waiting for the lead. Verify the framing and literal brief survive. Compare the
selected segments and environments at preview and launch, accounting for removal of the
confirmed force-reuse markers.

## Verification and landing

- Follow `decisions:guarded-recipes` and `decisions:check-full-is-explicit`. Run focused
  tests first, then `sase tool run check` from every changed repository. In core use
  `just test -p <crate> [filter]`, never bare Cargo. Use free functions, serde wires,
  module-local exports and tests, no `macro_rules!` or release edits.
- For the plugin set `SASE_RESEARCH_ARTIFACTS_SASE_SOURCE_DIR` and
  `SASE_RESEARCH_ARTIFACTS_SASE_CORE_SOURCE_DIR` to the opened host and core roots. Run
  `just test-wheel` as well. Use local environments only, following
  `decisions:global-install-is-human-only`. Route long checks through `/sase_monitor`
  and finish through `/sase_final` per `decisions:single-turn-agents`,
  `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`.
- Each worker verifies its own changes, checks `sase bead epic-symbols` for its assigned
  phase and closes only that phase. Record out-of-scope discoveries and failures
  reproduced unchanged on clean base as `PROPOSED FOLLOW-UP:` notes. Do not create beads
  or alter memory.
- The child land agent verifies that the pinned host includes the landed core, reviews
  all three check results and the real plugin launch proof, and records the analyzer
  interface, verified revisions and evidence for `dev-z.3`. After normal child epic
  landing, recheck `sase bead epic-symbols dev-z.1` and resolve or re-key any entries.
  Only then run `sase bead close dev-z.1 --note "<what was verified>"`. Leave `dev-z` to
  the legend land agent.
