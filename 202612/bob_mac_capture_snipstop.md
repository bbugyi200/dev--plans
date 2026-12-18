---
tier: epic
title: Integrate Snipstop into Bob Mac Capture
goal:
  Integrate Snipstop UTF-16 JSON exports, pure-Swift CaptureCore tabstop sessions and
  prose-safe direct-Tab guard, background snapshot store and watcher, AppKit key chain,
  single-step Undo, 1/N footer capsule, Ctrl-G S searchable card, signposts, docs, and
  verified macos-26 CI into bobs-org/bob-mac-capture.
phases:
  - id: core-catalog
    title:
      Pure-Swift CaptureCore Snipstop wire models, resolver, process client, ranker, and
      vendored golden vectors
    size: medium
    depends_on: []
    description:
      "core-catalog: add pure-Swift CaptureCore Snipstop schema v1 models with strict
      UTF-16/surrogate validation, built-in em-dash fallback snapshot, executable and
      config-path resolvers, bounded SnipstopProcessClient, refresh state machine,
      CaptureSnippetPickerRanker, vendored golden_vectors.json, and portable tests."
  - id: session-guard
    title:
      Pure-Swift CaptureSnippetSession, golden-vector replay, prose-safe guard, and
      moved CaptureSnippetResolver
    size: medium
    depends_on:
      - core-catalog
    description:
      "session-guard: implement CaptureSnippetSession and SnipstopExpansionPlanner
      replaying 100% of vendored golden_vectors.json expansion and UTF-16 session
      traces, add CaptureSnippetProseGuard with bob capture-parse UTF-8 to UTF-16
      semantic-span veto, move CaptureSnippetResolver into CaptureCore, and pass
      portable-check plus scratch Mac typecheck."
  - id: store-and-session
    title:
      Background SnipstopCatalogStore, Settings section, AppKit Tab/Shift-Tab key chain,
      Undo, Escape retention, and 1/N footer capsule
    size: medium
    depends_on:
      - session-guard
    description:
      "store-and-session: add main-actor SnipstopCatalogStore with parent-dir watcher,
      Settings Snippets section and Recheck wiring, strict Tab/Shift-Tab priority
      routing with nested expansion, single-step Cmd-Z Undo, Escape session retention vs
      discard/stash/submit clearing, quiet 1/N footer capsule with VoiceOver
      announcements, and integration tests."
  - id: snippet-picker-card
    title: Ctrl-G S and Edit -> Insert Snippet 5-row searchable auxiliary card
    size: medium
    depends_on:
      - store-and-session
    description:
      "snippet-picker-card: add Ctrl-G S leader binding, Edit -> Insert Snippet menu
      item, updated editorLeaderStatusHint, 5-row CaptureSnippetPickerView in the
      existing auxiliary slot preserving panel height and draft eye line, Return/Tab
      insertion without submitting (including nested fields), Escape restore, and macOS
      unit tests."
  - id: signposts-docs-ci
    title: Signposts, Capture docs updates, and precommit macos-26 CI verification
    size: medium
    depends_on:
      - snippet-picker-card
    description:
      "signposts-docs-ci: add metadata-only snippet os_signpost intervals and
      capture-perf-report test coverage, update keyboard/capture-panel/settings/
      typing-tips/diagnostics docs with synthetic examples only, and pass
      portable-check, check-scripts, docs-check, scratch Mac check, and
      Scripts/macos-ci-check to green."
proposed_by: bbugyi200.athena.dev-q.4
proposed_with: agy/gemini-4-neon-xhigh
parent_bead: dev-q.4
create_time: 2026-12-18 11:29:24
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_mac_capture_snipstop.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/bob_mac_capture_snipstop.md)
- **PARENT:**
  [202612/snipstop_migration_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

# Integrate Snipstop into Bob Mac Capture (`dev-q.4`)

This child epic implements Phase 4 (`capture-integration`, bead `dev-q.4`) of the `+dev`
Snipstop migration umbrella (`dev-q`, `plan:202612/snipstop_migration_umbrella.md`). All
work lands exclusively in `gh:bobs-org/bob-mac-capture` as tested, inert Build-Track
commits; live Mac signing and `~/Applications` installation belong to Phase 8
(`rollout-capture`, `dev-q.8`).

```mermaid
flowchart LR
  P1["1. core-catalog · M<br/>CaptureCore models, client,<br/>ranker & golden_vectors.json"]
  P2["2. session-guard · M<br/>CaptureSnippetSession,<br/>prose guard & moved resolver"]
  P3["3. store-and-session · M<br/>CatalogStore, watcher, Settings,<br/>Tab/Shift-Tab, Undo & 1/N pill"]
  P4["4. snippet-picker-card · M<br/>Ctrl-G S / Edit menu<br/>5-row auxiliary card"]
  P5["5. signposts-docs-ci · M<br/>os_signpost, docs &<br/>Scripts/macos-ci-check"]
  LAND["Land Agent<br/>exact-SHA macos-26 CI,<br/>ROLLOUT MANIFEST & close dev-q.4"]
  P1 --> P2 --> P3 --> P4 --> P5 --> LAND
```

---

## Frozen Contract & Verified Baseline (2026-12-18)

Verified against `dev-q.1`'s `CONTRACT MANIFEST`, `snipstop` `HEAD`, and
`gh:bobs-org/bob-mac-capture` `HEAD`:

- **`snipstop` frozen SHA:** `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5`
- **`fixtures/golden_vectors.json` SHA-256:**
  `53274ffaad6297a3373d1986508f5316b9ee18eab893f40da930fc1d6d730d50`
  (`sha256:53274ffaad6297a3`, containing 13 `expansion`, 3 `session_traces`, and 3
  `catalog` vectors under `schema_version: 1`).
- **Wire export contract (`crates/snipstop-core/src/export.rs`):**
  `snipstop export --profile capture --format json --offsets utf16` emits
  `schema_version: 1`, `profile: "capture"`, `revision: "sha256:..."`,
  `tab_mode: "all" | "allowlist" | "off"`, and sorted `entries` carrying `trigger`,
  `canonical`, `match` (`"word" | "suffix"`), `text`, `stops_utf16`
  (`[{index, location, length}]`), `exit_utf16`, `direct_tab`, and nullable
  `description`.
- **Missing-config behavior verified (`crates/snipstop-core/src/config.rs:566-578`):**
  When `snippets.yml` does not exist on disk, `snipstop export` exits `0` with
  `entries: []`. Therefore Capture explicitly checks whether the resolved `snippets.yml`
  path exists (`SNIPSTOP_CONFIG` → `XDG_CONFIG_HOME/snipstop/snippets.yml` →
  `~/.config/snipstop/snippets.yml`): when either the `snipstop` binary or
  `snippets.yml` is absent, Capture serves its built-in zero-install `--` → `—` fallback
  snapshot silently.
- **`bob-mac-capture` base `HEAD`:** `a9551d7d` (`origin/master`), Swift 6.0 toolchain
  (`swiftLanguageMode(.v5)`), Linux `just portable-check` available on `athena`
  (`Swift 6.0.3` + `swift format 600.0.0`).
- **Critical SwiftPM / Mac CLT constraint verified (`Scripts/typecheck-tests.sh`):**
  `just typecheck-tests` invokes `swiftc -typecheck` directly over `.swift` files
  without SwiftPM's synthesized `Bundle.module`. Therefore `Package.swift` MUST use
  `exclude: ["Fixtures"]` on `CaptureCoreTests` (never `Bundle.module`), and tests MUST
  load `Tests/CaptureCoreTests/Fixtures/golden_vectors.json` via `#filePath` matching
  `Tests/CaptureCoreTests/GapNoteOfferVectorTests.swift`.
- **Existing tests affected by intentional UX additions (verified):**
  - `Tests/BobMacCaptureTests/BobMacCaptureTests.swift:4532` (bare `"--"` now protected
    as `pomodoro_shift`; `"wait--"`, `"café--"`, `"Parent\nfollow up--"`, and
    `"Parent\n--later"` continue expanding to `"—"`).
  - `Tests/BobMacCaptureTests/CaptureEditorLeaderTests.swift:10`
    (`CapturePanelModel.editorLeaderStatusHint` gains `S insert snippet`).
  - `Tests/BobMacCaptureTests/BobMacCaptureTests.swift:5125`
    (`AppDelegate.makeEditMenu()` gains `Insert Snippet…`).
- **Inherited umbrella decisions (`dev-q`):** `child_plans = auto` (already satisfied by
  proposing directly).

---

## Inherited Rules & Guardrails

1. **Writable fence (`gh:bobs-org/bob-mac-capture` ONLY):** Open
   `gh:bobs-org/bob-mac-capture` via `/sase_repo` and read its `AGENTS.md` before
   editing. Open `snipstop` read-only via `/sase_repo` in Phase 1 only to vendor
   `fixtures/golden_vectors.json` at `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5`. Never
   edit `snipstop`, `chezmoi`, `sase*`, or any `sase/memory/` file.
2. **Build Track lands inert:** Never run `just install`, never touch Bryan's live Mac
   checkout, and never install global binaries. Scratch Mac verification uses a
   disposable rsync copy (excluding `.build`/`.git`), runs
   `./Scripts/bundle.sh --identity "-"` and `just typecheck-tests`, then deletes the
   scratch directory (`bob-mac-capture/AGENTS.md`).
3. **Public hygiene:** Use strictly synthetic triggers and bodies (`demo`, `greet`,
   `a__b`, `emoji`, `--`, `🧭 ${1:outer} ${2:end}`) across all code, tests, fixtures,
   docs, commit messages, and notes. Never mention personal trigger names, personal
   snippet bodies, or private vault paths.
4. **Formatting & Foundation boundaries:**
   - `Sources/CaptureCore/` may import ONLY `Foundation` (and `Darwin`/`Glibc` guarded
     by `#if canImport(...)` where needed by process helpers) — never `AppKit`,
     `SwiftUI`, `Combine`, `CoreServices`, or `os`.
   - Follow `.swift-format` (4-space indentation, 100-column lines); format only
     changed/added lines and never re-indent unrelated code.
5. **Never block turns on long CI waits:** Run `Scripts/macos-ci-check` and exact-SHA
   GitHub Actions watches through `/sase_monitor`. Never end a turn to wait inline.
6. **No task-bead creation inside phases:** Record any discovered follow-up (including
   memory drift as `PROPOSED FOLLOW-UP: [memory] <repo>:<path> · <correction>`) via
   `sase bead note <your-phase-bead> 'PROPOSED FOLLOW-UP: ...'`.
7. **Async test safety:** Never await an untimed continuation or gate in XCTest (every
   async test must carry a bounded timeout so `macos-26` CI's 20-minute watchdog never
   trips).

---

## Architecture & Invariants

### Key-Priority Order (`Tab` / `Shift-Tab`)

1. Modal surfaces (including the `Ctrl-G S` snippet picker), IME marked text
   (`editorHasMarkedText`), armed type leads (`typeExpansionArmed`), record cards
   (`recordCardActive && recordAssistAvailable`), active completions
   (`completionVisible`), and reopen chips (`pickerChipVisible`) always win first.
2. Plain `Tab` → `.tabEditorAssist`:
   - Exact prose-guarded direct-`Tab` trigger or `--` suffix expansion (including nested
     child triggers inside an active field, up to depth 8).
   - Active snippet field advance (moving to the next stop; collapsing a still-selected
     default to its end when exiting off the final stop; completing the session cleanly
     when landing on a final trailing `index == 0` exit stop so no dead `Tab` lingers).
   - Existing continuation-bullet indentation (`applyBulletIndentation(.increase)`) and
     AppKit focus traversal ONLY when no snippet session is active.
3. `Shift-Tab`:
   - When `recordCardActive && recordAssistAvailable`: `.recordShiftTab`.
   - When `snippetSessionActive` (and no higher-priority overlay owns the key):
     `.snippetRetreat` moves to the previous stop and consumes cleanly at field 1
     without disturbing the session or falling through to bullet outdent.
   - Otherwise: `.decreaseBulletIndentation` (existing behavior).

### Prose-Safe Direct-`Tab` Guard

Direct-`Tab` expansion requires ALL of:

- Collapsed caret (`selectedRange.length == 0`, valid UTF-16 bounds).
- Entry eligible (`snapshot.tabMode != .off` and `entry.directTab == true`).
- **Layer A (synchronous <10 µs lexical prose boundaries & unfinished-syntax guard):**
  - `word` triggers: left boundary must be start-of-text, whitespace, newline, or
    ordinary opening punctuation (`(`, `"`, `'`, `—`, `–`, or single `[` not part of
    `[[`); right boundary must be end-of-text, whitespace, newline, or prose punctuation
    (never letter, digit, or `_`).
  - `suffix` triggers (`--`): left boundary may follow prose characters, whitespace, or
    punctuation, but never `-` (`---`); right boundary must never be `-` (`---`) or an
    ASCII digit (`--3`). A standalone whole-line/whole-item `--` or `--<digits>` is
    vetoed as a Bob `pomodoro_shift` operator even before `capture-parse` settles,
    whereas prose like `wait--`, `foo --`, `café--`, or `--later` remains eligible.
  - Container/token vetoes (active even while `bob capture-parse` is settling): inside
    inline backtick code (odd unescaped `` ` `` before caret on the line) or
    triple-backtick fence; inside an open or surrounding `[[...` / `[[...]]` wiki-link
    or `((...` / `((...))` task wiki-link; inside a whitespace-delimited token starting
    with `@`, `#`, `%`, `/`, `^`, `~`, `&`, `*`, `=`, or containing `/` or `://`.
- **Layer B (authoritative `bob capture-parse` UTF-8→UTF-16 semantic-span veto):**
  - When `parse != nil && parse.input == text`, convert every `CaptureSpan` UTF-8 byte
    range `[start, end)` safely to UTF-16 `NSRange` (handling 4-byte emoji like `🧭` and
    ZWJ sequences). Veto if any non-neutral semantic span overlaps `triggerRange`, or if
    `parse.mode == "pomodoro_shift"`, `parse.pomodoroShift != nil`, or the item
    containing `triggerRange` has `mode == "pomodoro_shift"`.

### Calm Visual Feedback, Undo, & Picker Guarantees

- **Zero literal `$1` painted:** `SnipstopExportEntry.text` is already rendered with
  defaults; `NSTextView.insertText` never paints raw `$1` or `${1:default}`.
- **Single-step `⌘Z` Undo:** Wrap snippet insertions with
  `textView.breakUndoCoalescing()` on both sides; clear active snippet session on undo
  that reverts the expansion so one `⌘Z` restores the literal trigger + selection with
  no phantom `⇥ 1/N` pill.
- **Quiet `⇥ 1/N` footer capsule + VoiceOver `"Field k of N"`:** Shown ONLY when
  positive numbered stops (`index >= 1`) remain. Plain text, `--` → `—`, and exit-only
  (`index: 0` only) expansions show zero pill.
- **`Escape` retention vs clearing:** `Escape` / `Ctrl-[` (and `Ctrl+Tab` panel switch)
  hide the panel while preserving the draft's active `CaptureSnippetSession`; `Discard`,
  `Control-C` stash, successful `submit`, and programmatic draft replacement
  (`setPlainDraft`) clear the session.
- **`Ctrl-G S` (`Edit → Insert Snippet…`):** 5-row searchable card in the existing
  `auxiliaryRegion` slot preserving panel height stability and the draft's eye line;
  exact → prefix → body ranking with capitalized-variant preview; `Return`/`Tab` inserts
  at the saved draft caret/selection without submitting; `Escape` restores focus and
  selection cleanly.
- **Latency budgets (measured via `os_signpost` + `Scripts/capture-perf-report`):** warm
  `Tab` ≤ 16 ms (`snippet-tab`), keystroke-to-paint p95 ≤ 50 ms and ≤ 20% delta vs.
  baseline (`keystroke-to-paint` / `snippet-paint`), picker open ≤ 100 ms
  (`snippet-picker-open`).

---

## Phases

### Phase 1 — Pure-Swift `CaptureCore` Snipstop wire models, resolver, process client, ranker, and vendored golden vectors (`core-catalog`)

**Size:** `medium` · **`depends_on: []`** · **Writable fence:**
`gh:bobs-org/bob-mac-capture` (`Package.swift`, new files under `Sources/CaptureCore/`
and `Tests/CaptureCoreTests/`).

1. **Vendor frozen `golden_vectors.json`:**
   - Open `snipstop` read-only via `/sase_repo`, verify `HEAD` is
     `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5` and
     `sha256sum fixtures/golden_vectors.json` equals
     `53274ffaad6297a3373d1986508f5316b9ee18eab893f40da930fc1d6d730d50`.
   - Copy it verbatim to `Tests/CaptureCoreTests/Fixtures/golden_vectors.json` inside
     `bob-mac-capture`.
   - Add `exclude: ["Fixtures"]` to the `CaptureCoreTests` target in `Package.swift` so
     SwiftPM emits zero unhandled-file warnings and `Scripts/typecheck-tests.sh` stays
     free of `Bundle.module`.
2. **Add `Sources/CaptureCore/SnipstopModels.swift`:**
   - Define `SnipstopMatchMode` (`word`, `suffix`), `SnipstopCaptureTabMode` (`all`,
     `allowlist`, `off`), `SnipstopPlannedStop` (`index`, `location`, `length`),
     `SnipstopExportEntry`, `SnipstopExportDocument`, `SnipstopSnapshotSource`
     (`.snipstop`, `.fallback`), and immutable `SnipstopCatalogSnapshot` (`Sendable`,
     `Equatable`).
   - Implement strict validation (`SnipstopExportDocument.validatedSnapshot()`):
     - Reject `schemaVersion != 1`, `profile != "capture"`, empty or duplicate triggers,
       negative or out-of-bounds `exitUTF16` or stop ranges, any stop boundary or
       `exitUTF16` splitting a UTF-16 surrogate pair, and malformed stop ordering
       (positive indices must strictly ascend; `index == 0` may appear at most once and
       only last).
   - Provide `SnipstopCatalogSnapshot.fallback` (built-in `--` → `—`, `match: .suffix`,
     `directTab: true`, `tabMode: .all`, `stopsUTF16: []`, `exitUTF16: 1`).
   - Pre-index `wordEntriesByTrigger: [String: SnipstopExportEntry]`,
     `suffixEntries: [SnipstopExportEntry]` (longest trigger first), and
     `maxTriggerUTF16Length: Int` for O(1) / sub-10 µs lookup.
3. **Add `Sources/CaptureCore/SnipstopExecutableResolver.swift`:**
   - Mirror `BobExecutableResolver`: validate non-empty `configuredOverride` (must start
     with `/` and be executable; otherwise throw typed error without falling through),
     then probe `\(home)/.cargo/bin/snipstop`, `\(home)/bin/snipstop`,
     `/opt/homebrew/bin/snipstop`, `/usr/local/bin/snipstop` without ever spawning a
     login shell.
   - Add `SnipstopConfigPathResolver` matching `snipstop-core`'s precedence:
     `SNIPSTOP_CONFIG` → `XDG_CONFIG_HOME/snipstop/snippets.yml` →
     `\(home)/.config/snipstop/snippets.yml`, with `parentDirectoryURL` and
     `deepestExistingDirectory(for:)` helpers for watcher setup.
4. **Add `Sources/CaptureCore/SnipstopProcessClient.swift` &
   `SnipstopCatalogRefreshState.swift`:**
   - `SnipstopProcessClient` (Foundation-only, `Sendable`): executes
     `<snipstop> export --profile capture --format json --offsets utf16` off the main
     thread with bounded stdout cap (4 MiB), bounded timeout (5 s default, terminating
     and reaping on timeout/oversize), clean env forwarding (no login shell), and strict
     JSON + UTF-16 validation.
   - `SnipstopCatalogRefreshState`: pure state machine managing single in-flight
     generation tokens, `dirty` flag, one coalesced follow-up refresh, revision
     deduplication, silent `.fallback` on missing binary or missing `snippets.yml`, and
     last-good snapshot retention on syntax/export/validation errors.
5. **Add `Sources/CaptureCore/CaptureSnippetPickerRanker.swift`:**
   - Pure-Swift ranker for the `Ctrl-G S` card: groups entries by `canonical` while
     attaching any capitalized alias variant (`capitalizedTrigger`, `capitalizedText`,
     `capitalizedEntry`) for preview/insertion; ranks queries strictly by **exact
     trigger** → **prefix** → **body/description substring** with deterministic
     tie-breaking; selects capitalized variant when query begins with uppercase matching
     the alias; returns all canonical entries sorted alphabetically on empty query.
6. **Add comprehensive `CaptureCoreTests`:**
   - `SnipstopModelsValidationTests.swift`, `SnipstopExecutableResolverTests.swift`,
     `SnipstopProcessClientTests.swift` (using temp fake executable scripts testing
     valid JSON, invalid UTF-16 surrogate split, malformed JSON, non-zero exit, timeout,
     oversize output), `SnipstopCatalogRefreshStateTests.swift`, and
     `CaptureSnippetPickerRankerTests.swift`.
7. **Verify & commit:** Run `just portable-check` in `bob-mac-capture` until green, then
   finish via `/sase_final` and close this phase bead.

**Exit:** Pure-Swift `CaptureCore` models, resolvers, bounded client, refresh state,
ranker, and vendored `golden_vectors.json` pass `just portable-check` with zero
warnings.

---

### Phase 2 — Pure-Swift `CaptureSnippetSession`, golden-vector replay, prose-safe guard, and moved `CaptureSnippetResolver` (`session-guard`)

**Size:** `medium` · **`depends_on: [core-catalog]`** · **Writable fence:**
`gh:bobs-org/bob-mac-capture`.

1. **Add `Sources/CaptureCore/CaptureSnippetSession.swift`:**
   - Implement `SnipstopOffsetEncoding` (`scalar`, `utf8`, `utf16`) and
     `SnipstopExpansionPlanner.planRich(template:encoding:)` matching
     `snipstop-core/src/session.rs` (`$1`, `${1:default}`, escaped `\\$`, `\\}`,
     repeated stop first-occurrence-only semantics, out-of-order `$2 / $1` last-visited
     exit coalescing via last stop in numeric order, emoji/ZWJ offsets).
   - Implement `CaptureSnippetSession` (pure value type, `Equatable`, `Sendable`):
     - `maxSessionDepth = 8` (dropping outermost session on overflow).
     - `CaptureSnippetStop(offset: Int, length: Int, stopIndex: Int, session: UInt32)`
       and `CaptureSnippetSpan(id: UInt32, start: Int, end: Int)`.
     - Transitions matching `snipstop-core/src/session.rs` verbatim: `empty`,
       `isActive`, `currentStop`, `expandRich(rangeStart:rangeEnd:stops:)`, `advance()`,
       `retreat()`, `applyEdit(editStart:editEnd:insertedLen:)`, `clear()`.
     - Helper `reconcile(oldText:newText:)` computing minimal UTF-16 prefix/suffix diff
       and feeding `applyEdit` (following `CaptureCloseTaskCommaProvenance`).
     - UI helpers: `fieldIndicator: CaptureSnippetFieldIndicator?` (`current: Int`,
       `total: Int`, `"Field \(current) of \(total)"`, `"⇥ \(current)/\(total)"`)
       returning non-nil **only** when positive numbered stops (`stopIndex >= 1`)
       remain; `advanceForEditor()` completing cleanly when landing on a final trailing
       `stopIndex == 0` exit stop (so no dead `Tab` remains while keeping nested outer
       stops alive).
2. **Add `Sources/CaptureCore/CaptureSnippetProseGuard.swift`:**
   - Implement the two-layer guard described in Architecture & Invariants:
     - Layer A: collapsed caret, left & right lexical prose boundaries (`word` vs
       `suffix`), standalone `--` / `--<digits>` shift protection, inline/fenced code
       backticks, open/surrounding `[[...` and `((...` links, and syntax-sigil tokens
       (`@`, `#`, `%`, `/`, `^`, `~`, `&`, `*`, `=`, URLs, `/paths`).
     - Layer B: exact-current-draft (`parse.input == text`) UTF-8→UTF-16 conversion of
       `CaptureParseResponse.spans` using `captureSemanticCategory(forSpan:mode:)` plus
       `parse.mode` / `parse.pomodoroShift` / `parse.items` checks, safely ignoring
       malformed byte offsets.
3. **Move `CaptureSnippetResolver` into
   `Sources/CaptureCore/CaptureSnippetResolver.swift`:**
   - Delete `Sources/BobMacCapture/CaptureSnippetResolver.swift`.
   - Export public `CaptureSnippet`, `CaptureSnippetEdit` (carrying `replacementRange`,
     `replacementText`, `resultingSelection`, `entry: SnipstopExportEntry?`,
     `stopsUTF16: [SnipstopPlannedStop]`, `exitUTF16: Int`), and
     `CaptureSnippetResolver` with:
     - `resolve(in: String, selectedRange: NSRange, snapshot: SnipstopCatalogSnapshot, parse: CaptureParseResponse?) -> CaptureSnippetEdit?`
     - Backward-compatible `resolve(in: NSString, selectedRange: NSRange)` delegating to
       `SnipstopCatalogSnapshot.fallback` with `parse: nil`.
   - Update `Tests/BobMacCaptureTests/BobMacCaptureTests.swift:4532` so the bare `"--"`
     assertion verifies `pomodoro_shift` protection while `"wait--"`, `"café--"`,
     `"Parent\nfollow up--"`, and `"Parent\n--later"` continue to pass.
4. **Add portable golden-vector & prose-guard tests in `Tests/CaptureCoreTests/`:**
   - `CaptureSnippetGoldenVectorsTests.swift`:
     - Loads `Tests/CaptureCoreTests/Fixtures/golden_vectors.json` via `#filePath`.
     - Asserts exact SHA-256 equals
       `53274ffaad6297a3373d1986508f5316b9ee18eab893f40da930fc1d6d730d50`,
       `schema_version == 1`, `expansion.count == 13`, `session_traces.count == 3`,
       `catalog.count == 3`.
     - Replays 100% of all 13 `expansion` vectors (`scalar`, `utf8`, `utf16`,
       out-of-order `$2 / $1`, coalesced defaults, emoji, ZWJ `👩‍💻`) and all 3
       `session_traces` (`nested_push_sticky_edit_retreat_advance_utf16`,
       `out_of_order_reaches_exit_utf16`, `zwj_utf16_edit_exit_and_cancel`) with exact
       equality on every step, plus depth-8 overflow and `fieldIndicator` exit-only
       suppression tests.
   - `CaptureSnippetProseGuardTests.swift` & `CaptureSnippetResolverTests.swift`:
     - Cover positive prose cases (`demo`, `Demo`, `wait--`, `foo --`, `café--`,
       `--later`, `🧭 demo`, `👩‍💻 demo`), negative lexical & parse-veto cases (bare `--`,
       `--3`, `---`, `[[My demo]]`, unfinished `[[My demo`, `((My demo`, `🧭 @demo`
       UTF-8 `[5,10)` → UTF-16 `3`, `#demo`, `%demo`, `/demo`, `foo/demo`, `` `demo` ``,
       `demofoo`, `foodemo`, non-collapsed selection, `tabMode == .off`,
       `directTab == false`, stale parse mismatch).
5. **Verify & commit:** Run `just portable-check` and best-effort scratch Mac compile
   (`rsync` excluding `.build`/`.git`, `./Scripts/bundle.sh --identity "-"`,
   `just typecheck-tests`, delete scratch copy), then finish via `/sase_final` and close
   this phase bead.

**Exit:** 100% of vendored `golden_vectors.json` replays on Linux, prose-safe guard and
semantic-span veto pass all tests, and `CaptureSnippetResolver` lives cleanly in
`CaptureCore`.

---

### Phase 3 — Background `SnipstopCatalogStore`, Settings section, AppKit `Tab`/`Shift-Tab` key chain, Undo, `Escape` retention, and `⇥ 1/N` footer capsule (`store-and-session`)

**Size:** `medium` · **`depends_on: [session-guard]`** · **Writable fence:**
`gh:bobs-org/bob-mac-capture`.

1. **Add `Sources/BobMacCapture/SnipstopCatalogStore.swift`:**
   - `@MainActor final class SnipstopCatalogStore: ObservableObject` exposing
     `@Published private(set) var snapshot: SnipstopCatalogSnapshot = .fallback`,
     `@Published private(set) var status: SnipstopCatalogStatus`, and
     `@Published private(set) var resolvedExecutablePath: String = "Not resolved"`.
   - Runs `SnipstopProcessClient` off the main thread driven by
     `SnipstopCatalogRefreshState` on:
     - app launch prefetch;
     - Settings Recheck / `Recheck Bob` / executable override change;
     - parent-directory `FSEventStream` watch (watching `~/.config/snipstop` or its
       deepest existing ancestor and re-rooting automatically when `snipstop/` is
       created; marking dirty when hidden and refreshing on dirty re-show, or debounced
       refresh when visible; handling atomic temp-file rename/create/delete);
     - dirty panel re-show (`showCapturePanel` / `switchPanels`).
   - Serves `SnipstopCatalogSnapshot.fallback` silently when binary or `snippets.yml` is
     absent; retains last-good snapshot on syntax/export/validation errors; never
     injects error chrome into the capture draft; formats metadata-only
     `diagnosticLine()` (trigger count + short revision prefix, fallback note, or
     bounded error — never trigger names or bodies).
2. **Wire Settings & `AppDelegate` (`AppSettings.swift`, `SettingsView.swift`,
   `AppDelegate.swift`):**
   - Add persisted `snipstopExecutableOverride: String` (`UserDefaults` key
     `"snipstopExecutableOverride"`) and transient `resolvedSnipstopPath` +
     `snipstopDiagnostic` to `AppSettings`.
   - Add `Section("Snippets")` to `SettingsView` (leaving `SettingsBobSection` and
     `SettingsBobSectionDesignTests` untouched) with override `TextField`,
     `Resolved path`, `Catalog status`, and `Recheck Snippets` button.
   - Instantiate and retain `SnipstopCatalogStore` in `AppDelegate`, pass it into
     `CapturePanelModel`, start launch prefetch + watcher, observe debounced
     `snipstopExecutableOverride` changes, refresh on `recheckBob()`, notify
     `panelVisibilityDidChange` / dirty re-show in `showCapturePanel()` and
     `switchPanels()`, and invalidate the watcher in `applicationWillTerminate`.
3. **Wire strict `Tab` / `Shift-Tab` key chain, session lifecycle, & Undo
   (`CaptureKeyCommandRouter.swift`, `CapturePanelModel.swift`,
   `CapturePanelController.swift`):**
   - Add `snippetSessionActive: Bool = false` to `CaptureKeyRoutingContext` and
     `.snippetRetreat` to `CaptureKeyCommand`.
   - Route `Shift-Tab` to `.snippetRetreat` only when `snippetSessionActive` and no
     higher-priority surface owns the key (keeping `.decreaseBulletIndentation`
     unchanged when `snippetSessionActive == false`).
   - Update `CapturePanelController.applyTabEditorAssist`:
     1. Try `applySnippetExpansion` against `model.snippetCatalogSnapshot` and
        `model.latestParse` (nested child expansion allowed inside active field up to
        depth 8!).
     2. If no trigger expanded and `model.isSnippetSessionActive`: advance via
        `applySnippetAdvance` (moving selection to next stop, collapsing trailing
        selected default on final exit, completing cleanly at final `index == 0` exit
        stop, and NEVER falling through to bullet indentation).
     3. Otherwise fall through to `applyBulletIndentation(.increase)` and AppKit focus
        traversal.
   - Add `applySnippetRetreat` (retreating to previous stop; consuming cleanly at field
     1 without outdenting).
   - Single-step `⌘Z` Undo:
     - Wrap
       `textView.insertText(edit.replacementText, replacementRange: edit.replacementRange)`
       with `textView.breakUndoCoalescing()` on both sides (never painting raw `$1`
       markers).
     - Guard programmatic snippet edit from double-reconciling, reconcile user edits via
       `CaptureSnippetSession.reconcile(oldText:newText:)` in `editorTextDidChange`, and
       clear/restore the active snippet session cleanly on Undo reverting the expansion
       so `⌘Z` leaves zero ghost `⇥ 1/N` pill.
   - Preserve `snippetSession` across `prepareForRetainedClose()` /
     `prepareForDismissal()` (`Escape`, `Ctrl-[`, `Ctrl+Tab`); clear `snippetSession` on
     `discardDraft()` (Discard / `Control-C` stash), successful `submit()` clear, and
     `setPlainDraft` (stash restore / template insert).
   - Keep snippet expansions isolated from Shift-sigil typing tips (no spurious tips).
4. **Add quiet `⇥ 1/N` footer capsule & VoiceOver (`CapturePanelView.swift`,
   `CapturePanelModel.swift`):**
   - Publish `snippetFieldIndicator: CaptureSnippetFieldIndicator?` and
     `snippetFieldAnnouncementTick: UInt64` on `CapturePanelModel` (non-nil ONLY when
     positive numbered stops `index >= 1` remain).
   - Render a subtle `⇥ k/N` capsule in `CapturePanelFooter` beside the status line with
     `.accessibilityLabel("Field k of N")` and
     `AccessibilityNotification.Announcement("Field k of N")` on field transitions (zero
     panel height shift).
5. **Add `Tests/BobMacCaptureTests/CaptureSnippetSessionIntegrationTests.swift`:**
   - Test strict `Tab`/`Shift-Tab` priority order (marked text, type expansion, record
     card, completion, reopen chip > snippet expansion > stop advance/retreat > bullet
     indent/outdent), nested expansion inside `$1`, `Shift-Tab` consuming at field 1,
     single-step `⌘Z` Undo restoring literal trigger + selection and clearing the pill,
     `Escape` retaining session vs `Discard`/`Control-C`/`submit` clearing it, `⇥ 1/N`
     pill shown for positive stops and suppressed for plain text, `--` → `—`, and
     exit-only `$0` snippets, and `SnipstopCatalogStore` fallback / last-good stale
     retention.
6. **Verify & commit:** Run `just portable-check` and best-effort scratch Mac compile
   (`bundle.sh` + `just typecheck-tests`, delete scratch copy), then finish via
   `/sase_final` and close this phase bead.

**Exit:** Warm, zero-I/O Snipstop catalog loading, prose-safe `Tab`/`Shift-Tab`,
single-step Undo, `Escape` session retention, Settings › Snippets, and quiet `⇥ 1/N`
capsule compile and pass portable + scratch Mac typecheck.

---

### Phase 4 — `Ctrl-G S` and `Edit → Insert Snippet…` 5-row searchable auxiliary card (`snippet-picker-card`)

**Size:** `medium` · **`depends_on: [store-and-session]`** · **Writable fence:**
`gh:bobs-org/bob-mac-capture`.

1. **Extend `Ctrl-G` leader & modal picker routing (`CaptureKeyCommandRouter.swift`,
   `CapturePanelModel.swift`):**
   - Add `snippetPickerVisible: Bool = false` to `CaptureKeyRoutingContext`.
   - Bind `"s": .openSnippetPicker` in `CaptureKeyCommandRouter.editorLeaderBindings`
     and update `CapturePanelModel.editorLeaderStatusHint` to
     `"⌃G · U toggle line case · S insert snippet · esc cancel"`.
   - Add modal `snippetPickerCommand(...)` in `CaptureKeyCommandRouter` (placed
     alongside `templateShelfVisible` / `stashPickerVisible`):
     - `Down` / `Ctrl-N` / `Ctrl-J` → `.nextSnippetPickerRow`
     - `Up` / `Ctrl-P` / `Ctrl-K` → `.previousSnippetPickerRow`
     - `Return` / `Keypad Enter` / `Tab` (unmodified) → `.acceptSnippetPickerRow` (never
       submitting the draft!)
     - `Escape` / `Ctrl-[` → `.dismissSnippetPicker`
     - `Ctrl-S` / `Ctrl-T` / `Cmd-\` / `Shift-Tab` → `.consumeKey`
     - `Ctrl-C` → `.stashDraftAndClose`
     - All printable typing, Backspace, and native field editing → `nil` (owned by the
       card's `CapturePickerFilterField`).
2. **Add `Edit → Insert Snippet…` menu item (`AppDelegate.swift`):**
   - Add separator +
     `NSMenuItem(title: "Insert Snippet…", action: #selector(AppDelegate.insertSnippet(_:)), keyEquivalent: "")`
     in `AppDelegate.makeEditMenu()`.
   - Gate `insertSnippet(_:)` in `validateMenuItem(_:)` so it is enabled only when the
     Capture panel is visible, not submitting, and not blocked by modal prompts.
   - Update `Tests/BobMacCaptureTests/BobMacCaptureTests.swift:5125` for the new Edit
     menu item.
3. **Add `Sources/BobMacCapture/CaptureSnippetPickerView.swift` & wire
   `CapturePanelView.swift`:**
   - Add `CapturePanelFocusTarget.snippetPickerFilter` and
     `snippetPickerFilterFieldAccessibilityIdentifier`.
   - Build `CaptureSnippetPickerView` using `CapturePickerFilterField` +
     `ScrollViewReader` + `LazyVStack` + `CaptureSnippetPickerHeightPolicy`
     (`visibleRowLimit = 5`), matching the `.regularMaterial` + rounded-corner + shadow
     design of `CanceledDraftStashPicker` / `SavedTemplateShelfPicker`:
     - Each row displays canonical trigger (or capitalized variant when query matches
       capitalized), subtle capitalized-variant preview badge when present, single-line
       rendered text / description preview (zero raw `$1`), and field count cue when
       positive stops exist.
     - Fixed compact footer hint: `↩/⇥ insert · ↑↓ move · esc cancel`.
     - Empty filter state shows calm `"No matching snippets"` without collapsing card
       height unexpectedly.
   - Mount `CaptureSnippetPickerView` inside `auxiliaryRegion` (and
     `hasAuxiliaryContent`
     - `auxiliaryHeight` + `isModalCaptureFieldActive`) so opening/filtering the card
       preserves panel height stability and keeps the draft editor's eye line anchored.
4. **Wire insertion & dismissal in `CapturePanelModel.swift` &
   `CapturePanelController.swift`:**
   - Opening (`Ctrl-G S` or `Edit → Insert Snippet…`) saves the editor's current
     `NSRange` anchor, dismisses completion / stash / template shelf if open, sets
     `isSnippetPickerPresented = true`, and focuses `.snippetPickerFilter`.
   - `acceptSnippetPickerRow` (on `Return`, `Tab`, or row click):
     - Dismisses the card, restores focus to the draft editor, and inserts the chosen
       entry's `text` at the saved `NSRange` via `NSTextView` with
       `breakUndoCoalescing()` on both sides (single-step `⌘Z` Undo).
     - Starts or nests `CaptureSnippetSession` (up to depth 8 when invoked inside an
       active field!), sets selection to the first stop (or `exitUTF16`), and **never
       submits the draft**.
   - `dismissSnippetPicker` (on `Escape`, `Ctrl-[`, or `prepareForDismissal`): closes
     the card and restores focus + exact prior selection to the draft editor without
     modifying the draft or clearing an active snippet session.
5. **Update & add tests (`Tests/BobMacCaptureTests/`):**
   - Update `CaptureEditorLeaderTests.swift` for the updated hint string and `Ctrl-G S`
     arm/dispatch/cancel behavior.
   - Add `CaptureSnippetPickerTests.swift` covering `Ctrl-G S`,
     `Edit → Insert Snippet…`, exact → prefix → body ranking, capitalized-variant
     preview & insertion, `Return`/`Tab` insertion without submitting, nested insertion
     inside an active field, single-step Undo, and `Escape` restoring focus and
     untouched draft.
6. **Verify & commit:** Run `just portable-check` and best-effort scratch Mac compile
   (`bundle.sh` + `just typecheck-tests`, delete scratch copy), then finish via
   `/sase_final` and close this phase bead.

**Exit:** `Ctrl-G S` and `Edit → Insert Snippet…` present a smooth 5-row searchable
auxiliary card that inserts snippets with Undo and tabstop support without ever
submitting the draft or shifting the draft's eye line.

---

### Phase 5 — Signposts, Capture docs updates, and precommit `macos-26` CI verification (`signposts-docs-ci`)

**Size:** `medium` · **`depends_on: [snippet-picker-card]`** · **Writable fence:**
`gh:bobs-org/bob-mac-capture`.

1. **Add metadata-only `os_signpost` instrumentation (`Signposts.swift` & call sites):**
   - Add constants in `CaptureSignpost`:
     - `snippetTab: StaticString = "snippet-tab"` (wraps warm direct-`Tab` lookup,
       expansion, and active-stop navigation in `CapturePanelController`).
     - `snippetPaint: StaticString = "snippet-paint"` (wraps post-expansion editor
       selection/pill paint).
     - `snippetPickerOpen: StaticString = "snippet-picker-open"` (wraps `Ctrl-G S` /
       menu picker open through initial ranked rows).
     - `snippetCatalogRefresh: StaticString = "snippet-catalog-refresh"` (wraps
       background `snipstop export` refresh in `SnipstopCatalogStore`).
   - Never emit trigger names, snippet bodies, or captured text in signpost metadata.
   - Add offline tests in `Scripts/test_capture_perf_report.py` proving
     `Scripts/capture-perf-report` parses `snippet-tab`, `snippet-paint`,
     `snippet-picker-open`, `snippet-catalog-refresh`, and `keystroke-to-paint` into
     `count`/`p50_ms`/`p95_ms`/`max_ms` cleanly.
2. **Update Capture docs (strictly synthetic examples only):**
   - `docs/keyboard.md`: update `Editor and completion keys` (`Ctrl-G, U` / `Ctrl-G, S`,
     `Tab` priority chain & prose-safe snippet expansion, `Shift-Tab` active-field
     retreat), add `## Snippet picker keys`, and update `## Editing the draft`
     (including `pomodoro_shift` protection on bare `--` / `--3`, updated `⌃G` footer
     hint, single-step `⌘Z` Undo, `⇥ 1/N` footer capsule, and `Escape` retention).
   - `docs/capture-panel.md`: document Snipstop background snapshot loading, silent `--`
     → `—` fallback when `snipstop` or `snippets.yml` is absent, prose-safe
     semantic-span veto, `⇥ 1/N` pill + VoiceOver, `Escape` session retention, and the
     `Ctrl-G S` auxiliary card.
   - `docs/settings.md`: add `## Snippets` section (and update section order in the
     opening paragraph) documenting executable override, resolved path, metadata-only
     catalog status, and Recheck.
   - `docs/typing-tips.md`: note that Snipstop snippet expansion (`Tab` / `Ctrl-G S`)
     never triggers Shift-sigil typing tips.
   - `docs/diagnostics.md`: document `snippet-tab`, `snippet-paint`,
     `snippet-picker-open`, and `snippet-catalog-refresh` in `## Signposts` and the
     metadata-only `Settings › Snippets` status line.
3. **Run full local & precommit macOS CI verification:**
   - Run `just portable-check`, `just check-scripts`, and `just docs-check`.
   - Run best-effort scratch Mac compile (`rsync` without `.build`/`.git`,
     `./Scripts/bundle.sh --identity "-"`, `just typecheck-tests`, delete scratch copy).
   - Run `./Scripts/macos-ci-check` via `/sase_monitor` (never blocking inline) and
     repair any macOS formatting, compile, XCTest, bundle, launch smoke, or
     install/reinstall failure until `./Scripts/macos-ci-check` exits `0` with all 7
     required `macos-26` steps green.
4. **Verify cleanliness & commit:** Ensure zero untracked scratch artifacts remain,
   re-run `just portable-check` if any fix was made, finish via `/sase_final`, and close
   this phase bead.

**Exit:** All 4 snippet signposts, all 5 docs pages, `just portable-check`,
`just check-scripts`, `just docs-check`, and full 7-step `Scripts/macos-ci-check` pass
cleanly on `gh:bobs-org/bob-mac-capture`.

---

## Land Agent

After all 5 child phases close:

1. **Watch exact-SHA `macos-26` CI on `origin/master` to green:**
   - Open `gh:bobs-org/bob-mac-capture` via `/sase_repo`, capture exact `HEAD` SHA
     (`git rev-parse HEAD`), verify it is pushed on `origin/master`, and monitor the
     exact-SHA `ci.yml` (`macOS 26 SwiftPM`) GitHub Actions run to green via
     `/sase_monitor` (`gh run list` / `gh run watch` for that exact SHA). Never close
     `dev-q.4` while `macos-26` CI is pending or red.
2. **Audit integrity & public hygiene:**
   - Verify `Tests/CaptureCoreTests/Fixtures/golden_vectors.json` SHA-256 equals
     `53274ffaad6297a3373d1986508f5316b9ee18eab893f40da930fc1d6d730d50`.
   - Confirm zero personal trigger names, snippet bodies, or private vault paths appear
     anywhere in the landed `bob-mac-capture` diff (`a9551d7d..HEAD`), and confirm zero
     `sase/memory/` or `chezmoi` edits occurred.
3. **Forward follow-ups to `dev-q.4`:**
   - Review every child phase bead for `PROPOSED FOLLOW-UP:` notes and append each
     warranted entry onto `dev-q.4` via
     `sase bead note dev-q.4 'PROPOSED FOLLOW-UP: ...'` so `dev-q`'s land agent triages
     them (do not create standalone task beads inside this child epic).
4. **Post `ROLLOUT MANIFEST · capture-integration` on `dev-q.4`:**
   ```text
   ROLLOUT MANIFEST · capture-integration
   landed:             gh:bobs-org/bob-mac-capture@<40-char HEAD SHA>
   digests:            golden_vectors=sha256:53274ffaad6297a3, snipstop=021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5
   patch_artifact:     none
   install_steps:      mac: cd ~/projects/github/bobs-org/bob-mac-capture && git pull --ff-only && ./Scripts/install.sh --check-signing && ./Scripts/install.sh --target ~/Applications
   activation_steps:   none (inert until snipstop + ~/.config/snipstop/snippets.yml from rollout-seed exist on mac; silent -- -> — fallback otherwise)
   live_checks:        mac: cd ~/projects/github/bobs-org/bob-mac-capture && Scripts/capture-perf-report --last 1h --format json snippet-tab snippet-paint snippet-picker-open keystroke-to-paint (warm Tab <= 16 ms, keystroke-to-paint p95 <= 50 ms & <= 20% baseline delta, picker open <= 100 ms); verify binary-aside -- -> — fallback
   rollback:           mac: cd ~/projects/github/bobs-org/bob-mac-capture && git checkout a9551d7d && ./Scripts/install.sh --target ~/Applications
   ```
5. **Close this child epic and `dev-q.4`:**
   - Run `sase bead epic-symbols dev-q.4` (confirm zero leftovers), close this child
     epic bead, and close `dev-q.4` with a concise verification note citing the landed
     `bob-mac-capture` SHA and green `macos-26` CI run URL.
   - **Never close `dev-q`** (the parent umbrella epic).

---

## Sources

- Umbrella epic plan: `plan:202612/snipstop_migration_umbrella.md` (bead `dev-q`, phase
  `dev-q.4`, prerequisite `dev-q.1` `CONTRACT MANIFEST`).
- Lead umbrella research snapshot: `file:explicit:2304522beb0cd42f06dc0e57`.
- Frozen `bbugyi200/snipstop` (`021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5`):
  `fixtures/golden_vectors.json`,
  `crates/snipstop-core/src/{export,session,config,lookup}.rs`,
  `crates/snipstop-core/tests/golden_vectors.rs`,
  `crates/snipstop/src/{app,commands}.rs`.
- Live `bobs-org/bob-mac-capture` (`a9551d7d`): `AGENTS.md`, `Package.swift`,
  `justfile`, `.github/workflows/ci.yml`,
  `Scripts/{macos-ci-check,typecheck-tests.sh,docs-check.sh,capture-perf-report,test_capture_perf_report.py}`,
  `Sources/CaptureCore/{BobExecutableResolver,BobProcessClient,CaptureModels,CompletionRowContent,CaptureCloseTaskCommaProvenance}.swift`,
  `Sources/BobMacCapture/{AppDelegate,AppSettings,BobVersionStore,CaptureDraftUndoManager,CaptureEditorState,CaptureEditorTextConfiguration,CaptureKeyCommandRouter,CapturePanelController,CapturePanelModel,CapturePanelView,CapturePanelWindowSizer,CapturePickerFilterField,CaptureSnippetResolver,SavedTemplateShelf,SettingsView,Signposts,VaultTargetWatcher}.swift`,
  `Tests/BobMacCaptureTests/{BobMacCaptureTests,CaptureEditorLeaderTests}.swift`,
  `Tests/CaptureCoreTests/GapNoteOfferVectorTests.swift`, and
  `docs/{keyboard,capture-panel,settings,typing-tips,diagnostics}.md`.
