---
tier: tale
title: Add a dev memory note that keeps public repositories linked to +dev research
goal:
  Future +dev agents that write, move or delete research about a public repository, or
  edit its docs, keep the research index, the repository's docs and the report linked
  both ways.
size: medium
decisions:
  scope:
    ask:
      Should the rule cover any public repo a +dev report explains, including org repos
      such as bobs-org/sase-bob?
    choices:
      any:
        Any public repo qualifies; one bead backfills unlinked reports such as the
        sase-bob study
      personal:
        Only public bbugyi200 repos qualify; org repos keep their own conventions; no
        backfill
    default: any
    why:
      The request names public repos generally; sase-bob's design research lives only in
      +dev
    answer: any
  memory_note:
    ask:
      Should the plan add the public_research_links.md reference note and republish
      instructions?
    memory:
      - public_research_links.md
    default: true
    requested:
      Can you now help me add an excellent new sase memory to this repo that makes sure
      that links are always added (from public repos to corresponding dev project files)
      appropriately in the future?
    answer: true
proposed_by: bbugyi200.apollo.jb.f1.f0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-16 10:02:28
status: wip
---

# Keep public repositories linked to +dev research

The previous change linked Roost, nut and dotfiles to the 17 public research reports and
their index. Nothing yet tells a future `+dev` agent to keep doing that. Add one
reference memory note so that any agent writing, moving or deleting research about a
public repository, or rewriting that repository's docs, leaves the index, the
repository's docs and the report linked in both directions.

## Shape of the note

> [!decision] memory_note Add the note below, then republish the generated instructions
> as described under **Republish**.

Create `sase/memory/public_research_links.md` with `type: reference` and
`parent: AGENTS.md`. Use a reference note, not core. Most `+dev` turns never touch
public research. The always-loaded description already lists the triggers, and
`AGENTS.md` requires agents to read reference memory in its domain. A core note would
charge every turn for rules that rarely apply.

The description is the trigger. It must name the actions (write, extend, move, delete
research and edit a covered repository's docs) and the repositories that make the domain
recognizable. Keep it to one paragraph so the generated instructions can collapse it.

Use your `/sase_memory_write` skill before writing, and wrap prose at 88 columns like
the existing notes. Write the draft below. Change its wording only where the fact check
below shows a claim is wrong. The draft measures about 1,400 approximate tokens, as
`sase/memory/README.md` counts them. Do not let corrections grow it past 1,500.

```markdown
---
type: reference
parent: AGENTS.md
description:
  Read before writing, extending, moving, or deleting +dev research that explains a
  public repository's design (Roost, nut, dotfiles/chezmoi, sase-bob, and others), and
  before editing such a repository's docs from +dev. Keeps the research index, the
  repository's docs, and each report linked both ways.
---

# Public Repository Research Links

Every `+dev` research report is published in the public `bbugyi200/dev--research`
repository. When a report explains why a public repository works the way it does,
readers of that repository should reach it from the page where they learn the feature,
and the report should point back to the code. Work that adds, moves, or removes such a
report, or rewrites docs that cite one, is not finished until the index, the
repository's docs, and the report agree.

## What qualifies

Link a report when it explains a public repository's current design: a decision, a
rejected alternative, a failure the code now handles, or a test or acceptance method.
Point-in-time status answers, reading guides, and questions about Bryan's own setup stay
unlinked. Plans, beads, and agent records are process history, not documentation; commit
trailers already link the agent record.

Link public editions only. Reports about public code use synthetic examples and omit
hostnames, machine inventory, logs, personal accounts, and private screenshots. Private
originals stay in `+tailnet`. Public docs never link `bbugyi200/tailnet`, private
runbooks, local paths, or `research:` references.

## Where links go

1. **Index**: `202612/public_repositories.md` in the research sidecar lists every
   covered repository under a `## [owner/repo](url)` heading with a
   `Research | What it covers` table. Add the row with the report, and add a heading for
   a newly covered repository. Never move the index; public READMEs link its headings.
2. **Repository docs**: the README links the repository's index heading in a
   `Public background:` bullet (GitHub renders `## [bbugyi200/roost](…)` as
   `#bbugyi200roost`). Each report also gets one contextual link where readers meet the
   feature, either a sentence such as "For design background, see the
   [keystroke overlay study](URL)." or a related-reading bullet.
3. **Report**: opens with a `[repo](implementing file) · Public research edition` line
   and ends with related studies and `[All topics](<relative path to the index>)`.
4. **dev README**: its "Public repository research" section names each covered
   repository. Add a bullet when the index gains a heading.

## Link rules

- Public docs use full URLs,
  `https://github.com/bbugyi200/dev--research/blob/main/<path>`, so they render without
  SASE. Links inside the research repository stay relative.
- Link text names what the reader learns, never "here" or a bare filename.
- Links belong in prose or related-reading lists, not command blocks, warnings, numbered
  procedures, value tables, changelogs, or generated pages.
- Present research as design background. Current docs stay authoritative, and a
  historical test plan is not evidence that a release passed.
- Prefer a collection overview (`<topic>/<topic>.md`). Link a `__final` or perspective
  file only where a guide covers exactly its question.

## Repositories

The index headings are the authoritative list. This table records how to edit each one.

| Repository               | Open with                           | Branch   | Link locations                                                   |
| ------------------------ | ----------------------------------- | -------- | ---------------------------------------------------------------- |
| `bbugyi200/roost`        | `sase repo open gh:bbugyi200/roost` | `main`   | README **Documentation**; `docs/*.md`                            |
| `bbugyi200/nut` (`+nut`) | `sase repo open nut`                | `main`   | README **Docs**; hand-written `docs/*.md`, never generated pages |
| `bbugyi200/dotfiles`     | `sase repo open chezmoi`            | `master` | Root `README.md`, the feature manual; Prettier at 88 columns     |

## Triggers

- **New or extended report** about a public repository: add the index row, README route,
  contextual doc link, and report back-links in the same turn.
- **Doc or feature change** in a covered repository: check its index section, keep each
  research link beside the prose it supports, and link studies a new section covers.
- **Move, rename, or supersede**: leave a stub at the old path that links the new one
  (see the index's "Earlier filenames"), then update the index, the dev README, and
  every doc that names the old path. Search each opened checkout for it.
- **Delete**: remove the index row and every inbound link in the same turn.

Open each repository with `/sase_repo`, read reports with audited `sase artifact read`
([[sase_artifacts.md]]), follow each repository's own `AGENTS.md`, and give every
modified checkout a commit decision in `/sase_final`.

## Checks

1. Each research target matches a tracked path case-sensitively, in
   `git ls-tree -r --name-only origin/main` of the research checkout or, for a report
   added this turn, in the research diff being committed.
2. Each fragment matches the heading slug GitHub renders.
3. The diff adds no private destination, host detail, local path, or operational data.
4. `git diff --check` passes in every changed repository, plus that repository's
   formatter (dotfiles:
   `prettier --check --prose-wrap=always --print-width=88 README.md`).
```

> [!decision] scope = any Keep the draft's description and "What qualifies" wording,
> which cover any public repository. Run the backfill survey below.

> [!decision] scope = personal Change the description's examples to "Roost, nut,
> dotfiles/chezmoi, and future public bbugyi200 repositories". Open "What qualifies"
> with "This applies to public `bbugyi200/*` repositories. Organization repositories
> (`sase-org`, `bobs-org`) follow their own projects' conventions." Skip the backfill
> survey.

## Fact-check the draft before writing it

Open `research`, `chezmoi`, `nut` and `gh:bbugyi200/roost` with `/sase_repo` using
specific `-r` reasons. Use only the printed paths. Read each opened repository's
`AGENTS.md` and keep every checkout unmodified. Use `/sase_memory_read` for
`sase_artifacts.md`. Read research only with `sase artifact read`. Confirm each claim in
the draft and correct the note where the current state differs.

- The index path, its three `## [owner/repo](url)` headings and its "Earlier filenames"
  section. The Roost, nut and dotfiles READMEs must link those headings with the
  fragments `#bbugyi200roost`, `#bbugyi200nut` and `#bbugyi200dotfiles`.
- Branches from each remote's default branch: Roost, nut and dev--research use `main`;
  dotfiles uses `master`.
- The README sections: Roost **Documentation**, nut **Docs**, and dev **Public
  repository research**. Also check the `Public background:` bullet wording in Roost and
  nut, the contextual "For design background, see" sentences in the dotfiles README, and
  the nut docs test `tests/docs_gen.rs` that owns its generated pages.
- The header and `[All topics]` footer on at least three public editions, one from each
  repository's collection.
- The dev README claim that every `+dev` research report is published.

## Backfill survey (scope = any)

List canonical reports in the research checkout with
`git ls-tree -r --name-only origin/main`. Leave out `link-events/`, `README.md`,
perspective files containing `__`, and `.diagrams.md` notes. Compare them with the
index's links. For each report the index does not list, read its opening with
`sase artifact read` and apply the note's "What qualifies" test. The known candidate is
`202612/bob_sase_agent_loop/bob_sase_agent_loop.md`, the design study behind
`bobs-org/sase-bob`. Status answers such as `202612/sase_bob_agent_tag_autodispatch.md`
do not qualify.

If any report qualifies, use `/sase_new_task` to file a single task bead. List each
report, its public repository, the likely doc page, and any sanitization concern. Make
no edits in other repositories in this tale.

## Republish

Run `sase memory init`. Before this change, `sase memory init --check` already reported
generator drift in `sase/memory/sase.md`, `sase/memory/README.md`, `AGENTS.md` and
`CLAUDE.md`. Accept those regenerated files along with the new note's entries. Never
hand-edit `AGENTS.md` or `CLAUDE.md`.

## Acceptance checks

1. `sase memory init --check` reports nothing to do for project memory. A home-memory
   warning that predates this change may remain.
2. `sase memory list` shows `sase/memory/public_research_links.md` as a reachable
   reference note.
   `sase memory read public_research_links.md --reason "Verify the new note renders"`
   prints the body and a Linked References entry for `sase_artifacts.md`.
3. `AGENTS.md` and `CLAUDE.md` list the note under Reference Memory with its description
   collapsed to one paragraph. `sase/memory/README.md` reports at most 1,500 approximate
   tokens for it.
4. Every fact-check item above passed or was corrected in the note. Report any
   correction.
5. `git status` in this repository shows only the new note and the regenerated files.
   `git diff --check` passes. The research, Roost, nut and dotfiles checkouts remain
   unmodified.
6. For scope = any, report the survey result and the bead ID, or state that no report
   qualified.
7. Finish with `/sase_final` and a `docs(memory)` commit for this repository only.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                        | Why                                                             | Uses |
| -------- | ------------------------------- | --------------------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.apollo.jb.f1.f0 | prompt reference @plan:202612/public_research_link_memory.md    |    1 |
| read-by  | agent:jb.f1.f0--code            | Need the approved plan to implement public research link memory |    1 |

<!-- sase:referenced-by:end -->
