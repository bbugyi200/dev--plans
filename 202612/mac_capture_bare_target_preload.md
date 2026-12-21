---
tier: tale
size: medium
title: Make Shift-Command-E preload a bare resolved target, then land epic dev-z.5.1
goal:
  "Shift-Command-E preloads a resolved @route+id target's existing sase block even when
  the draft has no %sase: tail, its hint shows exactly when it acts, a multi-item draft
  never rewrites another item's payload, and epic dev-z.5.1 and its parent phase dev-z.5
  are closed with a posted rollout manifest."
proposed_by: bbugyi200.athena.dev-z.5.1.land
proposed_with: claude/opus
bead: dev-z.5.1
status: done
---

- **PARENT:**
  [202612/mac_capture_sase_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)
- **BEAD:**
  [dev-z.5.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-z/dev-z.5.1.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-z.5.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.land.md)
- **COMMITS:**
  - [e706c64](https://github.com/bobs-org/bob-mac-capture/commit/e706c6413f9e9c1cabb1fed6b949bbc435b8cce8)
    — fix(capture): preload a bare target's sase block with Shift-Command-E

# Make Shift-Command-E preload a bare resolved target, then land epic dev-z.5.1

This tale was written by the land agent of epic `dev-z.5.1` ("Author and edit task sase
blocks from Bob Mac Capture", plan `plan:202612/mac_capture_sase_blocks.md`). It
finishes the one defect the epic left behind, then performs the epic's closeout. Nothing
resumes this landing after you, so **you must finish the closeout (Part 3) in this same
turn**.

## What the land agent already verified

- All seven phase beads `dev-z.5.1.1` … `dev-z.5.1.7` are closed. The epic's commits are
  `44d257aa..28d9bff1` on `gh:bobs-org/bob-mac-capture` `master`, and the exact-SHA
  macOS CI run for `28d9bff1` is green:
  https://github.com/bobs-org/bob-mac-capture/actions/runs/50778900854 . Intermediate
  red pushes (`daf91500`, `f6667a75`, `76ff8763` … `d26f88a8`) were a fake LSP server
  crash that `297b5834` and `dc588c7c` fixed.
- The audit found no private paths or names in the diff, no edits outside
  bob-mac-capture, no `sase/memory/` changes, and no `--epic-symbol` entries for
  `dev-z.5.1` or `dev-z.5`.
- Integration is a no-op. No non-epic commits landed on bob-mac-capture or dev main.
  bob-cli has no capture-contract drift after `3cdda7cd`, and sase-core has no
  `crates/sase_macro_lsp` changes.
- The land agent already triaged every child follow-up and recorded the outcomes in a
  `LAND TRIAGE` note on `dev-z.5.1`: it created `dev-1b`, added a +1 to `dev-x`, and
  declined the rest with reasons. Do not re-triage them.
- The epic DECISIONS are final: `lsp_project_context = preview_backfill` and
  `preload_key = shift_cmd_e` (Shift-Command-E preloads; Command-E keeps opening Event
  notes from every draft).

## Part 1 — Fix the bare-target preload (epic-caused defect)

Open `gh:bobs-org/bob-mac-capture` with `/sase_repo` and read its `AGENTS.md`. Edit only
that checkout. Follow the epic's rules: thin client (no Swift parsing of capture or sase
grammar), CaptureCore Foundation-only, `.swift-format` style (4 spaces, 100 columns),
format only the lines you change, synthetic examples only (`@work+preview`, `+demo`,
`#plan`), never install, and bounded async tests.

**Defect.** For a bare resolved target such as `@work+preview` (fixtures
`Tests/Fixtures/sase-block/parse-present.json` + `preview-present.json`), the settled
preview reports `existing_sase_block.state == "present"`. `SasePreload.preloadHint`
(`Sources/CaptureCore/SasePreload.swift`) therefore shows `⇧⌘E Edit sase block`. But
`SasePreload.preloadEdit` requires `payloadForTarget(...)` to return a `%sase:` tail
payload. The bare draft has no payload, so the edit is nil and
`CapturePanelController`'s `.preloadSaseBlock` case beeps. `docs/sase-recipes.md` step 2
works around it by telling users to append ` %sase:` first. The epic plan promised that
the shortcut preloads the target and that a fence replaces "any empty tail", which means
a tail is optional.

**Second defect in the same helper.** `payloadForTarget` returns `payloads.first`
whenever there is at most one payload. In a multi-item draft where another item owns the
only payload and the target item has none, the preload would rewrite the wrong item's
tail. Whenever `parse.items` is non-empty, match the target item's ordinal (`index`) to
`SasePayload.itemIndex`, and return nil when that item has no payload.

**Fix in `SasePreload`:**

1. When the target item has no payload, `preloadEdit` inserts the recipe on the target's
   header line:
   - Find the header line from Bob's own offsets only. For a single-item draft
     (`parse.items` empty), use the line containing the start of the parse's first span.
     For a multi-item draft, use the line containing the matched item's `range.start`.
     Map UTF-8 bytes to UTF-16 with the existing `utf16Range(in:byteRange:)`
     (`Sources/CaptureCore/CaptureTextRanges.swift`). Then use
     `NSString.getLineStart(_:end:contentsEnd:for:)` to get the header line's contents
     end, which keeps CRLF intact.
   - **Single-line recipe:** insert ` %sase: <text>` at that contents end. Omit the
     leading space when the preceding character is already a space or tab. The caret
     lands at the end of the inserted text, so `@work+preview` becomes
     `@work+preview %sase: +demo #plan`.
   - **Multi-line recipe:** insert `"\n```sase\n" + text + "\n```"` at the contents end.
     This makes a child fence directly below the header and above any existing child
     lines, using the same `\n` and no-prefix conventions as the existing
     `tailReplacement`. The caret lands at the end of the payload, before `\n```"`,
     matching `testMultiLinePreloadBecomesChildFence`.
   - `%o:agent` and everything else on the header stay in place.
   - The result is one `SaseDraftEdit`, so it stays one undoable edit through the
     existing `applySaseDraftEdit` path.
2. Keep the existing behavior when the target has a tail: an empty or non-empty tail
   still goes through `tailReplacement`. When the target already has a fence payload,
   keep returning nil.
3. **Make the hint truthful.** `preloadHint` must return the hint exactly when
   `preloadEdit` would return an edit, for example by deriving it from
   `preloadEdit(...) != nil`. Check every other caller of `isPreloadAvailable` (for
   example the Tab path `saseEmptyTailPreloadEdit` in
   `Sources/BobMacCapture/CapturePanelModel.swift`) and keep its semantics unchanged.
   Tab outside payloads must stay unchanged.

**Tests.**

- `Tests/CaptureCoreTests/SasePreloadTests.swift` (portable):
  - Bare single-line preload on `parse-present` + `preview-present`, checking the
    result, the caret at the end, and that the hint equals `⇧⌘E Edit sase block`.
  - Bare multi-line preload using `previewPresent(text: "+demo #plan\\nsecond line")` on
    `parse-present`. Expect `"@work+preview\n```sase\n+demo #plan\nsecond line\n```"`
    with the caret before the closing fence.
  - The invariant `(preloadHint != nil) == (preloadEdit != nil)` for every
    `parse-*.json` fixture paired with `preview-present.json`.
  - A multi-item case where the target item has no payload and another item does. Use a
    synthetic decoded parse if no fixture fits, and do not regenerate fixtures. The
    preload must touch only the target's header line, or return nil with no hint.
- A hosted test under `Tests/BobMacCaptureTests/`, modeled on the existing fake-bob
  hosted tests in `SaseLspStoreTests.swift`:
  - Type `@work+preview` (fake-bob stem `present`) and wait for the settled preview with
    a bounded timeout.
  - Assert that `model.sasePreloadEdit()` is non-nil and that applying it yields
    `@work+preview %sase: +demo #plan`.
  - If a hosted path already drives `.preloadSaseBlock` through the controller, prefer
    that path.

**Docs** (keep every page within its word budget; `capture-panel.md` is at about
5,878/6,000):

- `docs/sase-recipes.md` step 2: Shift-Command-E preloads straight from the bare target.
  Tab at an empty `%sase:` tail still preloads too.
- Fix any similar "append `%sase:` first" claim in `docs/keyboard.md` (the
  Shift-Command-E row), `docs/capture-previews.md` (the `⇧⌘E Edit sase block`
  paragraph), and `docs/capture-panel.md`.

**Lane cost.** No keystroke lane changes. The edit runs only on Shift-Command-E. The
hint is computed when the settled preview card renders, using in-memory string
arithmetic and no process or RPC. State this in your bead note. No new bench is
required.

## Part 2 — Verify (all before the commit; never wait on your own push)

1. `just portable-check` on athena. All tests must pass, and the skip count should not
   grow.
2. Best-effort scratch Mac typecheck. Rsync the checkout to a scratch directory on `mac`
   without `.build`/`.git`, run `./Scripts/bundle.sh --identity "-"` and
   `just typecheck-tests`, then delete the copy. If the Mac is offline, record the
   typecheck as unverified (CI below is still required).
3. `just docs-test` and `just docs-check`.
4. `Scripts/macos-ci-check` from the checkout. It runs the full macOS workflow (Build,
   Test, Bundle, signature, smoke, install) on a snapshot of your exact tree and takes
   roughly 25–40 minutes. Run it in the foreground with an explicit timeout of at least
   90 minutes; if the tool timeout kills it, rerun with a larger one. It must pass.
   - Record its run URL and snapshot tree ID.
   - Confirm that `git write-tree` of the tree you hand to the host commit equals the
     tested snapshot tree.
   - This precommit run on the identical tree is the CI evidence for closing. The host
     commits and pushes after your turn ends, so do not stage a monitor or continuation
     that waits for the exact-SHA push run before closing.

## Part 3 — Close out epic `dev-z.5.1` and its parent phase `dev-z.5` (this turn)

Do every step below in this turn, after Part 2 passes and before `/sase_final`. Never
use `--force` to make a close succeed, and never close the legend `dev-z` or `dev-z.6`.

1. Record the fix verification:

   ```bash
   sase bead note dev-z.5.1 "BARE-TARGET PRELOAD FIX: <what changed>; portable-check <counts>; Mac typecheck <result>; docs-check <result>; macos-ci-check <run URL> on tree <id> == commit tree; lane cost: none (key command + render-time hint only)."
   ```

2. Post the rollout manifest on the parent phase. Use
   `sase bead note dev-z.5 "ROLLOUT MANIFEST · mac-capture-sase …"` and include:
   - **Landed state:** bob-mac-capture `master` = `28d9bff1` plus this tale's commit,
     whose tree passed `Scripts/macos-ci-check` `<run URL>`. `28d9bff1` itself passed
     exact-SHA CI `50778900854`.
   - **Requires:** `bob` reporting capture grammar 52 or later (bob 0.10.0+110 or
     later). Also `sase` whose `sase lsp` serves `sase-block://…&bob_block=1` virtual
     documents (verified with 0.46.13).
   - **Bryan's human-only install steps:** in his own checkout, run
     `git pull --ff-only`, `./Scripts/install.sh --check-signing`, then
     `./Scripts/install.sh --target ~/Applications`.
   - **Live checks** (tracked by `dev-x`): exercise plain drafts, recipe typing,
     completion, snippets and preview, then run
     `Scripts/capture-perf-report --last 1h --format json --sase apply-parse-ui preview-settled snippet-tab snippet-paint`.
     Compare keystroke-to-paint and the sase-lsp intervals with the headless numbers in
     `dev-z.5.1.7` notes 5–6.
   - **Rollback:** reinstall from `44d257aa`.
3. Run `sase bead epic-symbols dev-z.5.1`. The land agent found none. If any entry
   appears, resolve it: wire it up, privatize it, add a non-test pragma, or delete it.
4. Close the epic:

   ```bash
   sase bead close dev-z.5.1 --note "<verification>"
   ```

   The note must cover:
   - all seven phases audited against source and commits by the land agent, with
     follow-ups triaged in its LAND TRIAGE note;
   - integration found nothing to change;
   - the bare-target fix and its checks;
   - the CI URLs (`50778900854` for `28d9bff1`, plus your `macos-ci-check` run);
   - the latency summary from `dev-z.5.1.7` notes 5–7: no persistent Capture regression
     over 20%, zero SASE work on plain drafts, previews under 150 ms, and the Bob budget
     misses reproducing on base.

5. Run `just symvision` if the dev repo has a Justfile with that recipe. dev main
   currently has no Justfile, so record "symvision not available" in your final report.
6. Set `status: done` in the frontmatter of the epic's plan file. Use the PLAN path that
   `sase bead read dev-z.5.1 -r "<why>"` shows; it is plans sidecar file
   `202612/mac_capture_sase_blocks.md`. Change only that field (it is currently
   `status: wip`).
7. Handle the parent phase `dev-z.5`:
   - Its parent link is a **phase** bead of legend `dev-z`. Verify that the epic
     delivered what that phase asked for:
     - grammar-52 gate;
     - lazy resident sase lsp over `sase_block_payload` spans;
     - existing-block preload by Shift-Command-E and by Tab on an empty tail. The child
       decision `preload_key = shift_cmd_e` supersedes the phase text's "Cmd+E".
     - Shift-Return fence promotion;
     - BlockDiffCard Zone 3 preview;
     - sase-scope Snipstop expansion;
     - benchmarks against the capture budgets;
     - macOS CI.
   - Run `sase bead epic-symbols dev-z.5` and resolve any entries.
   - Then close only that phase:

     ```bash
     sase bead close dev-z.5 --note "<landed SHA/tree, CI URLs, latency summary, rollout manifest posted>"
     ```

   - Leave `dev-z` and `dev-z.6` to their own agents.

8. Finish through `/sase_final`, committing the bob-mac-capture checkout and the plans
   sidecar edit.
