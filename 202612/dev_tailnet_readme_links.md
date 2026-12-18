---
tier: tale
title: Link dev and tailnet READMEs bidirectionally
goal:
  Both dev and tailnet README.md files link to each other with a cohesive Related
  projects design and a clear private-repo access note in dev's README.
size: small
decisions:
  memory_public_research_links:
    ask:
      Update public_research_links.md to carve out dev's README companion link to
      bbugyi200/tailnet?
    memory:
      - public_research_links.md
    corrects:
      Public docs never link `bbugyi200/tailnet`, private runbooks, local paths, or
      `research:` references.
    default: true
    answer: true
proposed_by: bbugyi200.apollo.jw
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 16:29:47
status: wip
---

# Bidirectional README Links Between `dev` and `tailnet`

## Summary

Link the `bbugyi200/dev` (public) and `bbugyi200/tailnet` (private) `README.md` files to
each other with a cohesive, mirrored `## Related projects` layout that fits both
repositories' understated Markdown aesthetic:

- **`dev` (`README.md`)**: Turn `bbugyi200/tailnet` into a live GitHub link tagged
  `_(private)_` in `## Related projects` (and link it consistently in
  `## Choosing a project`), update the stale `(athena, apollo)` description so it
  accurately covers host config, fleet monitoring, and private work without listing
  hostnames, and place a GitHub-native `> [!NOTE]` callout directly beneath the table
  informing external visitors that `bbugyi200/tailnet` is private (returns a GitHub
  `404` without access) and pointing them to `Public repository research`
  (`#public-repository-research`) for distilled public write-ups.
- **`tailnet` (`README.md`)**: Add a matching `## Related projects` section above
  `## Documentation` that introduces `+tailnet` as the private companion to `+dev`,
  lists `dev` (`bbugyi200/dev`) alongside `tailnet`'s two linked public tool
  repositories (`nut` and `roost`) in a clean 3-row table with `_(public)_` visibility
  tags, and nests the existing `Public development research` prose beneath it as an H3
  subsection (`### Public development research`, preserving the
  `#public-development-research` anchor).
- **Memory consistency (`memory_public_research_links`)**: Under the accepted memory
  decision, clarify `sase/memory/public_research_links.md` so the ban on linking
  `bbugyi200/tailnet` explicitly scopes to public research reports and covered
  repository docs, carving out `dev`'s own `README.md` companion link.

## Design Rationale

- **Visual symmetry without bloat**: Both repositories use clean, badge-free, emoji-free
  GFM Markdown with Prettier-aligned tables. Mirroring `## Related projects` across both
  READMEs—with `_(private)_` marking the crossing from public `dev` into private
  `tailnet`, and `_(public)_` marking the crossing from private `tailnet` out to public
  `dev`, `nut`, and `roost`—makes the pair read as one deliberate system.
- **Native GitHub callout for the access note**: A GFM `> [!NOTE]` alert directly below
  the `tailnet` row in `dev`'s `## Related projects` table renders as a clean blue
  accent card in GitHub light and dark themes, sits immediately beside the link so
  visitors see it before clicking, explains the `404` behavior clearly, and gives
  outside readers a constructive redirect to `#public-repository-research`.
- **Keep `dev`'s Mermaid diagram unchanged**: The diagram models the 1:1 mapping from
  dedicated Bob project notes (`dev.md`, `bob.md`, `sase.md`) to SASE projects and
  repos; `tailnet` is filed under `dev.md` rather than its own Bob note, and Mermaid
  diagrams intentionally omit interactive `click` links.
- **Single-turn multi-repo implementation**: Opening `tailnet` through `/sase_repo`
  allows both READMEs (and the optional memory update in `dev`) to be edited, verified,
  and committed cleanly in one turn via `/sase_final`.

## Implementation Steps

### 1. Update `README.md` in `dev`

1. In `## Related projects`, update the `tailnet` row and add the `> [!NOTE]` callout
   directly beneath the table (before the closing summary paragraph):
   - Replace the `tailnet` table row with:

     ```markdown
     | `tailnet` | filed under `dev.md` |
     [bbugyi200/tailnet](https://github.com/bbugyi200/tailnet) _(private)_ | Private
     companion project for host config, fleet monitoring, and work whose transcripts or
     outputs must stay private. Host-config and private work go to `+tailnet`. |
     ```

   - Immediately below the table (separated by a single blank line), insert:

     ```markdown
     > [!NOTE] **`bbugyi200/tailnet` is a private repository.** Readers without access
     > will see a GitHub `404` if they follow links to it — it holds host-specific
     > configuration, operational logs, and personal SASE transcripts that cannot be
     > published. Public design write-ups distilled from that work live in
     > [Public repository research](#public-repository-research).
     ```

   - Keep the existing closing paragraph (`Bob is where dev work is _tracked_...`)
     immediately below the callout.

2. In `## Choosing a project`, link `bbugyi200/tailnet` consistently on the private-work
   bullet while preserving the inline `private` marker:

   ```markdown
   - Work whose prompts, transcripts, or outputs must stay private (personal accounts,
     the Spotify library, mail) → `+tailnet`
     ([bbugyi200/tailnet](https://github.com/bbugyi200/tailnet), private). Every `+dev`
     prompt, transcript, plan, bead, and research report is published, so `sase spotify`
     refuses `+dev` agents.
   ```

3. Leave the Mermaid diagram and `## Public repository research` section untouched.

### 2. Open `tailnet` and Update Its `README.md`

1. Open the `tailnet` repository using `/sase_repo`:

   ```bash
   sase repo open tailnet -r "Add bidirectional README link to bbugyi200/dev"
   ```

2. Read `<tailnet-checkout>/AGENTS.md` before editing, as required by `/sase_repo`.
3. In `<tailnet-checkout>/README.md`, replace the `## Public development research`
   section heading (currently right above `## Documentation`) with a new
   `## Related projects` section that nests `### Public development research` directly
   underneath:

   ```markdown
   ## Related projects

   `tailnet` (`+tailnet`) is the private companion to `+dev`: host configuration,
   operational records, and work whose prompts, transcripts, or outputs must stay
   private live here, while public development work and distilled design write-ups live
   in `+dev`.

   | Project | Repository                                                       | How it relates to `tailnet`                                                                                                                                        |
   | ------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
   | `dev`   | [bbugyi200/dev](https://github.com/bbugyi200/dev) _(public)_     | Companion SASE project (`+dev`) for open-source and general personal dev work whose prompts, transcripts, and research can be published.                           |
   | `nut`   | [bbugyi200/nut](https://github.com/bbugyi200/nut) _(public)_     | Rust CLI for NUT UPS protection (`+nut`). Generic engine and profiles live there; Athena's host policy lives in [`hosts/athena/nut/`](hosts/athena/nut/README.md). |
   | `roost` | [bbugyi200/roost](https://github.com/bbugyi200/roost) _(public)_ | Swift closed-lid awake daemon and CLI for the MacBook. The runbook and acceptance harness live in [`hosts/mac/roost/`](hosts/mac/roost/README.md).                 |

   ### Public development research
   ```

4. Keep the two existing paragraphs under `### Public development research` verbatim,
   along with `## Documentation`, `## Repository layout`, and `## Checks`.

### 3. Reconcile Reference Memory (`memory_public_research_links`)

> [!decision] memory_public_research_links Follow `/sase_memory_write`: read
> `public_research_links.md` via `sase memory read`, then update the sentence in
> `## What qualifies` from:
>
> ``Public docs never link `bbugyi200/tailnet`, private runbooks, local paths, or `research:` references.``
>
> to:
>
> ``Public research reports and covered repository docs never link `bbugyi200/tailnet`, private runbooks, local paths, or `research:` references (`dev`'s own `README.md` is the sole exception, linking `bbugyi200/tailnet` as its private companion project with an explicit access note).``
>
> Then format `sase/memory/public_research_links.md` cleanly and run `sase memory init`
> to republish agent instructions.

> [!decision] memory_public_research_links = no Leave
> `sase/memory/public_research_links.md` untouched. If no human reviewed the plan
> (unreviewed default-off case per `/sase_memory_write`), file a `memory` task bead via
> `/sase_new_task`; if a human reviewer explicitly turned this decision off, file
> nothing.

### 4. Format and Verify Both Checkouts

1. Format both README files with Prettier (and verify zero remaining formatting diffs):

   ```bash
   prettier --write README.md <tailnet-checkout>/README.md
   prettier --check README.md <tailnet-checkout>/README.md
   ```

2. Check git hygiene and links in both repositories:
   - Run `git diff --check` in both `dev` and `<tailnet-checkout>`.
   - Verify every link added or modified:
     - `dev/README.md`: `https://github.com/bbugyi200/tailnet` (exact remote URL),
       `#public-repository-research` (matches `## Public repository research`).
     - `<tailnet-checkout>/README.md`: `https://github.com/bbugyi200/dev`,
       `https://github.com/bbugyi200/nut`, `https://github.com/bbugyi200/roost`,
       `hosts/athena/nut/README.md`, and `hosts/mac/roost/README.md` (verify both
       relative paths exist in `<tailnet-checkout>`).
   - Inspect both `git diff` outputs to confirm no hostnames or private operational
     details were introduced into `dev/README.md`, that the `> [!NOTE]` alert syntax is
     intact after Prettier, and that both tables align cleanly.

3. Commit both repositories (`dev` and `tailnet`) through `/sase_final` with clear
   Conventional Commit messages.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                  | Why                                                       | Uses |
| -------- | ------------------------- | --------------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.apollo.jw | prompt reference @plan:202612/dev_tailnet_readme_links.md |    1 |
| read-by  | agent:jw--code            | Implement approved tailnet readme links plan              |    1 |

<!-- sase:referenced-by:end -->
