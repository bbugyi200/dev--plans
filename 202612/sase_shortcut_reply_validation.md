---
tier: tale
title: Reject invalid SASE shortcut replies and finish the Mac Capture landing
goal:
  Mac Capture preserves the draft on failed or inconsistent replies and accepts all
  three valid edits. Verify and close both epics and the sponsoring task.
size: medium
proposed_by: bbugyi200.athena.dev-1e.1.3.land
proposed_with: codex/gpt-6.3-astra
bead: dev-1e.1.3
status: done
---

- **PARENT:**
  [202612/capture_shortcut_repairs.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/capture_shortcut_repairs.md)
- **BEAD:**
  [dev-1e.1.3](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1e/dev-1e.1.3.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-1e.1.3.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.3.land.md)
- **COMMITS:**
  - [e1c7016](https://github.com/bobs-org/bob-mac-capture/commit/e1c7016717d5f001cf8d1049b7e8c57a79f68fc8)
    — fix(capture): reject an inconsistent SASE shortcut reply before editing

# Reject invalid SASE shortcut replies and finish the Mac Capture landing

Finish `dev-1e.1.3`, its parent plan `dev-1e.1` and sponsor `dev-1e`. This tale has one
coder and no later lander. Keep the working shortcut and menu. Bob `f79ac433` fixed the
caret, route policies and target proof. Mac `7381c60f` on MACHINE `a78a96f8` fixed
middle-of-draft editing, undo, and the LSP reopen race. Its exact macOS run 51018535496
passed on attempt 2. I verified the 24 captured replies, the hosted tests and the CLI
shortcut tests through Bob `70f7281d` and Mac `64eb0e17`. Read the landing notes on both
epics and recheck later drift.

Work from +dev. Use `/sase_repo` for `bob-cli`, `gh:bobs-org/bob-mac-capture` and
`plans`. Follow their AGENTS.md files. Use `/sase_memory_read` for `sase_beads.md`,
`sase_artifacts.md`, `public_research_links.md`, `tailnet.md`, and Bob's `docs.md` and
governing decisions. Use only synthetic drafts and isolated config, cache, clock and
vault fixtures. Never write the personal vault, submit a live capture, launch a recipe
or replace the installed app.

The governing records are `decisions:mac-capture-is-a-thin-client`,
`decisions:capture-edits-sase-blocks`, `decisions:task-owned-sase-blocks`,
`decisions:capture-task-directives-are-line-owned`,
`decisions:notebook-routes-write-notes`, `decisions:capture-tags-existing-tasks`,
`decisions:task-tags-expand-unique-matches`, `decisions:machine-owns-agent-request`,
`decisions:capture-type-expansion-types-the-lead`,
`decisions:type-accelerators-claim-one-letter`,
`decisions:capture-keystrokes-have-latency-budgets` and
`decisions:bob-cli-releases-ride-a-daily-train`. Keep schema 1 and the current grammar.
Leave the parser, writer, dispatch, language server, plugins, release versions and
changelog alone.

## 1. Validate the edit before touching the editor

On Mac `64eb0e17` I ran the Swift decoder, `coveringEdit` and
`Sources/CaptureCore/SaseDirectiveExpansion.swift` against
`Tests/Fixtures/sase-shortcut/one-rewrite-space.json`. The input is
`Fix @work:demo %o:agent %sa▌ ` followed by LF and `- detail`. The caret at byte 27 is
shown only for clarity. Reproduce in `Tests/CaptureCoreTests/SaseShortcutTests.swift`
using copies of the genuine fixture. Keep the recorded originals intact.

- Change just `ok` to false. The initializer still accepts it. The process client checks
  exit status and schema but this decoded failure reaches the shortcut on exit 0.
- Leave cursor 31 and the same insertion range, change the replacement to `"se: "` and
  rebuild the reply text with two spaces. It passes the byte reconstruction and inserts
  a duplicate separator.
- Decode `Int.min` as cursor. The current `cursor - end` overflows before the panel can
  reject the cursor. I confirmed the overflow using Swift's
  `subtractingReportingOverflow`. Include negative, extreme and out-of-range cursor
  tests. Guard the trigger offset before subtracting three as well.

Require a successful response, the live trigger, matching input bytes, one insertion and
a byte-exact reconstruction. Compare validated offsets directly. For the following cases
keep all bytes after the original caret untouched.

| Existing separator before LF, CRLF or EOF | Bob inserts | New caret           |
| ----------------------------------------- | ----------- | ------------------- |
| None                                      | `"se: "`    | 31                  |
| One space                                 | `"se:"`     | 31, past that space |
| Either, with a machine choice             | `"se:"`     | 30, at the colon    |

Check only this local edit shape. Bob owns eligibility and machine choice. Preserve the
generation, client, exact draft and collapsed selection checks in
`CapturePanelModel.applyCaptureRewrite` and the native edit. Preserve the separate
`space_sase_recipe` and `%o:a` behavior. Add a bounded test in `SaseShortcutHostedTests`
with `Tests/Fixtures/fake-bob` returning a decodable same-rule bad reply. The current
malformed case uses a different rule. Check that the literal draft, existing space and
note survive, queued keys resume once in order, no suffix is armed and Return cannot
submit an unfinished recipe. Retain the real positive cases, undo, Backspace, full `se:`
and `se!` spelling and the machine menu.

## 2. Reconcile the shortcut guidance and verify

Bob's `docs/capture.md` still says the commands report grammar revision 53 in the
history paragraph touched by `3f8c0935`. Align the current revision with
`GRAMMAR_REVISION` (54 at review) and the machine menu. Keep the historical 53 entry. In
Mac `docs/sase-recipes.md` and `docs/capture-panel.md`, make the CAPTURE AS instructions
agree with both variants of Bob's `sase_directive_row`. Picking the row and typing the
shortcut both stop at the colon with two or more machines. Otherwise they leave one
separator behind the caret. Keep the existing research links and stay within page
budgets.

Run the focused Swift tests and `just portable-check`. Run Bob's `just check`, the
mounted `just docs-check` with `BOB_CLI_DIR` set for Mac, and `git diff --check` in each
edited checkout. Use `/sase_repo` for the `gh:bobs-org/bob-plugins` docs mount if
needed. Format touched lines only. Use `/sase_monitor` for long commands. Per Mac
AGENTS.md, use a disposable Mac copy excluding .git and .build for `Scripts/bundle.sh`
and `just typecheck-tests`, then clean it up. Report an offline scratch skip. Run
`Scripts/macos-ci-check` on the proposed tree for real hosted Build and Test before
landing. Fix any regression. Keep any post-push watch separate from the closeout below.

The extra checks are local to one rewrite reply. Add no process, disk read, timer or
second completion. Check the pictured draft with and without a space, both synthetic
configurations, and one request per lane per key. The matched Mac harness runs in
`dev-1e.1.3.2` notes 4–5 met budget. The CLI benchmark stopped on unrelated vault drift
and the app harness did not use the signpost report. Complete the prescribed evidence
using `scripts/dev/bench_capture` on an isolated tracked fixture and
`Scripts/capture-perf-report` on a scratch Mac release session, following Bob's
`docs/develop/capture-performance.md`. Compare identical inputs on matched before/after
builds. Record counts and p50/p95 for rewrite, completion, parse and settled preview
without publishing raw logs. Verify warm Mac menus ≤50 ms, settled preview ≤150 ms,
first parse after commit ≤25 ms and no regression above 20%. Resolve any reproducible
miss.

## 3. Finish both landings in the implementation turn

Close on the verified work in this turn. Never wait for this tale's own commit SHA, push
or CI result to do so. Use the already landed evidence below. Never force a successful
close. If an ancestor remains incomplete or ambiguous, leave it open, note its specific
blocker there and report it.

1. Re-read `dev-1e.1.3` and both closed phases with `sase bead read` and review
   `plan:202612/capture_shortcut_repairs.md` with `sase artifact read`. Check for new
   notes and descendants. Run `sase bead epic-symbols dev-1e.1.3`. Resolve each entry by
   wiring, privatizing, deleting or applying a justified non-test pragma, or re-key only
   to a still-open later bead needing it. Run
   `sase bead close dev-1e.1.3 --note "<verification>"`. Include the shortcut cases,
   bad-reply tests, actual verification and latency results, review of concurrent CLI
   picker changes and Mac MACHINE and agenda changes, and the triage below. Run
   `just symvision` if available and set `status: done` in the frontmatter of
   `202612/capture_shortcut_repairs.md` in the opened plans checkout. Neither epic
   currently has an exemption or a Symvision recipe.
2. Run `sase bead read dev-1e.1.3 -r "Need the parent link"`. Recheck `dev-1e.1` notes
   1–2 and every descendant and note, including `dev-1e.1.1`, `dev-1e.1.2`,
   `dev-1e.1.3`, `dev-1e.1.3.1` and `dev-1e.1.3.2`. Audit
   `plan:202612/sase_capture_directive.md` and the repaired plan with
   `sase artifact read`. Verify the children closed done, their plan links and statuses,
   and `sase plan links validate`. Recheck newer commits in both repos and the original
   acceptance cases, especially marker [24,30), empty payload [31,31) when spaced,
   Schedule, explicit clear, Tab preload, safe Return and exact-SHA Mac run 51018535496.
3. Read `dev-1e` in JSON and confirm both delegated close flags. If still complete, run
   `sase bead epic-symbols dev-1e.1` and clear entries as above. Before closing
   `dev-1e.1`, record the sponsor's missing return and verify it by reading the task
   again.

   ```sh
   sase bead return dev-1e -o done \
     -s 'Bob highlights the SASE marker and expands %sa on eligible task lines, with machine selection and native undo.' \
     -v 'In Mac Capture type Fix sink %sa above a note. Check the colored %sase: marker and preserved note. With multiple machines check MACHINE. Undo restores %sa. Try #plan after the expansion.' \
     -e 83d9079faa298dbe49b248ff4a6e433401cc9708 \
     -e f79ac433e02f89010c094011318ab17146de6d1b \
     -e 7381c60f2e6db39869bf090ee6455a25c630aa99
   ```

4. Run `sase bead close dev-1e.1 --note "<what you rechecked>"`, including the ancestor
   readiness, drift, return and triage outcomes. Run `just symvision` if available. Set
   `status: done` in `202612/sase_capture_directive.md`. Verify delegated closure of
   `dev-1e`. If still open, check the return, supply it if missing and run
   `sase bead close dev-1e --note "<what you verified>"`. Verify all three resolutions
   and both plan statuses. Follow `/sase_final` for the edited repos and the Mac
   repository's post-push CI watch.

Include these triage outcomes in the applicable close notes. Neither repair phase
proposed work. No phase has a NO COMMIT entry. The sole inherited proposal, `dev-1e.1.1`
note 1, already corroborated `dev-b` for both plugin budgets and `bob-cli-rs` for
navigation. The earlier lander also notified `bob-cli-11y` in note 6. Its phase 8
brought navigation to 5984/6000. The API guide warning predates the shortcut. No new
tasks or declines.
