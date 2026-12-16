---
tier: tale
title: Link Roost, nut and chezmoi documentation to public research
goal:
  Readers can reach all 17 main reports from relevant documentation and follow the
  public index to all 83 migrated documents.
size: medium
decisions:
  runbooks:
    ask:
      Should the dotfiles README replace its two private runbook links with public
      research links?
    choices:
      replace:
        Give all readers public background links and remove both private URLs from the
        README.
      retain:
        Add the public links and keep the existing two shortcuts separately labeled as
        access restricted.
    default: replace
    why:
      Anyone reading the public README can open the research, while the runbooks require
      access.
    answer: replace
proposed_by: bbugyi200.apollo.jb.f1
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-16 09:32:46
status: wip
---

# Link Roost, nut and chezmoi documentation to public research

Readers should find the rationale for a feature where they learn to use or maintain it.
Give each README an obvious route to its part of the
[public research index](https://github.com/bbugyi200/dev--research/blob/main/202612/public_repositories.md)
and link directly to the relevant studies in the prose. Keep current instructions
authoritative. Label historical proposals, trade-offs and test designs as background.

One agent can make and check these Markdown edits together. The three repositories share
a published index and a monitoring study. They need no build changes, coordinated
releases or new research infrastructure.

## Establish the link targets

Work from `+dev`. Follow `/sase_repo` and open `gh:bbugyi200/roost`, `nut`, `chezmoi`
(the linked `bbugyi200/dotfiles` repository) and `research` with specific
`sase repo open ... -r "..."` reasons. Use only the returned paths, check status and
read applicable repository instructions. Roost, nut and dev--research use `main`.
Dotfiles uses `master`. Check these against the current remotes.

Use `/sase_memory_read` for `sase_artifacts.md`. Read the index with
`sase artifact read research:202612/public_repositories.md "Check documentation coverage"`
and use audited reads for the individual reports used. Normalize index links relative to
the index directory. For every report path below, prepend
`https://github.com/bbugyi200/dev--research/blob/main/`. Use descriptive Markdown links
that render on GitHub without SASE. Use the matching repository heading in
`202612/public_repositories.md` for each README's collection link, verifying its GitHub
fragment from the visible heading text.

The index has 17 main entries. Its ten collection overviews already lead to the design
decisions, alternatives, diagram notes and figures. Favor those overviews for broad
questions and use individual studies where a guide covers the exact issue. Keep each
addition to a short sentence or a related-reading bullet. Keep links outside command
blocks, warnings, numbered procedures, tables of values and generated content.

## Roost

- In `README.md` under **Documentation**, group the Roost index link with
  [bounded sessions](https://github.com/bbugyi200/dev--research/blob/main/202611/mac_closed_lid_awake_sessions/mac_closed_lid_awake_sessions.md)
  and the
  [v0.1.0 acceptance matrix](https://github.com/bbugyi200/dev--research/blob/main/202612/roost_v0_1_0_supervised_followthrough.md).
- In `docs/safety.md` after the opening explanation, point to bounded sessions for why
  clearing the override and observing sleep are separate checks. In
  `docs/architecture.md` under **End transaction**, link the same collection's
  `mac_closed_lid_awake_sessions__final.md` for interrupted cleanup and recovery. Near
  the ownership discussion of the tmux segment, link the shared monitoring overview
  below for the boundary between a display and the daemon.
- Connect **End-to-end job** in `docs/development.md` and **Drill** in `docs/cli.md` to
  the v0.1.0 matrix. Explain which observations require supervised evidence without
  implying the release passed. In `docs/troubleshooting.md`, give readers interpreting
  the sleep and wake fields a local link to that discussion. Preserve all safety rules.

## nut

In `README.md` under **Docs**, link the nut section of the index and the Rust CLI design
overview. Make the hand-written journal events guide discoverable alongside the outage
timeline. Use the existing **Related** lists or the relevant paragraph for the following
links.

| Guide                                                         | Reader question                                                  | Report path                                                 |
| ------------------------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------- |
| `docs/architecture.md`                                        | Why does the outage path work without the CLI?                   | `202611/nut_ups_cli_design/nut_ups_cli_design.md`           |
| `docs/architecture.md`                                        | What can a status consumer infer from UPS data?                  | Shared monitoring overview below                            |
| `docs/events.md`                                              | Which tools show current state and which show history?           | `202611/nut_cli_tools.md`                                   |
| `docs/outage-timeline.md`                                     | Why choose NUT for unattended recovery?                          | `202611/ups_nut_vs_powerpanel.md`                           |
| `docs/outage-timeline.md`                                     | Why can a clean shutdown leave the machine off?                  | `202610/ups_outage_recovery/ups_outage_recovery.md`         |
| `docs/drills.md` and `docs/actions.md` under **Battery test** | What do charge, runtime and a successful restart each establish? | `202610/ups_battery_and_restart/ups_battery_and_restart.md` |
| `docs/init.md` and `docs/safety.md`                           | How does a reviewed preview survive a change of privilege?       | `202611/nut_ups_cli_design/nut_ups_cli_design__final.md`    |
| `docs/init-rollback.md`                                       | What should a rollback restore?                                  | `202611/nut_ups_cli_design/nut_ups_cli_design__cld.md`      |
| `docs/bios.md`                                                | What can a firmware attestation prove?                           | `202611/nut_ups_cli_design/nut_ups_cli_design__gem.md`      |

Leave the generated CLI pages, doctor catalog, man pages and screenshots covered by
`tests/docs_gen.rs` alone. Keep both projects' `docs/design.md` focused on visual
design.

## Dotfiles (chezmoi)

Use the root `README.md`, which already serves as the feature manual. Near the top, add
the dotfiles index link and a short **Related research** paragraph for the two subjects
without a dedicated section. Cite `202612/usage_probe_scope.md` for background usage
polling and `202611/editor_language_server_updates.md` for editor processes that survive
an update. Put the other eight links where readers encounter the feature.

| README location                                                                               | Report path                                                                     |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| SSH clipboard, after the diagnostic guidance                                                  | `202611/mac_ssh_clipboard_xquartz_pbproxy/mac_ssh_clipboard_xquartz_pbproxy.md` |
| Agent video tools, on inspecting a clip                                                       | `202611/agent_video_tooling.md`                                                 |
| Region screenshots, on annotation and export                                                  | `202612/sshot_annotation/sshot_annotation.md`                                   |
| Region screenshots, on what the recipient sees                                                | `202612/screenshot_annotation__mus.md`                                          |
| Region screen recording, on recorder lifetime and delivery                                    | `202611/region_recording_keymap/region_recording_keymap.md`                     |
| Region screen recording, after the overlay privacy and subtitle discussion                    | `202611/macrec_keystroke_overlay/macrec_keystroke_overlay.md`                   |
| Internet ping menu bar, under Web check                                                       | `202611/tmux_ping_false_offline/tmux_ping_false_offline.md`                     |
| tmux roost, on the shared monitoring interface with a local cross-reference from tmux battery | `202612/public_monitoring_interfaces/public_monitoring_interfaces.md`           |

Also link the bounded-session overview beside the existing Roost project link in **tmux
roost**. Keep the two screenshot perspectives distinct. Use the canonical overlay
overview for both earlier filenames. Describe these studies as design background. Leave
the runbooks themselves untouched.

> [!decision] runbooks = replace Replace the private links in **SSH clipboard** and
> **Region screen recording** with the public research references above. Preserve the
> existing usage guidance.

> [!decision] runbooks = retain Put each public research reference first. Keep the
> existing runbook shortcut separately marked as requiring private access in those two
> sections.

## Acceptance checks

1. Parse the changed Markdown with a Markdown parser such as `markdown_it` with table
   support. Compare actual link destinations by source repository against the audited
   index. Require direct coverage of 2/2 Roost, 5/5 nut and 10/10 dotfiles entries in
   their own docs, plus the shared monitoring link in all three. Check the README
   routes, topic placements and specialist studies above separately. A link to an index
   alone cannot satisfy a topic.
2. Check all new local links and fragments against tracked files and rendered heading
   slugs. Verify the public research repository and branch, then match each target
   case-sensitively against `git ls-tree -r --name-only origin/main` in the opened
   research checkout. From audited report output, verify the 17 entries reach the 64
   additional Markdown studies and notes, and the index's two earlier filenames resolve
   to their canonical studies. This accounts for all 83 migrated documents. Do not fetch
   repository files over the web or read sidecar files directly.
3. Review the rendered link text and placement in each README and guide. Check that
   diffs introduce no private destinations, host details, local paths or operational
   data. With the default decision both old private links must be gone. If retained,
   only the two pre-existing restricted shortcuts may remain.
4. Run `git diff --check` and inspect status and the diff per repository. Run
   `prettier --check --prose-wrap=always --print-width=88 README.md` in dotfiles. Keep
   changes limited to hand-written documentation in the three projects. Leave `+dev`,
   the research sources, generated instructions, deployed `home/` files, historical
   changelogs and the Bob vault untouched. No live drills, device actions, regeneration
   or deployments for validation.
5. Report coverage and checks per repository. Use `/sase_final` with a docs commit for
   each changed checkout. Respect the configured chezmoi after-commit hook in
   `sase/sase.yml` (`chezmoi update -a --force`). Do not run it as a pre-commit test.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                     | Why                                                                                                          | Uses |
| -------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------ | ---: |
| cited-by | agent:bbugyi200.apollo.jb.f1 | prompt reference @plan:202612/public_research_links.md                                                       |    1 |
| read-by  | agent:jb.f1.f0               | Learn the linking conventions the approved plan established before writing a memory note that preserves them |    1 |

<!-- sase:referenced-by:end -->
