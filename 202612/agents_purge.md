---
tier: tale
size: medium
title: Rebuild dev--agents without the podcast runs and the 1mq session (beads-1.2)
goal:
  The private bbugyi200/dev--agents is rebuilt with no research.60, research.61, or 1mq
  content and a self-consistent tip, the original survives as private
  dev--agents-prepurge, the local sources are archived out of SASE's view, both machines
  use fresh clones, and beads-1.2 is closed.
decisions:
  busy_agents:
    ask:
      Should the cutover go ahead under the fail-closed freeze even if other +dev agents
      are running?
    choices:
      proceed:
        Waits 15 min for quiet, then cuts over; publishes during the freeze land in the
        new repo
      strict:
        Refuses while any other +dev agent runs; a busy window fails the gate and forces
        a restage
    default: proceed
    why: The placeholder and lock freeze makes concurrent publishers harmless
    answer: proceed
proposed_by: bbugyi200.athena.beads-1.2
proposed_with: claude/opus
bead: beads-1.2
decided_by: auto
create_time: 2026-12-15 13:34:33
status: wip
---

- **PARENT:**
  [202612/make_dev_repos_public.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/make_dev_repos_public.md)
- **BEAD:**
  [beads-1.2](https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-1/beads-1.2.md)

# Plan: Rebuild dev--agents without the podcast runs and the 1mq session

This is phase `agents_purge` (bead `beads-1.2`) of epic `beads-1`
(`plan:202612/make_dev_repos_public.md`). Read the epic plan first: its **Hard rules for
every phase** apply unchanged. This plan refines the epic's `agents_purge` steps with
facts verified during planning on 2026-12-15, and it corrects two assumptions that
turned out to be false.

The work is one coding agent's job plus one gate. The coder archives the local sources,
builds and dry-runs the rebuild and cutover tooling, and stages a single `/sase_gate`.
The gate's command does the freeze, rebuild, rename, create, push, and unfreeze. The
gate's approve follow-up (the next `beads-1.2` session member) finishes the post-gate
checks and closes `beads-1.2`.

## Hard rules (restated)

- **Never reveal a followed-show name.** Not in stdout you read, notes, commits, files,
  or replies. Report counts, opaque labels, and paths only. Use the masking scanner
  below for every look at a match.
- **Gate every outward-facing change**: repo rename, repo create, push to the rebuilt
  repo, and any description edit. Do these only inside the gate's command, never by
  hand.
- **Archive, never delete.** Move local sources with `mv` under `~/sase-purge-archive/`
  (mode 700), keeping each path relative to `$HOME`. The original repo becomes the
  private `dev--agents-prepurge`.
- **Staging lives in `~/sase-purge-archive/staging/agents_purge/`** (mode 700), not
  `/tmp`. athena's `/tmp` is tmpfs with 3-day cleanup, and the gate may wait for
  approval longer than that. Temp mirrors for exploration may use `mktemp -d` under
  `/tmp`. Remove the staging dir and every mirror when the phase closes.
- Do not create beads. Record discovered work as `PROPOSED FOLLOW-UP:` notes on
  `beads-1.2`. Do not close the epic or any other bead.

## Planning findings (2026-12-15; recompute, because origin keeps moving)

**Corrections to the epic plan**

1. **`sase axe maintenance enter` does not persist.** It writes
   `~/.sase/axe/maintenance.json` with the PID of the short-lived CLI process. The next
   routine tick (every 15 s) sees that PID dead and clears the marker. See
   `clear_stale_maintenance` in `sase/axe/maintenance.py` and `_lumberjack_tick.py`.
   Maintenance also never stops `sase agent sync` or the inline publication in
   `sase stitch create`.
   - So the freeze below holds maintenance with a **live holder process** on each
     machine, by calling `sase.axe.maintenance.start_maintenance` from a process that
     stays alive.
   - It also adds a **fail-closed clone placeholder**, described under the freeze
     design.
2. **The Spotify command is `sase spotify podcasts list -j`.** The epic's
   `sase spotify podcasts -j -a` is a usage error. Names are at `.data.podcasts[].name`.
   Planning saw 29 shows with `complete: true`.

**What dev--agents holds**

The repo is `bbugyi200/dev--agents`. It is PRIVATE, has `main` only, its description is
"SASE agents sidecar repository for bbugyi200/dev", the wiki is disabled, and issues and
projects are enabled. `main` was `2dc80da` at planning, about 50 commits, and both
machines publish to it several times an hour.

- **Purge paths in history.** 17 run dirs and their pages:
  - `agents/bbugyi200.athena.research.60.{cdx--0,cdx--gate,cld,final,gem,grk,image,linker,mus}/`
  - `agents/bbugyi200.athena.research.61.{cdx,cld,final,gem,grk,image,linker,mus}/`
  - `prompts/202611/research.61.*.md` (8 files)
  - `sessions/bbugyi200.athena.research.60.cdx.md` and
    `families/bbugyi200.athena.research.60.cdx.md`

  These made 127 tip files at planning.

- **Session `1mq` was never published.**
  - No path in history names it, and there is no `users/.../hoods/1mq/`.
  - No outbox row names it.
  - The plan-named archive `prompts/202612/make_dev_repos_public.md` was never
    published.
  - The dev primary's history has no `SASE_AGENT=` footer naming any target. Only
    footers can rebuild a run from history alone, so archiving the local sources keeps
    `1mq` unpublished.
  - The drop list still covers `1mq` paths in case something publishes them before the
    gate.
- **No `files/objects/` path has ever existed in history.** So the captured-object audit
  has zero objects to judge. Re-check at gate time, and fail closed if any appear.
- **The shared `research` hood.** It has 34 runs at
  `users/bbugyi200/machines/athena/hoods/research/`, and 17 of them are targets.
  Removing them leaves:
  - 17 runs and 0 session containers
  - the `research.60` and `research.61` clan containers gone
  - 32 `wait` relationships and 1 `workflow_parent` relationship to filter

  `research.60.cdx--gate` has been stuck in the `active` state since 2026-11-08. It is a
  dead gate, not a live agent.

- **Show-name scan of every reachable blob.** Hits appear only in the research.60 and
  research.61 blobs, plus two `beads-2.3` blobs:
  - `agents/bbugyi200.athena.beads-2.3/chat.md`, blob `2a7975f4f0a4…`
  - `agents/bbugyi200.athena.beads-2.3/prompt_steps.json`, blob `bf6fb0ad09c2…`

  In both, the only hit is one generic word inside a sentence about tool warnings. They
  were judged **not leaks** and form the initial reviewed allowlist, keyed by full blob
  SHA. The same generic word also appears in many local instruction bundles, and those
  hits are not leaks either.

**Local sources (athena only)**

All of these belong to project `gh_bbugyi200__dev`:

- **Artifact dirs (22)** under `~/.sase/projects/gh_bbugyi200__dev/artifacts/ace-run/`:
  - research.60: `202611/08/20261108130811`–`…130818` and `202611/08/20261108131709`
    (the gate)
  - research.61: `202611/08/20261108132534` and `…132536`–`…132542`
  - 1mq: `202612/14/20261214205726` (`1mq--0`), `…210641` (`1mq--gate`), `…211023`
    (`1mq--1`), `…212802` (`1mq--gate-0`), and `…212858` (`1mq--mon`)

  Select them by `agent_meta.json` agent name, and use these lists only as a
  cross-check.

- **`~/.sase/revival_inputs/gh_bbugyi200__dev/ace-run/<month>/<day>/<ts>`** for those
  timestamps (18 exist).
- **Chats (45)** under `~/.sase/chats/202611/` and `202612/`:
  - 22 `gh_bbugyi200__dev-ace_run-{research_60_*,research_61_*,1mq__*}-*.md` files
  - 23 workflow chats `gh_bbugyi200__dev-tmp_<id>-*.md`

  The 15 `<id>`s come from the `workflow-tmp_<id>-*` files inside the target artifact
  dirs:
  - `261108_130948`, `131028`, `131113`, `131132`, `131214`
  - `261108_132717`, `132756`, `132858`, `132920`, `133029`, `134820`, `135931`,
    `140725`
  - `261214_205852`, `261214_211105`

- **Dismissed bundles (72 files)** in `~/.sase/dismissed_bundles/2026{11,12}/`. Bundle
  files are keyed by timestamp across all projects, so select them by their JSON
  `artifacts_dir` field equal to a target artifact dir, never by timestamp alone.
- **Output-artifact copies (16 dirs)** at
  `~/.sase/artifacts/agents/gh_bbugyi200__dev/<ts>` for target timestamps. These hold
  local copies of the leaking reports.

**Other machines and stores**

- apollo has no target sources. Its `research_60_*` and `research_61_*` chats belong to
  the job and love projects, so leave them alone. The mac has no dev project.
- Each of athena and apollo has exactly one dev--agents clone, at
  `~/.sase/projects/gh_bbugyi200__dev/repos/agents`. Nothing else clones it.
- The publication outbox (`agents-publication-outbox.json`) was empty on both machines.

**How sync behaves** (from the `sase/agents_sync/` sources)

- It never force-pushes, and it updates with `git pull --rebase --no-autostash`. A
  surviving old-history clone would replay the whole old history onto the rebuilt repo,
  so every old clone must be gone before the push.
- If the clone path exists but is not a git clone, `ensure_agents_clone` refuses with
  "agents sidecar path is not a git clone" instead of cloning.
- It clones under the flock
  `~/.sase/projects/gh_bbugyi200__dev/repos/.sase-agents-sync-clone.lock`.
- It syncs under `<clone>/.git/sase-agents-sync.lock`.

**Re-rendering is not byte-stable**

On the untouched tip, `render_browsing_payload` differs from the published bytes on 9
pages, from version and path drift such as link order. The consistency step must
therefore write **only** the pages it has to change.

A prototype of the step below, run on a filter-equivalent tree, gave:

- 17 runs removed and 0 `load_validated_publication` diagnostics
- the research hood at `run_count` 17 and `agent_session_count` 0
- 22 pages rewritten: root `README.md`, `users/bbugyi200/README.md`, the athena machine
  README, the research hood README, the 17 research.6s and research.6t agent READMEs
  that carry clan kinship links, and `prompts/202611/README.md`
- no remaining `research.60`, `research.61`, or `1mq` reference anywhere at the tip

## Implementation (coding agent)

### 1. Preconditions

1. No purge target is live. `sase agent list -a -j` on athena and on apollo must not
   show `1mq*`, `research.60*`, or `research.61*` as RUNNING or WAITING, and
   `sase agent show` must confirm this for each target. Stop and report if one is live.
2. Read `beads-1.1`'s notes for the gate pattern.
   `sase gate show custom-eb1f067e-6ba0-4884-a37a-af9deb6da974` is the template: an
   approve/reject gate, a show-verify action, a session follow-up, and no timeout.
3. Create `~/sase-purge-archive/staging/agents_purge/{tools,state,logs}` with mode 700,
   and `~/sase-purge-archive/dev--agents/` with mode 700.

### 2. Masking scanner (`tools/scan.py`)

Write a Python script that:

- reads the names in memory from `sase spotify podcasts list -j`, and exits non-zero
  unless the result is `ok` and `complete`
- matches each full name and each name with a leading "The " removed, case-insensitively
  as substrings
- prints only `show#K` labels, blob SHAs, paths, and masked context (`<<SHOW#K>>`)

Modes:

- `blobs GIT_DIR`: every reachable blob via `rev-list --all --objects` and
  `cat-file --batch`
- `files PATH…`
- `context GIT_DIR BLOB` and `window GIT_DIR BLOB`: about ±160 characters around each
  match, masked

Label numbers depend on list order, so judge by masked context and allowlist by **full
blob SHA**. Keep the allowlist (blob SHAs plus a one-line verdict, no names) at
`state/reviewed_blobs.txt`.

### 3. Archive the local sources (athena)

Move every source listed under "Local sources" into `~/sase-purge-archive/dev--agents/`,
preserving each `$HOME`-relative path.

- Enumerate the sources programmatically and assert the cross-check counts (22 / 18 / 45
  / 72 / 16). If a count differs, explain it before moving anything.
- Write `~/sase-purge-archive/dev--agents/MANIFEST.txt` listing the source and
  destination of each move (paths only). Bryan can restore any item with `mv`.

Then:

1. Run `sase agent index rebuild` and `sase agent archive rebuild-index`. Run
   `sase agent index gc` if `verify` still reports stale rows.
2. Verify that `sase agent show <target>` no longer resolves any target, that
   `sase agent list -a` lists none, and that `sase chat list` and
   `sase agent index verify` run clean apart from known pre-existing issues.
3. Rescan the remaining dev-scoped local sources with `scan.py files`:
   - the `gh_bbugyi200__dev-*` files in `~/.sase/chats/2026{11,12}`
   - `~/.sase/revival_inputs/gh_bbugyi200__dev`
   - the dev `ace-run` artifacts
   - `~/.sase/artifacts/agents/gh_bbugyi200__dev`

   Every remaining hit must be a judged non-leak. Record path counts only.

This step is local and reversible, so it runs before the gate. Carry-over keeps the old
repo's research hood publishable meanwhile, because the old repo still holds the target
files.

### 4. Rebuild tooling (`tools/rebuild.sh` plus `tools/consistency.py`, deterministic)

`rebuild.sh OUT_DIR` does the following:

1. Mirror-clone `git@github.com:bbugyi200/dev--agents.git`, record the base SHA `B` of
   `main`, and fail if there is any ref other than `refs/heads/main`.
2. Build the drop list from `git log --all --format= --name-only`. These regexes use `T`
   for `(research\.6[01]|1mq)`:
   - `^agents/bbugyi200\.[^./]+\.T(\.|--|/)`
   - `^(sessions|families)/bbugyi200\.[^./]+\.T((\.|--)[^/]*)?\.md$`
   - `^prompts/[0-9]{6}/(T((\.|--)[^/]*)?|make_dev_repos_public(_[0-9]+)?)\.md$`
   - `^users/[^/]+/machines/[^/]+/hoods/1mq/`

   **Abort** if any path matches `^files/objects/`. That needs the epic's step-4 audit,
   which today has nothing to audit.

3. Run `git filter-repo --invert-paths --paths-from-file <list> --prune-empty always` on
   a fresh non-bare clone of the mirror.
4. Run `consistency.py` on that worktree, under sase's own interpreter
   (`$(head -1 $(command -v sase) | cut -c3-)`, which is
   `~/.local/share/uv/tools/sase/bin/python` on athena), then commit as
   `chore(agents): drop purged runs from the athena research hood`.

   `consistency.py`, as validated by the prototype:
   1. Read every owner manifest with `v2_manifest_io.read_all_owner_manifests`. For each
      hood, read the snapshot with `v2_snapshot_io.read_hood_snapshot` at
      `publication_validation.snapshot_path`. Do not call `load_validated_publication`
      before the edit: the snapshot still names files that filter-repo removed.
   2. Classify each run as a target when its local name matches
      `^(research\.6[01]|1mq)(\.|--|$)`. If a whole hood is targets, delete its manifest
      entry; this is the `1mq` hood case. If a target hood is only partly targets,
      abort.
   3. Otherwise use `dataclasses.replace` on the snapshot:
      - keep the non-target runs
      - keep containers with their target members removed, and drop containers left
        empty
      - drop relationships whose `source_run_id` is a target or whose target's
        `source_run_id` or `global_name` is a target
      - recompute `structural_ancestors` as the sorted set of
        `globalize_agent_name(a, owner)` for `a in agent_name_ancestors(run.local_name)`
        over the kept runs, using the helpers in `_publication_snapshot_hood`
   4. Run `validate_snapshot`, then write
      `v2_io.v2_json_bytes(snapshot.to_json_dict())`.
   5. Replace the manifest entry: `digest = v2_io.content_digest(bytes)`,
      `run_count = len(runs)`, and `agent_session_count` = the number of containers
      whose kind is `session` or `family`. Write the manifest with `v2_json_bytes` at
      `owner_manifest_path`.
   6. Run `load_validated_publication(worktree)`. It must return **0 diagnostics**.
   7. Call
      `build_bead_page_links(snapshots.values(), primary_root=<dev primary checkout from sase repo list --json>, project="dev")`.
      Then call
      `render_browsing_payload(manifests, snapshots, commit_url_base=publication_planning._commit_url_base("git@github.com:bbugyi200/dev.git"), commit_repo_name="dev", bead_links=…)`.
   8. Write a rendered page only if it differs from the file on disk **and** it is one
      of:
      - root `README.md`, `users/<u>/README.md`, or `users/<u>/machines/<m>/README.md`
        for a changed owner
      - a file under a changed hood's directory
      - an existing page whose bytes match `research\.6[01]|1mq`

      Rewrite `prompts/<YYYYMM>/README.md` with
      `prompt_archive.index.render_prompt_month_index(month_dir)` only for months that
      lost a prompt file. Print the written paths to `state/`.

`verify.sh OUT_DIR` writes a report of counts and paths only, to
`state/verify_report.txt`. Every check must PASS:

- (a) No commit in rebuilt history touches a drop-regex path, and none has a
  `files/objects/` path.
- (b) `scan.py blobs`: every hit blob's full SHA is in `reviewed_blobs.txt`.
- (c) `~/go/bin/gitleaks detect --source <clone> --log-opts=--all` is clean. Check
  `--help` for the flags.
- (d) `git diff --name-status B T` has only `D` entries that are drop-list paths, and
  only `M` entries in the set `consistency.py` wrote. There are no `A` entries.
- (e) `load_validated_publication` on `T`'s worktree returns 0 diagnostics.
- (f) No derived page at `T` matches `research\.6[01]|1mq`. Derived pages are
  `README.md`, `users/**`, `agents/*/README.md`, `sessions/*`, `families/*`, and
  `prompts/*/README.md`.

  Raw run content is exempt. Once the `beads-1` hood is published, its `chat.md`,
  `prompt.md`, and `prompt_steps.json` will name these runs, and that is expected.

- (g) The report records old and new commit counts, dropped commits, the deleted-path
  count, and the count of history blobs that still name `research.60`, `research.61`, or
  `1mq`. Those come from old snapshot, README, and manifest versions and from
  transcripts, and the publish phase needs the count.

Run `rebuild.sh` twice from the same origin SHA and confirm that the same `T` results,
which proves determinism. For each new show-name hit, judge it with `scan.py window`,
add judged non-leaks to the allowlist, and stop and report any real leak.

### 5. Freeze tooling (`tools/holder.py`, run per machine under sase's interpreter)

`holder.py --machine M --release-file F --deadline 1800`:

1. Call `start_maintenance("dev--agents purge (beads-1.2)")` from its own PID.
2. Take the clone-lock flock and hold it.
3. Take the sidecar-lock flock `<clone>/.git/sase-agents-sync.lock`, waiting up to 120
   s, which also waits out any in-flight sync.
4. `git fetch origin`, then require a clean clone with 0 commits ahead of `origin/main`.
   On failure, print `ABORT` and undo.
5. `mv` the clone to `~/sase-purge-archive/dev--agents/clones/<M>-<UTCstamp>/agents`.
6. Create a placeholder **regular file** at the clone path. Its text says a purge is in
   progress and names `beads-1.2`. Then print `FROZEN`.
7. Keep holding until F exists or the deadline passes.

On release, the holder:

- removes the placeholder only if F contains `unfreeze`
- moves the clone back only if F contains `restore`
- clears maintenance only if the marker's PID is its own, then releases the locks and
  exits

The placeholder makes every sync, prompt-archive publish, or TUI artifact-ref sync fail
closed. A clone attempt fails because the path is occupied, and a sync refuses because
the path is "not a git clone". Queued requests stay in the outbox and publish to the
rebuilt repo after the unfreeze.

- On apollo, copy `holder.py` with `scp` into the same staging path (mode 700). Start it
  with `ssh apollo 'nohup setsid <py> holder.py … >log 2>&1 &'`. Poll the log for
  `FROZEN` and release by writing F over ssh.
- While frozen, `sase axe maintenance status` must report active on both machines.
- If the deadline passes, the holder clears maintenance but leaves the placeholder,
  which is fail-closed.

### 6. Cutover command (`tools/cutover.sh [--dry-run]`) — the gate's approve command

The gate command prints exactly one JSON summary on stdout and sends everything else to
`logs/`.

1. **Rebuild and verify** from the current origin into a fresh `run<N>` dir with
   `rebuild.sh` and `verify.sh`. If any check fails, print
   `{"status":"failed","stage":"verify",…}` and exit non-zero.
2. **Drain.** Run `sase agent sync -p dev` on athena, then on apollo
   (`ssh apollo zsh -lc '…'`). Require no outbox row naming a target on either machine.
   Rows for other hoods are allowed.
3. **Quiet window.**

   > [!decision] busy_agents = proceed Wait up to 15 minutes, polling every 30 s, for no
   > RUNNING `+dev` agent on either machine. Gate turns, monitors, and `beads-1.*` are
   > excluded. Then continue either way, and record in the summary which agents were
   > running.

   > [!decision] busy_agents = strict Wait up to 15 minutes, with the same exclusions.
   > If the window never comes, print `{"status":"failed","stage":"busy",…}` and exit
   > non-zero before freezing.

4. **Freeze.** Start the holders on athena and apollo and wait for `FROZEN` from both.
   If either reports `ABORT` or times out, release both with `restore` and fail at stage
   `freeze`.
5. **Re-check origin.** Run `git ls-remote` for origin `main`.
   - If it differs from the base `B`, origin is now stable, so run `rebuild.sh` and
     `verify.sh` again inside the freeze.
   - If a new hit blob is not in the allowlist, or any check fails, release with
     `restore` and fail at stage `reverify`.
6. **Outward**, skipped under `--dry-run`, in order:
   1. `gh repo rename dev--agents-prepurge -R bbugyi200/dev--agents --yes`
   2. `gh repo edit bbugyi200/dev--agents-prepurge --description "PRIVATE pre-purge archive of bbugyi200/dev--agents (history before the 2026-12 Spotify-data purge). Keep private."`
   3. `gh repo create bbugyi200/dev--agents --private --description "SASE agents sidecar repository for bbugyi200/dev" --disable-wiki`
   4. `git -C <rebuilt clone> push git@github.com:bbugyi200/dev--agents.git <T>:refs/heads/main`

   If the rename fails, release with `restore` and fail at stage `rename`.

   If any later step fails, **keep the freeze**: do not release, so the placeholders
   stay. Write `state/partial.json` with the completed steps. Print
   `{"status":"partial",…}` with the exact manual recovery commands, then exit non-zero.
   Recovery is one of:
   - retry the create and push
   - rename `dev--agents-prepurge` back to `dev--agents`, then release with `restore`

7. **Verify remote**, also skipped under `--dry-run`:
   - `git ls-remote git@github.com:bbugyi200/dev--agents.git refs/heads/main` equals
     `T`, and it is the only head
   - `gh repo view … --json visibility` reports PRIVATE for both the new repo and
     `-prepurge`
8. **Unfreeze.** Under `--dry-run`, release with `restore`. Otherwise:
   1. Release with `unfreeze`. The old clones stay archived.
   2. Run `sase agent sync -p dev` on athena, then on apollo. Each run re-clones the
      rebuilt repo and publishes only fast-forward commits.
   3. On each machine, confirm that `origin/main` descends from `T` and that
      `git log --name-only origin/main` has no drop-regex path.
   4. Confirm `sase axe maintenance status` is not active on either machine.
9. Print
   `{"status":"ok", "base":B, "tip":T, "dropped_commits":…, "deleted_paths":…, "clones_archived":[…], "running_agents_seen":[…]}`.

**Dry run.** Run `cutover.sh --dry-run` end to end before staging. It exercises the real
freeze and `restore` on both machines for a minute or two. Afterwards confirm:

- both clones are back and git-clean
- maintenance is inactive and no placeholder remains
- the dry run's rebuilt `T` passed every check

### 7. Stage the gate (`/sase_gate`)

Use one custom gate, `approve OR reject`, with no timeout. Release the workspace,
following `beads-1.1`'s template.

- **Title:** "Purge dev--agents: archive original, recreate, push filtered main".
- **Notes:**
  - base `B` and rebuilt `T`, which the command recomputes and re-verifies if origin
    moves
  - the dropped and remaining commit counts
  - the deleted-path count and the purged run names (run names are not library data)
  - that session `1mq` was never published
  - that there are 0 captured objects
  - the allowlisted non-leak blob count
  - the freeze mechanism and the `busy_agents` choice
  - the exact four outward commands
  - that the TUI will no longer show `1mq` or `research.60`/`research.61`, and `1mq`
    cannot be resumed
- **Action** `show_verify`: prints `verify_report.txt`.
- **approve**: runs `cutover.sh`. Its follow-up prompt (the next session member) does
  the post-gate steps below. On `failed` it diagnoses, restores the freeze if anything
  is left, and restages with the same script. On `partial` it resolves the recovery
  first. Never re-run outward commands outside a gate.
- **reject** (feedback required): the follow-up records a note and leaves `beads-1.2`
  open. The local archive stays, and `MANIFEST.txt` documents the restore.

The coder then ends its turn through `/sase_final`. It does not close `beads-1.2`.

## Post-gate (approve follow-up member)

1. Read the gate's JSON output and `logs/`, and re-run the step 6.8 confirmations on
   both machines.
2. `sase agent sync -c -r -j -p dev` is clean on athena and apollo: ahead and behind are
   0, and there are no quarantine diagnostics. For outbox rows retired or quarantined
   during the freeze, use `sase agent sync -p dev -t` or `-q` as the CLI help describes.
3. Delete any `refs/sase/recovery/*` in both new clones.
4. Re-run `scan.py blobs` on a fresh mirror of the new origin. Only allowlisted blobs
   may hit.
5. Remove `~/sase-purge-archive/staging/agents_purge/` and all `/tmp` mirrors. Keep
   `~/sase-purge-archive/dev--agents/`.
6. Run `sase bead epic-symbols beads-1.2`. None were registered at planning.
7. Add `beads-1.2` notes covering:
   - the old and new tip SHAs and the commit counts
   - the purged run names
   - that 0 objects were purged
   - the archive locations: `MANIFEST.txt` and the clone dirs
   - the clones replaced: one on athena and one on apollo, none on the mac
   - the allowlisted non-leak blob SHAs as prefixes
   - the count of history blobs still naming the purged runs, so the publish phase
     expects them
8. Add these `PROPOSED FOLLOW-UP:` notes:
   - `sase axe maintenance enter` records the CLI's own PID, so the next tick clears it
     as stale.
   - The epic's Spotify command must be `sase spotify podcasts list -j`. This one is for
     beads-1.3.
   - `render_browsing_payload` output is not byte-stable across SASE versions and paths,
     which churns about 9 pages per re-render.
9. Close: `sase bead close beads-1.2 --note "<what was verified>"`.
10. Tell Bryan in the final response:
    - session `1mq` no longer appears in the TUI and cannot be resumed
    - plan and bead links to its `@agent:` pages, including `beads-1`'s `created_by`
      session page, now point at missing pages
    - the private `dev--agents-prepurge` keeps everything

## Verification summary

- `verify_report.txt` checks (a)–(g) all PASS, both on the dry run and inside the gate.
- After the gate:
  - the remote `main` is `T` or a fast-forward descendant
  - the new repo and `-prepurge` are both PRIVATE
  - each machine has one clone, on the new history, with no drop-regex path
  - sync check is clean, maintenance is inactive, and no placeholder remains
- The local target sources are under `~/sase-purge-archive/dev--agents/`, and no SASE
  command resolves any target.
- No followed-show name appears in any note, commit, file, or reply.
