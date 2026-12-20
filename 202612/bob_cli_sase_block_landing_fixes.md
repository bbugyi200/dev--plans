---
tier: tale
title:
  Isolate SASE block payloads from Gmail and capture-parse enrichment, then close
  dev-z.2.1 and dev-z.2
goal:
  Protect SASE block payloads from Gmail URL scanning, Gmail sync fence stripping, and
  unmasked capture-parse enrichment in bob-cli, verify the full suite and docs, record
  legend handoff notes, and close dev-z.2.1 and dev-z.2.
size: medium
proposed_by: bbugyi200.athena.dev-z.2.1.land
proposed_with: agy/gemini-4-neon-xhigh
bead: dev-z.2.1
status: done
---

- **PARENT:**
  [202612/bob_cli_sase_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_cli_sase_blocks.md)
- **BEAD:**
  [dev-z.2.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-z/dev-z.2.1.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-z.2.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md)
- **COMMITS:**
  - [15e1516](https://github.com/bbugyi200/dev--plans/commit/15e15164857836199ceaf3046ee86671ece24569)
    — docs(plans): mark bob-cli SASE block epic and landing-fixes done

# Isolate SASE block payloads from Gmail and capture-parse enrichment, then land `dev-z.2.1`

## Context

All 12 phases of epic `dev-z.2.1` (`plan:202612/bob_cli_sase_blocks.md`, child of Phase
2 `dev-z.2` in legend `dev-z` / `plan:202612/sase_macro_code_blocks.md`) landed in
`bob-cli` through `050bd1a0b1c3557c890ea722a83b4073fec50dfb` (production sources at
`59eb46b5ea5d77535593035e885d1edb0d65ecf1`, test lock fix at
`ad825fffb78a0728abeb2b8e74aeceaaa1f44906`, memory/decision publication at
`050bd1a0b1c3557c890ea722a83b4073fec50dfb`). Non-epic commits since base `0fd86da8`
(`8dd9c34d` and `fd2daf4f`) were audited and reconciled, and all `PROPOSED FOLLOW-UP:`
entries across `dev-z.2.1.1`–`dev-z.2.1.12` have already been triaged and recorded on
`dev-z.2.1` (created ready flake bead `dev-14`, recorded `DISCOVERED ISSUE` on `dev-z`
for the 9 `bob-plugins` vector mirrors, corroborated `dev-u`, and declined proposals
already resolved in later commits).

Landing verification against live `bob-cli` uncovered four closely related SASE-payload
and container-fence isolation gaps caused by `dev-z.2.1` that violate the epic's opacity
and post-parse enrichment invariants (`plan:202612/bob_cli_sase_blocks.md` under
`capture-syntax` and `grammar`, and `decisions:task-owned-sase-blocks` /
`decisions:capture-edits-sase-blocks`). This tale fixes those four gaps in `bob-cli`,
verifies the full suite, records the legend handoff evidence, and closes `dev-z.2.1` and
its parent phase `dev-z.2`.

## Workspace setup

1. Open `bob-cli` through `/sase_repo`:
   ```bash
   sase repo open bob-cli -r "Fix remaining SASE payload isolation bugs and verify dev-z.2.1 landing"
   ```
2. Read the printed `bob-cli/AGENTS.md`. Work only in the printed `bob-cli` checkout on
   its normal branch.
3. Keep `bob-cli` 100% SASE-free (zero SASE dependencies in `Cargo.toml` /
   `crates/*/Cargo.toml`) and leave `Cargo.toml` versions, `Cargo.lock`, `CHANGELOG.md`,
   and `crates/` untouched (`decisions:bob-cli-releases-ride-a-daily-train`).

## Remaining fixes in `bob-cli`

### 1. Protect `sase_block_payload` spans from `attach_gmail_spans` (`src/native/capture_parse.rs`)

- **Problem:** `attach_gmail_spans` (`src/native/capture_parse.rs:1319–1381`) runs
  `super::gmail::ids::find_gmail_urls(&result.input)` on the unmasked capture draft and
  only skips `RecordRoute | RecordFieldKey | RecordFieldValue`. When a Gmail URL appears
  inside `%sase: ...` or inside a tab-indented `\t```sase` child fence,
  `result.spans.retain(...)` deletes the `sase_block_payload` span and replaces it with
  `gmail_url` (and unnecessarily loads `OfflineContext`).
- **Fix:**
  1. Mask SASE blocks before scanning for Gmail URLs:
     ```rust
     let masked =
         capture_language::sase_block::mask_sase_blocks_in_raw(&result.input);
     let matches = super::gmail::ids::find_gmail_urls(&masked);
     ```
     (`mask_sase_blocks_in_raw` returns `Cow::Borrowed` when
     `!may_contain_sase(&result.input)`, adding zero allocation on ordinary capture
     drafts.)
  2. Include `capture_language::SpanKind::SaseBlockPayload` alongside
     `RecordRoute | RecordFieldKey | RecordFieldValue` in the opaque-range skip list
     (rename `record_ranges` to `opaque_ranges` for clarity) so `attach_gmail_spans` can
     never overlap or evict a `sase_block_payload` span.

### 2. Use container-aware fence parsing and add a fast path in `src/native/gmail/ids.rs`

- **Problem:** `src/native/gmail/ids.rs:464–562` uses a private legacy
  `fence_marker`/`closes_fence` loop that rejects indentation `> 3` spaces and rejects
  tabs (`\t`). As a result, `find_gmail_urls` scans inside canonical Zone 3 `\t```sase`
  blocks, bullet `- ```sase` blocks, and 4+-space fences. Live repro:
  `bob gmail link --dry-run -f json` reports `"urls": 1` on a note whose only Gmail URL
  is inside a task's `\t```sase` block, attempting to fetch and rewrite the recipe.
- **Fix:**
  1. At the top of `find_gmail_urls(markdown: &str)` (before `frontmatter_byte_end`,
     `code_ranges`, and `wikilink_ranges`), return early when neither scheme is present:
     ```rust
     if !markdown.contains("https://") && !markdown.contains("http://") {
         return Vec::new();
     }
     ```
     Because the scan loop below already matches `"https://"` and `"http://"`
     case-sensitively, this is strictly behavior-preserving and eliminates all
     fence/wikilink scanning on non-URL capture keystrokes
     (`decisions:capture-keystrokes-have-latency-budgets`).
  2. Replace `code_ranges(markdown: &str)` to use
     `crate::native::markdown::MarkdownIndex::parse(markdown)`:
     - Push `(fence.bytes.start, fence.bytes.end)` for every `fence` in `index.fences`.
     - Iterate `markdown.split_inclusive('\n').enumerate()` tracking byte `offset`, and
       call `inline_code_ranges(line.trim_end_matches(['\r', '\n']), offset)` only when
       `index.lines.get(i).is_none_or(|info| info.fence.is_none())`.
  3. Delete the now-unused private `fence_marker` and `closes_fence` helpers in
     `src/native/gmail/ids.rs` so Clippy `-D unused` passes cleanly.

### 3. Delegate `src/native/gmail/sync/scan.rs::fenced_lines` to `markdown::fenced_lines`

- **Problem:** `src/native/gmail/sync/scan.rs:490–506` runs
  `let line = line.trim_start();` before calling `markdown::fence_marker` /
  `markdown::closes_fence`. Stripping leading whitespace defeats container-aware
  closing-column checks: an indented ` ``` ` inside a `\t```sase` payload closes the
  fence prematurely (exposing decoy `#awaiting_reply` rows inside the recipe), and an
  unclosed `\t```sase` swallows trailing tasks instead of ending at container exit.
  (`src/native/gmail/sync/reopen_plan.rs` already delegates to
  `markdown::fenced_lines`.)
- **Fix:** Replace the body of
  `pub(crate) fn fenced_lines(lines: &[&str], start: usize) -> BTreeSet<usize>` with:
  ```rust
  markdown::fenced_lines(lines, start.min(lines.len())..lines.len())
  ```

### 4. Mask SASE payloads in `relation_grammar_for` and `new_template` (`src/native/capture_parse.rs`)

- **Problem:**
  1. `relation_grammar_for(&input)` (`src/native/capture_parse.rs:1738` in
     `with_bob_dir` and `:2317` in `new_template`) checks `input.contains('~')` on raw
     unmasked text, so `@work Fix %sase: check ~/foo` erroneously emits
     `"relation_grammar": 1`.
  2. `new_template` computes
     `let visible = capture_language::sase_block::mask_sase_blocks_in_raw(&masked);`
     (line 2133), then passes `&masked` instead of `&visible` to `stamp_cancel_spans`,
     `stamp_complete_spans`, `stamp_moves_dependents_spans`, `stamp_merge_spans`, and
     `stamp_successor_spans` (lines 2158–2162). (Keep
     `stamp_directive_spans(&mut spans, &input)` on unmasked `&input` — or
     `mask_sase_blocks_in_raw(&input)` — because `template::masked` blanks out `%t`
     itself.)
- **Fix:**
  1. Pass `&masked_sase` to `relation_grammar_for` in `with_bob_dir` and `&visible` in
     `new_template`.
  2. Pass `&visible` to `stamp_cancel_spans`, `stamp_complete_spans`,
     `stamp_moves_dependents_spans`, `stamp_merge_spans`, and `stamp_successor_spans` in
     `new_template`, and `mask_sase_blocks_in_raw(&input)` (preserving `%t`) to
     `stamp_directive_spans` and `stamp_task_tag_spans`.

## Tests to add

1. **`src/native/gmail/ids.rs` unit tests:** Verify `find_gmail_urls` skips Gmail URLs
   inside canonical tab-indented `\t```sase`, bullet `- ```sase`, and unclosed
   `\t```sase` blocks, while still finding live Gmail URLs on the owning task line and
   on a following sibling task after an unclosed block.
2. **`src/native/gmail/sync/scan.rs` unit tests:** Verify `fenced_lines` (and
   `scan_note_tasks`) keeps a decoy `#awaiting_reply` + `[[mail/...]]` row inert even
   after an indented ` ``` ` inside `\t```sase`, and recovers a real watching sibling
   task after an unclosed `\t```sase`.
3. **`src/native/capture_parse.rs` and `tests/cli/capture/sase_blocks.rs` tests:**
   - `@work Fix %sase: check https://mail.google.com/mail/u/0/#inbox/FMfcgzGtvsZLkJmbwVjqQlxLrkRdfRqj`
     and
     `@work Fix\n\t```sase\n\tcheck https://mail.google.com/mail/u/0/#inbox/FMfcgzGtvsZLkJmbwVjqQlxLrkRdfRqj\n\t``` `
     preserve the exact `sase_block_payload` span(s) and emit zero `gmail_url` spans.
   - `@work Fix %sase: check ~/foo` and `@work Fix\n~~~sase\n#plan\n~~~` omit
     `relation_grammar` (not `1`).
   - `%t @work Fix {0} %sase: #agent https://mail.google.com/mail/u/0/#inbox/FMfcgzGtvsZLkJmbwVjqQlxLrkRdfRqj\n\nitem`
     emits no `gmail_url` span and keeps `%sase:` payload opaque.
   - Synthetic CLI test running `bob gmail link --dry-run -f json` against a note whose
     only Gmail URL lives inside a task's `\t```sase` fence asserts `"urls": 0` and
     empty `failures`/`swaps`.

## Verification in `bob-cli`

Run in the opened `bob-cli` checkout (use `/sase_monitor` without `-f` for long checks
so this turn regains control to perform the closeout steps below):

1. Focused tests covering `gmail::ids`, `gmail::sync::scan`, `capture_parse`, and
   `tests/cli/capture/sase_blocks.rs`.
2. Full `just check` (formatting, workspace Clippy, and all 54 workspace test suites).
   Note: `just check` is the required file-change verification gate; do not run
   `just check-full`.
3. `just docs-check` (confirm all docs gates pass with zero drift) and
   `git diff --check 0fd86da8..HEAD`.
4. Confirm
   `git diff --stat 0fd86da8..HEAD -- Cargo.toml Cargo.lock CHANGELOG.md crates/` is
   empty and no SASE dependencies were added.

## Final step: Epic `dev-z.2.1` and parent phase `dev-z.2` closeout

Execute these exact closeout steps in the same turn once verification passes (do not
wait for or depend on this turn's own commit SHA, push, or CI result; pass
`GIT_EDITOR=true` on mutating `sase bead` commands to avoid ambient `GIT_EDITOR=false`
aborts tracked by `dev-u`):

1. **Check epic symbols for `dev-z.2.1`:**
   - Run `sase bead epic-symbols dev-z.2.1` and verify `bob-cli/justfile` has zero
     `--epic-symbol` / `dev-z` entries. Resolve or re-key any entry found; never leave
     stale entries.
2. **Record legend handoff notes** (per `plan:202612/bob_cli_sase_blocks.md`
   Verification & handoff #4):
   - Append a concise handoff note on `dev-z.3`
     (`GIT_EDITOR=true sase bead note dev-z.3 "..."`) reporting:
     - Landed `bob-cli` contract built on `050bd1a0b1c3557c890ea722a83b4073fec50dfb`
       plus this turn's Gmail/capture-parse SASE isolation landing fix (zero SASE
       dependencies, release metadata unchanged from `0fd86da8`).
     - `bob agents requests` v2 (`schema_version: 2`, covering collection, `--task`,
       `--note/--line`, `--image-index`, and JSON errors; all other `bob agents` verbs
       stay at `schema_version: 1`), `sase_block` states (`absent`, `present`,
       `invalid`), diagnostic codes (`unclosed_sase_block`, `duplicate_sase_block`,
       `ambiguous_sase_block_indent`), exact UTF-8 + `sha256:` payload hash rule (strip
       only structural indentation up to content column and single framing newline
       before closer; never trim/normalize), digest framing (`\0bob:sase-blocks:v2\0` +
       raw fence bytes + `revision` mixed into both `digest` and `intent_digest`), bind
       tag consumption preserving exact recipe bytes, and signed-agent write refusal
       (`agent_request_refused`).
     - Sample v2 `sase_block` verified on the shared example:
       `{"state":"present","line":10,"revision":"sha256:9fb73913068dab1136df9cb445255ed56e2fe810fc88dfa0cc409ef97bd7b098","text":"+demo %m:@xlarge #plan\nCheck {{ bead_id }} against this example.\n\n- [ ] #task Literal example #agent ^trap","diagnostics":[]}`.
     - Shared fixture/vector paths: `tests/fixtures/task_anatomy/vectors.json` (`TA13`,
       `TA25`–`TA30`), `tests/fixtures/task_reqs/vectors.json` (`RQ6`, `RQ29`–`RQ31`),
       `tests/fixtures/task_reqs/layout.json` (`RL76`–`RL86`),
       `tests/fixtures/task_reqs/writes.json` (`RW100`–`RW108`),
       `tests/fixtures/req_instants/vectors.json` (`RF2`), and
       `tests/fixtures/capture_sase/parse.json`.
     - Grammar 52 (`GRAMMAR_REVISION = 52`, `schema_version: 1`) examples (`%sase:`,
       child ` ```sase ` fence, `%sase!`, optional `%o:agent`, `sase_block_payload` +
       `sase_payload_source`, dry-run `existing_sase_block` + `inferred_route`).
     - Published Bob CLI memory records (`050bd1a0`): `glossary:sase-block`,
       `decisions:task-owned-sase-blocks`, `decisions:capture-edits-sase-blocks`,
       `superseded-in-part` on `decisions:task-block-anatomy` and
       `decisions:capture-tags-existing-tasks`.
     - Verification & latency results: paired arm64 Mac + x86_64 Athena release A/B
       (`0fd86da8` → `59eb46b5`, `n=60`/lane; Mac max menu `18.353/50 ms`, post-commit
       `8.532/25 ms`, preview `53.177/150 ms`, zero pooled regressions > 20%; Athena
       `rewrite-alias` pooled repeat `+7.7%` / overall `+12.9%`), plus the fresh
       `just check` and `just docs-check` results from this turn.
   - Append a targeted handoff note on `dev-z.4`
     (`GIT_EDITOR=true sase bead note dev-z.4 "..."`) citing the 9 `bob-plugins` vector
     mirrors to refresh (`req_instants` and `task_reqs` across `block-id-prompt`,
     `bob-ledger-tools`, `bob-navigation-hotkeys`, `task-status-cycler`, plus
     `task_anatomy` in `bob-ledger-tools`), Zone 3 `sase-block` role & `< >` stroke
     glyph (`M10 3.5 5.5 8l4.5 4.5 M6 3.5l4.5 4.5L6 12.5`), `fence_syntax = bare`, and
     `decisions:task-owned-sase-blocks`.
   - Append a targeted handoff note on `dev-z.5`
     (`GIT_EDITOR=true sase bead note dev-z.5 "..."`) citing grammar 52
     (`GRAMMAR_REVISION = 52`, `schema_version: 1`),
     `tests/fixtures/capture_sase/parse.json`, `sase_block_payload` +
     `sase_payload_source`, dry-run `existing_sase_block` + `inferred_route`, and the
     reference Mac baseline p95s above.
3. **Close epic `dev-z.2.1` normally (never use `--force`):**
   ```bash
   GIT_EDITOR=true sase bead close dev-z.2.1 --note "<verified all 12 phases, non-epic integration (8dd9c34d, fd2daf4f), follow-up triage (dev-14 flake bead, dev-z DISCOVERED ISSUE for 9 bob-plugins mirrors, dev-u +1, declined resolved proposals), 4 SASE/Gmail/capture-parse isolation fixes, just check, and just docs-check>"
   ```
4. **Run `just symvision` if available:** neither `dev` nor `bob-cli` defines a
   `symvision` recipe; confirm `sase bead epic-symbols dev-z.2.1` returns zero entries.
5. **Mark the epic plan file done:** open the `plans` sidecar through `/sase_repo`
   (`sase repo open plans -r "Set status: done on 202612/bob_cli_sase_blocks.md after closing dev-z.2.1"`),
   then change `status: wip` to `status: done` in the YAML frontmatter of
   `<plans-path>/202612/bob_cli_sase_blocks.md`.
6. **Close parent phase `dev-z.2` normally (never use `--force`):**
   - Run `sase bead read dev-z.2.1 -r "Need the parent link"` to confirm `parent_bead`
     is phase `dev-z.2`.
   - Run `sase bead epic-symbols dev-z.2` to confirm zero entries.
   - Verify all Phase 2 (`bob-cli-foundation`) deliverables in
     `plan:202612/sase_macro_code_blocks.md` are complete, then close ONLY `dev-z.2`:
     ```bash
     GIT_EDITOR=true sase bead close dev-z.2 --note "<verified Phase 2 bob-cli-foundation complete via dev-z.2.1 and this landing-fix tale; handoff notes recorded on dev-z.3, dev-z.4, dev-z.5; plan:202612/bob_cli_sase_blocks.md marked status: done>"
     ```
   - Leave containing legend epic `dev-z` and `plan:202612/sase_macro_code_blocks.md`
     untouched for `dev-z`'s land agent.
7. **Finish via `/sase_final`:** read `sase final context -f json` and declare
   `action: "commit"` for every modified repository (`bob-cli` for the isolation fixes
   and tests, and `plans` for `status: done` on `202612/bob_cli_sase_blocks.md`),
   setting `bead_action` per `/sase_final` rules (`"keep"` on linked/sidecar/external
   repos).
