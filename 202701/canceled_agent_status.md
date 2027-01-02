---
tier: epic
title: Show a canceled task's agent as CANCELED, never FAILED
goal: 'When Bryan cancels an Obsidian task, every agent it stops reads CANCELED in
  a calm color under Done, on every SASE surface. A real failure still reads FAILED.

  '
phases:
- id: core
  title: Teach sase-core the CANCELED status
  depends_on: []
  size: small
  description: 'core: in sase-core, file CANCELED under Done, let it win over DONE
    in a finished group, archive it as interrupted, and carry stop_reason on the done
    marker wire.'
- id: status
  title: Read canceled turns consistently across SASE
  depends_on:
  - core
  size: medium
  description: 'status: in sase, pin the new core, settle the killed step and its
    agent together, and teach the TUI, CLI, mobile and remote rows to read the label.'
- id: rows
  title: Draw canceled rows and start writing the label
  depends_on:
  - status
  size: medium
  description: 'rows: in sase, show the reason, keep the right actions, skip unread
    marks and update docs and goldens. Start writing CANCELED and verify a real cancel.'
proposed_by: bbugyi200.athena.dev-68--review
proposed_with: codex/gpt-6.3-astra
parent_bead: dev-68
create_time: 2027-01-01 19:19:17
status: wip
bead_id: dev-68.1
---

- **PROMPT:** [prompts/202701/canceled_agent_status.md](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202701/canceled_agent_status.md)
- **BEAD:** [dev-68.1](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-68/dev-68.1.md)

# Plan: Show a canceled task's agent as CANCELED, never FAILED

This plan delivers task bead `dev-68`.

## What Bryan will see

When he cancels a task in Obsidian, Bob cancels the bead and SASE saves the agent's work
and stops it. Today the Agents tab shows a red failure. It should show this row.

```text
✓ Done ──────────────────────────────────────────── 12 agents
│  🎭 dev (Ø CANCELED) ×5 ◆ dev-67        18:48:57 · 5m05s
```

- The row uses the quiet slate of `STOPPED`. It adds nothing to the failed count and has
  no unread mark.
- One muted line replaces the red `ERROR` section in the detail panel.
  `Canceled: bead dev-67 was canceled, so its agent was stopped`.
- Working, queued, monitoring and plan review turns all show the same word.

## Why it says FAILED

The planner reproduced the failure with the real loaders and rebuilt markers for
`dev-67`. The runner wrote `outcome: stopped` and the reason to `done.json`. Two steps
in `src/sase/ace/tui/models/` lose that information.

1. `_dedup.py` merges the done row into the workflow row. The status becomes `STOPPED`,
   but the workflow's "exit code 143" error stays.
2. `_agent_status_apply.py` then sees that the newest child, the killed `main` step, is
   `FAILED`. Its failure rule (`newest_is_failure_frontier`) copies that onto the agent.

Hijacks escape both through `HIJACK_SETTLED_STATUSES`. The CLI, mobile, chat and remote
tabs currently show the stopped agent as `DONE`.

Bob needs no change. `sase-bob` already keeps work that a cancel ended from reading
`failed` on the Agent Card, and `bob-cli` does not choose this status.

## Design

**Why `CANCELED`.** SASE treats `STOPPED` as a skipped repeat slot and refuses to fork
or revert it. A canceled agent may have a chat and commits. The **▲ Stopped** group
means "needs you".

**Keep the outcome.** The done marker gains `status_label: "CANCELED"` and
`status_bucket: "Done"`. Agents keep `outcome: "stopped"`. Monitors and gates keep
`monitored` and `gated` with state `stopped`. Older unlabeled `stopped` markers read
`STOPPED`. Nothing is migrated.

**Ship the readers first.** Rust scans carry the label but drop the saved bucket. The
pinned core must know the word. Start writing it only once dismissal, fork and unread
handling are ready.

**Settle the killed step first.** Keep the session's failure rule so a later failed turn
still wins. In a finished group, failure outranks cancellation, which outranks success.
A canceled epic can have finished phases.

The governing SASE decisions are `decisions:canceled-bead-stops-agents`,
`decisions:stop-needs-a-request`, `decisions:rust-core-required`,
`decisions:guarded-recipes` and `decisions:check-full-is-explicit`.

## Rules for every phase

- Open `sase` and `gh:sase-org/sase-core` with `/sase_repo`. Run each printed memory
  command and work only in the printed paths. Never edit Bob vault files.
- In `sase`, read `ace.md`, `tui.md`, `tui_perf.md` and `lint_and_test.md` through
  `/sase_memory_read` with `-p sase`. Keep disk reads off render and key paths.
- Before a build, a test suite or another long CPU-heavy command, run
  `sase role request worker '<what and why>'` and follow its reply.
- Verify with `sase tool run check` in the repo you changed. Do not run `check-full`.

## Phase `core`: teach sase-core the CANCELED status

All paths are under `crates/sase_core/src/`.

1. In `agent_archive/status.rs`, bucket `CANCELED` as `Done`. Document and test the
   exception in `archive_outcome_for_status`. Return `interrupted` so the archive reads
   `○ WAS CANCELED`. Restart decisions use separate facts, including the stop request
   and bead cancellation.
2. In `agent_archive/group_status.rs`, return `CANCELED` when every member is in `Done`
   and at least one is `CANCELED`. Preserve all higher priorities. `STOPPED` with `DONE`
   stays `DONE`.
3. In `agent_cleanup/planner.rs` and `agent_hijack/eligibility.rs`, list `CANCELED`
   alongside `STOPPED`.
4. In `agent_scan/wire.rs` and `scanner.rs`, add an optional `stop_reason` to the full
   `DoneMarkerWire` with a serde default, like `strand_stood_down`. Test a round trip
   and an old record without it.
5. In `fleet_owner_facts.rs` and `fleet_contract/projection.rs`, cover the full path
   from owner facts to summary. Both currently default an unlabeled `stopped` to `DONE`.
   Use `STOPPED` there. Check that a labeled stop stays `CANCELED` with a terminal
   lifecycle even for a planner with a submitted plan. The owner's `display_status`
   takes precedence over the raw label.

## Phase `status`: read canceled turns consistently across SASE

Run `just ratchet-core-revision` first. Exit 2 means it applied a bump. Check that
`sase-core-revision.txt` includes the landed `core` commit so CI builds it.

**Load the turn**

1. Add `CANCELED_STATUS = "CANCELED"` beside the other shared statuses in
   `src/sase/agent/status_buckets.py`, and add it to `_TERMINAL_STATUSES`. Mirror
   `stop_reason` on Python's `DoneMarkerWire` in `core/agent_scan_wire_markers.py`.
2. Share the marker rule across `_done_filesystem_loaders.py`,
   `_done_snapshot_loaders.py` and `_compact_done_loaders.py`. A stopped agent shows its
   label or `STOPPED`. Skipped repeats stay `STOPPED`. Keep the turn's own settlement
   separate from a cached session label. A live monitor or custom gate can use free
   text.
3. In `_dedup.py`, let the stopped marker win over workflow status, errors, traceback
   and stale liveness, as for hijacks. Keep `HIJACK_SETTLED_STATUSES` hijack-only. In
   `_projected_record_restore.py`, selecting a compact workflow or step can put the
   traceback back. Preserve settlement there and load the reason even when the workflow
   row survived the merge.
4. In `_agent_status_apply.py`, settle the killed `main` agent step before mirroring.
   Match the turn's own marker by project file and artifact timestamp. Only change a
   failed or running step. Drop its error and traceback. Preserve completed work. A
   plain root normally keeps its own `DONE` for a finished follow-up. Mirror a canceled
   follow-up and its reason when it leads the session. Clear that reason when a later
   turn takes over. Leave `newest_is_failure_frontier` intact.

**Keep other views in sync**

5. Reuse the rule in `done_info_from_record`, `_base_record_status`, both completion
   paths in `sase agent show` (include the reason), and the editor and restart preview
   fallbacks. Check the actual CLI and mobile lists. The `parent_timestamp` filter
   currently drops finished coders and gates. Surface their cancellation without
   counting them as live in `integrations/agent_list_entries.py`.
6. In `_fleet_agents_status.py`, map the owner's `canceled` to `CANCELED`. Test a remote
   stopped gate through `_fleet_agents_rows.py`. Its `_apply_gate_member_status` must
   preserve the cancellation even when the owner also sends an older `turn_stop_status`.
7. Check terminal handling, especially `_PID_LIVENESS_EXEMPT_STATUSES`, cleanup, hijack
   and capacity. Test that a dead PID leaves a dismissable row using no slot. Keep
   unread and action rules separate from `STOPPED`.
8. In `core/dismissed_agent_completion.py`, preserve wait results after dismissal. Test
   before and after. Map a canceled agent to `stopped`. For monitors and gates, use the
   bundle's turn facts and `effective_done_outcome` because a stopped monitor or gate
   satisfies a wait.

**Prove it**

Use marker fixtures for these reader tests. The next phase enables the writers.

| Case                                              | Must read                        |
| ------------------------------------------------- | -------------------------------- |
| Workflow reports failure after cancellation       | `CANCELED`, no error, step too   |
| Forced kill during bead cancellation              | `CANCELED`                       |
| Canceled in the queue, before it started          | `CANCELED`                       |
| Canceled while it watches a monitor               | `CANCELED` on turn and session   |
| Canceled while a plan waits for review            | `CANCELED` on gate and session   |
| Canceled coder after an approved plan             | `CANCELED` on the session        |
| Canceled follow-up in a plain session             | `CANCELED` on the session        |
| Canceled epic with finished phases                | `CANCELED` on the clan           |
| `stopped` marker from before this change          | `STOPPED`                        |
| Skipped repeat slot                               | `STOPPED`                        |
| Exit 143 with a failed marker and no stop request | `FAILED`, with its error         |
| A later turn in the same session failed           | `FAILED`, no stale cancel reason |

Run the first case through full, snapshot, compact and delta loading, then select the
row and its step. Neither may regain a traceback. Repeat the later-failure case on
cached rows. Check another project's step at the same timestamp stays intact.

## Phase `rows`: draw canceled rows and start writing the label

Read `tui_screenshot.md` and `docs_writing.md` in the `sase` memory first.

1. **Row.** `_agent_list_render_agent_status.py` draws `Ø CANCELED` in bold
   `STOPPED_COLOR`. Put the branch before the gate and monitor styling, so every
   canceled row looks the same. The collapsed rail uses the same `Ø`, dimmed.
2. **Legend and maps.** Change the rail legend from "user-stopped" to "canceled or
   skipped". Add `CANCELED` to the status color and glyph maps that list `STOPPED` (node
   finder, jump-all, saved-group revival, workflow panel) and to
   `agents/status_style.py` for the CLI. Preserve live monitor and gate styling if their
   author chose the same text.
3. **Reason.** In `_agent_display_header_finish.py`, show `Canceled: <reason>` in the
   muted color when a reason is available. Omit the `ERROR` heading.
4. **Unread.** `is_unread_completed_status("CANCELED")` is false, so the cancel adds no
   dot, pill count or tab marker.
5. **Actions.** Keep retry, revert and dismiss. Allow fork with a saved chat. Test both
   chat cases and prove fork resolves for `stopped` as it does for `failed`. The footer,
   command palette and `_wait_helpers.py` must agree. Do not offer `kill`, `name` or
   `new w/ wait`.
6. **Filters.** `status:canceled` works in the Agents query and completes.
7. **Docs.** Update `agent-statuses.md` (new row), `bead-lifecycles.md` (say what a
   stopped agent shows, not only a queue entry), `agents-tab.md` (fork targets) and
   `integration-apis.md` (the `Done` bucket). Update the `?` help if it names statuses.
8. **Goldens.** Add a canceled agent to the PNG fixture that has the `STOPPED` slot, and
   one detail-panel snapshot with the reason line. Run `just fix-tui-screenshots` with
   selectors, look at each changed image, and confirm the word, color and alignment.

**Enable the label in this same commit**

- In `axe/run_agent_markers.py`, have `build_done_marker` add the label and bucket for
  `outcome == CANCELED_START_OUTCOME`. Only bead cancels write that agent outcome. Cover
  the runner, `end_not_started` and `bead_stop/settle.py`.
- For a stopped monitor or gate, use its `monitor_followup_canceled_reason` or
  `gate_followup_canceled_reason` to set the label, bucket and `stop_reason`. Share this
  across `monitor/supervise_finish.py`, `_proc_adapter_followup.py`,
  `settlement_recovery.py` and `gate_turn/_settlement_support.py`. On a confirmed
  cancel, omit recovery's synthetic missing-exit-code error. Fleet treats any marker
  error as failure. A staged monitor canceled before launch takes a separate path in
  `monitor/start_runtime.py`. Use its explicit `canceled` flag and reason. Keep ordinary
  stops and completed turns with suppressed follow-ups unchanged.
- Extend `tests/fakey/test_bead_cancel_e2e.py` to load the real canceled run and
  monitor. Check the label, bucket, reason and absence of errors. Verify a staged cancel
  in `tests/test_bead_cancel_runner.py` too.

## Landing

The land agent checks the result as a whole:

1. Confirm that CI on `sase` built a core that contains the `core` commit.
2. Rerun the extended cancel e2e test and the case table on the landed tree.
3. Look at the new goldens once more: calm, aligned, and clearly not a failure.
4. Before it closes this epic, record the return that `dev-68` requires:

   ```bash
   sase bead return dev-68 -o done \
     -s 'Agents of a canceled task now read CANCELED under Done, never FAILED' \
     -v 'Update SASE, dispatch a throwaway task, cancel it in Obsidian: its row reads Ø CANCELED under Done' \
     -e <sase commit SHA>
   ```

   A child epic's close does not replace this return. Then close the epic, and close
   `dev-68` with a note on what was verified if it is still open.

## Out of scope

- How cancels stop agents, save work or release workspaces.
- Agents that Bryan kills with `x`. They are dismissed at once and are a separate case.
- Any change to `outcome` values, waits, retries or recovery.
