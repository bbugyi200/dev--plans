---
tier: epic
title: Urgency levels and profiles, with %u
goal: "Typing %u:2 says how soon a piece of work should start, a profile such as
  Sleeping loosens every level's limit while Bryan is away, and agents that already wait
  follow a profile change within seconds.

  "
research:
  - ref: research:202701/urgency_profiles/urgency_profiles__final.md
    why:
      Sets the saved-level rule, the keep_free and free_up config, who each level
      covers, the chip and picker design, and the nine risks to fix
decisions:
  level_form:
    ask: How should the config say how much each level may use?
    choices:
      keep_free:
        Units to keep free. One number per profile, and it follows the machine's limit
      typed_units: The limits you wrote, such as 28, per level, profile and machine
    default: keep_free
    why: It gives all 24 numbers you wrote and still works when you turn a machine down.
    answer: keep_free
  inactive_to_midnight:
    ask: Should Inactive run until midnight instead of 11 PM?
    default: true
    why: With 11 PM, the last hour before bed goes back to Active, the tightest profile.
    answer: true
  choice_ends:
    ask: Should a profile you pick by hand end at the next scheduled change?
    default: true
    why: You can't leave Sleeping on by accident, and you can still pin a choice.
    answer: true
  sleeping_frees:
    ask: How many units should Sleeping free from the first night?
    choices:
      eight:
        8 units, as you wrote. athena runs up to 8 four-unit workers at night, not 6
      four: 4 units, the same as Inactive, until one busy night is measured
    default: eight
    why: These are your numbers, and the first busy night gets measured.
    answer: eight
phases:
  - id: core
    title: The rules in sase-core
    depends_on: []
    size: medium
    description:
      "core: parse %u, pick the profile for a moment, work out a level's limit, judge
      all waiting agents from one table, and preview a profile."
  - id: levels
    title: A level works for one agent
    depends_on:
      - core
    size: medium
    description:
      "levels: add the urgency config, accept %u in prompts, save the level, and use it
      in the queue check."
  - id: cli
    title: The sase urgency command and the %u menu
    depends_on:
      - levels
    size: small
    description:
      "cli: add sase urgency list, set and auto, and show each level's description when
      completing %u."
  - id: travel
    title: The level follows the work
    depends_on:
      - levels
    size: medium
    description:
      "travel: carry the level through sessions, swarms, restarts, epics and the
      approval panel, and add -u to sase bead work."
  - id: jobs
    title: Jobs and researchers
    depends_on:
      - levels
    size: small
    description:
      "jobs: give job_level to agents that a job proposes and to reviewed standing runs,
      and give the research macros the researcher role."
  - id: rows
    title: Show and edit an agent's level
    depends_on:
      - levels
    size: medium
    description:
      "rows: show the level on agent rows and in the Queue field, on other machines'
      rows too, and edit it in the wait editor."
  - id: picker
    title: The profile chip and picker
    depends_on:
      - cli
    size: medium
    description:
      "picker: show the profile beside the capacity chip and add the picker with its
      preview, opened with the ,p keys."
  - id: rollout
    title: Turn it on for all three machines
    depends_on:
      - cli
      - travel
      - jobs
      - rows
      - picker
    size: small
    description:
      "rollout: check that every machine has the new SASE, then configure levels and
      profiles in chezmoi and remove the settings that would override them."
proposed_by: bbugyi200.athena.dev-66.plan
proposed_with: claude/opus
parent_bead: dev-66
decided_by: reviewer
decided_via: tui
create_time: 2027-01-01 14:21:03
status: wip
---

- **PROMPT:**
  [prompts/202701/urgency_profiles.md](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202701/urgency_profiles.md)

# Plan: Urgency levels and profiles, with `%u`

Sponsoring bead: `dev-66`. This builds the solution recommended in
`research:202701/urgency_profiles/urgency_profiles__final.md`. Its figures show the UI.

## Before you approve

**Set the approval panel's Wait to `bead=sase-2a0.1`.** That epic (`%queue(role=...)`)
edits the same code. Its phases are closed, but when I looked, the commit that adds
`sase bead work -q` was not on master yet and its land agent was still waiting.

**The two glossary terms need one more yes from you.** They belong to sase's memory, and
a plan in `dev` can only authorize memory edits in `dev`. So the land agent files a
`memory` task in the `sase` project with the exact text, and you start it. Drafts are
under "Landing".

## What changes for you

| You do                            | You get                                                                      |
| --------------------------------- | ---------------------------------------------------------------------------- |
| Nothing                           | Coders, epic phases and landers run at U3                                    |
| `%u:2 #plan`                      | The planner starts as today. Its coder or its whole epic runs at U2.         |
| `%u:0 #plan`                      | The planner goes first too                                                   |
| `%u:4 fix the typo`               | U4, even though this agent has no role                                       |
| `%q:10 %u:2`                      | Your limit of 10, with U2's priority                                         |
| `%u:2 %u:4`, or `%u:9`            | Refused. An unknown level lists your levels with their descriptions.         |
| `sase urgency set sleeping`, `,p` | A new profile. Waiting agents that now fit start within about 2 seconds      |
| Nothing, at 5 PM                  | Inactive takes over by itself. Waiting agents follow within about 20 seconds |

Running agents are never stopped. Without an `urgency:` block in your config, nothing
changes, so this needs no feature flag.

### Changes to your requirements

These come from the report.

1. **You configure the units to keep free, not the limit** (decision `level_form`).
   athena's 32 minus 8 gives your 24 for U3.
2. **A level that a profile doesn't mention keeps its own setting.** Copying "the level
   described above it" would give U1 to U3 the `1.5x` of U0 while you sleep.
3. **U0 can still queue.** It may fill `1.5x` of the machine. `%hold`, `%wait` and that
   ceiling still apply.
4. **No second `%queue`.** U0 says `applies_to: everyone`, which covers the planner.
5. **A typed `%u` also covers an agent with no role.** Otherwise it would silently do
   nothing there.
6. **U5 covers every agent a job starts,** not only workers. All four `toobig_split`
   agents on January 1 had no role.
7. **Inactive runs until midnight** (decision `inactive_to_midnight`).
8. **A profile you pick ends at the next scheduled change** (decision `choice_ends`).
9. **Your `q0`–`q4` snippets become `u0`–`u5`.** The old ones would override the levels.

### Where the code adds to the report

- An older SASE refuses an unknown top-level config key. So every machine must be
  updated before the config lands, not just soon after.
- Only `id` and `machine_name` are ignored in a project's config today. `urgency` must
  be added there, or any project could redefine your levels.
- A planner that borrows `worker` while it runs is checked against the machine's limit
  in a separate place (`decide_claim_growth`). U0 has to reach that check too.

## Rules every phase follows

**Save the level, never the number.** An agent's record says "U2" and who set it. The
limit and priority are looked up at each queue check. Save nothing for a default.

**Work out a level's limit like this:**

- `keep_free`: the machine's limit minus `keep_free`, plus the profile's `free_up`.
  Never above the machine's limit, and never below the agent's own weight.
- `capacity` (U0's `1.5x`): like a typed limit. It may pass the machine's limit, and a
  profile doesn't change it.
- A level sets capacity and priority, never weight. A profile never changes priorities.

**Who a level covers:**

| Turn                                                 | No `%u`                 | `%u:2`        | `%u:0` |
| ---------------------------------------------------- | ----------------------- | ------------- | ------ |
| Worker (coder, epic phase, lander)                   | U3                      | U2            | U0     |
| No role                                              | Machine limit, as today | U2            | U0     |
| Any turn of a session that a job started             | U5                      | U2            | U0     |
| Planner or researcher, also while borrowing `worker` | Machine limit, as today | Machine limit | U0     |

**Look up capacity and priority separately. The first match wins:**

1. an edit of the queued agent, or the approval panel
2. a plain `%queue` in the turn's own prompt
3. a `%queue(..., role=...)` line
4. **the urgency level, through the current profile**
5. `roles:` in config, then the default

An agent that holds others with `%hold` gets priority 5 today. Only a _typed_ level
replaces that.

**Other rules:**

- Open `sase` with `sase repo open sase` and the core with
  `sase repo open gh:sase-org/sase-core`. Run the memory command that each one prints
  first. Declare every repository you changed in the same turn. The host moves
  `sase-core-revision.txt`.
- Shared rules go in `sase-core` (`decisions:rust-core-required`).
- **Extend the code that carries role lines. Don't write a second path.** Start from
  `rg -l "queue_roles|queue_role_lines"` in both repositories.
- Read `docs_writing.md` first. Each phase documents what it adds: `runner-slots.md` for
  the queue rules, `directive-launch.md` for `%u`.
- Finish with `sase tool run check` in each changed repository
  (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).

## Phase `core`

**Check first** that `sase-2a0.1` is closed and `sase bead work -h` on master shows
`-q`. If not, wait with `/sase_monitor`. Everything here is in `sase-core`.

1. **Parse `%urgency` / `%u`.** It takes one whole number, as `%u:2` or `%u(2)`. The
   same level twice is fine, because macros nest. Two different levels are an error, and
   so is a level on a `%proc`. Carry it on the launch record in `agent_launch`.
2. **Read the `urgency` block** into a table and return every problem found: a missing
   description, hours that overlap, an unknown name in a `default_*` or `job_level`
   field.
3. **Pick the profile for a moment.** A valid manual choice wins, then the schedule,
   then `default_profile`. Hours are wall-clock times in the configured `timezone`,
   include their start and not their end, and may cross midnight. Also return when the
   profile ends.
4. **Keep the manual choice** in its own file. Copy `runner_limit_override.rs`. A choice
   that names a profile which no longer exists is ignored with a warning.
5. **Add step 4 of the lookup** to `runner_capacity/role_weight.rs`, with its own
   source.
6. **Judge every waiter from one table** (`runner_capacity/waiters.rs`). Today each
   waiter is judged by a limit it saved up to 20 seconds ago, so after a change the
   wrong agent can start first. Each waiting record now names its level and which values
   came from it. The request carries the current table, and one check works out all
   limits and priorities from it. Records without a level behave as today.
7. **Use the level in `decide_claim_growth`** when it covers the turn.
8. **Preview a profile.** Given the same request and another profile, start waiting
   agents one at a time, each taking its room, and return who starts and who still
   waits, and why.

> [!decision] level_form = keep_free A level has `keep_free` or `capacity`. A profile
> has `free_up`.

> [!decision] level_form = typed_units A level has only `capacity`, in units or as a
> share. A profile has an optional `levels:` map with other capacities, and no
> `free_up`. Each machine's file holds its own numbers. A limit in units is capped at
> the machine's limit, and U0's `1.5x` is not.

**Tests that block release**

1. The config in phase `rollout` gives these limits. With `keep_free`, athena turned
   down to 16 gives 12, 8, 4 and 4 for U2 to U5 in Active, for a worker that weighs 4.

   | Profile  | athena U2 / U3 / U4 / U5 | apollo U2 / U3 / U4 / U5 |
   | -------- | ------------------------ | ------------------------ |
   | Active   | 28 / 24 / 20 / 16        | 20 / 16 / 12 / 8         |
   | Inactive | 32 / 28 / 24 / 20        | 20 / 20 / 16 / 12        |
   | Sleeping | 32 / 32 / 28 / 24        | 20 / 20 / 20 / 16        |

   U1 is always the machine's limit. U0 is 48 on athena and 30 on apollo.

2. The profile is right just before and after 5 PM, midnight and 6 AM, and on both days
   the clocks change.
3. After a change, two waiters start in priority order, whichever checks first.

## Phase `levels`

1. **Config.** Add `urgency` to `sase.schema.json`, with `description` required on every
   level and profile. Level keys are `u0`, `u1` and so on, because a bare number as a
   YAML key crashes the schema check. A profile may set an `icon`. Ignore the block in a
   project's config with a warning, next to `_without_owner_identity` in
   `config/loading.py`. Ship no default levels.
2. **Launch.** Accept `%u` and check the level against this machine's table. A
   `%dispatch` launch is checked on the machine it goes to. With no levels configured,
   say so and name the config key.
3. **Save it** in `agent_meta.json` as the level and its source (`typed` or `job`).
4. **Queue check.** Use the lookup in `_try_claim_runner_slot`, for first turns and
   in-process coders alike. `waiting.json` gets the level, which values came from it,
   and the last limit. Every screen and count that reads a waiter's limit must get the
   looked-up one, including the queue lanes and the capacity record.
5. **Wake waiters.** Changing the profile calls `notify_runner_slot_state_changed`. The
   clock needs nothing new, because waiters already check at least every 20 seconds.
6. **If the block is broken,** a waiting agent keeps the last limit it saved. A new
   agent runs as if there were no levels, still under the machine's limit. A launch with
   a typed `%u` is refused with the problem.

**Tests that block release**

1. A U3 worker that doesn't fit under Inactive starts within seconds of switching to
   Sleeping. One that still doesn't fit stays queued.
2. 5 PM takes effect with the scheduler stopped.
3. Every row of the two tables under "Rules every phase follows".
4. Breaking the config while an agent waits does not free it.

## Phase `cli`

Read `cli_rules.md` first. Copy the style of `sase role`.

| Command                     | Effect                                                                                                                |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `sase urgency list`         | The default. Levels and profiles with descriptions, this machine's numbers, and when the profile ends. `-j` for JSON. |
| `sase urgency set sleeping` | Use a profile. `-u 2am` sets when it ends, and `-p` pins it.                                                          |
| `sase urgency auto`         | Follow the schedule again                                                                                             |

- `list` also shows each config problem, and how many agents still use a saved limit.
- `set` prints the new limits, when the choice ends, and the agents that start now.
- **Refuse `set` and `auto` inside an agent,** so no agent loosens the queue for itself.

> [!decision] choice_ends `set` ends at the next moment the schedule picks another
> profile. With no schedule it stays until changed.

> [!decision] choice_ends = no `set` stays until `sase urgency auto`. There is no `-p`,
> and `-u` still works. The picker drops its pin key too.

**The `%u` menu.** Each row leads with the description, then marks the default and the
job level, then shows the current numbers:
`2  Next up, ahead of normal work.  32 units · p8`. Add the rows to the core's
completion with a list from the host, as `%tab` and `%dispatch` do. The TUI and the
language server then share them, so Neovim, Obsidian and Mac Capture need no change.
Confirm that in the language server's tests.

## Phase `travel`

One `%u` covers the whole job. Test each path with a level and a role line together.

- **Sessions:** coders, questions, monitors, gates, handoffs and runners that restart
  themselves.
- **Swarms:** a level before a swarm reaches every member, in `macro_swarm.py` and for
  Bob tasks in `work_sase_swarm.py`.
- **Restarts, retries, edited relaunches and hijacks.** A level already in the new
  prompt wins.
- **Epics:** write the level into every phase and lander prompt. Nested epics get it the
  same way.
- **`sase bead work -u/--urgency 2`,** for epics, tasks and tales. Check it before any
  bead is reserved. Put it in the summary, in `--json`, and in the saved and printed
  resume commands. Automatic recovery keeps it.
- **Approval panel:** an Urgency field above Capacity, such as
  `U3 · Normal work · 24 units (default)`. It starts at the planner's level. The
  Capacity row shows what the level gives until you type a limit.

A level that travels as prompt text counts as typed. The level on a job's session stays
`job` while it travels in saved records.

**Tests that block release**

1. `%u:2 #research_swarm(plan=true)` reaches the planner's coder and the lander of a
   nested epic.
2. The level survives a restart, a retry, a hijack and an epic recovery.

## Phase `jobs`

- **Agents that a job proposes get `job_level`.** Set it where the proposal becomes a
  launch (`chop_proposal_models.py`, `chop_proposal_launch*.py`), with the source `job`.
  A level in the proposal's own prompt wins. Don't use an environment variable: Bob
  tasks are also started by a job, and they would inherit it.
- **Standing runs that you review.** `_recipe` in `axe/standing_reviewed.py` drops the
  job's queue limit today. Write `%u:<job_level>` into the recipe unless it has a level.
  `sase-bob` needs no change.
- **Researchers.** Every research agent but the planner has no role, so
  `%u:4 #research_swarm` would slow them all down. Add `%role:researcher` to each of
  them in `sase-research-artifacts` (open `gh:sase-org/sase-research-artifacts`), in the
  swarm and in the macros that start one researcher. Leave the swarm's planner alone.

**Tests that block release**

1. A `toobig_split` agent is U5, with and without a role. So is its later coder.
2. A Bob task without `%u` is U3 when it runs a worker, although a job dispatched it.
3. `%u:4 #research_swarm(plan=true)` leaves the researchers at the machine's limit.

## Phase `rows`

Read `ace.md`, `tui.md` and `tui_perf.md` first. Rows need no new file reads: put the
level on the scan records and the fleet rows, as `queue_roles` is.

| Place             | What it shows                                                                   |
| ----------------- | ------------------------------------------------------------------------------- |
| Agent row         | `U2` in place of `c28*`, for queued agents and for any level that was typed     |
| `Queue:` field    | `own limit 28 = U2 · Active`. A planner adds `worker turns: U2`.                |
| Wait editor (`w`) | A level field with descriptions. Picking one clears a typed limit and priority. |
| Other machines    | The level and limit that machine sends                                          |

- A level picked in the wait editor is saved on the agent, so its later turns follow it.
- An agent without a level looks exactly as it does today, and its snapshots must not
  change.
- Update the help popup and `agent-row-glyphs.md`. Add no notification.

**Tests:** PNG snapshots for a queued U2 worker, a planner with a level, the wait
editor, and a narrow terminal.

## Phase `picker`

Same notes as phase `rows`. The layout is the report's third figure. In the `dev`
project's research sidecar (`sase repo open research`), it is
`202701/urgency_profiles/urgency_profiles__final-mock.png`.

**The chip.** It is silent on a normal day.

```text
⌂athena cap 16/32                            default profile, on schedule
⌂athena cap 28/32 · ◐ Inactive               another profile, on schedule
⌂athena cap 28/32 · ☾ Sleeping until 12 AM   your choice, in gold, even if it is Active
```

A pinned choice says `pinned`. In the compact chip, keep the icon and drop the words. A
broken config shows a warning mark that the tooltip explains.

**The picker.** `,p` opens it. So does clicking the profile in the chip, and a row in
Launch Control (`,m`) and in the capacity inspector (`,l`).

- One row per profile: icon, name, hours, and the limits of the levels that can differ.
  Limits that go up are green.
- Below it: the description, `Starts now`, `Still waits` with the reason, and `Ends`.
- `Starts now` is the core's preview, one agent at a time, so two agents never claim the
  same room. Run it off the event loop.
- Keys: `enter` use, `t` until a time, `p` pin, `a` follow the schedule, `esc` close.

Add `,p` to `default_config.yml`, the command palette and the help popup.

**Tests:** PNG snapshots of the three chip states, the compact chip and the picker. One
test that the agents under `Starts now` are the ones that start.

## Phase `rollout`

**First, every machine.** Read `tailnet.md`. Run `sase urgency list` on athena, apollo
and hypnos. An older SASE refuses the new config key, and any later chezmoi change
applies this one too. So don't commit the config until all three work. If one is behind,
ask for the update with `/sase_gate` (`decisions:global-install-is-human-only`).

**Then chezmoi.** In the shared `sase.yml`:

```yaml
urgency:
  default_level: 3 # workers that name no level
  job_level: 5 # agents that a scheduled job or standing task starts
  default_profile: active
  levels:
    u0:
      {
        description: "Drop everything. The planner goes first too.",
        capacity: 1.5x,
        priority: 1,
        applies_to: everyone,
      }
    u1:
      { description: "Needed today. May fill the machine.", keep_free: 0, priority: 5 }
    u2: { description: "Next up, ahead of normal work.", keep_free: 4, priority: 8 }
    u3: { description: "Normal work.", keep_free: 8, priority: 10 }
    u4: { description: "When there is room.", keep_free: 12, priority: 20 }
    u5: { description: "Background upkeep.", keep_free: 16, priority: 30 }
  profiles:
    active: { description: "At my desk. Keep room for new planners.", icon: "●" }
    inactive:
      {
        description: "Around, but launching less.",
        icon: "◐",
        hours: "17:00-00:00",
        free_up: 4,
      }
    sleeping:
      {
        description: "Asleep. Let work fill the machine.",
        icon: "☾",
        hours: "00:00-06:00",
        free_up: 8,
      }
```

In `sase_apollo.yml`. hypnos needs nothing: with 4 units it runs one worker at a time,
as today.

```yaml
urgency:
  levels:
    {
      u2: { keep_free: 0 },
      u3: { keep_free: 4 },
      u4: { keep_free: 8 },
      u5: { keep_free: 12 },
    }
```

> [!decision] level_form = typed_units Write the limits from the table in phase `core`
> instead: athena's in `sase_athena.yml`, and apollo's in `sase_apollo.yml`. Only U0,
> U1, the priorities and the descriptions are shared. Give hypnos `1.0x` for every level
> but U0.

> [!decision] inactive_to_midnight = no Write `hours: "17:00-23:00"`. Active then
> applies from 11 PM to midnight.

> [!decision] sleeping_frees = four Write `free_up: 4` for Sleeping, or Inactive's
> limits with `typed_units`.

**In the same commit, remove what would override the levels:**

| File              | Setting                               | Why                                                                                       |
| ----------------- | ------------------------------------- | ----------------------------------------------------------------------------------------- |
| `sase_athena.yml` | `wait_runners: 0.5x` on both routines | It counts as typed, so those jobs would stay at 16 all night                              |
| `sase.yml`        | `roles.worker.capacity: 0.75x`        | U3 replaces it. athena stays at 24. apollo goes from 15 to 16, which is 4 workers, not 3. |
| `snippets.yml`    | `q0`–`q4`                             | Add `u0`–`u5` (`u2: "%u:2 $1"`). `q1` was 7/8, which is now U2.                           |

Keep `q`, `qp` and the rest. Fix the comments in all three machine files that point to
`roles.worker`.

## Landing

1. Run `chezmoi update -a --force` on all three machines. Check that `sase urgency list`
   shows the numbers from phase `core` on athena and apollo.
2. On athena, launch a small worker with `%u:2` and one without. Check their rows and
   `Queue:` fields. `sase urgency set` must refuse you, because you are an agent, so
   don't look for a way around it. Bryan makes the first live switch, as the return
   below asks.
3. Read back the changed docs against the real commands.
4. File two task beads with `/sase_new_task`. Edit no memory yourself.
   - **Measure the first busy night** under Sleeping with the steps in the fleet
     repository's `athena/overnight-load-2026-12.md`. If athena misses a target it met
     before, lower what Sleeping frees to 4 units. Don't raise athena's limit
     (`tailnet-41`) in the same week.
   - **A `memory` task in the `sase` project.** Its description holds the two glossary
     terms below, adjusted to what was built, and a `%urgency` row for the directive
     table of the `macros.md` note. Bryan asked for the terms in `dev-66`. The row is a
     suggestion.
5. **Before closing this epic, record the return:**

   ```bash
   sase bead return dev-66 -o done \
     -s "%u picks an urgency level; profiles loosen levels by schedule or choice. Glossary terms: <memory bead id>" \
     -v "Run sase urgency list. Press ,p and pick Sleeping while agents wait: those under Starts now start in seconds. Then press ,p and a. Launch a small %u:2 task and check its Queue field." \
     -e <plan ref or commit URL> \
     -e research:202701/urgency_profiles/urgency_profiles__final.md
   ```

   Then close `dev-66`.

### Glossary drafts

- **Urgency Level.** A number that says how soon a piece of work should start, where U0
  is the most urgent. `%urgency:<n>` (`%u`) picks one. A level sets the queue capacity
  and priority of the work's agents, never their weight. Workers without one use the
  default level.
- **Urgency Profile.** How much of a machine to keep free for new work right now, such
  as Active or Sleeping. A profile frees the same number of units at every level that
  keeps some free, and never changes priorities. One applies at a time on each machine:
  the one you chose, else the one scheduled for this hour, else the default.

## Left out on purpose

- **Switching every machine at once.** The shared schedule covers normal days, and
  Telegram's `@all` only takes read-only commands
  (`decisions:all-tag-read-only-commands`).
- **Weekend hours, exceptions for one level, and urgency from a Bob task's priority.**
  Add them when you miss them.
- **Notifications.** A profile change is routine.
