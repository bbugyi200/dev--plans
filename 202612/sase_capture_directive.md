---
tier: epic
title: Highlight and complete the SASE recipe directive in Bob Mac Capture
goal: 'Typing %sa on an eligible task line inserts %sase: followed by one space, highlights
  the marker and leaves the caret ready for a recipe. Schedule, clear, undo and recipe
  editing keep working.'
phases:
- id: bob
  title: Author SASE marker spans and the safe edit in bob-cli
  size: medium
  depends_on: []
  description: 'bob: Have Bob identify the marker and validate one shared edit for
    typing and menu completion. Publish tested JSON examples.'
- id: mac
  title: Apply the edit in the Mac capture panel
  size: medium
  depends_on:
  - bob
  description: 'mac: Use the landed Bob responses in Mac Capture, preserve native
    undo and type-ahead, and verify the screenshot case, recipe assist and scheduling
    through macOS CI.'
proposed_by: bbugyi200.athena.dev-1e
proposed_with: codex/gpt-6.3-astra
parent_bead: dev-1e
create_time: 2026-12-21 13:16:26
status: done
bead_id: dev-1e.1
---

- **PROMPT:** [prompts/202612/sase_capture_directive.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/sase_capture_directive.md)
- **BEAD:** [dev-1e.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1e/dev-1e.1.md)

# Complete and highlight the SASE recipe marker in Bob Mac Capture

## The interaction

For `dev-1e`, typing the final **a** expands the directive in place. The caret is shown
as `▌`. Here is the keystroke in the task layout from the screenshot.

```text
Fix @work:demo %o:agent %sa▌
- detail
```

```text
Fix @work:demo %o:agent %sase: ▌
- detail
```

There is one space after the colon. Start typing `#plan` immediately. No acceptance key,
focus change, dispatch or submission. The existing footer says “Add a recipe after
%sase:” until there is content. A soft wrap changes nothing.

- Paint the whole `%sase:` marker, colon included, in the editor's standard directive
  teal. Keep the space clear, the neighboring tag's own hue, and the recipe's softer
  teal and language-server colors. Use the same ink for the standalone `%sase!` clear
  marker and the unfinished `%sase`. Preserve Bob's diagnostics. No added badges or
  popovers.
- Keep `%s` and `%s3` working exactly as Schedule. In the existing **CAPTURE AS** menu,
  append one Task row at eligible bare `%` sites, after Tag when present. Use `%sase:` ·
  **SASE recipe** · “Save a recipe on this task”, with detail “Type %sa to start. The
  rest of this line is the recipe.” Keep the current selection policy and ordering. The
  shortcut always starts an empty recipe. Clearing still requires the full explicit
  spelling.
- Backspace or ⌘Z on an untouched expansion restores the literal `%sa▌` once. Pasting
  it, moving the caret onto it, or restoring a draft never expands it. Keep Tab at an
  empty existing-task tail available for preload.

## What is missing

The attachment on the bead shows Bob Mac Capture above Obsidian. Its CLI already
recognizes the empty recipe, yet the marker has the same ink as the title. Checked
bob-cli `10e312a5` and bob-mac-capture `a4b7b2e0`. The former masks inline tails before
ordinary directive handling and emits just the payload. Completion routes every `s…`
query to Schedule. The latter already renders `directive` spans and consumes
`sase_block_payload` separately. No earlier fix surfaced in either history. Recheck both
tips before editing.

In an isolated synthetic run with bob `0.10.0+120.gfba67cb`, the first example at UTF-8
cursor 27 got an invalid Schedule row over [24,27) and an unchanged rewrite. The second
got `sase_payload` and an empty payload at [31,31), with no span over [24,30). Those are
the acceptance offsets, excluding the illustrated caret.

Bob owns syntax and the edit. The app owns when to ask and how to apply it. Use the same
bounded rewrite path as the auto-inserted colon in `%o`. It already queues rapid typing
and supports a native reversible insertion. A single fixed suffix needs no catalog
ranking or second `auto_apply` edit. This also keeps Tab out of the type-expansion key
handler. The two phases are sequential because the app records fixtures from a clean,
committed Bob build.

Governing Bob records are `decisions:mac-capture-is-a-thin-client`,
`decisions:capture-edits-sase-blocks`, `decisions:task-owned-sase-blocks`,
`decisions:capture-task-directives-are-line-owned`,
`decisions:capture-tags-existing-tasks`, `decisions:task-tags-expand-unique-matches` and
`decisions:capture-keystrokes-have-latency-budgets`.

## Working boundaries

Work from +dev. Use `/sase_repo` and `sase repo open bob-cli -r "..."` and
`sase repo open gh:bobs-org/bob-mac-capture -r "..."` as needed. Use only the returned
checkouts and follow their AGENTS.md. Consult Bob's decisions and `docs.md` via
`/sase_memory_read` from the CLI checkout. Honor the existing release train. Keep
changes in the owning repos. Use synthetic drafts and isolated test roots. Never edit
the Bob vault, install over the user's app, submit a real capture, or run an agent from
a recipe. Do not change the writer, dispatch, vault plugins, SASE language server, or
snippet grammar.

## Phase bob · Author SASE marker spans and the safe edit in bob-cli

1. **Publish marker ranges.** In `src/native/capture_language/sase_block.rs` use the
   collected inline set's `marker_range`, clear range or incomplete token range. Emit a
   sorted, non-overlapping `SpanKind::Directive` only for the marker. Do this after
   eligibility checks, or at the wire projection, since
   `editor_has_disallowed_existing_sase_span` rejects generic directives. Audit the
   other generic directive consumers and `capture_parse.rs` stamping. No clip metadata.
   Preserve all existing payload spans, even zero-width ones, their source mapping and
   fence boundaries. No coloring by regex.
2. **Prove the location once.** Share a capture-language helper across completion and
   rewrite. Take the original draft, cursor, complete field range and normal editor
   options. Require an unescaped, unprotected, exact lowercase token ending at the caret
   at the physical end of the task's own line. Accept LF, CRLF and EOF. Reuse a single
   existing separator space immediately before EOL. Decline if the edit would consume
   following text or reinterpret other markers as recipe bytes. Preserve all other
   lines, whitespace and item boundaries. Check the original unmasked draft so a second
   recipe or a child fence remains visible. Respect template, route, reference, notebook
   and record policies.
3. Probe the resulting `%sase: ` through Bob's existing editor parser with SASE enabled.
   Require the intended item and source range, a single inline Set there, an empty
   payload with just its expected need and no item error. Reuse the actual SASE shape
   rules. A titled new task (including the pictured titled Pomodoro task), or an
   explicit marker-only `@route+id` with optional preceding `%o:agent`, can qualify.
   Bare `@route:id`, mixed edits, missing titles, child notes and duplicate operations
   cannot. Resolve stored task existence, openness and conflicts at preview and commit
   as today. Avoid recursion into completion or rewrite, and avoid reparsing unrelated
   drafts.
4. **One owner of the automatic edit.** In `capture_language/rewrite.rs` and
   `capture_rewrite.rs`, preflight exact `%sa` plus explicit cursor before loading any
   needed policies. Run the proof before masking away other recipes, honoring the
   existing opaque-cursor veto. A successful schema-1 `expand_sase_directive` returns
   one insertion of `se: ` at the caret and advances past the space. If reusing a space,
   insert `se:` and advance over the existing space. Example edit [27,27), resulting
   cursor 31. No alias tip or announcement. Declines keep ordinary rewrite behavior and
   literal bytes.
5. **Align the menu and parser.** In `capture_complete/directives.rs` dispatch exact
   `sa`, `sas`, `sase` ahead of schedule matching, checking the entire replacement
   token. Offer the same eligible row for manual acceptance, with group `task`, kind
   `directive`, Bob-authored replacement and `cursor_after`, no continuation. Use the
   same proof for the bare menu, including after `%o:agent` on a plus target. Preserve
   shell spacing. A completed `%sase!` must never offer Schedule or a replacement that
   converts it to a set. Keep partial recipe spellings out of misleading invalid
   Schedule feedback at eligible sites. Use editor-only incomplete feedback and
   directive ink there. Keep this parser path independent of the completion probe so a
   draft with multiple partial tokens cannot trigger recursive probes. Preserve strict
   refusal of incomplete input, ordinary malformed schedule diagnostics, and all
   existing rules inside recipes. Keep grammar 52 and schema 1. No new syntax is
   accepted at submit.
6. **Prove the contract.** Extend capture-language tests and
   `tests/cli/capture/{sase_blocks,complete_directives,rewrite}.rs`. Assert exact bytes,
   cursors, ordering, needs and no overlap. Cover both examples above, plain/new/plus
   targets, Unicode before the token, adjacent payload with no space, extra payload
   whitespace, CRLF, multiple items and a fence on a different item. Verify no shortcut
   for `%s`, `%s3`, `%SA`, `%salt`, glued/escaped text, code, wikilinks, mid-token
   carets, suffix prose, unsupported targets, templates or existing inline/fenced
   payloads. Include invalid same-item duplicates. Confirm strict parse and synthetic
   dry-run behavior, especially an empty tail and explicit clear. Keep the payload-only
   vectors intact. Update `docs/capture.md` and the relevant JSON references, help and
   affected goldens. Run focused tests, `just check`, `just docs-check` and
   `git diff --check`. Record the landed SHA for Mac.

## Phase mac · Apply the edit in the Mac capture panel

1. Record genuine parse, completion and rewrite responses using the phase-bob binary
   with `BOB_BIN` and `BOB_CLI_DIR`. Extend `Scripts/generate-sase-block-fixtures.sh`,
   `Tests/Fixtures/sase-block` and `Tests/Fixtures/fake-bob` as needed. Keep the source
   revision reproducible. Exercise the existing `CompletionRowContent` and
   `CaptureEditorPalette` mappings first. Keep `SasePayload` and LSP, snippet and
   preload ranges restricted to Bob's payload. Rendering remains useful with assist off.
2. In `CapturePanelController.swift` and `CapturePanelModel.swift` follow
   `noteTaskTagColonInsertionIntent` and the matching post-edit check. Only a single
   live lowercase **a** directly after `%s` in the capture editor can request this
   rewrite. This is an event prefilter. Bob alone decides validity. Exclude repeats,
   modified keys, selections, marked text, paste, programmatic changes, undo and draft
   replay. Handle typed keys replayed by the bounded type-ahead queue, including a fast
   **a** behind the **s** rewrite. Never request work for every **a**.
3. Use `startCaptureRewrite` with the existing input hold and analysis gate. Validate
   the reply rule, generation, client, original draft, collapsed caret, single edit and
   UTF-8 boundaries via `coveringEdit` and native UTF-16 conversion. Apply one undo
   group, retire the schedule menu and refresh parse/preview once. Keep the caret and
   first responder in the editor. Do not let an old menu accept, a delayed result
   overwrite a newer draft, or Return submit an incomplete recipe. Unchanged,
   unavailable, older, malformed and timed-out replies preserve text and release queued
   typing in order under the existing safe-submit policy.
4. Track only the inserted suffix for immediate Backspace and undo. Disarm on movement,
   selection, unrelated input, client change or panel dismissal. Preserve full manual
   typing too. While the exact expansion is still current, absorb one immediately typed
   redundant space or reconcile an uninterrupted `se:` or `se!` continuation to the
   user's single full spelling. Let `s` and `se` appear as real payload until the exact
   continuation is proven, so `search` loses no letters. For `se!`, remove only the
   automatic suffix and let Bob validate the user's full `%sase!`. A lone `!` in a
   recipe stays payload. End this special handling on the first space or mismatch. Test
   `%sase: #plan` → `%sase: #plan`, `%sa#plan` → `%sase: #plan`, `%sasearch` →
   `%sase: search`, and `%sase!` → `%sase!`. Never infer clear from the shortcut, paste
   or a later edit.
5. Extend portable fixture tests plus hosted editor, menu, key replay and undo tests.
   Assert the exact rendered substrings in light and dark appearances, the unchanged
   empty hint, no stale Schedule flash, one edit with a real caret, immediate `#plan`,
   full spellings, Backspace, ⌘Z, Tab preload, ⇧⌘E, Shift-Return promotion, stale
   replies, failure and IME. Exercise rapid `%sa` with an artificially delayed Bob,
   including queued Return, and regression-test `%o:agent` and `%s3`. Bound all async
   waits. Check a synthetic panel matching the example with assist on and off. Update
   `docs/sase-recipes.md` and the directive-menu guidance.
6. Format changed lines only. Run `just portable-check`, `just docs-check` with
   `BOB_CLI_DIR` set, and `git diff --check`. Follow Mac AGENTS.md for the best-effort
   remote scratch build after reading `tailnet.md` via the memory skill. Exclude .build
   and .git, run `Scripts/bundle.sh` and `just typecheck-tests`, then remove the scratch
   copy. Report an offline scratch check explicitly. Run `Scripts/macos-ci-check` before
   landing and watch exact-SHA CI after every push via `/sase_monitor`. Require green
   macOS Build and Test before phase close. Linux checks alone cannot cover AppKit. Use
   the monitor skill for long commands throughout both phases.

## Performance and completion

No vault scan, task lookup, second completion request, or new server on the typing path.
Keep latest-wins and at most one process per lane per keystroke. I measured the
installed build above on Linux using a fixture directory and empty config, with two
warmups then 20 runs per command including startup.

| Command            | Draft            | p50 (ms) | p95 (ms) |
| ------------------ | ---------------- | -------: | -------: |
| `capture-rewrite`  | First, cursor 27 |     5.25 |     6.75 |
| `capture-complete` | First, cursor 27 |     5.81 |     7.60 |
| `capture-parse`    | Second           |     5.66 |     8.52 |

Use these figures as a local baseline. In each phase record paired before/after results
on matching builds and inputs. Use the focused cases plus `scripts/dev/bench_capture`
and `Scripts/capture-perf-report` per `docs/develop/capture-performance.md`. Check warm
Mac p95 for the live menu (50 ms), settled preview (150 ms), and the rewrite and parse
lanes. Block landing on a budget miss or a regression above 20% under the cited
decision. Keep private inputs and logs out of public evidence.

The land agent verifies both landed revisions, the Mac CI verdict and the end-to-end
example. Before closing the child epic, record the sponsor's return with
`sase bead return dev-1e -o done -s '<summary>' -v '<how to check>' -e <bob-sha> -e <mac-sha>`.
Use real evidence and a short typing check. Verify the return is recorded before closing
the sponsoring task with `sase bead close dev-1e --note "<what you verified>"`. A child
close does not replace either step. Leave the task open during planning and partial
work.
