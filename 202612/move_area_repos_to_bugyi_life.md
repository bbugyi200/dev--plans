---
tier: epic
title: Move the SASE area repos to bugyi-life
goal: "All 43 area and sidecar repos belong to the bugyi-life organization, `+<area>`
  still launches on athena, apollo and the Mac with the same SASE project keys, and
  bugyi-life/life has a good public README.

  "
decisions:
  dev_switch:
    ask:
      Once the other six areas are done, how should dev's own local clones be switched?
    choices:
      one_approval:
        You approve one +fleet agent; new +dev launches wait on each machine while it
        works
      stay_on_redirects:
        dev keeps working through GitHub's redirects, and a task bead tracks the switch
    default: one_approval
    why:
      An agent running in dev keeps dev busy, so the switch has to run from another
      project.
    answer: one_approval
  name_private_areas:
    ask:
      Should the public life README name the private areas, with one neutral line each
      and no links?
    default: true
    why:
      The README makes little sense without them, and public reports already name them.
    answer: true
  move_archives:
    ask: Should dev's two private prepurge archives move as well?
    default: false
    why: They are backups of history you purged on purpose, not sidecars.
    answer: false
  file_sase_fix:
    ask:
      Should the land agent file a SASE task so gh:bugyi-life/<area> finds the existing
      project?
    default: true
    why: Until that is fixed, launching by the new repo name creates a second project.
    answer: true
  update_links_note:
    ask: Update the public_research_links.md memory note to name the new owner?
    default: false
    memory:
      - public_research_links.md
    answer: true
phases:
  - id: tool
    title: Build and test the move tool
    depends_on: []
    size: medium
    description:
      "tool: write one script that records, transfers, switches, checks and rolls back
      an area, and test it in a throwaway home folder."
  - id: mac_areas
    title: Register the five missing areas on the Mac
    depends_on: []
    size: small
    expect_commit: false
    description:
      "mac_areas: register body, cash, gtd, job and love on the Mac under their current
      names. It only runs setup commands on the Mac, so it lands no commit."
  - id: prepare
    title: Lock down the organization and record the starting state
    depends_on:
      - tool
    size: small
    description:
      "prepare: set the organization's default permission to none, record all 43 repos,
      and get the shared SASE config ready."
  - id: pilot
    title: Move and switch gtd, then decide
    depends_on:
      - prepare
    size: medium
    expect_commit: false
    description:
      "pilot: transfer gtd's six repos, switch its clones on both servers, and pass or
      stop. It runs the tool and checks state, so it lands no commit of its own."
  - id: transfer
    title: Transfer the other 37 repos
    depends_on:
      - pilot
    size: small
    expect_commit: false
    description:
      "transfer: move the six remaining areas on GitHub while agents keep running. It
      only calls GitHub and checks the result, so it lands no commit."
  - id: life
    title: Publish the life README
    depends_on:
      - transfer
    size: small
    description:
      "life: write and publish the README for bugyi-life/life, modeled on the vault's
      life note."
  - id: links
    title: Update links to the new owner
    depends_on:
      - transfer
    size: small
    description:
      "links: replace old-owner links in the dev README, the dotfiles and the public
      repos that cite dev's research."
  - id: switch
    title: Switch local clones for six areas
    depends_on:
      - transfer
      - mac_areas
    size: medium
    expect_commit: false
    description:
      "switch: point each machine's clones at the new owner, one idle area at a time,
      for every area except dev. It changes local state through the tool, so it lands no
      commit."
  - id: verify
    title: Prove every area works on every machine
    depends_on:
      - life
      - links
      - switch
    size: small
    description:
      "verify: launch agents on all three machines, add the switched areas to the shared
      projects list, and write the evidence report."
proposed_by: bbugyi200.apollo.dev-3w.plan
proposed_with: claude/opus
parent_bead: dev-3w
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-29 13:07:58
status: wip
---

- **PROMPT:**
  [prompts/202612/move_area_repos_to_bugyi_life.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/move_area_repos_to_bugyi_life.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                   | Why                                                                                                                  |
| ------------ | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/area_repos_move_to_bugyi_life/area_repos_move_to_bugyi_life__final.md][1] | The report recommends the transfer, the unchanged keys, the gtd pilot and the per-area switch this plan carries out. |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/area_repos_move_to_bugyi_life/area_repos_move_to_bugyi_life__final.md

<!-- sase:links:end -->

# Plan: Move the SASE area repos to bugyi-life

GitHub's transfer API moves all 43 repos, and the old names keep redirecting. SASE's
project keys (`gh_bbugyi200__dev` and so on) and every checkout path stay as they are.
`gtd` goes first as a pilot, and nothing else moves unless it passes. Local clones are
then switched one area at a time, each while that area is idle on that machine.

This follows
`research:202612/area_repos_move_to_bugyi_life/area_repos_move_to_bugyi_life__final.md`.
It delivers bead `dev-3w`, which inherits the requirements of `dev-3b`.

## What approving this allows

- Transferring 43 repos to `bugyi-life`, or 45 if you turn on `move_archives`. **`dev`'s
  move is effectively one-way:** GitHub can permanently retire the old names of busy
  public repos.
- Setting the organization's default member permission to none.
- Rewriting Git remotes and moving SASE workspace folders on athena, apollo and the Mac.
- Pausing new launches in one area at a time, for up to three hours, while running
  agents finish and its clones are switched.

**What it needs from you:**

- One `gh auth login` on the Mac, unless the login turns out to be fine outside SSH.
- About seven launch approvals for test agents: three in the pilot, three in the final
  check, one for `dev`.

## Changes to your requirements

| Original                          | Change                                                                                        |
| --------------------------------- | --------------------------------------------------------------------------------------------- |
| Create all the repos              | **Transfer them.** A repo created at the new name blocks the transfer and loses the redirects |
| Every repo and sidecar has moved  | **Means the 43 below.** Folder paths and SASE keys still say `bbugyi200`                      |
| `+<area>` works on any machine    | **Kept, with added work.** The Mac has only `dev` and `fleet` today, so five areas get set up |
| `life` README modeled on the note | **Same structure, not the same text.** The note has personal detail and the repo is public    |
| (new)                             | **Never create a repo at an old name.** That deletes its redirect for good                    |

## Where this differs from the report

I checked the report against the code and the three machines. These points change the
work:

1. **Some external clones must be switched too.** The report says to leave other
   projects' external clones alone. That holds for clones opened as
   `gh:bbugyi200/<repo>`. A clone opened by project name, such as
   `sase/repos/external/projects/fleet`, takes its expected remote from the area's
   primary checkout (`push_guard.py`, `_expected_origin`). If it isn't switched along
   with the area, SASE refuses its pushes.
2. **The Mac needs a working `gh` login.** Previewing `gtd` there stops at
   `remote_unknown: run 'gh auth login'`. Plain SSH access to GitHub works.
3. **The shared `projects:` list is still on its way.** `sase-260.1.7` plans to add all
   seven areas under the old owner, and hadn't landed when I checked. A listed owner
   that differs from the local remote makes `+<area>` refuse to launch.
4. **`github_orgs` moves to the start.** The docs say it also gates pull request
   submission, so the pilot needs it.
5. **`sase agent hold run -- <command>` replaces `hold create`.** It releases the hold
   on success, failure or interruption.

## Scope

| Area                                          | Repos each | Visibility                          | Default branch             |
| --------------------------------------------- | ---------: | ----------------------------------- | -------------------------- |
| `body`, `cash`, `fleet`, `gtd`, `job`, `love` |          6 | private                             | `main` (`job` is `master`) |
| `dev`                                         |          7 | 6 public, `attachments-private` not | `main`                     |

**Left alone:**

- `nut`, `roost`, `snipstop`, `actstat`, `yogi-interview`, the dotfiles, and the stray
  `bbugyi200/bob-cli--*` repos.
- The disabled `tailnet-old` project. Its hidden clones point at `fleet` repos, and
  `fleet-4p` is working on that history.
- SASE's Git mirror cache. It is keyed by repo name, so new mirrors appear and old ones
  expire.
- Making `life` a SASE project. That belongs to your separate parent-project idea.

Nothing here waits for `bob-cli-16j` or `fleet-4p`. Both matter only when a project key
changes.

## Rules for every phase

- **Privacy:** the `dev` repo, its beads and most of its sidecars are public. Commits,
  bead notes and attached evidence may hold area names, counts, visibility and pass/fail
  results. Raw records (branch heads, paths, backups) stay in
  `~/.local/state/area-move/` on the machine they describe.
- **Organization settings and transfers run through athena's `gh`.** Only that login has
  the `admin:org` scope.
- **Launching test agents** goes through `/sase_run`. For another machine, file one
  batched request there over SSH, then wait with `/sase_monitor`.
- **Long waits,** such as waiting for an area to go idle, also use `/sase_monitor`.
- **Disk:** the move renames folders, so it needs almost no space. If a machine drops
  below 5 GB free, use SASE's own `sase disk reap` or `sase workspace cleanup`, with a
  dry run first. Your note on `dev-3w` allows this.

## Phase `tool`

Write `tools/area_move/area_move.py` in the `dev` repo, with tests beside it. Keep it to
one file so it can be copied to another machine and run with that machine's SASE Python
(the interpreter on the first line of `sase`). Take machine names as arguments, and get
the workspace root from SASE's `managed_workspace_root()`. The Mac's root is under
`~/Library/Application Support`, which has a space in it.

| Command           | What it does                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| `record`          | Saves each repo's ID, owner, visibility, default branch and branch heads                         |
| `compare`         | Checks live repos against a record, and checks that each old name still redirects to the same ID |
| `transfer <area>` | Moves one area's repos in turn, polling by ID. Skips any that have already moved                 |
| `switch <area>`   | Shows the planned local changes. Makes them only with `--apply`                                  |
| `check <area>`    | Lists clones still naming the old owner, and runs SASE's push identity check on each clone       |
| `rollback <area>` | Restores a switch from its backup                                                                |

`transfer` refuses to start without a record, or if a repo already exists at the
destination with a different ID.

**`switch --apply` does this, in order:**

1. Wait until the area has no running agent and no unfinished publishing. Agents still
   waiting to start are fine, because they pick a workspace later. Give up cleanly at a
   time limit, with nothing changed.
2. Back up the Git configs, `.sase/sdd-store.json`, the workspace registry and the
   checkout markers.
3. Move the managed workspace folder from `bbugyi200/<area>` to `bugyi-life/<area>`.
   Under the registry lock, update the registry and each marker, then leave a link at
   the old path.
4. Rewrite every remote and push URL that exactly matches an old name: the primary,
   numbered workspaces, their sidecars, the hidden clones under
   `~/.sase/projects/<key>/repos`, and clones opened by project name in other projects.
5. Update `sdd-store.json` with SASE's `read_sdd_store_record` and
   `write_sdd_store_record`.
6. Restart the SASE scheduler, which remembers old remotes, then run `check`.

It stops before changing anything if it finds a clone it can't classify, a folder at the
new path that holds real workspaces, or a `projects:` entry that would conflict with the
new owner. A rerun after an interruption finishes the job. It never touches uncommitted
files, stashes or branches; some of these clones hold stashes that exist nowhere else.

**Tests,** in a throwaway home folder with local bare repos and no network:

- Every existing workspace is still listed and passes SASE's identity check after a
  switch.
- Uncommitted work and stashes survive.
- A project-name clone is switched, and a `gh:` clone is left alone.
- No clone passes the push identity check before a switch and fails it after.
- An interrupted switch can be finished or rolled back.
- A root path containing a space works.
- A workspace held for a finished agent's unanswered approval still resolves after a
  switch. If it doesn't, count such workspaces as busy.

## Phase `mac_areas`

Register `body`, `cash`, `gtd`, `job` and `love` on the Mac under their `bbugyi200`
names, so all three machines share one key per area.

1. Run `sase project add gh:bbugyi200/<area> --no-setup --check`. If it reports
   `remote_unknown`, ask Bryan through `/sase_questions` to run `gh auth login` on the
   Mac. Don't copy a token from another machine.
2. Continue only if the preview shows the key `gh_bbugyi200__<area>`. This matters most
   if the repo has already moved. If the key differs, stop and report it.
3. Apply with `--yes`, then confirm that `sase project list` shows each area as enabled
   and launchable. If one still needs `sase init`, preview that step and ask before
   running anything that would commit.

If the Mac is asleep, wait for it with `/sase_monitor`. Only `switch` depends on this
phase, so the transfers go ahead meanwhile.

## Phase `prepare`

1. Set `default_repository_permission` to `none` on `bugyi-life`, and read it back.
2. Run `record` for all 43 repos. Confirm the count, that no names clash at the
   destination, and that none has an open pull request.
3. In the `chezmoi` repo, add `bugyi-life` to `github_orgs`. If the `projects:` list has
   landed, remove the seven areas from it for now.
4. Leave a note on `sase-260.1.7` asking it to leave the seven areas out until this epic
   adds them under the new owner. If that phase has closed, put the note on
   `sase-260.1`.

The host commits the config change after this phase's turn, so the pilot is the one that
applies it.

## Phase `pilot`

1. Apply the `prepare` config on athena and apollo with `chezmoi update -a --force`.
   Confirm that `projects:` doesn't list `gtd` on either.
2. Transfer `gtd`'s six repos and run `compare`.
3. **Before switching anything,** launch one `+gtd` agent on athena that adds a line to
   the README linking `bugyi-life/life`. It must commit, push, publish its page and
   upload one private attachment, all through redirects.
4. On athena and then apollo, preview the switch. Then, from the `gtd` checkout, run it
   under `sase agent hold run -T 3h -- …`. Go through SSH even for the local machine, so
   the hold applies to `gtd` and not to the agent's own project.
5. Launch one small `+gtd` agent on each server.

**Continue only if all of these hold:**

- [ ] All six repos have the same ID, visibility and branch heads as recorded, apart
      from commits made since.
- [ ] The agents before and after the switch launched, committed, pushed and finished,
      and their pages were published.
- [ ] `sase artifact link list --source store` shows no new errors in `gtd`.
- [ ] `sase project list` shows one `gtd` with its old key, and `sase workspace list`
      shows the same workspaces as before.
- [ ] Dry runs of `sase workspace cleanup` and `sase disk reap` leave the link at the
      old path alone.

If any check fails, stop the epic with the other areas untouched:

- **Before the switch:** transfer the six repos back.
- **After the switch:** run `rollback`. The redirects still work, so the transfer itself
  can stay.

## Phase `transfer`

Move `body`, `cash`, `job`, `love`, `fleet` and `dev`, in that order. Send one request
at a time, and run `compare` after each area before starting the next. Change nothing
locally. Agents keep working through redirects, so a push that fails during a transfer
only needs a retry. If a reply is lost, look the repo up by ID before sending anything
again.

> [!decision] move_archives Also move `dev--agents-prepurge` and
> `dev--research-prepurge` with `dev`, and confirm they are still private.

## Phase `life`

Start from the report's draft README and check it against the vault's life note,
`~/bob/life.md`, which is read-only. Keep personal detail out: no names of people, no
health, money or job specifics, and no machine names. Link only to pages a signed-out
visitor can open, and test each link that way. The repo is empty, so if SASE can't open
or commit to an empty repo, create the first commit through `gh`.

> [!decision] name_private_areas Name each private area with one neutral line and no
> link, as in the draft.

> [!decision] name_private_areas = no Show only `dev`, and say in one sentence that the
> other areas are private.

## Phase `links`

Replace `bbugyi200/<area>` links with `bugyi-life/<area>` in:

- **`dev`:** the README, including its diagram and tables.
- **`chezmoi`:** the README's research links and the clone link printed by `alertctl`.
  Keep the `alertctl` checkout path, which doesn't move.
- **Public repos that cite the research:** `roost`, `nut`, `snipstop`, `bob-cli` and
  `sase-bob`.

Follow `public_research_links.md` for link placement and formatters. Leave changelogs,
generated pages, test fixtures and old reports alone, because their links redirect.
`fleet`'s README waits for `verify`, since `fleet` is being switched while this phase
runs.

> [!decision] update_links_note Also update the owner in
> `sase/memory/public_research_links.md`, then run `sase memory init`. This is off by
> default because the task didn't ask for memory changes. Left as is, the note names the
> old owner, and its links still redirect.

## Phase `switch`

Switch `body`, `cash`, `job`, `love` and `fleet` on athena and apollo, and those five
plus `gtd` on the Mac. Take one area on one machine at a time: preview, run under the
hold, `check`, then move on. An area that stays busy past the time limit goes to the
back of the queue.

- **`fleet` goes last.** It had about ten agents running or waiting on apollo when I
  checked. The hold lets running ones finish and resumes the waiting ones afterwards.
- **If one area fails,** roll it back and carry on with the others. It keeps working
  through redirects. Report it on the phase bead.
- **Don't touch `dev`.** This phase's own agent runs there.

## Phase `verify`

1. Run `compare` for all 43 repos and `check` for the six switched areas on every
   machine.
2. Launch one small agent per area on each machine, `dev` included, with one batched
   request per machine. All 21 must finish and publish their pages. The athena agents
   for `body`, `cash`, `job` and `love` also add the README line linking
   `bugyi-life/life`, which tests a real push.
3. Update the owner links in `fleet`'s README.
4. In `chezmoi`, add the six switched areas to `projects:` as `gh:bugyi-life/<area>`,
   keeping `fleet`'s `tailnet` alias. Skip any area that isn't switched on all three
   machines, because it would refuse to launch there. First confirm that each machine's
   SASE accepts the key. **Leave `dev` out** until its own switch is done.
5. Write a short evidence report with area names, counts and results. Register it with
   `sase artifact create` and attach it to `dev-3w`.

## For the land agent

1. Check the evidence against **Done means** below, and make sure the final `chezmoi`
   change is live on all three machines and `+gtd` still resolves to its old key.
2. Triage follow-ups through `/sase_new_task`. `fleet-4j` already covers workspaces lost
   after a rename, so add this move's evidence there instead of filing a duplicate.
3. Before closing this epic, record the return on the sponsoring bead:

   ```bash
   sase bead return dev-3w -o done -s "<concise summary>" -v "<verification>" \
     -e <this plan's ref or URL> \
     -e research:202612/area_repos_move_to_bugyi_life/area_repos_move_to_bugyi_life__final.md
   ```

   Use `-o partial` instead if any repo didn't move or any area can't launch, and say
   which. `dev` still using redirects locally is expected at this point; mention it in
   the summary.

4. Close the epic, then close `dev-3w` if that didn't close it.

> [!decision] file_sase_fix File one SASE task: `gh:bugyi-life/<area>` should find the
> existing project instead of creating a second one.

> [!decision] dev_switch = one_approval As the last step, use `/sase_run` with a
> terminal handoff to request one `+fleet` agent that waits for the land agent to
> finish. On each machine it previews and runs `switch dev` under a hold, runs `check`,
> and confirms that the next `+dev` agent there finishes. If none is waiting, it
> requests one small launch. When all three machines are done, it adds `dev` to
> `projects:` and leaves a note on `dev-3w`. If `dev` never goes idle within the time
> limit, it changes nothing on that machine and files a task bead.

> [!decision] dev_switch = stay_on_redirects File one task bead for `dev`'s switch. Say
> that it must run from another project, and that `dev` stays out of `projects:` until
> then.

## Done means

- All 43 recorded IDs belong to `bugyi-life` with unchanged visibility: 37 private and 6
  public.
- Every old name redirects to the same ID, so nothing new exists at an old name.
- All 21 area and machine pairs launched an agent that finished and published its page.
- No clone of the six switched areas names the old owner, apart from the exceptions
  under **Scope** and `gh:`-opened clones.
- `bugyi-life/life` shows its README to a signed-out visitor.

## Risks

| Risk                                    | Response                                                                        |
| --------------------------------------- | ------------------------------------------------------------------------------- |
| Nobody has run an agent on a moved repo | The `gtd` pilot tests it, both through redirects and after the switch           |
| `dev` can't go back to its old names    | It moves last, after 36 other repos have moved cleanly. Fix problems forward    |
| A machine's switch fails partway        | Rerun to finish, or `rollback` from the backup. Redirects keep the area working |
| The Mac is asleep or not signed in      | Both servers' transfers go ahead, and only `switch` and `verify` wait           |
| Someone creates a repo at an old name   | `compare` catches it. Stop and find what made it before going on                |
