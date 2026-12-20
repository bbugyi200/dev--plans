---
tier: epic
title: Author, read and delegate task sase blocks in Obsidian
goal:
  "Obsidian understands the Zone 3 sase block Bob CLI now writes: plugin twins agree
  with bob-cli on fence ownership and placement, a new bob-sase plugin gives sase blocks
  resident sase lsp highlighting, completion, diagnostics, hover and a compact at-rest
  recipe card (lexical fallback on mobile), #agent renders as a violet capsule, Task
  Card Delegate edits recipes without clobbering them, and Snipstop sase-scope snippets
  expand inside sase blocks. Everything ships through bob plugins sync with chezmoi
  registering bob-sase and fixing forw."
phases:
  - id: fence-twins
    title: Teach the shared requirement twins container-aware fence ownership
    depends_on: []
    size: medium
    description:
      "fence-twins: Refresh every req_instants and task_reqs vectors.json mirror from
      landed bob-cli and port its container-aware fence scanner into the byte-identical
      task-reqs and req-instants twins so fenced decoys never become tasks or reqs while
      real siblings survive (RF2, RQ6, RQ29-RQ31)."
  - id: zone3-twins
    title: Place, tidy and set the sase block in the layout and writer twins
    depends_on:
      - fence-twins
    size: medium
    description:
      "zone3-twins: Refresh the task_reqs layout.json and writes.json mirrors and add
      Zone 3 SaseBlock to the block-layout, block-tidy and reqs-writers twins: slots,
      violations, tidy moves, note homes and a lossless set-sase writer with bare fences
      and fence lengthening (RL76-RL86, RW100-RW108)."
  - id: anatomy-twin
    title: Give the Ledger Tools anatomy model and marks the sase-block role
    depends_on:
      - fence-twins
    size: medium
    description:
      "anatomy-twin: Refresh the task_anatomy mirror and teach the bob-ledger-tools
      anatomy model the sase-block row role (TA13, TA25-TA30), then render it in anatomy
      marks with the code-bracket stroke glyph while keeping fenced lines out of every
      other row role."
  - id: agent-mark
    title: Render
    depends_on:
      - anatomy-twin
    size: medium
    description:
      "agent-mark: Extend bob-task-tag-marks so an exact #agent on a task line renders
      as a violet-washed capsule with the existing robot mask, legible on every lane
      tint and faded on closed tasks, with Live Preview reveal, Reading View in-place
      styling and the bob-cli task-tag-marks display contract updated to match."
  - id: sase-client
    title:
      Scaffold bob-sase with a lazy resident sase lsp client and per-fence documents
    depends_on:
      - fence-twins
    size: medium
    description:
      "sase-client: Create the bob-sase plugin (fragments build, docs page, settings,
      mobile-safe loading), a lazy stdio LSP client with bounded restart, and per-fence
      sase-block:// virtual documents with exact UTF-16 mapping. Register bob-sase in
      chezmoi plugins.sync and deploy it."
  - id: sase-tokens
    title: Highlight sase blocks and show diagnostics and hover
    depends_on:
      - sase-client
    size: medium
    description:
      "sase-tokens: Turn semantic tokens and the 18-slot project palette into CM6
      decorations inside sase fences, add the zero-dependency lexical fallback for
      mobile or no-sase hosts, and show diagnostics underlines and hover cards within
      the editor performance budgets."
  - id: sase-completion
    title: Complete, format and quick-fix inside sase blocks
    depends_on:
      - sase-tokens
    size: medium
    description:
      "sase-completion: Add the floating CM6 completion popover with server trigger
      characters and Ctrl+Space, snippet tabstops and fence re-indentation, Tab/Enter
      accept, Ctrl+N/Ctrl+P navigation, Esc/Ctrl+[ dismissal, onTypeFormatting spacer
      collapse and codeAction quick fixes."
  - id: sase-card
    title: Show at-rest sase blocks as a compact recipe card
    depends_on:
      - sase-completion
    size: medium
    description:
      "sase-card: Render Reading View and unfocused Live Preview sase blocks as the
      inline_short recipe card: highlighted 1-6 line bodies, a folded chevron over 6
      lines, effective project, Public, launch-gate and diagnostic badges from sase bob
      preview, and click-to-caret mapping."
  - id: task-card-sase
    title: Edit and preset task recipes from Task Card Delegate
    depends_on:
      - zone3-twins
    size: medium
    description:
      "task-card-sase: Add Edit sase block to Task Card Delegate, implement the
      delegate_presets choice with one undoable transaction and an explicit merge
      preview that never clobbers authored recipe text, show the current recipe in
      Delegate, and keep g toggling #agent in Task Card Tags."
  - id: snippets-sase
    title: Expand sase-scope Snipstop snippets inside sase blocks
    depends_on:
      - sase-completion
    size: medium
    description:
      "snippets-sase: Lift bob-snippets code vetoes only inside direct-child sase
      payloads, load a cached --scope sase snapshot there with #{project} bound from the
      leading +project or bob-sase, yield Tab to the sase completion popover, and fix
      forw in chezmoi so all 17 sase snippets expand."
decisions:
  delegate_presets:
    ask:
      "Should Delegate's Plan and Research presets arm #agent with a Zone 3 recipe
      instead of legacy tags?"
    choices:
      block_recipes:
        "Plan and Research write #agent plus a #plan or #research_swarm recipe; no new
        legacy tags"
      legacy_until_retire:
        "Recipe-less tasks keep legacy tags; only tasks with a block get #agent plus a
        merged recipe"
    default: block_recipes
    why:
      The bridge refuses a legacy tag beside a block, and one write path shrinks the
      Phase 5 migration.
    answer: block_recipes
proposed_by: bbugyi200.athena.dev-z.4
proposed_with: claude/opus
parent_bead: dev-z.4
decided_by: auto
create_time: 2026-12-20 14:19:10
status: wip
---

- **PROMPT:**
  [prompts/202612/obsidian_sase_surfaces.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/obsidian_sase_surfaces.md)
- **PARENT:**
  [202612/sase_macro_code_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

# Task-owned sase blocks in Obsidian

This child epic delivers Phase 4a (`obsidian-surfaces`) of the legend
`plan:202612/sase_macro_code_blocks.md`, commissioned by phase bead `dev-z.4`. Read the
legend plan's "Phase 4a" section and the research report
`file:explicit:36a4181de244f1effd8b84b5` through `sase artifact read`, especially
section 4 ("Obsidian experience") and section 6 ("Snipstop `scopes.sase` audit"). The
legend's DECISIONS are final and apply here: `fence_syntax = bare`,
`snipstop_sase_scope = keep_scoped`, `obsidian_block_fold = inline_short`, and
`command_substitution_policy = gate_confirm`.

## State at planning time (2026-12-20)

No Phase 4a code exists yet. Everything this epic consumes has already landed:

- **bob-cli** (`gh:bobs-org/bob-cli`, HEAD `3cdda7cd`, containing `050bd1a0`,
  `1222a218`, `f2d47949` and `6458194c`) owns the canonical fixtures. Thirteen
  bob-plugins mirrors still match pre-epic bob-cli and differ from it:
  - `req_instants/vectors.json` in block-id-prompt, bob-ledger-tools,
    bob-navigation-hotkeys and task-status-cycler (RF2 changed);
  - `task_reqs/vectors.json` in the same four plugins (RQ6 changed, RQ29-RQ31 added);
  - `task_reqs/layout.json` and `task_reqs/writes.json` in bob-navigation-hotkeys and
    task-status-cycler (RL76-RL86 and RW100-RW108 added; RW100-RW108 use a new
    `op: "set-sase"`);
  - `task_anatomy/vectors.json` in bob-ledger-tools (TA13 changed, TA25-TA30 added, new
    row role `sase-block`).

  The legend's `dev-z` note and the `dev-z.4` handoff note give the matching bob-cli
  paths and the code-bracket child glyph path
  `M10 3.5 5.5 8l4.5 4.5 M6 3.5l4.5 4.5L6 12.5`. Zone 3 is the task-owned reusable
  recipe. Consume `decisions:task-owned-sase-blocks` in bob-cli rather than the Zone 3
  slice of `decisions:task-block-anatomy`.

- **bob-plugins** (`gh:bobs-org/bob-plugins`, HEAD `89167da4`) has no `bob-sase` plugin.
  Its twins are byte-identical copies guarded by `scripts/test-*-copies.cjs`.
  bob-snippets vetoes every code fence (`SNIPPETS_AST_VETO_NEEDLES` in `010-load.js`,
  checked in `040-prose-guard.js`). It exports only `--scope obsidian` in `050-store.js`
  and quarantines unbound `#{project}` (`SNIPPETS_QUARANTINE_RE`). The bob-ledger-tools
  `styles.css` already defines `--bob-anatomy-glyph-agent`. Task Card Delegate
  (`bob-navigation-hotkeys/src/319-task-card-delegate-model.js`) maps Do, Plan and
  Research to `#agent`, `#agent_plan` and `#agent_research`.
- **sase-core** `sase lsp` (`crates/sase_macro_lsp/src/server/mod.rs`) already
  advertises everything the client needs:
  - full text sync;
  - completion with resolve and the trigger characters `# ! / % . @ : ( , + < = { |`;
  - hover, definition, and code actions (quickfix, refactor.rewrite, source);
  - full semantic tokens with a legend;
  - `documentOnTypeFormatting` on `(`;
  - `executeCommand` (refresh, open source, spacer accept);
  - `experimental.sase.projectTagPalette`.

  It also parses `sase-block://…?project=<p>&bob_block=1` virtual URIs
  (`server/documents.rs`). This epic needs no sase-core or sase change.

- **sase-bob** `sase bob preview --note <path> --line <n> -f json` (already run by Task
  Card Delegate) returns `route.project`, `route.via`, `visibility`, `visibility_glyph`
  and `sase_block.{present,digest,mode,size,output_stores,requires_cmdsub_gate}`. Its
  per-mode rows carry the refusals.
- **chezmoi**: `home/dot_config/snipstop/snippets.yml` holds 17 `scopes.sase` entries,
  and `forw` still has both bugs (`wait_chats` should be `wait.chats`, and `{% endif %}`
  should be `{% endfor %}`). `home/dot_config/bob/config.yml` `plugins.sync` does not
  list `bob-sase`. `snipstop export --scope sase --format json --offsets utf16` emits
  global plus sase entries and leaves `#{project}` literal in `text`.

## Boundaries and order

Each worker opens the repositories it edits with `/sase_repo`:
`sase repo open gh:bobs-org/bob-plugins -r "…"`, plus `sase repo open chezmoi -r "…"` or
`sase repo open gh:bobs-org/bob-cli -r "…"` when its phase says so. Work only in the
printed checkouts, read each repository's `AGENTS.md` first, and commit through
`/sase_final`.

bob-plugins rules that every phase follows:

- Edit `src/` fragments and run `npm run build`. Never hand-edit a generated `main.js`.
  Keep each hand-edited fragment at or under 1000 lines. Split rather than grow.
- Run `npm ci` after a lockfile change. Run `npm run build:check`, `npm run docs:check`
  and `npm test`.
- Every new or changed CM6 extension, decoration source or DOM post-processor goes in
  `docs/develop/editor-performance.md`'s inventory. It must also stay inside that
  document's synthetic editor budgets. Notes without a `sase` fence pay nothing beyond a
  cheap text check.
- After landing, run `bob plugins sync` (or `-p <id>` for the plugins it touched).
  Follow the overwrite-refusal procedure in `AGENTS.md` and
  `docs/develop/deployment.md`. Never pass `-F` on your own.
- Use synthetic vaults and the existing real-Obsidian E2E harnesses for tests. No phase
  edits vault notes.

A "direct-child `sase` fence" means exactly what bob-cli's container-aware scanner
means: a fence with info string `sase` that is a direct child of an open or closed
`#task` line. Under `fence_syntax = bare`, the canonical form is `\t```sase`, a longer
backtick run when the payload contains backticks, or a tilde fence. A direct-child
`\t- ```sase` is read tolerantly. Fences at depth 2 or deeper, fences inside other
fences, and unclosed fences are not recipes. Plugins never parse SASE syntax: semantics
come from `sase lsp` or `sase bob preview`. The only allowed exception is the lexical
fallback highlighter and the leading-`+project` read in `sase-card` and `snippets-sase`.

Out of scope:

- Bob Mac Capture (`dev-z.5`).
- Vault migration and retirement of `#agent_plan`/`#agent_research` (`dev-z.6`). This
  epic keeps both legacy tags readable everywhere.
- Neovim Markdown fence injection. The research marks it optional, and no
  `tree-sitter-sase` parser exists to inject.

Order: `fence-twins` lands first because every later phase reuses its scanner. Three
independent tracks can then run in parallel because they touch different plugins'
generated bundles:

- ledger: `anatomy-twin` then `agent-mark`;
- writers: `zone3-twins` then `task-card-sase`;
- bob-sase: `sase-client`, `sase-tokens`, `sase-completion`, then `sase-card`.

`snippets-sase` follows `sase-completion` for the Tab hand-off. Phases on the same
plugin are serialized so generated `main.js` files never conflict.

## fence-twins

Refresh the four `req_instants/vectors.json` mirrors and the four
`task_reqs/vectors.json` mirrors. Also refresh each directory's `README.md` when
bob-cli's differs. Copy byte for byte from the opened bob-cli checkout and record the
bob-cli commit in the commit body. Then port the container-aware fence ownership from
bob-cli `src/native/markdown.rs` (and its task-reader masks) into
`task-reqs-lines-twin.js` and `task-reqs-twin.js` (byte-identical in block-id-prompt,
bob-navigation-hotkeys and task-status-cycler) and into `req-instants-twin.js` (all four
copies). bob-ledger-tools reads the same `task_reqs/vectors.json` through its own
`139-task-reqs.js`, not a twin. Update that reader too, and check bob-navigation-hotkeys
`130-fences-and-status.js` for fence logic that has to agree. The rules to port:

- tab and space indentation;
- list-item fence openers;
- longer and tilde closers;
- unclosed-fence recovery;
- masks that keep fenced lines out of task, ID, req and note discovery.

Expose one pure helper that later phases copy. It should return each task's direct-child
`sase` fence span: opener line, closer line, payload lines, content column, and marker
run. Give it a `scripts/test-*-copies.cjs` guard. Prove RF2, RQ6 and RQ29-RQ31 plus the
existing vectors in every carrying plugin. Add a many-task scaling unit check so the
scan stays linear.

## zone3-twins

Refresh `task_reqs/layout.json` and `task_reqs/writes.json` in bob-navigation-hotkeys
and task-status-cycler. Add Zone 3 `SaseBlock` (after Cancel Log and Managed Links,
before Reqs) to `task-block-layout-twin.js` and `task-block-tidy-twin.js`. This covers
slots, the RL78 violation, tidy moves, bullet-fence normalization to bare form, and RL80
note homes. Add a lossless `taskSaseBlockSet(contents, taskLine, payload)` to
`task-reqs-writers-twin.js` mirroring bob-cli's zone writer:

- insert or replace the fence;
- omit it on an empty payload;
- lengthen the fence when the payload holds a backtick run;
- preserve sibling bytes.

Teach `scripts/task-reqs-vectors.cjs` the `set-sase` op. Also export a slot helper that
returns where an empty Zone 3 fence skeleton goes, so `task-card-sase` can insert one
for editing without hitting RW105's omission rule. Prove RL76-RL86 and RW100-RW108 plus
all existing cases, and keep the copies tests green.

## anatomy-twin

Refresh `bob-ledger-tools/scripts/fixtures/task_anatomy/vectors.json`. Teach
`264-plugin-task-anatomy-model.js` the `sase-block` role: one row on the opener line,
owned by the task, covering the whole fence, with fenced interior lines never producing
other roles. This must satisfy TA13 and TA25-TA30. Copy the fence helper from
`fence-twins` as a guarded twin if the model needs it. In
`264-plugin-task-anatomy-marks.js` and `styles.css`, render the `sase-block` row with
the code-bracket stroke glyph (path in the state section, same 16×16 stroke family and
`stroke-width` as the existing anatomy glyphs). Update `docs/bob-ledger-tools.md`.
Extend the anatomy unit tests and the anatomy look E2E
(`scripts/obsidian-task-anatomy-look-e2e.cjs`).

## agent-mark

In `138-task-tag-marks.js` and its plugin wiring (`264-plugin-task-tag-type.js` and
siblings), add an exact, case-sensitive, boundary-matched `#agent` mark on task lines.
It uses the same token rules as `#task`, so `#agent_plan`, `#agents` and `foo#agent`
never match. The mark is a capsule:

- `border-radius: 999px`, `font-size: 0.8em`;
- the `--bob-anatomy-glyph-agent` mask plus the label `agent`;
- `--bob-agent-tag-ink: color-mix(in srgb, var(--color-purple, #a882ff) 78%, var(--text-normal))`,
  a 12% wash fill and a 32% hairline border;
- faded toward `--text-faint` at `opacity: 0.75` on closed tasks.

It must stay legible over the Blocked `[?]`, WIP `[/]` and Next `[*]` line tints in both
themes. Live Preview reveals the literal `#agent` on inclusive cursor touch. Reading
View styles `a.tag` in place with `bob-agent-tag-mark`, so copy bytes and tag-search
clicks stay intact. The tooltip is
`#agent · armed for SASE dispatch\nSpace g to toggle`, with no `::`. Legacy
`#agent_plan`/`#agent_research` keep today's rendering. In bob-cli
(`sase repo open gh:bobs-org/bob-cli`), add the `#agent` capsule to the
`docs/task-tag-marks.md` display contract that the fragment header names, and pass
bob-cli `just docs-check`. Update `docs/bob-ledger-tools.md`. Add unit vectors for token
boundaries and a look E2E over the three lane tints and a closed task.

## sase-client

Create `plugins/bob-sase/`:

- `manifest.json` with `isDesktopOnly: false`, plus `src/fragments.json` and fragments.
- `styles.css`.
- `docs/bob-sase.md`, a `docs/nav.yml` entry, and the generated inventory.

The client layer:

- **Settings**: the `sase` path override and an enable toggle.
- **Loading**: load `child_process` lazily through the same optional-require pattern as
  Task Card Delegate. On Obsidian Mobile or when `sase` cannot be resolved (setting,
  then `~/.local/bin/sase`, then the Homebrew paths, then `PATH`), stay in fallback mode
  with no errors.
- **Spawn**: start `sase lsp` only when an open Markdown view contains a direct-child
  `sase` fence (found with the copied, guarded fence helper).
- **Framing**: Content-Length JSON-RPC over stdio, with request ids, timeouts, and
  cancellation of superseded requests.
- **Initialize**: send `snippetSupport: true`, then cache the semantic-token legend,
  trigger characters and `experimental.sase.projectTagPalette`.
- **Restart**: restart with bounded exponential backoff, give up after repeated crashes
  with one Notice, and shut down cleanly on unload.

Per fence, open exactly one virtual document:
`sase-block://<url-encoded vault path>#<1-based open line>?project=<p>&bob_block=1`,
with `languageId: "sase"`. The text is the dedented payload only.

- `<p>` is `route.project` from a cached `sase bob preview -f json` for the owning task.
  Omit it until resolved, and reopen the document when it resolves or changes. Use
  display labels only (`decisions:project-labels-never-keys`).
- Track documents by fence identity across edits. Send debounced full-text `didChange`,
  and `didClose` when a fence disappears or the note closes.
- Provide pure, unit-tested mappers between CM6 offsets and LSP UTF-16
  `(line, character)`. They must cover tab and space content columns, astral characters,
  and CRLF.
- Expose `app.plugins.plugins["bob-sase"].api` (versioned) with `fenceAt(view, pos)`,
  `effectiveProject(path, line)` and `isCompletionOpen(view)` for later phases and
  bob-snippets.

Tests drive a deterministic fake LSP server script. Add one opt-in integration test
against a real `sase lsp` that skips with a diagnostic when `sase` is absent. In
chezmoi, add `bob-sase` to `plugins.sync` in `home/dot_config/bob/config.yml`. Follow
chezmoi `AGENTS.md`: commit, then `chezmoi update -a --force`, before
`bob plugins sync -p bob-sase`.

## sase-tokens

Map server semantic tokens through the cached legend to CM6 mark decorations inside each
fence's payload range only. Cover macros, directives, typed arguments, Jinja delimiters
and variables, artifact refs, alternations and project tags. Project tags use the exact
18 palette accents in both themes.

Request tokens after a debounced change. Keep the last good tokens mapped through edits
until the response arrives, so typing never flickers or blocks. Publish diagnostics as
wavy error and warning underlines, plus a hover card with markdown docs and signature.
Hover is requested on mouse hover with a delay and through a command for Vim users.

Add the zero-dependency lexical fallback for `+project`, `#macro`, `%directive` and
`{{ jinja }}`. It is used on mobile, before the server is ready, and when `sase` is
unavailable. Register inventory entries in `editor-performance.md`. Add unit tests for
token decoding and decoration ranges, plus a perf test showing no-fence notes and
in-fence typing stay inside budget. Add a real-Obsidian E2E with the fake server.

## sase-completion

Build a floating completion popover directly on `@codemirror/view` and
`@codemirror/state`, with no new npm dependency. Give it the stable class
`bob-sase-completion` and report its open state through the API.

- **Open**: on the server's trigger characters and on `Ctrl+Space`.
- **Accept**: `Tab`/`Enter` accept. Honor `completionItem/resolve`, `textEdit` ranges
  and LSP snippet tabstops (`$1`, `${1:x}`, `$0`), and re-indent multi-line insertions
  with the fence's content prefix.
- **Navigate**: `Ctrl+N`/`Ctrl+P` and the arrow keys.
- **Dismiss**: `Esc` or `Ctrl+[` (`decisions:q-and-ctrl-bracket-mirror-esc`). Dismissal
  must not leave Vim insert mode unexpectedly.
- **Format**: send `textDocument/onTypeFormatting` on `(` and apply the spacer-collapse
  edits. Run the server's spacer-accept `executeCommand` where the server's completion
  item asks for it.
- **Quick fixes**: offer `textDocument/codeAction` quick fixes for the diagnostic under
  the caret through a command and the hover card.

Every edit is one undoable transaction mapped back through the UTF-16 mappers. Add unit
tests for the snippet parser, re-indentation and key handling, plus a real-Obsidian E2E
with the fake server.

## sase-card

Register `registerMarkdownCodeBlockProcessor("sase", …)` for Reading View, and add a
Live Preview replace decoration that shows the card while the caret is outside the
fence. The raw source returns the moment the caret enters the fence. Implement
`obsidian_block_fold = inline_short`:

- Payloads of 1-6 lines render inline in `0.88em` monospace with tight `4px 10px`
  padding, using semantic tokens when the server is ready and the lexical fallback
  otherwise. A one-line `#plan %m:@xlarge` takes about one bullet row.
- Payloads of more than 6 lines fold behind a disclosure chevron that shows the first
  line and the line count.

The quiet header shows:

- a monochrome stroke `< >` mark;
- the effective project badge: muted `↳ <project>` when `route.via` says it came from
  the note chain, accented `+<project> ↗` when the block's leading `+project` overrides
  it;
- a `Public` pill when `visibility` is public;
- an amber launch-gate pill when `sase_block.requires_cmdsub_gate` is true. Per
  `gate_confirm`, the tooltip says launch needs explicit confirmation;
- an amber or red dot for warnings or errors.

The badges come from cached `sase bob preview -f json`, keyed by note path, task line
and `sase_block.digest`. On mobile or when preview is unavailable, show only a lexical
leading-`+project` badge and no Public or gate pill. Clicking any card character in Live
Preview places the caret at that exact source character. Non-task or nested `sase`
fences render as ordinary code. Cover this with unit tests for the fold, badge and
click-to-caret mapping, and with a look E2E in both themes.

## task-card-sase

In bob-navigation-hotkeys Task Card Delegate (`319-task-card-delegate-model.js`,
`355-picker-task-card-delegate-stage.js`, `docs/task-card.md`):

- Show the task's current recipe (first lines, monospace) and the preview's derived
  `sase_block.mode`.
- Add **Edit sase block** on a free single-key shortcut (prefer `e`). It focuses the
  existing Zone 3 fence payload, or inserts an empty bare fence skeleton at the
  `zone3-twins` slot and places the caret inside.
- Arming applies the selected preset. The tag edit and recipe write happen in one
  undoable editor transaction through the `zone3-twins` writer.

The recipe merge never clobbers authored text:

- Keep the leading `+project`, the `%` directives and the prose.
- Replace only the mode macro: the planning markers
  `#plan`/`#tale`/`#epic`/`#if_so_plan` and a bare `#research_swarm`.
- Show an explicit before/after preview that requires confirmation whenever the change
  would replace a macro carrying arguments or framing text.

Arming `#agent` removes a legacy `#agent_plan`/`#agent_research` on the same task line,
because the bridge refuses the combination. Keep `g` toggling `#agent` in Task Card Tags
(`decisions:task-card-tags-toggle-catalog`), and prove that toggling it off leaves the
recipe intact. Add model unit tests for every merge case and a Task Card E2E.

> [!decision] delegate_presets = block_recipes Do arms `#agent` only. Plan arms `#agent`
> and sets or merges `#plan` into the recipe. Research arms `#agent` and sets or merges
> `#research_swarm`. New delegations never write `#agent_plan` or `#agent_research`.
> `docs/task-card.md` describes Plan and Research as recipe presets.

> [!decision] delegate_presets = legacy_until_retire On a task without a recipe, Plan
> and Research write `#agent_plan` and `#agent_research` exactly as today. On a task
> that already owns a recipe, they arm `#agent` and merge `#plan` or `#research_swarm`
> into it as above. `docs/task-card.md` documents both paths until `dev-z.6` retires the
> legacy tags.

## snippets-sase

In bob-snippets:

- **Payload detection**: copy the guarded fence helper (or call `bob-sase.api.fenceAt`
  when present) to tell when the caret is inside a direct-child `sase` payload. Marker
  lines and other fences keep the veto.
- **Veto**: skip the `code`/`formatting-code` AST veto only there
  (`040-prose-guard.js`).
- **Snapshot**: in `050-store.js`, add a second cached snapshot from
  `snipstop export --scope sase --format json --offsets utf16` and
  `check --scope sase --strict`. It uses the same refresh, staleness and failure
  handling as the obsidian snapshot. Use it for Tab expansion and the picker inside
  `sase` payloads, and use the obsidian snapshot everywhere else.
- **Project binding**: bind `#{project}` at expansion time from the payload's leading
  `+project` token, else from `bob-sase.api.effectiveProject`. Shift the tabstop and
  exit offsets accordingly. Lift `SNIPPETS_QUARANTINE_RE` only for a bound `#{project}`.
  Unbound entries stay quarantined, and the status pill gives the reason.
- **Tab hand-off**: extend the existing popup check (`060-cm6-extension.js`) so Tab
  yields while `.bob-sase-completion` is open.

In chezmoi, fix `forw` (`wait_chats` becomes `wait.chats`, and `{% endif %}` becomes
`{% endfor %}`). Keep all 17 entries in `scopes.sase`. Run `snipstop check`, commit,
then `chezmoi update -a --force`. Add unit tests for the carve-out boundaries, project
binding and offset shifts. Extend the bob-snippets real-Obsidian E2E so `rs`, `rsa`,
`qp`, `forw`, `bd`, `epic`, `repic`, `s` and `wb` expand inside a `sase` block, and stay
inert in prose and in non-`sase` fences.

## Verification and handoff

1. Each phase runs its focused tests, then `npm run build:check`, `npm run docs:check`,
   `npm test` and the E2E suites it touched on the integrated bob-plugins checkout.
   Phases touching bob-cli run `just docs-check` there. Phases touching chezmoi run that
   repository's checks. Use `/sase_monitor` for long runs. After landing, deploy with
   `bob plugins sync` under the overwrite rules. Record the commands, results and commit
   IDs in the phase close note.
2. Before treating a failure as pre-existing, reproduce it on the unchanged base. Record
   an identical base failure with its evidence, and any existing task ID, through
   `sase bead note <assigned-id> 'PROPOSED FOLLOW-UP: …'`. Do not create beads. Check
   `sase bead epic-symbols <assigned-id>` and resolve or re-key any leftovers, then
   close only the assigned phase with verified results.
3. The child land agent verifies every phase in the landed trees:
   - all 13 mirrors are byte-identical to bob-cli;
   - the copies tests pass;
   - a real-Obsidian smoke on a synthetic vault with a real `sase lsp` shows tokens,
     completion, diagnostics, the card and snippet expansion;
   - the mobile/no-`sase` fallback loads without errors;
   - `bob plugins sync --dry-run` is clean.

   It then reports the bob-plugins, chezmoi and bob-cli revisions, the API surface
   (`bob-sase.api`, `taskSaseBlockSet`) and the test evidence to `dev-z.4` and to
   `dev-z.6`, whose migration consumes the Delegate behavior. It runs
   `sase bead epic-symbols dev-z.4` before settling `dev-z.4` through the child land
   workflow. Leave `dev-z` and every ancestor plan bead to their own land agents.
