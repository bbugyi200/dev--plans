---
tier: epic
title: Hold a tagged task's agent until the task it "starts after" lands
goal: 'Linking Bob task B as "starts after" task A and tagging B with #agent makes B''s
  agent launch by itself once A''s work has landed, and both tasks show the wait in
  Obsidian.

  '
decisions:
  hold_without_agent:
    ask: Should an open task that has no agent yet hold the agents that start after it?
    default: true
    why:
      The label then means one thing, whoever does the work; "not started" shows on the
      chip.
    answer: true
  thin_review_releases:
    ask: Should a done return that lists no evidence release the next agent?
    default: true
    why: It is still a done return, and 16 of 109 done returns look like this.
    answer: true
  cancel_releases:
    ask: Should canceling a task with no replacement release the agents waiting for it?
    default: false
    why:
      B probably relied on that work; a warning row names the fix, and unlinking starts
      B.
    answer: false
  correct_relation_term:
    ask:
      Correct bob-cli's memory note "Task Relation", which says such a label never
      blocks?
    default: true
    why: This plan makes that sentence misleading. It is a bob-cli glossary memory note.
    answer: true
  record_wait_decision:
    ask:
      Add a bob-cli memory decision record for where a waiting agent is held, and why?
    default: false
    why:
      It is new guidance, not a correction, and nobody asked for it. The docs own the
      rule.
    answer: true
phases:
  - id: verdict
    title: bob decides what a tagged task waits for
    depends_on: []
    size: medium
    description:
      "verdict: add relations.agent_wait_labels, the wait verdict, waits_for on request
      records, and shared test vectors in bob-cli."
  - id: offers
    title: bob's offers, capture text and label list know about waits
    depends_on:
      - verdict
    size: medium
    description:
      "offers: stop offering tagged tasks as successors, reword the authoring text, and
      report agents a completion starts, in bob-cli."
  - id: dispatch
    title: sase-bob leaves a waiting tag alone
    depends_on:
      - verdict
    size: medium
    description:
      "dispatch: read schema 4, hold waiting tags in intake, write refusal rows, and
      show waits in status, scan, preview and doctor."
  - id: chips
    title: Both tasks show the wait in Obsidian
    depends_on:
      - verdict
    size: medium
    description:
      "chips: twin the verdict in Bob Ledger Tools and draw the waiting chip, the
      next-agent mark and the tooltip sentence."
  - id: rows
    title: Robots on the link rows
    depends_on:
      - chips
    size: small
    description:
      "rows: draw agent marks on starts-after and starts-before rows, and add the redo
      caution to the Agent Card."
  - id: gestures
    title: Pickers, the Agent stage and notices say it before you commit
    depends_on:
      - offers
      - chips
    size: medium
    description:
      "gestures: mirror the offer rule and add wait text to the link picker, Agent
      stage, Done notice and cancel stage."
  - id: turn_on
    title: Turn it on for "starts after"
    depends_on:
      - offers
      - dispatch
      - rows
      - gestures
    size: small
    description:
      "turn_on: prove every dispatch machine is ready, then add the chezmoi line and
      check it on each machine."
proposed_by: bbugyi200.athena.research.dev-2c.plan
proposed_with: claude/opus
parent_bead: dev-2c
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-26 15:49:49
status: wip
---

- **PROMPT:**
  [prompts/202612/relation_agent_waits.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/relation_agent_waits.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                 | Why                                                                             |
| ------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| derives-from | [research:202612/relation_agent_waits/relation_agent_waits__final.md][1] | Lead report whose recommended solution and requirement changes this epic builds |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/relation_agent_waits/relation_agent_waits__final.md

<!-- sase:links:end -->

# Plan: Hold a tagged task's agent until the task it "starts after" lands

Bob task bead `dev-2c` (Bob task `sase_bob.md#^sase-blocker-relations`). This plan
builds the recommendation of
`research:202612/relation_agent_waits/relation_agent_waits__final.md`. I checked its
load-bearing claims against bob-cli, sase-bob, bob-plugins and sase, and they hold.
Bryan has not reviewed the report.

## The change in one paragraph

Task B "starts after" task A, and Bryan tags B with `#agent`. While A is unfinished, B
**keeps its tag** and shows `⧗ after “A”`. It has no bead, agent or workspace. When A's
work lands, B launches through the normal path, usually within a few minutes, and reads
its own text and the repository as they are then. If A fails or asks something, B keeps
waiting and its chip turns amber.

Three controls, all of which exist today: remove the link to start B now, remove the tag
to cancel, or check A off to say it is good enough.

### What differs from the Bob task

1. **No early launch and no `%wait`.** The task suggested launching an agent that waits.
   A bead wait checks only that the bead is closed, so a canceled A would release B.
   Text placed before a swarm reaches only its first agent. Holding the tag has neither
   problem, and SASE needs no change.
2. **B waits for A's task, not for a named agent.** Redos, plans and swarms then need no
   special handling.
3. **A needs no agent yet.** Both tasks can be linked and tagged in one sitting.
4. **Only `done` work releases B.** Failed, partial and declined work does not.
5. **"Landed" does not mean "reviewed".** `Depends On` stays the link for "I want to
   check A first".
6. **Checking A off launches B,** so the Done notice says so.
7. **"starts after" keeps offering B to Bryan** when A is parked or done, except while B
   is tagged or has an active agent.
8. **The link must exist before B launches.** Adding it later does not affect a running
   agent.

## Rules for every phase

- **Never edit files in the Bob vault.** Read-only `bob query` and `bob agents requests`
  are fine. The vault changes only through `bob plugins sync`, which deploys plugin
  builds.
- **bob-cli owns the rule.** sase-bob obeys what bob reports and never judges A itself.
  Obsidian chips read the metadata cache and run no `bob` command, so Bob Ledger Tools
  needs a twin of the rule. Shared vectors pin the two, as they do for the REVIEW lane.
- **An empty or missing `agent_wait_labels` holds nothing**: no verdicts, no extra note
  reads, no new marks. Only two changes apply without it: the readiness field in the
  requests answer, and tagged tasks no longer being offered as successors.
- Open repositories with `/sase_repo`: `bob-cli`, `sase-bob`, `gh:bobs-org/bob-plugins`
  and `chezmoi`. Read each `AGENTS.md` first. This `dev` repo gets no change.
- Checks: `sase tool run check` in bob-cli and sase-bob. In bob-plugins, `npm ci`, then
  `npm run build`, `npm test`, `npm run validate` and `npm run docs:check`, then
  `bob plugins sync`. Follow the repository's rule when sync refuses an overwrite.
- Never edit bob-cli's version or `CHANGELOG.md`. Never install bob, SASE or sase-bob
  globally.

**Governing bob-cli decisions:** `decisions:machine-owns-agent-request`,
`decisions:review-is-read-from-the-agent`, `decisions:agent-walk-counts-waiting-tasks`,
`decisions:relation-labels-carry-descriptions`, `decisions:unblocked-tasks-are-offered`,
`decisions:task-deps-are-depends-on-links`, `decisions:servers-queue-note-writes`,
`decisions:mac-capture-is-a-thin-client` and
`decisions:bob-cli-releases-ride-a-daily-train`.

## The verdict

For every link on B's own 🪢 LINKS line whose label is in `agent_wait_labels`, bob
reports one state. Matching uses the normal label key, so `Starts After:` counts. The
generated LINKED FROM line, text mentions, and the inverse `starts before` never hold
anything.

**B may launch only when every state is `finished`.**

| State         | Reason code                                                                      | When                                                                                                             |
| ------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `finished`    | `task_done`                                                                      | A is `[x]`, live or in the `done/` archive                                                                       |
| `finished`    | `agent_done`                                                                     | every counted agent on A is in `review`, `review_thin` or `accepted` with outcome `done`, and no redo is pending |
| `waiting`     | `agent_active`                                                                   | an agent is `claimed`, `queued`, `held` or `running`                                                             |
| `waiting`     | `agent_requested`                                                                | A carries `#agent` and no agent has picked it up, even if an older run is in Review                              |
| `waiting`     | `redo_pending`                                                                   | Bryan asked for changes and the redo has not started                                                             |
| `waiting`     | `agent_unreadable`                                                               | the agent note is missing or damaged, as during a sync                                                           |
| `not_started` | `no_agent`, `agent_dropped`                                                      | A is open and nobody works on it                                                                                 |
| `needs_you`   | `agent_asks`, `agent_failed`, `agent_partial`, `agent_declined`, `agent_unknown` | the run stopped short of `done`                                                                                  |
| `needs_you`   | `request_refused`                                                                | A is tagged and carries a `⚠️ AGENT:` row                                                                        |
| `refused`     | `target_canceled`, `target_missing`, `target_ambiguous`, `not_a_task`, `loop`    | B can never start as it is linked                                                                                |

- **Counted agents** are the agent links on A's own line, outside code, whose note has
  an empty `next`. With several, the state is the first of `needs_you`, `waiting`,
  `not_started`, `finished` that any of them has.
- **A pending redo** follows the existing rule: `change_request` counts only in the
  states redo is allowed from. The key that an accepted or dropped note keeps is spent.
- **Replacements.** If A was closed by a link whose label moves dependents
  (`dependents: move`) or by a merge label, judge that link's target instead, and
  repeat. This covers "implemented by", "superseded by", "duplicate of" and "merged
  into". A label with `dependents: free`, such as "obsoleted by", is not followed.
- **Loops** cross both link types. Follow wait labels and Depends On through unfinished
  tasks, tagged or not. If B is reached again, the state is `refused` with `loop`. A
  finished task ends the search. A replacement chain that returns to itself is a loop
  too.
- Read notes through the queued-change overlay (`Notes`), so a claim that is still in
  the note queue counts.

> [!decision] hold_without_agent = no An open A with no agent and no tag reports
> `finished` with reason `no_agent`, so B launches at once. `not_started` is then never
> reported, and its chip text is not built.

> [!decision] thin_review_releases = no `review_thin` reports `needs_you` with reason
> `agent_no_evidence`. Checking A off releases B.

> [!decision] cancel_releases A canceled A with no replacement reports `finished` with
> reason `target_canceled`, and no warning row is written for it.

## Phase `verdict` (bob-cli)

1. **Setting.** Add `relations.agent_wait_labels` in `src/native/config/relations.rs`,
   parsed like `successor_labels`. A label may be in both of those lists. In any other
   combination the present rule stays: a label in two lists loses every effect, now
   across all five.
2. **Fail closed.** Other label lists skip a bad entry with a warning. Here a skipped
   entry would launch an agent early. So if this list is malformed, or one of its
   entries is invalid or dropped for overlap, `bob agents requests` exits 2 with
   `agent_wait_labels_invalid` and names the entry. Other commands only warn.
3. **Verdict module.** Put the rule in its own module as a pure function over note text,
   with a reader for other notes. Reuse the agent-note reader behind `walks::agents`,
   `resolve_note`, and the task anatomy. Read each note at most once per run.
4. **Records.** With a non-empty list, `bob agents requests` answers
   `schema_version: 4`, and every record has `waits_for[]`, which may be empty:

   ```json
   {
     "label": "starts after",
     "state": "needs_you",
     "reason": "agent_failed",
     "locator": "sase.md#^fix-parser",
     "title": "Fix the parser",
     "through": []
   }
   ```

   `through[]` lists the locators of replaced tasks. `eligible`, both digests, and
   everything else keep their meaning. With an empty list the answer stays version 3
   without the field. An older sase-bob accepts only version 3, so it stops instead of
   launching B early.

5. **Readiness.** Every successful answer, version 3 included, gains a top-level
   `agent_wait_labels` array. Its presence says that this bob knows the setting, which
   `sase bob doctor` and the `turn_on` phase rely on.
6. **Text output.** A waiting request adds `⧗ after “Fix the parser” · needs you` to its
   row.
7. **Vectors.** Add `tests/fixtures/agent_waits/vectors.json` with IDs `AW1…`, shaped
   like `tests/fixtures/walks/review-lane.json` (notes and config in, verdicts out). It
   also holds the chip text and tooltip sentence for each case, so both engines share
   the words. Cover every row and bullet above, and at least: two targets; two agents on
   A; A re-tagged after Review; a spent `change_request`; a superseded run; a two-step
   replacement; a loop of wait links; a loop through Depends On; a loop broken by a
   finished task; a link in the same note; an archived target; an empty list.
8. **Docs.** Add a new last section to `docs/task-relations.md` that owns the rule.
   Update `docs/agents.md` (Requests), the JSON reference and the config reference.
   Correct the lines there that say these labels never block.

## Phase `offers` (bob-cli)

1. **Successor offers.** In `task_complete/relation_successors/classify.rs`, hold a
   source that carries `#agent` or has an agent that is not over yet. This applies to
   every successor label. The held text is
   `“B” has an agent · it starts when “A” lands`, or `“B” already has an agent`. Extend
   `tests/fixtures/relation_successor/vectors.json`.
2. **Authoring text.** `bob capture-complete` and the relation rows of `bob capture`
   gain an additive `agent_wait` object with the verdict, and their `message` changes
   when the label holds agents. Bob Mac Capture shows `message` as it is, so it needs no
   change; confirm that against its decoder.

   | Draft                       | Message                                                                   |
   | --------------------------- | ------------------------------------------------------------------------- |
   | B is not tagged             | `🪢 Offers “B” when “A” is parked or done · a tagged agent waits for “A”` |
   | B is tagged, A unfinished   | `⧗ Starts after “A” lands · running 12m`                                  |
   | B is tagged, A finished     | `⧗ “A” has landed · starts right away`                                    |
   | The link would close a loop | `⚠ “A” already waits for “B” · neither would start`                       |

3. **Completions.** When a completion by `bob capture` leaves a tagged task with nothing
   unfinished, report it as `agent_starts[]` and add ` · starts 1 agent` to the Done
   line. A Blocked task does not count.
4. **Label list.** `bob relations list` marks a configured label with `⧗ holds agents`,
   and its JSON adds `holds_agent` and `agent_wait_labels`. Renaming such a label warns
   that `config.yml` needs the new name.
5. **Docs and help.** Update sections 2 and 20 of `docs/task-relations.md`,
   `docs/capture.md`, and the help text that says relations never block. A relation
   still never makes a _task_ Blocked. Say that these labels hold an _agent_.

Both memory changes below are in bob-cli's memory, which this project's plan validator
cannot resolve. So they are ordinary decisions, and a yes authorizes exactly that
change.

> [!decision] correct_relation_term In bob-cli's `glossary:task-relation`, the text
> reads "it still never blocks, and its mirror reads". Make it say that the relation
> never blocks the task, but a label in `relations.agent_wait_labels` holds the source's
> `#agent` launch until the target lands. Change nothing else there. Use
> `/sase_memory_write`, which covers republishing.

> [!decision] record_wait_decision Add the record `agents-wait-on-their-tag` to
> bob-cli's decisions web. The claim: a waiting agent is held as an unclaimed tag, and
> bob alone gives the verdict. The rejected alternatives are a held claim and a parked
> agent with `%wait`, for the reasons in the report. Cite the report and this plan as
> evidence.

## Phase `dispatch` (sase-bob)

1. **Contract.** `agents requests` supports versions 3 and 4. In version 4 a missing
   `waits_for`, or a state this release does not know, is a contract error. An unknown
   reason code is kept and only affects wording.
2. **Hold.** In `Intake._decide`, check the wait last: after routing, privacy and the
   recipe, and just before `_reserve`. A mistake in the recipe then shows when Bryan
   tags the task, not hours later. A live generation still joins before any of this.
   - The first time a tag is held, anchor it and clear any old refusal row. After that,
     a tick over a waiting tag makes no extra `bob` call.
   - Record the hold in the observation's existing `reason` column as a code such as
     `waits:needs_you`. That needs no migration and stores no vault text.
   - Count held tags as `waiting` in the intake report.
3. **Release.** When every wait is `finished`, clear the code, set the tag's arrival
   time to now, and reserve as usual. `Ledger.observe` must treat an edited waiting tag
   the same way it treats a refused one. Otherwise removing the link to start B now
   would count the whole wait as a slow start.
4. **Refuse.** For `refused`, write the normal row. Name no task, because the ledger
   stores row text:

   | Reason             | Row after `⚠️ AGENT:`                                                             |
   | ------------------ | --------------------------------------------------------------------------------- |
   | `target_canceled`  | `a task it starts after was canceled · remove that link, or link its replacement` |
   | `target_missing`   | `a task it starts after can't be found · fix or remove that link`                 |
   | `target_ambiguous` | `a task it starts after matches more than one · fix or remove that link`          |
   | `not_a_task`       | `it starts after something that isn't a task · link a task, or remove that link`  |
   | `loop`             | `the tasks it starts after lead back to it · remove one of those links`           |

   Use the record's own label in place of "starts after".

5. **Short lane.** `_Lane._tags` skips a tag with a wait code, so it is not retried.
   Checking A off still wakes the lane. A landed agent releases B on the next tick.
6. **Show it.** `sase bob dispatch status` prints `waits 3 · 1 needs you` and points to
   `sase bob scan --dry-run`, which lists each waiting task and what it waits for. The
   report wanted the list in `status` itself, but that command is documented as counts
   only. `sase bob preview` adds `waits_for` and a text line; the Agent stage reads it.
7. **Manual claims.** `#bob(…)` and `sase bob claim` start at once, because Bryan named
   the agent. Print a note when the task still waits for something.
8. **Doctor.** Report whether bob's answer has `agent_wait_labels`. If it does not, warn
   that this bob ignores the setting and would launch waiting tasks at once.
9. **Linked Tasks.** Add no new channel. Test that B's bead points at A and its result.
10. **Tests.** Unit tests for each step, and `tests/e2e/test_agent_waits.py` on real bob
    with fake SASE, like `test_linked_tasks.py`. Cover the drills listed under
    [Acceptance](#acceptance). Update `docs/dispatch.md`, `docs/commands.md` and
    `docs/bob-contracts.md`.

## Phase `chips` (bob-plugins, Bob Ledger Tools)

1. **Twin.** Read `agent_wait_labels` with the overlap rule of phase `verdict`. Add a
   pure model fragment that gives the same verdicts, tested against a byte-identical
   copy of `agent_waits/vectors.json`. Build on what exists: the live relation index
   (`145`), agent requests (`138c`), and task agents (`142t`, whose
   `taskAgentRedoPending` and `taskAgentSuperseded` are already the right rules). Expose
   it as a versioned API for the `gestures` phase.
2. **On B**, a chip after the `#agent` capsule:

   | Situation          | Chip                                               |
   | ------------------ | -------------------------------------------------- |
   | waiting            | `⧗ after “Fix the parser”`                         |
   | not started        | `⧗ after “Fix the parser” · not started`           |
   | several unfinished | `⧗ after “Fix the parser” +1`                      |
   | needs you          | `⧗ after “Fix the parser” · needs you`, in amber   |
   | refused            | `⧗ after “Fix the parser” · can't start`, in amber |

   With several targets, name the most urgent: refused, needs you, not started, then
   waiting. Cut titles at 28 characters. A click opens A's task, by keyboard too.

3. **On A**, a quiet mark after its agent chip, or after its title without one:
   `↳ 1 agent next`, or `↳ 1 agent waits` when A needs Bryan. It counts open tagged
   tasks that still wait for A. A click opens B, or A's link row when there are several.
4. **Tooltip.** The capsule's sentence becomes
   `Will run on apollo after “Fix the parser” lands`. For several targets,
   `after “Fix the parser” and 1 more land`. On a Blocked task,
   `once unblocked and “Fix the parser” lands`. The chip's tooltip adds the reason in
   plain words, such as `Its agent failed`.
5. **Look.** Use the agent chip's shape, font and outlined "pending" style, with a
   stroke hourglass mask in the style of the existing glyphs. Shape and words carry the
   meaning, and color only tints. Meet 4.5:1 contrast on plain and lane-tinted rows in
   both themes, support forced colors, and animate nothing. The marks are display-only,
   never copied, and hidden by **Toggle agent chips**.
6. **Counts.** B never counts as needing Bryan in the agent walk, REVIEW or the Agents
   Dash. Only A is asking.
7. **Live.** Repaint both tasks when A's agent note, A's line, B's link or the setting
   changes, in Live Preview and Reading view. Keep the existing viewport and keystroke
   budgets. Without a readable config, as on mobile, draw nothing.
8. **Proof.** Add a preview script like `preview-command-chips.cjs` and look at its
   light, dark and forced-color images before landing. Update `docs/agent-chips.md`
   here, and `docs/task-tag-marks.md` in bob-cli, which owns the capsule's contract.

## Phase `rows` (bob-plugins, Bob Ledger Tools)

1. Draw A's existing robot mark on B's "starts after" row, and B's on A's "starts
   before" row. Managed link rows are left out today, so lift that rule only for LINKS
   and LINKED FROM entries whose label holds agents. Update vector TA10 and the
   "Deferred" list in `docs/agent-chips.md`.
2. When another task that started after this one has already launched, the Agent Card's
   request-changes step says
   `1 agent already started from this work · it won't see the redo`.

## Phase `gestures` (bob-plugins, Task Status Cycler and Navigation Hotkeys)

1. Mirror the offer rule from phase `offers`, with the updated `relation_successor`
   vectors copied into both plugins. Accept a label in both the successor and wait lists
   in their parsers (`089e-successor-relation-policy.js` and
   `022-relations-close-labels.js`).
2. **Link picker.** When the label holds agents, use the messages from phase `offers`.
3. **Agent stage** (`a` on the Task Card). Before launch, say
   `Starts after “A” lands · running 12m`, or `“A” has landed · starts right away`. The
   waiting detail reads `⧗ after “A”` instead of `◌ Waiting`.
4. **Done notice.** Add ` · starts 1 agent` when completing A releases a tagged task.
5. **Cancel stage.** Warn `1 agent waits for this task and won't start`, next to the
   agents that the cancel stops. Leave it out when the cancel names a replacement.

> [!decision] cancel_releases The cancel stage says `canceling starts 1 agent` instead.

## Phase `turn_on` (chezmoi)

The order matters. An older bob ignores the setting and would launch B at once. An older
sase-bob would stop all dispatch.

1. **Check readiness on athena and on apollo** (`ssh apollo`).
   `bob agents requests -f json` must contain `agent_wait_labels`, and
   `sase bob doctor -f json` must list version 4 under `agents requests`. In the vault,
   the deployed plugins must include phases `chips`, `rows` and `gestures`.
2. **If a machine is behind, stop before the config change.** Ask Bryan through
   `/sase_questions` to update it, naming the machine and the build it lacks. Do not
   install anything globally.
3. **Add the setting** to `home/dot_config/bob/config.yml` in chezmoi, and fix the
   comment above `successor_labels`, which says "Never blocks":

   ```yaml
   agent_wait_labels:
     - starts after
   ```

4. **Apply and verify.** Follow chezmoi's `AGENTS.md` to apply on athena, and apply on
   apollo as well: a machine without the line would launch its own waiting tasks at
   once. On both, `bob agents requests -f json` must answer version 4 and list
   `starts after`, and `sase bob dispatch status` must show a healthy next tick. The Mac
   needs the line for the chips. If it is asleep, say so in the closing note.
5. **Leave Bryan one command.** The label's sentence now reads "Best begun once the
   other task ends; a reminder, not a blocker." It lives in the vault, so he runs:

   ```bash
   bob relations describe "starts after" "It begins once the other task is out of your hands."
   ```

   The report's longer sentence also said that an agent waits. bob's help and
   `decisions:relation-labels-carry-descriptions` keep effects out of the sentence, and
   the `⧗ holds agents` badge says that part.

**To turn it off,** first remove the tags of waiting tasks, then the config line.
Removing the line alone launches every one of them.

## Acceptance

| #   | Drill                                                                                           | Proved in               |
| --- | ----------------------------------------------------------------------------------------------- | ----------------------- |
| 1   | Tag A and B together: B launches once, after A lands                                            | `dispatch`              |
| 2   | A's bead is closed while its last agent still finishes: B waits                                 | `dispatch`              |
| 3   | A returns `partial`: B waits in amber. Check A off: B starts                                    | `dispatch`, `chips`     |
| 4   | A fails, is redone and lands: amber, then waiting, then started                                 | `dispatch`, `chips`     |
| 5   | B is a research swarm: none of its agents start early                                           | `dispatch`              |
| 6   | A closes as "implemented by C" while C runs: B waits for C                                      | `verdict`, `dispatch`   |
| 7   | A and B start after each other, and a loop through Depends On: both report it, neither launches | `verdict`, `dispatch`   |
| 8   | Remove the link, and separately the tag, during a wait                                          | `dispatch`              |
| 9   | Restart the dispatcher during a wait: exactly one launch                                        | `dispatch`              |
| 10  | A and B in different projects, and on different machines                                        | `dispatch`              |
| 11  | B's workspace contains A's commit                                                               | Bryan's first real pair |

Drill 11 needs two real vault tasks, which no worker may create. The report expects it
to hold because a workspace is prepared only at launch. In `turn_on`, confirm in sase's
source that this preparation updates the checkout from its remote, and record what you
found.

## Known limits, to document

- Asking for changes on A after B has started does not affect B.
- Vault sync sets the pace between machines. Changes requested moments after A lands may
  come too late.
- In a project that opens pull requests, "landed" can mean opened, not merged. Use
  `Depends On` there.
- Manual agents often end as `unknown`. B then waits until Bryan checks A off.

## Open questions settled without a decision

- **Agents Dash.** Waiting tasks get no group there at first. Add one if the chips and
  the scan prove too little.
- **SASE's `%wait(bead=…)`** treats a canceled bead as finished. That matches its
  documentation, and this feature does not use it, so this epic leaves it alone.

## Landing

The land agent reruns each repository's checks on the landed commits and confirms that
the setting is live on athena and apollo. Then, **before closing this epic**, it records
the sponsoring bead's own return. Closing the epic does not replace it:

```bash
sase bead return dev-2c -o done \
  -s "A tagged Bob task now waits until every task it starts after has landed, then launches by itself" \
  -v "Link B 'starts after' a running A and tag B #agent: B shows the hourglass chip and has no bead, then launches once A lands. B's workspace has A's commit." \
  -e <this plan's plan: ref> \
  -e research:202612/relation_agent_waits/relation_agent_waits__final.md
```

If the setting is not live on both machines, record `-o partial` instead and name what
is missing. The closing note repeats the `bob relations describe` command and the off
switch.
