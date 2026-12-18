---
tier: tale
size: medium
title: Fix Bob Mac Capture Snipstop direct-Tab defects and land dev-q.4.1 / dev-q.4
goal:
  Fix four direct-Tab snippet defects discovered during dev-q.4.1 land verification in
  gh:bobs-org/bob-mac-capture, verify green portable/docs/macos-26 precommit CI, post
  ROLLOUT MANIFEST on dev-q.4, and close dev-q.4.1 and dev-q.4.
proposed_by: bbugyi200.athena.dev-q.4.1.land
proposed_with: agy/gemini-4-neon-xhigh
bead: dev-q.4.1
status: done
---

- **PARENT:**
  [202612/bob_mac_capture_snipstop.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_mac_capture_snipstop.md)
- **BEAD:**
  [dev-q.4.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-q/dev-q.4.1.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-q.4.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.1.land.md)
- **COMMITS:**
  - [ec94f7f](https://github.com/bobs-org/bob-mac-capture/commit/ec94f7f13033226acc3b8a4262c34c90798bf888)
    — fix(snippets): repair nested direct-Tab, prose boundary, shadow fallback, and
    selection sync

# Fix Bob Mac Capture Snipstop Direct-Tab Defects and Land `dev-q.4.1` / `dev-q.4`

Land verification of epic `dev-q.4.1` (`plan:202612/bob_mac_capture_snipstop.md`, parent
phase `dev-q.4` of umbrella epic `dev-q`) confirmed that all five child phases closed
cleanly at `gh:bobs-org/bob-mac-capture@560fb4f184126dc96d8af3d956d109b84ac0e291` with
green `macos-26` CI, `just portable-check`, `just check-scripts`, `just docs-check`,
clean post-start integration, clean public hygiene, and both child `PROPOSED FOLLOW-UP:`
entries already resolved and declined on `dev-q.4.1`.

However, source inspection uncovered four real direct-`Tab` bugs (plus two compiler/lint
warnings) introduced by `dev-q.4.1.1`–`dev-q.4.1.3`. This tale fixes those defects in
`gh:bobs-org/bob-mac-capture`, proves the updated working tree on `macos-26` CI before
closing, publishes `ROLLOUT MANIFEST · capture-integration` on `dev-q.4`, and closes
`dev-q.4.1` and `dev-q.4`.

## Inherited Guardrails

- **Writable fence:** Edit ONLY `gh:bobs-org/bob-mac-capture` (opened via `/sase_repo`;
  read its `AGENTS.md` before editing) plus setting `status: done` in the epic plan file
  during closeout. Never edit `snipstop`, `chezmoi`, `sase*`, or any `sase/memory/`
  file.
- **Build Track lands inert:** Never run `just install`, never touch Bryan's live Mac
  checkout, and never install global binaries.
- **Public hygiene:** Use strictly synthetic triggers and bodies (`demo`, `outer`,
  `child`, `foo--`, `barfoo--`, `--`, `[$1]($2)`) in all code, tests, commits, and bead
  notes.
- **Formatting & Foundation boundaries:** `Sources/CaptureCore/` imports ONLY
  `Foundation`. Format only changed/added lines to `.swift-format` (4-space indent,
  100-column limit); never re-indent unrelated lines.
- **Async test safety & non-blocking CI:** Every async XCTest must use a bounded
  timeout. Run `./Scripts/macos-ci-check` via `/sase_monitor` (never blocking inline).
- **Same-turn closeout rule:** Never wait for or order closeout after this turn's own
  final commit, push, or post-commit `master` CI run. `./Scripts/macos-ci-check`
  verifies the exact uncommitted working tree on `macos-26` before closeout.

## Fixes in `gh:bobs-org/bob-mac-capture`

Open `gh:bobs-org/bob-mac-capture` via `/sase_repo` and read its `AGENTS.md`. Verify
`HEAD` is at or descends from `560fb4f184126dc96d8af3d956d109b84ac0e291`.

### 1. Fix nested direct-`Tab` expansion inside bare `$1` stops and out-of-session triggers

- **Files:** `Sources/BobMacCapture/CapturePanelModel.swift`,
  `Sources/BobMacCapture/CapturePanelController.swift`.
- **Root cause:** `CapturePanelModel.canExpandSnippet(replacing:)` enforces
  `range.location >= stop.offset && NSMaxRange(range) <= stop.offset + stop.length`
  while `snippetSession.isActive`. For any bare `$1` stop (empty default,
  `stop.length == 0`, such as `"[$1]($2)"`), typing inside `$1` moves `stop`
  sticky-right to `(caret, 0)`. Since every trigger has `range.length >= 1`,
  `canExpandSnippet` is mathematically false for every non-empty trigger, blocking all
  nested direct-`Tab` expansions (including `wait--` → `wait—`) inside bare `$1` fields.
  It also blocks expanding a trigger typed after moving the caret outside the active
  session, causing `Tab` to jump back into the old session.
- **Change:** Delete `canExpandSnippet(replacing:)` from `CapturePanelModel.swift` and
  remove the `model.canExpandSnippet(replacing: edit.replacementRange)` guard from
  `CapturePanelController.applySnippetExpansion`. `CaptureSnippetSession.expandRich`
  already owns containment-based nesting inside `sessions.last`, keeping the outer
  session intact when `planned.isEmpty` (e.g. `--` → `—`), replacing the session when
  expanding outside `sessions.last`, and dropping the outermost session on
  `maxSessionDepth = 8` overflow (matching `snipstop-core/src/session.rs` and
  `acceptSnippetPickerEntry`).

### 2. Fix single `[` word left boundary in `CaptureSnippetProseGuard`

- **File:** `Sources/CaptureCore/CaptureSnippetProseGuard.swift`.
- **Root cause:** In `wordLeftBoundaryAllows(_:prefix:)`, `prefix` is
  `ns.substring(to: triggerRange.location)`, so `prefix.unicodeScalars.last` IS `scalar`
  (`"["`). Thus `if scalar == "[" { return prefix.unicodeScalars.last != "[" }` always
  evaluates to `false`, rejecting single `[` (`"[demo"`, `"foo [demo]"`) in violation of
  the prose-safe boundary spec (`(`, `"`, `'`, `—`, `–`, or single `[` not part of
  `[[`).
- **Change:** Check `return prefix.unicodeScalars.dropLast().last != "["` so single `[`
  is allowed while `[[` remains rejected.

### 3. Stop unmatched longer word triggers from shadowing shorter suffix triggers

- **File:** `Sources/CaptureCore/CaptureSnippetResolver.swift`.
- **Root cause:** In `resolve(in:selectedRange:snapshot:parse:)`, the longest-first loop
  checks `entry.directTab` and `CaptureSnippetProseGuard.allows(...)`, returning `nil`
  immediately when either fails. If a catalog contains a longer word trigger ending in
  `--` (e.g. `foo--`) alongside suffix `--`, typing `"barfoo--"` matches `foo--`, fails
  the word left-boundary guard, and aborts without checking `--`.
- **Change:** Evaluate `CaptureSnippetProseGuard.allows(...)` before `entry.directTab`.
  If `CaptureSnippetProseGuard.allows` returns `false`, `continue` to shorter candidate
  lengths so suffix triggers like `--` still resolve. If `ProseGuard` allows the match
  and `!entry.directTab`, return `nil` so an allowlist-disabled word trigger is not
  hijacked by a shorter suffix.

### 4. Sync `editorSelection` without reconstructing `plainDraft` on direct-`Tab` snippet actions

- **Files:** `Sources/BobMacCapture/CapturePanelModel.swift`,
  `Sources/BobMacCapture/CapturePanelController.swift`.
- **Root cause:** `CapturePanelController.applySnippetExpansion` unconditionally runs
  `model.attributedDraft = AttributedString(textView.string)` after
  `textView.setSelectedRange(edit.resultingSelection)`. That bumps
  `editor.plainDraftReconstructionCount`, clears highlight attributes, and can cause
  SwiftUI's `TextEditor` binding to overwrite `textView.selectedRange()` with stale
  `editor.editorSelection`. `applySnippetAdvance` and `applySnippetRetreat` also leave
  `editor.editorSelection` out of sync with `textView.selectedRange()`.
- **Change:**
  - Add an internal `syncEditorSelection(utf16Range:in:)` helper on `CapturePanelModel`
    delegating to `restoreSelection(utf16Range:in:suppressEditorCallbacks: true)`.
  - In `CapturePanelController.applySnippetExpansion`, replace
    `model.attributedDraft = AttributedString(textView.string)` with
    `model.adoptEditorPlainTextIfChanged(textView.string)` followed by
    `model.syncEditorSelection(utf16Range: edit.resultingSelection, in: textView.string)`.
  - In `CapturePanelController.applySnippetAdvance` and `applySnippetRetreat`, call
    `model.syncEditorSelection(utf16Range: selection, in: textView.string)` after
    `textView.setSelectedRange(selection)`.

### 5. Clean up compiler & swift-format warnings on epic snippet files

- **Files:** `Sources/CaptureCore/SnipstopProcessClient.swift`,
  `Tests/BobMacCaptureTests/CaptureSnippetPickerTests.swift`,
  `Sources/BobMacCapture/CapturePanelController.swift`.
- **Change:**
  - Silence the two unused-result warnings in `SnipstopProcessClient.swift` lines
    100–101 with `_ = FileManager.default.createFile(...)`.
  - Fix the single `[AddLines]` swift-format warning in
    `Tests/BobMacCaptureTests/CaptureSnippetPickerTests.swift` around line 319.
  - Fix the 4-space indentation quirk on `snippetSessionActive:` / `typeExpansionArmed:`
    in `CapturePanelController.swift` around line 4177.

### 6. Add targeted regression tests

- **`Tests/CaptureCoreTests/CaptureSnippetProseGuardTests.swift`:**
  - Assert `"[demo"` and `"foo [demo]"` are allowed for word trigger `demo`.
  - Assert `"[[demo"` and `"[[My demo]]"` remain vetoed.
- **`Tests/CaptureCoreTests/CaptureSnippetResolverTests.swift`:**
  - With both word trigger `foo--` (`directTab: true`) and suffix trigger `--`
    (`directTab: true`), assert `"barfoo--"` resolves `--` → `—` instead of returning
    `nil`.
  - With word trigger `foo--` (`directTab: false`) and suffix trigger `--`
    (`directTab: true`), assert `"foo--"` returns `nil` (honoring `directTab: false`)
    while `"barfoo--"` still resolves `--` → `—`.
- **`Tests/BobMacCaptureTests/CaptureSnippetSessionIntegrationTests.swift`:**
  - Test nested direct-`Tab` expansion inside a bare `$1` stop (`"[$1]($2)"`, empty
    default):
    1. Typing `"demo"` inside `$1` and pressing `Tab` nests `"child"`
       (`sessions.count == 2`) and subsequent `Tab` advances into `$2` (`()`).
    2. Typing `"wait--"` inside `$1` and pressing `Tab` expands `--` → `—` while keeping
       the outer `"[$1]($2)"` session active and advancing into `$2` on the next `Tab`.
  - Test out-of-session direct-`Tab` expansion while a session is active replaces the
    session cleanly instead of jumping back into the prior session.
  - Test direct-`Tab` depth-8 overflow drops the outermost session cleanly
    (`sessions.count == CaptureSnippetSession.maxSessionDepth`).
  - Test direct-`Tab` expand/advance/retreat does not increment
    `model.editor.plainDraftReconstructionCount` and keeps `model.editorSelection`
    synced with `textView.selectedRange()`.

## Verification

Run all checks in `gh:bobs-org/bob-mac-capture` after edits:

1. `just portable-check` — must pass with 0 failures and 0 new warnings on edited files.
2. `just check-scripts` — must pass.
3. `just docs-check` — confirm still green (no doc edits required unless a check flags
   anything).
4. Best-effort scratch Mac compile (`bob-mac-capture/AGENTS.md`): rsync without
   `.build`/`.git` to a disposable temp dir on Mac, run
   `./Scripts/bundle.sh --identity "-"` and `./Scripts/typecheck-tests.sh`, then delete
   the scratch copy. (If Mac is offline, note it; `Scripts/macos-ci-check` below is
   still mandatory.)
5. Run `./Scripts/macos-ci-check` via `/sase_monitor` (never blocking inline) and
   confirm exit `0` with all 7 required `macOS 26 SwiftPM` steps green
   (`Lint Swift formatting`, `Build`, `Test`, `Bundle`, `Verify plist and signature`,
   `Launch smoke test`, `Install and reinstall`). Record the green GitHub Actions run
   URL from its output.
6. Verify integrity & hygiene on the clean working tree:
   - `sha256sum Tests/CaptureCoreTests/Fixtures/golden_vectors.json` equals
     `53274ffaad6297a3373d1986508f5316b9ee18eab893f40da930fc1d6d730d50`.
   - Zero personal trigger names, snippet bodies, or private vault paths in the diff
     `a9551d7d..HEAD` + working tree.
   - Capture the exact verified tree SHA and modified blob SHAs using a disposable
     temporary git index (without modifying the repo's real index or committing
     manually):
     ```bash
     tmp_idx=$(mktemp)
     cp .git/index "$tmp_idx"
     GIT_INDEX_FILE="$tmp_idx" git add -A
     TREE_SHA=$(GIT_INDEX_FILE="$tmp_idx" git write-tree)
     rm -f "$tmp_idx"
     ```

## Closeout (`dev-q.4.1` and parent phase `dev-q.4`)

Execute this closeout in the same turn **immediately after** `./Scripts/macos-ci-check`
returns green (do NOT wait for this turn's own commit, push, or post-commit `master`
CI):

1. **Confirm zero `--epic-symbol` leftovers:**
   - Run `sase bead epic-symbols dev-q.4.1` and `sase bead epic-symbols dev-q.4`.
   - If any entries appear, resolve or re-key them before closing; confirm zero remain.
2. **Post `ROLLOUT MANIFEST · capture-integration` on `dev-q.4`:** Use
   `sase bead note dev-q.4 "..."` with the verified tree SHA, green precommit CI URL,
   and exact contract digests (replacing `<TREE_SHA>`, `<BLOB_SHAS>`, and `<CI_RUN_URL>`
   with the observed values):
   ```text
   ROLLOUT MANIFEST · capture-integration
   landed:             gh:bobs-org/bob-mac-capture@560fb4f184126dc96d8af3d956d109b84ac0e291 + same-turn direct-Tab repair commit (tested tree=<TREE_SHA>; modified blobs=<BLOB_SHAS>; host finalizer commits after turn end; precommit macos-26 CI green: <CI_RUN_URL>)
   digests:            golden_vectors=sha256:53274ffaad6297a3, snipstop=021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5, tested_tree=<TREE_SHA>
   patch_artifact:     none
   install_steps:      mac: cd ~/projects/github/bobs-org/bob-mac-capture && git pull --ff-only && verify `git log --format='%H %T' 560fb4f1..origin/master` contains tree <TREE_SHA> (and confirm master CI green for that SHA) && ./Scripts/install.sh --check-signing && ./Scripts/install.sh --target ~/Applications
   activation_steps:   none (inert until snipstop + ~/.config/snipstop/snippets.yml from rollout-seed exist on mac; silent -- -> — fallback otherwise)
   live_checks:        mac: cd ~/projects/github/bobs-org/bob-mac-capture && Scripts/capture-perf-report --last 1h --format json snippet-tab snippet-paint snippet-picker-open keystroke-to-paint (warm Tab <= 16 ms, keystroke-to-paint p95 <= 50 ms & <= 20% baseline delta, picker open <= 100 ms); verify binary-aside -- -> — fallback
   rollback:           mac: cd ~/projects/github/bobs-org/bob-mac-capture && git checkout a9551d7d && ./Scripts/install.sh --target ~/Applications
   ```
3. **Close `dev-q.4.1` normally (never use `--force`):**
   - Run
     `sase bead close dev-q.4.1 --note "<concise summary of the 4 direct-Tab fixes, regression tests, green portable/scripts/docs/macos-26 precommit CI run URL, tested tree SHA, golden_vectors digest, public hygiene, and follow-up triage (both child proposals declined as already resolved)>"`.
   - Run `just symvision` if a Justfile with a `symvision` recipe is present (skip
     cleanly if absent in `+dev`).
   - Run `sase bead read dev-q.4.1 -r "Need epic plan file path"` and set `status: done`
     in the frontmatter of the linked epic plan file
     (`202612/bob_mac_capture_snipstop.md`).
4. **Close parent phase `dev-q.4` normally (never close umbrella epic `dev-q`):**
   - Run `sase bead read dev-q.4 -r "Verify parent phase completion before closing"`.
   - Confirm `dev-q.4.1` is closed `done` and `ROLLOUT MANIFEST · capture-integration`
     is recorded on `dev-q.4`.
   - Close ONLY `dev-q.4` normally with
     `sase bead close dev-q.4 --note "<verified capture-integration complete via dev-q.4.1; base 560fb4f1 + same-turn direct-Tab repair tree <TREE_SHA>; precommit macos-26 CI green <CI_RUN_URL>; ROLLOUT MANIFEST recorded>"`.
   - **Do NOT close `dev-q`** — leave the containing umbrella epic to its
     already-waiting land agent.
5. **Finish via `/sase_final`:**
   - Run `sase final context -f json` and submit `commit` decisions for every dirty
     repository obligation (including `gh:bobs-org/bob-mac-capture` with a Conventional
     Commit message describing the 4 direct-Tab fixes and tests, and the plans/primary
     repo if dirty from setting `status: done`). Follow `sase final context` for
     `bead_action`.
