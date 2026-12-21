---
tier: epic
title: Host-resolved links for agent evidence in Bob notes (v1)
goal:
  Every SASE reference or commit in an agent note's Evidence list that the dispatch host
  can verify becomes a plain Markdown link stored in the note's bytes, so it is
  clickable in Live Preview and Reading view, with plugins off, and on every synced
  machine. Every other item keeps the agent's exact text and gets an honest status. A
  relink command backfills and repairs old notes.
phases:
  - id: resolve-cli
    title: Read-only `sase artifact resolve` batch command (sase)
    depends_on: []
    size: medium
    description:
      "resolve-cli: add `sase artifact resolve -p <project> -j -- <item>...`, which
      turns evidence strings into verified, commit-pinned GitHub URLs with a per-item
      status (linked, linked_other, unverified, missing, local_only, text), checking a
      fetched remote. It never creates clones and never reads artifact bodies."
  - id: note-links
    title: Renderer-owned evidence links in agent notes (bob-cli)
    depends_on: []
    size: medium
    description:
      "note-links: `--evidence-json` items may be {text, link} objects. bob checks the
      URL against a policy and appends one renderer-owned suffix after the inert text.
      The parser strips the suffix, `show -f json` adds evidence_links[], every writer
      keeps the links, and a new links-only `bob agents relink` verb rewrites them."
  - id: harvest-links
    title: Enrich evidence at harvest and record time (sase-bob)
    depends_on:
      - resolve-cli
      - note-links
    size: medium
    description:
      "harvest-links: before every evidence write (dispatch harvest, the #bob macro
      post-step, sase bob bind/refresh, and harvest's bind refresh), call `sase artifact
      resolve` with the run's project key and send {text, link} objects. Fail open to
      today's plain strings on any error, timeout, old sase, or old bob."
  - id: relink
    title: sase bob evidence relink for backfill and repair (sase-bob)
    depends_on:
      - harvest-links
    size: small
    description:
      "relink: add `sase bob evidence relink (-a STEM | -A) [-n] [-j]`. It re-resolves
      stored evidence through the harvest-links helper and rewrites only link suffixes,
      through `bob agents relink` with expect guards. It is idempotent, and --dry-run
      shows the diff."
  - id: rollout
    title: Install gate, research links, and Bryan's check list (dev + docs)
    depends_on:
      - relink
    size: small
    description:
      "rollout: propose the human-only sase and sase-bob reinstalls through /sase_gate,
      and add the public research links that public_research_links.md requires (index
      row plus contextual links in the bob-cli and sase-bob docs). Hand Bryan the
      backfill and Obsidian check commands."
decisions:
  pinned_links:
    ask:
      Pin each verified document link to the commit where it was verified, instead of
      blob/HEAD?
    default: true
    why:
      Reports move right after they are cited (F8), so HEAD links die; a pin keeps
      working (R5).
    answer: true
  cross_project:
    ask:
      Link a ref absent from the run's project when it is a unique hit in one other
      hosted project?
    default: true
    why:
      3 of 7 sampled refs live in another project (F3); requiring a unique hosted hit
      prevents guessing.
    answer: true
  suffix_form:
    ask: How should a resolved evidence item render in the note?
    choices:
      suffix: Agent text first, then one renderer-owned link suffix; free text works too
      label: The ref span itself becomes the link; only whole-ref items can link
    default: suffix
    why:
      One rule covers refs and free text, a Vim yank never navigates, and the label
      stays honest.
    answer: suffix
  backfill:
    ask:
      Give Bryan a one-time dry-run-first relink backfill of existing agent notes in
      rollout?
    default: true
    why:
      Only 7 notes carry evidence and relink is idempotent; Bryan runs the live write
      himself.
    answer: true
  link_hosts:
    ask:
      Restrict stored evidence links to github.com by default, extensible through bob
      config?
    default: true
    why:
      Every hosted SASE store is on GitHub; a resolver bug then yields text, not an
      arbitrary link.
    answer: true
proposed_by: bbugyi200.athena.research.dev-1c.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 13:45:03
status: wip
---

- **PROMPT:**
  [prompts/202612/agent_evidence_links.md](https://github.com/bbugyi200/dev--agents/blob/main/prompts/202612/agent_evidence_links.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                              | Why                                                                                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/agent_evidence_link_resolution/agent_evidence_link_resolution.md][1] | Lead research report whose recommended solution (resolve at harvest, store links in note bytes), requirement adjustments R1-R7, and phase-1 MVP this epic implements. |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/agent_evidence_link_resolution/agent_evidence_link_resolution.md

<!-- sase:links:end -->

# Host-resolved links for agent evidence in Bob notes (v1)

## Context

This epic implements the lead research report
`research:202612/agent_evidence_link_resolution/agent_evidence_link_resolution.md`. The
Bob task (`dev.md#^bob-sase-evidence-links`) asked for "bob-sase plugin support for
auto-rendering links to sidecar repos". The report's verdict is **build it, but
re-scoped**: do not build it as a bob-sase render-time feature.

Today 5 of the 19 evidence items in the vault are clickable, and none of them is a SASE
reference. Turning `research:202612/x.md` into a URL needs three things: the run's
project, that project's sidecar remotes, and SASE's reference grammar. The dispatch host
has all three when it harvests a return. The reading laptop registers only 2 of the 4
projects that own agent notes.

So the pipeline is:

1. **SASE resolves.** A new read-only batch command checks each item against a freshly
   fetched remote.
2. **sase-bob enriches at harvest.** It sends each resolved link and status to bob, and
   fails open to today's text.
3. **bob-cli stores and renders.** A policy-checked, renderer-owned Markdown link
   follows the agent's unchanged inert text.

No Obsidian plugin changes in v1.

The report's requirement adjustments are the baseline, and this plan does not relitigate
them:

- **R1.** Re-home the feature: sase, sase-bob and bob-cli own v1. bob-plugins and
  bob-sase get only later extras.
- **R2.** Cover every item with a hosted page, not only sidecar documents.
- **R3.** Links live in the note's bytes.
- **R4.** Link only verified targets, resolved in the run's own project key.
- **R5.** Pin verified links to the commit where they were verified.
- **R6.** Every item gets a status, and the status never changes run state.
- **R7.** Agent submission stays unrestricted. This epic adds no refusals and no new
  format.

The planner's own `sase artifact read` of the report's `research:` label returned
`missing`, because this workspace's research clone has not caught up yet. The snapshot
read succeeded. That is report finding F2 (stale clones give false negatives) happening
live, and it is why `missing` may only come from a freshly fetched remote.

### What Bryan sees after this epic

```markdown
**Evidence (4)**

- research:202612/comparison.md ·
  [open ↗](https://github.com/example-org/demo--research/blob/9c1f…/202612/comparison.md)
- demo plan:202612/follow_ups.md (follow-ups) ·
  [open in demo ↗](https://github.com/example-org/demo--plans/blob/41ab…/202612/follow_ups.md)
- file:explicit:0123456789abcdef01234567
- plan:202612/typo.md · `not found`
```

Every item is clickable or plainly labelled, in every view and on every machine. The
agent's text stays first and can still be copied, so the canonical ref can still be
grepped and re-resolved.

## Where the code contradicts the report (follow the code)

These were verified at sase `ab5dfd57`, sase-bob `e9a7716` and bob-cli `ba5652bd`.

| Report claim                                                                | Code reality                                                                                                                                                                                                                                                                                                                                                                                                      | Plan consequence                                                                                                                                                                             |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pin by "giving `HostedArtifactLinks` an explicit revision"                  | `HostedArtifactLinks` has no revision parameter. `research:` refs build a literal `blob/HEAD/<path>` from the store's **recorded** remote (`hosted_artifact_links.py:33,104-116`). `plan:` refs go through `HostedLinkResolver.plan_url`, which uses the local plans clone's checked-out branch (`hosted_links.py:150-164,407-415`). `github_blob_url(..., branch=<sha>)` (`_git_remote.py:63-88`) accepts a SHA. | `resolve-cli` adds a small revision-aware document URL helper on top of `github_blob_url` and the recorded remote. `artifact_url` stays unchanged for Links tables.                          |
| Bare commits are looked up through the inventory `stitch:<repo>@<sha>` uses | A bare `stitch:<sha>` resolves **only** against the primary repo (`builtin_entry_stitch.py:108-119`). No code searches linked repos for a bare SHA. `collect_repo_inventory(project=…)` (`repo_inventory.py:143`) does list them.                                                                                                                                                                                 | The search across linked repos for a bare SHA is new code in `resolve-cli`.                                                                                                                  |
| "One bounded `git fetch` per needed sidecar per batch"                      | No read-only bounded fetch helper exists for sidecars. `run_git(…, network=True)` → `run_sdd_network_git` takes a `deadline` (`agents_sync/git.py:66`, `sdd/_git_network.py:44`). The auto-sync helpers fast-forward the clone, so they are not read-only.                                                                                                                                                        | Fetch through `run_git`, updating only remote-tracking refs. First check the existing remote-tracking tip, and fetch only on a local miss, so the common case costs no network.              |
| Renderer suffix `· not found`                                               | Agent text escapes `[`, `]`, `` ` `` and `<`, but not `·` or plain words (`inert.rs:358-375`). An agent can type `foo · not found`, and a parser that strips that suffix would eat it.                                                                                                                                                                                                                            | The missing marker is a code span, `` · `not found` ``. Agent backticks are always escaped, so an unescaped code span can only come from bob, like the bracketed links (F5 holds for those). |
| `evidence_links[]` carries `{index, url, label, status, kind, project}`     | The bytes hold only the suffix label and URL. Kind cannot be recovered from the note.                                                                                                                                                                                                                                                                                                                             | `evidence_links[]` carries `{index, status, url, label, project}`, all derived from the bytes. Relink re-derives the kind.                                                                   |
| Writers just render items                                                   | Every agent-note writer rebuilds the region through `splice` → `region_lines`: update, retarget, drop, redo, set_next and accept (`note.rs:795,882,1123,1186,1261,1284`).                                                                                                                                                                                                                                         | `Evidence::Items` must carry link data, or accept and redo would silently drop the links. A test is needed for each writer.                                                                  |
| bob accepts the new objects                                                 | Today `parse_evidence_json` refuses any non-string item with `evidence_invalid` (`cli.rs:1182-1229`).                                                                                                                                                                                                                                                                                                             | Version skew is real. sase-bob retries with plain strings on `evidence_invalid`.                                                                                                             |
| Manual binds use "a unique catalog match" for the project                   | No stem-to-project catalog exists. Project keys come from the ledger request (`Request.destination.key`), from `resolve_launch` (`$SASE_AGENT_PROJECT_FILE` / `agent_meta.json`), from `SaseAgent.project` (`sase agent list -j`), and from `read_agent_meta(...)["project_file"]` for bind refresh.                                                                                                              | `harvest-links` names the key source for each call site. The note's display-name project is never a key.                                                                                     |
| Harvest enrichment is cheap                                                 | Harvest holds the ledger writer lock while it writes notes (`harvest.py`). `_write_note` catches `TypeError` and retries **without** return fields (`harvest.py:2291-2297`).                                                                                                                                                                                                                                      | Resolve **before** calling `dispatch_update`, never inside it, and cap the total resolver time per harvest pass.                                                                             |
| `project` in the resolver output                                            | `decisions:project-labels-never-keys`: human-facing text uses `PROJECT_NAME` through the display snapshot, and keys appear only in JSON identity fields.                                                                                                                                                                                                                                                          | The resolver emits `project` (the key) **and** `project_label`. bob renders `open in <project_label>`.                                                                                       |

The report's other load-bearing claims hold. `render_references` renders
`[escaped ref](url)` with a plain-text fallback (`rendering_identity.py:108-126`). The
URL builder drops everything after `#`. Refs are parsed in Rust (`parse_artifact_ref`,
`scan_artifact_refs`). `file:`, `patch:`, goal, chat and bug refs have no hosted page.
`ResearchReportRecord` carries `artifact_id`, `ref` and `label`. The two
`--evidence-json` call sites are `BobClient.update` (L501) and
`BobClient.dispatch_update` (L590).

## Disposition of the report's open questions

| #   | Question                                       | Disposition                                                                                                                                                                               |
| --- | ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Pinned or `HEAD` links                         | Decision `pinned_links` (default: pinned when verified, `current` when not).                                                                                                              |
| 2   | Suffix or label link                           | Decision `suffix_form` (default: suffix).                                                                                                                                                 |
| 3   | Should only-missing evidence downgrade Review? | Settled: no. Report R6 already says a status annotates and never changes run state, and this plan does not relitigate requirement adjustments.                                            |
| 4   | Allowed link hosts                             | Decision `link_hosts` (default: `github.com`, configurable).                                                                                                                              |
| 5   | Agent Card lists evidence in v1                | Settled as in the report: the phase-2 epic does it, with the amended trust rule. A yes would add a bob-plugins phase, and the report's phasing is explicit, so it is not a decision here. |
| 6   | Backfill existing notes                        | Decision `backfill` (default: yes, dry run first).                                                                                                                                        |
| 7   | Cross-project fallback                         | Decision `cross_project` (default: on, unique hosted hit only).                                                                                                                           |
| 8   | Linkify the reviewer's own refs                | Out of scope, as the report says. It is a follow-up bob-sase `documentLink` task (see Follow-ups).                                                                                        |
| 9   | Publication follow-up                          | Not optional: `public_research_links.md` requires it once the feature ships, so it is a step in `rollout`.                                                                                |

## Shared contracts (the phases depend on these)

### `sase artifact resolve` JSON (schema_version 1)

```json
{
  "schema_version": 1,
  "project": "gh_example__demo",
  "project_label": "demo",
  "items": [
    {
      "index": 0,
      "input": "research:202612/comparison.md",
      "span": [0, 29],
      "ref": "research:202612/comparison.md",
      "kind": "research",
      "target": "document",
      "project": "gh_example__demo",
      "project_label": "demo",
      "url": "https://github.com/example/demo--research/blob/<40-hex>/202612/comparison.md",
      "pinned": true,
      "revision": "<40-hex>",
      "status": "linked",
      "reason": null
    }
  ]
}
```

- `target` is `document`, `commit` or `none`. `span` is code-point offsets into `input`,
  or `null`.
- `url`, `revision`, `ref`, `kind` and `project*` are `null` when they do not apply.

**Statuses:**

| Status         | Meaning                                                                                                                                                                                                                                                            | `url`             |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- |
| `linked`       | Verified in the run's project at a remote-tracking tip, pinned to that commit. Commits count as verified when a remote-tracking ref contains them.                                                                                                                 | pinned            |
| `linked_other` | The unique hit in exactly one other enabled project with a hosted remote.                                                                                                                                                                                          | pinned            |
| `unverified`   | Recognized, but the remote could not be checked (fetch failed or timed out, or no local clone). For a document, `url` is today's `artifact_url` (HEAD or branch) and `pinned` is false. For a commit, the commit is present locally but on no remote-tracking ref. | current or commit |
| `missing`      | Parsed, but absent everywhere at a **freshly fetched** tip, or ambiguous across projects or repos. `reason` is `absent` or `ambiguous`.                                                                                                                            | `null`            |
| `local_only`   | A valid ref with no hosted page (`file:`, `patch:`, goal, chat, bug).                                                                                                                                                                                              | `null`            |
| `text`         | Not recognized, an https URL kept as written, or a short hex word found nowhere.                                                                                                                                                                                   | `null`            |

### bob `--evidence-json` item and rendered suffix

Each item is a string, as today, or this object:

```json
{
  "text": "<agent text>",
  "link": { "url": "…", "status": "linked", "target": "document", "project": "demo" }
}
```

bob ignores unknown fields, so sase-bob may pass resolver fields through. The renderer
alone chooses the label text. Callers never choose it.

| `status` (+ `target`)                   | Suffix appended after the inert text |
| --------------------------------------- | ------------------------------------ |
| `linked`                                | ` · [open ↗](<url>)`                 |
| `linked_other`                          | ` · [open in <project> ↗](<url>)`    |
| `unverified` + `document`               | ` · [current ↗](<url>)`              |
| `unverified` + `commit`                 | ` · [unverified ↗](<url>)`           |
| `missing`                               | `` · `not found` ``                  |
| anything else, or a failed policy check | no suffix (text only)                |

`bob agents show -f json` keeps `evidence_items` byte-identical to today's stored
strings and adds `evidence_links[] = {index, status, url, label, project}` for items
that have a suffix. `schema_version` stays 1, because the change is additive
(`docs/agents.md`).

## Cross-cutting rules for every phase

- **Open the target repo first.** Use `/sase_repo` (`sase repo open sase`,
  `sase repo open bob-cli`, `sase repo open sase-bob`), work only under the printed
  path, and read that repo's `AGENTS.md` (or, in sase-bob, the README ownership rules)
  before editing.
- **Never write Bryan's live vault from tests or phase work.**
  - Use fixture vaults (`BOB_DIR` pointed at a temp dir) and the repos' fakes
    (`FakeVault`, `fake_bob`, `fake_sase`).
  - All vault bytes are written by bob. sase-bob only calls bob verbs.
- **Agent text stays inert.** Never decode escaped agent text into markup. Never build a
  URL in a plugin or in JavaScript. Only a host-resolved URL that passes bob's policy
  becomes a link.
- **Fail open, never block.** No phase may make a return, harvest, bind or update fail
  because of a link. Run state never changes because of a link status (R6).
- **No agent restrictions** (R7). Return prompts, `sase bead return` and the
  `bob-return` parser are untouched in v1.
- **Global installs are human-only** (`decisions:global-install-is-human-only` in sase).
  Propose reinstalls only through `/sase_gate`.
- **Checks.**
  - sase and sase-bob: `sase tool run check`. Never run `check-full` (sase
    `decisions:check-full-is-explicit`).
  - bob-cli: `just check` and `just docs-check`.
- **Commits and contracts.**
  - Conventional Commits. Every change here is additive, so no `!`.
  - In bob-cli, never edit the `Cargo.toml` version or `CHANGELOG.md`
    (`decisions:bob-cli-releases-ride-a-daily-train`).
- **Memory carve-out.**
  - The report proposes a bob-cli decision record: _evidence links are host-resolved,
    and agents never choose link targets_. The original request did not ask for memory
    changes, so it is **out of scope**, and no phase edits any `sase/memory/` file in
    any repo.
  - This plan cannot carry a memory decision for the record, because bob-cli's
    `decisions` web does not resolve from the dev project. The epic
    `bob_sase_agent_identity` handled the same limit the same way.
  - `note-links` records a `PROPOSED FOLLOW-UP:` naming the record,
    `decisions:evidence-links-are-host-resolved`, on its phase bead. Any other phase
    whose repo conventions would call for a memory change does the same.

## Phase `resolve-cli`: read-only `sase artifact resolve` (sase)

**Repo:** sase. **New files:** `src/sase/artifact_cli/resolve.py` (the CLI) and a
resolution module next to the hosted-link code, for example
`src/sase/sdd/evidence_resolution.py`. Keep both under the `toobig` thresholds.

**CLI.**
`sase artifact resolve -p/--project <name|alias|key> [-t/--timeout SECONDS] [-j/--json] -- <item>...`.

- `-p` resolves like `reclaim`'s `--project`: display name, alias or key, through
  `load_project_ref_display_snapshot().project_key_for_ref`.
- `-t` is a whole-batch deadline. Default 8 s, which is below sase-bob's 10 s subprocess
  timeout.
- Text output is one colored line per item: status, ref, URL.
- Exit 0 whenever per-item results were produced. A non-zero exit means only a usage
  error or an unknown project.
- Register it in `parser_artifact.py` and in **both** the dispatch dict and the usage
  string in `artifact_handler.py`.
- Follow `cli_rules.md`: alphabetical subcommands and options, a short alias for every
  long option, and excellent `-h`.
- Regenerate `docs/reference/cli/artifact.md` (`just fix`) and the completion snapshot
  (`just sync-completion-spec`).

**Recognition, per item, first match wins:**

1. An https URL is `text` (it already autolinks).
2. The first artifact-ref span from the Rust-backed `scan_artifact_refs` /
   `parse_artifact_ref`. Invalid fragments are rejected before any URL is built.
   - If the token right before the span exactly matches an enabled project's display
     name or alias (`project_key_for_ref`, unambiguous only), that project is the
     **first** project searched instead of `-p`.
3. A whole-word bare commit of 7–40 lowercase hex characters.
4. Anything else is `text`.

Parsing stays in the Rust core. Composing URLs and git checks stays in Python next to
`HostedLinkResolver` (`decisions:rust-core-required` is met by reusing the binding). If
the worker concludes the rule must be shared with a non-Python frontend, it records a
`PROPOSED FOLLOW-UP:` and does not port it.

**Documents** (`research:`, `plan:`, any sidecar document kind):

1. Get the project's store with
   `resolve_sdd_store(Path(record.workspace_dir), PRIMARY_WORKSPACE_NUM)`, the same
   pattern as `resolve_machine_artifact_link_store`. Take the kind's **recorded** remote
   URL and its primary sidecar clone. Never create a clone. No clone means `unverified`.
2. Check the path at the clone's existing remote-tracking default branch, using
   `git rev-parse` plus `git cat-file -e <sha>:<path>`.
3. On a miss, run one bounded `git fetch --no-tags origin <branch>` per clone per batch
   through `run_git(…, network=True)` with the batch deadline, then re-check. Fetch
   updates only remote-tracking refs. Never pull, merge, fast-forward or check out.
4. Found means `linked`, with `url = github_blob_url(remote, branch=<tip-sha>, path)`
   and `pinned=true`.
5. Fetch failed or timed out means `unverified`, with today's
   `HostedLinkResolver.artifact_url` URL.
6. Absent after a fresh fetch runs the cross-project fallback (decision
   `cross_project`):
   - Search every other enabled project whose store has a **hosted** remote for that
     kind, with the same local-then-fetch check.
   - Exactly one hit means `linked_other`.
   - Zero hits means `missing`/`absent`. Two or more means `missing`/`ambiguous`.
   - Stores without a hosted remote (for example a home-level plan store) never count.
   - With `cross_project=false`, skip the fallback.
7. With `pinned_links=false`, `linked` items use the `artifact_url` branch URL with
   `pinned=false`. Verification is unchanged.

**Commits** (bare hex, `stitch:<sha>`, `stitch:<repo>@<sha>`):

1. Look the commit up in the project's primary and linked repo clones from
   `collect_repo_inventory(project=…)` (`git cat-file -e <sha>^{commit}`). An explicit
   `<repo>` limits the search to that repo.
2. Hosted means a remote-tracking ref contains the commit. Check existing refs first,
   and fetch only on a miss.
3. The URL comes from `github_commit_url` on that repo's remote.
4. Unique hosted hit means `linked` (or `linked_other` through the same fallback).
   Present locally but on no remote ref means `unverified`. Several repos means
   `missing`/`ambiguous`.
5. A 40-hex SHA found nowhere is `missing`. A shorter hex word found nowhere is `text`,
   so ordinary hex-looking words are not flagged.

**Other refs.**

- `file:`, `patch:`, goal, chat and bug refs are `local_only`.
- Agent refs and bead refs use `artifact_url` with status `linked` (their pages are not
  pinned) and `pinned=false`.

**Read-only guarantees.**

- It records no consumption events, reads no artifact bodies, writes no artifact links
  and creates no checkouts.
- It never raises per item: an internal error makes that item `text` with a `reason`.

**Tests:** `tests/main/test_artifact_cli_resolve.py`.

- Build temp repos: a bare "remote" plus a clone.
- Cover each status:
  - a stale clone where the path exists only after the fetch stays `linked` (report
    check 5);
  - a moved file keeps its pinned URL;
  - fetch failure gives `unverified`;
  - a unique and an ambiguous cross-project hit;
  - a home store with no remote is ignored;
  - a project-prefixed free-text item;
  - a bare SHA in a linked repo;
  - an unpushed commit;
  - `file:` gives `local_only`;
  - an https URL and plain prose give `text`;
  - an invalid fragment.
- Plus a JSON golden for the contract above, and a test that `artifact_url` output is
  unchanged.

## Phase `note-links`: renderer-owned evidence links (bob-cli)

**Repo:** bob-cli. **Files:** `src/native/agents/{note.rs, cli.rs, model.rs, tests.rs}`,
`src/native/config/agents.rs`, `tests/cli/agents.rs`, and the docs listed below.

1. **Model.**
   - `Evidence::Items` holds `Vec<EvidenceItem { text, link: Option<EvidenceLink> }>`,
     where `text` is the stored inert string.
   - Every region writer keeps the links through `splice` → `region_lines`: update,
     retarget, drop, redo, set_next and accept.
   - `Evidence::count()` and the frontmatter `evidence` count stay `items.len()`.
2. **Input.**
   - `parse_evidence_json` accepts strings and `{text, link}` objects, mixed. Unknown
     fields are ignored.
   - A malformed `link` is dropped and the item kept. Only a malformed `text` stays
     `evidence_invalid`.
   - Replace-whole-list semantics, generation guards and byte-compare no-ops are
     unchanged.
3. **URL policy** (decision `link_hosts`):
   - https only, on a host in `agents.evidence_link_hosts` (default `[github.com]`).
     Parse that config key next to `agents.writer` and document it in
     `docs/reference/configuration.md`.
   - No userinfo, no explicit port, no whitespace, control or bidi characters, a length
     cap of 2048, and `(` and `)` percent-encoded.
   - Build on `agent_producer::validate_url` and the `url` crate.
   - The `project` label must match `[A-Za-z0-9._-]{1,64}`.
   - A failed check stores text only and adds an entry to a `warnings[]` array in the
     update's JSON output. The update still succeeds.
   - With `link_hosts=false`, any https host that passes the rest of the policy is
     allowed.
4. **Render.** The suffix grammar lives in one place, reused by the renderer and the
   parser.

   > [!decision] suffix_form = suffix Write `- <inert text>` plus at most one suffix
   > from the shared-contract table.

   > [!decision] suffix_form = label When the whole item is one recognized ref, write
   > `- [<inert text>](url)`. Free-text items get no link. Keep the `` `not found` ``
   > code span. The parser unwraps the label link, and the tests follow the same
   > grammar.

5. **Parse.**
   - `parse_region` strips exactly one trailing suffix, and only when it matches the
     grammar with an **unescaped** `[` or backtick.
   - The remainder is byte-identical to today's stored item.
   - The link's status, URL, label and project are recovered from the suffix.
6. **JSON.** `note_json` adds `evidence_links[]`. `evidence_items` is unchanged.
   Document it in `docs/agents.md` (JSON section) and the
   `docs/reference/json-outputs.md` row.
7. **`bob agents relink -a <stem> -L <FILE|->`.** A new links-only verb, listed in
   alphabetical help order.
   - Entries are `[{index, expect, link|null}]`. Each entry sets or clears one item's
     suffix, only if the item's stored text equals `expect`.
   - Mismatched or out-of-range entries are skipped and reported in `skipped[]`.
   - It never changes state, the timeline, the generation or the counts. Re-running it
     is a byte-identical no-op.
   - It follows the same writer and host rules as `update`.
8. **Docs.**
   - `docs/agents.md`: the region, inert-text, `-E` and JSON sections, and the new verb.
   - The `cli.rs` help text.
   - Regenerate `docs/reference/cli/agents.md` with `just docs-gen`.
9. **Decision record:** out of scope (see the memory carve-out). Record the
   `PROPOSED FOLLOW-UP:` on the phase bead instead.

**Tests:**

- Byte-exact fixtures for each suffix, next to the existing `REVIEWED` fixture.
- Every writer preserves the links.
- Adversarial agent text stays escaped and is **not** parsed as a link:
  `foo · [open ↗](https://evil)`, `` foo · `not found` ``, and trailing backslashes.
- Policy refusals: `http:`, a foreign host, userinfo, a port, an overlong URL,
  parentheses.
- A mixed string/object input.
- `relink` with matching, mismatched and `null` entries, plus idempotence.
- `evidence_items` stays unchanged in JSON (report check 6).
- A note with suffixes parses to the same count. Older parsers see the suffix as item
  text, and the count is unchanged.

## Phase `harvest-links`: enrich at harvest and record time (sase-bob)

**Repo:** sase-bob.

1. **Resolver client.**
   - Add `SaseClient.resolve_evidence(project_key, items, *, timeout=10.0)`. It shells
     out to `sase artifact resolve -p <key> -j -- <items>` through `_run_json` and
     checks `schema_version == 1`.
   - It returns `None` on any error, a non-zero exit, a timeout, a missing subcommand
     (old sase) or a schema mismatch.
2. **Enrichment helper** (new module, for example `src/bob_sase/evidence_links.py`).
   - `enrich(items, project_key, client, budget) -> list[str | dict]`.
   - Resolver results with status `linked`, `linked_other`, `unverified` or `missing`
     become `{text, link}` objects. `link` carries url, status, target and
     `project_label` as `project`.
   - Every other item stays a plain string.
   - `{"no_evidence": …}` payloads pass through untouched.
3. **Call sites.** Resolve **before** each `BobClient` call, never inside
   `dispatch_update`, whose `TypeError` retry would drop return fields. Each site takes
   its project key from:

   | Call site                                                                                        | Project key source                                    |
   | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
   | Harvest `_return_write` (dispatch runs, after `map_research_note`'s exact-string evidence check) | the ledger request `Request.destination.key`          |
   | `#bob` macro `_record`                                                                           | `resolve_launch` facts `project_key`                  |
   | `sase bob bind` / `refresh` through `_record_end_from_dir`                                       | `SaseAgent.project`                                   |
   | Harvest `_refresh_binds`                                                                         | `read_agent_meta(artifacts_dir)["project_file"]` stem |

   Never take the key from the display-name project stored in the note. No key means
   plain strings.

4. **Budget.**
   - Each call is capped at 10 s.
   - Each harvest pass has a total enrichment budget, 30 s by default, because harvest
     holds the ledger writer lock while it writes notes. Once the budget is spent, the
     remaining notes are written with plain strings, and relink fixes them later.
   - A config kill switch (for example `evidence_links.enabled`, default true) in the
     bridge's existing config.
5. **Version skew.** If bob refuses the update with `evidence_invalid`, retry once with
   plain strings and remember the downgrade for the rest of the process.
6. **Models.**
   - `AgentNote` parsing ignores `evidence_links` or reads it optionally.
   - `_str_list` stays strict for `evidence_items`, which remain strings.
   - Update the bob `CONTRACTS` schema check only if needed.
7. **Docs.** `docs/bob-contracts.md` (the evidence item contract, now strings or
   objects) and `docs/commands.md` (the kill switch).

**Tests:**

- A `fake_sase` stub for `artifact resolve`, and `fake_bob` fixtures that record object
  evidence.
- Each call site passes the correct key and never the display name.
- Error, timeout, missing subcommand and schema mismatch all fall back to strings.
- `evidence_invalid` falls back to strings.
- Budget exhaustion.
- The research-mode exact-string check still passes.
- `missing` items keep the run in Review (R6).
- Coverage stays at or above 90%.

## Phase `relink`: `sase bob evidence relink` (sase-bob)

**Repo:** sase-bob. Add an `evidence` noun with a `relink` subcommand, copying the
`dispatch` nested-subparser pattern in `cli.py`. Implement it in `commands.py`, or in a
new module if `commands.py` would grow too large.

`sase bob evidence relink (-a/--agent STEM | -A/--all) [-n/--dry-run] [-j/--json]`:

1. List the target notes with `bob agents list` / `show -f json`. Read `evidence_items`
   and `evidence_links`.
2. Find each note's project key in this order:
   1. The ledger request for the note's run, for dispatch runs.
   2. `agent_meta.json` `project_file`, for the agent's artifacts directory.
   3. Otherwise skip the note with reason `no_project_key`.

   Never use the display name.

3. Resolve the stored item strings through the `harvest-links` helper. The Rust span
   scanner tolerates bob's backslash escapes, and refs contain none of the escaped
   characters. Never send item text back through `update`, because that would escape it
   twice.
4. Compute the wanted suffix for each item and diff it against `evidence_links`.
   - With `--dry-run`, print the per-note diff and write nothing.
   - Otherwise call `bob agents relink -L -` with `expect` set to each stored item.
5. Report per note: changed, unchanged, skipped (with a reason) and bob's `skipped[]`. A
   second run reports no changes.

Document it in `docs/commands.md`.

**Tests** use `FakeVault` / `fake_bob`:

- A dry run writes nothing.
- A changed status rewrites only that suffix.
- An `expect` mismatch is skipped.
- A note with no project key is skipped.
- `-A` covers both dispatch and manual-bind notes.
- Idempotence.
- Report check 3: a moved report keeps its pin, and `--dry-run` reports what would
  change.

## Phase `rollout`: install gate, research links, check list

**Repos:** the dev workspace (no edits expected), the bob-cli and sase-bob docs, and the
research sidecar index.

1. Confirm that the `resolve-cli`, `note-links`, `harvest-links` and `relink` commits
   are on each repo's `main`.
2. **Reinstall gate.** Through `/sase_gate`, propose the human-only global reinstalls of
   sase and sase-bob that make the new commands live. Gate descriptions name the commits
   being installed. The bob CLI arrives through its daily release train
   (`decisions:bob-cli-releases-ride-a-daily-train`), so do not rebuild it by hand. Note
   which bob version carries `note-links`.
3. **Public research links.** Read `public_research_links.md` with `/sase_memory_read`
   and follow it for this report.
   - Open the research sidecar with `sase repo open research`.
   - Add the index row (and heading, if needed) in `202612/public_repositories.md`.
   - Add one contextual "design background" link with a full `dev--research` URL beside
     the evidence-link prose in bob-cli `docs/agents.md` and in sase-bob
     `docs/bob-contracts.md`. Add a README route and a dev README bullet only if the
     index gained a heading.
   - Run the memory note's checks. In particular, the report path must be tracked on the
     research remote's `main`. If it is not yet published, skip this step and record a
     `PROPOSED FOLLOW-UP:`.
4. **Bryan's check list**, in the phase bead's return verify line and notes:
   1. (Only if `backfill=true`) Run `sase bob evidence relink -A -n`, read the diff,
      then run `sase bob evidence relink -A`.
   2. Report check 1: on the laptop, open a dispatch note whose project the laptop does
      not register. The research link opens on GitHub.
   3. Report check 2: with community plugins disabled, the link is still clickable.
   4. Report check 7: Bryan runs `bob agents update` against a scratch `BOB_DIR` with an
      `http:` link object, and it is stored as text.

The phase never runs relink against the live vault itself.

## Acceptance (the epic is done when)

- Report checks 4–7 pass in the phase test suites, as specified above.
- Report checks 1–3 are on Bryan's list.
- A new dispatch return citing `research:`, cross-project `plan:` and bare-SHA evidence
  produces pinned, allowlisted links in the note on the next harvest, once the gated
  installs and a bob release with `note-links` are in place.
- Any resolver failure leaves today's plain-string behavior byte-for-byte.
- No agent prompt, return format or refusal changed.

## Follow-ups (not in this epic)

- **Phase-2 epic** (sase, sase-bob, bob-cli, bob-plugins):
  - return-time resolver warnings in `sase bead return`;
  - return-prompt guidance: prefer canonical refs, prefix another project's documents,
    and drop "file paths" (this is an agent-instruction change and needs its own
    authorization);
  - pair a `file:explicit:` snapshot with its `research:` report;
  - a "Host saw" list of the run's own commits and artifacts;
  - an unresolved count on the chip, plus an Agent Card evidence list with the amended
    trust rule ("an agent never chooses a link target");
  - vault paths as wikilinks;
  - GitHub `org/repo@sha path` shorthand.
- **Phase 3 (optional):**
  - bob-sase "open in local checkout";
  - an LSP `documentLink` for `@research:` refs inside recipe fences (report Q8);
  - a gateway artifact route for `file:` snapshots.
