---
tier: epic
title: Repair SASE shortcut eligibility and Mac editing across machine configurations
goal: 'Typing %sa and picking the recipe row agree on valid locations. The Mac panel
  applies Bob''s edit, honors the configured machine menu, and preserves manual spelling,
  undo, and later lines.

  '
phases:
- id: eligibility
  depends_on: []
  title: Make Bob prove the actual caret and target before expanding
  description: 'eligibility: Fix the rewrite and menu policy mismatch, require a complete
    eligible target, and test the current machine-aware JSON contract.'
  size: medium
- id: editor
  title: Apply both separator edits and preserve full spelling anywhere in a draft
  description: 'editor: Record fixtures from the repaired Bob commit, fix the Mac
    shortcut and undo behavior, integrate machine selection, and verify hosted typing
    and latency.'
  size: medium
  depends_on:
  - eligibility
proposed_by: bbugyi200.athena.dev-1e.1.land
proposed_with: codex/gpt-6.3-astra
parent_bead: dev-1e.1
create_time: 2026-12-21 23:34:49
status: done
bead_id: dev-1e.1.3
---

- **PROMPT:** [prompts/202612/capture_shortcut_repairs.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/capture_shortcut_repairs.md)
- **PARENT:** [202612/sase_capture_directive.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_capture_directive.md)
- **BEAD:** [dev-1e.1.3](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1e/dev-1e.1.3.md)

# Finish the SASE shortcut in Bob Mac Capture

The parent plan `plan:202612/sase_capture_directive.md` already delivered the marker
ink, menu and primary insertion. Keep them. The remaining work has two owners. The Mac
fixture generator records the Git revision embedded in its Bob binary, so the editor
phase needs a clean, committed CLI build containing the eligibility fixes. The Mac phase
also needs its own hosted AppKit and push verification.

## Behavior to preserve

In the following drafts `▌` marks the caret. Keep every byte on subsequent lines.

```text
Fix @work:demo %o:agent %sa▌
- detail
```

| Bob configuration                                   | Result after typing `a`          | Insertion at byte 27 | Cursor |
| --------------------------------------------------- | -------------------------------- | -------------------- | ------ |
| Fewer than two machines                             | `%sase: ▌`                       | `se: `               | 31     |
| Same, with one existing space between caret and EOL | `%sase: ▌`                       | `se:`                | 31     |
| Two or more machines                                | `%sase:▌` with MACHINE available | `se:`                | 30     |

Bob `ba5652bd` had already moved to grammar 53 before `83d9079f`. Grammar 54
(`ebf4c6ef`) and the newer approved machine picker (`f466f6f7`, `bob-cli-122.6`) now
govern the third row. An existing space stays after the machine caret. Space or a recipe
sigil accepts the default, yielding one separator. Honor Bob's `space_sase_recipe`,
selection and continuation fields. Return on a selected default fills its name and space
without submitting. Preserve the separate `%o:a` lead and its undo behavior. Keep schema
1 and the current grammar. Recheck both tips and `bob-cli-122.10` before editing. That
phase owns the MACHINE UI and grammar-54 payload mapping. Use its implementation when
present. Limit integration here to the shortcut, its handoff and the associated tests
and guidance.

Work from +dev. Use `/sase_repo` to open `bob-cli` and `gh:bobs-org/bob-mac-capture`,
and follow their AGENTS.md files. Use `/sase_memory_read` for Bob's docs guidance and
governing decisions, and for `public_research_links.md` before doc edits. Use isolated
synthetic drafts, clock, config, cache and vault fixtures. Never edit the personal
vault, install over the user's app, submit a live capture or launch a recipe. Keep the
writer, dispatch, plugins, snippet grammar and language server unchanged. Use
`/sase_monitor` for long commands.

The governing records are `decisions:mac-capture-is-a-thin-client`,
`decisions:capture-edits-sase-blocks`, `decisions:task-owned-sase-blocks`,
`decisions:capture-task-directives-are-line-owned`,
`decisions:notebook-routes-write-notes`, `decisions:capture-tags-existing-tasks`,
`decisions:task-tags-expand-unique-matches`, `decisions:machine-owns-agent-request`,
`decisions:capture-type-expansion-types-the-lead`,
`decisions:type-accelerators-claim-one-letter`,
`decisions:capture-keystrokes-have-latency-budgets` and
`decisions:bob-cli-releases-ride-a-daily-train`.

## Phase eligibility

Reproduce with the CLI using `capture-rewrite`, `capture-complete` and `capture-parse`
in JSON mode. The lander saw these on `42dfd969` and confirmed the same proof and call
sites at `f466f6f7`.

1. `Fix @dev_tools %sa▌` with the notebook from
   `tests/cli/capture/rewrite.rs::notebook_alias_vault` expands, yet the menu omits the
   recipe and the result reports `unsupported_sase_block`. In
   `src/native/capture_rewrite.rs`, the early rewrite uses defaults except for machines.
   Route a cheap, exact marker preflight through the same applicable editor policies as
   completion. Reuse Bob's bounded notebook and record lookups for referenced routes,
   URL routing, scopes, catalog and machine configuration. Keep opaque cursors and
   protected sites inert. Avoid a second proof with weaker defaults on fallback, and
   preserve the separate machine sigil edit.
2. `@work+ %sa▌` and `Fix @ %sa▌` expand with extra `task` or `route` needs. In
   `capture_language/sase_expand.rs` require exactly the empty payload need on the
   intended item, its one closed inline set and exact source range, no errors and no
   changed item boundaries. Retain valid titled Pomodoro tasks, explicit plus IDs with
   optional agent tag, and independent neighboring items.
3. `Fix %s▌a` and `Fix %sa▌se` offer a recipe. In `capture_complete/directives.rs`,
   `sase_directive_row` substitutes the end of the replacement for the real cursor.
   Thread the request cursor from `capture_complete/engine.rs` into the proof, including
   bare menu sites. Require a whole exact field. Keep genuine `%s` and `%s3` Schedule
   rows, explicit clear, malformed-schedule diagnostics, strict refusal of unfinished
   input and replacement spacing.
4. Add focused CLI and language regressions across the table above and the three
   failures. Check LF, CRLF, Unicode, duplicate and unrelated fences, protected text,
   record, reference and notebook routes, plus a draft-local reference. Assert
   nonoverlapping marker [24,30), zero-width payload [31,31) in the spaced example, and
   separated machine and payload spans for a named machine. Check dry runs for preload,
   empty refusal and explicit clear in a scratch vault. Qualify the unconditional
   shortcut sentence in `docs/capture.md` for MACHINE. Preserve current release versions
   and public research links. Run focused tests, `just check`, `just docs-check` and
   `git diff --check`. Distinguish known external docs failures from regressions. Record
   the build revision and results.

## Phase editor

1. Check for intervening changes to `CapturePanelModel.swift`,
   `CapturePanelController.swift`, `SasePayload.swift` and the fixture generator. Check
   the landed `cc531abc`
   [push run](https://github.com/bobs-org/bob-mac-capture/actions/runs/50970567794) for
   failures in this path. The green `2212269e` in the original phase note was a
   different revision. The original fixtures came from `08889b4e` and the generator pins
   grammar 53. Extend `Scripts/generate-sase-block-fixtures.sh` with explicit UTF-8
   cursors before EOL and synthetic config variants. Use the eligibility commit via
   `BOB_BIN` and `BOB_CLI_DIR`. Record real replies with provenance for the three cases
   and declines, update fake-bob and keep older grammar coverage.
2. At Mac `cc531abc`, `isValidSaseDirectiveExpansion`, the overtype state and Backspace
   assume a four-byte edit. Validate all three Bob replies using `coveringEdit`, exact
   input/output bytes, trigger, generation, client, one insertion and a still-collapsed
   matching caret. A three-byte insertion with cursor +4 must cross an existing space. A
   +3 stops at the machine slot. Reject unexpected changed rules on this trigger. Keep
   one native undo group, track only inserted bytes separately from the resulting caret,
   and restore the original space and caret on Backspace or ⌘Z. Suppress the expansion
   summary so the empty-recipe hint or machine menu owns feedback.
3. In `saseDirectiveExpansionKeyAction` the expected continuation is built with
   `text + typed`. Inserting before a note breaks both `se:` and `se!`. Calculate the
   edit at the UTF-8 caret with native range conversion. Preserve `s` and `se` until an
   uninterrupted full spelling is proven. Reconcile its colon and one redundant space,
   or remove only the automatic suffix for explicit clear. Preserve any original
   separator after the clear. A lone `!` remains recipe content. Disarm on mismatch,
   movement, selection, unrelated edits, client change or dismissal.
4. Scope the temporary payload state to the actual edit, caret and physical line while
   waiting for Bob. The whole-draft `hasPrefix` and `line.contains("%sase:")` fallbacks
   can miss a middle insertion or suppress normal keys on another line or after escaped
   text. Prefer fresh Bob payload ranges. Keep machine-slot input available to Bob. Do
   not parse capture syntax in Swift. Preserve `9700d631`'s safe Return and avoid
   duplicate completion or alias-tip work.
5. Add portable fixture tests and bounded hosted tests through real key routing,
   including the `s` hold with a queued `a`, delayed replies and queued Return. Exercise
   `%sa#plan`, `%sase: #plan` (one space), `%sasearch` (payload `search` in ordinary
   mode), `%sase!`, Backspace and undo above a note and at EOF. Check stale, wrong-rule,
   malformed, timed-out and unchanged replies, paste, marked text and replay. Verify the
   machine handoff, no stale Schedule acceptance, ordinary `%s3` and `%o:agent`, Tab
   preload, ⇧⌘E, Shift-Return, marker and payload colors with assist on and off, and
   retained editor focus. Update the shortcut guidance in `docs/sase-recipes.md` and the
   panel guide.
6. Format touched lines only. Run `just portable-check`, `just docs-check` with
   `BOB_CLI_DIR` and `git diff --check`. Read `tailnet.md` via the memory skill. On the
   Mac use a disposable scratch copy without .build or .git, run `Scripts/bundle.sh` and
   `just typecheck-tests`, then remove it. If the Mac is offline, report the skipped
   scratch check. Run `Scripts/macos-ci-check` before landing, then watch the actual
   pushed revision via `/sase_monitor`. Require green macOS Build and Test. Distinguish
   precommit snapshots from landed SHAs, including any rebase.

## Evidence for both phases

Keep the latest draft authoritative with at most one process per lane per key, no
whole-vault scans or stored-task lookups on the typing path. Measure matched
before/after release builds on identical inputs, including the pictured draft, using
Bob's `scripts/dev/bench_capture` and Mac `Scripts/capture-perf-report` per
`docs/develop/capture-performance.md`. Record sample counts and p50/p95 for rewrite,
completion, parse and settled preview. The original Linux measurements were useful but
left Mac acceptance open. Verify warm Mac p95 at most 50 ms for live menus and 150 ms
for settled preview, and the applicable parse budget. Address any budget miss or
regression above 20% before accepting the work. Keep private inputs and raw logs out of
published evidence.
