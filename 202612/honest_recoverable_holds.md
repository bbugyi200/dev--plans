---
tier: tale
title: Bridge holds say why and can recover
goal:
  A held Bob task names the real cause, and one Launch gate appears once that cause
  clears.
size: medium
proposed_by: bbugyi200.athena.dev-1j
proposed_with: claude/opus
bead: dev-1j
create_time: 2026-12-21 17:54:53
status: wip
---

- **BEAD:**
  [dev-1j](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1j/README.md)

# Make bridge holds say why, and let them recover

## Why `sase-22i` was held

Nothing about Bryan's task changed. The `sase-bob` bridge held it during a two-stage
deploy, then reported the wrong reason and never looked again.

| Time (EST, 2026-12-21) | What happened                                                                                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 16:47:25               | `sase-22i` is claimed and granted a launch.                                                                                                                         |
| 16:50:09               | `sase update` moves athena to `sase-bob` `3c95e00`. That code ignores the old `public_ok` list and needs `allow_public: true`, which is not in athena's config yet. |
| 16:51:42               | The pre-launch re-check sees public output as off. `sase` has a public bead store, so the bridge revokes the grant and writes `Held · changed`.                     |
| 16:53:14               | The matching config (`allow_public: true`) is applied. The task is launchable again, but nothing re-checks it.                                                      |

Evidence: the ledger row, the core grant journal, the git reflog, and the config file's
modification time. Running the real classifier on the live task gives `public_store`
with the old config and no drift with the current one. The bead has no events after
creation, and the vault line has no edits after pickup. The 16:51 tick's own log has
been pruned, so its cause is reproduced, not read from a log.

## What is wrong in `sase-bob`

1. **The reason is thrown away.** `LaunchDesk._route_drifted` turns every result of
   `reservation_drift` into a yes/no, and `recheck` then returns `changed`. A config
   problem, an unreadable store, a moved route, and an edited task all look the same.
2. **The hold cannot clear.** Harvest revokes the core grant on `changed`. Core treats a
   revoked grant as final: granting the same request again returns the revoked row.
   `_resume_transient_holds` skips such requests, and re-tagging the task rejoins the
   same held request. The only exits are Drop, a launch by hand, or the 24-hour handoff
   to triage.

A brief GitHub failure while store visibility is being refreshed would strand a waiting
task the same way, so this is not only a deploy problem.

## The change

All code changes are in the `sase-bob` repository. Open it with `/sase_repo`.

### 1. Report the real reason

- Make the re-check return the reason from `reservation_drift` instead of a boolean.
- When the live task is refused, derive the reason from the first refusal's code. Use
  short fixed phrases for the common ones, and `not dispatchable: <code>` for the rest:

  | Refusal or check                                     | Hold reason                |
  | ---------------------------------------------------- | -------------------------- |
  | `public_store`                                       | `public output off`        |
  | `store_unknown`                                      | `store visibility unknown` |
  | `private_source`                                     | `private source`           |
  | route moved                                          | `destination changed`      |
  | store visibility differs                             | `visibility changed`       |
  | bead closed, running, or different                   | `bead changed`             |
  | task line gone, unlinked, or its `sase` block edited | `task changed`             |

- Change the value of `CHANGED` from `changed` to `task changed`. Existing ledger rows
  that say `changed` need no migration.
- Reasons must stay within Bob's 60-character limit and never contain vault text. Use
  only refusal codes and fixed phrases, never refusal messages.
- The redo path in `reactions.py` shares `reservation_drift`; it should report the same
  reasons.

**Safety trap:** harvest's `_recheck_waiting_grant` withdraws the grant only when the
reason equals `CHANGED`. Once reasons are specific, that test would let a refused task
keep its grant and launch. It must withdraw for every reason except the transient holds
(which include `not writer`) and `task closed`, which has its own branch.

### 2. Let a cleared hold come back through one human gate

Keep today's fail-closed revoke. Add a recovery step to the gates stage under approved
launch:

- Select intake requests that are `claimed`, or `held` from `claimed`, whose grant is
  `revoked`, that were never submitted, and that have no reservation other than a
  `released` one. Skip dropped notes and skip the step if the journal is unreadable.
- Re-check each one every tick. If it still fails, keep it held with the current reason
  and its original `held_since`, so the 24-hour handoff still applies.
- If it passes, mark it as gate-only, clear its local grant state, return it to
  `claimed`, and stage its own `Launch <bead>?` gate in the same tick.
- Launch and Drop then follow the existing individual-gate path used for `$(...)`
  blocks, including the full re-check when Launch is pressed.

Implementation points:

- Add a `gate_only` integer column (default 0) to `requests` as ledger schema v12.
  Clearing the local grant state keeps harvest's existing gate-backed handling,
  including `launch unproven`. The column stops the bridge from asking core for a grant
  again.
- Add one `Request` property meaning "needs an individual gate": `requires_cmdsub_gate`
  or `gate_only`. Use it where launch code asks that question: `_grant_eligible`,
  `_stage_cmdsub_gates`, `_resume_transient_holds`, and the approved-authority check in
  `answer`. Leave `requires_cmdsub_gate` itself alone, because it is part of the
  reservation's identity.
- Recovery ignores the stored reason, so rows held as `changed` by older code recover
  too. It also picks up a request left `claimed` with a revoked grant after a crash or a
  manual revoke, which today sits forever.
- Check that `handoff.py` status, apply, and revert still accept a request whose journal
  grant is revoked and whose local grant state is empty.

### 3. Document it

Update `docs/dispatch.md`: the hold-reason table, the Revoke section, the Approved
launch section, and the ledger schema notes.

## Not included

- **Automatic relaunch without a click.** That needs core to reopen a revoked grant
  while still honouring a human's revoke, which means changes in `sase-core` and `sase`
  too. One click after a rare hold is a fair price.
- **Deploy ordering.** The `dev-1g` rollout had already planned to pause dispatch first;
  a separate `sase update` that had been waiting since 16:23 pulled the code in early.
- **The failed Rust rebuild in that update.** It did not cause this hold and is tracked
  in `dev-1h`.

## Tests

- Each drift class in `test_each_drift_class_holds_and_launches_nothing` expects its own
  reason.
- Every non-transient reason withdraws a waiting grant and never submits. Cover at least
  public output off, unknown visibility, a moved route, and a changed bead.
- Replay the incident: grant, turn `allow_public` off, harvest (held,
  `public output off`, revoked), turn it back on, tick (one gate), Launch (exactly one
  submit).
- A hold that has not cleared keeps its `held_since` and still reaches triage at 24
  hours.
- A legacy `changed` row, and a `claimed` row with a revoked grant, both recover.
- An unreleased reservation, an earlier submit, or a dropped note blocks recovery.
- Repeated ticks create one gate, never request a new core grant, and survive a crash
  between returning to `claimed` and staging the gate.
- Drop from the recovered gate closes the bead. A v11 ledger migrates to v12.

Run the repository check with `sase tool run check`, then the end-to-end crash suite.

## After it lands

Athena picks this up at Bryan's next `sase update`; agents must not install it. On the
next dispatch tick `sase-22i`, if still held and open, gets a `Launch sase-22i?` gate.

**Check before pressing Launch.** Agent session `1pj` has drafted an epic whose
`scheduler-errors` phase covers `sase-22i`. If that epic is approved, press Drop so two
agents do not fix the same thing. Without this change, `sase-22i` goes to triage around
16:51 on 2026-12-22.

## Finishing the bead

After the commit lands, record the return on `dev-1j` with the commit SHA as evidence,
then close it:

```bash
sase bead return dev-1j -o done \
  -s 'Bridge holds now give the real reason and recover through one Launch gate' \
  -v 'After sase update, a held card names its cause, and once that clears a Launch gate appears within one dispatch tick' \
  -e <commit SHA>
sase bead close dev-1j --note "<what was verified>"
```

The close note should also answer the original question in one or two sentences: the
task never changed; new bridge code ran for about three minutes before its config.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                      | Why                                                       | Uses |
| -------- | ----------------------------- | --------------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.athena.dev-1j | prompt reference @plan:202612/honest_recoverable_holds.md |    1 |
| read-by  | agent:dev-1j--code            | Implement the user-approved honest recoverable holds plan |    1 |

<!-- sase:referenced-by:end -->
