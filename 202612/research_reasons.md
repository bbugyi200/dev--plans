---
tier: epic
title: Show the research behind a plan or bead, and why it matters
goal: "A plan names the reports that shaped it and what it took from each, and anyone
  who opens the bead or the approval screen sees those reasons without hunting for them.

  "
decisions:
  lead_link:
    ask: Should a swarm's lead also link its report to the bead that asked for it?
    default: true
    why: Without it, a bead whose plan is pending or rejected shows no research
    answer: true
  reason_key:
    ask: What should the reason on a research entry be called?
    choices:
      why: Asks the question the author should answer; plan decisions already use it
      description: Matches the `links:` field, but invites a summary of the report
    default: why
    why: The useful part is what the work took from the report
    answer: why
  unread_report:
    ask: What happens when a tale or epic cites a report its planner never opened?
    choices:
      warn: The planner sees a warning and the proposal goes through
      block: The proposal is refused until the planner reads it, as for legends
    default: warn
    why: Read logs miss other machines, and a refusal can strand an unattended planner
    answer: warn
  backfill:
    ask: Should the land agent also file a task to add reasons to older plans?
    default: false
    why: Each old plan needs judgment, and the links they already have stay
    answer: false
  bead_note:
    ask: Update sase_beads.md, which mentions RESEARCH only on legend beads?
    memory:
      - sase_beads.md
    default: false
    answer: true
phases:
  - id: lineage
    title: Let a Bob redo ignore research links (sase-bob)
    depends_on: []
    size: small
    description:
      "lineage: make both redo checks in sase-bob look only at links to other beads."
  - id: field
    title: Accept research with a reason on every plan tier (sase-core)
    depends_on: []
    size: medium
    description:
      "field: add optional research entries with a ref and a reason to tales and epics
      in the core plan validator."
  - id: plans
    title: Read, link and check a plan's research (sase)
    depends_on:
      - field
    size: medium
    description:
      "plans: one shared parser, the reason on the derived link, and checks for missing,
      unread and private reports."
  - id: review
    title: Show the reason at approval and remind planners (sase)
    depends_on:
      - plans
    size: medium
    description:
      "review: reasons on the approval screen and TUI panes, the validate reminder, and
      corrected /sase_plan text."
  - id: beads
    title: Add a RESEARCH section to every bead (sase)
    depends_on:
      - plans
    size: medium
    description:
      "beads: the RESEARCH section in text and JSON, a checked bead-to-research link,
      and the /sase_new_task line."
  - id: prompts
    title: Give swarm and Bob agents the exact lines (sase-research-artifacts, sase-bob)
    depends_on:
      - lineage
      - plans
      - beads
    size: small
    description:
      "prompts: move the swarm planner to the research field, add the lead's bead link,
      and drop the false sentence."
  - id: proof
    title: Prove the whole path with real SASE (sase-bob)
    depends_on:
      - review
      - prompts
    size: small
    description:
      "proof: end-to-end tests from an approved plan to the bead, a second checkout, a
      redo and a private report."
proposed_by: bbugyi200.athena.dev-48.plan
proposed_with: claude/opus
parent_bead: dev-48
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 08:59:58
status: wip
---

- **PROMPT:**
  [prompts/202612/research_reasons.md](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202612/research_reasons.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                           | Why                                                                                            |
| ------------ | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/research_links_on_plans_and_beads/research_links_on_plans_and_beads__final.md][1] | Sets the field, the RESEARCH section, the exact prompt lines and the reminder this epic builds |

[1]:
  https://github.com/bbugyi200/dev--research/blob/HEAD/202612/research_links_on_plans_and_beads/research_links_on_plans_and_beads__final.md

<!-- sase:links:end -->

# Show the research behind a plan or bead, and why it matters

Sponsor: `dev-48`. Read it with `sase bead read dev-48 -r "<why>"`. The design comes
from
`research:202612/research_links_on_plans_and_beads/research_links_on_plans_and_beads__final.md`,
written by the swarm's lead after launch. Bryan had not reviewed it when this plan was
proposed.

## Why

`dev-44` put approved plans on beads. Research has the same gap: the next agent can't
see which report shaped the work, or what was taken from it.

Asking agents to add links doesn't fix this. General advice in August produced links in
0.7% of runs. Planners who were handed the exact entry linked 81% of their plans, and
other planners who had a report linked 4%. `/sase_plan` even tells planners that SASE
derives links from what they read, which is false.

So this epic adds one field on the plan, one place to look on the bead, and the exact
lines to paste at the moment of writing.

## What you will see

In a tale or epic:

```yaml
research:
  - ref: research:202612/bob_failed_run_takeover/bob_failed_run_takeover__final.md
    why: Sets the takeover rules and the two refusals this epic builds
```

On its task, epic and phase beads:

```text
RESEARCH (1)
  ∴ Letting a new agent finish a failed Bob task
    Sets the takeover rules and the two refusals this epic builds
    from plan:202612/bob_failed_run_takeover.md
    → sase artifact read research:202612/bob_failed_run_takeover/bob_failed_run_takeover__final.md "<why>"
```

A good reason says what **this work took** from the report. "Lead research report"
fails. "Sets the takeover rules and the two refusals" passes. Use that pair wherever a
phase explains the field.

## Changes to the request

- **Exact lines instead of encouragement.** Nothing is added to always-loaded
  instructions.
- **The bead reads the plan's reasons.** An agent links a bead directly only when no
  plan carries the reason, so there are never two copies to keep in step.
- **Research stays optional on tales and epics.** Most plans have no report behind them.
- **Added:** the approval screen shows the reasons, and the false sentence goes away.

Three points differ from the report, after checking the code:

- **No waiting for installs before `prompts`.** The report holds that phase until every
  machine is updated. Today's sase accepts the new entries and prints a
  `research-inert-field` warning. The planner prompt uses that warning to fall back to
  `links:`, so either version keeps the link.
- **The report's third phase is split** into `plans` and `review`. `review` and `beads`
  can then run at the same time.
- **The research checks also run in `sase plan validate`** inside an agent session, so a
  planner sees a problem before proposing.

## Rules for every phase

- Open repos with `/sase_repo`: `sase`, `sase-bob`, `gh:sase-org/sase-core` and
  `gh:sase-org/sase-research-artifacts`. Read each repo's `AGENTS.md` first. bob-cli
  needs no change. Never edit the Bob vault; read-only `bob query` is fine.
- Run `sase tool run check` in each repo you change. Never run `just check-full` or a
  global install (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`,
  `decisions:global-install-is-human-only`).
- Validation rules live in sase-core with no Python copy
  (`decisions:rust-core-required`).
- A bead read uses local data only and never fails because of research.
- Never turn a read into a link. Reading a report is not relying on it.
- Record out-of-scope finds as `PROPOSED FOLLOW-UP:` notes on your phase bead.

> [!decision] reason_key = why The key is `why` in the schema, messages, prompts, tests
> and docs, as written below.

> [!decision] reason_key = description Use `description` wherever this plan writes `why`
> as the key of a research entry.

## Phase lineage

Repository: sase-bob, `src/bob_sase/sase_api.py`.

`_ensure_derives_from_link` and `_link_previous_run` treat any outgoing `derives-from`
link as the link to the previous run. A bead linked to a report therefore fails recovery
with "existing redo lineage points elsewhere", or never gets its previous-run link. Make
both look only at targets that start with `bead:`.

Test both helpers with a research link alone, a research link beside the right bead
link, and a wrong bead link, which must still be refused.

## Phase field

Repository: sase-core, `crates/sase_core/src/plan/validate.rs`.

- Allow `research` on every tier: optional on tales and epics, required on legends, 1 to
  5 entries. Keep the current rules for paths, URLs, placeholders and duplicates.
- An entry is a string or a mapping with exactly `ref` and `why`. `why` is one non-empty
  line of at most 240 characters, the limit for link reasons.
- In `authoring` mode, a tale or epic entry needs `why`. The error shows the two lines
  to write. Plain strings stay valid on legends and in `launch` and `archived` modes, so
  changing a legend to an epic at review still works.
- In `launch` and `archived` modes, a bad `research` value on a tale or epic is a
  warning and that entry is dropped. Two archived plans in `dev` already carry the
  field, and they must not start failing.
- In `authoring` mode on every tier, refuse a report named in both `research:` and a
  `links:` entry with `relation: derives-from`. Compare the rendered references. Both
  write the same link, and one reason would overwrite the other.
- Keep `research` in `ValidatedPlanWire` as plain references. Add `research_entries`, a
  list of `{ref, why}` that is left out when empty. This is additive, so the schema
  version stays.
- Update `plan_frontmatter_schema` for all three tiers, with an example entry.
- In `artifact_link/relation.rs`, list `bead` as a source for `derives-from`. Update the
  binding tests and fixtures.

## Phase plans

Repository: sase. Move the core pin first (`just ratchet-core-revision`; see
`docs/contribute/rust-backend.md`).

**One parser.** Add `src/sase/sdd/plan_research.py`, which turns raw frontmatter into
`(ref, why)` entries. It accepts a string, a list of strings and a list of mappings, and
never raises. Use it in `derive_plan_research` and in
`extract_research_refs_from_content`; both silently drop mappings today. Add
`research_entries` to the validated plan in `plan_validate.py`.

**The link.** The derived link uses `why` as its description. For a plain string, keep
today's text exactly, because link IDs are built from it.

**Checks on tales and epics** (`plan_research_host.py`). Run them in
`sase plan propose`, and in `sase plan validate` inside an agent session.

| Finding                                    | Result                                                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| The report doesn't exist                   | Error that names the fix                                                                                |
| The report belongs to another project      | The same error, saying to name it in the plan body with `sase artifact read -p <project> <ref> "<why>"` |
| The planner never read it                  | See the decision below                                                                                  |
| It is private and the plans repo is public | Error that doesn't repeat the report's name                                                             |
| Visibility is unknown, or SASE can't check | Warning                                                                                                 |

- Find reports the way `sase artifact read` does: the local checkout first, then
  `resolve_hidden_document`. Today's check skips the hidden clone, so a planner can read
  a report and then be told it doesn't exist. Fix this for legends too.
- A report written during the same effort is fine on a tale or epic. Legends keep their
  stricter rules and error codes.
- For visibility, reuse `resolve_remote_visibility` and the public/private logic in
  `PlanLinkPass.visible` (`approved_plan_tasks.py`). Share it with `beads`.
- `validate_plan_text` and `_apply_decision_host_checks` treat every extra diagnostic as
  a failure. Let warnings through, and print them from `propose`, which hides them
  today.

> [!decision] unread_report = warn An unread report is a warning that shows the
> `sase artifact read` command.

> [!decision] unread_report = block An unread report is an error inside an agent
> session, as on legends.

**Docs.** Update `plan-format.md` and `artifact-links.md`, and add the field to the tale
and epic examples in `plan_explain.py`.

**Tests.** Cover each table row on each tier, a report only in the hidden clone, an
offline clone, and a legend that behaves as before. Check that the derived link carries
`why` and that old plain-string links keep their IDs.

## Phase review

Repository: sase. Read `ace.md` and `tui.md` with `sase memory read -p sase` first.

- **Approval screen.** Show each report with its reason on the next line, for every
  tier. The `Research:` row in `_plan_display_rendering.py` shows only the first
  reference today. `R` must still preview the first report. `sase plan show` prints the
  same rows.
- **Bead preview and Beads pane.** `bead_preview.py` and `beads_data.py` load research
  only for legends. Show it for epics too. Don't add a file read per bead to the pane's
  load: use the existing cache or load it for the selected bead.
- **Reminder.** Inside an agent session, `sase plan validate` prints this after the
  result when the plan has no `research:` and the agent's session read a `research:`
  report in this project, or the plan's body names one:

  ```text
  RESEARCH · none named in this plan
    You read 1 report this session. If it shaped the plan, add:

      research:
        - ref: research:202612/held_launch_unproven.md
          why: <what this plan takes from it>

    Leave it out if you only checked a fact.
  ```

  It is a notice, never a diagnostic, because `/sase_plan` tells agents to fix every
  reported issue. The exit code never changes. List at most 5 reports. `--quiet` hides
  it. With `--json`, put it in the payload and keep stdout to one document.

- **`/sase_plan`** (`src/sase/macros/skills/sase_plan.md`). Replace the sentence "SASE
  derives your plan's links from the artifacts you read this turn" with a short
  instruction: if a report shaped the plan, add it to `research:`. Show the exact entry
  and the good and bad reasons. Say to leave the field out otherwise. Read
  `generated_skills.md` first, and don't deploy the skill from this phase.

Add snapshot tests for a tale and an epic with one and three reports, and tests for the
reminder's on and off cases. Update `docs/reference/tui/agent-workflows.md`.

## Phase beads

Repository: sase. Start from `src/sase/bead/cli_detail_approved_plans.py`.

**Sources**

| Bead                     | Research comes from                                                        |
| ------------------------ | -------------------------------------------------------------------------- |
| Task with approved plans | Each approved plan's `research:`, from the copy that section already opens |
| Epic or phase            | The epic plan's `research:`                                                |
| Any bead                 | Its own outgoing `derives-from` links to `research:`                       |

**The section**

- Print RESEARCH right after APPROVED PLANS, in the same layout. Print nothing when it
  is empty; legends keep their `(none recorded)` line.
- The title comes from the report's first heading, using the local checkout or an
  existing hidden clone. Never fetch. If the report isn't on this machine, show its
  reference and the reason.
- Show each report once. A plan's reason beats a direct link's, because Bryan reviewed
  it. The newest approved plan beats older ones. Leave the matching row out of LINKS.
- A plain string has no reason, so omit that line.
- `sase bead read` ends each entry with the full read command, adding `-p <project>` for
  another project's bead (`decisions:project-labels-never-keys`). `sase bead show`
  prints the reference.
- `--no-links` hides rows that come from links and approved plans, as it does today.
- JSON gains `research`: a list of `ref`, `why`, `title` and `plan`, where `plan` is
  null for a direct link. Leave `artifact_links` alone.
- `_legend_research_for_detail` uses "has research" to mean "is a legend". Print
  `(legend plan)` from the plan's tier instead, or every epic with research gets the
  label.
- Never query the link store for a plan's links. That took over 25 seconds in `dev`.

**`sase artifact link add bead:<id> derives-from research:<path> "<why>"`.** Before
writing, confirm that the report exists, looking in the open checkout first because a
new report isn't committed yet. Refuse a private or unverified report on a bead whose
repo is public or unverified. Other links behave as before.

**`/sase_new_task`.** Beside the existing related-link step, add the exact command above
for a task filed because of a report. Don't deploy the skill from this phase.

> [!decision] bead_note Change the sentence about the `RESEARCH` section in
> `src/sase/main/init_memory/templates/memory-sase-beads.template.md` to say it appears
> on any bead with research from a plan or a direct link. Then run `sase memory init`.

**Tests.** Cover each source, both sources naming one report, two plans naming one
report, a missing report, another project's bead, narrow wrapping, JSON and
`--no-links`. Update `docs/reference/work-units/bead-cli-inspection.md`.

## Phase prompts

**sase-research-artifacts**

- `research_plan.md`, step 8: tell the planner to add
  `research: [{ref: <research label>, why: <what this plan takes from the report>}]`,
  and show the good and bad reasons. If `sase plan validate` prints
  `research-inert-field`, this SASE is older, so use today's `links:` entry instead. If
  proposing still refuses the entry, remove it and name the label in the plan body, as
  now. Never use both fields.
- `research_swarm.md`: remove "SASE derives your plan's links from the artifacts you
  read this turn" from the lead and linker prompts. Keep the instruction to use
  `sase artifact read`.
- Update `docs/macros.md` and the tests that assert the old text.

> [!decision] lead_link When the swarm has a bead, the lead runs this after registering
> its report, using the same path it registered:
>
> `sase artifact link add bead:<bead_id> derives-from research:<path> "<what the work takes from it>"`
>
> A failure is reported but doesn't fail the lead's task. The planner cites the same
> path, so the bead shows one entry.

**sase-bob**

- In `linked_section.py`, make `PLAN_RULE` tell agents to check a linked task for its
  approved plans **and research**. Keep it one short paragraph.
- Leave `REPORT_RULE` word for word. Late-link handling searches beads for that exact
  text.
- Update `tests/test_draft.py` and the quoted rule in `docs/dispatch.md`.

## Phase proof

Repository: sase-bob, `tests/e2e/`. Follow `run_approved_plans_proof_scenario` in
`real_sase_plans.py`. Use source builds of every changed repo, sandbox remotes and the
fake visibility prober. Add cases for:

1. A task with a direct research link and an approved tale naming the same report shows
   one entry with the plan's reason. Before approval it shows the direct link's reason.
2. An epic and its phase bead show the epic plan's research without `(legend plan)`.
3. A second checkout without the report shows the reference and the reason.
4. An interrupted redo recovers when its bead already links to research.
5. A private report is refused by `propose` and by `link add` when the destination is
   public, and its name appears in neither store.
6. The entry in the shipped `#research/plan` prompt validates with no
   `research-inert-field` warning.

Fix small defects you find in the repo that owns them. Note larger ones on your phase
bead.

## Finishing (land agent)

1. Check that every phase landed and that sase's core pin includes the `field` commit.
2. Deploy the two changed skills by following `generated_skills.md`: from a clean,
   landed tree only. If you can't, say so in the return.
3. File these with `/sase_new_task`, after its duplicate checks:
   - A small task, snoozed for 14 days, to count again how many non-swarm plans that had
     a report name it. The baseline is 4%. Under 50%, read a sample before changing
     anything. It stays a report, never a gate.
   - A bug: swarm reports no longer link to their drafts, because
     `derive/_research_lineage.py` looks for `__a` and `__b` while drafts now end in
     `__cdx`, `__cld`, `__grk` or `__gem`.
4. Record the sponsor's return **before** closing this epic, with this plan's own
   reference:

   ```bash
   sase bead return dev-48 -o done \
     -s "Plans name the research behind them and why; beads and the approval screen show it" \
     -v "Update sase, then open a bead whose approved plan has research: RESEARCH shows each report and its reason" \
     -e <this plan's plan: ref> \
     -e research:202612/research_links_on_plans_and_beads/research_links_on_plans_and_beads__final.md
   ```

> [!decision] backfill Also file one task to add reasons to recent plans that name a
> report in their body.

## Settled without asking

- **Reports in another project:** name them in the plan body. A bare reference can't say
  which project it means, and only 2 of 4,958 logged reads needed this.
- **Reports on Linked Tasks rows:** not added. The bead is one command away.

## Not building

Links made from the read log, a new `inspired-by` relation, a required citation or
quota, or a check when a bead closes. Agents would fill them with noise.
