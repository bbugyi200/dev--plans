---
tier: epic
title: Write forks and steps in SASE blocks with real editor help
goal: "Typing %{ a | b } and --- in a SASE block, in Obsidian or the capture panel, is
  at least as well supported as in the prompt composer: nothing you typed is ever
  deleted, the right models are offered, each step says whether it waits, and the saved
  card shows how many agents will run.

  "
research:
  - ref: research:202701/sase_block_forks_and_steps/sase_block_forks_and_steps__final.md
    why:
      Sets the server-side design, the typing and menu rules, the three messages, and
      the order of fixing completion first
decisions:
  model_fork:
    ask: Should typing | after %m:opus turn it into a fork?
    default: true
    why: It is the fastest way to compare models, and %m:opus| means nothing today
    answer: true
  model_menu:
    ask: Should the model menu open by itself after | in a fork of models?
    default: true
    why: Picking the next model is almost always the next thing you do there
    answer: true
  first_step:
    ask: Which kind of step should Ctrl+Space list first?
    choices:
      waits: The step that waits for the one before it; adds %wait for you
      now: The step that starts right away; a plain --- line
    default: waits
    why: Forgetting %wait costs an extra agent and compares nothing
    answer: waits
  leader_wait:
    ask: Should Ctrl+G then - also add %wait?
    default: false
    why: It matches the composer, and the step label shows the result at once
    answer: false
  contract_record:
    ask: Record the new "ask once after an edit" rule in bob-cli's decisions?
    default: false
    why:
      You didn't ask for a memory change; without it, rule 9 of that record has an
      unlisted exception
    answer: true
phases:
  - id: edits
    title: Stop completion from deleting text in a fork (sase-core)
    depends_on: []
    size: medium
    description:
      "edits: end every completion at the edge of its branch, and complete values inside
      %m:%{…}, named branches and = shortcuts."
  - id: steps
    title: Read steps the way the planner does, and flag three mistakes (sase-core)
    depends_on: []
    size: medium
    description:
      "steps: share one step splitter with the planner, add the cut-fork,
      lost-first-step and empty-branch messages, and hide directives that blocks refuse."
  - id: typing
    title: Add the typing edits and their shared case file (sase-core)
    depends_on:
      - steps
    size: medium
    description:
      "typing: answer typed {, | and } with edits, write the case file every editor
      runs, and expose the rules to Python."
  - id: menus
    title: Add the menus and step labels (sase-core)
    depends_on:
      - edits
      - steps
    size: medium
    description:
      "menus: offer models and efforts after |, the two kinds of step, earlier step
      names in %wait:, and a label for each step line."
  - id: note-typing
    title: Use the typing edits and menus in Obsidian (bob-plugins)
    depends_on:
      - typing
      - menus
    size: medium
    description:
      "note-typing: apply the new edits with one undo each, ask once after an edit, and
      extend the shared completion contract file."
  - id: note-view
    title: Show steps and agents in Obsidian (bob-plugins)
    depends_on:
      - note-typing
    size: medium
    description:
      "note-view: draw the step line, add Ctrl+G then -, and show the agent chip and its
      details on the saved card."
  - id: panel-typing
    title: Use the typing edits and menus in the capture panel (bob-mac-capture)
    depends_on:
      - note-typing
    size: medium
    description:
      "panel-typing: request server edits for typed {, | and }, apply them with one undo
      each, and adopt the contract file from note-typing."
  - id: panel-view
    title: Show forks and steps in the capture panel (bob-mac-capture)
    depends_on:
      - panel-typing
    size: medium
    description:
      "panel-view: color forks, explain a step in the footer, and add both step actions,
      turning a one-line recipe into a block first."
  - id: composer
    title: Move the prompt composer to the shared rules (sase)
    depends_on:
      - typing
    size: small
    description:
      "composer: move sase's core pin and replace the composer's own fork editing with
      the shared rules, so 1,000 stays 1,000."
proposed_by: bbugyi200.athena.dev-69.plan
proposed_with: claude/opus
parent_bead: dev-69
decided_by: reviewer
decided_via: tui
create_time: 2027-01-01 21:10:31
status: wip
---

- **PROMPT:**
  [prompts/202701/recipe_forks_and_steps.md](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202701/recipe_forks_and_steps.md)

# Write forks and steps in SASE blocks with real editor help

Sponsor: `dev-69`. Read it with `sase bead read dev-69 -r "<why>"`. The design comes
from `research:202701/sase_block_forks_and_steps/sase_block_forks_and_steps__final.md`,
which the swarm's lead wrote after launch. Bryan had not reviewed it when this plan was
proposed.

A **fork** is `%{ a | b }`: one agent per branch. A **step** is the prompt after a `---`
line.

## The idea

**Fix completion first, then put all the help in SASE's language server.** Today,
accepting a suggestion can delete the rest of a fork, so more menus would do more
damage. Obsidian and the capture panel already share that server, so neither has to
learn the syntax.

## What you will see

**Comparing two models.** `▮` is the caret.

```text
%m:op▮               Tab                 %m:opus▮
%m:opus▮             |                   %m:%{opus | ▮}        the menu offers sonnet, haiku, ✓ opus
%m:%{opus | s▮}      Tab, then }         %m:%{opus | sonnet}▮
```

**Adding a step.** Ctrl+Space at the end of a line offers _Next step, waits_ and _Next
step, starts right away_. In Obsidian the `---` continues as a thin rule labelled
`step 2 · waits`. In the capture panel, the footer explains the step while the caret is
on its line.

**After saving,** the Obsidian card shows `3 agents`. Its details list who runs, who
waits and who returns the task. A recipe SASE can't plan shows a red `Can't start` with
the reason.

## What I checked, and one correction

I ran the report's examples through the installed server (0.50.0) and SASE's read-only
planner. The deleted text, the missing models, the `Fix` model, the cut fork and the
indented `---` all behave as the report says.

**One row is wrong.** A leading `---` pair hides your first step only when a line
between the two contains a colon:

| Block                                         | Agents                         |
| --------------------------------------------- | ------------------------------ |
| `---`, `Explain caching.`, `---`, `Compare.`  | 3: both steps and a land agent |
| `---`, `Explain: caching.`, `---`, `Compare.` | 1: the first step is gone      |
| `---`, `%m:opus Explain.`, `---`, `Compare.`  | 1: the first step is gone      |

`%m:` contains a colon, so this is easy to hit. The message appears only in the cases
that lose a step.

Two more findings shape the plan:

- **An error in the editor also stops the launch.** SASE refuses a block whose analysis
  has an error. That is right for the two new errors: one block can't be planned today,
  and the other silently drops a step.
- **sase-bob and bob-cli need no code.** The preview already reports the agents, steps,
  owner and refusal, and the Obsidian plugin already receives it.

## Changes to the request

| You asked for                     | This plan does                                               | Why                                                                                   |
| --------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| Support in Obsidian and the panel | Builds it in `sase lsp`, with thin changes in each editor    | `decisions:recipe-completion-has-one-contract` (bob-cli): editors never parse recipes |
| UX only                           | Fixes completion and adds three messages first               | Good menus on top of silent mistakes aren't good support                              |
| As good as the composer           | Leaves out three of its habits                               | It changes `1,000` to `1, 000`, splits a `\|` inside quotes, and uses separate panes  |
| `---` support                     | Names the choice: wait, or start right away                  | It is the costly difference, and three dashes don't show it                           |
| _Not mentioned_                   | Shows agent totals only from SASE's plan of the saved recipe | Counting punctuation gives wrong numbers                                              |
| _Not mentioned_                   | Moves the composer to the same rules                         | Otherwise two versions of the rules drift apart                                       |

## Rules for every phase

- Open repos with `/sase_repo`: `gh:sase-org/sase-core`, `sase`,
  `gh:bobs-org/bob-plugins` and `gh:bobs-org/bob-mac-capture`. Read each repo's
  `AGENTS.md` first with the command that the open prints. Never edit the Bob vault.
- Run each repo's own gate before you finish: `sase tool run check` in sase-core and
  sase, `npm test` and `npm run docs:check` in bob-plugins, `just portable-check` and
  `Scripts/macos-ci-check` in bob-mac-capture. Never run `just check-full` or a global
  install (`decisions:check-full-is-explicit`,
  `decisions:global-install-is-human-only`).
- All syntax rules live in sase-core, with no copy in Python, JavaScript or Swift
  (`decisions:rust-core-required`; `decisions:mac-capture-is-a-thin-client` in bob-cli).
- New behavior applies only to recipe documents, whose address has `bob_block=1`. The
  value fixes in `edits` apply everywhere. Neovim and prompt files keep their typing.
- Every server change only adds. An older editor ignores the new keys, and a newer
  editor with an older server types exactly as today. Test both pairings in each editor.
- No feature flag: each phase is useful alone and breaks nothing half-done.
- To try an unreleased server, build `sase-macro-lsp` from the sase-core checkout and
  set `SASE_MACRO_LSP_CMD`.
- Update the documentation page of what you change, in the same phase.
- Record out-of-scope finds as `PROPOSED FOLLOW-UP:` notes on your phase bead.

## Phase edits

Repository: sase-core, mainly `editor/directive/context.rs`.

`unterminated_body_end` ends a value at the next space and ignores `|` and `}`. End it
at the edge of the enclosing branch instead, using the existing fork scanner. An
unclosed fork ends at its next top-level `|` or the end of the line.

Then complete values where nothing is offered today:

- inside `%m:%{opus | ▮}` and `%e:%{…}`, where the directive is outside the fork;
- in a named branch, `%{fast=%m:op▮ | …}`;
- for the `=` model shortcut inside a branch.

Add a test for every position in a compact fork: accepting any row must leave every byte
outside the current value unchanged. Cover quotes, nested forks, `%(…)`, text that isn't
ASCII, and a caret in the middle of a value.

## Phase steps

Repository: sase-core, mainly `editor/sase_block/` and `project_tag/prompt_start.rs`.

**One splitter.** The planner (`split_multi_prompt_segments` in
`agent_launch/fanout.rs`) accepts spaces before `---`, and the editor doesn't. Make
recipe analysis use the planner's rules for step lines and frontmatter. Change the
editor, never the planner, so no existing prompt changes meaning. A fork never extends
past a step line. Test that both agree on indented, doubled, trailing, fenced and CRLF
step lines.

**Three messages:**

| Message                                                                                       | Level   |
| --------------------------------------------------------------------------------------------- | ------- |
| `---` starts a new step, so it cuts this fork in two. Close it with `}` first.                | Error   |
| This `---` pair is read as frontmatter, so your first step won't run. Delete the first `---`. | Error   |
| This branch is empty.                                                                         | Warning |

- Show the second only when the planner would drop the text. Stay quiet when every
  top-level key is a real macro property, such as `name` or `input`.
- In `%m:%{opus | }`, the third also says that the next word becomes the model. Today
  `%m:%{opus | } Fix it` starts an agent on a model named `Fix`.
- Give the third the code `empty_fork_branch`, so an editor can hold it back while the
  caret is in that branch. `%{ foo }` gets no message: it is a documented way to run
  with and without the text.

**Hide refused directives.** In recipes, don't offer `%repeat`, `%dispatch`, `%clan`,
`%proc` or `%if::`. Keep `%if(should_run=…)`.

## Phase typing

Repository: sase-core. Put the rules in a new editor module, and extend the server's
`on_type_formatting` from `(` to `{`, `|` and `}`.

| Before                               | Key  | After                 |
| ------------------------------------ | ---- | --------------------- |
| `%▮`                                 | `{`  | `%{ ▮ }`              |
| `%▮.`                                | `{`  | `%{ ▮ }.`             |
| `%▮word`                             | `{`  | as typed              |
| `%{ pay 1,000▮ }`                    | `\|` | `%{ pay 1,000 \| ▮ }` |
| `%{ "x▮y" \| c }`                    | `\|` | as typed              |
| `%{ a \| b▮ }`                       | `}`  | `%{ a \| b }▮`        |
| `%m:opus▮`, `%e:high▮`               | `\|` | `%m:%{opus \| ▮}`     |
| `{{ x▮ }}`, inline code, plain prose | any  | as typed              |

> [!decision] model_fork = no Leave out the `%m:opus▮` row and its cases.

- **The caret has no field in the protocol.** Replace `{` with `{ ` and insert ` }` as a
  separate edit, so the caret lands between them. An edit that ends at the caret moves
  it; text inserted at the caret doesn't.
- **Obsidian adds its own `}` and the capture panel doesn't.** The server already tracks
  this for `(` (`detect_recent_paren_insertion`). Extend it to `{`.
- **Write the table as a JSON case file:** text before, key, whether the editor paired
  it, the edits, and the text and caret after. Every editor copies this file byte for
  byte.
- Expose the rules to Python for `composer`, with a round-trip test.
- Keep the median reply under 5 ms on a 200-line recipe, and record the number on your
  phase bead.

## Phase menus

Repository: sase-core. The server ignores `{` and `|` as completion triggers today.

- **Models and efforts** open after an edit for `{` or `|` in two places: inside
  `%m:%{…}` or `%e:%{…}`, and after `|` when every earlier branch is only `%m:…` or only
  `%e:…`. In the second case the row inserts `%m:sonnet`. Values already used go last
  with a ✓ and can still be picked. Nothing opens after prose.
- **The `%` menu** gets `%{ … | … }`, described as "one agent per branch". In a later
  step, `%wait` comes first.
- **`%wait:`** lists the `%id:` names of earlier steps.
- **Ctrl+Space** at the end of a line, or on an empty line, puts the two kinds of step
  above today's rows. Offer neither inside an open fork or on the first line of an empty
  recipe.
- **Step labels** use the standard inlay hint request, one per step line: a short label
  and a full sentence.

| The step has                              | Label                        | Sentence                                      |
| ----------------------------------------- | ---------------------------- | --------------------------------------------- |
| `%wait`                                   | `step 2 · waits`             | Step 2 waits for every agent in step 1.       |
| `%wait:audit`                             | `step 2 · waits for audit`   | Step 2 waits for audit.                       |
| no `%wait`, but a macro that may hide one | `step 2`                     | Step 2 may wait. Its macro decides.           |
| neither                                   | `step 2 · starts right away` | Step 2 has no %wait, so it starts right away. |

- Send `---` as the existing `operator` color type with only the `separator` modifier.
- Hovering a fork or a step line explains it in one sentence.

> [!decision] model_menu = no Answer with models only for Ctrl+Space, never after an
> edit.

> [!decision] first_step = now List the step that starts right away first.

## Phase note-typing

Repository: bob-plugins, `plugins/bob-sase/src/` (`050-client.js`, `068-completion.js`).
Edit the fragments, then run `npm run build`.

- Ask the server for edits on each key it advertises, not only `(`. Recognise `{` with
  and without Obsidian's own `}`.
- **One undo removes only the help,** and so does Backspace right after it. Paste, undo
  and input methods never trigger it. If the text has moved on, drop the reply.
- **Ask once after an edit.** When an edit for `{` or `|` lands, request rows at the new
  caret with that character, and show a menu only if rows come back. This is the one
  exception to "a space closes the menu". Add these cases to
  `scripts/fixtures/sase-completion-contract.json`.
- Hold back `empty_fork_branch` while the caret is in that branch.
- Run the case file from `typing` through the real edit code, then once in Obsidian with
  the existing recipe end-to-end script, in Vim insert mode too.
- Deploy with `bob plugins sync`, and update "Complete a recipe" in `docs/bob-sase.md`.

> [!decision] contract_record Write the bob-cli decision record `server-edits-ask-once`,
> and mark `recipe-completion-has-one-contract` as superseded in part. Go through
> `/sase_memory_write`, then run `sase memory init` in bob-cli. This yes covers those
> two records and the files that command generates. A decision here can't name another
> project's notes, so the commit may still print a `memory_change_uncovered` warning.

> [!decision] contract_record = no Change no memory. Say in the contract file's test
> that rule 9 has this one exception, and leave a `PROPOSED FOLLOW-UP:` note unless a
> person turned the decision off.

## Phase note-view

Repository: bob-plugins, `bob-sase` and `bob-snippets`.

- **Step line.** While you edit, draw the server's label after `---` with a thin rule to
  the right edge. The dashes stay real text: selection, search and undo don't change.
  The saved card draws the same rule.
- **Fork color.** Make the braces bold and the `|` lighter; today it is the other way
  round. Show an unclosed `%{` vivid and underlined, not faded.
- **Ctrl+G then `-`** adds a `---` line below the caret's line. Add it to the optional
  leader in `bob-snippets`. Act only inside a recipe, and pass the key through
  elsewhere.
- **Agent chip.** Read `swarm` from the preview the plugin already has. Show `3 agents`,
  and open the details on click: steps in order, each agent's model and waits, and who
  returns the task, marked "added by SASE" when it was. Show `Can't start` with the
  reason when `swarm.refusal` is set. Show nothing unless the preview matches the
  current text. A recipe with one agent has no chip.

> [!decision] leader_wait Ctrl+G then `-` adds `---` and `%wait`.

Check the card in light and dark themes and in a narrow pane, in both Reading view and
Live Preview. Attach the screenshots to the phase bead.

## Phase panel-typing

Repository: bob-mac-capture, `SaseLspSession.swift`, `SaseLspStore.swift` and
`SaseCompletionRules.swift`. The panel has never asked the server for edits, so this is
the least certain phase.

- Add the edit request. Ask only for a `{`, `|` or `}` typed inside a recipe, so no
  other key costs anything. Reuse the path that already prefetches rows after Bob's
  parse, and start no extra process.
- **Don't hold the keyboard.** If another key arrives first, drop the edit and keep the
  text as typed.
- One Command-Z or Backspace removes only the help, as `%sa` already does.
- Copy the case file from `typing` and the contract file from `note-typing`, byte for
  byte, and run every case through the real code.
- While a menu is open, Return picks a row and Escape closes it, as today.
- `decisions:capture-keystrokes-have-latency-budgets` (bob-cli) applies. Extend
  `capture-sase-lsp-bench` with the edit request and report before and after for a plain
  key and for `|`. Those numbers come from the CI Mac. Say that a run on Bryan's Mac is
  still owed, and don't build there.
- Update "Complete text and expand snippets" in `docs/sase-recipes.md`.

## Phase panel-view

Repository: bob-mac-capture.

- **Colors.** `SaseEditorPaint.swift` ignores the fork colors the server sends. Use
  pink, because purple already means `%m`. Use bold braces, a lighter `|`, and a vivid,
  underlined unclosed `%{`.
- **Footer.** With the caret on a step line, show the server's sentence where recipe
  messages appear now. An error on that line wins.
- **Step actions.** Add Ctrl-G then `-`, and accept the two Ctrl-Space rows. A one-line
  recipe can't hold a step, so first turn it into a block with the existing
  `SasePreload.promotionEdit`. Both changes are one undo. Show `- step` in the Ctrl-G
  footer only inside a recipe.
- Update `docs/keyboard.md` and `docs/sase-recipes.md`.

> [!decision] leader_wait Ctrl-G then `-` adds `---` and `%wait`.

## Phase composer

Repository: sase. Move the pin with `just ratchet-core-revision` until it includes
`typing`.

Replace `plan_alt_brace_pair` and `plan_alt_separator` in
`src/sase/ace/tui/widgets/_alt_syntax_editing.py` with the shared rules, and delete the
old code. Run the shared case file through the composer. Keep what the shared rules
don't cover: paired delete, and the Alt+F gesture. Commas stop being rewritten, and a
`|` inside quotes stays as typed. Update "Alt Brace Syntax" in
`docs/reference/tui/prompt-input.md` and the editor integration page. Read `ace.md` and
`tui.md` from sase's memory first.

## Finishing (land agent)

1. Check that every phase landed and that sase's core pin includes `edits`, `steps`,
   `typing` and `menus`. Move it with `just ratchet-core-revision` if it doesn't.
2. Check that the typing case file is identical in sase-core, bob-plugins,
   bob-mac-capture and sase, and that the contract file is identical in the two editors.
   No CI job sees both sides.
3. Run the report's "What goes wrong today" table again on a server built from the
   landed core. Use the corrected frontmatter row above.
4. Record the sponsor's return **before** closing this epic, with this plan's own
   reference. Name anything that fell short:

   ```bash
   sase bead return dev-69 -o done \
     -s "Forks and steps in SASE blocks get safe completion, typing help, model menus and step labels in Obsidian and the capture panel" \
     -v "Update sase, then the capture app. In a task's sase block type %m:opus| and pick a model, then press Ctrl+Space at the end of the line and add a step. Save it and check the card's agent count" \
     -e <this plan's plan: ref> \
     -e research:202701/sase_block_forks_and_steps/sase_block_forks_and_steps__final.md
   ```

## Settled without asking

- **The fixes ship before the rest.** `edits` and `steps` depend on nothing and reach
  you with the next sase update.
- **The report's five phases are nine,** so each can be built directly. The two editors
  overlap, except that the panel waits for Obsidian's contract file.
- **Labels use a standard request,** so Neovim could show them later for free.

## Not building

Live agent counts while you type, separate panes for steps, an "add model" key, typing
help for `%(…)` and `%alt(…)`, fork colors without the server (such as on mobile), and
typing help in Neovim.
