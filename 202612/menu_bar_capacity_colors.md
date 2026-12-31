---
tier: tale
title: Color the menu bar's capacity counts like the SASE TUI
goal:
  Each machine's count in the Mac menu bar has the color SASE's TUI gives the same free
  share, and reads easily on any menu bar.
size: medium
proposed_by: bbugyi200.apollo.dev-4p--review
proposed_with: codex/gpt-6.3-astra
bead: dev-4p
create_time: 2026-12-30 19:38:34
status: wip
---

- **BEAD:**
  [dev-4p](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-4p/README.md)

# Plan: Color the menu bar's capacity counts like the SASE TUI

This delivers task bead `dev-4p`.

## What you will see

Each count beside the "b" sits in its own small rounded badge, and the number itself has
the color. The line under the number is gone.

| Badge            | Meaning                                                                       |
| ---------------- | ----------------------------------------------------------------------------- |
| Colored number   | Room for that many agents. The color is the share of the machine that is free |
| Colored `0`      | A little is free, but not enough for one whole agent                          |
| `0` on solid red | Full at the TUI's two-decimal precision, or over the limit                    |
| `!` on solid red | SASE's own count is invalid, so new agents are blocked                        |
| Gray `–`         | No answer or the reading has expired                                          |

On solid red the text is dark on a dark menu bar and light on a light one.

The color is the one SASE's TUI gives `cap 20/32` and the usage windows, in the same ten
steps: blue is almost all free, then teal, green, yellow and orange, down to red. In
your screenshot athena has 12 of 32 free, so its `12` turns amber, just like `cap 20/32`
does. The idle `20` and `4` are blue.

## Why a badge and not just colored digits

I rendered four designs on your Mac with the real system font, on the blue of your menu
bar, on a dark bar and on a light one. This picture shows the first and the chosen one:
`file:explicit:860111d1796671023dfd7fc9` ("Menu bar capacity badges mockup").

- **Colored digits straight on the bar are hard to read.** On your blue bar their
  contrast is only 1.6 to 3.0, and the blue digits nearly vanish. 4.5 is the usual
  minimum for text.
- **Each usage window has its own background.** The dark palette reaches 5.0 to 9.3 on
  that background, whatever the wallpaper. The light palette's minimum is about 4.7.
- **Solid colored badges with dark digits** are also readable. But they color the
  background instead of the count, and a full machine no longer stands out.
- **One shared badge for all machines** is slightly narrower, but the red "full" mark
  gets cramped inside it.

## What changes for you

- **Color no longer says which machine it is.** Today the line has the machine's own
  color. Now the place says it: the order is the one in Bob's config, and hovering or
  clicking names each machine, as today.
- **The icon gets about 13 points wider**: 94 instead of 81 for `12 20 4`, and 101 with
  three two-digit counts.
- **The rows in the click menu stay as they are.** Their dots use the machine colors,
  where orange means apollo. An orange "5 free" next to them would mix two color codes
  in one row.

## How it works

Only `bob-mac-capture` changes. I also read `sase`, `bob-cli` and `sase-bob`: none of
them needs a code change, and the bob you already run sends everything required.

- **Use `used` and `limit`, not `fill`.** `fill` is rounded to two decimals, which gives
  the wrong color at some counts. On athena, 13 and 29 free would each be one step off.
- **The app picks the color.** Bob still sends every number and word
  (`decisions:capacity-glance-shows-room`), and presentation belongs to the app
  (`decisions:mac-capture-is-a-thin-client`). A color sent by bob would need a new field
  and a bob update first.
- **The ten colors are copied from SASE.** If SASE's palette ever changes, this copy
  must be changed too. A test compares it with colors printed by SASE's own code.

## Steps

Use `/sase_repo` to open `gh:bobs-org/bob-mac-capture` and `sase`. Follow the
`AGENTS.md` instructions each prints. Only edit the Mac app's repository.

### 1. The color rule, in `Sources/CaptureCore`

Add `MachineCapacityInk` in its own file, without AppKit, so Linux can test it. It has
three cases: one of ten steps, `exhausted`, and `neutral`. Port the rule from
`_agent_load_value_style` and `_free_capacity_percent` in SASE's
`src/sase/ace/tui/widgets/agent_load_indicator.py`, and the palette from
`_usage_indicator_palette.py` beside it. First match wins:

1. Tone `blocked` is `exhausted`. Tone `unknown` is `neutral`.
2. A missing or non-finite `used` or `limit`, or a `limit` of 0 or less, is `neutral`.
3. `used` at or above `limit`, both rounded to two decimals, is `exhausted`.
4. Otherwise `percent = max(0, limit - max(0, used)) / limit * 100`, rounded to six
   decimals, and the step is `(floor(percent) - 1) / 10` in whole numbers, held between
   0 and 9.

Copy the ten dark and ten light colors, the badge backgrounds (`#242830`, `#E0E0E0`) and
the neutral text colors (`#B8C0CC`, `#4B535F`). Name the SASE file in a comment.

In `MachineCapacity.swift`, decode `used` and `limit` as optional numbers on
`MachineCapacityFace`. Keep Bob's `glance` even if either number is missing. The `stale`
face has neither and shows a gray dash. Replace `fill` on the face with the new ink and
update callers and tests. Bob keeps sending `fill`.

### 2. The drawing, in `StatusItemGlyph.swift`

- `StatusItemCapacityCell` keeps only the `glance` and the ink. A color step can change
  while the digit stays the same, so test that the cell redraws then.
- `StatusItemLayout.cellRects` returns the badges. Start from the mockup's numbers and
  adjust them by eye: 15 points high from y 1.5, corner radius 4, 3.5 points of padding
  on each side, at least 16 wide, 3 apart, and 4 after the "b".
- `StatusItemCapacityGlyph.colorImage` fills each badge and draws its text, 12-point
  semibold with monospaced digits, centered on the digit height. A step or `neutral` is
  that color on the badge background. `exhausted` is the background color on solid red.
- Dark or light colors follow the menu bar's own appearance, as the gauges do today.
- The template image is now the "b" alone, in an image as wide as the whole item, so
  AppKit still places both layers alike. Remove `drawTemplateText`, the gauge code and
  its metrics.
- The amber and red badges, the capture pulse, the tooltip, VoiceOver and the setting do
  not change.

### 3. Tests

- **Same colors as SASE.** Generate `Tests/Fixtures/capacity/sase-colors.json` with a
  script in `Scripts/` using the installed `sase` Python. For both themes, start with
  `usage_badge_base_style` for neutral text and background. Apply the explicit colors
  from the value in `_build_agent_load_text`. A normal value gives only the text color,
  a full one gives both, and `dim` stays neutral. Test Swift against the saved file.
  Document regeneration in the fixtures' README.
- **Boundaries.** Cover limits 4, 5, 8, 10, 20 and 32 in quarter steps, over the limit,
  a zero limit, and 31.9 and 31.996 of 32. Include 11.995 of 12. Python rounds it to
  11.99, so multiplying by 100 and rounding in Swift would falsely show full.
- **Readable.** Every text color has a contrast of at least 4.5 with its badge.
- **States.** `blocked`, `unknown`, expired, missing numbers, a partly free `0` and a
  full `0` each get the right ink.
- **Drawing.** In `StatusItemCapacityTests`, check that the "b" keeps its badges, the
  template has no cell ink and three two-digit counts fit in 102 points. Check grayscale
  in both themes, especially the two zeros. Opaque badges need brightness checks because
  alpha alone cannot tell text from background.
- **Images.** Add Bryan's blue bar (`#3F77AD`, white "b"). In
  `StatusItemGlyphDesignTests` replace the wide row's removed `fill` and `hue` inputs
  with real loads. Also render `12 20 4` at 20/32, 0/20 and 0/4 to check the screenshot
  colors and spacing.

### 4. Docs

Update the machine lines and the table in `docs/diagnostics.md`, and the comments that
mention gauges. Run `just docs-check`.

### 5. Leave the decision record for its own task

Bob-cli's record `capacity-glance-shows-room` still explains the menu bar by its gauge
("a sliver of color in the gauge already hints at less than one"). This plan cannot
approve a memory change in another project, so do not edit it. After the change has
landed, file a `memory` task bead through `/sase_new_task` for `bob-cli`, with this
proposal:

- Add a record `capacity-color-is-the-free-share`: in the menu bar, color is the free
  share in SASE's ten steps, on a badge of its own, and place says which machine it is.
  Include the rejected designs above, the cost of a copied palette, and what would
  reopen it.
- Mark `capacity-glance-shows-room` as partly superseded by it, with a back-link.

## Checks before closing

1. Run `just portable-check` on a host with Swift, then the scratch type check on the
   Mac, as `AGENTS.md` describes.
2. Before landing, run `Scripts/macos-ci-check` through `/sase_monitor`. Inspect the
   `status-item-machines-*` images in its `render-fixtures` artifact at 1x and 2x on
   every bar. Fix any hard-to-read counts, especially at 1x on blue, and rerun.
3. After every push run `Scripts/macos-ci-check --landed` through `/sase_monitor`.
4. Do not run `just install` on the Mac or use Bryan's checkouts there.
5. Record the return with `sase bead return dev-4p`, then close the bead. Tell Bryan to
   update the Mac with `just install-all` from bob-cli. Open the menu to request a fresh
   reading. Compare athena's count with `cap` on athena for the same load and theme. The
   app polls once a minute and can keep the last reading for up to three minutes.
