---
tier: epic
title: Show a Bob task's research reports on its bead
goal: 'When a Bob task links to a research report that another agent wrote, its bead
  names the report on the row it already shows, and `sase artifact read -p <project>
  <ref> "<why>"` opens that report from a fresh workspace of any project. No bead lists
  its own report, no public bead names a private one, and no dispatch is held or failed
  by a lookup.

  '
phases:
  - id: reader
    title: Read a report from any project (sase)
    depends_on: []
    size: medium
    description:
      "reader: add `-p/--project` to `sase artifact read`, `show`, `path`, and `open`;
      fall back to SASE's hidden sidecar clone when a document is missing; accept
      project names that leftover folders make ambiguous today; and audit reads of
      another project's report without publishing a link for them."
  - id: address
    title: Send each linked report's address (bob-cli)
    depends_on: []
    size: medium
    description:
      "address: add an optional `report` object (title, captured, agent, repo) to every
      link target in `bob agents requests` that is an agent report's note or its reading
      task. The address comes from the saved source record. Additive JSON, no schema
      bump."
  - id: backfill
    title: Fill in addresses for older reports (bob-cli)
    depends_on: []
    size: small
    description:
      "backfill: extend `bob ref recatalog` to save the Git remote, path, and commit of
      an older report when its original file is still on this machine and matches the
      saved copy. Agents only build and test it; Bryan runs it on the vault."
  - id: rows
    title: Report rows in Linked Tasks (sase-bob)
    depends_on:
      - reader
      - address
    size: medium
    description:
      "rows: turn a linked report into one confirmed Linked Tasks row, leave out reports
      the bead's own agents wrote, count private reports on public beads without naming
      them, apply the same rules to late links, and add the reading rule to the bead."
  - id: words
    title: The same words inside the task text (sase-bob)
    depends_on:
      - rows
    size: medium
    description:
      "words: add `(report in <project> · research:<path>)` after a confirmed report's
      link in the Bob Task text, teach the live-update comparison to ignore those words,
      and raise the renderer version so that no running agent is interrupted by the
      change."
  - id: rollout
    title: Prove it on two real tasks, install, and link the research
    depends_on:
      - words
      - backfill
    size: small
    description:
      "rollout: preview the two acceptance tasks with the landed code, time the lookup,
      add the public research links to the sase-bob docs and the research index, and
      propose any reinstall that this machine needs through a gate."
decisions:
  unaddressed_reports:
    ask: On a public bead, keep today's row for a report that has no saved address?
    default: true
    why:
      Hiding them would drop 25 of the 32 waiting links; the backfill shrinks this gap.
    answer: true
  private_cross_project:
    ask: May a private bead name a private report that belongs to another project?
    default: true
    why: Linked tasks already work this way on private beads.
    answer: true
  show_saved_commit:
    ask: Also show the commit that Bryan's saved copy of the report came from?
    default: false
    why:
      The reader opens the latest version and already warns when a report is superseded.
    answer: false
  authorless_reports:
    ask: What should a bead do with a linked report that has no recorded author?
    choices:
      hide_likely_own:
        Hidden if the link is incoming, unlabelled, and filed after dispatch
      always_show: Always gets a row, so a bead may sometimes list its own report
    default: hide_likely_own
    why: All 61 report links found so far have an author, so this is only a safety net.
    answer: hide_likely_own
  embeds:
    ask: Should an embed such as ![[note#^ref]] on a task count as a link to the report?
    default: false
    why: Only one open task has such an embed.
    answer: false
proposed_by: bbugyi200.apollo.dev-2z.plan
proposed_with: claude/opus
parent_bead: dev-2z
decided_by: reviewer
decided_via: tui
create_time: 2026-12-27 22:19:00
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_task_report_links.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/bob_task_report_links.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                   | Why                                                                             |
| ------------ | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| derives-from | [research:202612/bob_task_report_links/bob_task_report_links__final.md][1] | Lead report whose recommended solution and requirement changes this epic builds |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/bob_task_report_links/bob_task_report_links__final.md

<!-- sase:links:end -->

# Plan: Show a Bob task's research reports on its bead

## Context

This epic delivers bead `dev-2z` (`sase_bob.md#^auto-link-ref-bob-tasks`). It follows
the lead report,
`research:202612/bob_task_report_links/bob_task_report_links__final.md`, whose verdict
is **build it, but small**: put two extra facts on a row the bead already shows, and
make the audited read able to open them.

What an agent will see (the example is invented):

```text
Linked Tasks

Other tasks, for context. They are not part of this one.

this task — mentions → “Where the cache goes stale”
  report in atlas · research:202611/cache_age/cache_age.md

this task — depends on → “Collect another trace”
  ready · bead:app-42
```

### Requirement changes adopted from the report

These are the baseline. Do not reopen them.

1. **A readable reference, not a stored graph link.** The audited read already records
   who used a report, and a stored `research:` link cannot say which project it means.
2. **Links to a ref note count too,** not only links to its reading task. The same
   report gets one row.
3. **Use the address Bob saved. Never search by name.** Two projects already have
   different reports at the same path.
4. **Leave out reports that this bead's own agents wrote.** They are 53 of the 61 report
   links on dispatched tasks. After a redo, the earlier bead's report does count.
5. **A public bead names a report only if the report's repository is public.**
6. **The reader comes first.** Today the reference often fails to open.

Fixed scope: no new vault syntax, no new setting (`bob_sase.linked_tasks.enabled` covers
all of this), no highlights or other private vault text, no change to `sase-core`.

### Checked against the code

| Claim                                          | Result                                                                                                                                                                                     |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `sase artifact resolve -p sase` fails          | Confirmed, also for `dev`. `~/.sase/projects/sase` and `~/.sase/projects/dev` hold only goal files, yet they collide with the real projects' names. Keys such as `gh_sase-org__sase` work. |
| A same-project read fails in a fresh workspace | Confirmed. It resolved as `missing` until the research repository was opened.                                                                                                              |
| One resolver call per bead is enough           | Confirmed, even across projects. An item written `sase research:<path>` resolves in `sase` while `-p` names another project. It took 2.3 seconds.                                          |
| Own reports can be recognized by author        | True, but **not by a bead ID prefix**. Real authors include `sase-261`, `sase-264.final`, `research.bob-cli-16u.final`, and `1po`. See the rule in `rows`.                                 |
| The read log can take a new field              | Yes. The Rust query ignores unknown fields, so no `sase-core` change is needed.                                                                                                            |

### Rules that govern this work

- sase `decisions:machine-link-writes-off-primary`: the hidden clone at
  `~/.sase/projects/<key>/repos/<role>` is the host's own copy. Never write to a primary
  checkout's nested clone.
- sase `decisions:project-labels-never-keys`: people and agents see `sase`, never
  `gh_sase-org__sase`.
- sase `decisions:corpus-before-mechanism`: the reason this stays small.
- bob-cli `decisions:reference-sources-are-preserved-write-once`: `source.md` never
  changes; `code.json` may gain fields.
- bob-cli `decisions:task-text-stays-live-on-its-bead`: only a change to what the task
  asks for reminds an agent, and a changed renderer needs a new `RENDERER_VERSION`.

### For every worker

- Open the repository your phase names with `/sase_repo`, read its `AGENTS.md` when it
  has one, and work only in the printed path: `sase` and `bob-cli` by project name,
  sase-bob as `gh:bobs-org/sase-bob`.
- **Never edit vault files.** Read-only `bob` commands are fine. Tests use made-up
  vaults.
- These repositories are public. Use invented names such as `atlas` in code, tests,
  docs, and commit messages. Never put a `research:` reference to a real report in their
  docs.
- Run `sase tool run check` in the repository you changed, never a raw `just check`.
- Bead `dev-31` (recursive task snapshots) is being planned at the same time and touches
  the same sase-bob files: `linked_tasks.py`, `linked_section.py`, and
  `linked_copies.py`. Pull first. If its work has landed, add report facts to its rows,
  and never follow links out of a report.

## reader: Read a report from any project (sase)

Main files: `src/sase/main/parser_artifact_query.py`,
`src/sase/artifact_cli/{references,read,show,path,open}.py`,
`src/sase/artifact_ref_context.py`, `src/sase/artifact_read_log.py`,
`src/sase/_project_display_snapshot.py`, and `docs/reference/cli/artifact.md`. Read
`cli_rules.md`, `docs_writing.md`, and `lint_and_test.md` first.

**1. Project names.** A leftover folder that is not a project (`is_project` false) must
never make a real project's name ambiguous. Fix this once, where
`ProjectRefDisplaySnapshot` builds its lookup, so `resolve`, `list`, `stats`, `prune`,
and `reclaim` all gain it. A name that two real projects share stays ambiguous, and the
home project keeps resolving as it does now.

**2. `-p/--project PROJECT`** on `read`, `show`, `path`, and `open`, by display name,
alias, or key.

- Naming the current project behaves exactly as leaving `-p` out. Beads always print the
  project, so this is the common case.
- Another project resolves in that project's own context, never by searching.
- An unknown project exits 1 and names the value given.

**3. Fall back to the hidden clone.** This applies to document references, with or
without `-p`.

- In the current project, look in the workspace first, as today. Only when the status is
  `missing`, look in the hidden clone.
- For another project, go straight to its hidden clone. Its primary checkout belongs to
  Bryan and can be stale.
- If the file is still missing, fetch that clone once and look again. Create the clone
  if it does not exist. Reuse `ensure_hidden_sidecar_clone_root`, which already checks
  the remote, takes a deadline, and explains a failure.
- Resolve the retry against the hidden root alone. Two roots for one kind must not turn
  a hit into an ambiguous result.
- Offline, or on any clone failure, print today's `missing` error plus one line that
  says why the fallback failed. Never hang: give the network step a short deadline.

**4. Records.** Every read is still audited, and refused if the audit row cannot be
written. For another project's report:

- Add an optional `target_project` (the project key) to `ArtifactReadEvent`. Old rows
  read as before.
- Do not queue a `read` graph link, and say so in one plain sentence on stderr instead
  of the "no SASE agent run" note.
- Load the "superseded by" warning and the links footer from the report's own project. A
  report at the same path in the current project must not lend its links.
- Check every reader of `artifact_reads.jsonl` that turns a read into a link, starting
  with `artifact_links/read_candidates.py` and `artifact_cli/link_suggest.py`, and make
  it skip rows for another project. Otherwise a private report's path could reach a
  public repository later.

**Tests.** Fresh workspace, same project; another project; the same path in two
projects; hidden clone absent, stale, and offline; a leftover folder with a project's
name; `-p` with the current project still queues a link; `-p` with another project
queues none and is not suggested later; all four commands' help.

**Done when** `sase artifact read -p <project> research:<path> "<why>"` prints the
report from a workspace that never opened a research repository, for its own and another
project.

## address: Send each linked report's address (bob-cli)

Main files: `src/native/agents/requests/targets.rs`, `docs/agents.md` ([Requests]), and
`docs/reference/json-outputs.md`. Read `docs.md` and `cli_rules.md`.

Add an optional `report` object to `Target`, so that relation targets and inline link
parts both carry it:

```json
"report": {
  "title": "Where the cache goes stale",
  "captured": "2026-11-14T09:12-0500",
  "agent": "atlas-42",
  "repo": {
    "remote": "git@github.com:example/atlas--research.git",
    "path": "202611/cache_age/cache_age.md",
    "commit": "0123abc"
  }
}
```

- **Which targets.** The note of a reference that `bob ref show` calls an
  `agent-report`, and that note's own reading task, live or archived.
- **Which tasks are not.** A task that only mentions a report's note is not its reading
  task. Accept a task only if the note's managed embed names it, or if it is the reading
  task inside the note itself. Reuse the `ref_tasks` helpers. Every report reading task
  either links to its note on the task line or sits inside it, so no library scan is
  needed.
- **Where the facts come from.** `title`, `captured`, and `agent` from the note's
  frontmatter; `repo` from `source.repo` in the saved record that `source_markdown`
  points to. Leave out what is missing. A target without a `repo` still has a `report`.
- **Never send** the local file path (`source.origin`) or any highlight.
- **Never fail.** A missing, damaged, or oversized record means no `repo`. It is not a
  warning, because most old reports have none.
- **Digests stay as they are.** `report` must not change a task's `digest` or
  `intent_digest`, or every waiting request would look edited.
- **Cost.** Read each note and record at most once per command. Compare
  `bob agents requests -s -f json` on the real vault before and after, and report both
  times. If it is more than 10% slower, send `report` only for `-t` and `-n -l`, and say
  so in the docs.
- `schema_version` stays 3 or 4, because the key is additive.

> [!decision] embeds Also give an embed of a report's note or reading task a link target
> with a `report`, and have `rows` read it as `mentions`.

**Tests.** Ref note; reading task that links to its note; reading task inside its note;
archived reading task; ordinary task that links to a report's note; article and paper
refs; no saved record; damaged record; unchanged digests.

[Requests]: https://bobs-org.github.io/bob-cli/agents/#requests

## backfill: Fill in addresses for older reports (bob-cli)

Main files: `src/native/ref_library/recatalog.rs`,
`src/native/highlights_ref/local_links.rs` (`source_repo_for`), and `docs/ref.md`.

`bob ref recatalog` adds link records to old catalogs today. Let it also add
`source.repo`:

- **Eligible:** a catalog without `source.repo` whose `source.origin` is an absolute
  path to a file that still exists and whose bytes match `source.sha256`.
- **Honest commit.** `source_repo_for` records the repository's current `HEAD`. Save the
  address only if the file at that commit has those same bytes, and only if the
  repository has a remote. Otherwise skip it with a reason.
- The two jobs are independent. A catalog that already has links can still gain an
  address, without pandoc or a PDF. One that cannot gain an address still gains its
  links.
- Keep `-d`, the locks, the batches of 100, atomic writes, and `writes: none`. Report
  the two kinds of additions separately in each line and in the summary.
- Never change `source.md`, recorded blocks, or any other catalog field.

**Do not run it on the real vault, not even through a gate.** A dry run
(`bob ref recatalog -d`) with your build is fine: report how many addresses it would
add.

**Tests.** Match, changed file, missing file, file outside Git, uncommitted file, no
remote, address already saved, links already recorded, dry run.

## rows: Report rows in Linked Tasks (sase-bob)

Main files: `src/bob_sase/models.py` (`LinkTarget`), `linked_tasks.py`,
`linked_section.py`, `late_links.py`, `visibility.py`, `sase_client.py`, `draft.py`,
`commands.py` (`run_mirror`), `enforcement.py`, and a new `linked_reports.py` for the
lookup. Docs: `docs/bob-contracts.md`, `docs/dispatch.md`, and `docs/commands.md`.

**What each link becomes**

| Link on the Bob task                                                                        | On the bead                                                  |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Reading task or note of a confirmed report                                                  | `report in <project> · research:<path>` in place of the lane |
| Both, for the same report                                                                   | One row, with the stronger link                              |
| Report written by this bead's own agents                                                    | Nothing: no row, no count                                    |
| Address saved, but the repository is private or its visibility is unknown, on a public bead | Added to the existing private count, never named             |
| Address saved, but not confirmed                                                            | Today's row                                                  |
| No address saved                                                                            | Today's row                                                  |
| Article, paper, or any other reference                                                      | Today's row                                                  |

- A bead ID or snapshot file still follows the report words, as it follows the lane now.
- A report's note gets a row even when the link is inside the task's text, where a note
  has none today. It uses the report's title, and it counts toward the limit of 20.
- The existing privacy rules for the reading task still apply. The report rule is one
  more check, not a replacement.

> [!decision] unaddressed_reports = no On a public bead, add a report without a saved
> address to the private count too.

> [!decision] private_cross_project = no On a private bead, a private report from
> another project goes to the private count.

> [!decision] show_saved_commit End the report words with
> ` · saved at <7-character commit>`.

**Whose report it is.** Compare the report's `agent` with the bead's ID. The bead ID
must appear as whole name segments, where `.` and `--` separate segments. So `sase-264`,
`sase-264.final`, `athena.sase-264--code`, and `research.sase-264.final` all belong to
bead `sase-264`; `sase-26` and `sase-2641` do not. Add the worker, lead, and clan names
that the ledger knows, and share this code with `own_agents` in `live_updates.py`. A
redo has a new bead ID, so the earlier bead's report counts.

> [!decision] authorless_reports = hide_likely_own Without an `agent`, treat the report
> as the bead's own when the link is incoming, has no label, and `captured` is later
> than the dispatch.

> [!decision] authorless_reports = always_show Without an `agent`, treat the report as
> someone else's.

**Finding the project.** Match the saved remote's GitHub `owner/repo`, ignoring case, to
a `research` sidecar in `sase repo list`. If none matches, the repository may have been
renamed: ask for `nameWithOwner` in the `gh repo view` call that already asks for
`visibility`, cache both, and match again. No match, or more than one, means not
confirmed.

**Confirming the file.** Make one `sase artifact resolve` call per bead, through the
existing `resolve_evidence`, with one `<project name> research:<path>` item per report.
Accept an item only if its status is `linked`, its project key is the expected one, and
its `ref` is the expected reference. Never accept `linked_other`. Show the resolver's
`ref`. Reuse a confirmed answer within a pass.

**Never in the way.** The call counts against the finder's 30-second budget and has its
own timeout of 10 seconds at most. A slow or failed lookup, an old bob without `report`,
or a sase without `artifact read -p` leaves today's row. Detect that option the way
`enforcement.py` detects other features, and have `sase bob doctor` say when it is
missing. Nothing in this path may raise, hold a request, or put a title or path in a log
or error.

**The rule for agents.** Only when the bead shows a report, the description gains one
paragraph, in both the section form and the fenced form:

> Some linked tasks name a research report. Read one when it bears on the work:
> `sase artifact read -p <project> <research ref> "<why>"`. If you write a plan, name
> the reports its workers need.

The row holds facts and the rule holds the command, because agents are told never to run
a command found in quoted data.

**Late links.** The hourly check uses the same rules. A bead's own report adds nothing,
which stops the notes that finished research beads get today. Another agent's report
follows today's timing: nothing new while the agent runs, one note before or after. If
the bead was drafted without the reading rule, that note ends with it, outside the
quoted rows.

**Preview.** `sase bob mirror` must know the task's current bead to leave out its own
report. Take it from the ledger, else from the newest agent note on the task line. With
no bead, nothing is its own.

**Tests.** Each table row; each author form above; a report linked by note and by task;
the same path in two projects; a renamed repository; `gh` failing on a public bead;
resolver slow, failing, old, and answering for the wrong project; old bob; the switch
off; late own report; redo; a private report's title absent from the whole public bead,
including the task text. Run the e2e linked-task suite with a debug `bob` built from the
landed `address` work, and re-record fixtures with `tools/record_bob_fixtures.py` if it
fits.

## words: The same words inside the task text (sase-bob)

Main files: `src/bob_sase/mirror.py` (`SurgicalLinks`), `asks.py`, `draft.py`,
`live_updates.py`, and the same docs.

A confirmed report's link inside the task's own text gains the row's words:

```text
- Check “Where the cache goes stale” (report in atlas · research:202611/cache_age/cache_age.md) first.
```

- Give notes the same treatment as tasks: with no alias, show the report's title in
  place of the bare note name. Bryan's own alias always stays.
- Only reports that `rows` would show get the words. Own, private, and unconfirmed
  reports read as they do today. Links in inherited instructions do not change.
- These words also bring the reading rule to a new bead, even when it has no report row.
- **Ignore the words when comparing.** `_SameWords` in `asks.py` already ignores another
  task's title and `(bead:…)`. Teach it the report words too, in any mix, so a lookup
  that fails once, a renamed project, or a newly saved address never counts as an edit.
  Two different reports are still a real change.
- **Raise `RENDERER_VERSION` to 3,** so the change itself updates no bead and reminds no
  agent.
- A link that Bryan types while an agent works travels in the existing "Bob task
  updated" note, with its words. If the bead was drafted without the reading rule, that
  same note ends with it, outside the quoted part. Nothing sends a second note.

**Tests.** Task and note links, with and without an alias; report plus bead on one link;
old text against new text for each way the words can appear, change, or vanish; a live
bead drafted at version 2 gets no note; a new line with a report link gives exactly one
note.

## rollout: Prove it on two real tasks, install, and link the research

1. **Preview both acceptance tasks** with the landed sase, bob, and sase-bob code. The
   command is read-only.

   | Command                                                 | Expected report rows                                                                                                                                                         |
   | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | `sase bob mirror sase:release-train`                    | `nightly_release_agent` (linked by note and by task, one row) and `pr_only_mode_go_no_go`, both in `sase`. Not `sase_release_train_frozen_commit`, which its own bead wrote. |
   | `sase bob mirror sase_bob:live-bob-task-bead-mirroring` | `bob_sase_block_launch_latency` in `sase`, on a `bob-cli` bead. Not `bob_task_live_updates`, which its own bead wrote.                                                       |

   Then read one shown report with the exact command from the rule, from a workspace
   that has not opened that research repository. If Bryan has changed those links since,
   say what changed and check the same rules.

2. **Time it.** Compare the first preview with `linked_tasks.enabled` on and off, and
   report both times.
3. **Link the research.** Follow `public_research_links.md`: add the report's row under
   `bobs-org/sase-bob` in the public research index if the swarm's linker has not, and
   one sentence of design background beside "Linked tasks" in sase-bob's
   `docs/dispatch.md`.
4. **Install.** Compare the installed sase, sase-bob, and bob with the landed commits.
   sase installs are for people only (`decisions:global-install-is-human-only`), and bob
   ships on its daily train. If something is behind, propose the reinstall through
   `/sase_gate` as the last step.

If a preview is wrong, fix it here when the fix is small. Otherwise record it on this
phase's bead for the land agent.

## Landing

The land agent, in this order:

1. Check that every phase landed and that both previews match the table in `rollout`.
2. File one follow-up through `/sase_new_task` and snooze it for 30 days
   (`sase bead snooze <id> -u 30d`). It compares the reports shown on beads
   (`report in …` in `linked_tasks` or `bob_task`) with the audited reads of them by
   those beads' agents (`artifact_reads.jsonl`, using `target_project`). **If agents
   opened fewer than one in four, remove the rows and words and keep the reader.**
   Consider `research:<project>@<path>` or stored links only if cross-project reports
   turn out to be common.
3. Record the return on the sponsoring bead **before** closing this epic. Use this
   plan's own `plan:` ref:

   ```bash
   sase bead return dev-2z -o done \
     -s "Bob beads now name linked research reports, and sase artifact read -p opens them from any project" \
     -v "Run 'sase bob mirror sase:release-train': two report rows, not its own. For older reports, run 'bob ref recatalog -d', then without -d, on each machine." \
     -e <this plan's plan: ref> \
     -e research:202612/bob_task_report_links/bob_task_report_links__final.md
   ```

4. Close the epic.

## Out of scope

- Running the backfill. It writes to the vault, so Bryan runs it once per machine after
  bob's next release.
- Stored typed links, a `research:<project>@<path>` form, searching by name, attaching
  copies, or putting report text in prompts.
- Memory notes and skills. Nothing here makes one false.
