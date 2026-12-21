---
tier: tale
title: "Open #agent dispatch to every routed Bob note"
goal:
  "A task tagged #agent in any routed Bob area or project note dispatches on athena
  without first being listed in an allowlist, while every privacy guard stays
  fail-closed."
size: medium
decisions:
  public_ok:
    ask:
      Retire public_ok and authorize public task mirrors and attachments for all routed
      projects on athena?
    choices:
      retire:
        Set allow_public on athena for eligible dispatches, redos and claims, including
        untagged claims
      keep:
        Only projects in public_ok may use public outputs. Others still refuse with
        public_store
    default: retire
    why:
      Covers every routed project while private_sources and unknown visibility still
      block exposure
    answer: retire
  private_sources:
    ask:
      List the private life areas (body, cash, job, love) in the shared
      bob_sase.private_sources?
    choices:
      add:
        Keep these subtrees private even with a public override, and redact links to
        them in mirrors
      skip:
        Leave them unprotected. A public route can publish life-area text and
        attachments
    default: add
    why:
      This lets life-area tasks run in their private projects and protects them across
      route changes
    answer: add
  unrouted_notes:
    ask:
      Route tasks whose note chain names no SASE project (mind, gtd, inboxes) to a
      fallback project?
    choices:
      refuse:
        "Keep no_route with its existing hint to add project_name_aliases or
        sase_project:"
      tailnet:
        Use tailnet only when the whole walk has no match and its required stores are
        private
    default: refuse
    why:
      The request covers routed notes. A missing mapping gives no evidence of the
      intended project
    answer: refuse
proposed_by: bbugyi200.athena.dev-1g--review
proposed_with: codex/gpt-6.3-astra
bead: dev-1g
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 15:14:36
status: wip
---

- **BEAD:**
  [dev-1g](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1g/README.md)

# Open `#agent` dispatch to every routed Bob note

Bryan's task `sase_bob.md#^remove-area-prj-allowlists` (bead `dev-1g`) asks for `#agent`
in **any** area or project note to launch the right agent on athena. Remove project
enrollment from dispatch. Apply the selected public-output policy throughout this plan,
including tests, docs and rollout.

Keep task eligibility, retired-tag and block diagnostics, recipe prerequisites,
settling, caps, the intake switch, trip, writer pin and launch authority intact. An
eligible route still goes through the normal launch process.

## What restricts dispatch today (verified 2026-12-21)

- Bob's `scan_requests` (`src/native/agents/requests.rs` in bob-cli) selects live tagged
  tasks by lane, irrespective of note kind. No bob-cli change is needed.
- `sase_block.decide_sase_block` honors an explicit top-level `+project` first.
  Otherwise `scan.route_request` walks from the residence note up its `parent` chain. At
  each note the order is `bob_sase.routes`, `sase_project:`, stem, then
  `project_name_aliases`. A nearer match can override the area destination.
- `scan.qualify_exposure` check 1 returns `not_dispatchable` for destinations outside
  `dispatch_ok`. Athena lists `[bob-cli, sase, sase-spotify, tailnet, dev]`. Routes to
  body, cash, job, love and actstat (including `sase_actstat`) therefore refuse. Epic 4
  (`plan:202612/bob_loop_epic4_real_mix.md`) paired life-area opt-in with fresh privacy
  checks and `private_sources`. Today that setting is empty.
- Check 4 returns `public_store` for unlisted projects if **any required output** is
  public and none is unknown. Athena's overlay lists
  `[bob-cli, dev, sase, sase-spotify]`. The effective `public_ok` also includes
  bob-plugins and tailnet from shared config (`sase bob status -f json`). It excludes
  actstat, roost, snipstop and sase-bob.
- `sase bob scan --dry-run` showed zero tagged tasks. `sase bob dispatch -f json` showed
  no held requests but one drafted request. These are snapshots. A scan cannot rule out
  work in flight.

Open sase-bob and chezmoi through `/sase_repo` (`sase repo open sase-bob -r "<why>"` and
`sase repo open chezmoi -r "<why>"`). Read chezmoi's `AGENTS.md`. Never edit Bob vault
files. Use read-only queries and previews for live verification. Keep private task data
out of tests, docs, logs and the bead return.

## 1. Retire `dispatch_ok` in sase-bob

- In `src/bob_sase/scan.py` remove check 1 from `qualify_exposure` and update the
  docstrings and numbering. Preserve `store_unknown` first, then `private_source` for
  public **or unknown** stores. Check the whole reported chain, including when a nearer
  route or `+project` wins. Preserve the effective mode and the exact output stores
  derived from a `sase` block.
- In `claim.py` simplify `_resolve_route_and_privacy` to use `qualify_exposure`
  directly. Drop the `not_dispatchable` filter, comment and stale module text.
  Same-project running-agent claims still bypass `dispatch.enabled` and caps.
- In `config.py` remove `dispatch_ok` from `KNOWN_KEYS`, `BobSaseConfig`, `summary()`
  and `parse_config`. Update the `DispatchConfig` docstring. Handle exact retired names
  via `RETIRED_KEYS` before unknown-key suggestions. Ignore their values and emit one
  actionable `issues` entry per key through the existing doctor warnings. Never suggest
  a retired name as a typo fix.
- Remove the key and comments from `default_config.yml` and update its header. Keep the
  old array shape in `config.schema.json` with `"deprecated": true`, no default and a
  removal hint. This accepts valid older files even with `additionalProperties: false`.
- Remove its count from the `cli.py` status dispatch row, keeping intake, trip and
  private source counts. Remove its argument from the synthetic config in `commands.py`
  and fix the list of rechecks in `launch_gate.py`.
- Preserve `intake`, `draft`, `reactions` and `launch_gate` reclassification via
  `scan.classify` and the reservation checks in `block_reservation.py`.
  `NOT_DISPATCHABLE` there means “destination not dispatchable” for any failed
  qualification and remains useful. `store.PERMANENT_REASONS` filters store errors. Its
  legacy `"not_dispatchable"` entry can stay. No ledger migration.

## 2. Public destinations and attachment authorization

> [!decision] public_ok = retire
>
> - Retire `public_ok` like `dispatch_ok`, including the schema, defaults, parser,
>   summary and CLI config row. Drop the unused `_as_project_list` helper. Fix stale
>   references in `scan.py`, `visibility.py`, `claim.py` and the defaults.
> - Replace per-project enrollment with one boolean `bob_sase.allow_public`, false in
>   packaged defaults and enabled on athena by this decision. Include it in the typed
>   config, known keys, schema, summary and status. This decision authorizes the task
>   mirror, stored recipe and verified attachments for eligible public routes, including
>   redo and `sase bob claim` via CLI, skill or `#bob`. Claims can be untagged and run
>   with intake off. No tag or route by itself supplies owner authorization.
> - Have check 4 and `store.owner_authorizes_public` read the same effective boolean
>   from config. Avoid a top-level import of `store` from `scan` because `store` imports
>   `draft`, which reaches `scan` through `intake`. Require explicit true. Refuse public
>   output on a missing, false or malformed setting or when config loading falls back to
>   defaults. Use an actionable `public_store` message about the setting, with no
>   project-list hint. Keep the policy off if the old `public_ok` is still present
>   alongside the new switch during a partial update. Warn about that conflict in the
>   retired key's single issue.
> - Set `allow_public=True` in the `area-check` synthetic config in place of `public_ok`
>   so the public control must fail specifically on `private_source`.

> [!decision] public_ok = keep
>
> Keep `public_ok`, its two chezmoi entries, config and status surfaces, the
> `public_store` refusal, synthetic public enrollment and uploader authorization. Do not
> add `allow_public`. Retain tests and documentation for the active list.

In both branches, a malformed `private_sources` must never turn into an empty protection
list that permits public writes. Surface a config issue and refuse public output until
fixed. Keep `mirror.py`'s private locator suppression and link redaction. Check
structured relations as well. `_related_section` currently collects bound bead IDs
separately from the rendered label. For a private target shown as `[private link]`, omit
its ID from `related_beads` so `draft._draft_links` cannot recreate the link. Preserve
allowed relations. The read-only mirror uses `commands._preview_request` and grants no
upload permission.

**Preserve the reserved audience through publication.** The aggregate mode or recipe
visibility can be cached. A fresh `beads_store_fresh` answer can disagree, and
`prepare_task_mirror` currently checks `authorized_visibility` only for agent uploads.
Pass the reservation visibility through `draft.prepare_dispatch_mirror` for both initial
draft and redo. Before authorizing a public upload, check both the qualified scope and
the fresh bead store. Keep `host_uploader_for` and `agent_uploader_for` provenance
explicit. A missing authorization must never become `owner_authorized=True` for a public
upload.

- A private reservation or private source can never advance onto fresh public beads.
  Unknown visibility holds. Preserve the inverse case where a public primary or plans
  store accompanies private beads and attachments stay private.
- Check this boundary before creating or adopting a bead, including text-only drafts,
  retries and claims. The early no-attachments return in `draft.py` and
  `if prepared.wires` in `claim._draft_or_recover_claim_bead` alone provide no such
  check. Do not mistake the text-only placeholder visibility of `"private"` for an
  actual probe. Compare saved scope on recovery as well as the live result. Preserve the
  existing pre-upload rechecks and hold on drift without publishing.

## 3. Optional fallback route

> [!decision] unrouted_notes = refuse
>
> Keep `no_route` and its current hint. Document the existing chain signals and the
> per-task `+project` override.

> [!decision] unrouted_notes = tailnet
>
> - Add `bob_sase.fallback_project` as an optional nonblank project name with no target
>   by default. Cover `KNOWN_KEYS`, parsing, schema, packaged defaults, summary, status
>   and docs. Keep the defaults/key-order test consistent.
> - Pass it into `scan.route_request` at **both** calls in
>   `sase_block.decide_sase_block` (absent block and block without a project). On chain
>   exhaustion only, resolve with `find_projects` and return
>   `Route(project, "fallback", residence_stem(request), value)`. Extend `RouteVia`. An
>   unknown target refuses as `fallback_unknown_project` with a repair hint. Multiple
>   matches still refuse as `ambiguous_route`.
> - Never fall back after `route_unknown_project`, `sase_project_unknown`,
>   `ambiguous_route`, `sase_block_unknown_project`, any block diagnostic or an exposure
>   failure. Require private outputs for the fallback even if public sharing is enabled.
>   Keep `store_unknown` first on uncertainty and give a public fallback its own
>   actionable refusal.
> - Verify `via` in scan, preview and mirror JSON. Claim JSON exposes the project and
>   visibility, with no `via` field. Keep that contract.

## 4. Chezmoi config

In `home/dot_config/sase/` make both YAML edits in one commit. Preserve
`routes.sase_actstat: actstat`, the athena-only routine, writer, modes, enforcement,
gateway, caps and launch settings.

- In `sase_athena.yml` delete `dispatch_ok`. For `public_ok = retire` replace the
  overlay's `public_ok` with `allow_public: true`.
- In `sase.yml` delete `public_ok` and its comment only under retire. For
  `private_sources = add` set `private_sources: [body, cash, job, love]` here with a
  comment explaining the subtree rule. Under skip leave it empty. For
  `unrouted_notes = tailnet` set `fallback_project: tailnet`. Correct the header comment
  about the remaining lists.

Check the **candidate** merged block before landing. Use the edited plugin defaults,
shared file and athena overlay in that order. SASE's user base replaces default lists,
then the overlay concatenates lists and merges mappings recursively. Use
`sase.config.loading.merge_config_sources` with explicit layer paths or an isolated
equivalent. Validate with the edited plugin schema and parse via
`bob_sase.config.load_config(root=merged)`. Assert no retired keys, no issues, the
selected privacy settings, route and enabled dispatch. A normal `load_merged_config()`
or `sase config show` reads installed config, even when run from the plugin's virtual
environment.

## 5. Docs in sase-bob

- Update `README.md` ownership, scan and Configuration examples. Explain what scan
  classifies while the routine and intake still ship disabled.
- In `docs/dispatch.md` update the opening, Config YAML and key table, Routing and
  exposure, attachment authorization, intake qualification, refusal-row examples and the
  launch recheck table near line 506. Document each retired key once in Config,
  including how to clear its doctor warning.
- In `docs/commands.md` cover the **claim** privacy and attachment steps, scan
  introduction, sample rows and counts, Route, Bead store visibility, Refusals table and
  “last four rows” sentence. Keep preview and area-check descriptions consistent with
  the selected policy. Describe mode and recipe output visibility separately from the
  actual bead store's attachment audience.
- Under retire update `docs/bob-contracts.md` around line 206 and explain public claims
  in `docs/macro.md`. Use synthetic examples throughout.
- Leave `tests/fixtures/bob/agents_refuse*.json`, `tests/test_bob_client.py` and
  `tools/record_bob_fixtures.py` alone where the old row is only input to Bob's generic
  refuse verb.

## 6. Tests

Search `src`, `tests`, `tools` and the docs for both keys and refusal codes. Only retire
behavior selected above. Keep legacy config, ledger and wire coverage.

- In `tests/test_config.py` check exact default-key order against `KNOWN_KEYS` and
  schema properties against active **plus** deprecated keys. Accept valid old arrays and
  reject malformed arrays in the schema. Direct parsing ignores retired values of any
  type with one issue each. Check typos against active keys, including `dispatch_okk`,
  and update `test_cli.py` and `test_entry_points.py` for text, JSON, doctor warnings
  and installed schema composition.
- In `test_scan.py` and `test_preview_area_check.py` check private routes with packaged
  defaults, a nearer project match, inherited area route, configured override and
  explicit `+project`. Exercise a public destination outside both old lists with the
  selected config. Under retire cover public authorization on and off, including missing
  config and both old and new settings. Under keep check listed and unlisted public
  destinations.
- Cover a private ancestor above a public route, including a `+project` override. For
  unknown visibility expect `store_unknown` first, then `private_source` if applicable.
  Retain mixed-store plan and research cases by asserting aggregate visibility and
  details even when public output is allowed. Check private link redaction in both text
  and draft links with a bound target in `test_mirror.py`. Keep sentinel isolation.
  Invalid private-source policy cannot publish.
- In `test_intake.py` start after baseline, settle new tags in an area and a child
  project, and assert one reservation per task. Prove a single launch per task in
  `test_launch_gate.py` or `test_grant_harvest.py` with intake enabled and authority
  satisfied. Include a permitted public route. Seed an anchored `REFUSED` observation
  and old refusal row, then verify `refuse --clear` and one reservation when eligible.
  Use a current reversible refusal for no-churn, rewrite and cleanup tests.
- Replace list toggles in draft, launch, harvest and reaction tests with genuine drift
  or refusal. In `test_reactions.py` use unknown visibility to retain “destination not
  dispatchable” and retry coverage. Changing the project would test “destination
  changed” instead. Keep the once-only debit and submit checks.
- In store, draft, redo and claim tests, exercise a cached private decision with fresh
  public or unknown beads, including text-only recovery and injected uploaders. Assert
  no public writes, adoption, binding or launch on refusal. Keep
  private-beads/public-mode success. Check authorized host and agent provenance, missing
  authorization and eligible untagged same-project claims.
- If selected, test fallback with and without a block, explicit refusals winning, a
  missing or ambiguous target and a fallback that turns public or unknown.
- In `tests/e2e/` remove retired keys from `harness.py`, `real_sase_harness.py` and
  `real_sase_sandbox.py`. Replace the last two enrollment preflights with assertions
  that the intended merged sandbox config is active (e.g. `bob_bin` and
  `dispatch.enabled`). Keep the sandbox isolated. Under retire update
  `test_crash_suite.py`, `real_sase_privacy.py` and `real_sase_mirror_proofs.py`,
  including `_set_public_ok` and its imports. Exercise the public policy on and off.
  Preserve the refused-row retry and zero-public-write checks, including the earlier
  unknown task when visibility is restored. Keep the private-source and public mirror
  proofs.

## 7. Verify before rollout

1. In sase-bob run `sase tool run check` (ruff, formatting, strict mypy and the fake
   suite with coverage). Follow `tests/e2e/README.md` for the isolated debug Bob tests
   covering crash, routes, privacy, mirror and block overrides. Open required repos via
   `/sase_repo`. Report any unavailable prerequisites and skipped tests. Never point the
   harness at the live vault.
2. In chezmoi run `just lint-keep-sorted` or `just check` plus the candidate merge and
   schema check from section 4. Run `git diff --check` in both repos.
3. On athena repeat `sase bob area-check body cash job love -f json` before shipping.
   Include tailnet if selected as fallback. Require exit 0, each area `ok`, all five
   stores private, any attachments sidecar private and `sentinels_clean` true. All four
   life areas passed during plan review. Runtime dispatch can still proceed after a
   failed sentinel or attachment check. Resolve failures before activation. Do not claim
   success if blocked.
4. Preview an existing eligible direct task in job or love with
   `sase bob preview --note <note> --line <line> -f json`. Verify the expected private
   project and `modes.direct.allowed` with the candidate code and config, using
   `commands.run_preview` with that config before installation. The installed old code
   can still refuse it. Record no vault content.
5. Recheck `sase bob scan --dry-run -f json` and `sase bob dispatch -f json`. Inspect
   counts for newly eligible tags and unfinished generations. Never edit the ledger,
   inject a live tag or run a live tick as a test.

## 8. Rollout and bead close

- Chezmoi's `sase/sase.yml` has an after-commit hook for `chezmoi update -a --force`.
  Follow `AGENTS.md`. The installed plugin is editable from a separate primary checkout.
  Neither commit proves both changes are live. Do not run Git there or change the
  installation yourself.
- Exercise both version mismatches with fixtures. Old code plus trimmed config defaults
  `dispatch_ok` to empty, blocking automatic dispatch. Manual claim bypasses that list.
  New code plus old config can immediately admit private routes. Under retire, it lacks
  explicit public permission. Under keep, the existing public list still applies. Apply
  the checked privacy config before activating new code, especially under keep. Avoid a
  mixed-version tick with pending work because rechecks can hold a generation as
  `changed`. A refused observation clears on requalification, whereas a held request has
  its own recovery path.
- Verify live settings with `sase bob status -f json` and `sase bob doctor` when
  available. Distinguish candidate checks from deployment, including any outstanding
  plugin update, in the return. Never report an unverified deployment.
- After implementation and verification record the return before closing. Substitute
  actual evidence and summarize what was verified. Keep the summary within 160
  characters and verification within 240.

  ```bash
  sase bead return dev-1g -o done \
    -s '<what changed, remaining privacy protections and rollout status>' \
    -v 'On athena check sase bob status -f json and preview an eligible job or love task with sase bob preview --note <note> --line <line> -f json. Check its project, private visibility and modes.direct.allowed.' \
    -e '<landed commit SHA or approved plan ref if host commits are pending>'
  sase bead close dev-1g --note "<what you verified>"
  ```

- Finish through `/sase_final` with commit decisions for both changed repos. Suggested
  messages are `feat(dispatch)!: open #agent dispatch to every routed project` and
  `feat(sase-bob): update athena dispatch and privacy settings`.

## Out of scope

- Routing `sase_bob.md` to the `sase-bob` project. Its stem does not match `sase-bob`,
  so it routes to `dev` through its parent today. Bryan can add `sase_project:` to the
  note if he wants that. Existing matches retain precedence.
- Creating SASE projects for `mind` or `gtd`, editing vault frontmatter, the dev README,
  or bob-cli's generic `refuse` docs example.
- Any change to caps, recipe modes, launch gate behavior, approved-launch authority or
  the Gmail, recurring, and `^prj` refusals.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                      | Why                                                                     | Uses |
| -------- | ----------------------------- | ----------------------------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.athena.dev-1g | prompt reference @plan:202612/open_bob_dispatch_to_every_routed_note.md |    1 |

<!-- sase:referenced-by:end -->
