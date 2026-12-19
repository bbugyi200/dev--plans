---
tier: tale
title: Preserve snippet save state and finish the SASE cutover landing
goal:
  Protect concurrent saves, retain draft scope and managed apply recovery across ACE
  snippet flows, then complete the nested landing through dev-q.3.
size: medium
proposed_by: bbugyi200.athena.dev-q.3.1.6.land
proposed_with: codex/gpt-6.3-astra
bead: dev-q.3.1.6
status: done
---

- **PARENT:**
  [202612/sase_cutover_land_fixes.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover_land_fixes.md)
- **BEAD:**
  [dev-q.3.1.6](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-q/dev-q.3.1.6.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-q.3.1.6.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md)
- **COMMITS:**
  - [71c84d4](https://github.com/bbugyi200/dev--plans/commit/71c84d40b2eca12e87529dc3ffd2a75697f80bf8)
    — docs(plans): complete snippet recovery and cutover plans

# Preserve snippet save state and finish the SASE cutover landing

Finish the remaining ACE save defects in `sase` and complete the interrupted
`dev-q.3.1.6` landing in this same tale. Both repair phases already closed done. The
ordinary single-conflict and existing-file tests pass, but the following additional
paths failed independent probes on SASE `786a2ad4b1`.

## Boundaries and starting point

Work from `+dev`. Use `/sase_repo` for `sase`, `gh:sase-org/sase-core`,
`gh:sase-org/sase-nvim`, `plans` and, if needed for read-only parity, `chezmoi` and
`snipstop`. Follow each reported AGENTS file. Change product code and tests only in
`sase`. Use `/sase_memory_read` for the bead and artifact rules in `+dev` and for
`ace.md`, `tui.md`, `lint_and_test.md` and `symvision.md` in `sase`. Use
`sase artifact read` for plan context. Keep the build inert. No global installs, real
chezmoi operations, live config changes, memory edits or external-store beads. Use
synthetic fixtures and report only counts, commit IDs and digest prefixes from private
catalogs.

Honor `dev-q` decisions `child_plans=auto`, `sase_core_dep=auto_git_or_crates` and
`mac_offline_policy=retire_now`. Preserve Rust ownership of planning, digests, writes
and apply under `decisions:rust-core-required`. Follow `decisions:guarded-recipes`,
`decisions:check-full-is-explicit`, `decisions:global-install-is-human-only` and
`decisions:handoffs-end-through-host-completion`. Use the printed core path as
`SASE_CORE_DIR` for `just install-venv` and subsequent checks in `sase`.

## Repair the save flow

1. **Keep the logical config and the source file distinct.** In an isolated temporary
   HOME, seed matching `.config/snipstop/snippets.yml` and
   `.local/share/chezmoi/home/dot_config/snipstop/snippets.yml` with
   `settings.chezmoi: true`. Put a logging fake `chezmoi` first on PATH. Calling
   `write_snippet_sync` with the resolved source path saves bytes but returns
   `via_chezmoi=False` with no apply target or retry. Using the logical read path
   invokes targeted apply correctly. The default `gT` Add destination also passes the
   source and lists the same file twice.
   - In `src/sase/ace/tui/`, carry the read path from `SnippetConfigLocation` /
     `SnippetSaveTarget` through `modals/unified_macro_save_support.py`,
     `unified_macro_save_modal.py`, `snippets_panel_catalog.py` and the corresponding
     form/action results. Preserve both paths for `gt`, `gX` and `gT`. Use the logical
     path for Rust-backed mutations and the resolved write path for the digest,
     fingerprint, conflict review, and source commit. Keep any fallback location
     indexing off the event loop in `actions/agent_workflow/_prompt_bar_save_macro.py`.
   - Fix `_prompt_bar_save_macro_snippets.py` and the panel write route. Deduplicate
     managed destinations by physical target, including the contribution path. Keep
     unmanaged files and project overlays direct. Check that the resolved destination
     still corresponds to the selected source. Preserve the saved digest on partial
     success and offer one-key retry of only the apply target. Avoid duplicate writes or
     a second automatic apply. Keep macro-mode authoring unchanged.

2. **Protect first writes and repeated conflict recovery.** A `gX` row indexed before
   the file exists has an empty digest. Creating the file with the same trigger before
   confirmation lets `force=True` replace it silently. Use the existing Rust empty-bytes
   digest for a known missing file at the guard boundary, including new `gt`
   destinations. Distinguish unreadable files from absent ones. Never turn an I/O error
   into an unguarded overwrite.
   - Extend the existing `test_snippet_pane_conflict_reload_refreshes_digest_then_saves`
     scenario. While the first conflict is open, press `d`, change the file again, press
     Enter to retry and then `r` at the second conflict. `_recover_snippet_conflict`
     loses `on_digest_refreshed` on the recursive save. The toast claims success while
     the pane still has the old digest. Keep the recovery state across every retry.
     Refresh a consistent fingerprint and source digest off-thread on Reload, including
     edits while the modal was open. Retry only against the version reviewed. Check the
     originating pane identity and generation before applying state or notifying. Never
     retarget a replacement pane.
   - The `gX` result currently has no refresh callback. Make Reload return to a usable
     draft with its trigger, destination, scope and refreshed guard. Keep the
     originating prompt text and caret intact. Preserve the draft on cancel. Verify the
     next save and a further concurrent edit.

3. **Keep the chosen scope through confirmation and recovery.** An existing single-line
   `scopes.sase` entry reaches the pane as `sase` but `SnippetSaveConfirmModal` infers
   `global` again. A `Ctrl+G` choice at confirmation also reverts on conflict Reload.
   Persist scope and explicit override state on the correct pane through both Reload
   paths and retries. Keep smart inference for new drafts until explicitly overridden.
   Compare the stored destination scope and proposed scope separately in the existing
   preview, diff and `_is_no_change`. It currently renders both bodies in the proposed
   scope, so a scope-only change silently closes without writing. Use the existing
   Rust-backed move operation for an intentional change of an existing definition's
   scope, respecting collisions, caller rewrites and digest guards. Reuse the panel edit
   logic where appropriate. Preserve true no-ops and intentional shadows.

## Verify the fixes

Add regressions in `tests/ace/tui/actions/test_prompt_save_snippet_pane.py`,
`test_prompt_save_macro_targets.py` and the relevant panel/modal tests. Exercise the
actual location discovery and Textual flows, including unchanged-body scope changes,
nested conflicts, draft/caret retention, first-file races and managed save / failed
apply / retry. Use the real Rust planner with fake apply in a temporary HOME. Assert the
fake receives the logical target, retry leaves source bytes intact, and conflicts do not
apply. Run the affected tests plus the proc inventory and gear-lane tests. Inspect any
affected visual snapshot changes. Run `just fix`, `git diff --check`, `just docs-check`
and `sase tool run check` in the opened SASE checkout. The last command runs the guarded
`just check`. Never run `just check-full`.

## Finish the landing in this tale

Complete these steps with the verified working tree. No later land agent will resume
this work. Do not wait for this tale's commit SHA, push or CI. Never use `--force` for a
successful close. If an ancestor is incomplete or ambiguous, record the concrete blocker
on it and stop the rollup there.

1. From `+dev`, reread `dev-q.3.1.6`, its two phases, `dev-q.3.1` and `dev-q.3` via
   `sase bead read <id> -r "<reason>"`. Review `plan:202612/sase_cutover_land_fixes.md`,
   `plan:202612/sase_cutover.md` and the manifest contract in
   `plan:202612/snipstop_migration_umbrella.md` via audited reads. Recheck closure,
   resolutions, plan links and drift against the audited remote heads below. Integrate
   any overlapping changes. SASE pins the landed Phase 1 SHA
   `60dc98f8472f3835923fcd72abee2b1c4a9d82a5` including `833d043e`. Its successor
   `6c288c2a` only changes gateway behavior. Preserve the contract pin
   `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5`. The phase checks passed in core and SASE,
   including three headless Neovim smokes. Recheck affected parity and smoke evidence if
   drift touches those paths.

2. Post `ROLLOUT MANIFEST · sase-cutover` on `dev-q.3` via `sase bead note` using the
   parent plan's exact block and the verified already-landed SHAs. The audited baseline
   is

   ```text
   ROLLOUT MANIFEST · sase-cutover
   landed:             sase-core@6c288c2a34b5aed9e8e7f567f23214cfbc990e3d, sase@786a2ad4b1162e21599c64a12dbe5adb1aa06373, sase-nvim@1d04cc83ddb1f2061950aeba79e9788a08b85c3a
   digests:            golden_vectors=sha256:53274ffaad6297a3, sase_parity=261 (sha256:5daf026daaa70453)
   patch_artifact:     none
   install_steps:      athena -> apollo -> mac (best-effort) via the approved rollout gate with SASE_GLOBAL_INSTALL_BYPASS, including SASE, sase-core, sase-macro-lsp and sase-nvim
   activation_steps:   reconcile post-seed drift first, verify parity on athena and apollo, then retire both legacy keys and five promoted prose macros under retire_now, run chezmoi just check, commit and run chezmoi update -a --force
   live_checks:        sase core health, sase doctor -C config.retired_ace_snippets (WARN before retirement, OK after), sase snippet list -f json with composed alias parity and zero diagnostics
   rollback:           reinstall prior SASE, core, LSP and Neovim revisions and restore sase.yml from Git if retired, keeping snippets.yml intact
   ```

   Label the SASE SHA as the landed base and identify this additional verified save
   repair by its tale link and bead in the same note. Tell `dev-q.7` to include that
   repair when resolving the deployed SASE revision at the rollout gate. Never invent a
   SHA. The land audit verified 130 definitions, 129 aliases and two spellings from one
   retained parameterized macro. The digest uses compact sorted UTF-8 JSON of the
   trigger to composed template map with `ensure_ascii=False`. One legacy edit after
   seeding is recorded on `dev-q.7`. Reconciliation and live checks belong to that gate.

3. Run `sase bead epic-symbols dev-q.3.1.6` and inspect SASE's local and remote master
   Justfile because the host has no Justfile. Resolve every listed symbol by wiring,
   privatizing, deleting or applying a justified non-test pragma. Re-key only for an
   identified open later consumer. Rerun until empty. Run
   `sase bead close dev-q.3.1.6 --note "<verification>"` with concrete test results,
   drift, fixes, manifest and triage. The only proposal, `dev-q.3.1.6.2` note 1, was
   independently reproduced, filed as ready `dev-r` for pre-existing macro discovery
   divergence and forwarded to `dev-q.3`. No declines or child NO COMMIT entries. Run
   `just symvision` in SASE with the opened core path. Set only frontmatter
   `status: done` in the opened plans repo's `202612/sase_cutover_land_fixes.md`.

4. Run `sase bead read dev-q.3.1.6 -r "Need the parent link"`. Recheck parent plan
   `dev-q.3.1` note 4, all descendants and notes, linked plan readiness and post-child
   drift. Confirm `6e096579ad` recovered `dev-q.3.1.3` note 7 and `33088cb5ba` satisfies
   parent notes 2 and 3 with the tested apply retry inventory. The prior five forwarded
   and five resolved reports are documented in note 4. Run
   `sase bead epic-symbols dev-q.3.1`, clean as above and run
   `sase bead close dev-q.3.1 --note "<what you rechecked>"` once ready. Confirm with
   `just symvision` in SASE and set frontmatter `status: done` in
   `202612/sase_cutover.md`. Verify the manifest and phase requirements and run
   `sase bead close dev-q.3 --note "<verified scope, SHAs and manifest>"`. Leave
   umbrella `dev-q` open for its land agent. Verify both plan edits and bead statuses.
   Finish with `/sase_final` for all changed repos.
