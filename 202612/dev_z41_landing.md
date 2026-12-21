---
tier: tale
size: medium
title:
  Land dev-z.4.1 by fixing recipe completion keys and finishing the bob-sase rollout
goal:
  Inside task recipes, bob-sase completion alone owns Esc, Enter, Tab and the arrow keys
  with Obsidian's tag suggest suppressed; bob-sase is ignored by vault Git and enabled
  per the decision; dev-z.4.1 and its parent phase dev-z.4 are closed with full
  verification.
decisions:
  enable_bob_sase:
    ask:
      Should the landing enable Bob SASE in the live vault in the same commit that
      ignores its folder?
    choices:
      enable:
        Recipe surfaces go live on each host after its next plugin sync and Obsidian
        restart
      leave_disabled:
        Bob SASE stays deployed but inert until Bryan enables it in Obsidian Settings
    default: enable
    why:
      bob-snippets was enabled the same way on 2026-12-19, and the epic goal is a live
      surface
    answer: enable
proposed_by: bbugyi200.athena.dev-z.4.1.land
proposed_with: claude/opus
bead: dev-z.4.1
decided_by: auto
create_time: 2026-12-20 18:10:31
status: done
---

- **PARENT:**
  [202612/obsidian_sase_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)
- **BEAD:**
  [dev-z.4.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-z/dev-z.4.1.md)

# Land dev-z.4.1: fix the recipe completion key conflict, finish the bob-sase rollout, close the epic

This tale finishes the landing of epic `dev-z.4.1` (plan
`plan:202612/obsidian_sase_surfaces.md`). `dev-z.4.1` is Phase 4a of legend `dev-z` and
was commissioned by phase bead `dev-z.4`. The land agent has already done the
verification and follow-up triage. Its findings are notes on the epic: run
`sase bead read dev-z.4.1 -r "Need the landing findings and follow-up triage"` and read
the notes `LANDING FINDING` and `FOLLOW-UP TRIAGE`. Do not redo that work. This tale
fixes the one epic-caused defect, finishes the epic-caused rollout gap, and then closes
the epic and its parent phase.

## What the land agent already verified (bob-plugins `85d9bf18`, bob-cli `15cde8c1`, chezmoi `35e962f7`)

- All ten phases are closed, and every child note was addressed. No child has a
  `NO COMMIT` note. The work follows `delegate_presets = block_recipes`.
- Every phase commit carries its bead ID:
  - bob-plugins `98d195ff`, `2c805d75`, `4aa58c4b`, `1c65d6c6`, `c7bd28b6`, `d4be00e8`,
    `2d72101f`, `7b78824c`, `17a5458d`, `8f080785`, `85d9bf18`;
  - bob-cli `79ac8daf`;
  - chezmoi `0deea0d7`, `35e962f7`.
- All 22 plugin fixture mirrors match current bob-cli `tests/fixtures/` byte for byte:
  the 13 data mirrors plus their READMEs.
- The landed tree passes these checks:
  - `npm run build:check` and `npm run docs:check`;
  - 565/565 focused tests, run with `BOB_SASE_INTEGRATION=1` and `BOB_CLI_DIR`. They
    cover all 11 `scripts/test-*-copies.cjs` guards, the bob-sase, Delegate, task-reqs,
    anatomy and tag-mark suites, and the real `sase lsp` integration test;
  - `npm run test:e2e:sase` and `npm run test:e2e:snippets` (428 assertions);
  - the Task Card Delegate E2E and the task-anatomy E2E.
- Real Obsidian smoke with a real `sase lsp` (`file:explicit:9bb370c887ba4cbcafc49f8a`,
  wrappers `file:explicit:66a4a4474a984fdb1e3dd357` and
  `file:explicit:26f77ebd1bae2f338b38b325`) passed with zero renderer exceptions:
  - tokens from a 10-type legend, diagnostics, hover and completion;
  - `rs` and `wb` snippets expanding inside the payload, with `#{project}` bound from
    `+dev`, and staying inert in prose;
  - the recipe card in Reading View and Live Preview.

  The `nosase` variant (no `sase` on PATH) also passed: lexical tokens, snippets, and a
  card with only the lexical `+project` badge.

- chezmoi lists `bob-sase` in `plugins.sync`. `forw` is fixed, and all 17 `scopes.sase`
  entries are live.
- `bob plugins sync --repo <checkout> --no-pull --dry-run` reported 0 to copy and 0
  skipped.
- No integration is needed with changes that landed since the epic started:
  - bob-plugins `e24aa2d0` is an unrelated nav safe-reload fix that predates every
    phase;
  - the bob-cli changes are gcal work and touch no fixtures;
  - sase-core and sase-bob have nothing that touches `sase lsp` or `sase bob preview`
    output.
- `sase bead epic-symbols dev-z.4.1` and `sase bead epic-symbols dev-z.4` list no
  entries, and the dev repo has no Justfile.

## Step 1: stop Obsidian's core tag suggest from opening inside task recipes (bob-plugins `plugins/bob-sase`)

Open the repository with `sase repo open gh:bobs-org/bob-plugins -r "…"` and read its
`AGENTS.md`. Edit `src/` fragments only, run `npm ci` and then `npm run build`, keep
each fragment at or under 1000 lines, and never hand-edit `main.js`.

**Defect.** Inside a direct-child `sase` payload, typing `#` opens two popups at once:

- Obsidian's core tag `EditorSuggest`. The probe showed
  `app.workspace.editorSuggest.currentSuggest` as the core tag suggest, with a visible
  `.suggestion-container` that lists vault tags such as `task`. Its `onTrigger` has no
  code-context check.
- The bob-sase completion popover (`068-completion.js`).

Obsidian's `Keymap.onKeyEvent` consults only the top keymap scope. Whichever popup opens
last owns that scope:

- The core suggest's scope holds ArrowUp/Down, PageUp/Down, Home/End, Ctrl+P/N, Enter,
  Escape and Tab. When it lands above bob-sase's Ctrl+n/p scope, it calls
  `preventDefault`, and `SaseCompletion.onKey` bails on `event.defaultPrevented`.
- This happens reliably once the server is warm, for example after one
  `bob-sase:show-hover`. Esc then leaves the bob-sase popup open: 8/8 with Vim off and
  4/4 with Vim on, with bob-snippets on or off. Enter and Tab insert Obsidian's `#task`
  tag instead of the sase item.
- In the cold ordering, both popups stay visible at once.

Only Ctrl+[ and Ctrl+Space still work. `npm run test:e2e:sase` missed this because it
uses the fake server, dismisses with Ctrl+[ after typing `#`, and presses Esc only after
a quick fix.

**Fix.** Make bob-sase the only suggestion source inside direct-child payloads:

- Obsidian's manager `app.workspace.editorSuggest` exposes `suggests`, `currentSuggest`,
  `trigger(editor, file, openIfClosed)` and `close()`. `trigger` asks each suggest in
  turn, or calls `close()` when none matches. These names are unminified.
- Wrap `trigger` so that when
  `this.fenceAt(editor.cm, editor.cm.state.selection.main.head)` returns a fence, the
  wrapper calls the manager's `close()` and returns without consulting any suggest. In
  every other position it delegates to the original `trigger`. Use the same direct-child
  payload check that completion and hover use: marker lines, nested fences, non-task
  fences and non-`sase` fences do not count.
- Apply the guard whenever bob-sase is loaded, including mobile, the no-`sase` fallback
  and `enabled: false`. Vault tags are never recipe syntax.
- Feature-detect the manager shape and skip silently when it is missing. Install the
  wrapper through the plugin lifecycle and restore the original method on unload.
- Reuse the cached per-`Text` snapshot and its marker gate, so notes without a `sase`
  fence pay only that cheap check.
- Put the guard in its own small fragment registered in `src/fragments.json`. Add it to
  `docs/bob-sase.md` and to the `docs/develop/editor-performance.md` inventory, and
  regenerate the docs inventory.

**Tests.**

- Unit tests in `scripts/test-bob-sase.cjs`, against a fake `editorSuggest` manager:
  - inside a direct-child payload, `trigger` calls `close()` and never asks a suggest;
  - prose, marker lines, nested fences, non-task fences and non-`sase` fences delegate
    to the original;
  - unload restores the original;
  - a missing manager is a no-op.
- Extend `scripts/test-bob-sase-performance.cjs` if the guard adds per-keystroke work.
- E2E in `scripts/obsidian-sase-e2e.cjs`. The fixture already has the vault tags `#task`
  and `#plan`.
  - After a `bob-sase:show-hover` to warm the server, type `#` in the payload. Assert
    that no `.suggestion-container` is visible and that
    `app.workspace.editorSuggest.currentSuggest` is null.
  - Assert that plain `Escape` dismisses the bob-sase popup and keeps Vim insert mode.
  - Assert that `Enter` and `Tab` each accept the bob-sase item, not `#task`.
  - As a prose control, type `#ta` on a prose line and confirm Obsidian's tag suggest
    still opens there.
  - Confirm the new E2E assertions fail against the unfixed `85d9bf18` bundle.
- Run the land repro `file:explicit:6d803158700c84870b2c2b10` with
  `sase artifact read <ref> "<reason>"`:
  1. Save it into a fresh scratch directory. Save the two wrapper artifacts beside it as
     `sase-real.sh` and `snipstop-real.sh`, and make both executable.
  2. Run it as
     `env HOVER=1 DIAGLINE=0 SNIPPETS=0 VIM=0 LOOPS=4 xvfb-run -a node --experimental-websocket <repro>.cjs <bob-plugins-root>`.
  3. Repeat with `VIM=1`, `SNIPPETS=1`, and `KEY=Enter` / `KEY=Tab`.

  Every loop must report `closed`, and with `KEY=Enter`/`KEY=Tab` the payload line must
  hold the sase item rather than `\t#task`.

**Verify and deploy.**

1. On the integrated checkout, run `npm run build:check`, `npm run docs:check`,
   `npm test`, `npm run test:e2e:sase`, `npm run test:e2e:snippets` and
   `xvfb-run -a npm run smoke:obsidian`.
2. Run the real-LSP smoke `file:explicit:9bb370c887ba4cbcafc49f8a` (args
   `<bob-plugins-root> real`, then `<bob-plugins-root> nosase`). Use `/sase_monitor` for
   long runs.
3. Retry a known intermittent perf failure on an unchanged tree before calling it
   pre-existing. The `api.taskLinks` typed-keystroke p95 flake is already filed as
   `dev-19`; `+1` it with `/sase_new_task` instead of filing a new task.
4. Deploy with `bob plugins sync --repo <checkout> --no-pull -p bob-sase`, with
   `--dry-run` before and after. Follow the overwrite-refusal procedure in `AGENTS.md`
   and never pass `-F`.
5. Rerun the smoke with `--deployed-vault "$HOME/bob"`.
6. Commit through `/sase_final`.

## Step 2: finish the bob-sase vault rollout (live vault `~/bob`)

The `dev-z.4.1.5` rollout skipped the documented step "add `.obsidian/plugins/<id>/` to
the vault `.gitignore` yourself", which is in bob-plugins `docs/develop/deployment.md`.
The bob-snippets rollout followed that step on 2026-12-19. As a result, `bob vault-sync`
has committed bob-sase's three managed files since 2026-12-20 15:41. `bob plugins list`
also warns that bob-sase is deployed but not enabled.

1. Read the `obsidian.md` reference memory with `/sase_memory_read`. Confirm with
   `bob vault-sync status --json` that no sync is running.
2. In `~/bob/.gitignore`, add `.obsidian/plugins/bob-sase/` to the custom-plugin block,
   keeping alphabetical order between `bob-project-tasks/` and `bob-snippets/`.
3. Untrack the three managed files and nothing else:
   `git -C ~/bob rm --cached -- .obsidian/plugins/bob-sase/main.js .obsidian/plugins/bob-sase/manifest.json .obsidian/plugins/bob-sase/styles.css`.
   The working copies stay in place.
4. Leave bob-emoji alone (task `dev-17`), and leave vault notes and every `data.json`
   untouched.
5. Run `bob vault-sync` to commit and push the vault changes, then check the result:
   - `git -C ~/bob log -1 --stat` shows the ignore line, the three index removals and
     any enablement change;
   - `git -C ~/bob check-ignore -v .obsidian/plugins/bob-sase/main.js` names the new
     line;
   - `bob plugins sync --repo <checkout> --no-pull --dry-run` no longer prints any
     bob-sase `vault_ignore` warning. The bob-emoji warning stays.

> [!decision] enable_bob_sase = enable Before the `bob vault-sync` commit, append
> `"bob-sase"` to `~/bob/.obsidian/community-plugins.json`, keeping the existing JSON
> formatting. The enablement warning must disappear from the dry run.

> [!decision] enable_bob_sase = leave_disabled Do not touch `community-plugins.json`.
> Record in the close note that Bob SASE stays deployed but disabled until Bryan enables
> it in Obsidian Settings → Community plugins.

Record in the close note what happens on the other hosts. apollo and the Mac drop their
Git-delivered bob-sase copies at their next vault pull. Their next `bob plugins sync`
redeploys bob-sase, because chezmoi already lists it in `plugins.sync`. No host runs
that sync automatically.

## Step 3 (final): close out epic dev-z.4.1 and its parent phase dev-z.4

1. Run `sase bead epic-symbols dev-z.4.1`. For every listed `--epic-symbol` entry,
   either resolve the symbol (wire it up, privatize it, add a non-test pragma, or delete
   it), or, only when a still-open later bead needs the exemption, re-key it to that
   bead. None were listed at planning time.
2. Report to `dev-z.4` and to `dev-z.6`, whose migration consumes the Delegate behavior.
   Use `sase bead note dev-z.4 "…"` and `sase bead note dev-z.6 "…"`, and include:
   - revisions:
     - bob-plugins `98d195ff`…`85d9bf18` plus this tale's bob-plugins commit (cite it as
       "the dev-z.4.1 landing commit"; do not wait for its SHA);
     - chezmoi `0deea0d7` and `35e962f7`;
     - bob-cli `79ac8daf` (the `#agent` capsule contract), with the fixture mirrors
       byte-identical to current bob-cli;
   - API surface:
     - `app.plugins.plugins["bob-sase"].api` v1, with `fenceAt(view, pos)`,
       `isRecipeOpener(view, line)`, `effectiveProject(path, line)` and
       `isCompletionOpen(view)`;
     - the twins' `taskSaseFences(contents[, globalFilter])`,
       `taskSaseBlockSet(contents, taskLine, payload[, options])` and
       `taskSaseBlockSlot(contents, taskLine[, options])`, all with zero-based
       `taskLine`;
   - Delegate behavior under `block_recipes`:
     - `e` edits or inserts the Zone 3 fence;
     - Do arms `#agent` only;
     - Plan and Research arm `#agent` and merge `#plan` or `#research_swarm`, with a
       Before/After confirmation whenever the merge would replace macro arguments or
       framing text;
     - arming removes `#agent_plan`/`#agent_research` from the same task line, and new
       delegations never write the legacy tags;
     - Tags `g` toggles `#agent` and leaves the recipe intact;
   - the test evidence from Step 1 and the land checks above.
3. Close the epic with `sase bead close dev-z.4.1 --note "<verification>"`. The note
   covers:
   - the land verification above;
   - this tale's fix, test, deploy and vault results, including the `enable_bob_sase`
     outcome and the other-host consequence;
   - the follow-up triage outcomes, restated from the `FOLLOW-UP TRIAGE` note:
     - `dev-17` (bob-emoji vault tracking);
     - `dev-18` (sase-core Jinja semantic tokens);
     - `dev-19` (taskLinks perf flake);
     - the glyph `DISCOVERED ISSUE` on `dev-z`;
     - the repeat-smoke proposal, declined because it was resolved by later phases'
       deployed-vault smokes;
     - the bob-sase vault and enablement proposals, resolved by Step 2.
4. Run `just symvision` if a Justfile provides it. The dev repo had none at planning
   time; say so in the note.
5. Set `status: done` in the frontmatter of the epic's plan file. That is the PLAN path
   `sase bead read dev-z.4.1` shows for `plan:202612/obsidian_sase_surfaces.md`, which
   currently reads `status: wip`.
6. The parent `dev-z.4` is a phase bead. Confirm this child plan delivered its whole
   description:
   - the bob-sase plugin with its resident `sase lsp` peer, per-fence virtual documents,
     CM6 tokens, completion, diagnostics and hover, at-rest recipe card, and mobile
     fallback;
   - the violet `#agent` capsule mark and the Task Card actions;
   - bob-snippets `sase`-scope expansion;
   - the chezmoi `forw` fix and the `bob-sase` registration;
   - deployment through `bob plugins sync`.

   Then run `sase bead epic-symbols dev-z.4`, and close only that phase with
   `sase bead close dev-z.4 --note "<what you verified>"`. Leave legend `dev-z` and
   every other ancestor to their own land agents.

Never pass `--force` just to make a close succeed. If a close is rejected, fix the cause
it names.
