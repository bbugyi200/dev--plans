---
tier: epic
title: Agent marks on Bob task links
goal: 'Every Bob task link (prose links and dedicated Pomodoro ledger rows) whose
  task has an active SASE agent shows a quiet robot-head mark with a state pip right
  after the link. Bryan can tell at a glance whether the agent is working, waiting
  on him, ready for review, or failed. One click on an armed mark opens that run''s
  Agent Card. Nothing is written to the vault, and links whose task has no active
  agent look unchanged.

  '
decisions:
  ledger_rows:
    ask: Should dedicated Pomodoro ledger Task Links get the agent mark too?
    choices:
      show: Ledger rows get the mark; that is where today's planned and logged tasks
        live
      skip: Limit marks to ring-eligible links and leave ledger rows unchanged
    default: show
    why: Today is read from the ledger, so that is where Bryan checks his agents
    answer: show
  click:
    ask: Which agent marks should open the Agent Card on click?
    choices:
      every_run: Every mark opens the existing Agent Card, manual binds included
      dispatch_only: Only dispatch marks open the card. Manual marks stay plain labels
    default: every_run
    why: The Open agent card command already serves manual binds, so the click can
      too
    answer: every_run
  palette:
    ask: How much color should the state pips use?
    choices:
      quiet: Tint only Needs you (accent), Failed (error), and thin review (warning)
      vivid: Also tint Running with In Progress amber and Review with the success
        green
    default: quiet
    why: Matches agent chips, the Agents Dash, and the status bar, which are monochrome-first
    answer: quiet
phases:
- id: contract
  title: Display contract, pure core, resolver facts, and glyph family
  depends_on: []
  size: medium
  description: 'contract: write the authoritative agent-mark contract and conformance
    vectors in bob-plugins docs, then build the pure model, shared resolver output,
    span end offsets, glyph CSS, and a Chromium preview, with node tests that run
    the vectors.'
- id: live
  title: Live Preview marks, interaction, and liveness
  depends_on:
  - contract
  size: medium
  description: 'live: render marks in Live Preview after prose links and ledger rows,
    wire click, Mod+click, keyboard, and the Open agent card fallback, add refresh,
    minute-tick, and toggle behavior, and prove it with unit, perf, and real-Obsidian
    e2e tests.'
- id: reading
  title: Reading view, query rows, docs cross-links, and rollout
  depends_on:
  - live
  size: medium
  description: 'reading: render marks in Reading view, embeds, popovers, and Tasks
    or Dataview query rows, keep detached sections current, cross-link the bob-cli
    contracts, and deploy with a final light and dark visual review.'
proposed_by: bbugyi200.athena.dev-1d--review
proposed_with: codex/gpt-6.3-astra
parent_bead: dev-1d
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 13:40:08
status: done
bead_id: dev-1d.1
---

- **PROMPT:** [prompts/202612/task_link_agent_marks.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/task_link_agent_marks.md)
- **BEAD:** [dev-1d.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1d/dev-1d.1.md)

# Plan: Agent marks on Bob task links

Bob task bead `dev-1d` (Bob task `dev.md#^agent-task-link-icons`). Bryan wrote: _"Start
showing some kind of robot head (or another appropriate icon) next to task links that
have running sase agents associated with them! … This icon should also indicate the
current status of the agent's work somehow (add another little icon if necessary). For
example, I should be able to tell if the agent is running, waiting for me, or
complete."_

All implementation happens in two external repositories. This `+dev` repo only hosts the
plan. **Never edit files under `~/bob/` directly.** The vault changes only through
`bob plugins sync`.

## Context: what already exists

Read these before changing anything. Paths are relative to each repository root.

- **Agent links and agent notes (bob-cli `docs/agents.md`).** `bob agents bind` writes
  `[[agents/<YYYY>/<stem>|🤖 <name>]]` on the bound task's own line and replaces any
  link to a different agent note, so a task line normally carries one current agent
  link. The agent note `agents/<YYYY>/<stem>.md` holds frontmatter `agent`, `run`,
  `state`, `state_since`, `evidence`, `origin`, and sparse dispatch keys (`reason`,
  `observed_at`, `progress`, `next`, `gate_id`, and others). It has twelve state words.
- **Agent chips (bob-plugins `docs/agent-chips.md`; bob-ledger-tools
  `src/142m-agent-chips.js`, `src/271j-plugin-agent-chips.js`,
  `src/271k-plugin-agent-chips-reading.js`).** Each agent link on a task line gets a
  display-only chip (`● 12m`, `? Needs you`, `✓ review · 3`, and so on) built by
  `agentChipModel(facts, now, name)`. The facts come from
  `agentNoteFactsFromFrontmatter` through the metadata cache only. The alias's `🤖`
  yields to the monochrome stroke robot mask `--bob-anatomy-glyph-agent`. Chips never
  animate. **Toggle agent chips** gates chips and glyph through `body.bob-agent-chips`.
- **Agent Card (`src/142n-agent-card-model.js`, `src/271l-plugin-agent-card.js`).**
  `openAgentCard({pathPart, stem, sourcePath, lineText})` opens the existing card.
  Manual binds stay view-only. Dispatch cards keep their configured actions and gateway
  controls. Opening the card invokes no action. `armAgentChipCard(host, open)` makes a
  host a button (click, Enter, or Space; mousedown keeps the caret). **Open agent card**
  opens the agent link under the caret or the line's first agent link, including manual
  binds.
- **Agents Dash (`src/244a-plugin-agents-dash-model.js`).** Its active states, in
  attention order, are Needs you (`needs_you`), Failed (`failed`), Ready to review
  (`review`, `review_thin`), Held (`held`), and Running (`running`, `claimed`,
  `queued`). It treats `accepted`, `dropped`, `declined`, and `unknown` as terminal.
- **Task link marks (bob-cli `docs/task-link-marks.md`, the ring's authoritative
  contract; `src/148-task-link-marks.js`, `src/149-task-link-mark-live-model.js`,
  `src/284-plugin-task-link-marks.js`, `src/284a-plugin-task-link-marks-resolve.js`,
  `src/285-plugin-task-link-marks-reading.js`).** A status ring sits before each link
  whose target provably resolves to exactly one `#task` line. Resolution has three
  sources: the live editor document, the Tasks memo, and the metadata cache. Ledger rows
  (`ledger_rows = skip`) and managed edge rows wear no ring.
- **Ledger rows (`src/141c-off-clock-link-chips.js`, `taskLinkMarkIsLedgerTaskLinkLine`
  in `148`).** These are dedicated Pomodoro Task Link rows in a daily note's
  `## Pomodoros`. The off-clock chip already sits after such a link: after `]]` or the
  closing `~~`, before a trailing ` #`, at widget `side: 4`.
- **Bob decisions.** `decisions:today-is-read-from-the-ledger` says Today means the
  dedicated Task Links under today's open Pomodoros. That is the main reason ledger rows
  should show agent state (decision `ledger_rows`).

## Design: the agent mark

### What you see

A task link whose task has an **active** agent gets one small mark right after the link.
The mark is a monochrome stroke robot head, the same robot the agent link shows, with a
status pip at its lower right, like an avatar's presence dot. The robot says "an agent
is on this task", and the pip gives that agent's state. Before the link, the ring still
shows the task's own status, so a row reads _status · task · who is working on it_.

```text
ledger row (today's Pomodoro)
  stored:   - 🍅 [[dev#^agent-task-link-icons]]
  rendered: - 🍅 dev > ^agent-task-link-icons [robot•]                  agent running

prose
  stored:   Waiting on [[dev#^agent-task-link-icons]] before the release.
  rendered: Waiting on ◐ dev > ^agent-task-link-icons [robot?] before the release.
                                                         agent needs you (accent capsule)
```

Principles. These are the contract's spine, so write them into the doc.

- **Shared state meanings.** Use the Dash's state buckets and attention order. The mark
  follows the links on this task, including manual binds. The Dash lists dispatch
  delegations with a bead or request and folds indexed redo chains. Its membership,
  counts and enable switch do not gate marks. A check means work is ready for review.
  After acceptance or task closure the mark disappears.
- **Truthful or neutral.** Any doubt (unresolved target, closed task, missing,
  unindexed, or damaged agent note, unknown state) shows **no mark** and no warning
  glyph.
- **Shape carries state.** Each pip family reads in grayscale and forced colors. The
  tooltip and accessible label distinguish states that share a shape, including review
  with and without evidence.
- **Quiet, stable, display-only.** The mark has the same box in every state, so a state
  change never reflows the line or changes its height. It never animates, never writes,
  never navigates the task link, and never takes document positions.

### Which links get a mark

A link gets a mark only when **all** of these hold:

1. **It is a task-link candidate.** Either it would wear a task-link ring under the ring
   contract's rules 1–5 (block link, not an embed, not in code, comment, or frontmatter,
   not on a managed edge row, not a bank flag link the ring skips), or it is a
   **dedicated Pomodoro ledger Task Link row** (the `taskLinkMarkIsLedgerTaskLinkLine`
   shape, open or closed entry, any daily note).

   > [!decision] ledger_rows = skip Keep ring-eligible links only. Expect no robot in
   > TA6–TA7, leave ledger decorations alone, and use TA1 for TI4, screenshots and the
   > landing check. Omit ledger-specific integration steps from all phases. Keep the
   > prose interaction, ordering and toggle tests.

   Rule 1 never depends on the **Toggle task link marks** session toggle. Eligibility is
   the ring's eligibility, not the ring's visibility.

2. **The target is one open `#task` line.** It goes through the same resolver and the
   same verdict as the ring, with state Ready, Next, In Progress, or Blocked. Done and
   Cancelled targets get no mark, the same way an agent chip disappears on a closed task
   line.
3. **The target line carries agent links.** These are non-embed wikilinks shaped like
   `agents/<YYYY>/<stem>` (`AGENT_LINK_PATH_RE`) outside inline code. Each one resolves
   **relative to the target note**, not the note holding the task link.
4. **At least one of them is active.** Its agent note resolves, is indexed, is not
   damaged (by the same rule as `agentNoteFactsFromFrontmatter`), names no successor in
   `next`, and its `agentChipModel` tone is one of `live`, `checking`, `pending`,
   `asks`, `review`, `thin`, or `failed`. The `settled` tone (`accepted`, `dropped`,
   `declined`, `unknown`) and neutral models count as inactive. That is exactly the
   Agents Dash's active state set. Skip a superseded link even if its successor is
   missing. Never follow it to a run absent from the task line.
5. **The session gate is on.** The gate is **Toggle agent chips**
   (`body.bob-agent-chips` plus the JS check). The mark ignores **Toggle task link
   marks**.

### Which agent the mark shows

When more than one active agent link sits on the target line, the mark shows the most
urgent one, in Agents Dash order: `needs_you` > `failed` > `review`/`review_thin` >
`held` > `running`/`claimed`/`queued` (Checking counts as running). If two links tie,
the later link on the line wins. The tooltip then adds `+N more agent(s) on this task`.

### State → pip family

The pip is chosen from the `agentChipModel` tone, so the mark and the task line's chip
come from one model.

| Agent state                                                                                   | Chip tone            | Pip (`data-bob-agent-pip`)         | Reads as             | Tint (`palette = quiet`)       |
| --------------------------------------------------------------------------------------------- | -------------------- | ---------------------------------- | -------------------- | ------------------------------ |
| `running` with no `observed_at` (including manual binds), or a sighting at most 3 minutes old | `live`               | `dot`: solid dot                   | Working              | robot ink                      |
| `running` with `observed_at` older than 3 minutes, unreadable, or far in the future           | `checking`           | `dashed`: dashed hollow ring       | Checking             | robot ink                      |
| `claimed`, `queued`, `held`                                                                   | `pending`            | `ring`: hollow ring                | Queued or held       | robot ink                      |
| `needs_you`                                                                                   | `asks`               | `ask`: `?` knocked out of a disc   | Needs you            | accent robot, pip, and capsule |
| `review`                                                                                      | `review`             | `check`: `✓` knocked out of a disc | Ready to review      | robot ink                      |
| `review_thin`                                                                                 | `thin`               | `check`                            | Review · no evidence | warning pip                    |
| `failed`                                                                                      | `failed`             | `cross`: `✕` knocked out of a disc | Failed               | error pip                      |
| `accepted`, `dropped`, `declined`, `unknown`, neutral                                         | `settled` or neutral | none                               | (no mark)            | —                              |

> [!decision] palette = vivid Additionally tint the `live` pip with
> `var(--task-status-in-progress, var(--color-orange))` and the `review` pip with
> `var(--text-success, var(--color-green))`. Everything else stays as in the quiet
> column.

Only **Needs you** gets a capsule, a 14% accent fill matching the chip's `asks` tone,
because it is the one state where the agent is blocked on Bryan.

### Glyph and host

- **Host.** An empty `span.bob-task-link-agent` with `data-bob-agent-state`,
  `data-bob-agent-tone`, and `data-bob-agent-pip`. It uses `display: inline-block`, a
  constant box of about `1.25em × 1em`, `vertical-align` about `-0.14em`,
  `margin-inline` about `0.2em 0.06em`, `line-height: 1`, `user-select: none`, and
  `print-color-adjust: exact`. Copying text never copies it.
- **Two mask layers.** `::before` draws the robot head in robot ink with a circular
  **notch** cut out of its lower right. The notch is true transparency, so the gap reads
  on any line tint, lane wash, callout, or active-line highlight. `::after` draws the
  pip in pip ink. Define every mask once on `body` as CSS variables
  (`--bob-task-link-agent-glyph`, `--bob-task-link-agent-pip-<pip>`), the way the ring
  family does. Do not paint a background-colored ring to fake the gap.
- **Starting geometry, tuned with the preview.** Use a 20×16 viewBox. The robot is the
  existing `--bob-anatomy-glyph-agent` path, unchanged. The pip sits at `cx 16 cy 12`
  with `r ≈ 4`, and the notch at the same center with `r ≈ 5.2`. The notch must not
  touch the eyes. The knocked-out check, cross, and question strokes are about 1.5 wide
  with round caps. The `dot` is a smaller solid disc (`r ≈ 3.2`) so it reads as "alive",
  not as a badge. `ring` and `dashed` are hollow with stroke about 1.5.
- **Ink.** Robot ink comes from a theme hook first:
  `var(--bob-task-link-agent-ink, color-mix(in srgb, var(--text-muted) 70%, var(--text-normal)))`.
  This is the agent chip's ink, and it stays distinct from the violet link text it sits
  beside. Each pip tint also chains a hook first (`--bob-task-link-agent-<tone>-color`).
  Palette hex values never appear in the contract.
- **Hover.** Full opacity plus a 12% capsule of the robot ink, painted with background
  plus a `box-shadow` spread so layout never changes, with a `120ms` transition.
  `cursor: pointer` when armed, `default` otherwise. Give armed hosts a distinct
  `:focus-visible` outline, including in forced colors, without changing their box.
- **Forced colors.** Robot and pip use `CanvasText`, and the Needs-you capsule becomes a
  1px `CanvasText` outline. The pip shapes still carry state. `dashed` stays dashed.
- **Reduced motion.** Transitions are off. Nothing animates in any mode.
- **Gate.** `body:not(.bob-agent-chips) .bob-task-link-agent { display: none; }`. The JS
  enabled check stays the source of truth.

### Placement

- **Live Preview.** A zero-width `Decoration.widget` at the link's **end**: after `]]`
  or `)`, and after the closing `~~` of a struck link. On a ledger row it goes before a
  trailing ` #`. Use `side: -1` at the end so the robot precedes an immediately adjacent
  link's ring (`0`) and every trailing widget. Unblocked, mail reply, mail archive,
  Gmail hint and agent chips use `1`, frees `2`, keep-moving `3` and off-clock `4`. The
  robot covers no text and stays put when the caret reveals the raw link. Verify the
  actual DOM order in Live Preview.
- **Reading view.** Insert the host as the immediate next sibling of the
  `a.internal-link`, or of its `del`/`s`/`strike` wrapper when the anchor is its only
  child. Other after-link Reading hosts (off-clock chip and any others found) must skip
  past an existing agent mark when they insert, so the order stays robot first.

### Tooltip

The tooltip is the `aria-label` plus `data-tooltip-position="top"`, with no `title`
attribute and never `::` (Dataview re-scans `innerHTML`).

- **Line 1** uses `agentChipModel(...).tooltip` with each run of two or more colons
  collapsed to one for Dataview, as in `bob-cli-k3 · running for 12m` or
  `dev-1d · Needs you · launch`.
- **Line 2**, only when other active agents exist, reads `+1 more agent on this task` or
  `+2 more agents on this task`.
- **Last line**, only when the mark is armed, reads `Click to open the Agent Card`.

### Interaction

- **Plain click** (primary button, no modifiers) opens the Agent Card for the shown
  agent:
  `openAgentCard({pathPart, stem, sourcePath: <target note path>, lineText: <target task line, or "" when only the metadata cache knew it>})`.
  The host is armed with `armAgentChipCard`: it has `role="button"`, `tabindex="0"`,
  opens on Enter or Space, and its mousedown never moves the caret. A click never
  navigates the task link and never writes.

  > [!decision] click = dispatch_only Arm only marks whose shown note has
  > `origin: dispatch`. Other marks keep `role="img"`, no tab stop, `cursor: default`,
  > no hint line, and a click does nothing, including Mod+click. Use a dispatch fixture
  > for positive activation tests (TI1–TI4), screenshots demonstrating clicks and the
  > landing check. Omit the hint in TP1. The existing command still serves manual binds
  > directly.

- **Mod+click** (Cmd on macOS, Ctrl elsewhere) on an armed mark opens the agent note via
  `workspace.openLinkText(pathPart, targetPath, "tab")`. Branch on the event passed to
  the `armAgentChipCard` callback so it opens only the note. Ignore other modified
  clicks and non-primary buttons.
- **Keyboard.** When the caret line has no agent link of its own, **Open agent card**
  falls back to an armed task-link mark under the caret or the first armed one on that
  line. Lines with their own agent link keep today's behavior exactly. The command's
  checking pass reports availability without opening anything.

### Liveness

- One coalesced refresh (about 120 ms) rebuilds Live Preview marks and reconciles
  Reading hosts in place. It runs on the Tasks `cache-update` fan-out, `metadataCache`
  `changed` (agent-note paths and task notes alike), `resolved` while a target or agent
  note is missing or unindexed, vault `rename` and `delete`, and the agent chips toggle.
  Record waiters before dropping neutral results, including when another agent wins. The
  ring toggle must leave the marks alone.
- Live Preview also rebuilds on `docChanged`, `viewportChanged`, a Live Preview ↔ source
  switch, and a file switch, never on selection alone. A same-note target edit shows on
  the same frame through the live-document source.
- **Minute tick.** While a `live` or `checking` mark was painted within the last 2
  minutes, the shared minute tick repaints marks, so Running turns into Checking on time
  and tooltip ages stay current. Quiet detached sweeps must not keep this subscription
  eligible indefinitely. Refresh on visibility restoration and when a detached section
  returns so a gap longer than 2 minutes cannot freeze a dot.
- Reading sections that Obsidian rendered and then detached are reconciled **quietly**
  on refresh, so a mark far down a long note is never stale when scrolled into view.

### Surfaces

The mark appears in Live Preview (including canvas Markdown cards), Reading view, block
and note embeds, and hover popovers (resolving against the embedded file), and in Tasks
and Dataview query rows wherever the ring's post-processor path proves a source path. It
never appears in source mode, inside `bob-*` cards and pickers the ring excludes, on the
embeds themselves, or on managed edge rows.

### Performance

Reuse `taskLinkMarkDocModelFor(doc, filePath)` for the once-per-version document context
and block index. Scan candidate spans only on visible lines behind the ring's `#^` /
`#%5E` prefilter. Per build or Reading sweep, memoize task results including misses by
`(sourcePath, linkpath, blockId)` and agent facts by `(pathPart, targetPath)`. Rendering
never reads from disk or changes line height. A node performance test builds a
1,000-line note with 2,000 links, 500 targeting tasks carrying agent links across 50
agent notes. Assert the expected nonzero marks and lookup counts. Mirror
`test-ledger-tools-task-link-marks-live.cjs` with a 61-line viewport and best-of CPU
samples (cold under 100 ms, warm scroll and keystroke each under 25 ms). Add it to
`test:perf`.

### Deferred (record in the contract with their triggers)

- Marks on managed Depends-On, BLOCKS, LINKS, and LINKED FROM chips.
- Marks in the Task Card, nav pickers, and Mac Capture candidates.
- A swap animation on state change (agent visuals never animate today).
- Showing an agent's state on tasks that are armed with `#agent` but not yet claimed.

## Conformance vectors

Put these in the contract section and run them **verbatim** in node tests. Fixture: area
note `bob.md` holds
`- [/] #task Fix the parser [[agents/2026/bob-cli-k3|🤖 bob-cli-k3]] ^fix`. Unless a row
says otherwise, `agents/2026/bob-cli-k3.md` is a valid `running` manual bind with
`agent: bob-cli-k3`, `run: run-7`, `evidence: 0`, `state_since` 12 minutes before a
fixed clock and no optional detail text. Offsets are UTF-16 code units from the line
start. Use `2026/20261221.md` with `## Pomodoros` then `- [ ] ()` for the ledger
fixture. `\t` denotes one tab and table escapes before pipes are not part of the input.

**TA — placement and eligibility**

| #    | line                                                                                                                | result                                                       |
| ---- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| TA1  | `See [[bob#^fix]] now`                                                                                              | one mark at 16                                               |
| TA2  | `[[bob#^fix\|the fix]]`                                                                                             | one mark at 20                                               |
| TA3  | `~~[[bob#^fix]]~~`                                                                                                  | one mark at 16 (after the closing `~~`)                      |
| TA4  | `[the fix](bob.md#^fix)`                                                                                            | one mark at 22                                               |
| TA5  | `[[bob#^fix]] and [[bob#^fix]]`                                                                                     | two marks, at 12 and 29                                      |
| TA6  | daily-note ledger row `\t- 🍅 [[bob#^fix]] #` under an open Pomodoro                                                | one mark at 18, before ` #` (`ledger_rows = show`)           |
| TA7  | the TA6 row when the task is off-clock                                                                              | DOM order: link, agent mark, off-clock chip                  |
| TA8  | `![[bob#^fix]]`                                                                                                     | none                                                         |
| TA9  | `` `[[bob#^fix]]` ``, `%%[[bob#^fix]]%%`, inside a fence, in frontmatter                                            | none                                                         |
| TA10 | `⛓️ **DEPENDS ON:** [[bob#^fix]]`, and the same for BLOCKS, MOVED, LINKS, LINKED FROM, and legacy Sub-projects rows | none                                                         |
| TA11 | TA1 with **Toggle task link marks** off                                                                             | one mark at 16                                               |
| TA12 | TA1 with **Toggle agent chips** off                                                                                 | none                                                         |
| TA13 | `[[bob#^fix]][[bob#^fix]]` with rings on                                                                            | first robot at 12 before the second ring, second robot at 24 |

**TR — resolution and agent choice**

| #    | situation                                                                                                                                      | result                                                           |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| TR1  | target `[x]` or `[-]` with an agent link in `review`                                                                                           | none                                                             |
| TR2  | target `- [ ] Pack charger [[agents/2026/x\|🤖 x]] ^fix` (no `#task`)                                                                          | none                                                             |
| TR3  | target `#task` line with no agent link                                                                                                         | none                                                             |
| TR4  | the agent link sits in inline code, or is an embed `![[agents/2026/bob-cli-k3]]`                                                               | none                                                             |
| TR5  | agent note missing, or not indexed yet                                                                                                         | none; once the note is indexed, the mark appears on `resolved`   |
| TR6  | agent note missing `run` (damaged) or with an unknown state word                                                                               | none                                                             |
| TR7  | agent note with non-empty `next`                                                                                                               | that note is ignored                                             |
| TR8  | Tasks memo absent; the metadata cache shows `[/]`, `#task`, and an `agents/2026/bob-cli-k3` link on the block's line                           | mark (from `cache.links`); card `lineText` is `""`               |
| TR9  | the link is written relative to the target note (`[[agents/2026/bob-cli-k3\|…]]` in `prj/x.md`), and the task link lives in `2026/20261221.md` | resolves against `prj/x.md`                                      |
| TR10 | two links, `a` running and `b` needs_you                                                                                                       | `b`'s `ask` mark; tooltip line 2 is `+1 more agent on this task` |
| TR11 | `a` review, `b` failed                                                                                                                         | `b` (`cross`)                                                    |
| TR12 | `a` queued, `b` running (same dash section)                                                                                                    | `b`, the later link                                              |
| TR13 | Live Preview, same-note target edited to `[x]`, unsaved                                                                                        | mark gone on the same frame                                      |
| TR14 | same path, two different block ids, only `^fix` has an agent                                                                                   | only `^fix` gets a mark, in either link order                    |
| TR15 | cache-only lookup with an agent link on a child line, an embed, or a Markdown link to the agent note                                           | none                                                             |
| TR16 | duplicate task key in Tasks or duplicate live id, even with a valid cache hit                                                                  | none                                                             |

**TP — state, pip, tone, tooltip**

| #    | shown note                                   | pip      | tone       | tooltip                                                      |
| ---- | -------------------------------------------- | -------- | ---------- | ------------------------------------------------------------ |
| TP1  | running, manual, `state_since` 12m ago       | `dot`    | `live`     | `bob-cli-k3 · running for 12m\nClick to open the Agent Card` |
| TP2  | running, dispatch, `observed_at` 1m ago      | `dot`    | `live`     | line 1 is `bob-cli-k3 · Running for 12m · seen 1m ago`       |
| TP3  | running, dispatch, `observed_at` 4m ago      | `dashed` | `checking` | line 1 is `bob-cli-k3 · Checking · last seen running 4m ago` |
| TP4  | `claimed`, `queued`                          | `ring`   | `pending`  | contains `Queued`                                            |
| TP5  | `held`, reason `waiting for budget`          | `ring`   | `pending`  | contains `Held · waiting for budget`                         |
| TP6  | `needs_you`                                  | `ask`    | `asks`     | contains `Needs you`                                         |
| TP7  | `review`, evidence 3                         | `check`  | `review`   | contains `3 evidence items`                                  |
| TP8  | `review_thin`                                | `check`  | `thin`     | contains `no evidence`                                       |
| TP9  | `failed`, reason `launch failed`             | `cross`  | `failed`   | contains `launch failed`                                     |
| TP10 | `accepted`, `dropped`, `declined`, `unknown` | none     | —          | —                                                            |
| TP11 | any tooltip whose source text holds `::`     | —        | —          | holds `:` instead                                            |
| TP12 | running, dispatch, no `observed_at`          | `dot`    | `live`     | line 1 is `bob-cli-k3 · running for 12m`                     |

**TI — interaction**

| #   | gesture                                                       | result                                                                                                                                              |
| --- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| TI1 | plain click on the TA1 mark                                   | `openAgentCard({pathPart: "agents/2026/bob-cli-k3", stem: "bob-cli-k3", sourcePath: "bob.md", lineText: <the ^fix line>})`; caret unmoved; no write |
| TI2 | Mod+click                                                     | `openLinkText("agents/2026/bob-cli-k3", "bob.md", "tab")`                                                                                           |
| TI3 | focus the mark, then Enter or Space                           | same as TI1                                                                                                                                         |
| TI4 | **Open agent card** with the caret on the TA6 ledger row      | opens `bob-cli-k3`'s card                                                                                                                           |
| TI5 | **Open agent card** on a task line holding its own agent link | unchanged behavior                                                                                                                                  |
| TI6 | (`click = dispatch_only`) plain click on a manual-bind mark   | nothing; `role="img"`; no hint line                                                                                                                 |

**TL — liveness**

| #   | change                                                                          | result                                                                                                                 |
| --- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| TL1 | the agent note's `state` goes from running to needs_you                         | the mark repaints to `ask` within about 1 s in Live Preview and Reading view; detached Reading sections update quietly |
| TL2 | `bob agents bind` writes a first agent link on the target line                  | the mark appears                                                                                                       |
| TL3 | the target task closes                                                          | the mark disappears; the link stays                                                                                    |
| TL4 | a dispatch note's `observed_at` crosses 3 minutes with no new sighting          | `dot` becomes `dashed` on the next minute tick                                                                         |
| TL5 | no connected `live` or `checking` mark painted in the last 2 minutes            | no interval repaint for these marks                                                                                    |
| TL6 | switching between visible pip states                                            | the mark's box width and the line height are unchanged                                                                 |
| TL7 | hide or detach a fresh dispatch mark, return after 4 minutes without a sighting | `dashed` on return without an edit                                                                                     |
| TL8 | rebind the task to another run with the same visible state                      | activation opens only the current run                                                                                  |

## Repository and process rules (every phase)

- Open the repositories with `/sase_repo` and work only in the printed paths:
  `sase repo open gh:bobs-org/bob-plugins -r "<why>"` (default branch `master`) and
  `sase repo open bob-cli -r "<why>"` (docs gate in all phases, edits only in
  `reading`). Read each repository's `AGENTS.md` first. Start each phase with
  `git pull --ff-only` in each implementation checkout so earlier commits are present.
  Before editing bob-cli docs, use `/sase_memory_read` for `docs.md` there.
- bob-ledger-tools builds from `src/fragments.json`. Edit only `src/` fragments, add new
  fragments to the manifest in dependency order, run `npm run build`, and never
  hand-edit `main.js`. Keep every hand-edited fragment at or below 1000 lines. `148` is
  already 995 lines, `271b` is 977 and `285` is 946. Keep additions small there and put
  new helpers in sibling fragments. Install new mixins in `src/310-install-methods.js`,
  expose test helpers as in `356a-exports-agent-chips.js`, and set the family up from
  `setupMarkFamilies()` right after `setupAgentChips()`. Suggested fragment names
  (follow the repo's numbering if a neighbor is taken): `149a-task-link-agent-marks.js`
  (pure core), `284b-plugin-task-link-agent-marks.js` (Live Preview), and
  `285a-plugin-task-link-agent-marks-reading.js` (Reading).
- Run `npm ci` after checkout or a lockfile change. Bump bob-ledger-tools
  `manifest.json` in each phase **before** the final build and checks. Run
  `npm run build` then `npm run docs:gen` and include the regenerated inventory and
  plugin version table. Leave generated command tables to the generator. Run `npm test`
  (it includes `build:check`, `docs:inventory:check`, the unit tests, and `test:perf`),
  plus `npm run docs:check` whenever `docs/` changes. Wire every new
  `scripts/test-*.cjs` into the right npm script.
- Run `npm run docs:check` with `BOB_CLI_DIR` set to the opened bob-cli root. For
  `just docs-check` in bob-cli set `BOB_DOCS_BOB_PLUGINS_DIR` to the opened bob-plugins
  root, as `scripts/docs-check.sh` does. Both gates also mount Mac Capture docs. Set
  `BOB_DOCS_BOB_MAC_CAPTURE_DIR` to the read-only checkout from `/sase_repo`
  (`gh:bobs-org/bob-mac-capture`) to avoid implicit cache clones.
- Use conventional commits, for example
  `feat(ledger): show agent marks on task links in Live Preview`.
- Real-Obsidian checks run only against an **owned scratch vault and profile**, launched
  the way bob-plugins `docs/develop/validation.md` describes for its e2e scripts (under
  `xvfb-run -a`), never against the live vault. Inspect every screenshot you produce,
  don't just generate it.
- Build before exercising the plugin. After each phase's checks, deploy the tested tree
  from the bob-plugins root with
  `bob plugins sync --repo "$PWD" --no-pull -p bob-ledger-tools`. Follow the isolated
  rollout smoke checks in `docs/develop/deployment.md`, including dry-run and post-sync
  verification. Report any unrelated drift without deploying other plugins. If sync
  refuses another checkout's deploy, follow the bob-plugins `AGENTS.md` procedure
  exactly (no `-F`). The `dev-z` epic may be deploying bob-ledger-tools at the same
  time.
- Record `PROPOSED FOLLOW-UP:` notes on your phase bead for out-of-scope findings. Phase
  workers never create beads.

## Phase `contract`: display contract, pure core, resolver facts, and glyph family

Write the contract first, then code that proves it.

1. **Contract.** In bob-plugins `docs/agent-chips.md`, add
   `## Task link agent marks {#task-link-agent-marks}` between the Agent chips and Agent
   Card sections. It should cover: What you see, Principles, Which links get a mark,
   Which agent, State → pip, Glyph and host, Placement, Tooltip, Interaction, Liveness,
   Surfaces, Performance, Deferred, and Conformance vectors, all from this plan's design
   (with the approved decision branches applied). Update the page's frontmatter
   `description` to name the new section. Say plainly that nothing is written and that
   without the plugin the vault looks the same.
2. **Pure core** (`149a-…`, never throws, frozen outputs):
   - `taskLinkAgentMarkPip(tone)` returns the tone → pip mapping, with `null` for
     `settled` and neutral.
   - `taskLinkAgentMarkRank(state)` returns the dash attention rank.
   - `taskLinkAgentMarkModel({agents, now, clickPolicy})` takes `agents`, an ordered
     list of `{token, facts}` from the target line. It builds each `agentChipModel`,
     drops inactive and superseded entries, picks one by rank with the later link
     winning ties, and returns
     `{pip, tone, state, tooltip, key, agent: {pathPart, stem, origin}, more, armed}` or
     `null`. Derive `armed` from the winner and approved policy before adding the hint.
     `agentChipModel.card` alone would skip manual binds. Include the selected agent
     identity and everything painted in `key`.
   - `buildTaskLinkAgentMarkElement(doc, model)` and
     `paintTaskLinkAgentMarkElement(host, model)` (in place, for Reading), plus a
     `TaskLinkAgentMarkWidget` (`eq` by key and armed-ness), modeled on
     `AgentChipWidget`.
3. **Shared resolver output.** Extend `284a` so a single resolution also yields the
   target line's agent links and line text. Run `agentLinkTokens` on the live line or
   the Tasks memo row's raw `originalMarkdown`. A memo title can fall back to a
   description, which cannot prove an agent link. When raw text is unavailable, use only
   links proven by the metadata cache and pass `lineText: ""`. Preserve the live → memo
   → cache precedence and stop on a neutral or duplicate verdict. Extend
   `taskLinkMarkCacheLineIndex` to group `cache.links` by `position.start.line` once per
   cache object. Use only the block's start line, ordered by source column. Require a
   complete agent wikilink in `original` using the same tokenizer. A bare `link`
   destination also matches Markdown links. Ignore `cache.embeds`. Expose the richer
   result as one method (for example `taskLinkAgentTargetResolve`) returning
   `{key, state, targetPath, lineText, agents: [{pathPart, stem}]}` or `null`. Keep one
   code path, so the ring and the mark can never disagree about a target. The ring's
   behavior and its TS/TC/TR/TT/TG vectors must stay unchanged.
4. **Span ends and ledger rows.** Add `end` to `taskLinkMarkSpans` results (after `]]`
   or `)`, and after a struck link's closing `~~`). Add a `ledger(index)` predicate to
   `taskLinkMarkDocContext` (not inert and `taskLinkMarkIsLedgerTaskLinkLine`, false in
   the fallback context). Keep `eligible` unchanged. The ring tests use `spanSummary`
   projections and individual fields.
5. **Facts.** Expose successor stems from `agentsDashParseNext` on
   `agentNoteFactsFromFrontmatter` as `next` (empty array when absent, handle scalar and
   list forms). No existing chip or card behavior changes.
6. **Glyph family CSS** in `plugins/bob-ledger-tools/styles.css`. Put the masks, host,
   approved palette, hover, focus, forced colors, print, reduced motion and gate just
   before `/* Agent chips`. Test AC26 forbids transitions within the chip section.
7. **Preview.** Add `scripts/preview-task-link-agent-marks.cjs`, modeled on
   `scripts/preview-task-link-marks.cjs`. It renders the production stylesheet with
   every pip state after real link text, on a plain line, an In Progress lane wash, a
   callout, and a ledger row next to an off-clock chip. It renders light and dark, 100%
   and 200% zoom, and forced colors, and writes PNGs under `/tmp`. View the PNGs and
   tune the geometry until every pip shape is identifiable at 100% without hover, the
   notch reads cleanly on every background, and the mark sits on the text baseline like
   the ring. Do not commit the images.
8. **Tests.** Add `scripts/test-ledger-tools-task-link-agent-marks.cjs` for TR, TP, host
   semantics, span ends for TA1–TA6 and TA13, and the `ledger` predicate. Wire it into
   `test:unit`. Follow the shared build, inventory, test, docs and sync steps.

Done when the contract section is complete, every core vector passes, the ring's vectors
pass untouched, and you have reviewed the preview screenshots.

## Phase `live`: Live Preview marks, interaction, and liveness

1. **Extension** (`284b-…`, `BobLedgerToolsTaskLinkAgentMarksMixin`). For visible lines,
   the candidate links are the ring-eligible spans (`ctx.eligible`) plus, under
   `ledger_rows = show`, the single link span on `ctx.ledger` lines. Skip bank flag
   links exactly as the ring does. Resolve each unique target once per build and each
   unique agent note once per build (`agentNoteFacts(pathPart, targetPath, memo)`). Add
   the widget at `line.from + span.end` with the side specified under Placement. Use a
   lazy refresh effect as in `149` and track editor views through destroy as in `284` so
   refreshes reach canvas cards and popouts as well as Markdown leaves.
2. **Interaction.** Arm per the `click` decision with `armAgentChipCard`. The opener
   re-resolves the current span, target and winning agent at activation, including after
   widget reuse. If it is no longer armed, do nothing. Mod+click opens the agent note,
   and a plain click never moves the caret. Add the **Open agent card** fallback in
   `271l` (TI4, TI5).
3. **Liveness and gate.** Add the coalesced refresh, listeners, and minute-tick
   subscription described under Liveness (with eligibility like
   `agentChipsTickEligible`). Add the mark refresh to `scheduleLiveWidgetRefresh` in
   `220`, passing its options through the burst coordinator. Clean up on unload. Make
   **Toggle agent chips** flip the marks too, and adjust its Notice wording if it names
   what it hides. The marks never consult the ring's toggle.
4. **Tests.** Add Live Preview tests with fake views and events for TA1–TA13, TR13,
   applicable TI and Live Preview TL cases. Add the performance test to `test:perf`.
   Register the new extension factory in `EXPANDED_HOTSPOTS` and
   `selectionIndependentFactories` in `scripts/test-editor-update-cpu-performance.cjs`.
   The coverage guard rejects unlisted renderers. Add the corresponding entry to
   `docs/develop/editor-performance.md`.
5. **Real Obsidian.** Add `scripts/obsidian-task-link-agent-marks-e2e.cjs` (modeled on
   `obsidian-task-link-marks-e2e.cjs` and `obsidian-off-clock-link-chips-e2e.cjs`) with
   an offline `--self-test` wrapper
   (`scripts/test-obsidian-task-link-agent-marks-e2e.cjs`) in `npm test`. Use a scratch
   vault with an area note, a daily note with a ledger row (one off-clock), and agent
   notes in every pip state. The e2e asserts placement, order, `aria-label`, constant
   box width, that a click opens the Agent Card, that rewriting a note's state repaints
   within about 1 s, and the toggle. Exercise the cache-only path in real Obsidian and
   verify the same placement from raw `originalMarkdown` when Tasks is available. Record
   any skipped plugin case. Capture and review light and dark Live Preview screenshots
   of the ledger and prose cases.
6. **Docs.** Add a bob-plugins `docs/bob-ledger-tools.md` bullet next to the Task link
   marks bullet linking `agent-chips.md#task-link-agent-marks`. Update the Toggle agent
   chips and Open agent card descriptions in the authored docs. Follow the shared build,
   inventory, test, docs and sync steps.

Done when the Live Preview vectors pass, the real Obsidian checks pass and the
screenshots look balanced in both themes.

## Phase `reading`: Reading view, query rows, docs cross-links, and rollout

1. **Reading fragment** (`285a-…`). Add a source-path-aware post-processor. Candidate
   anchors use the ring's Reading exclusions, except that ledger rows qualify under
   `ledger_rows = show`. Keep the other exclusions in `285` intact and reuse
   `taskLinkMarkReadingPlacement`. Add `bob-task-link-agent` to `ledgerMarkClass` in
   `269` so `progressMarkReadingContext` still recognizes a decorated ledger row on the
   next sweep. Make the trailing hosts skip the robot while preserving their existing
   order (unblocked `271`, frees `271b`, off-clock `271d`, keep-moving `271h`, and mail
   reply `271f` where it shares an anchor). Reconcile existing hosts in place with
   `paintTaskLinkAgentMarkElement`, and remember stamped anchors weakly (bounded, like
   the ring) so detached sections update quietly. Cover Tasks and Dataview query rows,
   embeds, hover popovers, and popout windows the way the ring does, with click and
   Mod+click identical to Live Preview. The ring's query retries in `285` are gated on
   `taskLinkMarksEnabled`. Ensure late query rows work with rings off. Re-arm or disarm
   on reconciliation, including after a Dataview `innerHTML` replacement that preserves
   attributes but loses listeners.
2. **Tests.** Add `scripts/test-ledger-tools-task-link-agent-marks-reading.cjs` (fake
   DOM) for placement, ordering next to the off-clock chip, in-place repaint, detached
   reconcile, query rows, and the toggle. Repeat sweeps in both insertion orders,
   including a struck row under a closed Pomodoro. Check that the ledger still has no
   ring and no duplicated hosts, a recreated query mark activates once, and applicable
   TL cases pass. Extend the real-Obsidian e2e with Reading cases and light and dark
   Reading screenshots, and review them.
3. **bob-cli cross-links** (docs only; never edit `Cargo.toml` versions or
   `CHANGELOG.md`, per `decisions:bob-cli-releases-ride-a-daily-train`). In
   `docs/task-link-marks.md`, change "The ring is the only change" so it says this
   contract owns only the ring, and that an active agent adds a robot mark after the
   link
   ([Task link agent marks](reference/plugins/agent-chips.md#task-link-agent-marks)).
   Note in the ledger-row rule that a ledger row can also wear the agent mark (under
   `ledger_rows = show`). In `docs/agents.md`'s Agent chip section, add a short
   paragraph on the task-link mark with the same link. Run the mounted `just docs-check`
   against the plugin checkout with its inventory current, then commit in bob-cli
   (`docs(agents): link task-link agent marks`).
4. **Rollout.** Do a final pass on the bob-plugins contract for Reading surfaces. Then
   follow the shared build, inventory, test, docs and sync steps. Confirm the deployed
   bob-ledger-tools version in the vault matches the commit. Do a last side-by-side
   review of the light and dark screenshots across Live Preview and Reading.

Done when vectors pass on applicable surfaces, both repositories' docs checks pass, and
the deployed plugin matches the final commit.

## Landing

The land agent verifies that all three phases landed on bob-plugins `master` and that
the bob-cli docs commit landed. It re-runs `npm test` on the final bob-plugins tree and
confirms the deployed bob-ledger-tools version matches. Then, **before closing the
epic**, it records the sponsoring Bob bead's return and closes that bead. Adapt the
verification line to the approved ledger and click branches and use the actual commit
SHAs.

```bash
sase bead return dev-1d -o done \
  -s 'Task links now show a robot mark with a state pip for active SASE agents' \
  -v "Open today's daily note: a ledger Task Link whose task has a running agent shows the robot with a dot; hover for status; click opens the Agent Card" \
  -e <final bob-plugins commit SHA> -e <bob-cli docs commit SHA>
sase bead close dev-1d --note "<what was verified>"
```

It turns phase `PROPOSED FOLLOW-UP:` notes into task beads with `/sase_new_task` only
where warranted. The open bead `dev-7` (decision records for the agent identity loop) is
the natural home for a decision record about this mark, so corroborate it there rather
than filing a duplicate.
