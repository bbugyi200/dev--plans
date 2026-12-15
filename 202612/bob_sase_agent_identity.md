---
tier: epic
title: "Bob → SASE agent loop, epic 1: named agents on Bob tasks"
goal: "Every agent Bryan delegates a Bob task to (a TUI launch, a `sase run`, or a
  research swarm) is named on that task's own line by a link to a Bob-owned agent note.
  A chip shows the agent's live state and its return, and the `#agent` request family is
  reserved and classified by a dry run, ready for the dispatch epic.

  "
phases:
  - id: extref-guard
    title: Scheme guard for bug external refs (sase)
    depends_on: []
    size: small
    description:
      "extref-guard: in sase's bug_links.normalize_external_ref, only http(s) URLs reach
      the URL splitter; any other scheme (bob:) normalizes to empty. Add regression
      tests across the mirror and TUI callers."
  - id: agent-tags
    title: Reserve the
    depends_on: []
    size: medium
    description:
      "agent-tags: reserve the exact #agent, #agent_plan, and #agent_research tags at
      the capture edge without breaking a-prefix type expansion, refuse to add them when
      agent.name_env resolves, and optionally ship %a."
  - id: agents-requests
    title: Read-only bob agents requests contract (bob-cli)
    depends_on:
      - agent-tags
    size: medium
    description:
      "agents-requests: add the bob agents noun with a versioned, read-only requests
      JSON listing tagged live tasks (locator, digest, lane, parent chain, snapshot,
      flags) plus a --task single-task mode, with zero SASE knowledge."
  - id: agent-note
    title: Agent note species and bob agents update/list/show (bob-cli)
    depends_on: []
    size: medium
    description:
      "agent-note: add the agents/<YYYY>/<stem>.md species with v1 frontmatter, a
      bob-managed region, and user-owned Notes; inert rendering of agent text;
      idempotent, generation-safe update/list/show verbs."
  - id: agent-bind
    title: Line-borne agent link writer (bob-cli)
    depends_on:
      - agents-requests
      - agent-note
    size: medium
    description:
      "agent-bind: bob agents bind performs one guarded task transaction (note,
      line-borne link, tag consumption, block-id mint, optional lane raise, stamped Work
      Log), is idempotent, and keeps agent links out of derived titles."
  - id: bridge-skeleton
    title: Create bobs-org/bob-sase and its bob client (new repo)
    depends_on: []
    size: medium
    description:
      "bridge-skeleton: create the repo through a gate and scaffold the bob_sase plugin
      on the sase-github model (entry points, config, CI); build a schema-checked
      BobClient with a fake-bob fixture, sase bob status, and sase bob doctor."
  - id: bind-macro
    title: "The #bob(<locator>) macro (bob-sase)"
    depends_on:
      - bridge-skeleton
      - agent-bind
    size: medium
    description:
      "bind-macro: a sase_macros workflow whose pre-step binds the launching agent
      (fan-out swarms bind their lead once, failures never block the launch), whose
      prompt_part injects the quoted task snapshot, and whose post-steps record the
      return."
  - id: bridge-commands
    title: sase bob bind, refresh, and scan --dry-run (bob-sase)
    depends_on:
      - bind-macro
    size: medium
    description:
      "bridge-commands: after-the-fact sase bob bind, manual refresh of stale agent
      notes, and a write-nothing scan that routes tagged tasks to SASE projects and
      classifies privacy and refusals."
  - id: agent-chip
    title: Agent chip and glyph in Obsidian (bob-plugins)
    depends_on:
      - agent-note
    size: medium
    description:
      "agent-chip: a display-only chip after agents/ links that reads agent-note
      frontmatter through the metadata cache only, plus the inline glyph that hides the
      robot alias, accessibility rules, and node tests."
  - id: rollout
    title: Install, document, and smoke-test the loop (chezmoi + dev)
    depends_on:
      - extref-guard
      - bridge-commands
      - agent-chip
    size: small
    description:
      "rollout: install bob-sase on every host through chezmoi, seed personal config,
      update the dev README loop text, smoke-test end to end on a fixture vault, and
      leave Bryan a live-pilot checklist."
decisions:
  repo_public:
    ask: Create the new bobs-org/bob-sase plugin repo as a public GitHub repo?
    default: true
    why: Matches bob-cli and bob-plugins; all personal config stays in chezmoi.
    answer: true
  return_block:
    ask:
      "Ask every #bob-bound agent to end with a bob-return block rendered into its agent
      note?"
    default: true
    why:
      Brings evidence to manual launches now, at prompt level, before epic 3 enforces
      it.
    answer: true
  bind_raises_lane:
    ask: Should binding an agent raise its task from Ready/Next to In Progress [/]?
    default: true
    why: Report R4. A one-way raise is allowed by decisions:task-lanes-are-sticky.
    answer: true
  pct_a_sugar:
    ask: "Ship the %a capture directive that writes #agent in this epic?"
    default: true
    why:
      "Report Q12 recommends it, with %o to #off as precedent; the cost is one grammar
      bump."
    answer: true
proposed_by: bbugyi200.athena.research.6t.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 22:21:00
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_sase_agent_identity.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/bob_sase_agent_identity.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                          | Why                                                                                                                                         |
| ------------ | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md | Lead research report whose recommended solution, requirement adjustments, and phasing (phases 0-1: ground + identity) this epic implements. |

<!-- sase:links:end -->

# Bob → SASE agent loop, epic 1: named agents on Bob tasks

## Context

This plan implements the lead research report
`research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md`. Its verdict is
**build**, in phases. Its main argument: launching agents is already cheap. The real
cost is the **open loop**. Today 17 tasks sit in `[/]`, every one delegated, and none
names the agent that took it. This epic covers the report's phases 0 (ground) and 1
(identity), because they are the first slice that lands and pays off on its own:

- Bryan adds `#bob(<note>:<block-id>)` to any launch prompt.
- The task line in Bob then gains `[[agents/2026/<name>|🤖 <name>]]`, and a Work Log
  "picked up" entry is stamped.
- A chip after the link reads `● 12m` while the agent runs, and `✓ review · <summary>`
  once it has returned.
- This fixes the anonymous delegations immediately. It also proves the whole rendering
  pipeline (agent note, link, chip) before any automation exists.

The report's later phases (the `#agent` dispatch loop, core `launch: auto`, the
return-field contract, the Agent Card, plan and research modes) are follow-up epics.
They are listed at the end of this plan.

The report's requirement adjustments R1–R9 are the baseline. This plan does not
relitigate them:

- `#agent`, not `#sase` (R1).
- Reuse the bug-mirror primitives, not the mirror pass (R2).
- A per-bead `launch: auto` field (R3, a later epic).
- A line-borne agent link plus one Work Log pickup line (R4).
- Returns and evidence render through a Bob-owned agent note (R5).
- Only Bryan settles a task (R6).
- A narrow v1 scope (R7).
- Exactly one new repo, `bobs-org/bob-sase` (R8).
- Privacy opt-in for public bead stores (R9).

### What Bryan sees after this epic

```markdown
- [/] #task Fix images from Google Keep! [[agents/2026/bob-cli-k3|🤖 bob-cli-k3]]
  ^gkeep-images
  - The image should be rendered (like `%c` does) and `Z` should work on that line!
  - 🛠️ **WORK LOG**
    - _2026-12-14 18:33_ — 🤖 bob-cli-k3 picked up on athena
```

In Live Preview, the `🤖 ` alias hides behind a monochrome glyph, and a chip follows the
link (`● 12m`, then `✓ review · 3`). Plugins-off Markdown, GitHub, nvim, grep, Tasks
queries, and walk cards all show the plain link.

## Where the code contradicts the report (follow the code)

The claims were verified against these checkouts: sase `1917d5d6`, sase-core `3fcd576d`,
bob-cli `8b37b714`, bob-plugins `da008a70`, and sase-github `cad13bc`.

| Report claim                                                                          | Code reality                                                                                                                                                                                                                                                                                                                                                                    | Plan consequence                                                                                                                                                                    |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A `%bob:<locator>` composer directive can bind manual launches (T4, phase 1)          | `%` directives are a closed set: `_KNOWN_DIRECTIVES` in `src/sase/macro/_directive_types.py`. Plugins add `#` macros through `sase_macros`. An embedded macro workflow runs **pre-steps before the agent**, a `prompt_part`, and **post-steps after it**. Post-steps marked `finally: true` run even when the agent fails (`src/sase/macro/workflow_executor_steps_prompt.py`). | Bind through a plugin macro, `#bob(<locator>)`. Its pre-step binds, its prompt_part injects the task snapshot, and its post-steps record the return. No SASE core change is needed. |
| Capture refuses writes under `agent.name_env` (T14)                                   | `agent.name_env` only signs notes (`src/native/agent_signature.rs`). No refusal path exists.                                                                                                                                                                                                                                                                                    | The refusal is new bob-cli work (phase `agent-tags`).                                                                                                                               |
| Claims can be guarded by `--expect <digest>`                                          | No task command takes `--expect`. The precedents are the stale-safe `TaskRef` `LINE:digest8` (`note_tasks.rs`) and the records/albums `expect: sha256:` envelopes.                                                                                                                                                                                                              | `bob agents bind --expect` is new and builds on `line_digest` / `TaskRef`.                                                                                                          |
| The claim "raises the lane to `[/]`"                                                  | No CLI sets a lane. `[/]` comes from an `=x` close outcome or Obsidian keys.                                                                                                                                                                                                                                                                                                    | The raise is new writer work, bounded by `decisions:task-lanes-are-sticky`: raise only, never lower.                                                                                |
| The scheme guard is needed in sase-core and in sase                                   | sase-core has no normalizer; it stores `external_ref` raw under a unique partial index. `sase bead create -x` does not normalize either. The only normalizer is `src/sase/bug_links.py`.                                                                                                                                                                                        | The guard is Python-only (phase `extref-guard`).                                                                                                                                    |
| The link alias is harmless to derived titles                                          | `display_title` keeps wikilink alias text, so titles would read `🤖 bob-cli-k3`. `title_for_mint` keeps the raw wikilink.                                                                                                                                                                                                                                                       | Phase `agent-bind` excludes agent links from title derivation.                                                                                                                      |
| Lanes are `[ ]`, `[*]`, `[/]`, `[x]`, `[-]`                                           | `docs/reference/vault-format.md` also defines derived `[?]` Blocked.                                                                                                                                                                                                                                                                                                            | Requests report Blocked tasks with a reason, but those tasks are never eligible.                                                                                                    |
| The chip copies "mail-link-marks", which is display-only with zero subprocesses (T12) | The reply badge reads only the metadata cache, but the same mixin's archive-receipt chips spawn `bob gmail list`. Emoji hiding lives in task-anatomy-marks and applies to child-bullet wires only.                                                                                                                                                                              | Copy only the cache-reading badge half. Inline alias hiding on the task line is new bob-plugins code.                                                                               |
| The Agent Card is modeled on the Mail Close Card                                      | `MailCloseCardModal` is a close-confirmation modal, not a hover card.                                                                                                                                                                                                                                                                                                           | The Agent Card is new UI, deferred to epic 3, and its actions use Command Mode's bob-only chip rules.                                                                               |
| Routing lives in `bob agents requests`                                                | `project_name_aliases` is a bob concept, but enabled SASE projects are SASE state. bob-cli must keep zero SASE imports.                                                                                                                                                                                                                                                         | bob emits the residence note and parent chain (with aliases and `sase_project:`). The bridge (`sase bob scan`) does the routing.                                                    |
| A `sase_axe` plugin group exists for routines                                         | No such group exists. Routines are console scripts on `sase.jobs`, declared under `axe.routines` through `sase_config`.                                                                                                                                                                                                                                                         | This matters only for epic 2's bridge routine. This epic needs no daemon.                                                                                                           |
| `bob nightly` has a host pin                                                          | It does not. Pins exist as `gmail.writer`, `gcal.writer`, and `tick.writer` (`check_writer`).                                                                                                                                                                                                                                                                                   | Epic 2's `agents.writer` pin copies `gmail.writer`. In this epic, writes come only from the launching host's macro steps: one gesture, one host, and one writer per agent note.     |

## Decisions on the report's open questions

At most five open questions can be reviewer decisions (frontmatter). The other questions
are settled here using the report's defaults, or are deferred to the epic that needs
them.

| #         | Question                                         | Disposition here                                                                                                                                                                                      |
| --------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1         | Tag family                                       | Adopted: `#agent`, `#agent_plan`, `#agent_research` are reserved now. Only `#agent` will launch, in epic 2. `#sase` stays a topic tag.                                                                |
| 2         | Repo                                             | Adopted: one new repo, `bobs-org/bob-sase`, a Python SASE plugin (package `bob_sase`). Visibility is decision `repo_public`.                                                                          |
| 3         | Bridge and writer host                           | Deferred to epic 2 (athena, `agents.writer`). This epic has no periodic writer.                                                                                                                       |
| 4         | Default size for `#agent`                        | Epic 2 (`medium`).                                                                                                                                                                                    |
| 5         | Caps                                             | Epic 2 and 3 (12/day, burst breaker 5/tick, backpressure 8).                                                                                                                                          |
| 6         | Agent note home                                  | Adapted to `agents/<YYYY>/<agent-name>.md`, because manual binds have no bead. Bead-launched workers are named by their bead ID, so epic 2 gets the report's `agents/<YYYY>/<bead-id>.md` for free.   |
| 7         | `public_ok` seed                                 | Adopted as `sase bob scan` config, seeded with bob-cli, bob-plugins, sase, sase-spotify, and tailnet.                                                                                                 |
| 8         | External ref                                     | The guard lands here. `bob:req:<digest12>` is used from epic 2.                                                                                                                                       |
| 9, 10, 13 | Settle window, rerun dedupe, Bryan settles first | Epic 2.                                                                                                                                                                                               |
| 11        | Task type `bob`                                  | Epic 2.                                                                                                                                                                                               |
| 12        | `%a` capture sugar                               | Decision `pct_a_sugar`.                                                                                                                                                                               |
| 14        | CLI nouns                                        | Adopted: `bob agents …` on the vault side, `sase bob …` on the bridge side.                                                                                                                           |
| 15        | First spike                                      | Split. The scheme-guard proof is in `extref-guard`. The authored-bytes proof is in `agent-bind` tests. The return-across-host-completion proof goes to epic 3, and task_launch correlation to epic 2. |

## Architecture of this epic

```text
Bryan's launch prompt ── "#bob(bob:gkeep-images) Fix this …"
        │
        ▼  (bob-sase macro, runs on the launching host)
  pre-step ── bob agents bind --task bob:gkeep-images --agent $SASE_AGENT_NAME …
        │        └─ one guarded vault write: agent note + task-line link
        │           (+ Work Log pickup line, lane raise, block-id mint)
  prompt_part ─ quoted task snapshot (bob agents requests --task … -f json)
        │        + "never edit the vault" + return-block instructions
  agent runs
        │
  post-steps (finally) ── bob agents update --agent <stem> --run <key> --state review|failed …
        │        └─ rewrites the agent note only; never the task line
        ▼
Obsidian ── chip reads agent-note frontmatter through the metadata cache
```

The ownership rules follow the report:

- bob writes every vault byte.
- SASE-side code (bob-sase) only calls `bob` verbs.
- bob-plugins only displays.
- The LLM agent never writes the vault. Macro steps are host-side workflow steps, not
  agent actions.

## Cross-cutting rules for every phase

- **Open the target repo first.** Each phase names its repo. Open it with `/sase_repo`
  (`sase repo open sase`, `sase repo open bob-cli`,
  `sase repo open gh:bobs-org/bob-plugins`, `sase repo open gh:bobs-org/bob-sase`), work
  only under the printed path, and read that repo's `AGENTS.md` before editing.
- **bob-cli rules.**
  - Cite governing decisions as `decisions:<keyword>`. This epic touches
    `decisions:capture-reserves-clock-tags`, `decisions:capture-percent-o-writes-off`,
    `decisions:capture-expands-unique-type-prefixes`,
    `decisions:type-accelerators-claim-one-letter`,
    `decisions:mac-capture-is-a-thin-client`, `decisions:task-lanes-are-sticky`,
    `decisions:task-status-is-derived`, `decisions:task-block-anatomy`,
    `decisions:task-log-entries-are-stamped-at-write`, and
    `decisions:bob-cli-releases-ride-a-daily-train`.
  - Never edit the `Cargo.toml` version or `CHANGELOG.md`.
  - Mark any JSON contract break with `!`.
  - New JSON outputs are documented in `docs/reference/json-outputs.md` with a
    `schema_version`.
- **Never write Bryan's live vault from tests or phase work.** Use fixture vaults
  (`BOB_DIR` pointed at a temp dir) everywhere.
- **Exactly one task-line write per bind.** Every later state change goes to the agent
  note. This removes the same-line sync-conflict risk the report flags.
- **Agent-authored text is inert.** Agent text in an agent note never becomes a task, an
  inline field, Templater code, or a live tag.

**Memory carve-out.** bob-cli keeps its decision records under `sase/memory/decisions/`,
which is SASE memory. The report proposed writing records first. They cover:

- the line-borne agent link and agent note species;
- the `#agent` family reservation and agent-signature refusal;
- pickup raises the lane;
- the agent note is the only post-bind write target.

The original request did not ask for memory changes, so these records are **out of
scope**. No phase edits any `sase/memory/` file in any repo. (This plan cannot carry a
memory decision for them, because bob-cli's `decisions` web does not resolve from the
dev project.) A phase worker whose repo conventions would otherwise call for a record
appends a `PROPOSED FOLLOW-UP:` note to its phase bead naming the record, and the land
agent decides which proposals become `memory` task beads.

## Phase `extref-guard`: Scheme guard for bug external refs (sase)

**Repo:** sase. **File:** `src/sase/bug_links.py`.

`normalize_external_ref` sends any value with a URL scheme to `_split_external_url`.
That function keeps the last path segment of the value. As a result, today
`bob:bob.md#^alt-f` becomes `bug:<project>#bob.md`: every task in one note collapses to
one identity, and the GitHub mirror and TUI treat it as a mirrored issue.

**The fix:**

- Only `http`/`https` URLs go through `_split_external_url`, and only GitHub issue or PR
  URLs yield a project.
- Any other explicit scheme (for example `bob:`, `file:`, `mailto:`) normalizes to `""`.
- The existing `bug:` prefix stripping, bare numbers, `#n`, `<project>#<n>`, and
  `owner/repo#n` forms keep their current results.
- Check how Python's `urlsplit` treats `name:digits`, and keep any existing behavior the
  current tests pin.

**Tests:** regression tests pin these values:

- `bob:bob.md#^alt-f` → `""`
- `bob:req:0123456789ab` → `""`
- a GitHub issue URL → unchanged
- `bug:sase#42` → unchanged

Add one test per caller showing that a `bob:` ref is _not_ treated as a mirrored bug:

- `external_mirror/_issue_planning.py` (the identity index skips it);
- `ace/tui/widgets/artifacts/beads_data.py`;
- `ace/tui/widgets/artifacts/beads_filtering.py`;
- `ace/tui/actions/_artifacts_beads_issue_mutations.py`.

**Done when:** sase's `just check` passes. This is a standalone bug fix and can land
first.

## Phase `agent-tags`: Reserve the #agent family and refuse it under agent signatures (bob-cli)

**Repo:** bob-cli.

1. **Reserve the family.** Reserve the exact tags `#agent`, `#agent_plan`, and
   `#agent_research` as capture-edge task tags, not types. Follow the
   `src/native/clock_tags.rs` precedent (`is_reserved_type_name`,
   `capture_edge_tag_end`).
   - Reserve exact names, not a prefix. Unique-prefix type expansion and one-letter type
     accelerators for other `a…` types must keep working.
   - Add a test that a configured `a…` type still auto-applies.
   - Put the family in one shared constant (for example `AGENT_REQUEST_TAGS` with mode
     names) that later phases import.
2. **Refuse the family under agent signatures (new behavior).** When `agent.name_env`
   resolves, every bob writer that could _add_ a family tag refuses with a teaching
   error: "agents cannot request agents — ask Bryan to add `#agent`". This covers
   capture, task edits, and records notes.
   - Removing a family tag stays allowed, because `bob agents bind` consumes tags from
     inside macro steps.
   - Test both directions.
3. **Ship `%a`.**

   > [!decision] pct_a_sugar Add `%a`, which writes canonical `#agent` on the new task
   > its line creates, mirroring `%o`. The work:
   >
   > - add a `DIRECTIVE_SPECS` entry and a `DirectiveKind` variant;
   > - add token classification, the occurrence family, and duplicate messages;
   > - add editor parse support and completion rows;
   > - add a new-task-only policy modeled on `offclock_policy.rs`;
   > - write the tag in the capture plan;
   > - bump `GRAMMAR_REVISION` and update the `capture-parse` JSON docs;
   > - update `docs/capture.md`.
   >
   > Mac Capture stays a thin client (`decisions:mac-capture-is-a-thin-client`). Confirm
   > that the grammar bump needs no Mac-side change beyond its normal compatibility
   > check; if it does, record a `PROPOSED FOLLOW-UP:`.

   > [!decision] pct_a_sugar = no Skip `%a`. Typed `#agent` and the epic 2 Delegate
   > action cover the gesture.

**Docs:** in `docs/capture.md`, add the reserved family next to `#off`.

## Phase `agents-requests`: Read-only `bob agents requests` contract (bob-cli)

**Repo:** bob-cli.

Add a new top-level noun `bob agents`, registered in `SUBCOMMANDS` in `src/runner.rs`.
This phase ships its first, read-only verb.

**`bob agents requests [-f json] [--task <locator>]`**

- **Which tasks it lists:** without `--task`, every live task carrying a family tag.
  Selection is by Bob lane:
  - `[ ]`, `[*]`, and `[/]` are eligible;
  - derived `[?]` Blocked is listed with its reason but `eligible: false`;
  - closed lanes are never listed.

  Selection must never use a Dataview-style `!completed` check (report T2: cancelled
  `[-]` tasks would match).

- **With `--task`:** the same record for exactly one task, tagged or not. The bind
  macro's prompt_part uses this.
- **JSON** (`schema_version: 1`, documented in `docs/reference/json-outputs.md`). One
  object per task:
  - `locator`: the `stable_task_key`, `path#^id` or `path@hex8`;
  - `block_id`, nullable;
  - `digest`: a stable digest of the task line plus its child subtree, built on
    `line_digest`;
  - `lane` and `blocked_reason`;
  - `mode`: `agent | agent_plan | agent_research | null`;
  - `residence`: the note path;
  - `parent_chain`: the residence note, then each `parent` up to the root. Each entry
    carries `stem`, `kind`, `project_name_aliases`, and frontmatter `sase_project`, if
    present.
  - `snapshot`:
    - `title`: tags and agent links stripped;
    - `reqs`: numbered requirements;
    - `notes`: stamped note bullets;
    - `images`: vault-relative image paths;
  - `flags`: `gmail` (a mail wire or `[[mail/…]]` link), `recurring`, `prj_line`;
  - `agent_links`: existing `agents/` links on the line.
- **Text output:** a compact human table.
- **Boundaries:** zero SASE knowledge. Routing to SASE projects is the bridge's job.
- **Performance:** one vault scan, reusing the existing task index. No new watcher.

**Tests:** fixture vault tests cover:

- lane filtering, including cancelled and Blocked tasks;
- digest stability across unrelated edits elsewhere in the note, and digest change on
  any edit inside the task block;
- Gmail, recurring, and `^prj` flags;
- locators with and without block IDs;
- the JSON schema snapshot.

## Phase `agent-note`: Agent note species and `bob agents update/list/show` (bob-cli)

**Repo:** bob-cli.

### The species

Add an agent-run note species at `agents/<YYYY>/<stem>.md`.

- **Classification:** by folder, not by a configured type, following the mail-note
  precedent: a `note_catalog` classify branch plus a kind key, and an `agents.folder`
  config defaulting to `agents`.
- **Not a property-card species in v1.** This avoids the
  `decisions:card-editors-cover-authored-type-fields` editor obligations; say so in the
  docs.
- **Docs:** a section in `docs/reference/vault-format.md`.

**Frontmatter (v1):**

- `parent`: the task's residence note, per the vault rule that new notes carry a
  `parent`;
- `agent`, `run` (the run key), `task` (`[[note#^block-id]]`), `project`;
- `mode` (`direct | plan | research | manual`) and `origin` (`bind | dispatch`);
- `state` and `state_since`;
- `model`, `host`, `launched_at`, `ended_at`;
- `outcome`, `summary`, `verify`, `evidence` (a count);
- `content: agent-authored`.

**State vocabulary.** All states are reserved now; epic 1 writes only `running`,
`review`, `review_thin`, `declined`, `failed`, and `unknown`:

- `claimed`, `queued`, `held`, `running`, `needs_you`;
- `review`, `review_thin`, `declined`, `failed`, `unknown`;
- `accepted`, `dropped`.

**Body:**

- A bob-managed region between versioned markers, for example
  `<!-- bob:agent:begin v1 -->` … `end`. Reuse the `host_catalog` region engine or the
  Gmail receipt marker helpers. The region holds the return callout, the evidence list,
  and a compact stamped timeline.
- A user-owned `## Notes` section, following the `records/notes_section.rs` precedent.
  bob never rewrites it.

**Inert rendering:** agent-authored strings are rendered inert. Stray `#task` and other
tags, `[k:: v]` inline fields, `[[…]]` links, and Templater `<% %>` are escaped or
neutralized. Cover each case in tests.

### Verbs

- **`bob agents update --agent <stem> --run <key> [--state S] [--outcome O] [--summary …] [--verify …] [--evidence-json @file] [--event "<text>"] [-f json]`**
  - Rewrites only the frontmatter and the managed region, and never touches the task
    line.
  - Idempotent.
  - A `--run` that differs from the note's `run` is an older generation: its event is
    appended to the timeline, and state is never regressed.
  - A terminal state never returns to `running` within one run.
- **`bob agents list [-f json]`** lists agent notes: stem, state, state_since, task,
  project, and run.
- **`bob agents show --agent <stem> [-f json]`** prints one note's facts.

The JSON contracts are documented with `schema_version: 1`.

**Tests:** fixture-vault coverage for:

- create and update round trips;
- user `## Notes` bytes preserved exactly;
- older-run events not regressing state;
- inert escaping;
- the frontmatter schema snapshot.

## Phase `agent-bind`: Line-borne agent link writer (bob-cli)

**Repo:** bob-cli. Builds on the agent-note writer and the requests locator and digest.

**`bob agents bind --task <locator> --agent <name> [--expect <digest>] [--run <key>] [--host H] [--model M] [--project P] [--mode M] [-f json]`**

`--task` accepts every `TaskLocator` form: `note:block-id`, `[[note#^block-id]]`, and
`stable_task_key`.

Bind performs **one guarded vault transaction**:

1. **Resolve and check.** Resolve the task.
   - If `--expect` is given and the block digest differs, exit 3 with a teaching message
     and write nothing.
   - A closed (`[x]`/`[-]`) task refuses, with exit 2.
2. **Create the agent note.** Use the `agent-note` writer: state `running`,
   `origin: bind`.
   - Stem: the agent name, sanitized to filename-safe characters.
   - If a note with that stem already exists for a _different_ run, add a numeric
     suffix.
3. **Write the task line.**
   - Remove any family tags.
   - Insert `[[agents/<YYYY>/<stem>|🤖 <name>]]` before trailing fields and the block
     ID.
   - If the line already links a _different_ agent note, replace that link (the older
     note keeps its history), and write the Work Log entry as "picked up (after <old>)".
4. **Mint a block ID** if the task has none, using the `capture-task-id` / `suggest_ids`
   machinery. The note's `task:` field then gets a stable link.
5. **Raise the lane.**

   > [!decision] bind_raises_lane Raise `[ ]` and `[*]` to `[/]`. Never lower a lane,
   > and never touch derived `[?]` Blocked. Bind still links and logs a Blocked task,
   > but leaves its checkbox alone (`decisions:task-lanes-are-sticky`,
   > `decisions:task-status-is-derived`).

   > [!decision] bind_raises_lane = no Leave the lane untouched. The link and Work Log
   > entry alone carry identity.

6. **Stamp the Work Log.** Write one entry,
   `*YYYY-MM-DD HH:MM* — 🤖 <name> picked up on <host>`, through the existing Work Log
   helpers (`capture_work_log.rs`, `decisions:task-log-entries-are-stamped-at-write`).

**Idempotency.** Rebinding the same agent and run to the same task is a no-op: no
duplicate link, log, or note. Replaying the command must leave the file byte-identical.

**Derived titles.** Exclude `agents/` links from `display_title`, `normalize_title`, and
`title_for_mint`. Titles, walk cards, and similar-task matching never read `🤖 <name>`.

**Tests.** Fixture-vault tests prove:

- authored bytes outside the edited line are preserved, including tabs, other children,
  and trailing fields;
- `--expect` mismatch writes nothing;
- replay is a no-op;
- the link survives `bob task move` and merge/split (the move engine repairs it);
- the plugins-off Markdown matches the example in this plan;
- a Blocked task keeps `[?]`.

## Phase `bridge-skeleton`: Create bobs-org/bob-sase and its bob client (new repo)

**Repo:** new, `bobs-org/bob-sase`.

### Create the repo

Repo creation is outward-facing, so propose `gh repo create bobs-org/bob-sase` through
`/sase_gate` and let Bryan confirm it. Then `sase repo open gh:bobs-org/bob-sase`.

> [!decision] repo_public Create the repo `--public`, matching bob-cli and bob-plugins.
> The repo holds no personal data: routes, allowlists, and host choices live in chezmoi.

> [!decision] repo_public = no Create the repo `--private`. Install it on hosts from the
> private Git URL.

### Scaffold

Model the package on sase-github:

- **`pyproject.toml`** (hatch) with these entry points:
  - `sase_commands: bob` → `bob_sase.cli`, exposing `main(argv, prog)` and
    `build_parser(prog)`, plus `SUMMARY`;
  - `sase_macros: bob_sase`;
  - `sase_config: bob_sase`, a `default_config.yml` with a `bob_sase:` block:
    `public_ok` (the seed list), `routes` overrides, and `bob_bin`;
  - `sase_plugin_manifest`.
- **Tooling:** `Justfile`, ruff, mypy, pytest, and a GitHub Actions CI workflow copied
  from sase-github.
- **Docs:** a README that states the ownership rules and the boundary: the plugin calls
  only `bob` verbs and never writes vault files.
- **License:** match bob-cli's license.

### Code

- **`BobClient`.** A typed wrapper that runs `bob agents … -f json` and checks
  `schema_version`. An unsupported version raises a teaching error naming the bob
  release needed. It has typed models for requests, agent notes, and bind results.
- **Test fixture.** A fake `bob` executable on `PATH` that replays recorded JSON.
- **`sase bob status`** reports: `bob` found with its version, the contract versions,
  the vault path, the config summary, and the count of bound agents in a non-terminal
  state.
- **`sase bob doctor`** is report-only. It checks the same things and lists issues with
  hints.

## Phase `bind-macro`: The `#bob(<locator>)` macro (bob-sase)

**Repo:** bobs-org/bob-sase.

Ship the macro workflow `bob` through `sase_macros`.

**Accepted argument forms:**

- `#bob(bob:gkeep-images)`;
- a backticked pasted Obsidian block link, `` #bob:`[[bob#^gkeep-images]]` ``.

Macro colon arguments cannot contain `#` or `^` unbackticked
(`src/sase/macro/_processor_lexical.py`). Verify both forms against the parser.

### Pre-step (binds; never blocks the launch)

1. **Resolve the facts.** Get the agent name from `$SASE_AGENT_NAME`; fall back to
   `agent_meta.json` under `$SASE_ARTIFACTS_DIR`. Also resolve the run key (from the
   artifacts dir), host, model, and project.
2. **Bind.** Run `bob agents bind --task <loc> --agent <name> --run <key> …`.
3. **Handle failure without blocking.** If `bob` is missing, the vault is absent, the
   locator is bad, or the task is closed, the step still exits 0. It records the failure
   to a small local journal under the plugin's state dir, which `sase bob doctor` and
   `sase bob status` surface, and the agent runs unbound.
4. **Bind fan-out launches once.**
   - When the expanding agent is one member of a fan-out (research swarms, for example:
     `research.<id>.cdx`, `.cld`, …, `.final`), bind only the launch's lead, the
     `research.<id>.final` agent for swarms.
   - Determine the group from SASE's launch metadata (for example clan, family, or wait
     names). Document the rule.
   - Test that a swarm produces exactly **one** link.

### Prompt part

- Inject the task snapshot from `bob agents requests --task <loc> -f json`. Render it as
  quoted data that is never macro-expanded: title, numbered reqs, stamped notes, and
  image paths.
- Add these instructions: "This task lives in Bryan's Bob vault. Never edit vault files.
  Read-only `bob query` is fine. Ask through questions when the request is ambiguous."

> [!decision] return_block The prompt part also asks the agent to end its final response
> with a fenced `bob-return` block, in YAML:
>
> - `outcome`: `done | partial | declined`;
> - `summary`: ≤160 chars;
> - `verify`: ≤240 chars, one line telling Bryan how to check the result;
> - `evidence`: a list of commit SHAs, PR/stitch URLs, artifact refs, or file paths, or
>   an explicit `no_evidence: <reason>`.

> [!decision] return_block = no No return instructions. Post-steps record only the end
> state and timing. Evidence arrives with epic 2 and 3.

### Post-steps

- **Normal post-step.** Read `_response`. If `return_block` is on, parse the last
  `bob-return` block and map it to a state:
  - `done` or `partial` with evidence → `review`;
  - no evidence → `review_thin`;
  - `declined` → `declined`;
  - a missing or invalid block → `review_thin`, with a "no return block" event.

  Add host-attested facts available locally: model, host, duration, and the artifacts
  listed in the run's `done.json` / `agent_meta.json` (check the field names). Then run
  `bob agents update --agent <stem> --run <key> …`.

- **`finally: true` post-step.** On agent or step failure, set `failed` with the error
  summary.

Both post-steps tolerate bob failures (journal plus doctor). The model is never rerun to
deliver a result.

**Tests:** in bob-sase with the fake `bob`:

- argument parsing for both forms;
- the env fallback;
- bind failure not blocking;
- fan-out binding exactly once;
- return-block parsing, including malformed, missing, and multiple blocks;
- the state mapping;
- `finally` on failure.

Also run one test through SASE's real macro loader, so the workflow validates against
the installed sase.

## Phase `bridge-commands`: `sase bob bind`, `refresh`, and `scan --dry-run` (bob-sase)

**Repo:** bobs-org/bob-sase.

### `sase bob bind <locator> <agent-name>`

Binds an agent after it has launched, for example a swarm lead Bryan forgot to tag. It:

- reads the agent's record from `sase agent list -j -a` (model, project, status,
  `started_at`);
- calls `bob agents bind`;
- if the agent has already finished, immediately runs the same update the post-step
  would. It harvests the final response from the agent's artifacts when one is
  available.

### `sase bob refresh [<agent>…]`

Reconciles non-terminal agent notes (from `bob agents list -f json`) against
`sase agent list -j -a` on this host:

- an agent that is no longer running and has no recorded end becomes `unknown`, with a
  hint;
- a finished one gets its end facts.

It runs manually in this epic; epic 2 turns it into a routine. It only touches agents
this host can see, and says so in its output.

### `sase bob scan --dry-run [-f json]`

Classifies every tagged task from `bob agents requests`. It writes nothing anywhere.

**Route.** Walk the `parent_chain`; the first match against enabled SASE projects wins.
Read the projects through sase's project API or `sase project list`. A project matches
by:

- note stem;
- `project_name_aliases`;
- `sase_project:` frontmatter.

The `bob_sase.routes` config overrides all of these. If nothing matches, refuse with "no
SASE project for <note> · add project_name_aliases or sase_project:". Never guess.

**Store visibility.** Report the project's bead store visibility from SASE repo
metadata, or a cached `gh repo view --json visibility`. Unknown means public: fail
closed. A public store whose project is not in `public_ok` refuses.

**Other refusals:**

- Gmail-derived;
- recurring;
- a `^prj` line;
- derived Blocked;
- `#agent_plan` / `#agent_research`: "supported in a later epic".

**Output.** A table with these columns: route (with 🔒/🌐), mode, size (the default
`medium`), snapshot title, and refusal reason. With `-f json`, a stable schema.

**Tests:** in bob-sase with fixtures: every refusal path, alias and `sase_project`
routing, override precedence, and unknown visibility treated as public.

## Phase `agent-chip`: Agent chip and glyph in Obsidian (bob-plugins)

**Repo:** bobs-org/bob-plugins, plugin `bob-ledger-tools`. Read its `AGENTS.md`:
features are fragments listed in `src/fragments.json`, the 1000-line fragment limit
applies, `node --test` runs the tests, and the build is `scripts/build-plugins.mjs`.

### Where the code comes from

Model the feature on the mail reply badge's _cache-reading half_ only:

- the pure core in `142i-mail-link-marks.js`;
- the Live Preview ViewPlugin in `271e`;
- the reading-view post-processor in `271f`.

Do not copy the archive-receipt path, which spawns `bob`. The agent chip runs zero
subprocesses.

### The chip

- **Pure core.** A new fragment holds the tokenizer for `[[agents/…|🤖 …]]` links and
  `agentNoteFactsFromFrontmatter`.
- **Placement.** A CodeMirror widget at the link's end, plus a reading-view
  post-processor.
- **Refresh.** On metadataCache `changed` / `resolved`. Elapsed time comes from
  `subscribeMinuteTick`.
- **Labels by state:**

  | State         | Chip                                  |
  | ------------- | ------------------------------------- |
  | `running`     | `● 12m` (elapsed since `state_since`) |
  | `review`      | `✓ review · <n>`                      |
  | `review_thin` | `✓ review · no evidence`, in amber    |
  | `declined`    | `⊘ declined`                          |
  | `failed`      | `✕ failed`                            |
  | `unknown`     | `? unknown`                           |

  `claimed` / `queued` / `held` / `needs_you` render as `◌ <word>` or `? asks you`. They
  are reserved for epic 2.

- **Closed tasks.** No chip once the owning task line is closed (`[x]`/`[-]`); the link
  fades with its owner.
- **Untruthful data.** Show a neutral chip when the frontmatter is missing or stale.
  Never show a wrong one.

### Glyph

The `🤖 ` alias prefix hides at rest behind a monochrome stroke glyph and reappears when
the caret is on the line. This is new inline-on-task-line code, because the anatomy
marks hide emoji only on child bullets. Define the glyph as a CSS mask custom property,
in the same family as `--bob-anatomy-glyph-*`.

### Accessibility and controls

- Identity by shape, never color.
- State words are always present.
- Honor `prefers-reduced-motion` and `forced-colors`.
- Add a toggle command and a body CSS gate class, as mail-link-marks has.

### Tests

`node:test` with stubbed CodeMirror covers: the tokenizer, frontmatter → facts, the
label for every state, closed-owner suppression, and elapsed formatting.

### Docs

A section in the plugin docs, then deploy with `bob plugins sync` on Bryan's next sync.
The worker does not deploy to the live vault.

## Phase `rollout`: Install, document, and smoke-test the loop (chezmoi + dev)

**Repos:** chezmoi (linked) and dev (this repo).

### Install

Install `bob-sase` on athena, apollo, and the Mac through the same chezmoi or `sase`
install path that installs the other SASE plugins. For example, the `--with` list used
by `aceii` / sase's `install-dev` recipe. Find the path that actually installs
`sase-research-artifacts` and follow it.

Put personal config in chezmoi `home/dot_config/sase/sase.yml`:

- the `bob_sase.public_ok` seed;
- any `routes` overrides.

If projects are registered through a config file, register `bob-sase` as a SASE project
so later epics can run `+bob-sase` agents. Otherwise list the `sase project add` command
for Bryan.

### Dev README

Update the "How this relates to `~/bob/dev.md`" loop description in `README.md`: binding
a launch to its Bob task is now `#bob(<note>:<block-id>)`, and the outcome renders
through the agent link. Keep the rest of the page intact.

### Smoke test (fixture vault only)

Use a fixture vault via `BOB_DIR`:

1. Five tagged fixture tasks give a correct `sase bob scan --dry-run` classification:
   one routed, one with no route, one Gmail-derived, one Blocked, and one `#agent_plan`.
2. Run the macro's pre-step and post-steps directly with a stub `SASE_AGENT_NAME`, and
   with a canned response for both a valid and a missing return block. The run must
   produce:
   - the plugins-off task line from this plan;
   - a Work Log entry;
   - an agent note moving `running` → `review` / `review_thin`;
   - a byte-identical replay.

### Pilot checklist

End with a short checklist for Bryan in the phase bead's closing note. Do not attempt
these here, because they write the live vault:

- after the bob-cli train ships, `bob plugins sync`;
- bind one TUI `work` launch with `#bob(...)`;
- bind one research swarm;
- confirm each shows one named chip after one vault sync, and that plugins-off Markdown
  reads cleanly.

## Follow-up epics (not in this plan)

Each epic below is planned separately after this one lands.

**Epic 2, the dispatch loop.**

- `#agent` → a bridge routine on athena, pinned by `agents.writer` (copying
  `gmail.writer`'s `check_writer`), declared under `axe.routines` through `sase_config`.
- A settle rule (two ticks ≥60 s apart).
- A draft `task(bob)` bead keyed `bob:req:<digest12>`.
- The bind is reused as the guarded claim: `--expect` plus tag consumption.
- Approve through `submit_task_launch_for_project`, behind bridge-side caps (12/day,
  burst breaker 5/tick, backpressure 8).
- `refresh` and harvest as a routine.
- The `bob` task type: `agent_creatable: false`, `triage.min_plus_ones: 0`, and a
  `body_template` carrying the return-block contract.
- Managed `⚠️ AGENT:` refusal rows (copying `GMAIL ROUTE`).
- Claimed-digest dedupe, and withdraw/settle-first handling.

**Epic 3, enforcement and generic launch.**

- sase-core `launch: auto` plus approval provenance, with triage-tick admission
  predicates: kill switch, dependencies closed (verified missing today), and daily cap.
- The `return` field role and `close.require_evidence`.
- `review` gated on host completion.
- The Agent Card: new UI on Command Mode's bob-only rules.
- Redo generations linked `derives-from`, and review backpressure.

**Epic 4, Bryan's real mix.**

- `#agent_plan`: first verify that the epic's land closes the parent bead.
- `#agent_research`, flowing into the existing research-highlights/`#ref` flow.
- The Delegate stage and the Agents dash section.
- Personal areas behind private stores.

**Epic 5, delight.**

- Answer gates from the card via the gateway.
- Status-bar counts.
- Goal binding once goals bind at spawn.
