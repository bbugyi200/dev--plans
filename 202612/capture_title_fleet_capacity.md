---
tier: tale
title: Show the fleet's used capacity in the capture panel's title
goal:
  The capture panel's title shows how much of the whole fleet is in use, as a fraction
  and a percentage in the menu bar's blue-to-red colors, instead of the app's version.
size: medium
proposed_by: bbugyi200.apollo.dev-4w--review
proposed_with: codex/gpt-6.3-astra
bead: dev-4w
create_time: 2026-12-31 09:30:25
status: wip
---

- **BEAD:** dev-4w

# Plan: Show the fleet's used capacity in the capture panel's title

This delivers task bead `dev-4w`.

## What you will see

```text
before   b  CLI 0.10.0+391.g896af0d · APP 0.1.0+1096.gaff4a3d
after    b  CLI 0.10.0+391.g896af0d · CAP [29/56 52%] 1 queued
```

The brackets stand for a small rounded badge like the ones in the menu bar. The mockup
shows the badge in light and dark, plus two rejected designs. See
`file:explicit:a8c493a1181a50e905a54a4c` ("Capture title capacity mockup", also on the
bead). It was drawn on Linux, so the font differs slightly from the Mac's.

| Title                            | Meaning                                                    |
| -------------------------------- | ---------------------------------------------------------- |
| `CAP 16/56 29%`, teal            | athena 10/32, apollo 5/20 and hypnos 1/4, added up         |
| `CAP 29/56 52%` `1 queued`       | One agent is waiting to start                              |
| `CAP 54/56 96%` `3 queued`       | Nearly full, with red text on the usual background         |
| `CAP 56/56 100%` on solid red    | Total usage has reached the fleet limit                    |
| `CAP 30/52 58%` `without hypnos` | hypnos has no usable count, so it is in neither number     |
| `CAP –`, gray                    | No usable total. It never means zero                       |
| No `CAP` at all                  | Bob lists no machines, is too old, or has not answered yet |

- **Color** is the share of the fleet that is free, by the same rule and in the same ten
  steps as the menu bar: blue is almost all free, red is almost none.
- **The label is `CAP`** because that is your word for it, SASE's TUI says `cap 29/32`,
  and it matches `CLI` in shape.
- **`queued` is the extra data.** The menu bar's badges do not show it, and it tells you
  that work is waiting even when the total looks fine.
- **Only one note shows at a time**, and a missing machine wins. A partial total must
  never pass for the whole fleet, and one note keeps the title clear of the window
  buttons at the panel's minimum width. VoiceOver speaks both.

## What changes for you

- **The app's version moves out of the title only.** Settings › Bob still shows it, and
  Copy Versions still copies it. The title no longer tints it after an update or warns
  about a `.dirty` build of the app. The CLI half keeps both.
- **With "Machine capacity in the menu bar" off**, the minute timer stops. Opening the
  panel or the status menu still refreshes the readings. Each expires three minutes
  after its own `as_of`, even if the panel just opened. When the last one expires, the
  badge shows `–`.

## How it works

Only `bob-mac-capture` changes. I also read `sase`, `bob-cli` and `sase-bob`. None needs
a change, and the bob you already run sends everything required.

- **No new request.** `MachineCapacityStore` already asks Bob at launch, on every panel
  show and once a minute while polling is active. The title and menu share its readings
  and expiry timer. A failed check keeps the last answer until its deadlines. A Bob
  without the command clears it.
- **The app adds the numbers up.** Each machine's reading expires at its own time, even
  when Bob has stopped answering, so a total sent by Bob could be wrong by the time it
  is drawn. Bob still sends every number
  (`decisions:bob-reads-capacity-from-the-gateway`), and drawing belongs to the app
  (`decisions:mac-capture-is-a-thin-client`).
- **Typing costs nothing extra** (`decisions:capture-keystrokes-have-latency-budgets`).
  The title observes only its own stores, never the panel's model, and no lane gains a
  process.
- **The menu still shows free room** (`decisions:capacity-glance-shows-room`). Each
  machine's count tells you where you can send an agent. The title shows how busy the
  fleet is overall. Step 5 records the difference.

## Steps

Use `/sase_repo` to open `gh:bobs-org/bob-mac-capture`, and follow the `AGENTS.md`
instructions it prints. Never build on Bryan's MacBook.

### 1. The total, in `Sources/CaptureCore`

In `MachineCapacity.swift`, let `MachineCapacityFace` keep the `used` and `limit` it
already decodes, and decode `queued` beside them. All three are optional. A missing or
malformed one never costs the machine its `glance`. The `stale` face has none of them.

Add `MachineFleetLoad` in its own file, without AppKit, so Linux can test it. Use the
current `[MachineCapacityRow]` and the count of entries `MachineCapacityReport` skipped
when decoding. Keep skipping nameless entries in the menu, but count them as missing in
the title. Only a genuinely empty list or no report gives a nil load.

1. **Which machines count.** Require tone `room` or `noRoom` (Bob's `"none"`), finite
   `used >= 0` and finite `limit > 0`. Exclude blocked, unknown and expired machines
   from all sums, even if they carry numbers. A colored `0` in the menu can still have a
   valid fractional load.
2. **Sums.** Add the raw `used` and `limit` values separately before rounding. Sum
   `queued` only for the same machines. If any counted machine lacks a valid nonnegative
   integer queue count or the sum overflows, omit the queue from both text and speech.
   The capacity still counts.
3. **Fraction.** Round each side to two decimals and drop trailing zeros, like SASE's
   `_format_load_value` does for `29/56` and `10.5/15`. Show `–` without a percentage if
   no machine counts, a sum or percentage is nonfinite, or the limit rounds to zero.
4. **Percentage.** Round `100 × (total used / total limit)` to a whole number. Use the
   same two-decimal comparison as the badge for the endpoints. Displayed zero is 0%,
   equal sides are 100%, and a positive load below the limit stays within 1–99%. Keep
   percentages above 100%, such as `104%`.
5. **Ink.** Use `MachineCapacityInk` with the two unrounded sums, or `neutral` for `–`.
   Do not copy the rule or the palette. Share its rounding helper instead of writing a
   second one.
6. **Note.** For a partial total use `without <name>` if exactly one machine is missing
   and its name has 1–12 characters. Otherwise use `without 1 machine` or
   `without N machines`. For a complete total show `N queued` only for a known positive
   sum. A dash has no note.
7. **Spoken.** `fleet capacity 30 of 52 in use, 58 percent, 1 queued, without hypnos`,
   with the last two only when they apply, or `fleet capacity unknown`.

In `MachineCapacityStore.publishRows()`, derive the load from the same rows at the same
instant. Publish it when it changes, even if only the skipped count changed. This keeps
the work off the typing path and handles expiry without a new fetch.

### 2. The versions

- `CapturePanelTitlePresentation` describes only the glyph and the CLI half. Its spoken
  label is `Bob, CLI 0.8.0 plus 130 commits`, and its window title `Bob · CLI 0.8.0+…`.
  Keep `CapturePanelController` subscribed only to the version for `NSPanel.title`. The
  visible overlay and its VoiceOver heading carry the changing capacity.
- Keep the app's version as a separate, fixed `Half` on `BobVersionStore`. In
  `SettingsBobSection` in `SettingsView.swift`, replace both reads of
  `presentation.app`, in the Bob Mac Capture row and in `copyVersions()`. Preserve
  `CaptureSettingsVersions` output, including the unstamped and unknown cases.
- Nothing shows the app's "updated" state any more. Remove its acknowledgement, defaults
  key and tests. The CLI's stay.

### 3. The title, in `CapturePanelTitleView.swift`

- In `CapturePanelView.panelTitleOverlay`, pass `model.bobVersionStore` and
  `model.machineCapacityStore` to the title view. `AppDelegate` sets both before the
  panel exists. Observe both stores in the title view. Show the CLI immediately, even
  while the capacity store is empty.
- After the CLI half, show `·`, the `CAP` label in the style of `CLI`, the badge and the
  note. With a nil load, omit all four.
- Match the menu bar badge with a height of about 15 points, corner radius 4 and about 4
  points of padding on each side. Fraction and percentage are 11 points with monospaced
  digits, semibold and regular, about 5 points apart, in the ink's one text color. Put
  new sizes in `CapturePanelLayout`.
- Take both colors from `MachineCapacityInk.colors(dark:)` using the panel's
  `colorScheme` and the menu bar's existing `NSColor(srgbHex:)` helper.
- The note uses the label's size in the secondary color, about 6 points after the badge.
- Changes fade like a version change does today, and not at all with Reduce Motion. The
  dimming of an inactive panel, the centering and the click-through stay.
- VoiceOver reads the CLI label and any spoken capacity as one heading.

### 4. Tests and docs

- **Totals.** In `CaptureCoreTests/MachineFleetLoadTests`, check the bead's example
  (`16/56`, `29%`, step 7), `29/56`, fractional sums, both percentage limits, full and
  over, each exclusion, missing or malformed queues, long names, no rows and all spoken
  forms. Check the ink tests' boundary examples `11.995/12` (`11.99/12 99%`) and
  `31.996/32` (`32/32 100%`). Include a blocked row with numbers. In `states.json`,
  expect `6.5/5 130%` on solid red with `without 3 machines`. VoiceOver also says
  `3 queued`, excluding the blocked machine's queue.
- **Expiry and decoding.** At the fixture time `three.json` gives `10.5/15 70%` and
  `2 queued`. At the first deadline expect `4.25/7 61%`, `without athena` and no queue.
  At the last expect `–`. In `MachineCapacityStoreTests` check expiry after a failed
  refresh and a refresh that adds only a nameless row. Supply numeric fields in the test
  JSON, since the existing helper only puts the load in `detail`.
- **Versions.** Update `CapturePanelTitlePresentationTests` in `BobVersionTests.swift`
  and `BobVersionStoreTests`, including `testPanelTitleAndSettingsLabelMatchStore`.
  Check that a capacity change updates the combined heading and leaves `panel.title` and
  Copy Versions unchanged. Keep `CaptureSettingsVersionsTests` passing.
- **Title fixtures.** Remove app-update cases, defaults and waits from both title
  suites. Keep the CLI cases. In `CapturePanelTitleLayoutTests.makeHostedPanel`, set
  both stores before creating the panel, even for no rows. Pass both stores directly in
  `CapturePanelTitleDesignTests`. Use a fixed `now` and `FAKE_BOB_CAPACITY_FIXTURE`.
  Wait with a timeout for the expected load before measuring or rendering.
- **Layout and images.** Keep every geometry check at 620 and 760 points. Render the
  table above at both widths in light and dark. Include the mockup's wide case in both
  suites, `0.10.12+1234.g9b60a31.dirty` with `136.25/156 87%` and `without 2 machines`.
  Also check a wide 12-character name. If needed, shorten the note while keeping the
  partial total clearly marked and the numbers intact.
- **Docs.** Update the Title entry in `docs/capture-panel.md`. Describe the total in
  "Machine capacity" in `docs/diagnostics.md`. In `docs/settings.md`, say what the
  switch means for the title. In `docs/protocol.md`, add the title to the
  `agents capacity` row.

### 5. The decision record

`capacity-glance-shows-room` belongs to bob-cli's memory, which a plan in this project
cannot approve. Bead `dev-4u` already proposes an update to that record. After the
change has landed, add a note to it with `sase bead note dev-4u`, proposing one more
point: the capture panel's title shows the fleet's used share, with the queue beside it,
while every per-machine count still shows room. Name this plan and the commit as
evidence.

## Checks before closing

Read `dev-4w` again first, in case Bryan added a note. Run checks that do not depend on
each other at the same time.

1. Run `just portable-check` on Linux with Swift (athena). For `just docs-check` in the
   Mac repo, open `bob-cli` and `gh:bobs-org/bob-plugins` through `/sase_repo` and
   follow the printed instructions. Set `BOB_CLI_DIR` and `BOB_DOCS_BOB_PLUGINS_DIR` to
   the respective paths so the docs tools use those checkouts.
2. Once the portable check passes, run `Scripts/macos-ci-check` through `/sase_monitor`.
   Require it to pass before landing. Compare its `render-fixtures` images
   (`panel-title-*`, both widths and appearances) with the mockup. The badge text must
   share the CLI baseline and every number must be easy to read. Check `settings-bob-*`
   for both versions and Copy Versions. Fix any issues and rerun.
3. After every push, run `Scripts/macos-ci-check --landed` through `/sase_monitor`.
4. Record the return with `sase bead return dev-4w`, with the commit as evidence, then
   close the bead. For the check, tell Bryan to run `just install-all` from bob-cli on
   the Mac, open the capture panel and the status menu, and compare `CAP` with the sums
   of the two numbers in each current “X of Y in use” detail. Skip blocked and last-seen
   readings. The menu bar digits show how many more agents fit.
