---
tier: epic
title: Give Bob tasks one reusable SASE block and protect it across reads and writes
goal: "Bob CLI recognizes and preserves one opaque Zone 3 recipe per task, refuses
  unsafe changes, exports exact requests v2, and supports new and existing tasks in
  capture grammar 52. The bridge and desktop teams can consume tested contracts without
  guessing at Markdown or capture syntax.

  "
phases:
  - id: fences
    title: Scan physical Markdown lines and assign fence ownership
    depends_on: []
    size: medium
    description:
      "fences: Replace the shared marker loop with container-aware ranges, compatible
      masks, task boundaries and per-owner payload, diagnostic and revision facts. Pin
      indentation, closer, unclosed sibling recovery and byte fidelity in Rust."
  - id: masked-readers
    title: Give task readers the same view of literal content
    depends_on:
      - fences
    size: medium
    description:
      "masked-readers: Share the raw-line index across note tasks, IDs, requirements,
      direct children, anatomy, request facts and tag scans. Remove lossy list
      stripping, invalidate affected facts and pin decoys plus real siblings."
  - id: protect
    title: Protect task recipes during signed Markdown writes
    depends_on:
      - masked-readers
    size: medium
    description:
      "protect: Extend both signed-agent guards across complete before/after batches.
      Refuse additions, changes, deletions and swaps even on unarmed tasks while
      allowing exact task moves and authorized dispatch consumption. Exercise previews."
  - id: requests
    title: Version agent requests and bind claims to the exact recipe
    depends_on:
      - masked-readers
    size: medium
    description:
      "requests: Ship only agents requests at schema 2, including targeted, image and
      error paths. Emit structured state, protect both digests, isolate snapshots,
      preserve bind and refusal behavior, and commit the breaking change with !."
  - id: anatomy
    title: Register the SASE block as a single child in the third writer zone
    depends_on:
      - protect
      - requests
    size: medium
    description:
      "anatomy: Represent the opener and bounded extent in task children, anatomy,
      layout and insertion slots. Add code-bracket glyph metadata and shared anatomy and
      requirement vectors. Preserve note homes and first-req scoop behavior."
  - id: zone-writers
    title: Write bare fences and normalize them safely in tidy
    depends_on:
      - anatomy
    size: medium
    description:
      "zone-writers: Provide one lossless Zone 3 set, replace and clear operation for
      later writers. Fix tidy ordering, tolerant bullet normalization and new-task
      canonicalization. Prove idempotence, empty omission and malformed-input safety."
  - id: transfers
    title: Keep recipes on the right task during move, archive and split
    depends_on:
      - zone-writers
    size: medium
    description:
      "transfers: Protect fence bytes from fragment reindentation, link and ID repairs,
      archive transforms and split candidate selection. Verify real transfers, nested
      owners, dry-run parity and signed moves."
  - id: merge
    title: Resolve recipe ownership before copying merge payloads
    depends_on:
      - transfers
    size: medium
    description:
      "merge: Reuse the protected transfer ranges. Keep, adopt or coalesce a single
      recipe for task destinations and reject conflicts atomically across all sources.
      Cover CLI and capture merge paths, retained history and non-task destinations."
  - id: capture-syntax
    title: Isolate raw capture payloads before parsing Bob markers
    depends_on:
      - anatomy
    size: medium
    description:
      "capture-syntax: Carry one typed set or clear intent per eligible item through
      shared draft, directive and editor parsing. Protect raw line tails and child
      fences from tokenization, global declarations and item splitting. Test original
      UTF-8 ranges, collisions and incomplete input before enabling writes."
  - id: capture-edits
    title: Plan capture writes and return the original target for editing
    depends_on:
      - capture-syntax
      - zone-writers
      - merge
    size: medium
    description:
      "capture-edits: Connect new tasks and explicit @route+id edits to Zone 3 and the
      staged tag editor, bypass Ensure Next for recipe edits and expose
      existing_sase_block, inferred_route and exact before/after rows in dry runs. Prove
      rollback and guard parity."
  - id: grammar
    title: Publish capture grammar 52 and test the client contract
    depends_on:
      - capture-edits
    size: medium
    description:
      "grammar: Finish capture-parse spans, completion and rewrite isolation. Advertise
      revision 52 only with the full writer and preview contract. Update help, JSON
      examples, goldens and cross-command tests, and compare keystroke costs."
  - id: records
    title: Coordinate Bob CLI memory publication and verify the result
    depends_on:
      - grammar
    size: medium
    expect_commit: false
    description:
      "records: Obtain a Bob CLI project plan for the commissioned glossary:sase-block
      and the two approved supersessions. Verify the landed records, links and generated
      docs. This phase runs the handoff and verification commands only. The Bob CLI
      worker owns the publication commit because dev cannot resolve those memory webs."
proposed_by: bbugyi200.athena.dev-z.2
proposed_with: codex/gpt-6.3-astra
parent_bead: dev-z.2
create_time: 2026-12-19 16:09:22
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_cli_sase_blocks.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/bob_cli_sase_blocks.md)
- **PARENT:**
  [202612/sase_macro_code_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

# Task-owned SASE blocks in Bob CLI

This is the Bob CLI foundation commissioned by `dev-z.2` in
`plan:202612/sase_macro_code_blocks.md`. Read the design and its research snapshot
`file:explicit:36a4181de244f1effd8b84b5` through `sase artifact read`, especially
sections 2, 5 and 7 of the report. The phase has no prior implementation notes. At Bob
CLI `0fd86da8`, the marker loop stops at three spaces, the anatomy pass skips all
fences, the writer has six zones, requests use the shared agents v1 constant and capture
advertises 51. There is no `SaseBlock` implementation to finish piecemeal.

## Boundaries and order

Each worker opens `bob-cli` through `/sase_repo` with `sase repo open bob-cli -r "…"`,
works only in the printed checkout on its normal branch, and reads its `AGENTS.md`. Use
`/sase_memory_read` there for `cli_rules.md`, `docs.md` and the governing records. Check
the prerequisite commits in that checkout before editing. Scope the final commit to Bob
CLI through `/sase_final`. Use synthetic vaults for writes. No install, live vault
mutation, client deployment or tag retirement belongs to this epic.

`#agent` on the task line arms one request. A direct code fence stores reusable
instructions. The agent link records the claim. Untagged recipes are drafts and claim
consumes the tag while retaining the recipe. Keep legacy request tags working through
the bridge transition. Bob handles Markdown structure and UTF-8 bytes only. Leave SASE
imports, macro and Jinja interpretation, project resolution, execution, exposure and
approval to the other legend phases. Preserve literal `$(...)` for the bridge's
confirmed launch gate. The desktop phases own scoped snippets, short inline cards and
their clients. Release no writer to the vault before the bridge is ready.

Run the signed-write and requests branches after the common readers. Keep their edits
separate in `agent_tags.rs` and `agents/` respectively. Join them before any writer
recognizes the new role. Capture parsing can then proceed alongside layout and transfer
work. Finish merge before connecting the capture planner so its shared merge path is
safe. The reader, guard and command-specific version boundary must all precede capture.
Keep intermediate commits buildable, with focused tests in each.

## Shared example and invariants

The following example uses one tab per level. Only the first task appears in the
untargeted request scan. Its real requirement survives, the trap is never an ID, and the
final task's block is visible on targeted lookup.

````markdown
- [ ] #task Reproduce stale preview #agent ^preview
  - 🪢 **LINKS:** [[work#^other]]

  ```sase
  +demo %m:@xlarge #plan
  Check {{ bead_id }} against this example.

  - [ ] #task Literal example #agent ^trap
  ```

  - [ ] Preserve the selected row
  - **Notes**
    - Existing observation

- [ ] #task Leave this draft alone ^other
  ```sase
  #research_swarm(gemini=true)
  ```
````

Keep separate representations for the exact source range and the opaque payload. The
source includes both markers. For payload text remove only structural indentation up to
the content column on each body line and the single framing line break before the
closer. Preserve extra spaces, tabs, trailing blanks, internal line endings, blank lines
and Unicode. Keep extra logical trailing newlines via blank body lines. The revision is
`sha256:` plus the full lowercase SHA-256 hex of that exact UTF-8 text. Never trim or
normalize it for hashing or equality. Pin these conventions in vectors using
independently computed expected bytes and hashes. Keep the source range for
byte-preserving copies and guard checks even for empty or invalid blocks.

## fences

Work under `src/native/`. Replace the detection logic of `markdown.rs` (`fence_marker`,
`closes_fence`, `fenced_lines`) with a single forward pass over physical lines. Preserve
range-based and single-line adapters needed by existing consumers. Index by line and
byte offset, including open line, optional close line, bounded end, content indentation
column, marker character and length, raw info, container prefix, owner task line and
direct-child status. Use one source of indentation and list ancestry. Preserve byte
offsets separately from visual tab columns. Keep task recognition in `note_tasks` using
its configured filter and settings. Attach owners as non-masked task and list boundaries
are established, without a recursive call back into the scanner.

- Respect frontmatter and quote exclusions. Support spaces, tabs, mixed indentation,
  bare fences, `-`, `*`, `+` and numbered markers ending in `.` or `)`. A run needs at
  least three backticks or tildes. Reject a backtick opener with a backtick in its info
  string. Only a compatible container column, same character, sufficient length and
  whitespace-only suffix close the fence. A literal list marker in the body cannot make
  a closer. Cover short, longer, wrong, suffixed and nested runs.
- Give every fence an inclusive mask. A trimmed ASCII case-insensitive info string
  exactly equal to `sase` qualifies only at depth one relative to the nearest real
  owning task. For a bullet opener measure ownership at the bullet and align body and
  closer to the marker column. A nested subtask can own its own direct child. A
  top-level example, extra info words, a quote, another language, and deeper examples
  beneath requirements, notes, drawers or logs stay inert.
- Bound an unclosed child by its container exit or EOF. Reprocess the first real
  outdented sibling. Do not stop at blank lines or a decoy within the container. Mark
  uncertain direct indentation invalid. Leave clear deeper examples inert. Expose one
  per-owner absent, present or invalid result, with source locations. Count direct
  candidates before empty omission. Duplicate, unclosed and genuinely ambiguous direct
  blocks are invalid even if a candidate looks empty. A lone well-formed empty block
  contributes no instructions. Allow consumers to reuse the same result without
  rescanning per task. Test LF, CRLF, EOF without newline, non-default task filters and
  nested owners.

## masked-readers

`note_tasks::scan` currently reads physical lines, while `task_reqs`, `task_children`
and `task_anatomy` strip list markers from each line first. Use the same physical index
for task and block-ID collection, `unique_capture_task_line`, task extents,
`forest_for_note` / `note_req_forest`, ancestor walks, direct children, drawer
recognition and anatomy. Pass it through batched reads. Fence content cannot participate
in nearest-parent searches or truncate a task. Preserve ordinary fenced prose as source
even when it has no classified rows. Cover `task_status_hooks` consumers that find links
or task children. Replace `FamilyTagCounts::of_text`'s separate prefix loop. Preserve
YAML and ordinary protected-tag rules.

Exercise `agents/requests.rs` discovery and the note facts cache. Invalidate old
`FACTS_SCHEMA` / `FACTS_INPUT` for changed detection, and version any other affected
cached task facts narrowly. Compare warm and uncached scans. Add cases to
`tests/fixtures/task_reqs/vectors.json` and Rust scanner tests with decoy tasks, IDs,
links, drawers and checkboxes in ordinary and SASE fences at depths 0, 1 and 2. Assert
zero leaks and positive recognition of the following sibling task, requirement and tag.
Include a payload line consisting of a list marker and backticks followed by a decoy.
Exercise both an unclosed direct block and a valid sibling owner after it.

## protect

Extend `agent_tags::{refuse_added_for_agent,refuse_added_when}`, preserving existing
family-tag promotion, reopening and signature-warning behavior. Compare complete
Markdown before/after sets, including creations, removals and trash, before staging
writes. Reuse the task scan for every changed file. Keep lazy signer lookup and return
the existing `agent_request_refused` contract with an actionable message that omits
recipe text.

Compare owner-associated raw block bytes and multiplicity in both directions. Pair
unchanged owners using task identity and transaction evidence for moves. For id-less or
ambiguous owners require an unambiguous match, using the unchanged task line or a
verified whole-task move. A file path or line number alone breaks valid moves. Comparing
hashes without owners permits swaps. Reject creation, modification, removal, promotion
from inert to direct, demotion, swaps between IDs and same-count substitutions even on
untagged tasks. Protect delimiter and whitespace edits and malformed candidates too.
Allow unrelated note edits, ordinary status transitions, exact whole-task relocation and
legitimate `--origin dispatch` consumption without granting a block-edit bypass.

Test both helpers and real final boundaries in `capture/mod.rs`,
`task_status_hooks_write/apply.rs`, `vault_rewrite/mod.rs` and the already-resolved
signer path in `records/cli.rs`. Check config-derived `agent.name_env`, tag-only
regressions, human success, preview/commit agreement and no partial writes to any file
after a refusal. Audit dispatch's direct writers for the same preservation invariant.
Reuse the existing transaction checks for every path.

## requests

In `agents/requests.rs` and `requests_cli.rs` use a requests-only schema constant and
route the shared `cli.rs::report_error` through the command's version. Cover collection,
`--task`, `--note/--line`, image export, empty results and JSON errors. Keep
`agents/model.rs::SCHEMA_VERSION` and every other verb at v1. A v1-only reader must
reject the v2 envelope before it can ignore a recipe.

Every request includes a top-level `sase_block` beside `snapshot`, including explicit
untagged lookups. Keep existing lane, eligibility and family-tag selection semantics.
Use the following contract, with one-based opener locations and structured diagnostics.

| state     | text          | line                  | revision           | diagnostics                                     |
| --------- | ------------- | --------------------- | ------------------ | ----------------------------------------------- |
| `absent`  | null          | null                  | null               | empty array                                     |
| `present` | exact payload | opener                | full prefixed hash | empty array                                     |
| `invalid` | null          | first affected opener | null               | one or more objects with code, line and message |

Use `unclosed_sase_block`, `duplicate_sase_block` and `ambiguous_sase_block_indent`.
Never choose a first recipe on conflict or hide an invalid tagged request. The bridge
needs that row to issue one actionable refusal. Exclude the entire range from quoted
notes, reqs, links, flags and image discovery. Confirm that a fake `⚠️ AGENT:` inside a
recipe cannot be read, removed or deduplicated as a real refusal.

`block_digest` and `intent_digest` currently trim every line. Mix the exact revision
into both with unambiguous framing, using the same shared logic everywhere including
guarded lookup, anchor, refuse, bind and image reads. Preserve significant bytes of all
bounded invalid candidates too. Apply managed-row exclusions only to real rows. Keep the
existing wire field `digest`, 12-hex digest widths, note revision and no-block
baselines. Keep intent stability for anchoring and real refusal-row updates. Pin stale
checks for a single trailing space, blank line or changed tab including a fake refusal
line. Verify unrelated edits outside the task stay stable.

Exercise the claim, retry, redo and stale `--expect` paths. Bind must consume the
request tag, insert its normal link and log, and preserve the original recipe bytes.
Keep refusal placement outside even an unclosed span. Test in `agents/*_tests.rs` and
`tests/cli/agents*.rs`, with machine-readable fixtures for the bridge. Update
`docs/agents.md` and the JSON reference. Use a subject such as
`feat(agents)!: expose task recipes in requests schema 2`.

## anatomy

Extend the note-aware path in `task_children.rs` to yield one `TaskChildKind::SaseBlock`
per direct candidate. Account for the opener before the normal fenced-line and list-item
skips. Emit one `AnatomyRole::SaseBlock` row (`role: "sase-block"`) with owner, owner
state, depth 1 and a monochrome `< >` stroke mark in the role metadata and vectors. Body
and closer have no extra rows. Keep unknown fences protected and nested examples with
their original parent.

In `task_block_layout.rs` introduce `Zone::SaseBlock` and an insertion kind. Keep the
order Cancel Log, managed links with Depends-On first, SASE block, requirements,
authored children, drawers, remaining logs. Update `TaskBlock::read`, `zone_of`,
`slot_line`, sort keys, desired order and violation reporting. Fix the first-req
fallback that now inserts immediately after managed links. Distinguish exact fence
extent from a child's generic through-next-sibling extent. Preserve unclassified text
and separators around it. Audit exhaustive consumers including recurrence, split and
merge so they build and never mistake the block for authored prose or copy it onto an
unrelated task. Keep the Gmail wire pinned and Notes drawer birth unchanged.

Change `docs/task-anatomy.md` with `tests/fixtures/task_anatomy/vectors.json`, its
case-count assertion and README. Append stable case IDs. Extend
`tests/fixtures/task_reqs/{layout,writes}.json` and their Rust harnesses as needed.
Cover every neighboring zone, first and subsequent req insertion, multiple owners,
bullet/bare equivalence, an invalid candidate and inert depth-two examples. Keep the
fixtures usable by the later plugin twin.

## zone-writers

Implement a shared range-based writer in `task_block_layout/` using the real slot and
existing line-edit helpers. Set, replace and clear exactly the owned block. Use the
task's child indentation (default one tab), no list marker, lowercase `sase`, and a
backtick run of at least three, longer than every such payload run. Indent every line
structurally and preserve its logical bytes, including blank lines. Round-trip the
shared example, embedded fences, tabs, trailing spaces and missing final newline. Omit
empty blocks. A clear of an absent block is a no-op. A conflicting or malformed
structure must not cause data loss or a guessed rewrite.

Apply the writer in `tidy.rs`, `writers.rs` and `task_tidy/`, including
`canonicalize_new_task_block`. Normalize valid bullet and mixed-case spellings even if
zone order was already correct. Pure transfers preserve raw bytes. Prove tidy twice
gives the same bytes, previews match actual changes, and first-req scoop only moves real
loose notes, including on `^prj`. Keep requirement subtrees, unclassified continuations,
drawers, managed links, logs, and line endings intact. Pin these outcomes in layout and
writer vectors and update `docs/task-requirements.md`.

## transfers

Use the shared physical ranges in `task_move/transplant.rs` and its fragment repair
paths. Remove competing prefix heuristics where they disagree. Treat the owned fence as
opaque during indentation conversion, ID scans, link qualification and relocation. In
`collect_done/transform.rs`, archive planning and link repair, keep the block with its
task byte for byte. Verify byte equality across move, archive and restore with link-like
payloads, apparent open subtasks, and mixed indentation. Rebase only unavoidable outer
container indentation on a change of nesting. Never reinterpret content or replace
payload line endings.

In `task_split/{plan,carry}.rs` exclude the entire range from candidate listing,
selection and carry. Splitting an adjacent note or requirement leaves the recipe on the
original task, never on the new one. Test ID and line targeting, misleading payload
bullets and nested owners. Cover signed exact moves and preview refusal without loss.
Update `docs/task-move.md`, `docs/task-archive.md` and `docs/task-split.md` where
transfer semantics are described.

## merge

Handle recipes before `task_merge/payload.rs::source_payload` copies authored fragments.
Resolve all contributing sources and the destination in the same staged snapshot before
retirement. For task destinations keep the target's recipe, adopt a source recipe into
the canonical slot if absent, and coalesce byte-identical payloads. Two distinct
payloads, including whitespace-only differences between nonempty recipes, or invalid
ownership refuse the entire merge before any edits. Preserve the original source history
on the canceled tombstone. For drawer and section destinations leave the recipe on the
source and out of copied prose. Do not change how closed sources participate. Never
count a recipe as a moved note, move it into a req or copy a request tag to arm a
target.

Cover same-note, cross-note and multi-source merges, duplicate and conflicting recipes,
nested examples, retained links, signed adoption refusal and unchanged files on failure.
Test both `bob task merge` and capture's shared merge paths, including a destination
created by the draft. Document outcomes in `docs/task-merge.md`.

## capture-syntax

In `capture_language/` implement one intent with source ranges for no edit, set and
clear. Share it between draft, item and editor parsing. In `directive.rs` recognize
exact unescaped `%sase:` and standalone `%sase!` before the `%s` prefix and
duplicate-family checks. Respect protected Markdown and existing token boundaries. A set
consumes the remainder of that physical line verbatim after at most one separating
space. An optional `%o:agent` goes before it. Everything after the delimiter is payload,
including another marker-looking word.

In `draft.rs` process child fences in both `split_capture_draft` and
`split_capture_draft_no_lists` before stripping `@@`, splitting on blanks, detecting
lists, tokenizing or normalizing whitespace. A standalone child fence following the item
header belongs to that item, including the unindented multiline capture example below.
Use the shared delimiter rules. Preserve original byte offsets across items and CRLF.
Never send payload lines to route, task tag, URL, Gmail, clipboard, relation,
requirement, session or template processing.

````text
@work Fix preview %o:agent
```sase
+demo %m:@xlarge #plan

@@literal
---
Check {{ bead_id }} and %c
```
````

Share the same bounded span with `editor_model.rs` and `editor_parse.rs`. Reject a tail
plus child fence, two child fences and conflicting set/clear operations as
`duplicate_sase_block`. Empty pending input and open fences support editor feedback.
Require explicit clear to delete an existing recipe. Reject incomplete submissions,
misplaced clear and unsupported item shapes before they can fall through to another
action. Keep the new public syntax gated until grammar 52 is ready. Test Unicode
preceding and inside payloads, literal `@research:…`, `+project`, `%m:@xlarge`, `#plan`,
`%o:agent`, `{{ bead_id }}`, `$(...)`, trailing spaces, escaped tokens, empty lines,
following real items, and unchanged `%s` / `%s3`.

## capture-edits

Exercise this phase through the planner and its tests. Activate the public writer with
the grammar bump in the next phase. Route eligible new tasks through `capture/plan.rs`
block assembly and `canonicalize_new_task_block`. Insert the recipe once in Zone 3
regardless of requirements, notes or links. Without a real tag the result is an inert
draft. Use the parsed shape at `resolve_sub_bullet_kind` and the existing task-tag
branch to distinguish explicit edits from ordinary links early, before Ensure Next,
dependency dropping, lane changes or daily-note planning.

| Input                                              | Effect                                              |
| -------------------------------------------------- | --------------------------------------------------- |
| `@work Fix preview %sase: #plan`                   | Create a draft with one recipe                      |
| `@work Fix preview %o:agent %sase: #plan`          | Also arm the task                                   |
| `@work+preview %sase: +demo %m:@xlarge #plan`      | Insert or replace only the recipe                   |
| `@work+preview %o:agent` followed by a child fence | Set and arm in one transaction                      |
| `@work+preview %sase!`                             | Remove only the recipe, preserving any existing tag |
| `@work+preview`                                    | Retain Ensure Next                                  |
| `@work+preview %o:agent`                           | Retain the grammar 51 tag edit                      |

For an edit require one explicit, unique, open `@route+id` target, a single set or clear
and at most one optional `%o:agent`. A child fence alone also sets the recipe. Reject
ambiguous, missing, duplicate, closed or non-task targets, colon links, other tags and
mixed operations such as prose, drawers, retypes or toggles. Preserve legacy tags
outside this new shape and keep `tag_conflict` instead of swapping groups. Factor out
the common lookup and guarded `task_line_tags` logic of `plan_existing_task_tag_item`.
Apply both parts in `CaptureBatchPlanner` against `read_existing`, resolving current
offsets after edits. Preserve the lane, status, dates, prerequisites, links, ledger,
unrelated children and file ending. Never overwrite an invalid existing block by
guessing.

Extend `capture/{batch,output,task_blocks,block_diff}.rs` as needed. On resolved
`@route+id` dry runs, including bare lookup before editing, expose the pre-edit
`existing_sase_block` using the same state object as requests and `inferred_route` using
Bob's resolved note route. Keep project eligibility in the bridge. Support preload when
the tail is still empty without treating it as a deletion. Include accurate before/after
block rows for additions, replacements, removals and no-ops in single and multi-item
previews. Use the original staged snapshot for the before side. Preserve existing file
revision checks, final guard, all-or-nothing commit and rollback on a stale read or
later refusal. Test real preview versus committed bytes with unrelated same-file edits,
missing final newline, blocked tasks, a stale file injected at preflight, and a signed
agent both with and without the trigger. Assert no ledger writes or incidental
dependency changes.

## grammar

Activate the tested parser and writer together. Publish `SpanKind::SaseBlockPayload` as
`sase_block_payload` through both parse result paths in `capture_parse.rs`. Use original
zero-based half-open UTF-8 byte offsets over the raw tail or body only. Make the
structural prefix or per-line mapping available for indented bodies so clients need no
second parser. Test partial drafts and byte slicing around emoji and CRLF. Protect these
spans from ordinary completion, rewrite, auto-apply, post-parse span enrichment and
route lookups. Keep plain capture fast. Bump `capture_language/mod.rs::GRAMMAR_REVISION`
from 51 to 52 for parse and completion together. Keep their `schema_version: 1` and the
unversioned capture envelope. Update revision assertions, help (`capture/cli.rs`,
`capture_parse.rs`, `capture_complete/cli.rs`), golden CLI output and current examples
while retaining the historical revision notes. Mark the capture grammar break with `!`.

Document syntax and compatibility in `docs/capture.md` and
`docs/reference/{capture-syntax,json-capture,json-outputs,compatibility}.md`. Follow
`cli_rules.md` and `docs.md`. Use `just docs-gen` for generated material, inspect the
diff for unrelated mounted inventory changes and run `just docs-check`. Add integration
coverage under `tests/cli/capture/` and stable example JSON for the Mac client. End to
end, create a draft, look it up, replace and arm it, read v2, reject a stale claim after
a one-space edit, bind a fresh claim, confirm byte preservation and disappearance from
the scan, then clear explicitly. Use the existing synthetic dispatch test setup. Include
an invalid example with a refusal row and a real sibling still visible.

## records

The legend settled `fence_syntax = bare` and `bob_cli_decision_records = yes`. The
original task at `^sase-macro-code-blocks` also explicitly asks for the glossary. This
phase coordinates and verifies a focused Bob CLI publication. The memory decisions
belong in the project that owns the notes. In the dev project `sase plan validate`
rejects both foreign webs. A proposal submitted under dev would leave the approval gate
unable to resolve the notes.

1. Check for already landed publication via audited Bob CLI memory reads and source
   history. If outstanding, use `/sase_run` to request a single `+bob-cli` planning run
   via LaunchApproval with a required `resume_requester` checkpoint to verify
   publication. Preflight the prompt with `sase macro expand`, protecting literal
   examples. Include the actual landed commits, the evidence below, legend decisions, no
   bead creation, no ancestor closure and the requirement for a bounded tale via
   `/sase_plan` and `/sase_memory_write` in Bob CLI. Do not start an independent run for
   any feature code. Observe the staged handoff rules. On resumption check the dispatch
   result, track the accepted work through completion via SASE and use `/sase_monitor`
   for a long wait. Verify the publication itself before closing.
2. Require scoped memory decisions for only the following deliverables in Bob CLI.
   Respect the validator's quote and scope checks. When the installed validator
   considers different strands of one web overlapping, group the two inseparable
   corrections under a single decision listing only the four named strands. Supply the
   original wording as evidence. If it cannot be verified from the human prompt chain,
   obtain explicit approval for the glossary through the Bob CLI plan review. Never
   substitute an unrelated selector or broaden to a web.
3. Verify the resulting Bob CLI commit. Check that the approved Bob CLI worker
   regenerated the agent instructions, memory README and generated docs, and that
   `just docs-check` passed against those exact changes. Read the roster, old records
   and new strands through `/sase_memory_read` in the updated checkout. Report the
   publication SHA and outcome. Respect any human refusal. Recover from technical
   failures before handing off. For an unresolved blocker or unreviewed omission record
   the remaining scope as `PROPOSED FOLLOW-UP:` on the assigned phase and report it to
   land. Never claim publication from a pending or rejected launch.

The Bob CLI plan needs the following evidence and acceptance criteria.

- **Glossary.** The original wording is “As a part of this change, we should add an
  excellent new "sase block" glossary memory strand to the bob-cli project.”
  `glossary:sase-block` should match the house style of `glossary:copy-chip` and
  `glossary:command-chip` and the report's section 7 draft. Verify the title SASE Block,
  the aliases sase block, sase fence and sase code block, ownership, arming, inert
  deeper examples, opaque text, exact revisions, signed protection, claim preservation,
  both capture forms and clear. Check links and avoid describing future clients as
  already shipped.
- **Anatomy.** The claim “Direct children sit in six zones” in
  `decisions:task-block-anatomy` becomes stale. Verify
  `decisions:task-owned-sase-blocks` covers seven zones, the new direct fenced role,
  glyph, bare syntax and transfer behavior. Preserve the note dot and homes.
- **Capture.** `decisions:capture-tags-existing-tasks` says “Task text, children,
  drawers, toggles, retypes, relationships, and other operations cannot share the item.”
  Verify `decisions:capture-edits-sase-blocks` describes only the approved marker-only
  edit exception and optional atomic arming. Keep tag-only behavior, group checks and
  bare Ensure Next.
- **Supersession.** Each older strand retains its accepted body with just
  `metadata.status` set to `superseded-in-part`, `superseded_by` pointing at the
  successor and a short `[[...]]` back-link specifying what changed. Each successor
  links to its predecessor and cites the design, tests and commits for its scope,
  rationale, alternatives, cost and reopening criteria.

## Governing records

For SASE handoffs and generated memory, apply `decisions:single-turn-agents`,
`decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`,
`decisions:global-install-is-human-only`, `decisions:memory-webs` and
`decisions:memory-links-are-authored`. The following are Bob CLI decisions.

- Task classification and order follow `decisions:task-block-anatomy`,
  `decisions:task-reqs-are-met-with-their-task`, `decisions:drawers-keep-their-names`
  and `decisions:task-deps-are-depends-on-links`, with the approved Zone 3 change.
- Preserve `decisions:capture-sigils-say-where-what-how`,
  `decisions:capture-task-directives-are-line-owned`,
  `decisions:capture-clip-is-line-owned`,
  `decisions:capture-bullets-mirror-the-task-block` and
  `decisions:existing-task-links-carry-notes` outside the literal spans.
- `decisions:capture-percent-o-tags-tasks`, `decisions:task-tags-expand-unique-matches`,
  `decisions:capture-tags-existing-tasks` and `decisions:task-card-tags-toggle-catalog`
  govern the shared tag editor and conflict policy. `decisions:task-lanes-are-sticky`
  and `decisions:capture-link-drops-blocking-deps` apply to actual link gestures.
- `decisions:mac-capture-is-a-thin-client`,
  `decisions:capture-keystrokes-have-latency-budgets` and
  `decisions:q-and-ctrl-bracket-mirror-esc` leave grammar in Bob and UI behavior with
  its clients.
- Under `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:release-bumps-merge-back` use Conventional Commit breaking markers. Leave
  `Cargo.toml` versions, `CHANGELOG.md`, release timing and tags to the train.

## Verification and handoff

1. Run affected Rust unit and CLI integration filters in each phase. Record commands,
   outcomes, fixtures and commit IDs. Add a many-task scaling check for fence scans and
   exercise warm cache invalidation. On the integrated Bob CLI checkout run `just check`
   (format, workspace Clippy and all tests), `just docs-check` and `git diff --check`.
   Use `/sase_monitor` for long runs. Verify the generated files are reproducible,
   release files untouched and no SASE dependency added.
2. Measure the capture parse, completion, rewrite and settled dry-run paths per
   `docs/develop/capture-performance.md`. Keep non-recipe cost to a cheap draft check
   and shared per-file analysis. No new vault-wide work, per-task note rescans, cache
   purges or per-keystroke subprocesses. Compare release binaries from the pre-epic base
   and candidate against the same inputs with
   `scripts/dev/bench_capture --json -b BASE -b CANDIDATE --runs 30`. Include plain,
   routed, link and first-parse-after-commit lanes. Separately time a raw tail, a
   multiline recipe and existing-task preload on the candidate. Record both revisions,
   host, samples, payload sizes, before/after p95 and relative change. Use the reference
   Mac for acceptance and local results as floors. Follow the tailnet memory before
   remote work and use scratch builds without installation. Preserve 50 ms menu, 25 ms
   post-commit parse and 150 ms settled preview budgets. Address new misses or
   regressions over 20% before landing. The Mac phase owns UI measurements. If the Mac
   is offline, record the missing measurement and arrange the reference run with that
   phase. Report only verified numbers.
3. Reproduce suspected pre-existing failures on the unchanged base. Record an identical
   base failure with evidence and any existing task ID via
   `sase bead note <assigned-id> 'PROPOSED FOLLOW-UP: …'`. Do not create beads. Check
   `sase bead epic-symbols <assigned-id>` and resolve or re-key any leftovers before
   closing only the assigned phase with verified results.
4. Child land verifies all prerequisites in the landed Bob CLI tree and reports the v2
   samples, diagnostic codes, hash rules, vector paths, grammar 52 examples, test and
   latency results to the legend. Check `sase bead epic-symbols dev-z.2` again before
   settling `dev-z.2` through the child land workflow. Leave `dev-z` and all ancestor
   plan beads for their own land agents. The next bridge phase consumes this evidence
   before desktop rollout or migration.
