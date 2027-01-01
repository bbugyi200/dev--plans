---
tier: tale
size: medium
title: Lead the capture notification with the machine Bob picked
goal:
  After a capture that used %sase:auto, the macOS notification opens with the picked
  machine's color and name, in every kind of capture, and says why Bob picked it.
proposed_by: bbugyi200.athena.dev-5y--review
proposed_with: codex/gpt-6.3-astra
bead: dev-5y
create_time: 2027-01-01 12:39:40
status: wip
---

- **BEAD:** dev-5y

# Plan: Lead the capture notification with the machine Bob picked

## What Bryan gets

Put the machine Bob picked **at save time** first on the bold title line. This gives its
name the best chance of staying visible when macOS shortens a banner.

```text
today                             with this plan
─────────────────────────────     ─────────────────────────────
Task captured                     🟠 apollo · Task captured
sase_bob.md                       sase_bob.md
Show the machine Bob picked       auto · 40% free
🍅 linked under FIX               Show the machine Bob picked
                                  🍅 linked under FIX
```

- **Color and name.** Match the chosen machine's dot as closely as emoji allow. Keep
  Bob's spelling and use no picture attachment.
- **Reason first in the body.** If Bob has no usable reading at save time, show
  `auto · couldn't check capacity`.
- **Every path.** Include the pick when copying task text (Control-Shift-Return) and on
  the second notification if Obsidian fails to open after a save.
- **Several items.** Name each picked machine once in the title and show the reason on
  its own item. The subtitle repeats the summary at the top of this body.

  ```text
  🟠 apollo 🔵 athena · 2 items captured
  2 tasks across 1 destination
  1. 🟠 apollo · Task -> dev.md: Fix the parser (auto · 40% free)
  2. 🔵 athena · Task -> dev.md: Write the docs (auto · 20% free)
  ```

Captures without a pick keep today's wording except for the recipe label below.

## Where the gap is

`bob capture` already prints `runs on ● apollo · auto · 40% free` and returns `machine`
and `machine_pick` per item. Bob Mac Capture decodes both for previews but omits them
from notifications and status. Neither `sase` nor `sase-bob` posts these notifications.
Only Bob Mac Capture needs edits.

The planner checked saves with bob-cli `3d9c40b` in a throwaway vault, including new
tasks, edits (`@work+plain %sase:auto`), notes with recipes, ordinary and `@@` batches,
and offline fallback. All returned picks. Toggles and completions cannot carry recipes.

## Ground rules

- **Repository.** Use `/sase_repo` and
  `sase repo open gh:bobs-org/bob-mac-capture -r "<why>"`. For every repo opened, run
  the printed `sase memory read` command first and use only the returned path.
- **Vault.** Never write to Bryan's Bob vault.
- **Use the saved reply.** In `completeSubmit`, use `success.normalizedCaptures`. The
  top level repeats only the first item of a batch. Bob can change its pick or reason
  between preview and save. Use the saved hue and Bob's exact name and summary
  (`decisions:mac-capture-is-a-thin-client`,
  `decisions:capacity-pacing-picks-at-capture` in bob-cli). No new queries or work while
  typing.
- **Only Bob's picks.** Require a nonblank `machine` and a decoded `machinePick` with
  `source == "auto"`. This covers `%sase:auto` and draft fences with `@auto`, including
  recipe edits and notes on existing tasks. Never infer a pick from the draft, a stored
  machine, a task kind or an agent tag.

## Step 1: one small type for the words (CaptureCore)

Add a public `CaptureMachinePickNotice` beside `CaptureMachinePick` in
`Sources/CaptureCore/SaseMachinePresentation.swift`. Build it from the saved items.
Return nil when none qualifies.

| Output       | One machine                         | Several machines                              |
| ------------ | ----------------------------------- | --------------------------------------------- |
| Title        | `🟠 apollo · ` + the existing title | `🟠 apollo 🔵 athena · ` + the existing title |
| Reason lines | `auto · 40% free`                   | `🟠 apollo · auto · 40% free`, one line each  |
| Status text  | `runs on apollo · auto · 40% free`  | `runs on apollo, athena · auto`               |

- Keep first-seen order. Deduplicate the title and status by machine, reason lines by
  (machine, summary). For different summaries on one machine, label each reason with the
  machine and use `runs on apollo · auto` for status.
- Format each picked batch item as `🟠 apollo · <line> (<summary>)`. Leave other items
  unchanged. A blank summary keeps the name and drops the reason, including its
  separators or parentheses.

Add a circle property to `PomodoroHomeHue`. Use white for `.other` and nil.

| Hue                | Circle | Hue             | Circle |
| ------------------ | ------ | --------------- | ------ |
| blue, aqua         | 🔵     | green           | 🟢     |
| orange             | 🟠     | violet, magenta | 🟣     |
| yellow             | 🟡     | red             | 🔴     |
| unknown or missing | ⚪️     |                 |        |

## Step 2: the notification (`Sources/BobMacCapture/NotificationService.swift`)

- **Success.** `postCaptureSuccess` already forwards every item. In
  `successContent(captures:…)`, prefix the title once after the `copyNotice` block.
  Prepend reason lines to the final body if `captures.count == 1` or
  `copyNotice?.notificationBody != nil`. A “nothing was copied” notice changes only the
  title, so a batch still has its numbered lines.
- **Batches.** In the ordinary batch loop of `successPresentation` and in
  `globalBatchPresentation`, put the number before the helper's label and the reason
  after any local override and suffixes. Preserve the summary and every item in order.
  Leave the special all-completed and past-session batches alone.
- **Obsidian didn't open.** A second alert bypasses `successContent`. In both
  `completeSubmit` callbacks (jump and open notes), capture this save's notice and pass
  it through `postCaptureOpenFailure` and `notifyCaptureOpenFailure` to
  `openFailureContent`. A later save may have replaced the model's last result. Reuse
  the title prefix and put the reasons above the original error. Keep `openErrorKey`
  equal to the raw message. Default the new argument to nil for existing callers. Leave
  actual capture failures unchanged.
- **Keep** the subtitle structure, sound, category, `userInfo`, click targets, clipboard
  text and order of all other body lines.
- **Recipe edits.** Map `task_sase_block` to `Recipe` in `friendlyKindLabel` so a
  re-pick reads `🟠 apollo · Recipe captured`. This also changes the label in batch
  counts and lines and for edits without a pick.

## Step 3: the panel's status line (`completeSubmit` in `CapturePanelModel.swift`)

Use the same notice for the status and VoiceOver, without the circle.

- Append `·` and the pick just after the base status, before template, requirement,
  inbox routing and link details.

  ```text
  Captured → sase_bob.md · runs on apollo · auto · 40% free · 🍅 linked under FIX
  ```

- When copy replaces the status, pass `copyNotice.statusText` plus the pick once to
  `announceStatus`, which sets `statusText` itself. Preserve both announcement ticks.
- Finish before `restoreRestAfterCapture()`. On Control-G Return it already carries this
  text into the remaining draft's status and announcement with “N left”
  (`decisions:one-item-leaves-through-bobs-split`).

## Step 4: tests

**CaptureCore.** Use `Tests/CaptureCoreTests/SaseAutoFillTests.swift` or a new file
beside it.

- Check the table, all hues, repeated and differing summaries on one machine, and a
  blank summary. Reuse `Tests/Fixtures/sase-auto/preview-tag-auto.json` for decoding.
- Expect no notice for a manual machine (`preview-tag-apollo.json`), missing or
  malformed pick, other source, or blank or missing machine.

**Notifications.** In `Tests/BobMacCaptureTests/NotificationServiceTests.swift`, give
the `capture(…)` helper optional `machine` and `machinePick` arguments defaulting to
nil. Check exact titles, subtitles and bodies.

1. A single task, with the link line still last.
2. Copied text, for one item and for several, and "nothing was copied" for a batch,
   where the numbered lines stay and no reason line is added.
3. Two machines, then a mixed batch with a manual machine first, a plain note and a pick
   last. Only the picked item gets a label.
4. An `@@` batch with a local override.
5. Saved `unchecked` and `queue` reasons, including `auto · all full, shortest line`.
6. A recipe edit on an existing task and a note with a recipe (`sub_bullet`).
7. A manual machine gives the same result as a capture without a machine.
8. An open failure with a pick and unchanged error metadata. Keep the no-pick test.

**Model tests.** Use `fake-bob` with `FAKE_BOB_CAPTURE_WRITE_STDOUT` (`dry_run: false`).

- In `CapturePanelModelTests`, preview one machine and save another. Check the saved
  pick in status and the results sent to the notifier. For copy, first preview with
  `copy_text.supported: true`, stub the pasteboard and verify the status includes the
  pick while the clipboard gets Bob's exact text. Follow
  `testCopySubmitUsesBobTextWithoutOpeningNotes`.
- Pass the notice to the test hook `captureOpenFailureNotifier` alongside the error and
  update its two existing closures. Fail both open paths with a stubbed `noteOpener` and
  check the original save's pick and error reach the hook. Use the pinned jump setup in
  `CapturePullInChoiceModelTests`.
- In `CaptureOneItemHostedTests`, check the restored draft, `oneItemStatus` and spoken
  “N left” message with the machine exactly once.

## Step 5: docs (same repository)

- Update “Notification copy” in `docs/settings.md` with the single-task example,
  batches, copy and the second alert. Reconcile the privacy wording there and in
  `docs/permissions.md`. Only successful saves add the machine and Bob's summary. Failed
  captures still show just the error.
- In “Let Bob pick the machine” in `docs/sase-recipes.md`, say the notification leads
  with the final choice. Name the notification and status in the `machine_pick` row of
  `docs/protocol.md`.

## Checks

1. Request capacity as directed by the host. Run `just portable-check` and
   `just docs-check` on Linux. For docs, open `bob-cli` and `gh:bobs-org/bob-plugins`
   via `/sase_repo` and set `BOB_CLI_DIR` and `BOB_DOCS_BOB_PLUGINS_DIR` to their
   respective paths to avoid automatic clones.
2. Linux cannot compile the app or hosted tests. Never build or install on `hypnos`. Use
   `/sase_monitor` for both macOS checks. Require `Scripts/macos-ci-check` to pass in
   full, including **Build** and both test halves, on the exact files being landed.
   Rerun a known flake (dev-4q, dev-4r, dev-4t) before landing.
3. After every push run `Scripts/macos-ci-check --landed`. If the host pushes after the
   turn ends, report that this check is still owed.

Nobody can see a real banner until the app on the Mac is updated. Say that plainly in
the return instead of claiming the banner was seen.

## Finish the bead

After implementation and verification, record the return before closing. Set `evidence`
to the landed commit if available, otherwise the approved plan's ref.

```bash
sase bead return dev-5y -o done \
  -s "Capture notifications now start with the machine %sase:auto picked, in its color, with Bob's reason" \
  -v "Update Bob Mac Capture on the Mac with dev-55's bob and chezmoi config. On your next %sase:auto capture, look for the colored circle and machine name first in the title, with Bob's reason in the body." \
  -e "$evidence"
sase bead close dev-5y --note "<what you verified>"
```
