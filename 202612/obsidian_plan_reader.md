---
tier: epic
title: Read and decide on a plan from its Agent Card in Obsidian
goal:
  A plan waiting for review can be read in full on its Agent Card, its decisions can be
  changed there, and approving sends exactly the values on screen.
decisions:
  read_first:
    ask: When must the reader be opened before a plan can be approved from the card?
    choices:
      with_decisions:
        Only for plans with decisions; other plans keep approve on the compact card
      every_plan: For all plans; the compact card never offers approve
    default: with_decisions
    why: The compact card cannot show the decision values that approving would send
    answer: with_decisions
  release:
    ask: When should finished steps be deployed to the vault?
    choices:
      as_they_land:
        After each step; only the answer fixes are visible before the reader arrives
      all_at_once: Once, with the reader; the vault keeps today's card until then
    default: as_they_land
    why: The answer fixes help today and do not depend on the reader
    answer: as_they_land
  other_gates:
    ask: Should other gates with one Markdown attachment also open in the reader?
    default: false
    why: The request is about plans, and the reader can widen later without rework
    answer: true
  snapshots:
    ask:
      Should kept note versions also get the new tables, callouts, and joined
      paragraphs?
    default: false
    why: It changes how existing sheets look, which nobody asked for here
    answer: false
  own_setting:
    ask: Should the reader get its own on/off setting?
    default: false
    why: It follows agent_card.gateway_answers, which is already off by default
    answer: false
phases:
  - id: model
    title: Plan model, download, and reliable answers
    size: medium
    depends_on: []
    description:
      "model: Teach the Agent Card's gateway code to find, download, and parse the plan
      under review and to send decision values, and fix the three answer bugs (lost
      feedback, refusals shown as outages, slow approvals shown as outages)."
  - id: renderer
    title: Inert renderer options for long plans
    size: medium
    depends_on: []
    description:
      "renderer: Add opt-in tables, callouts, joined paragraphs, and the two text-loss
      fixes to the existing inert Markdown renderer, leaving note snapshots unchanged by
      default."
  - id: panel
    title: Decision controls and answer bar
    size: medium
    depends_on:
      - model
    description:
      "panel: Build the reader's side panel as a tested component that is not mounted
      yet: decision controls, answer buttons that state what they send, and the feedback
      box."
  - id: reader
    title: Card row, reader, keys, styles, and docs
    size: medium
    depends_on:
      - model
      - renderer
      - panel
    description:
      "reader: Put the Read plan row on the card and widen the card into the reader,
      with every loading and failure state, keyboard control, a screenshot preview, and
      the docs."
  - id: verify
    title: End-to-end checks in a real gateway and real Obsidian
    size: medium
    depends_on:
      - reader
    description:
      "verify: Prove the finished reader against a private SASE gateway and in a real
      Obsidian with a scratch vault, commit those checks, and fix what they find."
proposed_by: bbugyi200.apollo.research.dev-1t.plan
proposed_with: claude/opus
parent_bead: dev-1t
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 15:30:21
status: wip
---

- **PROMPT:**
  [prompts/202612/obsidian_plan_reader.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/obsidian_plan_reader.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                 | Why                                                                                                |
| ------------ | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/obsidian_plan_review/obsidian_plan_review__final.md][1] | Supplies the recommended reader design, requirement changes, and gateway tests this plan builds on |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/obsidian_plan_review/obsidian_plan_review__final.md

<!-- sase:links:end -->

# Read and decide on a plan from its Agent Card

An Agent Card in Obsidian can approve a plan but shows only its file name. This epic
turns that file name into a **Read plan** row that widens the card into a reader: the
plan on the left as inert text, its decisions and answer buttons on the right.

It follows the design in
`research:202612/obsidian_plan_review/obsidian_plan_review__final.md` (registered as
`file:explicit:052a36bed4b88754615489bc`). Read it before starting a phase; it holds the
measurements, the rejected alternatives, and two mockups.

All code changes are in `bobs-org/bob-plugins`, plugin `bob-ledger-tools`. No SASE or
gateway change is needed.

## Changes to the original request

| Asked for                                 | This plan                                              | Why                                                                                               |
| ----------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| View the plan                             | View it, set its decisions, and answer in one place    | 75% of plans answered by a person carry decisions, and 29% of approvals of such plans change one. |
| Settle for a link to the plans repository | No link during review                                  | A plan is archived there only on approval, so the link would be dead when needed.                 |
| Rendered in Obsidian                      | Drawn as inert text, not by Obsidian's renderer        | Obsidian's renderer runs installed plugins' code blocks, including `dataviewjs`.                  |
| Not mentioned                             | A plan with decisions is approved only from the reader | The compact card cannot show the values being approved.                                           |
| Not mentioned                             | Desktop only                                           | The card makes no network request on mobile, by design.                                           |

## What the code adds to the report

I checked the report against the source. Its main claims hold. These points are new or
more exact, and they win where they differ:

1. **Most approvals outlast the card's timeout.** The card gives an answer 10 seconds.
   In stored human answers, 144 of 189 tale approvals and 148 of 150 epic approvals took
   longer (medians 13 and 23 seconds, longest 144). The gateway runs the same steps, so
   the card would report most successful approvals as "Gateway disconnected". This is a
   third bug to fix, and the report did not test it.
2. **A refusal's reason is in `message`,** prefixed with `invalid action request: `. The
   card reads only `code` and `detail`.
3. **The decision count is the second entry of the reply's `notes`,** such as
   `2 decisions · 🧠 1`.
4. **SASE marks a gate dismissed as soon as it accepts an answer,** before the slow
   work. An identical resend replays the first answer, and a different one is refused.
   So checking the gate again after a timeout is safe and tells the truth.
5. **Escape needs `onEscapeKey`.** Obsidian binds a modal's Escape first, so a key
   listener never sees it. `AnswerCardModal` shows the pattern.
6. **The bundle has about 88 KB left** under its reviewed ceiling.

## Rules for every phase

- Open the repository with `sase repo open gh:bobs-org/bob-plugins` and read its
  `AGENTS.md` first. Edit `src/` fragments, never `main.js`. Put new code in new
  fragments: `142o`, `271l`, and `271m` are near the 1,000-line limit.
- Before finishing, run `npm run build`, `npm run docs:gen`, `npm test`, and
  `npm run validate`. Add each new test file to the list in `package.json`.
- `model` and `renderer` may run at the same time. If `main.js` conflicts on rebase,
  rebuild it; never merge it by hand.
- Raise the bundle ceiling only if the new code needs it, as its own reviewed line in
  the commit message.
- The gateway token and plan text stay in memory. Never put them in a DOM attribute,
  notice, log, saved setting, or vault file.
- Stored plans are private. Use them for local checks and report counts only. Fixtures
  in the repository are synthetic.
- Deploy with `bob plugins sync`, following the repository's rules on refusals.

> [!decision] release = as_they_land Every phase syncs when it lands. `panel` and the
> renderer options change nothing visible.

> [!decision] release = all_at_once `model`, `renderer`, and `panel` skip
> `bob plugins sync` and say so in their notes. Bryan's choice here overrides the
> repository's sync-after-every-change rule. `reader` syncs.

## Phase `model`

New fragments: `142oa-agent-plan-model.js` (pure) and `271ma-plugin-agent-plan-load.js`
(download).

**Find the plan.** From a gate reply of kind `plan_approval` or `epic_approval`, take
the one downloadable Markdown attachment whose base name is `plan.md`. None, or more
than one, means "Read this plan in SASE". The display name comes from the first note
("Tale ready for review: `<name>.md`"), because the attachment's own name is a path on
the agent's machine. Keep this result even when the gate itself cannot be answered here.

> [!decision] other_gates For the other gate kinds, accept exactly one downloadable
> Markdown attachment of any name, titled with its base name. These gates get the reader
> without a decision panel.

**Download it.** Add a text request beside the JSON-only client: same timeout and
redaction, bytes decoded as strict UTF-8, 1 MiB limit checked before and after. Always
fetch the gate first, then the plan, and answer with that gate's version. If the
download is refused because the file changed or the token expired, fetch both once more.

**Parse the decisions** from the plan's own properties with `parseYaml`, using SASE's
rules: at most five; lowercase IDs up to 32 characters; two to five choices whose
default is one of them; otherwise a true/false default; memory decisions are true/false
only. If anything does not parse, or the counts differ from the gate's note, mark the
decisions unreadable. An unreadable plan can still be read, rejected, or sent feedback,
but not approved here.

**Build the answer.** For a plan with readable decisions, send `option_inputs` with
`decision_<id>` for every selected option among `approve`, `commit`, and `feedback`,
even when every value is the default. Send none with `reject`. The same values go to
`approve` and `commit`.

**Fix three bugs**, for all gate kinds:

- **Lost feedback.** Keep typed text until the answer succeeds. Restore it after an
  error and after a reload of the same gate.
- **Refusals shown as outages.** A `400` on an answer keeps the gate answerable and
  shows SASE's reason without its prefix. Other unexpected statuses say the gateway had
  a problem and offer **Retry**, which checks the gate first.
- **Slow approvals shown as outages.** Allow a gate answer 180 seconds. After 10, say
  "SASE is still working. You can close this card." If the request still ends without a
  reply, check the gate once: answered means "Answered"; still open means the buttons
  return with the text and values kept.

Tests: attachment choice, each parsing rule, note mismatch, `option_inputs` for tale,
epic, feedback, and reject, a changed plan, each error status, a slow approval, and no
request on mobile.

## Phase `renderer`

Extend `snapshotInertRender` in `241tqa` with options that are off by default:

1. Join hard-wrapped lines into paragraphs and list items.
2. Draw tables as tables, including escaped pipes and pipes inside code. A wide table
   scrolls inside its own box.
3. Draw callouts with their type and title. A `[!decision]` callout carries its ID and
   branch as data attributes and keeps any prose on its first line. A header without `=`
   is the "yes" branch. Match SASE's parser: skip fenced code, and let a new header end
   the previous callout.
4. Keep a trailing `^word`.
5. Do not read a line that starts with inline triple backticks as an opening fence.
6. Replace the "kept version" captions with neutral ones.

Also return the plan's headings, for the outline, and add one function that marks which
decision branches are selected without redrawing the page.

> [!decision] snapshots Turn on options 1–5 for the note version sheet too, and update
> its tests.

Tests: default output for the existing snapshot fixtures is unchanged; a page with
`dataviewjs`, an embed, a remote image, HTML, and an `obsidian://` link shows them all
as text. Then render the locally stored plans and confirm that no visible character is
lost. Record only the counts.

## Phase `panel`

New fragment `271mb-plugin-agent-plan-panel.js`: a component that takes the parsed
decisions and the gate's options, and reports changes and answers through callbacks.
Nothing mounts it yet.

- **Decisions.** Yes/No for toggles and a list for choices, as native radio groups with
  the question as the group label. The default is always marked. Show `why` when
  present.
- **Memory decisions.** Show 🧠, the notes they would change, and the quote. Say "The
  agent quotes your request" or "The agent says this is wrong", because the card cannot
  verify the quote.
- **Answer buttons.** Keep the gate's own labels. Only approve is highlighted, and it
  says what it sends: "Tale · 2 decisions at their defaults" or "Tale · 1 of 2 decisions
  changed".
- **Feedback.** One box with a live count against the 2,000-character limit. Ctrl+Enter
  or Cmd+Enter sends it. Declare it with a `// bob-text: literal` comment.
- **Locking.** One lock disables every control while an answer is in flight.

Tests: each control, the button text, locking, five decisions, long labels, and names
that a screen reader needs.

## Phase `reader`

New fragment `271mc-plugin-agent-plan-reader.js`, plus small hooks in the card and gate
section.

**Compact card.** The file name becomes a row with the plan's name, decision count,
size, and one highlighted button, **Read plan** (`p`). **Send Feedback** opens the
reader with the feedback box focused. Other gate kinds look as they do today. Also
remove the second "esc close" from the card's hint line.

> [!decision] read_first = with_decisions A plan with decisions shows **Reject** and
> **Send Feedback** but no approve button. A plan without decisions keeps its approve
> button.

> [!decision] read_first = every_plan No plan shows an approve button on the compact
> card.

**Reader.** The same window grows to `min(78rem, 94vw)` by `88vh`, without animation.

- Left: title and goal, a short phase list for epics and legends, the plan at a 42rem
  measure, and the raw properties, collapsed.
- Right: decisions, answer buttons, then the outline. The buttons stay in view while the
  rest scrolls. Below about 900px this panel moves under the plan.
- Changing a decision updates its highlighted passage in the plan.
- Keep the plan outside the gate section, which is repainted on every change and
  announced to screen readers. Only a short status line is announced. Do not let a card
  repaint close an open reader.

**Keys.** `j`/`k` and Space scroll, `y` copies the Markdown, and `p` returns to the
card. `esc`, `q`, and `Ctrl+[` back out one layer at a time: feedback box, reader, card.
Letters type normally in the box. The card's Drop, Enter, and Request changes keys are
off while reading. No single key approves. Focus moves into the plan on opening and
returns to **Read plan** on closing.

| Situation                           | What the reviewer sees                                                                                   |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Download fails                      | "Couldn't load the plan" and **Retry**. A plan without decisions can still be answered.                  |
| Plan changed during review          | "This plan changed", answers locked, **Reload**. Feedback is kept; decisions return to the new defaults. |
| SASE refuses a value                | SASE's reason, with the buttons still active                                                             |
| Decisions unreadable                | The plan, **Reject**, **Send Feedback**, and "Approve in SASE"                                           |
| Answered elsewhere                  | "Already answered"; the text stays readable                                                              |
| Over 1 MiB, or no usable attachment | "Read this plan in SASE"                                                                                 |
| Gateway down or not paired          | The card's existing messages                                                                             |

> [!decision] own_setting Add `agent_card.plan_reader` (default on) to the shared config
> reader and the docs. When off, the card keeps today's row and buttons.

**Look.** Add `scripts/preview-agent-plan-reader.cjs`, modeled on
`preview-conflicts.cjs`, to draw the real component in headless Chromium: card and
reader; light, dark, and forced colors; wide and narrow; zero, two, and five decisions;
a long table; and each state above. It fails on unreadable contrast or spilled text.
Look at every screenshot and fix what looks wrong before finishing.

**Docs.** Update the Agent Card section of `docs/agent-chips.md`: reading and answering
a plan, the keys, and the corrected safety cases. If the public report is on the
research repository's `main` branch, add one sentence that links it as design
background. Do not edit the research repository.

## Phase `verify`

1. **Private gateway.** Extend `scripts/e2e-epic5-gateway-driver.cjs` with raw-byte
   downloads and plan commands. Run it against `sase mobile gateway start` on a private
   port with throwaway state and a synthetic plan with two decisions. Check that the
   plan's bytes match, that feedback with a changed decision is recorded, that an edit
   after loading is refused with the text kept, and that a bad value shows SASE's
   reason. Never approve here: that launches an agent.
2. **Real Obsidian.** Add `scripts/obsidian-agent-plan-e2e.cjs` and a
   `test:e2e:agent-plan` script, using a scratch vault and a local stub gateway. Cover
   opening by key and click, scrolling, changing a decision, layered closing, an
   approval that takes 15 seconds, and the inert-text page making no extra request.
   Compare vault files before and after.
3. The second check needs Obsidian and Xvfb. Apollo has neither; athena has both. Run it
   there from a fresh temporary clone, and remove only that clone. If athena is
   unreachable or overloaded, say the check did not run. Do not report it as passed.
4. Fix any defect found and sync again.

## Done when

- A plan with decisions can be read, changed, and approved in Obsidian, and SASE records
  the values that were on screen.
- An approval that takes longer than 10 seconds never reads as an outage.
- An edit between opening and answering is refused, and typed feedback survives.
- Code blocks, embeds, images, HTML, and links in a plan show as text and make no
  request.
- Mobile makes no network request, and no vault note changes.

The first item needs one real approval by Bryan, because approving launches an agent.
The verification line below asks for it.

## Landing

This epic delivers `dev-1t`. Before closing this epic, the land agent records its
return, replacing `<plan-ref-or-URL>` with this plan's archived reference:

```bash
sase bead return dev-1t -o done \
  -s "Agent Cards now open the plan in a reader, with editable decisions and answers that send what is on screen" \
  -v "In Obsidian on the Mac, open a card with a waiting plan, press p, change a decision, and approve. SASE should record that value." \
  -e <plan-ref-or-URL> \
  -e research:202612/obsidian_plan_review/obsidian_plan_review__final.md
```

If the real Obsidian check did not run, the land agent says so in the return summary.

## Later, only if the reader is used

SASE records card answers with the source `mobile`. Check a few weeks after release, and
skip these if few plans show it:

- Have the gateway send SASE's own decision definitions, a clean file name, and the
  plan's hash, which removes the client-side parsing.
- Pass the reviewed revision into SASE's mobile answer path, as the terminal UI does.
- Link the archived plan from the agent's note after approval.
