---
tier: tale
title: Draw the SASE recipe mark as two separate brackets and close dev-z
goal:
  The mark on a task's sase block reads as < > in Obsidian, bob-cli's contract and both
  plugins use the same path, and epic dev-z is closed with its plan marked done.
size: small
decisions:
  correct_glyph_record:
    ask: Correct the bracket path in bob-cli's task-owned-sase-blocks decision record?
    default: true
    why: The record says the mark is < >, but the path it gives draws a crossed diamond.
    answer: true
proposed_by: bbugyi200.athena.dev-z.land
proposed_with: claude/opus
bead: dev-z
decided_by: auto
status: done
---

- **BEAD:**
  [dev-z](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-z/README.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-z.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md)
- **COMMITS:**
  - [a3382a9](https://github.com/bobs-org/bob-cli/commit/a3382a9066438a45a8cbe33385b3dda3c5888086)
    — docs(task-anatomy): draw the SASE recipe mark as two separate brackets

# Plan: Draw the SASE recipe mark as two separate brackets and close dev-z

## Problem

Obsidian marks the first line of a task's `sase` block with a small `< >`. The path that
epic dev-z prescribed for it overlaps the two brackets, so the mark looks like a crossed
diamond. This is note 2 on dev-z and the only work left in that epic.

|     | Path in a 16-unit box                          | `<` spans | `>` spans  |
| --- | ---------------------------------------------- | --------- | ---------- |
| Now | `M10 3.5 5.5 8l4.5 4.5 M6 3.5l4.5 4.5L6 12.5`  | 5.5 to 10 | 6 to 10.5  |
| New | `M6 3.5 1.5 8l4.5 4.5 M10 3.5l4.5 4.5L10 12.5` | 1.5 to 6  | 10 to 14.5 |

The new path moves each bracket 4 units outward. With the 1.75 stroke that leaves a
2.25-unit gap and stays inside the box. It is the shape the Bob SASE recipe card already
draws, because that card shifts the two old strokes apart by hand. I rendered all three
versions, and the new path matches the card.

Stroke width, caps, joins, ink and opacity do not change.

## Changes

Open each repository with `/sase_repo` and read its `AGENTS.md` first.

### bob-cli

1. In `docs/task-anatomy.md`, replace the path in the "SASE code brackets" table row.
2. Correct the decision record.

   > [!decision] correct_glyph_record In
   > `sase/memory/decisions/task-owned-sase-blocks.md`, replace only the path in the
   > sentence that now reads "Path: `M10 3.5 5.5 8l4.5 4.5 M6 3.5l4.5 4.5L6 12.5`." Use
   > `/sase_memory_write`, then run `sase memory init` in bob-cli. Regenerate
   > `docs/develop/decisions.md` with `uv run --project tools/docs bob-docs gen`; never
   > edit that page by hand. The generator may also refresh other pages that were
   > already out of date. Keep that output.

   > [!decision] correct_glyph_record = no Leave the record and its generated page
   > alone. Change only `docs/task-anatomy.md`, and say in the dev-z close note that the
   > record keeps the old path.

   Permission for this edit comes from dev-z: Bryan answered yes to
   `bob_cli_decision_records`, and this is the record written under that answer. The
   edit corrects a false statement and adds no guidance. It is written as an ordinary
   decision because a dev plan cannot name a bob-cli note yet (dev-1p), which is also
   why validation warns about `sase memory init`.

No bob-cli source, test or fixture contains the path, so no vector mirrors change.

### bob-plugins

1. `plugins/bob-ledger-tools/styles.css`: put the new path in
   `--bob-anatomy-glyph-sase-block`.
2. `plugins/bob-sase/src/069-card.js`: replace the two shifted `path` elements and their
   comment with one `path` that uses the new value and no transform. Run
   `npm run build`; never edit `main.js` by hand.
3. Tests:
   - Update the path in `scripts/test-ledger-tools-task-anatomy-marks.cjs` and
     `scripts/obsidian-task-anatomy-look-e2e.cjs`.
   - In the first file, also check that the right edge of `<` plus the stroke width is
     less than the left edge of `>`. The old path must fail this check.
   - In `scripts/test-bob-sase.cjs`, check that the card and the Ledger Tools stylesheet
     use the same path, so they cannot drift apart.
4. Bump the patch version in both plugins' `manifest.json`. Run `npm run docs:gen` if
   the inventory check asks for it.

Bob Mac Capture, sase-bob, sase and chezmoi do not use this path.

## Verify

Run the independent checks side by side, and run the perf suite alone because it is
sensitive to load.

- **bob-plugins:** `npm run build:check`, `npm run docs:check`, the unit suite and
  `npm run test:perf`. The unit suite takes about three minutes when each file runs as
  its own process, 36 at a time. One file, `test-ledger-tools-task-tags`, accounts for
  nearly all of that.
- **Known failures, not from this work:**
  - `test-plugin-bundle-budgets` fails for bob-sase (93,150 bytes against 81,958). This
    plan should make the bundle slightly smaller. Do not raise the ceiling.
  - The "task-structure providers" case in `test-editor-update-cpu-performance` fails on
    `anatomyRoles.has("link")`. Both began at `d838d338` and belong to bob-cli-122.
  - Two load-sensitive flakes are tracked as dev-19 and dev-1q.
- **Obsidian:** run `npm run test:e2e:sase`, and the task-anatomy run through
  `scripts/obsidian-task-anatomy-e2e.cjs` under `xvfb-run`. Look at its light and dark
  screenshots in Live Preview and Reading view, and confirm the mark reads as `< >` at
  normal text size.
- **bob-cli:** run `just docs-check`. A word-budget warning on `plugin-apis.md` is
  already tracked by dev-b.
- Run `git diff --check` in both repositories.

## Deploy

Run `bob plugins sync --repo "$PWD" --no-pull --dry-run -p <id>` from the bob-plugins
checkout, once for `bob-ledger-tools` and once for `bob-sase` (`-p` takes one ID). Then
run both without `--dry-run`. Never pass `-F`. If sync refuses, follow "When sync
refuses an overwrite" in `docs/develop/deployment.md`.

The bob-sase deploy also carries 0.2.1, which has already landed from bob-cli-122. The
mark changes in Obsidian after its next restart.

## Close dev-z

Do this in the same turn as the code. Do not wait for a commit, a push or CI.

The lander's audit is the latest note on dev-z. It covers the phases, the integration
review and every follow-up, so do not repeat it.

1. Run `sase bead epic-symbols dev-z`. It listed nothing during the audit. If an entry
   has appeared, resolve it, or move it to an open bead that still needs it.
2. Close the epic, naming what you ran and saw:
   `sase bead close dev-z --note "<verification>"`. Say that note 1 (vector mirrors) was
   verified by the lander and note 2 (glyph) is fixed here. Never use `--force`.
3. The dev repository has no Justfile, so `just symvision` is unavailable. Say so in the
   final response.
4. In the plans sidecar, set `status: done` in the frontmatter of
   `202612/sase_macro_code_blocks.md`.
5. dev-z has no parent bead, so nothing else needs closing.
6. Finish through `/sase_final` with a commit decision for bob-cli, bob-plugins and the
   plans sidecar. Mention `dev-z` in each commit message.
