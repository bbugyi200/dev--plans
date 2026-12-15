---
tier: epic
title: Purge Spotify data, then make bbugyi200/dev and its sidecars public
goal: 'bbugyi200/dev and its plans, beads, research, and agents sidecars are public
  on GitHub, and no Spotify library data is reachable from any of them. The attachments-private
  sidecar stays private. The pre-purge originals survive as private -prepurge archives.
  SASE config and the README describe the public layout.

  '
decisions:
  attachments:
    ask: Should the empty public bbugyi200/dev--attachments sidecar be created after
      the flip?
    choices:
      create: Bryan runs sase repo init once and answers y; public bead attachments
        upload normally
      skip: The attachments role is disabled in sase.yml, so no public attachment
        store exists
    default: create
    why: Matches the sase-org/sase and bobs-org/bob-cli layout
    answer: create
phases:
- id: research_purge
  title: Rebuild dev--research without the podcast run
  depends_on: []
  size: medium
  description: 'research_purge: drop every 202611/ path and the link events that reference
    it from dev--research history. The original becomes the private dev--research-prepurge
    repo. Push the filtered history to a fresh private dev--research and reset every
    clone on athena and apollo.'
- id: agents_purge
  title: Rebuild dev--agents without the podcast runs and the 1mq session
  depends_on:
  - research_purge
  size: large
  description: 'agents_purge: freeze publication and archive the local publication
    sources for research.60, research.61, and agent session 1mq out of SASE''s view.
    Remove those runs and every unproven captured object from dev--agents history.
    Keep the original as private dev--agents-prepurge, push a self-consistent rebuilt
    history, then replace the agents clones on athena and apollo.'
- id: publish
  title: Final scan, visibility flips, config, and README
  depends_on:
  - research_purge
  - agents_purge
  size: medium
  description: 'publish: re-scan the full history of every repo going public. Behind
    one confirmation gate, make dev public first and then the plans, beads, research,
    and agents sidecars. Remove the visibility: private pins from sase.yml, update
    the README, and hand dev--attachments creation to Bryan.'
proposed_by: bbugyi200.athena.1mq--1
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 21:29:03
status: wip
bead_id: beads-1
---

- **PROMPT:** [prompts/202612/make_dev_repos_public.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/make_dev_repos_public.md)
- **BEAD:** [beads-1](https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-1/README.md)

# Plan: Purge Spotify data, then make bbugyi200/dev and its sidecars public

## Context

Bryan wants `bbugyi200/dev` and every SASE sidecar repo for it made public.
`bbugyi200/tailnet` is the private home for generic development work.

**Current state (2026-12-14).** These six repos are all private:

- `bbugyi200/dev`
- `dev--agents`
- `dev--beads`
- `dev--plans`
- `dev--research`
- `dev--attachments-private`

`bbugyi200/dev--attachments` does not exist. `sase/sase.yml` pins `visibility: private`
on the `plans`, `beads`, `agents`, and `research` sidecars. `sase repo init` wrote those
pins because the primary repo was private.

**Target state.** Match `sase-org/sase` and `bobs-org/bob-cli`:

- Public: the primary repo and the plans, beads, research, and agents sidecars.
- Private: `dev--attachments-private`, which SASE always keeps private.
- New and public: an empty `dev--attachments`.

**Pre-audit results (planning, full history of every repo):**

- gitleaks found no secrets.
- The only commit email is already public through `sase-org/sase`.
- No tailnet IPs and no `.ts.net` names appear.
- The hostnames athena and apollo and `/home/bryan` paths do appear, but they are
  already public in Bryan's other agent repos.

**The blocker.** The 2026-11-08 "new tech podcasts" research wrote the names of shows
Bryan follows on Spotify into durable files. The swarms were `research.60` and
`research.61`, both run on athena. That breaks the `sase_spotify` privacy rule: never
write library data anywhere durable. Affected places:

- **`dev--research`.** Everything ever committed under `202611/`: the early per-model
  reports at the `202611/` root, the later `202611/new_tech_podcasts_to_try/` run, and
  both infographics. All 14 commits from 2026-11-08 touch only these paths or link
  events.
- **`dev--research` link events.** Every `link-events/` file that references those paths
  or those runs, including `sase.artifact-link-renames` events. Planning counted 13 of
  the 23 event files. The events hold no show names, but they point only at purged
  content.
- **`dev--agents`.** The published pages, prompt archives, and chats for every member of
  `research.60` and `research.61`.
- **This planning session.** Agent session `1mq` includes `1mq--0`, the question gate
  `1mq--gate`, the planner `1mq--1`, and any plan-approval or replan members. The gate's
  question text quotes two followed-show names. Later members' prompts replay that text,
  and so will the approved planner's plan-named prompt archive.

Bryan chose to **purge both repos, then publish everything**.

**Why rebuild instead of committing a fix.** A follow-up commit cannot remove the data:
GitHub serves old commits by SHA from a public repo. Each affected repo is therefore
rebuilt as follows:

1. Rewrite the history in a temporary mirror.
2. Rename the original repo to `<name>-prepurge`. It stays private and keeps everything.
3. Create a fresh private repo under the original name. This breaks GitHub's rename
   redirect.
4. Push the filtered `main` to it.

Remote URLs stay `git@github.com:bbugyi200/<name>.git`, so SASE config needs no change.
Every clone must be reset because the new history is unrelated to the old one.

### SASE behavior that shapes the order

Sources are in the `sase` repo (`sase repo open sase`), under `docs/reference/agents/`.

**Repo initialization (`initialization.md`):**

- `sase repo init` writes `visibility: private` into every `repos.sidecar` entry while
  the primary is definitively private. Post-commit hooks can run non-interactive init.
  The primary must therefore be public before those pins are removed.
- A sidecar can be created public only when the primary is verified public.
- The public `attachments` sidecar is offered only when `beads` is public and the
  primary is verified public.
- Creating a missing remote needs an interactive `y`. `--yes`, EOF, and non-TTY input
  never authorize it, so only Bryan can create `dev--attachments`.
- `sase doctor` check `project.sidecar_visibility` warns when a sidecar is public while
  the primary is private.

**Hood publication (`hood-sync.md`, plus `src/sase/agents_sync/`):**

- Publication rebuilds `dev--agents` content from local state:
  - run artifact dirs under `~/.sase/projects/gh_bbugyi200__dev/artifacts/ace-run/`,
    found through `~/.sase/agent_artifact_index.sqlite`
  - `~/.sase/revival_inputs/`
  - chats under `~/.sase/chats/`
  - `~/.sase/dismissed_bundles/` (dismissed runs are still published)
  - the outbox `~/.sase/projects/gh_bbugyi200__dev/agents-publication-outbox.json`
  - `SASE_AGENT` footers in the primary's history. Planning found none for the purged
    runs.
- A hood is every locally owned run with the same top-level hood name. `research.60` and
  `research.61` share hood `research` with the other athena `research.*` runs.
- A run missing from local inventory is still not unpublished. Earlier runs carry over
  from the previous `snapshot.json`.
- If a snapshot lists a run whose files are gone, publishing that hood fails.
- Sync runs `git pull --rebase` and never resets.
- Moving `~/.sase/projects/gh_bbugyi200__dev/repos/agents` aside makes the next sync
  clone it again.
- No exclude or unpublish command exists.

**Captured files (`docs/reference/artifact-references.md`, "What may be published").**
While `dev--agents` was private, SASE could copy files linked in prompts into
`files/objects/` even when they came from private repos, from outside any repo, or from
uncommitted changes. Those copies become public with the repo.

- `sase doctor -D -C project.published_captures` audits only sidecars that are _not_
  verified private, so it skips `dev` today. Planning confirmed this.
- Phase `agents_purge` must audit `dev` itself.

**Spotify access.** `sase spotify` refuses agents whose chats publish to a public repo.
`+dev` agents are allowed today. Every Spotify-name scan therefore runs before the
publish gate.

### Hard rules for every phase

- **Never reveal a followed-show name.** Do not print, quote, paste, or write one
  anywhere durable: no bead note, commit message, file (not even a scratch file), or
  response text. Report match counts and paths only. The pre-purge archives are the
  record of what was removed.
- **Build the scan pattern in memory only.** Use the `/sase_spotify` skill: run
  `sase spotify podcasts -j -a` and pipe it through `jq` into process substitution, for
  example `grep -c -i -F -f <(...)`.
  - Match each full show name case-insensitively, and also the name with a leading "The
    " removed.
  - A hit is a leak only if the text states or implies that Bryan follows or listens to
    the show.
  - A show cited as a source in unrelated research is not a leak. Record such paths and
    counts, without names, in the phase's bead note.
- **Gate every outward-facing change.** This covers repo rename, repo creation, pushes
  to a rebuilt repo, and visibility changes. Stage them through `/sase_gate` with the
  exact commands, and never run them ungated. A phase closes its bead only after the
  post-gate steps pass.
- **Archive, never delete.** Originals become private `*-prepurge` repos. Local sources
  move with `mv`, keeping their relative paths, under `~/sase-purge-archive/` (mode
  700). That directory is outside `~/.sase` and every repo, so no SASE scan sees it.
- **Use temporary mirrors.** Clone with `mktemp -d` under `/tmp`. Never work inside a
  repo or a SASE-managed directory. Remove the mirrors when the phase ends.
  - `dev--research` opens normally with `sase repo open research`.
  - `sase repo open agents` refuses because the agents sidecar is hidden. Bryan
    authorized this purge, so `agents_purge` and `publish` may run
    `git clone --mirror git@github.com:bbugyi200/dev--agents.git` into a temp dir.
- **Tooling.** `git filter-repo` is not installed; install it with
  `uv tool install git-filter-repo`. `gitleaks` is an older build at
  `~/go/bin/gitleaks`; check `gitleaks --help` for its flags
  (`detect --log-opts=--all`).
- **Reaching apollo.** Use `ssh apollo` (Tailscale SSH). On each machine, find clones
  with `sase repo list --json`. apollo has the dev primary, the sidecar clones under
  `~/.sase/projects/gh_bbugyi200__dev/repos/`, and numbered workspaces. The mac is
  best-effort: if it has no `~/.sase/projects/gh_bbugyi200__dev`, skip it.

## Phase research_purge — Rebuild dev--research without the podcast run

1. **Preconditions.** No other `+dev` agent is running on athena or apollo
   (`sase agent list`).
   - Find every `dev--research` clone on both machines: the primary checkout's
     `sase/repos/research`, each numbered workspace's `sase/repos/research`, and
     apollo's `~/.sase/projects/gh_bbugyi200__dev/repos/research`.
   - Each clone must be clean with nothing unpushed.
   - If a clone has unpushed commits outside `202611/`, push them first. If it has any
     other unpushed or dirty state, stop and report.
   - Record the current `origin/main` SHA.
2. **Mirror and drop list.** Mirror-clone `dev--research`. Build the drop list:
   - every path ever committed under `202611/`
   - every `link-events/**` file whose JSON contains `202611/` or names an agent
     `research.60*` or `research.61*` (in `created_by` or in either ref)

   The list holds only paths, so it may be a temp file.

3. **Rewrite.** Run
   `git filter-repo --invert-paths --paths-from-file <list> --prune-empty always`. All
   2026-11-08 commits should disappear, and the December commits should remain with new
   SHAs.
4. **Verify the mirror.** All of these must hold:
   - No commit contains a `202611/` path.
   - No blob in any commit contains `202611/`, `research.60`, or `research.61`.
   - The Spotify-name scan finds no leaks across every reachable blob.
   - gitleaks is clean.
   - `git diff --stat <old-main> <new-main>` shows only drop-list removals.
   - `README.md` is unchanged.
5. **Gate** one `/sase_gate` that runs, in order:
   1. `gh repo rename dev--research-prepurge -R bbugyi200/dev--research --yes`
   2. A `gh repo edit` that gives the archive a description marking it as the private
      pre-purge archive.
   3. `gh repo create bbugyi200/dev--research --private --description "SASE research sidecar repository for bbugyi200/dev" --disable-wiki`
   4. A push of the mirror's `main`, and only `main`, to
      `git@github.com:bbugyi200/dev--research.git`.

   The gate text names the old and new `main` SHAs and the dropped commit count.

6. **After the gate.** Reset every clone from step 1 on both machines with
   `git fetch origin && git reset --hard origin/main`, re-checking that each clone is
   clean first.
   - Confirm `sase plan search --kind research` and `sase artifact link list -l 0` run
     without errors.
   - Check the machine-local link-event store and outbox under
     `~/.sase/projects/gh_bbugyi200__dev/` for events naming the purged paths or runs.
     If moving them out is safe, move them to the archive.
   - If moving them is not safe, leave them, since they hold no library data, and add a
     `PROPOSED FOLLOW-UP:` note.
7. **Bead note.** Old and new `main` SHAs, dropped commit and link-event counts, and the
   clones reset on each machine.

## Phase agents_purge — Rebuild dev--agents without the podcast runs and the 1mq session

This phase is `large`: plan it before acting. It touches local SASE state and a
self-consistency invariant that a careless rewrite breaks.

**Purge targets**

- Every run whose local name is `research.60`, `research.61`, or starts with one of
  those followed by `.`. This includes `research.60.cdx` and its gate member, and
  `research.61.final`.
- Every member of agent session `1mq`.
- Any other file the Spotify scan flags as a leak. Planning's earlier scan found nine
  leaking transcripts, all in `research.60` and `research.61`, but it predates the `1mq`
  session.
- Every captured object in `files/objects/` whose bytes are not proven public.

**Steps**

1. **Session check.** No `1mq` member and no other `+dev` agent may be running or
   waiting (`sase agent list`, `sase agent show`). If one is, stop and report. Never
   purge a live session.
2. **Drain, then freeze.** On athena and apollo, run `sase agent sync -p dev` so pending
   publications land in the still-private original.
   - Confirm that `sase agent sync -c -r -j -p dev` reports nothing ahead or pending.
   - Confirm the outbox has no row for a purge target.
   - Run `sase axe maintenance enter` on both machines. Confirm with
     `sase axe maintenance status`, and check that maintenance actually pauses hood
     publication jobs.
3. **Archive local sources.** For each purge target, move these under
   `~/sase-purge-archive/dev--agents/` on the machine that owns the run (athena for
   every target known today):
   - the run's artifact dir
   - its `revival_inputs` prompt dir
   - its `~/.sase/chats/` transcripts
   - any dismissed bundle

   Then rebuild the indexes (`sase agent index rebuild`,
   `sase agent archive rebuild-index`; confirm the names with `--help`). Verify that
   `sase agent search` and `sase agent show` no longer resolve the targets and that
   `sase agent sync -c -j -p dev` reports no new diagnostics.

4. **Audit captured objects.** Mirror-clone `dev--agents`. For every
   `files/objects/sha256/**` object, find the prompts and runs that link it.
   - Apply SASE's publication rule. An object may stay only if:
     - its bytes equal a file on the default branch of a repo that is public now
       (`sase-org/*`, `bobs-org/*`) or will be public after the purge (`dev`,
       `dev--plans`, `dev--beads`, rebuilt `dev--research`), and
     - its source path is not sensitive.
   - Prefer calling the `project.published_captures` audit code for `dev` directly,
     bypassing its private-sidecar skip, over reimplementing it.
   - Every unproven object becomes a purge target.
   - If an unproven object is referenced by a kept run, the run stays and the reference
     becomes unlinked, which is how current SASE publishes it.
5. **Rewrite.** Build the drop list from all history:
   - `agents/bbugyi200.<machine>.<target>/`
   - the targets' `sessions/` and `families/` pages
   - their `prompts/<YYYYMM>/` archives, including the approved `1mq` planner's
     plan-named archive
   - the whole `users/bbugyi200/machines/athena/hoods/1mq/` tree
   - every purged object

   Run `git filter-repo --invert-paths --paths-from-file <list> --prune-empty always`.

6. **Make the tip consistent.** Add one commit on top of the rewritten `main` that:
   - removes the purged runs, sessions, and relationships from the `research` hood's
     `snapshot.json`
   - removes the `1mq` hood from athena's `manifest.json`
   - updates digests and counts
   - regenerates the derived READMEs that list runs (root, owner, machine, hood, and
     prompt-month)
   - unlinks references to purged objects

   Follow the sidecar's `schema.json` and the `agents_sync` publication code. Prefer
   SASE's repair commands (`sase agent sync --repair-digests`, `--repair-manifest`) over
   hand-computed digests. Run them against a working clone placed where SASE expects it,
   before the push. Older snapshot and manifest blobs that still list purged run names
   are acceptable only if the Spotify scan finds no leak in them.

7. **Verify the mirror.** All of these must hold:
   - No commit contains a purge-target path.
   - The Spotify scan finds no leaks across every reachable blob.
   - gitleaks is clean.
   - The tip diff from the old tip shows only purge removals and step 6's consistency
     edits.
8. **Gate** one `/sase_gate`:
   1. Rename `bbugyi200/dev--agents` to `dev--agents-prepurge`, which stays private.
   2. Give the archive a description marking it as the private pre-purge archive.
   3. Create a private `bbugyi200/dev--agents` with the description "SASE agents sidecar
      repository for bbugyi200/dev".
   4. Push the rebuilt `main`.
9. **After the gate.**
   1. On athena and apollo, move `~/.sase/projects/gh_bbugyi200__dev/repos/agents` into
      that machine's `~/sase-purge-archive/`.
   2. Run `sase axe maintenance exit`.
   3. Run `sase agent sync -p dev`. It should clone the rebuilt repo again and publish
      only fast-forward commits.
   4. Delete any `refs/sase/recovery/*`.
   5. Confirm that `sase agent sync -c -r -j -p dev` is clean on both machines and that
      no purge-target path reappears on `origin/main`.
10. **Bead note and response.** Record:
    - old and new tip SHAs
    - purged run names (run names are not library data)
    - the count of purged objects
    - archive locations
    - clones replaced

    Tell Bryan that session `1mq` no longer appears in the TUI and cannot be resumed.
    Any plan or bead link to its `@agent:` pages now points at a missing page.

## Phase publish — Final scan, visibility flips, config, and README

1. **Preconditions.**
   - The rebuilt `dev--research` and `dev--agents` exist and are private.
   - Both `*-prepurge` archives exist and are private.
   - No other `+dev` agent is running.
2. **Final scan.** Scan the full history of all five repos going public: `dev`,
   `dev--plans`, `dev--beads`, `dev--research`, and `dev--agents`. Use `sase repo open`
   where it works and a temp mirror for `dev--agents`. Run:
   - gitleaks over all commits
   - the Spotify-name scan, judged as above
   - purge-target scans: `research.60`, `research.61`, `1mq`, `202611/`
   - tailnet scans: `.ts.net`, and `100.64.0.0/10` addresses
   - an email scan: only the known public commit email and noreply addresses are allowed

   Any leak, secret, or unexpected email stops the phase with a report of paths and
   counts. Do not open the gate. Also count references to Bob vault paths (`~/bob/`) and
   to private repos. List those counts in the gate text so Bryan sees them before
   approving.

3. **Gate** one `/sase_gate` that runs, in this order:
   1. `gh repo edit bbugyi200/dev --visibility public --accept-visibility-change-consequences`
   2. The same command for `dev--plans`, `dev--beads`, `dev--research`, and
      `dev--agents`.

   Never touch `dev--attachments-private` or the `*-prepurge` archives.

4. **After the gate.** For each of the five repos, check that
   `GIT_TERMINAL_PROMPT=0 git -c credential.helper= ls-remote https://github.com/bbugyi200/<repo>.git`
   succeeds. The same check must fail for `dev--attachments-private` and both archives.
5. **Edit `sase/sase.yml`.** Delete the four `visibility: private` lines (`plans`,
   `beads`, `agents`, `research`). Add no `visibility: public` lines; the defaults
   already resolve to public, as in `sase-org/sase`.

   > [!decision] attachments = skip Also add
   > `repos.sidecar.builtin.attachments.disabled: true` with a one-line comment saying
   > public attachments are intentionally off.

6. **Edit `README.md`.**
   - Change the `RDEV` node label from "private, this repo" to "public, this repo".
   - Rewrite the `sase/sase.yml` row of the layout table. It should describe public
     `plans`, `beads`, `agents`, and `research` sidecars, with bead attachment bytes
     kept in a private attachments store.
   - Add a "Choosing a project" bullet. Work whose prompts, transcripts, or outputs must
     stay private goes to `+tailnet` (private `bbugyi200/tailnet`). Examples are
     personal accounts, the Spotify library, and mail. Every `+dev` prompt, transcript,
     plan, bead, and research report is published, so `sase spotify` now refuses `+dev`
     agents.
   - Run Prettier on `README.md` and check its local links.
7. **Checks.**
   - `sase doctor -C project.sidecar_visibility` passes or skips.
   - `sase repo list` is healthy.
   - `sase repo init --check` (confirm the flag with `--help`) reports at most the
     missing `dev--attachments`.
   - `sase spotify doctor -j` now reports `+dev` as not allowed. Read only the privacy
     verdict.

   Visibility probe caches can keep a private result for up to an hour, so recheck if a
   result looks stale.

8. **Hand-off.**

   > [!decision] attachments = create The worker cannot answer SASE's TTY prompt. Its
   > final response and bead note tell Bryan to run `sase repo init` in a terminal from
   > the dev primary checkout. Bryan answers `y` only to the prompt that names the
   > PUBLIC `bbugyi200/dev--attachments`.

9. **Commit and response.** Commit `sase/sase.yml` and `README.md` through the normal
   `/sase_final` flow. The final response lists:
   - what is public
   - what stays private, with the archive names
   - the one manual step, if any

## Out of scope

- The bob-cli and sase projects' own `project.published_captures` warnings, seen during
  planning.
- Deleting the `*-prepurge` archives.
- Re-adding a sanitized podcast report. The original report survives only in
  `dev--research-prepurge`.
