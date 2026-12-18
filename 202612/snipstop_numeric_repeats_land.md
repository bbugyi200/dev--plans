---
tier: tale
title: Preserve numeric literals in Snipstop exports and finish dev-q.5.1
goal:
  Fix repeated-stop text loss, keep hook tests synthetic, prove the final patch and
  close dev-q.5.1 and dev-q.5 with a reproducible rollout manifest.
size: medium
proposed_by: bbugyi200.athena.dev-q.5.1.land
proposed_with: codex/gpt-6.3-astra
bead: dev-q.5.1
status: done
---

- **PARENT:**
  [202612/neovim_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/neovim_cutover.md)
- **BEAD:**
  [dev-q.5.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-q/dev-q.5.1.md)
- **AGENTS:**
  - [bbugyi200.athena.dev-q.5.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.1.land.md)
- **COMMITS:**
  - [be532a5](https://github.com/bbugyi200/snipstop/commit/be532a5014c0695aa67bd875ac73cee590590ccc)
    — fix(export): brace bare tabstops before numeric repeat digits

# Preserve numeric literals in Snipstop exports and finish dev-q.5.1

One coder owns these two corrections, verification and the interrupted landing. Stay in
+dev. Use `/sase_memory_read` for `sase_beads.md` and `sase_artifacts.md`,
`sase bead read dev-q.5.1 -r "Review landing evidence"` and
`sase artifact read plan:202612/neovim_cutover.md "Review cutover proof and manifest"`.
Use `/sase_repo` for every other checkout. Keep the approved defaults
`child_plans=auto`, `sase_core_dep=auto_git_or_crates` and
`mac_offline_policy=retire_now`. Keep all records and fixtures synthetic. Never edit
memory, the seed, live chezmoi, SASE or the LSP pin. Leave installs, live apply and
cross-host activation to dev-q.9.

## 1. Separate bare tabstops from newly adjacent digits

Open `gh:bbugyi200/snipstop`. Verify ancestry from
`6b92c8189ffa099d8481d1f0fb51da36254cb959` (dev-q.5.1.1) and inspect subsequent changes.
In `crates/snipstop-core/src/export.rs`, `to_vscode_snippet_body` flattens later
occurrences to text. The VS Code parser then consumes any adjacent leading ASCII digits
as part of the previous bare stop. The lander reproduced lost text in LuaSnip and
confirmed these corrected bodies with the real parser.

| Snipstop input  | Current output | Correct VS Code output | Expanded text      |
| --------------- | -------------- | ---------------------- | ------------------ |
| `$1${1:2} $2!`  | `$12 $2!`      | `${1}2 $2!`            | `2 !`              |
| `$1$1${1:2026}` | `$12026`       | `${1}2026`             | `2026`             |
| `$0${0:5}`      | `$05`          | `${0}5`                | `5` with exit at 0 |

Add failing tests first. Defer emitting a bare stop until the next nonempty output
fragment or end of input. Brace it as `${N}` only if that fragment starts with a digit.
Empty repeats must preserve the pending stop. Handle a different repeated index after a
new bare stop, multi-digit indices and empty defaults. Preserve existing escaping, real
`$12` stops, ordinary output spelling and public signatures. Compare against
`plan_rich_snippet_expansion` in `session.rs` and test the serialized CLI export on
synthetic inputs. Keep Rust 1.89 compatibility. Run `just check` in Snipstop and build
the corrected CLI into a temporary target for the proofs.

## 2. Keep the hook fixtures independent of personal spellings

Open `chezmoi` read-only and read its AGENTS.md. Audit
`file:explicit:13527bd5a12da2e624e20801` with `sase artifact read`. Verify the
`sase artifact path` bytes have SHA-256
`abeaeb9424ec6a9fbb0786e35c7973ef213cd8dcdbfed988bee262787d366daa`. The original base
was `330123250fc8393ab35eb84a2a7df89c260b9a8d`. The lander verified clean application
after the additive seed and macro at `5281141a3164b71c291f61332bca14983098682c`. Review
newer drift. Clone the opened checkout into disposable scratch, record its actual base,
and apply with `git am --3way`.

Only in scratch, change `tests/bash/snipstop_nvim_export_hook_test.sh`. Two
`expected_args` strings copy the single-letter catalog overlap. Use one test helper to
read `EXPORT_EXCLUDES` via plain Lua `dofile` of
`home/dot_config/nvim/lua/config/snipstop.lua` (verified plugin-free). Check the
three-element shape, `cb`, `cbb` and a single-letter third member. Compare both complete
command lines with the joined Lua list, keeping the scope, output and fallback checks.
Preserve the production exclusions. Verify only the test differs from the original
applied patch. Amend the scratch commit, export one `git format-patch -1 --stdout` and
apply it in a second fresh scratch clone.

## 3. Verify the final pair and publish the handoff

Run `just check` in the second scratch clone using the normal test environment. The Bash
suite depends on normal host libraries. Never run `just check-full`. Use disposable HOME
and XDG directories for all Neovim and apply proofs. With the corrected CLI and the
second clone, repeat the seven phase 3 checks in `plan:202612/neovim_cutover.md`. Put
its Neovim config, installed LuaSnip, cmp_luasnip, nvim-cmp and the opened
`gh:sase-org/sase-nvim` on runtimepath. Verify the table above with actual expansion and
jump order, the separated repeated defaults, four prose scopes, no Python/Rust/Lua
leakage, three atomic replacements then empty JSON with exact LuaSnip and cmp counts,
both visual wraps, priority fence and five autosnippets. Verify silent missing
binary/config, mock and real sase-macro-lsp prompt filtering and ordinary Markdown
completions. Use a minimal isolated chezmoi source containing the actual root marker,
removal list, export hook and synthetic catalog to prove five seeded shims disappear and
the scoped cache appears. Record the results. Resolve any regressions and retest.

Register the verified replacement via `sase artifact create` with the patch path, label
and `--bead dev-q.5.1`. Check its digest and link it with
`sase artifact link add <new-ref> supersedes file:explicit:13527bd5a12da2e624e20801 "Keep hook fixtures synthetic and check Lua exclusion parity"`.
Remove scratch data and confirm clean opened chezmoi and sase-nvim worktrees.

Post `ROLLOUT MANIFEST · neovim-cutover` on **dev-q.5** with all seven fields in the
original plan's Land Agent section. Include the already landed exporter SHA above,
golden vectors `sha256:53274ffaad6297a3`, actual chezmoi base, final patch digest and
replacement ref. Identify this same-turn fix by the tested source tree (`git write-tree`
after staging only intended Snipstop changes) and
`git hash-object crates/snipstop-core/src/export.rs`. In `install_steps` require dev-q.9
to resolve the matching descendant using
`git log --format='%H %T' 6b92c818..origin/main` and check the exporter blob with
`git rev-parse <candidate>:crates/snipstop-core/src/export.rs`. If newer changes alter
the tree, verify the blob and rerun the numeric smoke test. Record the full resolved
revision at rollout and install that exact corrected revision on the rollout hosts.
Explicitly flag the original SHA alone as insufficient. Include the final patch apply,
checks, activation, live probe and rollback instructions. Refer to the Lua exclusion
list without printing personal names. The future commit SHA, push and CI are **never
prerequisites** for this landing.

## 4. Finish the landing in this same turn

1. Recheck the three closed children, any newer notes and drift. The lander already
   verified both scratch-only phases and triaged the only proposal, dev-q.5.1.2 #1.
   Record its outcome in the close note. Six historic differences were rolled up to
   dev-q.5 and attached to active dev-q because dev-q.9 retires the Lua copies. No
   independent task. The sibling LSP pin evidence went to dev-q.3.1. Leave the content
   and pin choices with their owners.
2. From +dev run `sase bead epic-symbols dev-q.5.1` and
   `sase bead epic-symbols dev-q.5`. Resolve every entry or re-key only for a specific
   still-open later bead needing it. Both were empty at review. Run
   `sase bead close dev-q.5.1 --note "<verification>"` with the fixes, integration, both
   check results, seven proofs, SHA, replacement ref, manifest and triage. Resolve any
   refusal normally. Never force a successful nested landing.
3. Run `just symvision` if available (currently +dev lacks a Justfile). Open `plans` via
   `/sase_repo` and set only the frontmatter `status: done` in
   `202612/neovim_cutover.md`. Verify the change. Read
   `sase bead read dev-q.5.1 -r "Need the parent link"` and
   `sase bead read dev-q.5 -r "Verify the parent phase and manifest"`. Confirm the
   corrected exporter, inert verified patch, five removals and rollout handoff satisfy
   the parent phase. Close only that phase with
   `sase bead close dev-q.5 --note "<verified SHA, corrected content identity, patch ref, proof verdicts and manifest>"`.
   Leave dev-q open for its land agent. Finish through `/sase_final` with all changed
   repositories declared. Do not wait for the host's commit.
