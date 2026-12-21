---
tier: tale
title: Keep Bob task-link agent marks current and finish landing dev-1d.1
goal:
  Robots survive refreshes, show current agent status when a view returns and open only
  the selected active run. Verify and deploy the fixes, then close dev-1d.1 and its
  sponsoring task dev-1d.
size: medium
proposed_by: bbugyi200.athena.dev-1d.1.land
proposed_with: codex/gpt-6.3-astra
bead: dev-1d.1
status: done
---

- **PARENT:**
  [202612/task_link_agent_marks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_link_agent_marks.md)
- **BEAD:**
  [dev-1d.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1d/dev-1d.1.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-1d.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1d.1.land.md)
- **COMMITS:**
  - [f2efd95](https://github.com/bobs-org/bob-plugins/commit/f2efd950e32a70c680f886f3bd7fbc05663e5db4)
    — fix(ledger): keep task-link agent marks live and clickable

# Keep task-link robots current and finish landing dev-1d.1

Fix the remaining refresh and interaction defects in Bob Ledger Tools, prove the fixes
in Obsidian, deploy just that plugin and finish the landing in this coding turn. There
is no later land agent. The reviewer chose `ledger_rows = show`, `click = every_run` and
`palette = quiet`. Keep the mark after prose and dedicated Pomodoro links, including
struck rows under closed Pomodoros when the target task remains open. Both manual and
dispatch runs open cards. Preserve the existing ring rules and the independent chip
toggle. Never write task or agent notes in the live vault.

## Starting point

Use `/sase_repo` from dev to open `gh:bobs-org/bob-plugins` for implementation,
`bob-cli` and `gh:bobs-org/bob-mac-capture` for local docs mounts, and `plans` for
closeout. Use the printed roots only. Read their AGENTS instructions and fast-forward
the implementation checkouts with `git pull --ff-only`. Use `/sase_memory_read` for
`sase_beads.md` and `sase_artifacts.md`, then read the approved design with
`sase artifact read plan:202612/task_link_agent_marks.md "Check the approved vectors and rollout"`.
Read `dev-1d.1` and `dev-1d` via `sase bead read` with a reason. See epic notes 1–2 for
triage and verification. Keep ledger membership derived at read time per
`decisions:today-is-read-from-the-ledger`. Use an explicit `#off` task for the off-clock
fixture per `decisions:off-clock-follows-tag-then-note-default`.

All three phases closed done. On bob-plugins master, 4c02ed84 and 7334c955 added the
contract, masks, winner and shared ring resolver, 14b54532 added Live Preview and
0afb53a1 added Reading. The deployed 1.187.46 matched those bytes. The cross-links
landed in bob-cli 08889b4e. The plugin already includes 913e9ca8's Task Card changes.
The concurrent CLI capture changes and 2b948187's evidence suffixes preserve the
frontmatter consumed here. Check for subsequent changes on both masters and integrate
any overlap. Keep changes in bob-plugins except the dev plan status.

## Fix the existing mark family

Run `npm ci` in bob-plugins. Work in `plugins/bob-ledger-tools/src/` fragments, never
the generated main.js. Keep each at most 1,000 lines. Put shared helpers in a sibling
fragment registered in fragments.json if needed. Use the fake documents and editors in
`scripts/test-ledger-tools-task-link-agent-marks-{reading,live}.cjs` to reproduce these
failures on the current bundle, then verify against a rebuilt bundle.

1. **Separate Reading and editor ownership.** In `285a`, both the local post-processor
   and document sweep discard every unseen `.bob-task-link-agent`. In the Reading
   harness, append a host from `buildTaskLinkAgentMarkElement` under a `.cm-editor` in
   `doc.body`. One sweep takes the count from one to zero and disarms it. Limit cleanup
   to Reading hosts owned by that pass, using the existing source stamp and the anchor's
   scope. Preserve nested query rows and embedded sections with their own source. Still
   remove real orphans and duplicates, and re-arm cloned Dataview hosts exactly once.
   Test a mixed document through a full refresh, including a second sweep, late rows
   with rings off, and both insertion orders around an off-clock chip on a struck
   closed-entry row.
2. **Age only connected marks.** `285a` passes `quiet: true` but records liveness inside
   the memoized lookup. A detached-only sweep renews a cleared
   `taskLinkAgentMarksLiveAt`. Record time on a successful connected live/checking
   paint, including memo hits, using the same clock as eligibility in `284b`. Don't
   renew from detached editors or quiet sweeps. Preserve bounded weak tracking and quiet
   updates. The ticker in `165` applies the two-minute eligibility check even on
   restore, so after four minutes it delivers zero mark refreshes. Arrange one coalesced
   refresh on visibility restoration independent of expired eligibility and when a
   detached section returns, including popouts. Use lifecycle-owned listeners and
   bounded observation of returning anchors, avoiding polling and feedback from the
   plugin's own paints. Dispose on unload. Test with a controlled clock, real
   subscription callback and no edits. Verify dot to dashed on the first minute tick
   past three minutes, no renewal from detached-only marks, and immediate dashed on
   return after four minutes. Keep missing or unindexed waiters alive for `resolved`
   even alongside another winner.
3. **Match activation to the displayed mark.** In `271l` and `284b`, pass the editor
   document and caret line to the fallback. Reuse the live document model, eligible or
   ledger predicate, exclusions, bank check and resolver used for painting. Checking
   currently returns true on a managed DEPENDS ON row and after an unsaved same-note
   close when Tasks still says open. Both must return false. Preserve direct agent
   links' priority, caret then first armed fallback, and a side-effect free checking
   pass. On activation, recheck the gate and exact current span or anchor, target and
   winner. Never fall back to a nearby unrelated link when stale. Exercise disabling
   just before click and rebinding to a different run of the same tone. In both views
   reject extra modifiers before the permissive `todayMarkModifierPressed` check.
   Ctrl+Shift+click currently opens a tab. Only plain primary click, Enter or Space
   should open one card, and only exact platform Mod+primary should open the note in a
   tab. Preserve caret and vault contents.
4. **Finish the quiet state styling.** In styles.css add the missing normal 14% accent
   capsule to the `asks` host alone. Keep the other tones quiet, fixed box, hover,
   visible focus and forced-color outline. Check the production CSS with
   `node scripts/preview-task-link-agent-marks.cjs` and inspect all generated images.
   Clarify the toggle notice so it unambiguously names agent marks, leaving the separate
   ring toggle alone.

## Prove the remaining contract and deploy

- Add the missing TI1–TI5 and TL1–TL8 vectors to the conformance section of
  `docs/agent-chips.md` using the page's synthetic fixture. Exercise them in Node,
  including first bind, state changes, removal on close, target-relative resolution,
  keyboard, unchanged box and current-run activation. Keep the existing TA, TR, TP, ring
  and CPU checks. While editing `284b` and the live and performance tests, spell literal
  NUL separators as JS `\u0000` escapes so the files diff as text. Include the planned
  mixed 2,000-link workload with 500 active links across 50 agents and bounded lookups,
  retaining the 61-line latency checks.
- Strengthen `scripts/obsidian-task-link-agent-marks-e2e.cjs` and its offline self-test.
  Today the test invokes both click and the internal opener, checks order by finding the
  robot itself, and links only one running agent. Exercise a single real click without
  directly calling its handler, assert one expected card, and measure actual sibling
  order, exact labels, no marks on excluded links, width and line height across pip
  changes. Link every pip state, include an adjacent ring and off-clock row, rewrite a
  scratch agent from running to needs_you and observe both views repaint within about a
  second without reopening. Exercise both toggles. Verify the cache-only path and, when
  available, Tasks `originalMarkdown` using the off-clock e2e fixture pattern. Record
  any unavailable Tasks case explicitly. Capture and inspect light and dark prose and
  ledger screenshots in both modes. Use an owned scratch vault and profile under
  `xvfb-run -a` only. Keep reports and images out of Git.
- Bump the ledger manifest patch, run `npm run build`, `npm run docs:gen`, and
  `npm test` on the final tree. Run `git diff --check`. Export `BOB_CLI_DIR`,
  `BOB_DOCS_BOB_PLUGINS_DIR` and `BOB_DOCS_BOB_MAC_CAPTURE_DIR` to their opened roots.
  Run `npm run docs:check` (mounts bob-cli's `just docs-check`). Compare any failures
  with the unmodified mounted sources. Fix all regressions from this epic. Dev and
  bob-plugins have no Justfile at audit time. Use `just check` where available for file
  changes. Never run `just check-full`.
- Run the strengthened real e2e under Xvfb, then the isolated startup and deployed smoke
  checks from `docs/develop/deployment.md` with unique reports. Between smoke runs
  preview and deploy with `bob plugins sync --repo "$PWD" --no-pull -p bob-ledger-tools`
  from bob-plugins, adding `--dry-run` first. Follow the repo's protected-build
  procedure without force. Verify the enabled version and synced bytes with
  `bob plugins list` against that checkout and a second dry run showing three unchanged.
  If the all-plugin precheck still refuses solely on unrelated drift, repeat isolated
  smoke, verify the ledger bytes again and report the exact failure separately. Do not
  deploy other plugins or call a blocked global check a pass.

## Finish dev-1d.1 and its sponsoring task dev-1d

Complete these steps in the same turn as the fixes, before host finalization. Do not
wait for the tale's own commit, push or CI. Use the existing phase evidence.

1. From dev recheck all three phase resolutions and any new notes, the linked plan, and
   `sase bead epic-symbols dev-1d.1`. Resolve every entry by wiring it up, privatizing
   it, adding a justified non-test pragma or deleting it. Re-key only for a still-open
   later bead that actually needs it. Rerun until clear.
2. Verify the robot and status behavior requested by task `dev-1d`. Both
   `close_requires_return` and `close_on_delegated_child` are true. Record its return
   before closing the epic.

   ```bash
   sase bead return dev-1d -o done \
     -s 'Bob task links show a robot and current agent status in prose and Pomodoro rows.' \
     -v 'Open a daily note with a Pomodoro link to an open task with a running agent. Hover the robot for status and click it to open the Agent Card. Check the same link in Reading view.' \
     -e 0afb53a1846bba31ae619764add91e04f758678b -e 08889b4e579d5be3cab481d7c4c92e5c559d06b5
   ```

3. Run `sase bead close dev-1d.1 --note "<verification>"`. Replace the placeholder with
   actual phase, integration, test, screenshot and deployment results, any unrelated
   gate failures and **all** outcomes from epic note 1. Include the navigation error (+1
   bob-cli-rs and issue on bob-cli-11y), API warning (+1 bob-cli-zb), both picker drifts
   (issue on bob-cli-11y), Mac page error (bob-cli-121), tracked emoji files (dev-17)
   and identity decisions (dev-7). No duplicate tasks. If refused, resolve leftover
   symbols or finish missing phases and retry normally. Never use `--force` to make the
   close succeed or to advance a successful nested landing.
4. After close run `just symvision` if available. Set only `status: done` in the
   frontmatter of `202612/task_link_agent_marks.md` under the opened plans root,
   preserving the managed links. Check the diff. Run
   `sase bead read dev-1d.1 -r "Need the parent link"` and read `dev-1d` to verify
   delegated closure. If still open, verify the return (record it if absent), then run
   `sase bead close dev-1d --note "<verified task behavior>"`. Confirm both resolutions.
   Finish through `/sase_final` with commit decisions for every changed checkout.
