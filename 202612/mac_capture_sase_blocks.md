---
tier: epic
title: Author and edit task sase blocks from Bob Mac Capture
goal:
  "Bob Mac Capture understands capture grammar 52: it decodes Bob's opaque sase payload
  spans and existing-block previews, runs one lazy resident sase lsp peer for
  highlighting, diagnostics and completion inside payloads, preloads, promotes and diffs
  a task's Zone 3 sase block, and expands sase-scope Snipstop snippets inside payloads,
  all inside the frozen capture latency budgets and verified by exact-SHA macOS CI."
phases:
  - id: grammar-contract
    title: Gate grammar 52 and decode Bob's sase payload spans and existing-block fields
    size: medium
    depends_on: []
    description:
      "grammar-contract: Add CaptureGrammarGate.saseBlockRevision = 52, decode
      sase_payload_source spans plus existing_sase_block and inferred_route, add a pure
      payload model that rebuilds each item's dedented recipe and maps draft UTF-16
      offsets to LSP positions, give payloads a quiet recipe tint without vetoing
      snippets, and record grammar-52 fixtures."
  - id: lsp-transport
    title:
      Portable resident sase lsp client, virtual documents, typed decoders, and bench
      tool
    size: medium
    depends_on: []
    description:
      "lsp-transport: Add a Foundation-only CaptureCore sase executable resolver and
      resident stdio JSON-RPC sase lsp client (lazy initialize, bounded restart, clean
      shutdown), sase-block:// virtual documents with invalid_virtual_project fallback,
      typed token, completion, hover and diagnostic decoders, an LSP snippet parser, a
      fake-server harness, and a capture-sase-lsp-bench tool."
  - id: lsp-paint
    title:
      Paint semantic tokens and diagnostics over sase payloads in the capture editor
    size: medium
    depends_on:
      - grammar-contract
      - lsp-transport
    description:
      "lsp-paint: Add a main-actor SaseLspStore that starts sase lsp on the first
      grammar-52 payload span, syncs one virtual document per payload item on its own
      latest-wins lane, paints semantic tokens with the 18-hue project palette, shows
      diagnostics, binds the project per lsp_project_context, adds Settings and
      signposts, and proves zero cost on payload-free drafts."
  - id: lsp-completion
    title: Serve sase lsp completion rows in the Capture menu inside payloads
    size: medium
    depends_on:
      - lsp-paint
    description:
      "lsp-completion: Request sase lsp completion on server trigger characters and
      continued typing inside payloads, show rows with resolved docs in the Capture
      menu, accept with Tab/Return (textEdit, snippet tabstops, fence re-indent,
      single-line filter on %sase: tails), navigate with Ctrl-N/P and arrows, dismiss
      with Esc/Ctrl-[, and bench the menu lane."
  - id: preload-diff
    title: Preload, promote, and diff a task's sase block from Capture
    size: medium
    depends_on:
      - lsp-paint
    description:
      "preload-diff: Show a resolved @route+id target's existing highlighted sase block
      with a quiet preload hint, preload it with the preload_key shortcut or Tab on an
      empty %sase: tail, promote %sase: to a child fence on Shift-Return, and render
      exact Zone 3 before/after rows in BlockDiffCard, including %sase! clears."
  - id: snippets-sase
    title: Expand sase-scope Snipstop snippets inside sase payloads
    size: medium
    depends_on:
      - lsp-completion
    description:
      "snippets-sase: Load a cached snipstop export --scope sase snapshot, lift the code
      and span vetoes only inside sase payload spans, expand single-line entries on
      %sase: tails and multiline entries inside fences with structural re-indent, bind
      #{project} through sase lsp or keep it quarantined, and yield Tab to an open sase
      menu."
  - id: guide-acceptance
    title: SASE recipes guide, docs reconciliation, and final reference-Mac latency A/B
    size: small
    depends_on:
      - preload-diff
      - snippets-sase
    description:
      "guide-acceptance: Write the SASE recipes guide page and nav entry, reconcile
      keyboard, previews, settings, protocol, diagnostics and architecture docs across
      all phases, and run the final reference-Mac latency A/B from base 44d257aa
      covering bob lanes, the sase lsp lane, and zero overhead on payload-free drafts."
decisions:
  lsp_project_context:
    ask:
      How should Capture pick the sase lsp project context for an existing @route+id
      target?
    choices:
      preview_backfill:
        Probe the route now, then reopen with a cached background sase bob preview
        route.project
      route_probe:
        Probe the route only; parent-note or override routes stay unbound until a
        leading +project
    default: preview_backfill
    why:
      Matches sase-bob dispatch and Obsidian bob-sase; the 5-7 s spawn stays off
      keystroke lanes.
    answer: preview_backfill
  preload_key:
    ask: Which shortcut should preload a target's existing sase block into the draft?
    choices:
      shift_cmd_e:
        Shift-Command-E preloads; Command-E keeps opening Event notes from every draft
        as documented
      cmd_e_on_target:
        Command-E preloads on a target with a recipe; Event notes keep Command-E
        elsewhere
    default: shift_cmd_e
    why:
      Command-E is documented to open Event notes from any draft; a key should not flip
      by draft text.
    answer: shift_cmd_e
proposed_by: bbugyi200.athena.dev-z.5
proposed_with: claude/opus
parent_bead: dev-z.5
decided_by: auto
create_time: 2026-12-20 14:36:00
status: wip
---

- **PROMPT:**
  [prompts/202612/mac_capture_sase_blocks.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/mac_capture_sase_blocks.md)
- **PARENT:**
  [202612/sase_macro_code_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

# Author and edit task `sase` blocks from Bob Mac Capture

This child epic delivers Phase 4b (`mac-capture-sase`) of the legend
`plan:202612/sase_macro_code_blocks.md`, commissioned by phase bead `dev-z.5`. Read the
legend plan's "Phase 4b" section and the research report
`file:explicit:36a4181de244f1effd8b84b5` through `sase artifact read`, especially
section 5 ("Capture grammar and Bob Mac Capture UX") and section 6 ("Snipstop
`scopes.sase` audit"). The legend's DECISIONS are final and bind every phase here:
`fence_syntax = bare`, `snipstop_sase_scope = keep_scoped`,
`obsidian_block_fold = inline_short` (Obsidian only),
`command_substitution_policy = gate_confirm` (sase-bob only), and
`bob_cli_decision_records = yes` (already delivered by Phase 2).

All code lands in one repository, `gh:bobs-org/bob-mac-capture`. Every upstream contract
this epic consumes has already landed.

## State at planning time (2026-12-20)

### bob-mac-capture (`master` at `44d257aa`)

There is no SASE code. The integration points are listed below. Line numbers are
approximate, so search for the symbol.

- **Parse decoding.**
  - `CaptureParseResponse` (`Sources/CaptureCore/CaptureModels.swift`, custom decoder)
    ignores unknown keys.
  - `CaptureSpan` decodes `kind` as a free string and reads optional fields with `try?`.
    A `sase_payload_source` object is silently dropped today.
- **Categories.** `captureSemanticCategory(forSpanKind:)` in
  `Sources/CaptureCore/CompletionRowContent.swift` maps unknown kinds to `.neutral`, so
  `sase_block_payload` paints as plain prose.
- **Span validation.** `validatedSpanRanges`
  (`Sources/CaptureCore/CaptureTextRanges.swift`) rejects the whole span list when spans
  overlap. LSP tokens must therefore be painted as a post-pass and never be injected as
  Bob spans.
- **Paint path.** `applyParse` → `applyHighlighting` → `paintHighlighting` in
  `Sources/BobMacCapture/CapturePanelModel.swift`. The natural hook is a post-pass
  beside `paintRequirementMarkerChips` / `paintRecordValueRanges`. Painting is skipped
  while a range selection is live.
- **Analysis loop and completion.**
  - The loop is `editorTextDidChange` → `scheduleAnalysis` (`analysisGeneration`,
    `isCurrentAnalysis`): one worker runs parse, then live preview, then
    `capture-complete`, latest-wins.
  - Menu rows come only from `CaptureCompletionResponse` (`CaptureCompletionState`,
    `completionRowContent`). There is no second-source abstraction.
- **Dry run.**
  - `BobProcessClient.captureLivePreview` returns `CaptureCommandSuccess`, which carries
    `taskBlocks` / `previewRows`. The `task_blocks` lines are `CaptureBlockLine` with
    `change` and `before`.
  - `TaskBlockView` builds `CaptureTaskBlockPresentation` rows that feed
    `Sources/BobMacCapture/BlockDiffCard.swift`. The card shows after-state rows with a
    change gutter. A changed row's old text appears only in a hover tooltip.
- **Keys** (`Sources/BobMacCapture/CaptureKeyCommandRouter.swift`,
  `command(for:context:)`).
  - Command-E returns `.openGcalNote` from every capture draft. `docs/event-notes.md`
    promises "Command-E from any capture draft, empty or not".
  - Shift-Command-E is unbound.
  - Shift-Return returns `.insertNewline`. `insertNewlineInEditableTextView` may insert
    `\n- ` after a lone header.
  - Tab returns `.tabEditorAssist`, which goes to `applySnippetExpansion` →
    `CaptureSnippetResolver` → `CaptureSnippetProseGuard`.
  - Esc and Ctrl-[ dismiss completion.
- **Processes.**
  - `BobProcessClient` runs only one-shot lanes, and no resident child process exists
    anywhere in the app.
  - `BobExecutableResolver` / `SnipstopExecutableResolver` check the Settings override,
    then `~/.cargo/bin`, `~/bin`, `/opt/homebrew/bin` and `/usr/local/bin`. They never
    check `~/.local/bin` (where the Mac's `sase` lives) or `PATH`.
- **Snipstop.**
  - `SnipstopProcessClient.exportArguments` is fixed to
    `export --profile capture --format json --offsets utf16`, and the validator requires
    profile `capture`.
  - `SnipstopExportEntry` has no scope or multiline fields.
  - Prose guard Layer A (`isInsideCode`) vetoes inside fences. Layer B vetoes only
    non-`.neutral` spans, so snippets still expand inside `%sase:` tails today.
- **Performance tooling.** `Sources/BobMacCapture/Signposts.swift` and
  `Scripts/capture-perf-report` (`docs/diagnostics.md`). The frozen budget table lives
  in bob-cli `docs/develop/capture-performance.md`.
- **Tests and fixtures.**
  - Fixtures under `Tests/Fixtures/` are recorded from a real `bob` by
    `Scripts/generate-*-fixtures.sh`. Each script needs an explicit `BOB_BIN`, uses a
    scratch vault, and writes a README naming the bob-cli commit and grammar.
  - `Tests/Fixtures/fake-bob` maps drafts to fixtures. It reports grammar 15 unless
    `FAKE_BOB_PARSE_GRAMMAR` is set.
  - Hosted editor tests build a real `CapturePanelModel` / `CapturePanelController` over
    fake-bob.
  - On Linux, `just portable-check` compiles only `CaptureCore`, `RefsCore`, their
    tests, and `refs-rank`.

### bob-cli grammar 52 (read-only; `master` at `3cdda7cd`)

Contract sources are `decisions:capture-edits-sase-blocks`,
`docs/capture.md#sase-recipes`, `docs/reference/json-capture.md` ("SASE block recipes"),
and `tests/fixtures/capture_sase/parse.json`. The behavior below was verified with the
installed `bob 0.10.0+110`.

- **Payload spans.** `capture-parse` emits one `sase_block_payload` span per payload
  line.
  - Offsets are zero-based, half-open UTF-8 bytes covering payload bytes only.
  - `sase_payload_source` carries `line_start`, the exact `structural_prefix`, and the
    `line_ending`.
  - Blank body lines are zero-width spans.
  - The `%sase:` marker, the fence delimiters, and `%sase!` get no span.
  - Bob skips at most one space after `%sase:`.
- **Incomplete drafts.**
  - An empty tail (`@work+preview %sase:`) parses as `mode: incomplete` with
    `needs: [sase_payload]` and a zero-width span.
  - An unclosed fence gives `needs: [sase_block_close]`.
  - `%sase!` items parse as mode `task_sase_block`.
- **Single-line or fence.** A span is a single-line tail exactly when its `start` is
  past `line_start + structural_prefix` bytes. Fence payload lines begin at
  `line_start + structural_prefix`.
- **Dry run.**
  - `capture --dry-run -f json` on a resolved `@route+id` item reports `inferred_route`
    (the note route, for example `work`).
  - It also reports `existing_sase_block` =
    `{state: absent|present|invalid, text, line, revision, diagnostics}`. Neither key
    appears on commit output.
  - The bare `@work+preview` lookup reports both keys too.
  - Recipe edits report exact `task_blocks` rows (`changed`/`added`/`removed`, with
    `before`) and `roles` containing `sase_block_edited`.
- **Completion and rewrite.** `capture-complete` returns no candidates inside a payload,
  and `capture-rewrite` keeps recipe bytes unchanged.

### `sase lsp` (probed live on the reference Mac and athena, 2026-12-20)

- **Latency.**
  - Mac (`~/.local/bin/sase`): `initialize` takes about 3.5 s cold.
  - A warm `didChange` + `semanticTokens/full` + `completion` cycle has a p50 of about
    2.9 ms.
  - The first request in a new project context costs about 300 ms while it loads that
    project's catalog. athena is 2.2 s cold and 2.2-2.5 ms warm.
- **Project context.**
  - `sase-block://capture?project=sase&bob_block=1` works.
  - `project=work`, a Bob route that is not a SASE project, publishes
    `invalid_virtual_project` and returns zero completion rows.
  - Omitting `project` works with the server's default context.
  - A leading `+project` in the text re-selects the context server-side.
- **Legend.**
  - `tokenTypes` are
    `namespace, string, number, type, function, macro, parameter, operator, keyword, saseProjectTag`.
  - `tokenModifiers` include
    `documentation, deprecated, sigil, unknown, disabled, accent0…accent17`.
  - `experimental.sase.projectTagPalette` is 18 hex colors.
  - Completion trigger characters are `# ! / % . @ : ( , + < = { |`, and completion has
    `resolveProvider`.
  - Snippet completion rows already substitute `#{project}` from the document-bound
    project or a leading `+project` (`crates/sase_macro_lsp/src/server/completion.rs`).
- **`sase bob preview`.** On the Mac,
  `sase bob preview --task <note>:<block-id> -f json` takes 4.6-7.3 s wall (about 1.7 s
  CPU) and returns `route.project`.
- **Snipstop scope.**
  - `snipstop export --scope sase --format json --offsets utf16` returns profile `sase`
    with global plus `scopes.sase` entries.
  - It includes multiline entries and leaves `#{project}` literal.
  - It cannot be combined with `--profile capture`.

### Siblings

Phase 4a (`dev-z.4`, `plan:202612/obsidian_sase_surfaces.md`) owns the chezmoi `forw`
fix and the Obsidian surfaces. It binds its documents' project from `sase bob preview`
`route.project`. Phase 5 (`dev-z.6`) owns migration and retirement and depends on this
epic.

## Governing decisions

Cite and obey these. They live in the bob-cli and sase decision webs, so read them with
`sase memory read decisions:<keyword>`.

- **bob-cli:** `decisions:mac-capture-is-a-thin-client`,
  `decisions:capture-keystrokes-have-latency-budgets`,
  `decisions:capture-edits-sase-blocks`, `decisions:task-owned-sase-blocks`,
  `decisions:q-and-ctrl-bracket-mirror-esc`, and
  `decisions:capture-bullets-mirror-the-task-block`.
- **sase:** `decisions:project-labels-never-keys`,
  `decisions:global-install-is-human-only`, and `decisions:single-turn-agents`.

## Rules every phase follows

1. **Writable fence.** Open `gh:bobs-org/bob-mac-capture` with `/sase_repo`, read its
   `AGENTS.md`, and edit only that checkout.
   - You may open bob-cli and sase-core read-only to read fixtures, docs, and LSP
     behavior.
   - Never edit bob-cli, bob-plugins, chezmoi, sase, sase-core, sase-bob, or any
     `sase/memory/` file.
   - Record a contract gap or stale memory claim as a `PROPOSED FOLLOW-UP:` note on your
     phase bead, never as a new bead.
2. **Thin client.** Swift never parses Bob capture grammar or SASE syntax.
   - Bob supplies spans, needs, modes, previews and diffs. `sase lsp` supplies tokens,
     completion, hover and diagnostics.
   - Permitted arithmetic over Bob's own contract: grouping spans by parse item, using
     `sase_payload_source` to tell a tail from a fence, checking that the bytes before a
     single-line span are `%sase:` or `%sase: `, and mapping offsets.
   - Everything else is a request to Bob or the LSP.
3. **CaptureCore stays Foundation-only.** It may also import `Darwin`/`Glibc` behind
   `#if canImport`. New pure logic goes in new `Sources/CaptureCore/Sase*.swift` files.
   Keep `.swift-format` style (4 spaces, 100 columns) and format only the lines you
   change.
4. **Compile and CI on every phase.**
   - Run `just portable-check`. athena has Swift 6.0.3; `swift-format` is absent, so the
     recipe falls back to `swift format`.
   - When `Sources/BobMacCapture*` or `Tests/BobMacCapture*` change, run a best-effort
     scratch compile on `mac`:
     1. Rsync the checkout without `.build`/`.git`.
     2. Run `./Scripts/bundle.sh --identity "-"` and `just typecheck-tests`.
     3. Delete the copy.
   - Run `just docs-check` when `docs/` changes.
   - Run `Scripts/macos-ci-check` through `/sase_monitor` before landing. After the
     push, watch the exact-SHA macOS GitHub Actions run to green through
     `/sase_monitor`.
   - If the Mac is offline, report the scratch typecheck as unverified. CI is never
     waived, and no phase closes while its macOS Build is unverified.
5. **State the lane cost.** Every phase that touches the keystroke loop names the lane
   it changes and records Mac-measured numbers before and after in its bead note
   (`decisions:capture-keystrokes-have-latency-budgets` claim 6; athena floors never
   qualify).
   - Use `capture-sase-lsp-bench` (from `lsp-transport`) for the sase lane, and bob-cli
     `scripts/dev/bench_capture` for Bob lanes when they could move.
   - A budget miss or a regression over 20% blocks landing.
6. **Never install.** Never run `just install`, never touch Bryan's Mac checkout, and
   never install global binaries.
7. **Public hygiene.**
   - Use only synthetic examples in code, tests, fixtures, docs and commits: `+demo`,
     `#plan`, `%m:@xlarge`, `@work+preview`, and snippet triggers such as
     `demo`/`greet`.
   - Never use personal snippet bodies, real vault paths, or private project names.
8. **Bounded tests.**
   - Default tests drive `fake-bob` and a deterministic fake LSP server, never a real
     `sase`.
   - Every async test carries a bounded timeout and never awaits an untimed
     continuation.
   - An opt-in real-`sase` test skips with a diagnostic when `sase` is absent.

## Shared architecture and invariants

- **Gate.**
  - All SASE behavior runs only when
    `CaptureGrammarGate.supportsSaseBlocks(lastAppliedParseGrammar)` is true.
  - `minimumRevision` stays 15, so an older `bob` keeps working and never shows a SASE
    affordance.
  - A `bob` that supports grammar 52 on a host without `sase` shows the recipe tint
    only, with no errors.
- **Payload model.**
  - Spans group by parse item. A draft with several items has one payload per item.
  - The LSP document text is the item's payload lines joined with `\n`.
  - LSP `(line, character)` maps to a draft UTF-16 offset through that line's span
    start.
  - Multi-line insertions are re-indented with the line's `structural_prefix`.
- **Documents.**
  - Each payload is one virtual document:
    `sase-block://capture/<item-ordinal>?project=<percent-encoded label>&bob_block=1`
    with `languageId: "sase"` and full-text sync.
  - Use project display labels only (`decisions:project-labels-never-keys`).
  - Send `didClose` when the payload disappears or the draft is submitted or cleared.
- **The sase lane.**
  - It is Mac-only and separate from every Bob lane.
  - At most one request per kind (tokens, completion, resolve) is in flight, with the
    newest pending request queued behind it.
  - `didChange` is sent only when payload text changes.
  - A payload-free draft sends nothing and spawns nothing. Hosted tests prove this with
    counters.
  - The process is spawned lazily once and stays resident. It restarts with bounded
    backoff and is shut down on app quit.
- **Hold, never blank.**
  - Before the LSP is ready (about 3.5 s cold) or when it is unavailable, payloads show
    Bob's recipe tint.
  - Last-good tokens are shifted through edits until fresh tokens arrive.
  - No spinner ever replaces rows.
- **Advisory LSP.** LSP diagnostics never block submit. Bob owns the envelope and
  refusals, and sase-bob owns dispatch checks.
- **Tab priority inside a payload.**
  1. An open sase completion menu accepts.
  2. An active snippet session advances.
  3. An empty `%sase:` tail whose target preview reports
     `existing_sase_block.state == "present"` preloads.
  4. A direct-Tab sase-scope snippet expands.
  5. Otherwise Tab does nothing special.

  Tab outside payloads is unchanged. Esc and Ctrl-[ dismiss the sase menu first, exactly
  like today's completion menu (`decisions:q-and-ctrl-bracket-mirror-esc`).

> [!decision] lsp_project_context = preview_backfill The store first opens each document
> with the probed route. Use the dry run's `inferred_route` for `@route+id` targets and
> capture-parse's `route` for new tasks. If the server publishes
> `invalid_virtual_project`, reopen without `project` and cache that route as unbound
> for the server's lifetime. For a resolved existing target, after its preview settles,
> also run one background `sase bob preview --task <route>:<block-id> -f json` on its
> own lane. Resolve `sase` with the same resolver, and cache the result by locator and
> `existing_sase_block.revision`. Reopen the document with `route.project` when it
> differs. A preview failure or a missing sase-bob keeps the probed context silently.
> The spawn never runs per keystroke or for unresolved targets. `#{project}` and project
> macros then match what dispatch will use.

> [!decision] lsp_project_context = route_probe Only the route probe above runs, with no
> `sase bob preview` spawn. A task whose project comes from a parent note,
> `sase_project:` frontmatter, or a `bob_sase.routes` override gets unbound global
> context. In that case project macros and `#{project}` snippets resolve only after the
> user types a leading `+project`. Document this limit in the guide.

> [!decision] preload_key = shift_cmd_e Shift-Command-E preloads, and the preview hint
> reads `⇧⌘E Edit sase block`. Command-E keeps opening Event notes from every draft.
> `docs/event-notes.md` is unchanged.

> [!decision] preload_key = cmd_e_on_target Command-E preloads only when the draft is a
> single resolved `@route+id` item whose settled preview reports
> `existing_sase_block.state == "present"`, and the hint reads `⌘E Edit sase block`.
> Everywhere else Command-E opens Event notes. Update `docs/event-notes.md` and
> `docs/keyboard.md` to name the exception.

## grammar-contract

This phase lands the grammar-52 contract, the payload model, the recipe tint, and
recorded fixtures.

**Gate and decoding.**

- Add `saseBlockRevision = 52` and `supportsSaseBlocks(_:)` to
  `CaptureGrammarGate.swift`, with tests.
- Decode the optional `sase_payload_source` (`line_start`, `structural_prefix`,
  `line_ending`) on `CaptureSpan`.
- Decode the optional `existing_sase_block` (a `CaptureSaseBlockRecord` with `state`,
  `text`, `line`, `revision`, `diagnostics`) and `inferred_route` on
  `CaptureCommandSuccess`. Use `decodeIfPresent` only; an unknown `state` decodes as
  unknown, never as a failure.

**Payload model.** Add `Sources/CaptureCore/SasePayload.swift`, which:

- groups a parse's payload spans by item;
- classifies a payload as a single-line tail or a fence;
- validates the marker bytes before a tail;
- rebuilds the LSP document text;
- maps draft UTF-16 offsets to LSP positions and back (astral scalars, tabs and CRLF
  included);
- reports the caret's payload and whether it sits on an empty tail.

**Recipe tint.**

- Add a `CaptureSemanticCategory` for `sase_block_payload` with a quiet recipe tint in
  `CaptureEditorPalette`. Keep zero-width spans paint-free.
- In the same commit, make prose-guard Layer B treat payload spans as non-vetoing, so
  the tint does not regress today's snippet behavior inside tails. Layer A and the fence
  carve-out wait for `snippets-sase`.

**Needs hints.** Present `sase_payload` and `sase_block_close` needs through the
existing incomplete-draft hint path ("Add a recipe after %sase:", "Close the ```sase
fence"), using whatever hint surface the app already uses for needs.

**Fixtures.**

- Add `Scripts/generate-sase-block-fixtures.sh`. Use an explicit `BOB_BIN` at a bob-cli
  commit that reports grammar 52 and a scratch vault.
- Record parse fixtures for a tail, an empty tail, `%o:agent %sase:`, a CRLF fence, an
  unclosed fence, `%sase!`, and a two-item draft.
- Record dry-run fixtures for absent, present and invalid existing blocks plus a replace
  diff.
- Write the README naming the commit, wire the new drafts into `fake-bob`, and add the
  script to `docs-test`.
- Vendor bob-cli `tests/fixtures/capture_sase/parse.json` byte for byte, with its
  commit, as a conformance vector set for the payload model.

**Docs.** Add the grammar-52 capability row to `docs/protocol.md`.

**Verify.** Run `just portable-check`, a scratch Mac typecheck (palette and hint
changes), `just docs-test`, `just docs-check`, and macOS CI. The lane cost is
parse-apply only: record `apply-parse-ui` / `keystroke-to-paint` for a payload draft and
a plain draft.

## lsp-transport

This phase is portable CaptureCore only, so it can run in parallel with
`grammar-contract`.

**Resolver.** `SaseExecutableResolver` checks the Settings override (an absolute path),
then `~/.local/bin/sase`, `~/.cargo/bin`, `/opt/homebrew/bin` and `/usr/local/bin`. It
never searches `PATH` or spawns a login shell.

**`SaseLspConnection`.**

- Content-Length JSON-RPC 2.0 over a long-lived `Process` with stdin and stdout pipes,
  drained off the main thread, with a bounded frame size.
- Request ids, per-request timeouts, and `$/cancelRequest` for superseded requests.
- Answers server requests: `workspace/semanticTokens/refresh` and
  `workspace/configuration` get `null`, and unknown requests get a method-not-found
  error.
- Delivers `publishDiagnostics` and `window/showMessage` to a subscriber.
- Drains and bounds stderr (log output, never a failure). Treats stdout EOF or process
  exit as a crash.

**`SaseLspSession`.**

- Lazy `start()` runs `initialize` with `snippetSupport: true`, semantic-token client
  capabilities, and `rootUri: null`, then sends `initialized`. The process runs in a
  neutral per-app temporary working directory, because the server derives a default
  context from its working directory.
- Caches the legend, trigger characters and `experimental.sase.projectTagPalette`.
- Restarts with bounded exponential backoff and gives up after repeated crashes until an
  explicit `reset()`.
- `shutdown()` sends `shutdown`/`exit`, then terminates after a grace period.

**Documents.**

- A document manager builds `sase-block://capture/<n>?project=…&bob_block=1` URIs
  (percent-encoded) and tracks versions and full-text `didChange`.
- When it observes `invalid_virtual_project`, it reopens the document without `project`
  and remembers that label as unbound.

**Decoders.**

- Semantic tokens: delta decoding into absolute ranges carrying type, modifiers and
  accent index.
- Completion items: label, kind, detail, documentation, `textEdit`/`insertText`,
  `insertTextFormat`, `filterText`, `sortText`, and `command`.
- Hover and diagnostics.

**Snippets and indentation.** An LSP snippet parser (`$1`, `${1:x}`, `$0`, escapes)
produces plain text plus UTF-16 tabstops. A re-indent helper applies a structural
prefix.

**Tests.**

- Add a deterministic fake LSP server under `Tests/Fixtures/` (for example
  `fake-sase-lsp`, run with `python3 -I`). It scripts initialize, tokens, completion,
  delays, crashes, and `invalid_virtual_project`.
- Cover framing, cancellation, restart and backoff, fallback reopen, the decoders, the
  snippet parser, and re-indentation.
- Add one opt-in real-`sase` integration test that skips when `sase` is absent.

**Bench tool.** Add a portable `capture-sase-lsp-bench` executable target in
`Package.swift`, modeled on `refs-rank`. Against a real `sase lsp`, it measures:

- cold `initialize`;
- the first request per project context;
- warm N-cycle `didChange` + `semanticTokens/full` + `completion` p50/p95/max;
- resident RSS.

Run it on the Mac from a scratch copy (`swift run -c release`) and record the baseline.

**Verify.** Run `just portable-check`, the bench on athena and the Mac (record both),
and macOS CI.

## lsp-paint

This phase connects the transport to the editor.

**`SaseLspStore`.** Add `Sources/BobMacCapture/SaseLspStore.swift`, a main-actor
`ObservableObject` modeled on `SnipstopCatalogStore`.

- It starts the session on the first gated payload span, never at launch.
- It syncs one document per payload item after each applied parse.
- It requests `semanticTokens/full` on the sase lane with latest-wins.
- It drops responses whose document version or analysis generation is stale.

**Painting.**

- Paint tokens in a post-pass over payload ranges only. Map each legend type to a
  `CaptureEditorPalette` color.
- Use the `accentN` modifiers with the exact 18-hue `projectTagPalette` for
  `saseProjectTag`. Dim `disabled`/`unknown`/`deprecated`.
- Keep last-good tokens shifted through edits.

**Diagnostics.** Show diagnostics as underlines, plus the caret diagnostic's message on
the existing hint/status line. They are advisory and never block submit.

**Project context.** Bind the project per `lsp_project_context`: the route probe always
runs, and the preview backfill runs on its own lane when that branch is selected.

**Settings** (`AppSettings`, `SettingsView`, `docs/settings.md`):

- a "SASE recipe assist" enable toggle;
- a `sase` executable override;
- a status line (not running, starting, ready with the server version, unavailable with
  the reason, or crashed and backing off);
- a restart action.

When disabled or unavailable, show only the recipe tint.

**Signposts.** Add `sase-lsp-start`, `sase-lsp-tokens` and `sase-lsp-paint` to
`Signposts.swift` and `Scripts/capture-perf-report`, with tests in
`Scripts/test_capture_perf_report.py`. Document them in `docs/diagnostics.md`.

**Hosted tests** use the fake server and fake-bob. They prove:

- no spawn and zero requests on payload-free drafts (counters);
- latest-wins and stale-drop;
- hold-never-blank over a cold start and a crash;
- palette accents;
- diagnostics display;
- the unbound fallback and (when selected) the backfill reopen.

**Verify.** Run `just portable-check`, a scratch Mac typecheck, Mac bench numbers for
keystroke-to-paint on payload and plain drafts against base, `just docs-check`, and
macOS CI. Update `docs/capture-panel.md`.

## lsp-completion

This phase adds LSP completion rows to the Capture menu.

**Requests.**

- Request inside a payload on the server's trigger characters, and on continued typing
  while a sase menu session is open.
- Add an explicit open chord only if it is free in `CaptureKeyCommandRouter`; check
  Ctrl-Space first.
- Bob's `capture-complete` stays inert there.

**Menu.**

- Present rows in the existing completion menu UI through a sase source. Either use a
  small dedicated state owner or adapt rows into `CaptureCompletionResponse`; choose the
  one that keeps Bob rows' replacement semantics untouched.
- Rank by the server's `sortText`/`filterText`. Local filtering stays at or under 16 ms.
- Show `completionItem/resolve` documentation for the selected row, which serves as the
  hover.

**Accept** with Tab or Return.

- Apply the `textEdit` through the payload mapping and re-indent multi-line text with
  the structural prefix.
- Drive snippet tabstops through the existing snippet-session machinery (Tab and
  Shift-Tab, with single-step Undo).
- Run the server's `command` (spacer accept) when present.
- Filter multi-line items out on single-line `%sase:` tails.

**Navigate and dismiss.** Ctrl-N/Ctrl-P and the arrows navigate. Esc and Ctrl-[ dismiss
(`decisions:q-and-ctrl-bracket-mirror-esc`). Keep the Tab priority order from the shared
section.

**Tests.** Hosted tests cover trigger, latest-wins, accept with tabstops, fence
re-indent, the tail filter, dismissal, and no Bob `capture-complete` call inside
payloads.

**Verify.** Bench the menu lane on the Mac: keystroke-to-rows p95 at or under 50 ms
warm, recorded against base. Run `just portable-check`, a scratch typecheck,
`just docs-check` (`docs/keyboard.md` rows and `docs/capture-panel.md` "Inline
completion"), and macOS CI.

## preload-diff

This phase covers existing-block preview, preload, promotion and diff.

**Existing-block preview.**

- When the settled dry run of a single resolved `@route+id` item reports
  `existing_sase_block.state == "present"`, show the block read-only in the preview.
  Highlight it through a separate preview virtual document when the LSP is warm, and in
  neutral monospace otherwise.
- Add a quiet hint that names the `preload_key` shortcut.
- For `invalid`, show Bob's diagnostics and offer no preload.
- The empty-tail draft parses `incomplete`. If the live loop skips the dry run for
  incomplete drafts, keep the last settled preview for the same target, or issue the
  empty-tail dry run (documented by Bob as the preload preview). Never act on a preview
  for a different target.

**Preload.** Press the `preload_key` shortcut, or Tab on an empty `%sase:` tail.

- A single-line recipe becomes `%sase: <text>`. A multi-line recipe becomes a standalone
  child fence below the item header, replacing any empty tail and keeping `%o:agent` on
  the header.
- Leave the caret at the end of the payload, as a single undoable edit.

**Shift-Return promotion.**

- Shift-Return inside a non-empty `%sase:` tail rewrites the tail into a child fence and
  splits the payload at the caret. The header keeps everything before the marker, and
  the caret lands at the split.
- Inside a fence payload, Shift-Return inserts a plain newline and never auto-inserts
  `- `.

**BlockDiffCard.**

- For `sase_block_edited` blocks, render the Zone 3 fence rows in monospace with exact
  before and after text: changed rows show both, added and removed rows show their text.
- Show `%sase!` clears as removed fence rows.
- Keep current behavior for every other role.

**Tests.** Add fixture-backed presentation tests and hosted key tests covering preload
from both keys, promotion with `%o:agent`, multi-item drafts, and no-op when the gate or
preview is missing.

**Verify.** Run `just portable-check`, a scratch typecheck, `just docs-check`
(`docs/keyboard.md`, `docs/capture-previews.md` "Pomodoro and task blocks",
`docs/capture-panel.md`, and `docs/event-notes.md` when `cmd_e_on_target` is selected),
and macOS CI. Record the lane cost of the preview card (`preview-settled`).

## snippets-sase

This phase follows `snipstop_sase_scope = keep_scoped`.

**Snapshot.**

- Add a second cached snapshot from
  `snipstop export --scope sase --format json --offsets utf16` (no `--profile capture`).
  Validate it strictly as profile `sase`.
- Admit multiline entries in this snapshot only.
- Load it lazily on the first payload span. Share the config watcher, refresh, staleness
  and last-good retention with the capture snapshot (`SnipstopCatalogStore`,
  `SnipstopCatalogRefreshState`).

**Guard carve-out.**

- In `CaptureSnippetProseGuard`, skip Layer A's `isInsideCode` and sigil-token checks
  and Layer B's span veto only when the trigger lies wholly inside a payload span.
- Marker text, fence delimiter lines, and other fences keep every veto.

**Expansion.**

- Inside payloads, use the sase snapshot for direct Tab and the Ctrl-G S picker; use the
  capture snapshot everywhere else.
- On a `%sase:` tail, allow single-line entries only.
- Inside a fence, allow multiline entries, re-indented with the structural prefix and
  their tabstop and exit offsets shifted.

**`#{project}`.** Bind `#{project}` through `sase lsp`, which is the authority: use the
substituted insertion of the matching snippet completion candidate, or the document's
bound project. When the LSP is cold, unavailable or unbound, keep `#{project}` entries
quarantined, so Tab falls through and the picker shows the reason.

**Tab hand-off.** Yield Tab to an open sase completion menu, per the shared priority
order.

**Tests.** Cover the carve-out boundaries, snapshot selection, multiline re-indent and
offset shifts, project binding and quarantine, and picker scope. Use synthetic snippets
only.

**Verify.** Record snippet signposts (`snippet-tab`, `snippet-paint`) on the Mac against
base. Run `just portable-check`, a scratch typecheck, `just docs-check`
(`docs/capture-panel.md` Snippets, `docs/settings.md#snippets`, `docs/typing-tips.md`),
and macOS CI.

## guide-acceptance

**Guide page.**

- Write `docs/sase-recipes.md` (with front matter and a `docs/nav.yml` entry). It is the
  user guide for setting, replacing, arming (`%o:agent`), clearing (`%sase!`),
  previewing, preloading and promoting recipes.
- Cover in-payload completion, diagnostics and snippets, the Settings and degradation
  states, and the selected `lsp_project_context` behavior.
- Link to Bob's `docs/capture.md#sase-recipes` rather than restating grammar.

**Reconcile docs.** Check every page that earlier phases touched for consistency:
keyboard, capture-panel, capture-previews, protocol, settings, diagnostics, typing-tips,
and `docs/develop/architecture.md` (the sase lane).

**Final latency A/B.** On the reference Mac, compare base `44d257aa` against the final
`master`:

- `capture-sase-lsp-bench` (cold start, first-project load, warm p50/p95, RSS);
- scratch-built headless measurements where possible;
- bob-cli `scripts/dev/bench_capture` (n = 60 per lane) to confirm Bob lanes are
  unchanged.

Prove zero overhead on payload-free drafts, using hosted counter tests plus
keystroke-to-paint. Record the table in the bead note. The in-app signpost report needs
an installed build, which only Bryan can do. Record it as a `PROPOSED FOLLOW-UP:`
carrying the exact `Scripts/capture-perf-report` command.

**Verify.** Run `just portable-check`, `just docs-check`, and macOS CI.

## Land agent

After every phase closes:

1. **Watch CI.** Open `gh:bobs-org/bob-mac-capture`, confirm `HEAD` is on
   `origin/master`, and watch the exact-SHA macOS CI run to green through
   `/sase_monitor`. Never close while it is pending or red.
2. **Audit the diff** `44d257aa..HEAD`:
   - every Swift phase reported a compile;
   - no personal snippet bodies, vault paths, or private project names appear;
   - nothing changed outside `gh:bobs-org/bob-mac-capture`;
   - no `sase/memory/` file changed.
3. **Forward follow-ups.** Copy each warranted `PROPOSED FOLLOW-UP:` note from the child
   phase beads onto `dev-z.5` with `sase bead note dev-z.5 'PROPOSED FOLLOW-UP: …'`, so
   the legend lander triages them. Do not create beads.
4. **Post the rollout manifest.** Post `ROLLOUT MANIFEST · mac-capture-sase` on
   `dev-z.5` with:
   - the landed SHA;
   - the required `bob` (grammar 52 or later) and `sase` (with `bob_block` virtual
     documents);
   - Bryan's human-only install steps (`git pull --ff-only`,
     `./Scripts/install.sh --check-signing`,
     `./Scripts/install.sh --target ~/Applications`);
   - live checks (`Scripts/capture-perf-report` for the sase signposts and
     keystroke-to-paint);
   - rollback to `44d257aa`.
5. **Close.** Run `sase bead epic-symbols dev-z.5` and resolve any leftovers. Close this
   child epic, then close `dev-z.5` with a note citing the landed SHA, the green CI run
   URL, and the latency table. Never close the legend `dev-z` or `dev-z.6`.
