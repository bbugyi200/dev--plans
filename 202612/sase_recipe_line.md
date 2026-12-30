---
tier: tale
title: Give the %sase recipe its own line in capture drafts
goal:
  Typing %sa in Capture starts the recipe on an indented line beneath the task, with the
  same result in the vault
size: medium
decisions:
  templates:
    ask:
      Should the saved review templates in chezmoi put their recipes on the new line
      too?
    default: true
    why:
      They hold the longest recipes. A machine on the old bob refuses them until it
      updates.
    answer: true
  memory_recipe_line_record:
    ask:
      Should bob-cli get a decision record saying that a one-line recipe is written on
      its own line?
    default: false
    why:
      No existing memory note becomes false, so this is new guidance, not a correction.
    answer: false
proposed_by: bbugyi200.athena.dev-45--review
proposed_with: codex/gpt-6.3-astra
bead: dev-45
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 00:29:24
status: wip
---

- **BEAD:**
  [dev-45](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-45/README.md)

# Give the `%sase` recipe its own line in capture drafts

Work for task bead `dev-45`.

## What Bryan gets

Today the recipe runs on from the task, so a long one buries the first line:

```text
Fix preview @work^preview %o:agent %sase: Read the epic bead first, then check … #plan
```

After this change, typing `%sa` in the same place gives the recipe its own line:

```text
Fix preview @work^preview %o:agent
  %sase: Read the epic bead first, then check … #plan
```

The first line stays short, so moving to its end, adding a block ID, or stepping down to
the notes no longer means crossing the recipe.

## The rule

A **recipe line** is a line beneath a task's first line that starts, after any
indentation, with `%sase:`, or that is exactly `%sase!`.

- It means exactly what the same marker means at the end of the first line today: same
  parse, same preview, same bytes in the vault. If `apollo` is configured,
  `%sase:apollo` names that machine. In `%sase: apollo #plan`, both words are recipe
  text.
- It may sit wherever a child `sase` fence may sit: above, between, or below the notes,
  and under a bullet of an `@route` task list.
- Bob accepts any indentation. Bob and Mac Capture write two spaces more than the first
  line has. A recipe started from the first line goes directly beneath it; `%sa` typed
  on a later line stays where it was typed.
- A recipe at the end of the first line stays valid, and Bob never moves one by itself.
  Saved drafts, scripts, and one-line shell commands keep working.
- A `sase` fence is still the form for several lines. An item still takes one recipe
  edit.

These stay refused: a bullet (`- %sase: …`), a tag or text before the marker on the
recipe line, two recipes in one item, and a recipe line with no task above it. A blank
line still ends an item.

| You type                                                               | You get                                                                  |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `Fix it %sa`                                                           | A second line, `  %sase: ▌`, above any notes already there               |
| `%sa` alone on a line beneath the task                                 | That line, indented two spaces                                           |
| `- %sa` (Ctrl-J starts a bullet)                                       | The bullet becomes the recipe line                                       |
| The `%` menu's **SASE recipe** row                                     | The same as `Fix it %sa`                                                 |
| `%o:a` after a new task title, with two or more machines and a default | `%o:agent`, then `  %sase:▌` on the next line with the MACHINE menu open |
| Shift-Command-E on `@work+preview`                                     | The saved one-line recipe on its own line                                |

Backspace or one ⌘Z on the untouched `%sa` expansion restores exactly what was typed.
With the MACHINE menu open after `%o:a`, Backspace or one ⌘Z removes just the recipe
line and leaves `%o:agent`.

## What the planner found

- `bob capture-parse` refuses every own-line form with `invalid_sase_block`: "must sit
  on the task's own line". Nothing valid today changes meaning.
- Bob already lifts child `sase` fences out of the draft before it splits items
  (`scan_child_fences` in `sase_block.rs` and `DraftElement::Fence` in `draft.rs`, both
  in `src/native/capture_language/`). A recipe line can use the same position rules.
- The Mac holds keys typed after `%sa` until Bob replies, so fast typing of the full
  `%sase: #plan` also lands on the new line.
- The Mac checks Bob's replies strictly. `SaseDirectiveExpansion.init` accepts only
  `se: ` or `se:` inserted at the caret. `CaptureExpansionLeadPlan.make` checks for LF
  alone. With a new bob and an old app, `%sa` would stay as typed. The two repositories
  must therefore land together. On Apple silicon, `just install-all` can install the new
  app with a bob built from an earlier commit.
- `sase`, `sase-bob`, and `bob-plugins` need no change. The stored fence and the
  `sase_block` field that `sase-bob` and `sase` read stay the same. `sase-bob` captures
  with a fence.

Read each decision with `sase memory read -p bob-cli decisions:<name> -r "<why>"`.
`decisions:capture-edits-sase-blocks`, `decisions:capture-notes-carry-task-edits`,
`decisions:task-owned-sase-blocks`, `decisions:machine-owns-agent-request`,
`decisions:mac-capture-is-a-thin-client`,
`decisions:capture-keystrokes-have-latency-budgets`,
`decisions:bob-cli-releases-ride-a-daily-train`,
`decisions:mac-bob-comes-from-ci-builds`.

## Work in bob-cli

Open it with `/sase_repo` (`bob-cli`) and read its `AGENTS.md` first.

### 1. Parse the recipe line (`src/native/capture_language/`)

- In `sase_block.rs`, scan recipe lines beside `scan_child_fences`, skipping lines
  inside a fence. Lift `%sase:` lines, exact `%sase!`, and the unfinished `%sa`, `%sas`,
  and `%sase`. In `draft.rs`, carry them as draft elements the way fences are carried,
  so item ranges, list grouping, and blank-line splitting treat both alike. Lift a line
  only when its item already has a line above it. A marker on an item's first line keeps
  today's path. Carry lifted lines through `CaptureItem` in `model.rs` and its masked
  copies. Count them in `editor_parse.rs`'s `sase_has_tail_or_fence` check so
  `@route+id` with a recipe edit cannot become a task toggle.
- `collect_sase_item` turns a lifted line into the existing gesture (`Set` with
  `InlineTail`, `Clear`, or `IncompleteToken`) and marks it as not a child, so
  `resolve_set_machine`, both `finalize_*` checks, and the planner keep their rules.
  Bare `%sase:` still previews an existing recipe and refuses on submit. A machine alone
  (`%sase:apollo` when configured) is still a valid edit.
- Spans keep their contract: `directive` over the marker, `sase_block_payload` over the
  recipe, `structural_prefix` empty, `marker_start` on the payload's own line. The Mac
  then reads it as a tail.
- **Masked views are the main risk.** `mask_inline_tails` and `mask_sase_blocks_in_raw`
  blank a recipe with spaces. On its own line that leaves a blank line, which reads as
  the end of an item. Split the original first and use `masked_item_view` where
  possible. Check every caller that splits or scans a masked view (`completion.rs`,
  `rewrite.rs`, `capture_complete/draft_candidates.rs`, `type_marker.rs`, `template.rs`,
  `record_ref.rs`, `capture_links.rs`, `capture_task_wikilinks.rs`,
  `capture_drawers.rs`, `capture_notebooks.rs`, `capture_record.rs`,
  `capture_parse.rs`), so notes below a recipe line still belong to their task.
- With the caret in the indentation before the marker, completion and rewrite do
  nothing. Keep directive completion for a lifted `%sa`, `%sas`, or `%sase`. The line is
  now missing from `item.lines`, where `completion_field_in_view` looks for the caret.

### 2. Write the recipe line (`sase_expand.rs` and its three callers)

`prove_sase_directive_expansion` stays the one proof behind the `%sa` rewrite, the `%`
menu row, and the `%o:agent` lead.

- **Token at the end of the first line.** Use `preferred_eol` for the draft's line
  ending, then the first line's indentation plus two spaces and `%sase: ` (or `%sase:`
  when the MACHINE menu opens). The range stays exactly the token, because menu rows
  share one range. The space before the token therefore stays at the end of the first
  line, ready for more typing. One space already after the token is still reused.
- **Token alone on a line beneath the task.** Replace the token in place and add only
  the indentation that is missing.
- **`- %sa` as a whole child bullet.** In the rewrite only, include the indentation and
  bullet prefix in the edit. Prove the shortcut on a copy with just `- ` removed, then
  map the edit back. The original child marker has an error instead of
  `Need::SaseBlock`. Never strip a first-level task bullet in an `@route` list, even for
  a diagnostic fix.
- Check `marker_range`, the empty payload, and the caret using the new marker's byte
  offset, after any line ending and indentation. In `same_item_boundaries`, allow one
  extra line in the edited item and shift later items by one only when the edit adds a
  line ending. Keep every other refusal in the proof.
- Report the rewrite as one edit from the start of the replaced text to the caret. Keep
  the rule name `expand_sase_directive`.
- In `capture_complete/machines.rs`, have `agent_lead` insert the line ending,
  indentation, and `%sase:`. Keep `text` as `%sase:`. Set both `cursor_after` and
  `continuation.cursor` to `insert_at` plus the byte length of `insertion`. The space in
  the proof's temporary ` %sa` is absent from the edit. Keep the same-line note guard.
  On an existing task the preview must still show an absent recipe.
- `space_sase_recipe` and the MACHINE menu should work on the new line as they are.
  Cover them with tests.
- Update the row details in `directives.rs`, which say "The rest of this line is the
  recipe."
- In `capture_complete/shell.rs`, keep offering the inline `%sase:` token. The shell
  drops candidates with line endings. Test the existing spacing with and without a
  machine menu.

### 3. Say how to fix a misplaced marker

Reword `child_line_sase_error` and `orphan_sase_block_error` to teach the recipe line.
For a `- %sase: …` child bullet, add a diagnostic `rewrite` that replaces just the
bullet prefix with the recipe indentation. Leave every byte of the marker and payload
alone.

### 4. Grammar 66, help, and docs

- Raise `GRAMMAR_REVISION` to 66 (or the next free number) and update the grammar
  literals in tests, `tests/fixtures/capture_sase/parse.json`, and docs.
  `schema_version` stays 1.
- Commit as `feat(capture)!:`. The new drafts are additive, but the shape of the
  `expand_sase_directive` edit and of `auto_apply.lead` changes for clients. Do not
  touch `Cargo.toml` versions or `CHANGELOG.md`.
- Read `docs.md` in bob-cli's memory before changing help or docs. Update the help in
  `capture/cli.rs`, `capture_parse.rs`, `capture_rewrite.rs`, and
  `capture_complete/cli.rs`, then run `just docs-gen`.
- Update `docs/capture.md` (SASE recipes, Choosing a machine, the directive table,
  grammar history, marker expansion), `docs/completion.md`, and
  `docs/reference/{capture-syntax,json-capture,compatibility}.md`. Lead with the
  two-line form. Keep the one-line form for shell examples, and say that the two are
  equal.

## Work in bob-mac-capture

Open it with `/sase_repo` (`gh:bobs-org/bob-mac-capture`) and read its `AGENTS.md`
first. The app keeps checking Bob's edits without learning the grammar, and still works
with an older bob.

- `Sources/CaptureCore/SaseDirectiveExpansion.swift`: also accept one edit that ends at
  the caret and replaces only `%sa` or a whole `- %sa` bullet with its indentation.
  Reject edits that remove task text. Expect an optional line ending, indentation,
  `%sase:`, and at most one space. Keep the old insertion and the checks for a reused
  space, exact draft bytes, and caret. Remember the replaced text for Backspace. For
  `se!`, change just the marker suffix, keeping the line ending and indentation. Keep
  reconciling `se:`, one Space, and recipe text.
- In `Sources/CaptureCore/CaptureTypeExpansion.swift`, let
  `CaptureExpansionLeadPlan.make` accept the old ` %sase:` or one line ending,
  indentation, and `%sase:` at the expanded tag's caret. Compare bytes because Swift
  reads `\r\n` as one character.
- `Sources/CaptureCore/CaptureGrammarGate.swift`: add a gate for grammar 66.
- In `Sources/CaptureCore/SasePayload.swift`, accept bare CR before and after the
  payload line. Bob's `preferred_eol` can return it. Keep the exact source checks.
- `Sources/CaptureCore/SasePreload.swift`: from grammar 66, `headerInsertion` writes a
  one-line recipe on its own line, and `tailReplacement` moves a tail that shares the
  first line down to its own line. Below 66, keep today's text. Shift-Return on a recipe
  line still becomes a fence.
- Check that the MACHINE menu, the block ID prompt, Tab preload, Return on an empty
  recipe, and the snippet scopes work with the caret on the second line.
- In `CapturePanelModel.swift` and `CapturePanelView.swift`, offer the current
  `invalid_sase_block` rewrite in the footer like `bareAlbumRewrite`. Use Bob's label
  and `applyDiagnosticRewrite`. Test that a click fixes the bullet in one undo step and
  that editing the draft dismisses the fix.
- Update `docs/sase-recipes.md`, `docs/task-tags.md`, and `docs/capture-panel.md`.
- Record new fixtures from the new bob build in their own directory. The scripts
  `Scripts/generate-sase-block-fixtures.sh` and
  `Scripts/generate-sase-machine-fixtures.sh` only accept older grammars today. Keep
  their grammar 53 and 54 fixtures to prove that the app still works with an older bob.

Not included: wrapped rows of a long recipe still start at the editor's left edge. A
hanging indent needs per-paragraph styling, which this editor does not use.

## Saved templates

> [!decision] templates After both code commits land and the Mac check passes, open
> chezmoi with `/sase_repo` and read its `AGENTS.md`. Move each `%sase:` in
> `task_templates` in `home/dot_config/bob/config.yml` to its own line, two spaces
> deeper than its task. Change no other text. Compare the old and edited files with the
> new build, setting `BOB_CONFIG_FILE` to each in turn. Use the same `BOB_NOW` and a
> scratch `BOB_DIR` with a note for `@@gtd_daily` and no existing review tasks. Run
> `bob templates check` and `bob templates show <id>` for `day-summary`, `week-review`,
> `quarter-review`, and `year-review`. Confirm the same seven tasks and recipes across
> the four drafts.

> [!decision] templates = no Do not edit chezmoi. Say in the return that templates still
> load with their recipes on the first line.

## Memory

The note is in bob-cli, so this decision can't name it in `memory:` (bead `dev-1p`).

> [!decision] memory_recipe_line_record Follow `/sase_memory_write` in bob-cli. Add the
> strand `decisions:capture-recipes-get-their-own-line` with the rule above, the
> rejected alternatives (fences only, moving every inline recipe, refusing the inline
> form), its cost, and what would reopen it. Link
> `[[decisions:capture-edits-sase-blocks]]`. Republish as the skill says, then run
> `just docs-gen`.

> [!decision] memory_recipe_line_record = no Edit no memory in bob-cli.

## Tests

- **Equivalence.** For each existing inline recipe case, move the marker to its own line
  and compare. The parsed item, dry run, and written bytes must match apart from draft
  offsets. Cover new tasks, `@route+id` edits, same-line notes, `%sase!`, a named
  machine, a machine alone, an unknown machine, an empty recipe, and `@route` lists with
  several tasks.
- **Position.** Put the recipe line above, between, and below bullets, requirements, and
  drawers, at column zero and deeper, with LF, CRLF, and bare CR, and in a second item
  of a bulk draft.
- **Completion below the recipe.** Each menu on the first line and on a note below a
  recipe line offers what it offers with the recipe inline. Check the requirement and
  drawer rewrites too. They split the masked draft again.
- **Refusals.** A bullet marker and its rewrite, `%o:agent %sase:` on a child line, two
  recipes, a recipe line plus a fence, a recipe line after a blank line, and one
  directly under a bare `@work` list header.
- **Expansion.** Every row of the typing table, with and without notes below, with one
  and two machines, and with non-ASCII text before the caret. Check that rewrite, menu
  row, and lead agree. Keep the declines (`%SA`, `%salt`, mid-token, code, templates,
  unfinished targets, a second recipe).
- **Mac.** Both edit shapes, exact Backspace and ⌘Z, held keys, a lead that is taken
  back, preload and Shift-Return at grammar 65 and 66, and malformed replies (two line
  endings, other text, a wrong caret) that must leave the draft alone.

## Finish

1. Run `scripts/dev/bench_capture` on release builds from before and after, as
   `docs/develop/capture-performance.md` describes, for parse, completion, rewrite, and
   dry run. A missed budget or a regression over 20% blocks landing.
2. In bob-cli, run `sase tool run check` and `just docs-check`.
3. In bob-mac-capture, run `just portable-check`, `just docs-check`, and the scratch
   typecheck that its `AGENTS.md` describes.
4. Try the examples above with the new build in a scratch vault. Signed agents may not
   write recipes, so use `capture-parse`, `capture-rewrite`, and the unsigned test
   environment. Never edit files in the Bob vault.
5. Run `Scripts/macos-ci-check` in bob-mac-capture through `/sase_monitor` with a
   follow-up. Carry both code changes uncommitted through this check. On success, stage
   `Scripts/macos-ci-check --landed` the same way and explicitly declare both
   repositories for commit together through `/sase_final`, keeping `dev-45` open. The
   host pushes the commits before starting the second check. Leave chezmoi untouched
   until it passes.
6. If templates were approved, make and check the saved template edit now. Stage
   `chezmoi update -a --force` through `/sase_monitor` with a follow-up and declare the
   chezmoi commit through `/sase_final` so the update runs after it lands.
7. Once the commits have landed and checks and any update have passed, record the return
   and close the bead. If SASE says the bead changed, read it first.

   ```bash
   sase bead return dev-45 -o done \
     -s 'Typing %sa in Capture now puts the SASE recipe on its own indented line' \
     -v 'On the Mac, run `just install-all` in bob-cli. Check that `bob capture-parse -f json -- "Fix it"` reports grammar 66 or later. Type `Fix it %sa` in Capture and check for an indented second line.' \
     -e <bob-cli commit SHA>
   sase bead close dev-45 --note "<what you verified>"
   ```
