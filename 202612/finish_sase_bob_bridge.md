---
tier: tale
title: Finish the Bob block reader and land dev-z.3.1
goal:
  Enforce planning and exact recipe checks across dispatch retries, prove privacy with
  real tools, and close dev-z.3.1 and dev-z.3.
size: medium
proposed_by: bbugyi200.athena.dev-z.3.1.land
proposed_with: codex/gpt-6.3-astra
bead: dev-z.3.1
create_time: 2026-12-20 10:18:42
status: done
---

- **PARENT:**
  [202612/sase_bob_bridge.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_bridge.md)
- **BEAD:**
  [dev-z.3.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-z/dev-z.3.1.md)

# Finish the Bob block reader and land dev-z.3.1

Complete the remaining bridge fixes in `sase-bob` and close the nested epic and its
parent phase in this same turn. The four closed phases delivered commits `3634233`,
`aca0991`, `37ca679`, and `fbc2003`. The lander reviewed all nine child notes, the phase
diffs and the upstream changes. The range from `7072cfc` through `fbc2003` had no
unrelated commits. Read the landing note on `dev-z.3.1` for reproductions and completed
follow-up triage. Check for newer commits before landing and integrate any that touch
this work.

Use `/sase_repo` from dev to open `sase-bob`, `sase`, `gh:sase-org/sase-core`,
`gh:sase-org/sase-research-artifacts`, and `bob-cli` with a specific reason for each.
Use only the returned paths. Limit implementation edits to `sase-bob`. Keep the approved
bare fence, deprecated tag fallbacks, and individual human confirmation for command
substitution under both launch authorities. Follow `decisions:task-owned-sase-blocks`,
`decisions:rust-core-required`, and `decisions:project-labels-never-keys`. Keep analyzer
semantics in the existing Rust-backed adapter. Use project display names in user-facing
text. Keep raw recipes out of the ledger, diagnostics and notification text.

## 1. Apply the full analysis consistently

In an isolated vault with both modes enabled, the recipe
`#research_swarm(plan=true) Check docs` reported all five stores but size medium.
Disabling plan mode still allowed it. In `src/bob_sase/sase_block.py`, check planning
independently of research in `_mode_prerequisite_refusals`. A planning swarm must retain
research delivery while requiring both modes, enforcement, research support and
delegated parent close. Derive size from `plan_requested` for blocks. Use large whenever
true and medium otherwise. Preserve legacy sizes.

Make `commands._preview_request` reflect the actual decision for the authored block. It
currently drops prerequisite failures when resolution returns no metadata and can mark
plain `#agent` allowed for a disabled `#plan` recipe. Show the refusal and use the
derived size and stores where applicable. Keep the existing no-block preview behavior.
Test both planning settings, missing delegated close, and visibility when only plans or
primary is public or unknown. Assert private sources are protected through real
`SaseDirectory.visibility` forwarding, including on recheck. Confirm that scan, intake,
draft, binding and preview agree for a planning swarm.

## 2. Keep the reservation intact on recovery and at the gate

Reuse the existing draft and launch comparisons. Factor shared checks for the live block
and the recovered bead where useful. A present recipe must match the reserved revision
and the exact hash of the stored bead text. An absent recipe must stay absent on both
sides. Verify the derived mode, size, linker, gate flag, destination and exposure
against the reservation before reusing a draft or binding a pending generation.

- In `reactions.py`, let a new redo capture the current recipe once. After reservation
  compare subsequent analyses against `made`. Currently `_checked_redo_line` discards
  the result, and attachment-manifest matching alone cannot detect altered bead text.
  With `tests/test_reactions.py`'s `_prepare_redo`, fail the draft once and edit, remove
  or add the block. Also simulate a crash after create and tamper with the stored text
  or digest. Each retry should hold as changed before binding, with no duplicate
  creation or budget debit. Verify unchanged recovery succeeds.
- In `claim.py`, handle interrupted claims the same way. A reserved claim with edited
  text currently raises a raw `ValueError`. Return a safe conflict on drift, including
  when adopting a recovered bead. Use the reserved linker flag in initial and replayed
  delivery instructions for block requests. Today a linker-disabled swarm can tell the
  lead to produce `__final.md` purely because configuration enables a linker. Preserve
  configured defaults for legacy claims.
- In `launch_gate.py`, preserve the actual reason from `_member`'s recheck. A paused
  command-substitution request currently becomes `changed`. Keep temporary deferrals
  retryable and require an individual gate after recovery. Test that genuine vault and
  bead drift prevents submission and ordinary approved grants, and that command
  substitution never gets a grant. Pass the harness analyzer through
  `tests/test_launch_gate.py`'s `draft_and_claim` too. All four command-substitution
  cases passed with that injection in the lander's isolated probe.

## 3. Repair the v2 evidence and exercise the real path

Use the source setup in `sase-bob`. Set `SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` to
the opened SASE and Rust core paths, run `just install-venv`, and install the opened
research provider with
`uv pip install --python .venv/bin/python --no-deps -e <provider-path>`. Check the
analyzer and research macro probes. The cached published core wheel alone lacked both
`analyze_sase_block` and `validate_task_dispatch`. Build debug Bob in the opened
`bob-cli` with `cargo build --locked --bin bob`. Use the absolute debug binary under
`CARGO_TARGET_DIR` if set, otherwise under the checkout's `target`. Use disposable
vaults only.

- Address dev-z.3.1.1 proposal 2 in `tools/record_bob_fixtures.py` and
  `tests/fixtures/bob`. Record genuine v2 requests with present, absent and invalid
  cases including the framed request and intent digests. The current hand-derived v2
  file copies both from v1. Preserve explicit v1 and future version tests. Keep
  recording deterministic, verify a second recording and avoid unrelated fixture churn.
- Strengthen `tests/e2e/real_sase_blocks.py` and its assertions. Compare exact payloads
  after Bob's structural dedent and single framing newline removal, including meaningful
  whitespace. Check stored size and linker facts on the beads and preservation after
  binding. Run the real dry-run compiler on the plan and swarm cases as well as the
  modifier. Exercise a planning swarm. Check both digests in the human gate preview.
- Put a distinct private marker inside the refused recipe. Match the exact v2 Bob input
  leaf using `BobRequestExpectation.sase_block`, validate the envelope and scan the
  collected responses with only the intended allowances. The current proof passes an
  empty expectations map and discards the blobs. Scan the public project's actual stores
  using the mixed privacy helpers alongside shared ledger, gates, logs and
  notifications. `output_blobs()` alone enumerates the private project's issues. Assert
  zero drafts on the initial refusal and on retick. Cover disabled overrides and both
  legacy-tag conflicts. Keep the standalone legacy paths passing.
- Correct the affected fixture notes and dispatch/preview docs. Read
  `public_research_links.md` through `/sase_memory_read` before editing docs.

## 4. Verify and finish the landing in this turn

In `sase-bob`, run focused regressions, `sase tool run check` (the guarded `just check`
per `decisions:guarded-recipes`), and `git diff --check`. Run
`BOB_E2E_BIN=<absolute-debug-bob> just e2e` with the source paths exported. Record
actual results, including the block and privacy suites. Investigate failures and fix any
bridge regressions. The separate research setup issue is dev-15. The real plain-task
claim failure is dev-16. If that failure persists, isolate the underlying exception and
confirm independence from this epic before treating it as external. Record evidence on
dev-16. Do not weaken tests or wait for independent tasks. No global installs or
restarts. Follow `decisions:global-install-is-human-only` and
`decisions:bob-cli-releases-ride-a-daily-train`. The lander's isolated installed doctor
already reported the analyzer and requests v2 available.

Finish from dev before the host commits. No step depends on this turn's commit SHA, push
or CI. Use the audited bead and artifact commands and the applicable memory and
repository skills.

1. Recheck `dev-z.3.1` and its four completed phases. Run
   `sase bead epic-symbols dev-z.3.1`. Resolve every listed exemption or re-key it only
   to a still-open later bead that needs it. The initial scan was empty. Never force a
   successful close.
2. Run `sase bead close dev-z.3.1 --note "<verification>"`. Replace the placeholder with
   the source and commit review, drift review, decisions, fixes and verification
   results. Include all proposal outcomes from the landing note. The three setup reports
   from .1, .2 and .3 share dev-15, .1's v2 fixture was corrected here, and .4's
   direct-claim report is dev-16. All four children have commits. Resolve any rejection
   normally.
3. After close run `just symvision` if available. Neither dev nor `sase-bob` offered it
   at audit time. Open the plans sidecar with `/sase_repo`, read
   `plan:202612/sase_bob_bridge.md` via `sase artifact read` with a reason, and set only
   its frontmatter `status: done` in `202612/sase_bob_bridge.md` at the returned plans
   path. Verify the change with an audited read or metadata check.
4. Run `sase bead read dev-z.3.1 -r "Need the parent link"` and
   `sase bead read dev-z.3 -r "Verify the parent bridge phase before closing"`. Confirm
   Phase 3 is satisfied, then run `sase bead close dev-z.3 --note "<what you verified>"`
   with the concrete bridge evidence. Leave the containing legend `dev-z` and its plan
   to its waiting land agent. Verify both closes and finish through `/sase_final`.
