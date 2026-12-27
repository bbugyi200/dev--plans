---
tier: tale
title: Show bob's agent-wait messages in Bob Mac Capture, then close the epic
goal: "Bob Mac Capture shows bob's own sentence when an agent has a task or a label
  holds agents, and epic dev-2c.1 and its task dev-2c are closed.

  "
size: small
proposed_by: bbugyi200.athena.dev-2c.1.land
proposed_with: claude/opus
bead: dev-2c.1
create_time: 2026-12-27 07:47:29
status: wip
---

- **PARENT:**
  [202612/relation_agent_waits.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md)
- **BEAD:**
  [dev-2c.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2c/dev-2c.1.md)

# Plan: Show bob's agent-wait messages in Bob Mac Capture, then close the epic

This is the last work of epic `dev-2c.1` (`plan:202612/relation_agent_waits.md`). The
land agent checked everything else, and note "Landing triage" on `dev-2c.1` has the
results. This tale also closes the epic, because no land agent runs after it.

## What is wrong

The epic's plan said that Bob Mac Capture shows bob's `message` as it is and needs no
change. That is not true in two places.

1. **A held row prints a code.** bob no longer offers a task that an agent has. It
   reports the task in `relation_held[]` with the new reason `has_agent`. The Mac does
   not know that reason, so completing "Fix the parser" shows
   `🪢 “Ship it #agent” starts after “Fix the parser” · not offered: has_agent`.
2. **A label that only holds agents says nothing.** The Mac shows
   `relation_successor.message` only when the label has `offers_source`. A label that is
   in `relations.agent_wait_labels` but not in `successor_labels` has `holds_agent`
   instead, and no `verdict`. "starts after" is in both lists, so nobody sees this
   today.

This is what bob sends (real output, shortened):

```json
{
  "text": "Ship it #agent",
  "reason": "has_agent",
  "starts_after": {
    "note_path": "work.md",
    "block_id": "fix",
    "text": "Fix the parser"
  },
  "message": "“Ship it” has an agent · it starts when “Fix the parser” lands",
  "relation": {
    "label": "starts after",
    "key": "starts after",
    "event": "done",
    "after": []
  }
}
```

```json
{
  "candidates": [
    { "label": "waits for", "replacement": "|\"waits for\"", "holds_agent": true }
  ],
  "relation_successor": {
    "source": {},
    "target": {},
    "message": "⧗ “Fix the parser” has landed · starts right away",
    "agent_wait": { "tagged": true, "label": "waits for", "state": "finished" }
  }
}
```

`message` in a held row has no `🪢`. bob-cli's `docs/task-dependencies.md` §12.18 ("Held
notice, `has_agent`") gives the full line:
`🪢 “‹S›” has an agent · it starts when “‹T›” lands`, or
`🪢 “‹S›” already has an agent`.

## Rules

- Open the repository with `/sase_repo` (`gh:bobs-org/bob-mac-capture`) and read its
  `AGENTS.md` first. No other source repository changes.
- `decisions:mac-capture-is-a-thin-client` (bob-cli) governs this. The Mac shows bob's
  words and never works out a wait itself. New fields decode as optional, so an older
  `bob` still works.
- Never edit files in the Bob vault.

## Changes in bob-mac-capture

1. **Held rows.** Add an optional `message` to `CaptureRelationHeld` in
   `CaptureRelationSuccessorModels.swift`. In
   `CaptureRelationHeldPresentation.heldNotice`, a row with a `message` that is not
   blank becomes `🪢 ` plus that message, word for word. `already_planned` still shows
   nothing. Every other row keeps its present text.
2. **Labels that hold agents.** Decode `holds_agent` on `CaptureCompletionCandidate` as
   `holdsAgent`, false when missing.
   - Add the case `holds` to `RelationSourceEffect`: symbol `hourglass`, text
     `holds agents`, the successor label's tint, and never closing or dimming the
     source.
   - `relationLabelSourceEffect` gives `.holds` only when the label does not complete,
     cancel or offer.
   - The slot for `.holds` shows `message` in the neutral `.offers` style without a
     verdict. With no message it shows `hint`, muted.
   - The label pill in the live sentence, its spoken text, the row's capsule and the
     row's badge treat `.holds` like `.offers`, with their own symbol and words.
   - A label that is in both lists looks as it does today.
3. **Tests.** In `CaptureCoreTests`: both `has_agent` sentences, decoding with and
   without `message` and `holds_agent`, the `.holds` slot with a message, with only a
   hint, and with neither, and the row badge. In `CaptureRelationPanelTests`: selecting
   a label that only holds agents shows bob's message, and "starts after" stays
   `.offers`. Use the JSON above inline. Do not regenerate the other fixtures.
4. **Docs.** In `docs/protocol.md`, add `message` to the `relation_held` row and
   `holds_agent` to the `offers_source` row.

## Checks

1. `just portable-check` on athena, and `just docs-check`.
2. The scratch type check on the Mac that `AGENTS.md` describes. If the Mac is offline,
   say so and go on.
3. `Scripts/macos-ci-check`, through `/sase_monitor`, before the change lands. It tests
   these files on a temporary branch, so it needs no commit. Its `--next` text must tell
   the follow-up agent to fix a red run, or to do the closeout below after a green one.

## Closeout

Do this in the turn that also commits the change, once `Scripts/macos-ci-check` is
green. Do not wait for the commit, its push or its CI.

1. Run `sase bead read dev-2c.1 -r "Closeout"` and check that nothing new was noted.
2. Run `sase bead epic-symbols dev-2c.1`. It listed nothing at landing. If it lists an
   entry now, remove that symbol's need for it, or re-key the line to a bead that is
   still open.
3. Check that the setting is still live on athena, apollo (`ssh apollo`) and the Mac
   (`ssh mac`): `bob agents requests -f json` answers `schema_version` 4 and lists
   `starts after`. If athena or apollo is not live, use `-o partial` in the next step
   and name what is missing. If the Mac is asleep, say so in the closing note.
4. Record the return on the task **before** closing the epic. `dev-2c` requires one, and
   it closes by itself with the epic:

   ```bash
   sase bead return dev-2c -o done \
     -s "A tagged Bob task now waits until every task it starts after has landed, then launches by itself" \
     -v "Link B 'starts after' a running A and tag B #agent: B shows the hourglass chip and has no bead, then launches once A lands. B's workspace has A's commit." \
     -e plan:202612/relation_agent_waits.md \
     -e research:202612/relation_agent_waits/relation_agent_waits__final.md
   ```

5. Close the epic with `sase bead close dev-2c.1 --note "<verification>"`. The note must
   say:
   - what this tale changed and which checks passed;
   - that the "Landing triage" note has the other checks and what became of every
     follow-up (`dev-2n`, `dev-2o`, `dev-2p` and `dev-2q` are new);
   - that acceptance drill 11, B's workspace containing A's commit, is confirmed only in
     SASE's source, and Bryan's first real pair will prove it;
   - the command left for Bryan:
     `bob relations describe "starts after" "It begins once the other task is out of your hands."`
   - the off switch: untag the waiting tasks first, then remove `agent_wait_labels` from
     chezmoi's `home/dot_config/bob/config.yml` and apply. Removing the line alone
     starts every waiting task.

   Never use `--force`. If the close is refused, fix what it names and close again.

6. The `dev` repository has no Justfile, so there is no `just symvision` to run. Say
   that in the final response.
7. Set `status: done` in the frontmatter of the epic's plan file, at the PLAN path that
   `sase bead read dev-2c.1` shows.
8. Run `sase bead read dev-2c -r "Confirm that the task closed with its epic"`. If it is
   still open, run
   `sase bead close dev-2c --note "Delivered by epic dev-2c.1; see its closing note."`.
   It has no parent, so stop there.
9. Commit through `/sase_final`. The repository's `AGENTS.md` also asks for
   `Scripts/macos-ci-check --landed` after the push. Submit the commit first, then start
   that check through `/sase_monitor`, with a `--next` that fixes a red run in a new
   commit. The beads stay closed either way.
