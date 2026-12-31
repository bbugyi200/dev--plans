---
tier: epic
title: "Bead followers: every agent in a swarm hears you, one agent answers"
goal: "When Bryan edits a Bob task, every agent in its swarm that is still working reads
  the edit, one owner still returns the task, and both `sase bead` and the Obsidian
  agent page show what each agent did.

  "
research:
  - ref: research:202612/bead_followers/bead_followers__final.md
    why:
      Sets who follows, tracking from launch, the owner-only "read", people-only
      reminders, contributions, and the ten checks
decisions:
  agent_notes:
    ask: Should notes from other agents reach followers too?
    default: false
    why: Researchers stay independent, and one note would interrupt up to seven agents
    answer: false
  follow_command:
    ask: Add a `sase bead follow` command, so an agent can join a bead by itself?
    default: false
    why: Launch covers every swarm, and no current case needs a second way in
    answer: false
  follower_term:
    ask: Add "bead follower" to the sase project's glossary memory?
    default: true
    why:
      'The task asks for it: "add an excellent new bead follower glossary memory strand"'
    answer: true
phases:
  - id: launch
    title: Count changes from launch, not from the first turn (sase)
    depends_on: []
    size: small
    description:
      "launch: start each agent's change record at the bead text its prompt was built
      from, so an edit made while it waits is reported."
  - id: roles
    title: Tell the owner apart from other readers (sase-core, sase)
    depends_on: []
    size: medium
    description:
      "roles: give each change record an owner or follower role, and make the existing
      read check answer for the owner only."
  - id: follow
    title: Make swarm members follow their bead (sase)
    depends_on:
      - launch
      - roles
    size: medium
    description:
      "follow: record follows at launch, send people's changes to followers, and never
      fail a follower over a missed one. Adds the glossary strand."
  - id: show
    title: Show followers in sase bead (sase)
    depends_on:
      - follow
    size: medium
    description:
      "show: the FOLLOWERS section and followers[] JSON, with results hidden from agents
      that must stay independent."
  - id: tidy
    title: Shorten what sase bead prints about readers (sase)
    depends_on:
      - show
    size: small
    description:
      "tidy: one line per note instead of one per agent, one reply sentence per edit,
      and no swarm members in REFERENCED BY."
  - id: event
    title: Teach every reader about contributions (sase-core, sase)
    depends_on: []
    size: medium
    description:
      "event: add the contribution event and read it everywhere, without writing any
      yet."
  - id: contribute
    title: Save each follower's contribution (sase)
    depends_on:
      - event
      - show
    size: medium
    description:
      "contribute: collect outcome, commits, diffs and reports when a follower ends, add
      sase bead contribute, and keep writing behind a flag."
  - id: page
    title: Add the Contributions callout to agent pages (bob-cli)
    depends_on: []
    size: medium
    description:
      "page: a folded callout below Evidence, an agent count, and an input for both that
      an older bob ignores safely."
  - id: bridge
    title: Copy contributions to Obsidian (sase-bob)
    depends_on:
      - contribute
      - page
    size: medium
    description:
      "bridge: send contributions with the return and once more when the last member
      ends, with links that still work after a report moves."
  - id: card
    title: Show the number of agents on the Agent Card (bob-plugins)
    depends_on:
      - page
    size: xsmall
    description: "card: add a count such as 7 agents to the card's host facts."
  - id: proof
    title: Prove it with a real swarm (sase-bob, sase)
    depends_on:
      - tidy
      - bridge
      - card
    size: medium
    description:
      "proof: end-to-end tests for the eleven cases, and fixes for small defects they
      find."
proposed_by: bbugyi200.athena.dev-4s.plan
proposed_with: claude/opus
parent_bead: dev-4s
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 23:09:50
status: wip
---

- **PROMPT:**
  [prompts/202612/bead_followers.md](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202612/bead_followers.md)

# Bead followers: every agent in a swarm hears you, one agent answers

Sponsor: `dev-4s`. Read it with `sase bead read dev-4s -r "<why>"`. The design comes
from `research:202612/bead_followers/bead_followers__final.md`, which the swarm's lead
wrote after launch. Bryan had not reviewed it when this plan was proposed.

## The idea

**A swarm has one owner and any number of followers.** A follower hears your edits and
leaves a contribution. The owner still returns the task.

Today neither is safe. Helpers are never told about an edit. The owner isn't either if
you edit before it starts: its prompt has the old text, but SASE marks the edit as
already known. In 32 swarms you edited mid-run twice, and both edits were hidden this
way.

You type nothing new. When SASE starts a swarm for a bead, every member except the owner
follows that bead.

## What you will see

`sase bead show` and `sase bead read` gain one section, next to the return:

```text
FOLLOWERS (6)   3 done · 1 working · 2 waiting
  ✓ cdx      gpt       6m   Order by creation date
                            research:202612/demo/demo__cdx.md
  ✓ cld      opus     13m   Equal dates need a rule
                            research:202612/demo/demo__cld.md
  ✓ gem      gemini    9m   (no summary) · 2 tries
                            research:202612/demo/demo__gem.md
  ● final    opus      4m   has not read note 2
  ○ image                   waits for final
  ○ linker                  waits for image
  Finished before note 2: cdx
```

The agent page in Obsidian gains one folded callout below Evidence:

```text
> [!abstract]- Contributions (6)
> **cdx** · gpt · 6m · Order by creation date
> - research:202612/demo/demo__cdx.md · [open](https://github.com/…)
>
> **gem** · gemini · 9m · no summary · 2 tries
```

The Agent Card says `7 agents`: six followers and the owner.

## Changes to the request

| You asked for                          | This plan does                                     | Why                                                                             |
| -------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------- |
| Several "co-assignees"                 | One owner, any number of followers                 | An assignee may return and close the task. Two would undo the one-owner rule.   |
| Followers return sub-evidence          | SASE collects it, and the agent may add a sentence | A failed agent never runs a closing step, and you most want to see that one.    |
| The same re-read requests as assignees | The same, for changes made by people               | Eight agents waking each other is noise and leaks findings between researchers. |
| Maybe follow more than one bead        | One for now, stored as a list                      | No current case needs two. A list can grow without a format change.             |
| _Not mentioned_                        | Tracking starts at launch, for the owner too       | Without it, agents that wait miss edits even as followers.                      |
| _Not mentioned_                        | The card's "read" means that the owner has read it | Otherwise a helper can turn it to "read" before the owner has started.          |

**Where this plan differs from the report, after checking the code:**

- **Tracking from launch needs no sase-core change.** The change ledger already keeps
  the earliest starting point it is given.
- **Nothing has to wait for the swarm-blocks epic.** The report put that epic first, for
  its list of members. Here launch writes a record for every member, so the list exists
  already. `wait.results`, which gathers most of a contribution, landed with
  `dev-4f.1.7`.
- **`bead_followers()` is a documented plugin API**, and sase-bob imports it. So it
  stays, answers for the owner only, and a new function covers everyone. The card is
  then right whichever repository you update first.

## Rules for every phase

- Open repos with `/sase_repo`: `sase`, `sase-bob`, `bob-cli`, `gh:sase-org/sase-core`
  and `gh:bobs-org/bob-plugins`. Read each repo's `AGENTS.md` first, with the command
  that the open prints. Never edit the Bob vault; read-only `bob query` is fine.
- Run each repo's own check, through `sase tool run check` where it has one. Never run
  `just check-full` or a global install (`decisions:guarded-recipes`,
  `decisions:check-full-is-explicit`, `decisions:global-install-is-human-only`).
- Shared rules and stored formats live in sase-core, with no Python copy
  (`decisions:rust-core-required`). After a core change, move sase's pin with
  `just ratchet-core-revision` before calling the new binding.
- This epic extends `decisions:live-bead-not-snapshot` to followers. Its limits still
  hold: a late change never fails a run, reading clears a refusal, and a tracking
  problem never holds an agent back.
- **`dev-4f.1` is changing the same code right now.** `.8` changes how swarms launch,
  `.9` adds the owner check on returns, and `.12` changes sase-bob's tracking. Read
  those beads and fetch before you start. Reuse what has landed, and never add a second
  owner rule.
- `#research_swarm` and its recipes stay unchanged, with and without a planner.
- A bead without followers prints exactly what it prints today.
- In sase, update the Reference page of each behavior you change (`docs_writing.md`).
- Record out-of-scope finds as `PROPOSED FOLLOW-UP:` notes on your phase bead.
- `dev-3o` lists five sase-bob e2e cases that already fail. Don't chase them.

## Phase launch

Repository: sase, `bead/cli_work_task.py` and `bead/changes/session.py`.

`start_change_session` records the bead's events when the agent starts. An edit made
between launch and that moment counts as known, although the prompt has the old text.

- In `launch_task_bead_work`, read the bead's event IDs **before** the text that goes
  into the prompt. In this order, an edit in between costs one extra read. In the other
  order it is lost.
- When the launch has succeeded, write those IDs as the starting point of every launched
  agent that tracks the bead, stamped with the time you read them. The earliest stamp
  wins, so an agent that started first does no harm. `update_session_record` needs an
  optional time for this.
- A failed launch writes nothing. If this step fails, log it: the agent then starts
  tracking on its first turn, as today.

This covers the owner of a swarm and a single-agent task. `follow` adds the other
members. Phase and land agents of an epic read their bead when they start, so leave them
alone.

Test an edit before a waiting owner starts, an edit between the two reads, a relaunch
under the same name, and a failed launch.

## Phase roles

Repositories: sase-core (`bead/change_ledger`), then sase (`bead/changes/followers.py`).

- Add an optional `role` to the session record and its update: `owner` or `follower`. A
  record without one is an owner. When both were written, `owner` wins, so a follower
  that takes the bead over is counted correctly in any order.
- Add `bead_readers(bead_id)`, which returns every tracked agent with its role. Each
  `AgentDelivery` carries the role too.
- `bead_followers(bead_id)` now answers for the owner only. Say in its docstring that it
  remains for older plugins, and move SASE's own callers to the new function.
- Update `docs/contribute/integration-apis.md`.

Test the merge in both orders, a record without a role, and both wrong card states: an
idle helper must not hold back "read", and helpers that have read must not cause it.

## Phase follow

Repository: sase.

**Who follows.** Put a `follows` list next to the launch-bead fields in
`agent/launch_bead.py`. Later turns, retries, restarts and recoveries already carry
those fields, so they carry this one too. `research_task_work_segment_env` sets it to
the task's bead for every member except the owner. If `dev-4f.1.8` launches undeclared
swarms another way, set it there as well.

- Don't infer it from "launched for this bead but not assigned to it". Coder turns match
  that, and they are the owner.
- An agent tracks its assigned bead, or else the first bead it follows. Add one shared
  resolver for that, and keep `resolve_assigned_bead_id` as it is: commits, closes and
  returns depend on it.
- Following grants nothing. A follower can't return, answer, keep or close the bead.

**What a follower gets.** The owner's reminders, its refusal to finish with a change
unread, and its one extra turn. Launch writes the follower's starting point and role.

- Only changes by people count, including those that sase-bob carries in. sase-core has
  the switch (`other_agents`). Three places in sase decide what is unread without it,
  and need the same filter: `main/bead_change_reminder.py`,
  `llm_provider/_claude_bead_change_hook.py` and the signal reads in `bead/changes`. The
  first two may use only the standard library.
- **A follower never fails over a missed change**, even with
  `bead.changes.enforcement: enforce`. Log it as `observe` does. A failed member would
  stop the whole swarm.
- Notices say `the bead you follow`. `sase bead note -i` still interrupts only the
  owner's monitor.

> [!decision] agent_notes Followers also hear about other agents' changes, as owners do.
> Leave the filter out, and say in the docs that a researcher can then see another's
> notes.

> [!decision] follow_command Add `sase bead follow <id>`. It adds the bead to the
> calling run's `follows` and starts tracking from now. Refuse a person, a run that
> already tracks a bead, and a closed bead. Follow `cli_rules.md`.

> [!decision] follower_term Add this strand to the sase repo's glossary through
> `/sase_memory_write`, then run `sase memory init` there:
>
> **Bead Follower** (alias: follower). An agent that is told when people change a bead,
> without being assigned to it. When a swarm is launched for a bead, every member except
> its owner follows that bead, starting at launch.
>
> A follower can leave one _contribution_: a sentence, plus the commits, diffs and
> reports that SASE collects when it finishes. Following gives no right to return,
> answer, keep or close the bead. A bead has one owner and any number of followers. The
> phase workers of an epic do not follow the task that the epic came from.
>
> Link `agent-clan`, `macro-swarm` and `sase-agent-session`, and the `swarm` strand if
> it exists. If `agent_notes` is on, the first sentence says "when a bead changes"
> instead.
>
> This yes covers that one new strand and the files that `sase memory init` generates. A
> decision here can't name another project's notes, so the commit may still print a
> `memory_change_uncovered` warning. That is expected.

> [!decision] follower_term = no Change no memory.

Test each reminder path, a cancel, a follower that takes over the bead, a coder turn,
and a follower that ignores a change under both enforcement values.

## Phase show

Repository: sase. Add the view in `sase.bead.followers` as
`load_followers(issue, viewer)`, so the CLI, the JSON and sase-bob all use the same
facts.

**Where the facts come from.** The list of members comes from the change records. State,
model and time come from the run records, through the code behind
`bead/changes/outlook.py`. Commits, diffs and reports come from the code behind
`wait.results` (`axe/run_agent_wait_results.py`). `contribute` later adds the saved
contribution, which wins over the run record.

**Layout.** As under "What you will see", in launch order, below RETURN.

- Names are short inside the swarm's own bead. JSON has the full names.
- Show four refs per agent, then `+N more`.
- `has not read note 2` appears only on an agent that still can. The last line names
  those that finished first.
- A retried agent is one row with `2 tries`. A failed one shows `✗` and its reason.

**JSON.** `followers[]` has `name`, `state`, `model`, `started_at`, `finished_at`,
`outcome`, `tries`, `waits_for`, `summary`, `refs`, `more_refs`, `unread`,
`finished_before` and `results_hidden`.

**Independence.** While a follower works, it sees every member's name and state, but
only the results of agents it waits for, directly or not. Other rows say
`(hidden while you work)`, and JSON sets `results_hidden`. The owner, later agents and
people see everything. This keeps honest researchers apart. It isn't a security
boundary, so don't document it as one.

A follower's own `read` opens with `You follow demo-7. demo-7.plan returns it.`

`sase bead list` stays as it is. Snapshot a running swarm, a finished one, a failed
member, a missed note, and the view of a working researcher.

## Phase tidy

Repository: sase.

| Today                                               | After                                                                                |
| --------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Each note lists every tracked agent on its own line | The owner's step, then `Read by 2 of 6 followers · 1 finished before it`             |
| Adding a note prints a sentence per agent           | `1 agent will see this now, 3 when they start.` One or two agents keep the full text |
| REFERENCED BY lists the members' own reads          | Reads by the owner and its followers are left out, and the heading says how many     |

The TUI's bead detail uses the same delivery code, so check it and update its snapshots.

Rewrite `docs/reference/work-units/bead-changes.md` around owners and followers: who
follows, what each hears, the shorter steps and the independence rule. Link the
published report once as design background, with its full GitHub URL
(`public_research_links.md` in the `dev` project has the rules).

A finished eight-agent bead must not print more lines than it does today. Test that with
a recorded example.

## Phase event

Repositories: sase-core, then sase. Use `ReturnRecorded` as the pattern.

Add a `contribution_recorded` event and a `contributions` list on the issue:

| Field                                         | Content                                                                |
| --------------------------------------------- | ---------------------------------------------------------------------- |
| `agent`                                       | The session's full name. A later event for it replaces the earlier one |
| `outcome`                                     | `done`, `failed` or `stopped`                                          |
| `summary`                                     | Optional, one line of at most 160 characters                           |
| `model`, `started_at`, `finished_at`, `tries` | Run facts                                                              |
| `refs`, `more_refs`                           | Up to 12 refs, checked like a return's, and how many were left out     |
| `unread`                                      | IDs of the changes it was told about and never read                    |

- It is allowed on a closed bead. It never changes the status, the return, the
  resolution or `updated_at`, and it is never a change that an agent has to read.
- Read it in the projection, the read model, history, search, the touch index, the bead
  pages and sase's Python model.
- **Write none yet.** An older core refuses a store with an event it doesn't know, so
  every machine has to be able to read this one first.

Test replacement, two machines adding different agents, a closed bead, and an upgrade of
an existing read model.

## Phase contribute

Repository: sase.

**Automatic.** When a follower's last turn ends, the host saves its contribution, also
when it failed or was stopped. A turn that hands off to a monitor or a gate saves
nothing.

- An agent that died can't save its own. The owner's first turn and any relaunch of the
  bead save those that are missing. Saving twice changes nothing.
- Use the registered label for a report, and the same forms as return evidence for
  commits and diffs.
- A failed save is logged and never fails the run.
- `sase bead show` uses the saved contribution first, so it also works on another
  machine and after run records are gone.

**One sentence from the agent:**

```text
$ sase bead contribute demo-7 -s 'Order by creation date'
Saved. It goes on demo-7 when you finish. demo-7.plan returns the task.
```

- Keep the sentence in the run's own records until the run ends. A second call replaces
  it.
- The owner is told to use `sase bead return`. Anyone else who doesn't follow the bead
  is refused.
- No prompt changes. The follower learns of the command from the first lines of its
  `read` and from the context that `/sase_final` prints. Leaving it out is not an error.

**The flag.** Create a `beta` flag, `bead_contributions`, with `sase flag new`. While it
is off, SASE writes no event, and the section still shows everything that the run
records hold, including the sentence. "Finishing" says when it goes.

Test both flag states, a member that finishes after the bead closed, a retry, a killed
member, and four members that end in the same second.

## Phase page

Repository: bob-cli, `native/agents/note.rs` and `docs/agents.md`.

- `bob agents update --contributions-json @FILE` takes one entry per agent: name, model,
  outcome, duration, tries, summary, refs as `{text, link}`, and how many refs were left
  out. An empty list clears the callout. Without the option, the stored lines stay byte
  for byte.
- Render the callout as under "What you will see", between Evidence and the change
  request. Every line starts with `>`. An older `bob` skips such lines, but counts
  dashed ones as evidence.
- Agent text goes through the same inert boundary as a summary, and links through
  `agents.evidence_link_hosts`.
- Add a sparse `agent_count` to the frontmatter, and both facts to
  `bob agents show -f json` within its current schema version.
- `evidence` counts only what the return has.

Test a round trip, a heartbeat write that leaves the callout alone, hostile text, and a
page with a callout read by the previous parser.

## Phase bridge

Repository: sase-bob.

- Read contributions through a capability-checked adapter in `sase_api.py`. With an
  older sase or `bob`, the page looks as it does today.
- Write them **with the return**, and **once more when the last member ends**, only if
  something changed. Every write is a vault commit. A run that Bryan has logged is not
  written again.
- Move `note_reads_in_store` to `bead_readers` and count only the owner. Keep the old
  call for an older sase.
- **Links that moved.** The lead moves each researcher's report, so the registered label
  can point nowhere. Resolve it first. If that fails, look for the same file name in the
  final report's folder. If that fails too, show the text without a link.
- Apply the return's exposure checks to every ref and sentence.

Test a swarm that ends before and after the return, a moved report, a logged run, each
older version, and a private task.

## Phase card

Repository: bob-plugins, `plugins/bob-ledger-tools`. Read `agent_count` and show it with
the host facts, such as `7 agents`. Show nothing for one agent or a missing value.
Rebuild, test, then run `bob plugins sync`, never with `-F`.

## Phase proof

Repositories: sase-bob (`tests/e2e/`, starting from `real_sase_research.py` and
`real_sase_live.py`), and sase for what needs no Bob. Use source builds of every changed
repo, sandbox homes and stub providers, with the flag on. All eleven must pass:

1. An edit reaches four working researchers once each. Each reads it or is shown as
   having missed it.
2. An edit made after launch reaches an owner that starts later.
3. The card says "read" when the owner has read the edit, whatever the helpers do.
4. A helper that ignores an edit still succeeds, and the agents waiting for it start.
5. An agent's note wakes no follower. If `agent_notes` is on, it wakes each one once.
6. A contribution leaves the return, the status and every other agent alone, also after
   the bead closes.
7. A working researcher can't see another's result, in text or in JSON.
8. A research swarm whose linker returns the task still works, and so does a coder turn
   that closes its task.
9. An older `bob` never turns a contribution into evidence.
10. Showing a finished eight-agent bead takes no more lines than it did before this
    epic.
11. With the flag off, no contribution event is written.

If undeclared swarms can be launched by then (`dev-4f.1.13`), run cases 1 to 4 on a fork
with a land agent too. If not, say so in a note on that bead.

Fix small defects in the repo that owns them. Note larger ones on your phase bead.

## Finishing (land agent)

1. Check that every phase landed and that sase's core pin includes the `roles` and
   `event` commits.
2. **Remove the flag only if every machine that shares these bead stores has an
   installed sase that reads the new event.** Check each one, read-only. If one is
   behind or can't be reached, leave the flag off, say on its flag bead which check is
   missing, and say so in the return. Never update a machine yourself.
3. File one small task with `/sase_new_task`: delete `bead_followers()` once the
   released sase-bob no longer needs it.
4. Record the sponsor's return **before** closing this epic, with this plan's own
   reference. If the flag is still off, change the summary to say that contributions
   wait for the other machines:

   ```bash
   sase bead return dev-4s -o done \
     -s "Every agent in a task's swarm now hears your edits; followers and what they did show in sase bead and on the agent page" \
     -v "Update sase, sase-bob and bob, start a research swarm from a task, edit the task while it runs, then run sase bead show on its bead and open the agent page" \
     -e <this plan's plan: ref> \
     -e research:202612/bead_followers/bead_followers__final.md
   ```

## Settled without asking

- **A finished agent doesn't run again after a late edit.** The owner sees who worked
  from the old text and decides what that means.
- **Up to 12 refs are stored per follower and four are shown.** Twelve is a return's
  limit.
- **No stopgap line in the swarm prompts.** The first three phases do the same job, and
  don't depend on each agent obeying.
- **You can stop after `tidy`.** By then everyone hears you and you can see who did
  what, for as long as run records last. The later phases make that permanent and bring
  it to Obsidian.
