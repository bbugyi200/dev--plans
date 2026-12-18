---
tier: tale
size: medium
title: Fix dev-p landing audit defects in bbugyi200/snipstop and close epic dev-p
goal:
  Resolve the remaining defects uncovered during the dev-p land audit in
  bbugyi200/snipstop (coalesced exit-stop ordering bug, missing ZWJ and session
  edit-trace golden vectors, CLI alias-expansion and doctor exit-code bugs,
  documentation and link-check inaccuracies, and GitHub Actions release workflow bugs),
  verify with just check and MSRV 1.89, and close epic bead dev-p.
proposed_by: bbugyi200.athena.dev-p.land
proposed_with: agy/gemini-4-neon-xhigh
bead: dev-p
status: done
---

- **PARENT:**
  [202612/snipstop_v0_1_0.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_v0_1_0.md)
- **BEAD:**
  [dev-p](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-p/README.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-p.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-p.land.md)
- **COMMITS:**
  - [2514e4f](https://github.com/bbugyi200/snipstop/commit/2514e4f9de80c7c8d652ecb0867692901a91a4ca)
    — fix(snipstop): land audit fixes for dev-p epic closeout

# Plan: Fix `dev-p` Landing Audit Defects in `bbugyi200/snipstop` and Close Epic `dev-p`

## Context

All five phases (`dev-p.1`–`dev-p.5`) of epic `dev-p` (`plan:202612/snipstop_v0_1_0.md`)
committed to `bbugyi200/snipstop` `main` (`e1232dd`, `945becc`, `2818e27`, `94adc62`,
`9ce040a`), passed `just check` and `cargo +1.89 check`, honored all five reviewer
`DECISIONS`, and had zero external commits in `dev` or `snipstop` requiring Step 2
integration. Step 3 follow-up triage is already complete and recorded on `dev-p` (zero
`PROPOSED FOLLOW-UP:` entries across `dev-p.1`–`dev-p.5`).

The land audit uncovered four concrete defect clusters caused by `dev-p` — including
`dev-p` Note #1 (`DISCOVERED ISSUE` from `research.79.cdx`) — that must be fixed in
`bbugyi200/snipstop` before `dev-p` closes.

Open `snipstop` using `/sase_repo` before reading or editing any file in it:

```bash
sase repo open snipstop -r "Fix dev-p landing audit defects in snipstop"
```

Use the path printed on stdout for all `snipstop` edits and checks below.

---

## Step 1: Fix Coalesced Exit-Stop Ordering in `snipstop-core` (`dev-p` Note #1)

### Root Cause

In `crates/snipstop-core/src/session.rs` (`plan_rich_snippet_expansion`), coalescing
currently checks:

```rust
let scalar_exit = explicit_exit.unwrap_or_else(|| text.chars().count());
let last_stop_ends_at_exit = stops.values().any(|(location, length)| {
    location + length == scalar_exit && scalar_exit == text.chars().count()
});
```

Because `stops.values().any(...)` checks _any_ numbered stop instead of the **final
numbered stop in numeric visit order**, out-of-order templates like `"$2 / $1"` have
`stops = { 1: (3, 0), 2: (0, 0) }` and `scalar_exit = 3`, so stop `#1` ending at `3`
wrongly suppresses stop `0@3`. Advancing off stop `#2` at offset `0` in `expand_rich`
then clears the session without moving the cursor to the exit at offset `3`.

### Fix

1. In `crates/snipstop-core/src/session.rs`, replace `stops.values().any(...)` with a
   check on the last entry of the `BTreeMap` (`stops.values().next_back()`):

   ```rust
   let last_stop_ends_at_exit = stops
       .values()
       .next_back()
       .is_some_and(|(location, length)| {
           location + length == scalar_exit && scalar_exit == text.chars().count()
       });
   ```

2. Add unit tests in `crates/snipstop-core/src/session.rs` verifying:
   - `plan_rich_snippet_expansion("$2 / $1", "", false, OffsetEncoding::Utf16)` returns
     `text == " / "`, `stops == [1@3(0), 2@0(0), 0@3(0)]`, and `exit == 3`, and driving
     `expand_rich` + `advance` visits `3 -> 0 -> 3 -> None (empty)`.
   - `"$1"` and `"hello ${1:world}"` still coalesce (omitting duplicate `$0` when the
     final numbered stop ends at `exit == text.chars().count()`).
   - `"$1x$0y"` and `"${1:a}$0b"` keep explicit `$0` when it precedes the end of text.
   - `"$0"` (no numbered stops) emits `[0@0(0)]`.

---

## Step 2: Complete `fixtures/golden_vectors.json` & Replay Tests (`dev-p` Note #1)

### Missing Coverage

`fixtures/golden_vectors.json` currently has only 8 `expansion` and 3 `catalog` cases,
omitting the out-of-order stop case, ZWJ emoji cases, and session edit traces required
by Phase 2 of `plan:202612/snipstop_v0_1_0.md` so Swift (`CaptureCore`) can replay them.

### Fix

1. Extend `fixtures/golden_vectors.json` (preserving `schema_version: 1` and all
   existing `expansion` and `catalog` vectors):
   - Add `expansion` vectors:
     - `out_of_order_stops_utf16`: template `"$2 / $1"`, `encoding: "utf16"`,
       `text: " / "`, stops `[1@3(0), 2@0(0), 0@3(0)]`, `exit: 3`.
     - `coalesced_default_exit_utf16`: template `"hello ${1:world}"`,
       `encoding: "utf16"`, `text: "hello world"`, stops `[1@6(5)]`, `exit: 11`.
     - `zwj_scalar_offsets`: template `"👩‍💻 $1 → $2."`, `encoding: "scalar"`,
       `text: "👩‍💻  → ."`, stops `[1@4(0), 2@7(0), 0@8(0)]`, `exit: 8`.
     - `zwj_utf16_offsets`: template `"👩‍💻 $1 → $2."`, `encoding: "utf16"`,
       `text: "👩‍💻  → ."`, stops `[1@6(0), 2@9(0), 0@10(0)]`, `exit: 10`.
     - `zwj_utf8_offsets`: template `"👩‍💻 $1 → $2."`, `encoding: "utf8"`,
       `text: "👩‍💻  → ."`, stops `[1@12(0), 2@17(0), 0@18(0)]`, `exit: 18`.
   - Add a top-level `"session_traces"` array with at least two replayable traces:
     - `nested_push_sticky_edit_retreat_advance_utf16`: UTF-16 `expand_rich` of an outer
       multi-stop template (e.g. `"🧭 ${1:outer} ${2:end}"`), nested `expand_rich`
       inside stop `#1`'s span, `apply_edit` inserting text inside the inner placeholder
       (verifying sticky-left start and sticky-right end/later stops), `retreat`, and
       `advance` through every remaining stop until the session clears to empty.
     - `out_of_order_reaches_exit_utf16`: UTF-16 `expand_rich` of `"$2 / $1"` at a
       non-zero document offset, followed by `advance` calls asserting exact target
       offsets (`+0`, `+3`, then `null` + empty state).
2. Update `crates/snipstop-core/tests/golden_vectors.rs` to deserialize and replay every
   entry in `session_traces` (asserting cursor target, active flag, current stop
   `offset`/`length`, stop count, and final empty state at each step).

---

## Step 3: Fix CLI `expand` Alias Capitalization, `doctor` Exit Code, and Minor Hygiene

1. **Preserve alias capitalization in `snipstop expand`** (`crates/snipstop/src/app.rs`
   and `crates/snipstop/src/commands.rs`):
   - `commands::expand` currently calls `resolve_trigger`, which returns the canonical
     trigger (`"fe"`), and then fetches `loaded.composed.templates.get("fe")`
     (`"for example"`), dropping capitalization when the user passes an alias like `Fe`.
   - Add a helper (e.g. `resolve_expand_trigger` in `app.rs` returning
     `(canonical, matched_spelling)`) using `lookup_trigger`:
     - `LookupKind::Exact` -> `(canonical, canonical)`
     - `LookupKind::Alias` -> `(canonical, query.to_string())`
     - `LookupKind::Prefix` -> `(canonical, result.candidates[0].clone())`
   - In `commands::expand`, fetch the template via `matched_spelling` (falling back to
     `canonical`), keeping `"trigger": canonical` and `"query": args.trigger` in JSON.
   - Add an integration test in `crates/snipstop/tests/cli.rs` asserting
     `snipstop expand Fe` prints `"For example"` with no trailing newline.
2. **Propagate `diagnostics` failure in `snipstop doctor`**
   (`crates/snipstop/src/commands.rs`):
   - In `doctor()`, after computing
     `let (errors, warnings) = partition_diagnostics(&loaded.all_diagnostics, false);`,
     add `ok &= errors.is_empty();` so a catalog with validation errors reports
     `"ok": false` and exits with code `1` instead of `0`.
   - Add an integration test in `crates/snipstop/tests/cli.rs` verifying
     `snipstop doctor` and `snipstop --json doctor` exit `1` with `"ok": false` on a
     catalog containing a cycle or scope violation.
3. **Minor hygiene & zero-warning `cargo deny`**:
   - In `crates/snipstop/tests/cli.rs`, rename the synthetic test macro `prs/compare` to
     `diff/compare` for pure synthetic public hygiene.
   - In `deny.toml`, add `unused-allowed-license = "allow"` under `[licenses]` (or trim
     unused license allowances) so `cargo deny check` runs with zero warnings.

---

## Step 4: Fix Documentation & `just docs-check` Inaccuracies

1. **`README.md`**: Fix broken root-relative links on lines 65–66:
   - `[Config schema](../schemas/snippets.schema.json)` ->
     `[Config schema](schemas/snippets.schema.json)`
   - `[Golden vectors](../fixtures/golden_vectors.json)` ->
     `[Golden vectors](fixtures/golden_vectors.json)`
2. **`justfile` (`docs-check`)**:
   - Extend the link-check Python block to scan both `README.md` and `docs/*.md` and
     validate _all_ relative Markdown link targets (not just `.md` basenames) by
     resolving `(path.parent / target).resolve()` inside the repository root and failing
     if the target path does not exist or escapes the repo root.
3. **`docs/wire-contract.md`**:
   - Update the JSON example and prose to match the actual
     `crates/snipstop-core/src/export.rs` wire contract:
     - Each entry emits only the field pair matching `--offsets` (`stops_utf16` +
       `exit_utf16` for `--offsets utf16`, `stops_utf8` + `exit_utf8` for `utf8`,
       `stops_scalar` + `exit_scalar` for `scalar`), not all six fields simultaneously.
     - Document the `PlannedStop` object shape
       `{ "index": 1, "location": 3, "length": 0 }` and the exact UTF-16 bounds
       `0 <= stop.location` and
       `stop.location + stop.length <= text.encode_utf16().count()`.
     - Document `description` as nullable (`string | null`, omitted values serialize as
       `null`).
     - Mention the ZWJ vector (`👩‍💻 $1 → $2.`) and `session_traces` in
       `fixtures/golden_vectors.json`.
4. **`docs/scopes-and-profiles.md`**:
   - Fix the `check --profile capture` sentence: state that `check --profile capture`
     prints the Capture profile inclusion/omission report (naming each omitted entry and
     reason) and exits `0` when the filtered catalog has no validation errors (exiting
     `1` only on catalog validation errors).
5. **`docs/quickstart.md`**:
   - Move `--var TEAM=core` before `--`:
     `snipstop expand greet --var TEAM=core -- "Ada"` (flags after `--` are parsed as
     positional args by `clap`).

---

## Step 5: Fix Release Automation Workflows & `release-plz.toml`

1. **`release-plz.toml`**:
   - Set
     `release_commits = "^(feat|fix|perf|revert)(\\(.+\\))?!?:|^[a-z]+(\\(.+\\))?!:"` so
     breaking commits with any type (e.g. `docs!:`, `refactor!:`) trigger a release
     consistently with `protect_breaking_commits = true`.
2. **`.github/workflows/release.yml`**:
   - Remove `CARGO_REGISTRY_TOKEN: ${{ secrets.CARGO_REGISTRY_TOKEN }}` from both jobs
     so `release-plz` performs crates.io Trusted Publishing (OIDC via `id-token: write`)
     without an empty token overriding OIDC.
   - Replace unpinned `release-plz/action@v0.5.1` with pinned
     `taiki-e/install-action@8cca0918f8471c33515202b73f56ab27f2bed283 # v2.87.29`
     installing `release-plz@0.3.173`, running:
     - `release-plz release-pr --git-token "$GITHUB_TOKEN"` in `release-plz-pr`, and
     - `release-plz release --git-token "$GITHUB_TOKEN" -o json | tee /tmp/release-plz.json`
       in `release-plz-release`.
   - Declare `outputs:` on `release-plz-release` (`releases_created` and `tag`, parsed
     from `/tmp/release-plz.json` for package `snipstop` with `python3`), and pass
     `with: tag: ${{ needs.release-plz-release.outputs.tag }}` into the `binaries` job
     guarded by
     `if: needs.release-plz-release.outputs.releases_created == 'true' && needs.release-plz-release.outputs.tag != ''`.
3. **`.github/workflows/release-binaries.yml`**:
   - Add a step before upload that builds the host `snipstop` binary and generates all
     five shell completion files into `completions/` (`snipstop.bash`, `_snipstop`,
     `snipstop.fish`, `snipstop.elv`, `_snipstop.ps1`).
   - Pass `locked: true`, `ref: refs/tags/${{ needs.resolve-tag.outputs.tag }}`, and
     `include: LICENSE-MIT,LICENSE-APACHE,README.md,completions/snipstop.bash,completions/_snipstop,completions/snipstop.fish,completions/snipstop.elv,completions/_snipstop.ps1`
     to `taiki-e/upload-rust-binary-action@f0d45ae91ee7b8ee928de7a9d04d893a08bcbec6`
     (removing the unused `env: TAG:` variable).
   - Add `native: true` on native matrix targets (`x86_64-unknown-linux-gnu` on
     `ubuntu-22.04`, `aarch64-apple-darwin` on `macos-latest`) and `native: false` on
     cross targets; smoke-test the actual built release binary
     `target/${{ matrix.target }}/release/snipstop --version` when `matrix.native` is
     `true`.
   - Replace the no-op `homebrew` stub job with a real conditional formula update gated
     on `secrets.HOMEBREW_TAP_TOKEN`: when unset, print the informational message and
     exit `0`; when set, download the four `.sha256` checksum assets for the release tag
     with `gh release download "$TAG" -R "$GITHUB_REPOSITORY" --pattern '*.sha256'`,
     extract each target's SHA-256 (`awk '{print $1}'`), generate `Formula/snipstop.rb`
     (with version, dual license `"MIT OR Apache-2.0"`, homepage, all 4 platform archive
     URLs + SHA-256s, `bin.install "snipstop"`, shell completion installs from
     `completions/`, and a `snipstop --version` test block), clone
     `bbugyi200/homebrew-tap` using `HOMEBREW_TAP_TOKEN`, commit only if changed, and
     push to `main`.

---

## Step 6: Verification in `bbugyi200/snipstop`

Run all checks inside the opened `snipstop` checkout and confirm zero warnings/errors:

1. `just fix`
2. `just check` (`fmt`, `lint`, `test`, `docs-check`, `deny` — confirming zero
   `cargo deny` warnings too)
3. `cargo +1.89 check --workspace --all-targets` and `cargo +1.89 test --workspace`
4. `cargo package -p snipstop-core` and `cargo package --list -p snipstop`
5. Public hygiene grep confirming no personal triggers (`hi`, `iagree`, `logp`, `rctxp`,
   `rchat`, `bea`, `beau`), `~/bob`, `sase-google`, `prs/compare`, or hostnames appear
   in tracked files.

---

## Step 7: Close Out Epic `dev-p`

Execute these closeout steps in the same turn right after Step 6 passes (do NOT wait for
this turn's own commit, push, or CI result):

1. Run `sase bead epic-symbols dev-p`. Resolve or re-key any listed `--epic-symbol`
   entries (zero are expected). Never use `--force` to close `dev-p`.
2. Close `dev-p` normally:

   ```bash
   sase bead close dev-p --note "<concise summary of verified phases dev-p.1..dev-p.5, landing fixes for session coalescing, golden vectors, CLI expand/doctor, docs/docs-check, and release workflows, plus just check and MSRV 1.89 verification>"
   ```

3. Run `just symvision` if a `symvision` recipe exists in this workspace (skip cleanly
   if `dev` has no `justfile` / `symvision` recipe).
4. Resolve the epic plan file path from:

   ```bash
   sase bead read dev-p -r "Need epic plan path and confirm no parent_bead for closeout"
   ```

   Edit that plan file (`plan:202612/snipstop_v0_1_0.md`, opening the `plans` sidecar
   via `sase repo open plans -r "Mark dev-p epic plan status done"` if required by
   `/sase_repo`) to set `status: done` in its YAML frontmatter.

5. Confirm from `sase bead read dev-p` output that `dev-p` has no `parent_bead` (none
   existed at land time). If a `parent_bead` were unexpectedly present, handle it per
   standard bead closeout rules without `--force`.
6. Finish the turn through `/sase_final`, declaring a `commit` decision for every
   modified repository surfaced by `sase final context -f json` (`snipstop`, `plans`,
   and `dev` if modified).
