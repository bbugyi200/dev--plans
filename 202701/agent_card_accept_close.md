---
tier: tale
title: Close the Agent Card and its task like Ctrl+Enter on Accept & close
goal:
  Accept & close on the Agent Card closes the bound task through the same pipeline as
  Ctrl+Enter, accepts the run, and closes the card, from every place the card opens.
size: medium
proposed_by: bbugyi200.athena.dev-6c--review
proposed_with: codex/gpt-6.3-astra
bead: dev-6c
create_time: 2027-01-02 10:02:05
status: wip
---

- **BEAD:**
  [dev-6c](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-6c/README.md)

# Close the Agent Card and its task like Ctrl+Enter on Accept & close

Bead: `dev-6c`. All code is in `bob-plugins` (open `gh:bobs-org/bob-plugins` with
`/sase_repo`). `sase`, `sase-bob`, and `bob-cli` need no code change; see
[Out of scope](#out-of-scope).

## What is wrong

Bryan's recording shows `Accept & close` on a run he reached with the `]s` walk (REVIEW
1/6):

1. "Accepted and closed." appears, but the card stays open. It repaints as `✓ Accepted`
   and waits for `Esc`.
2. The task becomes `[x]`, but it stays under `## In Progress`, and the walk does not
   move on. `Ctrl+Enter` on the same row would have filed it under Done & Canceled and
   landed on the next review task.

Causes:

- `agentCardActionFinished(true)` in
  `plugins/bob-ledger-tools/src/271l-plugin-agent-card.js` only repaints from the
  metadata cache. Nothing closes the modal.
- `agentCardRunAction` hands the whole close to `bob agents accept`. That verb
  (`bob-cli/src/native/agents/accept.rs`) flips the task tree on disk, finishes waiting
  tasks, and writes the agent note. It never does the rest of what Task Status Cycler
  does for `Ctrl+Enter`.

| Part of a `Ctrl+Enter` close                                    | Accept today                       |
| --------------------------------------------------------------- | ---------------------------------- |
| Settle the note: lane section, counts, badges                   | Missing until `bob task reconcile` |
| Take the task's links out of today's open Pomodoros             | Missing until reconcile            |
| Took card                                                       | Missing                            |
| Recover Blocked dependents, requirement audit, successor offers | Missing, or late                   |
| Advance the `]s` walk from a landed row                         | Missing                            |
| Same-day reopen receipts, editor undo                           | Missing                            |
| Finish `closed after` tasks                                     | Works                              |

## Design

**Accept is `Ctrl+Enter` on the bound task, then `bob agents accept`.** The cycler owns
closing tasks, so it gets one new public method. Ledger Tools calls it, then asks bob to
settle the run. bob already handles a task that is Done: it writes only the agent note.

```text
Accept (Enter or click)
  -> re-check the run and the bound task
  -> cycler api.closeTask      mail guard -> Answer Card -> Took card -> write
       onClosed: the Agent Card closes here
       -> settle note -> dependents, today's links, successors -> walk advance
  -> await the cycler's closed-after batch, save open notes, verify the close
  -> bob agents accept         writes only the agent note
```

The close comes first because it can be cancelled (`Esc` on the Took, Answer, or Mail
card). An accepted run on an open task would be wrong. The reverse, a closed task whose
run is still in review, is what a plain `Ctrl+Enter` leaves today, and Accept can be
retried.

Governing decisions in `bob-cli`: `decisions:answering-advances-the-walk`,
`decisions:successor-jump-parks-the-walk`, `decisions:questions-file-before-done`,
`decisions:closed-after-links-close-the-waiting-task`,
`decisions:unblocked-tasks-are-offered`, `decisions:walk-landings-take-half-a-second`,
`decisions:task-card-agent-stage`, `decisions:lane-sections-follow-the-lanes`,
`decisions:closing-a-planned-task-asks-how-long-it-took`,
`decisions:took-card-opens-while-a-timer-runs`,
`decisions:bob-owns-recurring-occurrence-spawn`, `decisions:servers-queue-note-writes`.
This plan follows them and changes no memory.

## Work

### 1. Task Status Cycler: `api.closeTask` (api version 9)

Add a fragment next to `161-plugin-completion-links.js` (list it in `src/fragments.json`
and install its mixin in `200-install-methods.js`). Expose the method on the frozen api
in `110-plugin-lifecycle.js` and bump its version there.

```js
closeTask({ path, blockId }, { openingKeys, reviewOrigin, isCurrent, onClosed }?)
// -> { ok: true, walked }
// -> { ok: false, reason }
```

| `reason`                         | Meaning                                            |
| -------------------------------- | -------------------------------------------------- |
| `kept`                           | Bryan cancelled one of the cards. Nothing closed   |
| `busy`                           | Another close or walk answer is in flight          |
| `done`, `recurring`, `cancelled` | Not a task this method closes. Nothing was written |
| `missing`, `failed`              | The task could not be found or written             |

It never rejects. Model it on `handleActiveTaskBlockLinkOpenDone` and
`toggleSelectedTaskLink`: this is `Ctrl+Enter` on an embedded Task Link, without the
link. Reuse their helpers and do not write a second close pipeline.

- **Guard.** Use `beginCtrlEnterTaskGesture` / `endCtrlEnterTaskGesture`. Keep the
  gesture outside `enqueueTaskReferenceMutation` so it can await helpers that use that
  queue.
- **Resolve.** Flush pending task settles first. Resolve with
  `{ pathPart: "", blockId }` and `originPath: path`. Prefer an editor that shows the
  note in Live Preview or Source mode, the active one first (`cyclerTookCaptureViews`,
  `cyclerEditorIsHidden`). Otherwise write through the vault. Panes that disagree give
  `failed`. Check uniqueness (`tookLookupTask`), fences and the `#task` filter before
  descending. Reject bank and requirement roots before any child write. The cache and
  `findBlockLineInSourceText` can pick one of several matches. Supply a
  `taskStatusPredicate` that includes Blocked and Cancelled so both reach their own
  paths.
- **Walk.** Check the original cursor **before** moving it. Use a borrowed
  `reviewOrigin` only for the same path and block ID. Otherwise call `walk.capture` only
  if the active cursor is already on this exact task. A card opened on task B while the
  walk stands on task A must never answer A. A `{ busy: true }` capture stops the
  gesture. Settle a captured origin on every exit. Leave a borrowed one alone unless the
  task closed.
- **Cursor.** If the note is in the active editor, put the cursor on the task's row
  before the Took check, as `Ctrl+Enter` would have it.
- **Ask.** Mail guard for the tree, then `askQuestionClose`, then the Took card, then
  `fileQuestionForTarget`. Pass the caller's `openingKeys` on, including through
  `confirmCyclerMailCloseForResolvedTree` to `confirmCyclerMailCloseIfNeeded`. Keep the
  group refusal for unsettled questions. After prompts, await the caller's `isCurrent`
  and revalidate the targets before filing or writing, even if Took was bypassed. Use
  the updated target from `fileQuestionForTarget` after filing.
- **Took card.** `openTookCaptureBeforeClose` refuses when the active file or the cursor
  row is not the task. Add an input flag for a close without an origin row, which skips
  those two checks and keeps `isCurrent`. Set it when there is no active editable view
  of the task, including Reading view on the task note. Otherwise the hidden editor's
  cursor or a dashboard or ledger cursor can cause `stale_before_open`.
- **Write.** Close the embedded tree with `completeResolvedTranscludedTaskTargetTree`,
  since Accept promises to close embedded tasks. Its writes pass no settle policy, which
  means `none`, so add an optional one that existing callers leave out. Use `deferred`
  with `settleNonEditor: true`: vault notes settle in their own write, and editor rows
  do not move under the tree. Pass the options through both recursive helpers in `170`.
  For each touched editor capture a settle identity with
  `closeSettleSnapshotForTaskStatus` before writing and settle once with
  `settleCloseInActiveEditor` after the tree. Do not use `immediate` per row: a settled
  child shifts its parent's line, and the editor write then falls through to the vault.
- **Other panes.** Both the guard in `187` and the writer in `170` carry just one
  `activePath` and editor into children. Resolve each child's own live editor for both
  passes, keeping the parent as the link origin. In this mode stop on a stale editor or
  refused editor write. The normal fallback in `144b` can write an older vault copy that
  a later save overwrites.
- **Tree eligibility.** Keep the guard's list and the writes identical. For this call
  only, include a Blocked root in `collectCyclerMailCloseTargetsFromResolvedTree` and
  the tree writer. Pass `forcedStatusPredicate: isCtrlEnterRootClosingStatus` on the
  root write too (`190` otherwise rejects `[?]`). Run
  `recoverProjectResidentsAfterPrjUnblock` after it as the row gesture does. Skip open
  recurring children and their subtrees in both passes, as
  `bob-cli/src/native/task_complete/tree.rs` does. Otherwise `181` can spawn another
  occurrence. Keep Blocked children skipped.
- **Partial writes.** Check the root's path and block ID in `result.closed`, as in
  `161`. A child's write alone makes `result.changed` true. Propagate a failed write of
  a guarded child in this mode so the root stays retryable. If only children closed,
  settle and finalize those closes with their requirement owners, report the partial
  change, and return `failed`. Skip `onClosed`, the root Took record, walk advance and
  acceptance. An answer already filed also survives a later failure.
- **`onClosed`.** Call it once, right after the root's write lands and before
  `finalizeTaskLinkCloseForJump`. A throw in it changes nothing.
- **Finish.** `finalizeTaskLinkCloseForJump` with `todayLinksPath`, `closeAfterBatch`,
  requirement owners, and the Took choice, then `finishCtrlEnterTaskGesture`. Carry over
  `linkOrder`, the successor notice and jump boxes, return mode for a walk, and
  `excludeRefs` as in `161`. For a vault write leave `activePath` unset. Otherwise
  `addTodayLinksContext` can call `editor.getValue()` on a missing editor if the task
  lives in today's note. `walked` is true when a walk origin was continued as complete.
- **Waiting tasks.** On a walk, `164b` starts `closeAfterBatch.run()` without awaiting
  it. For `closeTask` await that same promise after the walk before returning to Ledger
  Tools. Calling `run()` again drains nothing (`136a`). The batch saves editors and can
  write the agent note itself, so it must finish before Accept. Keep existing gestures'
  timing.

### 2. Bob Ledger Tools: Accept uses it, and the card closes

`271l` is at 994 of 1,000 lines. Put the accept flow in a new fragment after it, and
move `agentCardFileAnswer` and its neighbours there if room is needed. Register the
fragment in `src/fragments.json` and any new mixin in `310-install-methods.js`.

For `accept` in `agentCardRunAction`:

1. Mark the card busy. Keep the run and task link from the facts used to paint it
   (`model.task` is just a title). Recheck the actual agent note, for example with
   `bob agents show -a STEM -f json`. `agentCardNote` and `agentCardTaskLink` both use
   the metadata cache. If the dispatch run, state or binding changed, or the run is
   logged, stop with the existing `state_conflict` notice before anything closes. Clear
   busy on every refusal or error while the card is open. Pass this check as `isCurrent`
   across prompts, also stopping if the modal was dismissed or replaced before the first
   write (`agentCardBackOut` can close while busy).
2. Feature-detect `api.version >= 9` and `closeTask`. Before a cycler write, check the
   binding against `bob agents requests -t LOCATOR -f json` using the agent note's task
   link. Compare `request.residence` and `request.block_id` with the resolved note path
   and block ID. Stop on a mismatch, ambiguity, a failed check or `request.queued`.
   Otherwise the plugin could close a task that `accept.rs` would refuse before any
   write. Use the agreed live task text for `gmailTaskWiresForRow`, including child
   links. `agentCardBoundTask` reads disk and its line is 1-based. Call `closeTask` with
   `openingKeys: ["Enter"]` unless the task is a Gmail Task, which Accept leaves open.
3. Act on the result:
   - `ok`: the card has closed through `onClosed`. Continue.
   - `kept` or `busy`: free the card and show nothing more. It works as before the
     press.
   - `missing` or `failed`: free the card and say "Could not close the task. The run was
     not accepted." Preserve any specific conflict or partial-write notice.
   - `done`, `recurring`, `cancelled`, a Gmail Task, or an older cycler: continue as
     today, `agentCardFileAnswer` included. On a Done retry skip the Answer Card if
     `answerCardQuestion` already reports `filed` or `declined`, so retrying a failed
     acceptance cannot file the answer again. Keep the unreadable-task fallback for the
     old cycler. A failed lookup on v9 must not silently delegate an open task to the
     disk-only close.
4. Save open editors with `projectLifecycleSaveOpenMarkdownViews`. Check `saved.ok`.
   After a cycler close or `done`, verify that the same unique block is still Done on
   disk and the run still names it. A save alone cannot prove this, especially after a
   successor card or walk. If saving or verification fails, skip Accept, release any
   open card and report what failed. Never close a reopened task a second time.
5. Run `bob agents accept` with the same arguments as today.
6. On success, close the card if it is still open. Request changes and Drop keep the
   repaint they have now.

Notices:

| Case                          | Notice                                                                                                                                                                                                               |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Accepted, no walk landing     | `Accepted and closed.` as today, or the email wording                                                                                                                                                                |
| Accepted with `walked`        | None. The walk composes one toast with the Done, Took or successor result                                                                                                                                            |
| Task closed, run not accepted | `The task is closed, but the run was not accepted: <reason>. Open its Agent Card and accept again.` Always shown for a confirmed close. Use a safe reason as in `agentCardActionNotice`, never raw subprocess output |

`closed after` results now come from the cycler's own notice. Make sure they show once.

`taskAgents.open` gains two additive things: an optional `reviewOrigin()` callback,
whose value goes to `closeTask`, and an argument to `onClose`, `{ taskClosed: true }`,
when the cycler closed the opener's task. Thread them through `271p`, `openAgentCard`
and `AgentCardModal`. Match the opener's path and task block ID to the binding before
borrowing its origin or reporting its task closed. Preserve the ordinary close callback
for every other exit, including Gmail.

### 3. Bob Navigation Hotkeys: Accept from the Task Card's Agent stage

The Task Card holds the walk origin while the Agent Card is on top, and it already
closes when the task was closed there. In `355c-picker-task-card-agent-runs.js`, pass
`reviewOrigin: () => this.reviewOrigin`. When `onClose` reports `taskClosed`, drop that
origin synchronously before `this.close()` so `350` does not also schedule
`settleReviewOrigin`. The cycler advances once after the successor card. Keep this
change to a few lines: this bundle has little room.

### 4. Docs, versions, deploy

- `docs/agent-chips.md` (item 9, and the paragraph after the list),
  `docs/question-tasks.md` (the Accept row), `docs/task-status-cycler.md`,
  `docs/task-card-agent-runs.md`, and `docs/develop/plugin-apis.md` (cycler v9,
  `taskAgents.open`). Say that Accept closes the task as `Ctrl+Enter` does, that an
  embedded email task now asks with the Mail Close Card, and that the card closes.
- Bump the three manifests. Run `npm run build`, `npm run docs:gen`, and
  `bob plugins sync`. If sync refuses, follow the repo's `AGENTS.md`; never pass `-F`
  unasked.

## Tests

Unit tests, in the existing `scripts/test-*.cjs` style, added to `test:unit`:

- **Cycler.** Close in the active editor, in another pane, and with the note closed.
  Each files the row in the closed section, writes `completion` and `closed_at`, and
  retires today's link. Cover a same-note child above its parent, a child in another
  dirty pane, an open recurring subtree, a Blocked question root, a Blocked child and a
  vault-only task in today's note. Check no writes on preflight refusal or `Esc` on each
  prompt. Separately test a failed child write, a failed root after a child closes and a
  failed root after filing an answer. Only actual closes are finalized and no run is
  accepted. On success `onClosed` fires once before successors. Update the exact v8
  assertions in
  `scripts/test-task-status-cycler-{complete-vectors,parked-successors,promotion-verdicts,task-links-api}.cjs`.
- **Walk.** A landed row advances once. The cursor on another task's landing in the same
  note must not advance. A borrowed origin is used once on a close and is untouched on
  `kept`. Exercise the new callback and the existing no-argument return in
  `test-navigation-task-card-agent-runs.cjs`. A pinned successor parks the walk.
- **Ledger Tools.** Hold the walk's closed-after promise open. Assert that one batch
  finishes before the final save and `bob agents accept`. A changed run or binding,
  queued task, duplicate ID or dismissed card during preflight closes nothing. The card
  closes on success and stays usable on `kept`. A bob failure after the close shows the
  partial notice. Retry a settled question without a second filing. A failed save or
  reopened root prevents acceptance. Gmail, Done, recurring, and older-cycler paths
  still work. Update `AC-card-11a` and `AC-card-19`, which expect a repaint after
  Accept. Adapt the fake saves, bob replies and modal in
  `test-ledger-tools-agent-card.cjs` and `test-ledger-tools-question-close.cjs`.

One e2e, `scripts/obsidian-agent-accept-e2e.cjs` (`test:e2e:agent-accept`), on the
question-close harness with real keys and a real bob in its scratch vault. Seed an area
note with `## Tasks`, `### In Progress` and two review runs. The harness has no Vim
mapping for `]s`, so use the same `jump-to-next-due-task` command via its default
`Ctrl+Alt+J`. Check the files on disk and that the card is gone on success.

1. The recording: land on a REVIEW row, open the card, press `Enter`. The row is under
   Done & Canceled, the run is `accepted`, and the walk is on the next row.
2. Open the Agent Card in Reading view on a task linked under today's open placeholder.
   The Took card opens, the `Enter` still held from Accept does not answer it, and `Esc`
   leaves every file byte for byte the same with the Agent Card usable.
3. The card opened from the agents dashboard, with the task's note closed.
4. The card opened from the Task Card on a landed row: both close, and the walk advances
   once.

In `obsidian-question-close-e2e.cjs`, drop the two manual `agentCardModal?.close()`
calls and assert that the card closed itself.

## Verify

Run `npm ci` first. Ask for capacity before each heavy step with
`sase role request worker '<what and why>'`. Independent checks can run at the same time
within the capacity granted.

- `npm run build:check`, `npm run validate`, `npm run docs:check`, `npm test`.
- `npm run test:e2e:agent-accept`, `npm run test:e2e:question-close` (`--part record`
  and `--part no-record` can run together), and
  `xvfb-run -a node --experimental-websocket scripts/obsidian-task-card-agent-e2e.cjs`.
  Set `BOB_BIN` for the first two.
- Look at a screenshot from case 1 after `Enter`.

## Out of scope

- **`bob agents accept` in a terminal.** It still leaves the lane section and today's
  links to `bob task reconcile` (see `bob-cli/docs/task-status-hooks.md`). Took,
  successors, and the walk need Obsidian, and the card is where Bryan accepts.
- **Request changes and Drop.** They leave the task open, and the card's repaint shows
  the new state.

## Finish

Never edit vault files by hand. Before closing the bead, record its return, then close
it:

```bash
sase bead return dev-6c -o done \
  -s 'Accept & close now closes the task like Ctrl+Enter and closes the Agent Card' \
  -v 'Reload Obsidian, press ]s to a REVIEW task, open its Agent Card, press Enter: the card closes, the task moves to Done & Canceled, and the walk moves on' \
  -e <bob-plugins commit SHA, or the plan ref if there is no SHA yet>
sase bead close dev-6c --note "<what you verified>"
```
