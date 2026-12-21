---
tier: tale
title: Land evidence links by making the resolver verify real clones
goal:
  On the real dispatch host, sase artifact resolve gives pushed documents and commits
  verified links inside sase-bob's time limit, the remaining dev-1f gaps are closed, and
  epic dev-1f is closed.
size: medium
proposed_by: bbugyi200.athena.dev-1f.land
proposed_with: claude/opus
bead: dev-1f
create_time: 2026-12-21 17:21:32
status: wip
---

- **PARENT:**
  [202612/agent_evidence_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)
- **BEAD:**
  [dev-1f](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1f/README.md)

# Land evidence links: make the resolver verify real clones, then close dev-1f

## Context

This tale finishes epic `dev-1f` (`plan:202612/agent_evidence_links.md`). All five
phases are closed and their commits are on each repo's default branch:

| Repo     | Commits                                                                       |
| -------- | ----------------------------------------------------------------------------- |
| sase     | `0e140835f4` (resolver)                                                       |
| bob-cli  | `2b948187` (stored links and `bob agents relink`)                             |
| sase-bob | `3c95e00` (harvest), `8acf93c` (`sase bob evidence relink`), `c672a8a` (docs) |
| research | `3941b8a` (index rows)                                                        |

Storing and rewriting links in bob-cli works. The land agent built bob-cli master and
ran a round trip on a scratch vault. Links were stored, a replay changed nothing, a
stale index was skipped, and an `http:` URL was stored as text. The focused sase-bob
suites also pass.

The sase resolver does not work on the real dispatch host. The land agent ran the
installed resolver (sase `8b050c90ac`) read-only with `-p dev`:

| Evidence                                                          | Expected       | Actual                                                             |
| ----------------------------------------------------------------- | -------------- | ------------------------------------------------------------------ |
| a published `research:` report in dev's own sidecar               | `linked`       | `unverified` / `no_remote_tip`                                     |
| a published `plan:` file in dev's own sidecar                     | `linked`       | `unverified` / `no_remote_tip`                                     |
| `plan:202612/definitely_not_here.md`                              | `missing`      | `unverified` / `no_remote_tip`, with a dead URL                    |
| pushed sase commit `0e140835f47d9e465b7bc7a3f640f3c50cf5cfd5`     | `linked_other` | `missing` / `absent`                                               |
| pushed sase-bob commit `8acf93c7002c7793f4e6e4e3f8a00fe1f61dec44` | `linked_other` | `missing` / `ambiguous`, or `text` / `internal_error` on a timeout |
| `bead:dev-1f`, after a commit in the same batch                   | `linked`       | `unverified` / `no_hosted_url`                                     |

Each batch took 10.6 to 11.4 seconds, which is over sase-bob's 10-second limit. If the
batch had finished, bob would have written `not found` beside real, pushed commits.

## Root causes

1. **No default branch.** `default_tracking_tip` accepts only a symbolic
   `refs/remotes/origin/HEAD`. 16 of the 23 hosted research and plans clones on the host
   have `refs/remotes/origin/main` but no `origin/HEAD`, including both of dev's. The
   tests miss this because their fixture runs `git remote set-head`.
2. **An exhausted budget reads as absence.** Once the deadline passes, `run_git` refuses
   every command with exit code 128. `check_project_commit` then has no remote for the
   repo, skips it without marking the result uncertain, and reports `absent`. A network
   timeout raises `SddGitCommandTimeout`, which becomes `text` / `internal_error`. The
   epic requires `unverified` for both.
3. **Fetches run one at a time.** In the land agent's trace, looking up a sase commit
   from dev fetched 16 clones in sequence, at about 0.45 seconds each, before it reached
   the sase clone, which already had the commit.
4. **One repo counts as several hits.** sase-bob is its own project and also a linked
   repo of sase. The cross-project search counts both and calls the commit ambiguous.
5. **sase-bob never passes `-t`.** The resolver's own 8-second deadline plus startup
   time exceeds sase-bob's 10-second kill, so the whole batch is lost. When the harvest
   budget shortens the call further, the resolver does not know.

## Rules

- Open each repo with `/sase_repo` (`sase`, `bob-cli`, `sase-bob`, `research`). Work
  only under the printed path, and read that repo's `AGENTS.md` first.
- The epic's rules still apply. Agent text stays inert, link failures never block a
  write, and no run state changes. Never write Bryan's live vault, and never edit
  `sase/memory/`. Use Conventional Commits. Do not edit bob-cli's `Cargo.toml` version
  or `CHANGELOG.md` (`decisions:bob-cli-releases-ride-a-daily-train`).
- The JSON contract stays at `schema_version` 1 with the same fields and statuses.
- Run `just check` through `sase tool run check`. Do not run `check-full`
  (`decisions:check-full-is-explicit`).

## Step 1: Fix the resolver (sase)

Files: `src/sase/sdd/evidence_resolution.py`, `evidence_resolution_documents.py`,
`evidence_resolution_commits.py`, `evidence_resolution_git.py`, and
`tests/main/test_artifact_cli_resolve.py`.

1. **Default branch.** Find the tip from the clone's existing remote-tracking refs, in
   this order: the `origin/HEAD` target, `origin/main`, `origin/master`, then the only
   `origin/*` branch if there is exactly one. Otherwise return no tip. Never write
   `origin/HEAD` into a clone.
2. **"Not checked" is never "absent".** Give git probes one shared wrapper that
   separates a real negative answer from a command that was refused for budget or timed
   out.
   - Any repo that could not be checked makes the item uncertain.
   - An uncertain document is `unverified` with its current URL. An uncertain commit is
     `unverified` with no URL, so sase-bob keeps the plain text.
   - `missing` is allowed only when every candidate repo was checked at a fresh tip.
3. **Local first, then fetch in parallel.**
   - First settle everything that needs no network: text, `local_only`, agent and bead
     refs, and any document or commit already visible at a local remote-tracking ref.
   - A commit contained in any project's remote-tracking refs is settled without a
     fetch, because its SHA identifies it.
   - Only the remaining items fetch. Fetch the run's project first, then the other
     projects' candidate clones concurrently (at most 8 at once). Fetch each clone at
     most once per batch, within the deadline.
   - A cross-project document still needs every candidate checked at a fresh tip,
     because two projects can hold the same path.
4. **Count repositories, not listings.** Collapse hits that share a remote and a SHA. If
   the run's project lists the repo, the status is `linked`. Otherwise it is
   `linked_other`, labelled with the project whose primary repo it is, or else the first
   project by key. Two different remotes stay `ambiguous`.
5. **Unused public symbols.** `just _lint-symvision` reports `EvidenceResolver`,
   `default_tracking_tip` and `path_at_tip` (epic note #1). Make them private, drop
   `EvidenceResolver` from `__all__`, and update the test import, as `b1f2fd86fd` did.
   Do not add whitelist entries.

**Tests.** Add a case for each root cause:

- a clone with `origin/main` and no `origin/HEAD` gives `linked`, and gives `missing`
  for an absent path;
- a clone with no usable origin branch gives `unverified`;
- an exhausted budget and a raised `SddGitCommandTimeout` give `unverified`, for a
  document and for a commit;
- a pushed commit in another project's clone resolves with no network call;
- the same repo listed by two projects gives one `linked_other` hit with the owning
  project's label, while two different remotes stay `ambiguous`;
- a bead ref after a slow commit in the same batch is still `linked`;
- each clone is fetched at most once per batch.

**Known check failure.** If `sase/repos/linked/sase-bob` is absent, symvision also
reports five sase-bob URI pragma errors. `dev-10` tracks those. Any other finding
belongs to this work.

## Step 2: Fix the callers (sase-bob)

1. **Pass the deadline.** `SaseClient.resolve_evidence` passes `-t` with the call
   timeout minus 3 seconds for startup, and at least 1 second. A slow batch then returns
   partial results instead of being killed.
2. **Keep indexes aligned.** `resolve_evidence` drops empty strings before the call, but
   callers match results by position. Send every string as given.
3. **Never lose a verified link to an outage.** In `relink.py`, a stored `linked` or
   `linked_other` suffix stays when the new answer is `unverified`. Leave that entry out
   of the write and the diff. A checked `missing` still replaces it, as the epic
   planned.
4. **Docs.** In `docs/bob-contracts.md`, the research link sits between "sends the
   verified items as objects:" and its JSON block. Move it to the end of that section.
   Describe the `-t` value there, and the outage rule in `docs/commands.md`.

**Tests.** Cover the `-t` value for a full and a shortened budget, an empty string in
the middle of a list, and a dry run and a write where an outage leaves a pinned link
alone.

**Test setup.** Run the suite against the opened sase source and its matching Rust core
(`SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH`). With that pairing the land agent saw 11
`test_harvest.py` research failures, all caused by the missing `research_swarm`
provider. `dev-15` tracks those. Installing `sase-research-artifacts` from source, as
`dev-15` describes, should clear them.

## Step 3: Repair the help text and docs (bob-cli)

1. `relink_command()` in `src/native/agents/cli.rs` has literal `+` signs and runs of
   spaces inside its `long_about` text, left over from a diff. Rewrite the string and
   regenerate `docs/reference/cli/agents.md` with `just docs-gen`.
2. Add a test that the `relink` long help contains no `+` followed by spaces.
3. In `docs/agents.md`, add one sentence beside the evidence-link prose that links the
   study as design background:
   `https://github.com/bbugyi200/dev--research/blob/main/202612/agent_evidence_link_resolution/agent_evidence_link_resolution.md`.

Run `just check` and `just docs-check`. The only known docs failures are the word
budgets for `plugin-apis.md` and `bob-navigation-hotkeys.md`, which `dev-b` tracks.

## Step 4: Finish the public research links

Read `public_research_links.md` with `/sase_memory_read` and follow it. The index
already has headings for both repos, so the routes to them are what is missing:

- a `Public background:` bullet in the bob-cli README and in the sase-bob README, each
  linking its own index heading;
- a bob-cli bullet and a sase-bob bullet in the dev README's "Public repository
  research" section.

Run that note's checks, including the heading slugs. `dev-o` still owns the separate
`bob_sase_agent_loop` study. Do not start it.

## Step 5: Prove it on the real host

Run the edited sase checkout's CLI, not the installed one, with `-p dev -j` on the six
items in the Context table, in one batch. Repeat the run once.

- Every item has its expected status. Linked documents are pinned to a 40-character SHA.
- Each run finishes in under 7 seconds of wall time, including startup.

This is read-only apart from updating remote-tracking refs, which is how the command is
designed to work. Then run the sase-bob relink path against a scratch `BOB_DIR` with a
bob binary built from bob-cli master: a dry run, a write, and a second write that
reports no changes.

If any expected status is wrong, fix it before going on. Do not close the epic on unit
tests alone.

## Step 6: Stage the install gate

Global installs are human-only (`decisions:global-install-is-human-only`). Use
`/sase_gate` to stage one gate with an install option that runs `sase update` and a
reject option. Do not wait for it. It is published after this turn's commits land, so it
installs them.

The gate notes state:

- **What it installs.** This work in sase and sase-bob, plus `sase bob evidence relink`.
  The host has sase-bob `f6e5ada`, which predates that command.
- **What it does not install.** bob needs `2b948187` or later, which arrives with its
  daily release train. The host has `0.10.0+126.g3a27186`. Until then, evidence stays
  plain text.
- **Bryan's checks once both are live:**
  1. Run `sase bob evidence relink -A -n`, read the diff, then run
     `sase bob evidence relink -A`.
  2. On the laptop, open an agent note whose project the laptop does not register. Its
     research link opens on GitHub.
  3. With community plugins disabled, the same link is still clickable.
  4. Against a scratch `BOB_DIR`, `bob agents update` with an `http:` link object stores
     plain text.

After an install, the follow-up agent repeats Step 5's resolver batch with the installed
CLI and reports the result. It changes nothing and never runs relink on the live vault.
Declare a `failed` branch that diagnoses a failed update. `dev-1h` describes an sccache
fault that broke an earlier one.

## Step 7: Close the epic

Do this in the same turn as the final code. It does not wait for this work's commit,
push, CI result or gate.

1. Run `sase bead epic-symbols dev-1f`. It listed no entries at planning time. Resolve
   any that appear.
2. Close the epic with `sase bead close dev-1f --note "<verification>"`. Say what Step 5
   proved, and include this triage, which the land agent has already recorded:
   - `dev-1f.1` #1 (sase-bob URI pragmas): added to `dev-10`.
   - `dev-1f.2` #1 (decision record): filed as `dev-1k`.
   - `dev-1f.2` #2 (docs word budgets): added to `dev-b`.
   - `dev-1f.4` #1 (135 suite failures): a test-setup mismatch, added to `dev-15`.
   - `dev-1f.5` #2 (gate and docs links) and epic note #1 (symvision): done here.
3. Run `just symvision` in the sase checkout.
4. Set `status: done` in the frontmatter of `plan:202612/agent_evidence_links.md`, at
   the PLAN path that `sase bead read dev-1f` shows.

`dev-1f` has no `parent_bead`, so there is no parent to return or close. Never use
`--force` to get past a refused close. Finish through `/sase_final` with a commit
decision for every changed repo.
