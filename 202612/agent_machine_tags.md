---
tier: tale
title: Show @machine on agent tasks and task links in Obsidian
goal:
  "Every armed or agent-owned Bob task, and every eligible link to one, says which
  machine the agent runs on or will run on, from the moment #agent is added."
size: medium
decisions:
  manual_binds:
    ask: Should manually bound agents name their machine too?
    default: true
    why:
      Their notes already record the host; today's docs say manual binds never name one.
    answer: true
  bob_cli_glossary:
    ask:
      Should bob-cli's "Agent Machine" glossary note describe the new Obsidian `@apollo`
      tags?
    default: true
    why: This plan makes the note's current sentence false. It is a bob-cli memory note.
    answer: true
proposed_by: bbugyi200.apollo.dev-1u--review
proposed_with: codex/gpt-6.3-astra
bead: dev-1u
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 15:43:36
status: wip
---

- **BEAD:**
  [dev-1u](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1u/README.md)

# Plan: Show `@machine` on agent tasks and task links in Obsidian

Bob task bead `dev-1u` (Bob task `sase_bob.md#^machine-name-icons`). Bryan asked for two
things:

1. Render `@<machine>` in a task that has `#agent` before sase-bob has created a bead.
2. Render `@<machine>` next to the robot head on task links, starting as soon as
   `#agent` is added, "even if the robot head isn't showing".

His recording shows both gaps. A task with `#agent` and a ` ```sase @apollo ` block
shows only a violet `🤖 agent` capsule. Its recipe card reads `<> +sase ↗` with no
machine. In the daily note, links show a robot and a state pip but no machine, and the
link to the newly armed task shows nothing at all.

The work is in two external repositories: `gh:bobs-org/bob-plugins` (code and docs) and
`bob-cli` (contract docs and one glossary note). This `dev` repo gets no change. **Never
edit files under `~/bob/`.** The vault changes only through `bob plugins sync`.

## What Bryan will see

```text
task line, armed          … change the task)? [🤖 agent @apollo]
task line, claimed        … [[robot] dev-1t] [● Running on apollo · 2m]        (unchanged)
recipe card               <> +sase ↗  @apollo
link, armed, no bead yet  • sase_bob#^critique-sase-recipes @apollo
link, agent running       • sase_bob#^plans-in-obsidian [robot•] @apollo
link, agent queued        • sase#^pretty-sase-text-vars [robot◌] @athena
```

One rule covers all of it: **`@name` in the machine's color is where the agent runs or
will run. On a task link, the robot and pip mean an active agent exists.** The robot
inside the violet task capsule marks a request. When that request is claimed, the link
gains a robot to the left of its tag.

### Which machine is named

The capsule shows the request. A link shows the active agent if present, otherwise the
request. `athena` is an example. Read the default from `agents.writer` and omit the
fallback if it names no configured machine.

| Situation                                                                | Tag                                | Look                                                            |
| ------------------------------------------------------------------------ | ---------------------------------- | --------------------------------------------------------------- |
| Active agent on an open task                                             | winning note's machine, if present | configured hue, or warning style for a removed dispatch machine |
| Armed, valid block `sase @apollo`                                        | `@apollo`                          | configured hue                                                  |
| Armed, no block, or a valid block that names none                        | `@athena` (`agents.writer`)        | same, full strength; tooltip adds `(default machine)`           |
| Armed, block names an unconfigured machine                               | `@zeus`                            | warning color, dotted underline                                 |
| Armed, block invalid (duplicate, unclosed, bad opener, ambiguous indent) | none                               | capsule alone, no link tag                                      |
| Task done or cancelled, or no live `#agent` and no active agent          | none                               | unchanged                                                       |
| No valid `agents.machines` list, or mobile                               | none                               | exactly as today                                                |

"Armed" means an open `#task` whose own line carries a live `#agent`, by the existing
`taskTodoHasAgentTag` rule. Dispatch recognizes `#Agent` too. Keep the capsule's
stricter case-sensitive match (AG4), so only the link can gain a tag in that case.
Blocked `[?]` tasks get the tag with `once unblocked` in the tooltip.

Follow bob-cli's `decisions:task-owned-sase-blocks` and
`decisions:machine-owns-agent-request`. An invalid direct block such as `sase @` must
never flash a default destination. Bob can still assign the default **owner** to report
a refusal. That does not mean the agent will run there. Keep these display rules
separate from routing, and preserve `decisions:task-todos-ask-but-never-block`.

### Tooltips

One shared helper writes the sentence, so the capsule and the link cannot disagree:

- `Will run on apollo` / `Will run on athena (default machine)`
- `Unknown machine "zeus" · fix the name on the sase block`
- For `[?]`, the first two end in ` once unblocked`.

The capsule keeps its two lines and puts the sentence between them. An armed link's
tooltip is `Armed for SASE dispatch · ` plus the sentence with a lowercase first letter.
A robot's tooltip already uses `agentChipModel`. If the task is armed again and the
request has a tag, add `Armed again · ` plus the same request sentence before the click
hint. Never substitute the next request's machine for the active run's machine.

### Look

- The tag is an **empty** `span.bob-agent-machine-tag` with `data-bob-agent-machine` and
  `data-bob-agent-machine-kind`, drawn by `::before { content: "@" attr(…) }`. Copying,
  searching, tag matching, and text alignment therefore never see it.
- Interface font, weight 600, `0.8em` on links (inherit inside the capsule), no border
  or fill, `white-space: nowrap`, no animation.
- Ink starts at `color-mix(in srgb, <hue> 70%, var(--text-normal))`. Raw
  `--color-orange` is about 3:1 on white. Lower the hue share if needed until every
  configured hue measures at least 4.5:1 on plain and lane-tinted rows in both themes.
- Forced colors use `CanvasText`; the unknown kind keeps its underline.
- The tag never changes line height, and the robot must sit at exactly the same place
  with and without a tag.

## What exists today (bob-plugins, paths under `plugins/`)

- `bob-ledger-tools/src/264p-task-sase-machine-pill.js`: shared pill model
  (`taskSaseMachinePillFor`, `taskSaseMachineTitle`, `TASK_SASE_MACHINE_HUE_COLORS`).
  Byte-identical twins are `bob-sase/src/069p-…` and
  `bob-navigation-hotkeys/src/319b-…`, pinned by
  `scripts/test-task-sase-machine-pill-copies.cjs`.
- `bob-ledger-tools/src/142p-agent-machines.js`: `agentMachinesLive`, `agentMachineFor`,
  `agentFactsWithMachine`. `142m-agent-chips.js` already words chips with a machine.
- `bob-ledger-tools/src/138-task-tag-marks.js` and `264-plugin-task-tag-marks.js`: the
  `#agent` capsule in Live Preview (`AgentTagMarkWidget`) and Reading view
  (`annotateAgentTagMark`, `annotateAgentTagsIn`).
- `bob-ledger-tools/src/149a`, `284b`, `284c`, `285a` (`*task-link-agent-marks*`): the
  robot. **Five** sites call `taskLinkAgentMarkModel` (paint and activation in each
  view, plus the command fallback).
- `bob-ledger-tools/src/264a-plugin-task-todos-store.js`: the cross-note index behind
  the TODO pills. `taskTodoFind(path, {blockId})` answers from the open editor's unsaved
  text first, then from an async `cachedRead`, and repaints when an answer changes.
  Metadata cache entries have no fence opener text, so this store is the right source
  for links.
- `taskMarkdownIndex(lines).saseByOwner` (`080b-task-fences-twin.js`) lists every direct
  `sase` fence per task, with `machine`, `invalid`, `ambiguousIndent`, and `closeIndex`.

## Steps

### 1. Fix the recipe card and use one notation

**Bug:** `saseRenderCard` in `bob-sase/src/069-card.js` calls
`saseCardBadges(fence, preview, diagnostics)` and drops `data.machine`, so the
documented machine pill has never rendered. Pass it. The existing test calls
`saseCardBadges` directly and missed this, so test through `saseRenderCard`.

In `bob-sase/src/070-plugin.js`, `scan` loads machines after first paint. On a change
(including first load or removal), use `schedulePaint(true)` and preserve that flag when
coalescing paints. A normal paint skips editors outside `this.documents`, including
every editor when the server is unavailable. Compare color too in `saseSameCardMachine`
so both views repaint a hue-only change. Keep desktop config loading off the render
path. When **Enable language server** is off, `schedule` and `refresh` currently skip
`scan`. Allow the local refresh while keeping `connect()` and server work disabled.
Treat an invalid or empty list as unavailable for the new card badge. Otherwise
`taskSaseMachinePillFor` would label every named machine unknown.

Then change the notation from `● name` to `@name` on the three recipe surfaces: that
card, the opener row (`content: "● " attr(data-bob-sase-machine)` in
`bob-ledger-tools/styles.css`), and the Task Card's Delegate banner
(`bob-navigation-hotkeys/src/355-picker-task-card-delegate-stage.js`). `●` already means
"running" on agent chips, so `● athena` on an unlaunched recipe misleads, and `@apollo`
is what Bryan types. Keep the borders and the dim default there. Update all three pill
twins together. Leave the gateway Pair list's `● athena` alone: it is a device list, not
a statement about where work runs.

Guard the opener pill in both views in `264-plugin-task-anatomy-marks.js`. Anatomy marks
even invalid candidates, and Reading currently adds a pill specifically on invalid or
unclosed fences. Keep their angle brackets, omit the machine for **every** invalid
group, and avoid a second pill where a card renders. A valid named draft keeps its pill.
For a hostless recipe, align the twins' `taskSaseOwnerArmed` with the open-task and
live-tag rules above. It currently accepts retired tags and code examples. Update the
contrary `#agent_plan` assertion in `scripts/test-bob-sase.cjs`.

### 2. One pure model for requests

Add a small ledger-tools fragment (register it in `src/fragments.json`) with pure,
never-throwing helpers:

- `agentRequestIndex(lines, markdown)`: a map from task line to
  `{ recipe: "none" | "valid" | "invalid", machine, blocked }`, for armed open tasks
  only. Use zero-based owner indexes and `markdown.tasks` for checkbox status. No entry
  in `saseByOwner` means no recipe. Otherwise reuse `taskTodoRecipe(markdown, owner)`:
  null means invalid, and a valid named fence keeps its machine even with an empty body.
  `blocked` is true for a `[?]` checkbox.
- `agentRequestsForDoc(doc)`: the same, cached per CodeMirror document. Reuse
  `taskAnatomyNoteModelForDoc(doc).markdown`; do not add another scan.
- `agentRequestMachine(request, config)`: null for a missing request, invalid recipe or
  null config, else `taskSaseMachinePillFor(request.machine, true, config)`. Get
  `config` from `this.agentMachines(memo)`, which is null for a broken list.
- The tooltip sentence, and a builder/painter for the tag span. Keep substantial new
  logic in this fragment. `138-task-tag-marks.js` is already at 993 of 1,000 lines.

Return early unless the text contains `#agent` in any case. Do **not** add fields to
`taskTodosScan` records: they are a public API and a pinned twin of bob-cli.

> [!decision] manual_binds In `agentFactsWithMachine`, a readable `origin: bind` note
> whose `host` slug is a configured machine gets that machine with kind `named`. Any
> other host leaves the facts unchanged, with no warning style. Chips then read
> `● Running on athena · 12m` and `✓ Review · athena · 3`. This is the observed host
> only. Keep manual chips passive and manual cards view-only. Dispatch notes keep using
> `dispatch_host`, falling back to the default for an unstamped claim even if `host`
> differs.

> [!decision] manual_binds = no Leave `agentFactsWithMachine` alone. A robot for a
> manual bind shows no tag.

### 3. The task line

- **Live Preview.** `AgentTagMarkWidget` takes the machine and the tooltip sentence, and
  `eq` compares both. `buildTaskTagMarkDecorations` looks the line up in
  `agentRequestsForDoc` at `line.number - 1` only for `agent` ranges.
- **Repainting.** The capsule now depends on lines below it.
  `taskMarkChangeTouchesFence` matches only openers with at most three leading
  whitespace characters and no bullet, so `- ```sase @apollo` and deeply indented
  openers would leave a stale machine. Pass `extraDirtyLines` (the hook
  `266-plugin-date-marks.js` uses) that returns the visible lines containing `#agent`.
- **Reading view.** Put the tag inside the original `a.tag`, whose text stays `#agent`.
  Find the source line with `ctx.getSectionInfo` and the same mapping as
  `taskAnatomyReadingSectionLine`. Index each section text once per pass. Tasks redraws
  rows a frame later, so the existing `requestAnimationFrame` pass must resolve the
  machine too. Cache the request per row in a `WeakMap` for toggles without `ctx`.
  Record the mapping even for rows rendered while marks are off, without painting.
  Without a reliable mapping, show the capsule alone. `stripTaskTagMark` must remove the
  tag.
- **CSS.** Add a fourth grid column to the capsule. The tag keeps the machine's ink on
  every lane tint.

### 4. Task links

- **Store.** Feed `taskTodoNoteIndex` from both `taskTodoNoteForText` and
  `taskTodoNoteForDoc`, including notes with zero TODOs. Share the Markdown index with
  the TODO scan and attach the request at `record.line - 1` to the internal entry. Build
  a separate signature from uniquely addressable requests (block ID, recipe state,
  machine, blocked). A duplicate ID must drop out of the signature.
- **Refresh.** Track the last request signature alongside `entry.told` in
  `taskTodoNote`, including a reset on unknown so a fresh answer can repaint. In
  `flushTaskTodoChanges`, compare it **before** the equal-TODO-signature `continue`.
  Coalesce changes into one `scheduleTaskLinkAgentMarksRefresh()` before the empty TODO
  paths return. A machine-only edit must neither repaint TODOs nor notify
  `api.taskTodos.onChange`. Keep the existing queued reads and stale-read guards.
- **One resolver.** Share the five calls above. Pass the resolved hit **and** the span's
  or spec's `blockId` (the hit in `284a` lacks that field). Reject missing, done and
  cancelled hits before looking up a request. Preserve the existing agent selection,
  per-pass memoization and waiters for missing or unindexed notes. For same-note Live
  Preview links use the current document's request at the unique block line. Otherwise
  use `taskTodoFind(hit.targetPath, { blockId })`, independent of the TODO toggle. An
  unknown request must never delay an existing robot.
- **Model.** `taskLinkAgentMarkModel` accepts the request. An active agent always wins,
  with `facts.machine` as its tag. With no active agent, a request with a machine gives
  a new state `requested`: no robot, no pip, only the tag. Use the word `requested`,
  because `armed` already means "clickable" in this code. It is not clickable (`role`
  `img`, no `tabindex`), since no Agent Card exists yet. Include the machine's name,
  kind and color in the key.
- **Host.** The tag is a child of `span.bob-task-link-agent`, so there is one tooltip
  and one click target. The robot's pseudo-elements use `inset: 0`; pin them to a
  `1.25em` box so they do not stretch. Adding inline content also changes an
  inline-block's baseline, so check the `-0.14em` alignment. Both the builder and
  painter in `149a` reject a missing pip today. Permit it only for a valid `requested`
  tag, remove the pip attribute, and suppress both masks and their reserved width in
  that state. Reconcile the child, role, focusability and activation in both directions
  on reused Reading hosts. Remove the host when neither a request nor an active run
  remains.
- **Unchanged:** which links qualify, their order (robot and tag, TODO pill, off-clock
  chip), and the **Toggle agent chips** gate, which also covers the new state.

### 5. Contracts and docs

- bob-plugins: `docs/agent-chips.md` (machines, host, the `requested` state,
  eligibility, precedence, tooltip, interaction and vectors including TR3 and TL6. Limit
  the fixed-width guarantee to the robot and pip. Remove "State for tasks armed with
  `#agent`" from Deferred), `docs/bob-ledger-tools.md`, `docs/bob-sase.md`,
  `docs/task-card.md`, and the two affected rows of
  `docs/develop/editor-performance.md`.
- bob-cli: `docs/task-tag-marks.md` "Agent dispatch" is the capsule's authoritative
  contract. Update it before the code it governs, including "exactly two lines" and the
  AG/AR vectors. Update the task-link paragraph in `docs/agents.md` "Agent chip"
  regardless of `manual_binds`, and the manual chip wording if enabled. Cover the
  overview, ledger rule and order after the link in `docs/task-link-marks.md`.

> [!decision] bob_cli_glossary In bob-cli `sase/memory/glossary/machine.md`, replace
> "Surfaces show it as `● apollo` in its configured color." with "Obsidian shows it as
> `@apollo` in its configured color on task requests, task links and recipes." Use
> `/sase_memory_write`, then run `sase memory init` and `just docs-gen` in bob-cli. This
> is an ordinary decision because a dev plan cannot yet name another repository's note
> in `memory:` (bead `dev-1p`).

> [!decision] bob_cli_glossary = no Leave the note and the generated glossary page
> alone.

## Tests

Extend the existing suites; add a file only for the new pure fragment.

| Area                  | Must prove                                                                                                                                                                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model                 | Every row of "Which machine is named"; retired tags and `#agent` in code never count; nested tasks do not inherit                                                                                                                                       |
| Recipe surfaces       | `saseRenderCard` draws `@apollo`, a dim default and a dashed unknown. Test first load, hue changes and removal in both views with the server unavailable or disabled. Invalid openers keep only the marker. Check the Delegate banner too               |
| Capsule, Live Preview | Adding, changing, and removing `@apollo` on bare, bulleted, and deeply indented openers repaints the task line; so does inserting a task between the task and its fence                                                                                 |
| Capsule, Reading      | Tag present after Tasks redraws. `textContent` and `href` stay `#agent`. Toggle off and on restores it, including rows first rendered while off                                                                                                         |
| Store                 | With zero TODOs and TODO marks off, first read and unsaved machine-only edits in another pane repaint links. No TODO events on machine-only edits. Adding and removing a duplicate ID hides and restores the tag. A late read cannot replace newer text |
| Links                 | Requested → queued → running → accepted removes the mark unless rearmed. Active beats armed, even with a different next machine. Returning to requested on the same Reading host clears the pip, button and activation                                  |
| Both views            | Same result for the same link. Managed rows, embed links themselves and code stay bare. Eligible links inside rendered notes and query rows retain their existing coverage                                                                              |
| Interaction           | A requested tag opens nothing by click, key, or command; a robot with a tag still opens its card                                                                                                                                                        |
| Off states            | No new tags on mobile or with a missing, empty or malformed list. The task tag toggle controls capsules and the agent chip toggle controls link marks independently of ring and TODO toggles                                                            |
| Manual binds          | With `manual_binds` on, only a configured bind host is named. With it off preserve the current AC5b behavior. Always prefer the dispatch stamp to an observed host                                                                                      |
| Performance           | Existing budgets hold. Enable the real store and a test machine list in the 2,000-link fixture. Assert requested tags actually render, with no vault reads during render and one queued read per cold target note                                       |

In bob-plugins run `npm ci` on fresh checkout, then `npm run build`, `npm run docs:gen`,
`npm test` and `npm run validate`. Run `npm test` alone because it includes `test:perf`.
Use `npm run docs:check` with `BOB_CLI_DIR` set to the opened bob-cli root so its
`just docs-check` tests both edited trees together. Run `just check` in bob-cli.

**Look at it.** Extend `scripts/preview-task-link-agent-marks.cjs` and its
`.template.html` fixture with the tag, the requested state, and the capsule in light,
dark, forced colors, and lane tints. Have it measure contrast and robot position. Open
the images and fix what looks wrong. Extend
`scripts/obsidian-task-link-agent-marks-e2e.cjs` with an isolated two-machine config and
an armed target in another note whose fence changes from `@apollo` to `@athena`. That
runner needs Obsidian and `xvfb-run`, which apollo lacks. If no reachable host has them,
say plainly in the return that it was not run.

## Delivery

1. Open both repositories with `/sase_repo`. On apollo this currently fails: free space
   (about 17 GB) is under the configured 20 GiB clone floor. If it still fails, do not
   lower the floor, clone another way, or delete files you did not create. Ask Bryan
   with `/sase_questions`.
2. Start from the latest upstream of each. Bead `dev-1t` may be changing the Agent Card
   at the same time; this plan does not need to touch the card's own files.
3. Bump the versions of the three changed plugins as that repository does for features.
4. Run `bob plugins sync` as bob-plugins' `AGENTS.md` requires. Never pass `-F`.
5. Record the return, then close the bead:

   ```bash
   sase bead return dev-1u -o done -s '<summary>' -v '<how to check>' -e <commit SHA>
   sase bead close dev-1u --note "<what you verified>"
   ```

   For `-v`: arm a task with ` ```sase @apollo `, see `@apollo` in its capsule, then
   link it from today's note and see `@apollo` after the link before any robot appears.

## Not in this plan

File any of these through `/sase_new_task` only if they turn out to matter:

- Tags inside managed BLOCKS, LINKS, and DEPENDS ON chips, which have no robot either.
- `#agent` in Tasks query results, which keep native tags by contract. Links inside
  those rows do get the tag.
- Task pickers, the Task Card header, Bob Mac Capture, and mobile.
