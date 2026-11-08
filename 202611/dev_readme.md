---
tier: tale
title: Add a front-door README for the dev SASE project
goal:
  A root README.md explains the dev project's tie to ~/bob/dev.md and links and explains
  bob-cli and sase.
size: small
decisions:
  diagram:
    ask:
      Should the README include a small Mermaid diagram showing how the Bob notes, SASE
      projects, and GitHub repos connect?
    choices:
      include: Adds one small GitHub-rendered flowchart under the relationship section
      skip: Text and tables only; shorter, but readers piece the mapping together
    default: include
    why:
      The README is mainly about how three systems connect; a picture shows that
      fastest.
    answer: include
proposed_by: bbugyi200.athena.1a4
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-08 12:40:55
status: wip
---

# Add a front-door README.md to the `dev` SASE project

## Goal

Add a root `README.md` to this repository (`github.com/bbugyi200/dev`, a **private**
repo; GitHub description: "sase project for dev (e.g. random side-projects and unpaid
SWE work)"). It should explain, for both Bryan and SASE agents:

1. What this project is for: the home for SASE agents asked to fix an issue or answer a
   question about Bryan's open-source or personal software-development work when that
   work does not belong to a project he already tracks separately.
2. How it relates to the Bob vault note `~/bob/dev.md`.
3. Links to the **bob-cli** and **sase** GitHub repos, with a short explanation of how
   each one relates to this project.

Only one file changes: a new `README.md` at the repo root. Today the repo has no README;
it holds only SASE scaffolding (`sase/`, the generated `AGENTS.md` and `CLAUDE.md`, and
`.gitignore`).

## Facts to rely on (verified while planning)

Use these as the source of truth. Re-check anything you are unsure of: read
`~/bob/dev.md` directly, and open the other repos with `sase repo open bob-cli` /
`sase repo open sase`. Never web-fetch their files.

### The Bob vault and `~/bob/dev.md`

- "Bob" means **Bugyi's Obsidian**. `~/bob/` is Bryan's Obsidian vault. The `bob` CLI
  keeps it in sync through Git across athena, apollo, and the MacBook
  (`bob vault-sync`).
- `~/bob/dev.md` is the vault's `dev` **area note**. Its frontmatter includes
  `type: "[[area]]"`, `parent: "[[area]]"`, `theme: BUILD`, and
  `project_name_aliases: [tailnet]`. Its first line says: project and area notes for
  open-source or personal software development should link to `dev.md` as their
  `parent`.
- `dev.md` holds the tasks themselves: a `## Tasks` section with Next & In Progress,
  Blocked, and Done & Canceled groups, plus `## Future Work` and `## Legacy Notes`.
  Tasks carry Bob fields and logs such as `[type:: FIX]`, `[scheduled:: …]`,
  `🛠️ WORK LOG` entries like "athena agent" or "apollo research", and `#ref` tasks that
  link to agent research reports stored as `ref/chat/…` reference notes.
- This SASE project was created from the dev.md task "Create a new `+dev` sase project!"
  (block id `^dev-sase-project`, completed 2026-11-08).
- Child project notes with `parent: "[[dev]]"` include `~/bob/bob.md`
  (`type: "[[project]]"`, `project_name_aliases: [bob-cli]`) and `~/bob/sase.md`
  (`type: "[[project]]"`). Each has its own SASE project and repo (see below), so their
  work does **not** come here.
- `project_name_aliases: [tailnet]` on dev.md makes Bob capture/ref routes named
  `tailnet` file into dev.md (bob-cli `docs/projects.md`, "External names"). There is
  also a separate private `tailnet` SASE project (`github.com/bbugyi200/tailnet`, config
  for the tailnet machines).

### This repo

- SASE project `dev`, tag `+dev`. Launch agents here with `sase run "+dev <prompt>"`,
  and supervise them with `sase tui`.
- `sase/sase.yml` marks the repo SASE-managed. It configures the built-in `plans`,
  `beads`, and `agents` sidecars, plus a custom `research` sidecar ("Durable SASE
  research reports and generated media"; repo name `dev--research`). `chezmoi` (Bryan's
  dotfiles and global SASE config) is a linked repo.
- `AGENTS.md` and `CLAUDE.md` are generated from `sase/memory/` by SASE's memory
  tooling. Never hand-edit them. `sase/memory/README.md`, `sase/task_types.json`, and
  `sase/artifact_relations.json` are generated SASE files too.
- `/sase/repos/` (checkouts of repos opened with `sase repo open`) is gitignored.

### bob-cli — <https://github.com/bobs-org/bob-cli> (public)

- GitHub description: "Bugyi's Obsidian - CLI Client". Its README says: "Bob is the
  command-line tool for a GTD workflow that lives in one Obsidian vault, with optional
  plugins and a Mac capture panel." Docs: <https://bobs-org.github.io/>. Sibling repos:
  `bobs-org/bob-plugins` (Obsidian plugins) and `bobs-org/bob-mac-capture`.
- How it relates here: `bob` is the tool that owns the vault where `dev.md` lives. It
  handles capture, task status reconciliation (`bob task reconcile`), project sync
  (`bob projects`), references (`bob ref`), vault Git sync (`bob vault-sync`), and
  read-only Dataview/Tasks queries (`bob query`). Agents in this project use `bob query`
  (the `bob_query` skill) to read dev.md tasks without parsing the vault by hand. Work
  **on** bob-cli itself belongs to the `bob-cli` SASE project (`+bob-cli`), which
  `~/bob/bob.md` tracks, not to `+dev`.

### sase — <https://github.com/sase-org/sase> (public)

- GitHub description: "Structured Agentic Software Engineering (SASE)". Its README says
  sase "turns Claude Code, Codex, Antigravity, Qwen Code, OpenCode, Meta's Muse Code,
  and xAI's Grok Build into a coordinated engineering team. One developer supervises
  parallel agents in isolated workspaces, with every run tracked, reviewable, and
  repeatable." Docs: <https://sase.sh/>. It is on PyPI as `sase`.
- How it relates here: sase is the framework this repo is built for. It launches agents
  into isolated numbered workspace clones of this repo, renders `AGENTS.md` from
  `sase/memory/`, and keeps the plans, beads, agent records, and research reports in the
  sidecars. Work **on** sase itself belongs to the `sase` SASE project (`+sase`), which
  `~/bob/sase.md` tracks.

## README content (implement in this order)

Write clear, concise GitHub-flavored Markdown. Write for a human first, but make it
skimmable by an agent deciding whether a task belongs here. Do **not** copy dev.md's
task list or any other vault content into the README. The vault is the source of truth,
and a copy would go stale. Refer to tasks by block id only when that is useful (such as
the origin task). Never mention SASE workspace directory paths (`dev_<N>`-style clones)
in the README.

1. **Title and one-paragraph summary.** `# dev`, then two or three sentences: this is
   the SASE project for Bryan's open-source and personal software-development work (side
   projects, unpaid SWE work, machine and tooling fixes, questions) that has no
   dedicated project of its own. SASE agents launched with `+dev` work here.

2. **`## How this relates to ~/bob/dev.md`.** Explain the split:
   - `~/bob/dev.md` is the `dev` area note in Bryan's Bob vault. It records what needs
     doing and why: tasks, statuses, schedules, Work Logs, and linked references. Dev
     project notes hang off it through `parent: "[[dev]]"`.
   - This repo is where agents do that work. It holds agent context (`sase/memory/`) and
     SASE configuration, and it keeps agent outputs: commits, plans, beads, and research
     reports in the sidecars.
   - The loop, as a short numbered list:
     1. A task lands in dev.md.
     2. Bryan launches an agent with `sase run "+dev …"`.
     3. The agent works in an isolated workspace clone of this repo, and its plans,
        beads, and research go to the sidecars.
     4. The outcome goes back on the task in dev.md, as a Work Log entry or a `#ref`
        task linking a `ref/chat/…` reference note.

     Describe step 4 as Bryan's observed convention, not an automatic integration.

   - Note that this project began as the dev.md task `^dev-sase-project`.
   - Note that the vault is not in this repo; it syncs separately through
     `bob vault-sync`.

   > [!decision] diagram = include Right after the bullets, add one small Mermaid
   > `flowchart` with three groups: the Bob vault (`dev.md` area note → `bob.md` and
   > `sase.md` project notes), SASE projects (`+dev`, `+bob-cli`, `+sase`), and GitHub
   > repos (`bbugyi200/dev`, `bobs-org/bob-cli`, `sase-org/sase`). Edges connect each
   > note to its SASE project and each SASE project to its repo. Before drawing it, use
   > the `mermaid_diagrams` skill. Give it a title or caption, keep it to about 10
   > nodes, and make sure it renders on GitHub.

   > [!decision] diagram = skip Add no diagram; the routing table in section 3 carries
   > the mapping.

3. **`## Related projects`.** A table with columns _Project_, _Bob note_, _Repository_,
   and _How it relates to `dev`_. Rows:
   - **bob-cli** — `~/bob/bob.md` (alias `bob-cli`) —
     [bobs-org/bob-cli](https://github.com/bobs-org/bob-cli) (docs:
     <https://bobs-org.github.io/>) — the CLI that owns the vault dev.md lives in
     (capture, tasks, projects, refs, sync, `bob query`). Agents here read dev.md
     through it. Changes to the tool itself go to `+bob-cli`.
   - **sase** — `~/bob/sase.md` — [sase-org/sase](https://github.com/sase-org/sase)
     (docs: <https://sase.sh/>) — the agent framework that runs this repo (workspaces,
     memory → `AGENTS.md`, plans, beads, sidecars). Changes to sase itself go to
     `+sase`.
   - **tailnet** — files under `dev.md` (via `project_name_aliases`) —
     `bbugyi200/tailnet` (private) — versioned config for the tailnet machines (athena,
     apollo). Host-config changes go to `+tailnet`.

   Under the table, explain in one or two sentences why bob-cli and sase are the key
   relationships. Bob is where dev work is _tracked_, and sase is how it gets _done_.
   This repo is the meeting point for dev work too small or too varied for its own repo.

4. **`## Choosing a project`.** A short decision list for agents and Bryan:
   - Changing the `bob` CLI or vault tooling → `+bob-cli`.
   - Changing SASE itself → `+sase`.
   - Changing checked-in tailnet machine config → `+tailnet`.
   - Anything else under the dev area (one-off fixes, questions, research, small side
     projects) → `+dev`.
   - When a dev.md task grows into its own project, it gets a Bob project note with
     `parent: "[[dev]]"` and usually its own repo and SASE project.

5. **`## Repository layout`.** A small table:
   - `sase/sase.yml`: project config (SASE-managed flag, sidecars).
   - `sase/memory/`: agent memory. Change it only with SASE's memory tooling, never by
     hand.
   - `AGENTS.md`, `CLAUDE.md`: generated agent instructions; do not edit.
   - `sase/task_types.json`, `sase/artifact_relations.json`: generated SASE catalogs.
   - `sase/repos/`: gitignored checkouts of repos opened with `sase repo open`.

6. **`## Getting started`.** Show `sase run "+dev <prompt>"` and `sase tui`. Point
   agents to `AGENTS.md`, and point readers to <https://sase.sh/> and
   <https://bobs-org.github.io/> for more.

Keep the whole README to about 120 lines or fewer, excluding the diagram. Prefer tables
and short bullets to long prose.

## Validation

- Format and wrap like `AGENTS.md`:
  `prettier --prose-wrap always --print-width 88 --write README.md`, then confirm with
  `prettier --prose-wrap always --print-width 88 --check README.md`.
- Check that every URL in the README is exactly one of
  `https://github.com/bobs-org/bob-cli`, `https://github.com/sase-org/sase`,
  `https://bobs-org.github.io/`, `https://sase.sh/`, or a link inside this repo. Plain
  text mentions of `bbugyi200/tailnet` and `bbugyi200/dev` are fine.
- If you include the diagram, check that the Mermaid block parses.
  `npx -y @mermaid-js/mermaid-cli -i README.md -o /tmp/readme_check.md` works if it is
  available. Otherwise, follow the `mermaid_diagrams` skill's validation guidance.
- Re-read the README against the facts above. Every relationship claim must match one of
  them. Do not invent integrations: no automatic Bob↔SASE sync exists, and the dev.md
  Work Log entries are written by Bryan.
- `git status` should show only the new `README.md`, plus any plan-archive files the
  SASE host manages.

## Out of scope

- No edits to `~/bob/dev.md` or any other vault note. No edits to bob-cli, sase,
  tailnet, or chezmoi.
- No changes to `sase/memory/`, `AGENTS.md`, or `CLAUDE.md`. The README is an ordinary
  file, not SASE memory, and no memory note becomes false because of it.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                   | Why                                          | Uses |
| -------- | -------------------------- | -------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.athena.1a4 | prompt reference @plan:202611/dev_readme.md  |    1 |
| read-by  | agent:1a4--code            | Implement approved plan with diagram=include |    1 |

<!-- sase:referenced-by:end -->
