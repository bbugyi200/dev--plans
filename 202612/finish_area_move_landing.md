---
tier: tale
title: Teach the move tool about attachment stores, then close the area move
goal: "The committed move tool also switches bare attachment stores, dev-3w.1 and dev-3w
  are closed, and a fleet agent is ready to switch dev's own clones.

  "
size: small
proposed_by: bbugyi200.apollo.dev-3w.1.land
proposed_with: claude/opus
bead: dev-3w.1
status: done
---

- **PARENT:**
  [202612/move_area_repos_to_bugyi_life.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/move_area_repos_to_bugyi_life.md)
- **BEAD:**
  [dev-3w.1](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-3w/dev-3w.1.md)
- **AGENTS:**
  - [bbugyi200.apollo.dev-3w.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-3w.1.land.md)
- **COMMITS:**
  - [39bdce2](https://github.com/bbugyi200/dev--plans/commit/39bdce27fb750312cd7a7e9702aa7fadd91933fa)
    — docs(plans): mark move_area_repos_to_bugyi_life epic plan done

# Plan: Teach the move tool about attachment stores, then close the area move

All 43 repos are at `bugyi-life`, and six areas are fully switched on all three
machines. One gap is left in the tool, and it has to be fixed before `dev`'s own clones
are switched.

SASE keeps each area's attachments in a bare Git repo, which has no `.git` folder.
`tools/area_move/area_move.py` skips those. The pilot noticed this (`dev-3w.1.4`, note
1), and the switch phase worked around it with a local copy that was never committed.
`dev` has two such stores on each machine, `attachments` and `attachments-private`. With
the committed tool, all six would keep the old owner and `check` would still pass.

I tried the fix below in a scratch folder. All 38 tests passed, and the new assertions
failed against the current tool. Previews of `switch dev` then listed both stores on
every machine with 0 problems.

## 1. Fix the tool

In `git_config_path` in `tools/area_move/area_move.py`, return the top-level config for
a bare repo:

```python
    if not dot_git.is_file():
        # SASE keeps attachment stores as bare repos, with the config at the top.
        bare = (clone / "HEAD").is_file() and (clone / "objects").is_dir()
        return clone / "config" if bare else None
```

Nothing else in the tool changes. Backup, rewrite, check and rollback all start from the
same clone list. SASE's push check refuses bare stores before and after a switch, so
they count as "already broken", not as a failure.

## 2. Cover it in the tests

In `tools/area_move/test_area_move.py`:

- Let `Home.clone` take extra `git clone` arguments. Use it to add a `--bare` clone of
  `gtd--attachments-private` to the hidden clones, saved as `self.store`.
- Make `snapshot()` also read `config` in a folder that holds `HEAD`. The interruption
  and rollback tests then cover the store too.
- Expect 15 clones in the preview test instead of 14.
- In `test_switch_keeps_workspaces_work_and_identity`, assert that the store's origin is
  `bugyi-life/gtd--attachments-private`.

Run the whole file with SASE's Python, as its docstring shows. The repo has no Justfile,
so there is no `just check`. Then run the fixed tool's read-only `switch dev` preview on
athena, apollo and the Mac, and confirm that both stores are listed with 0 problems.
**Do not use `--apply` here.** This work runs in `dev`, so `dev` is busy.

## 3. Close the epic

The land agent has already verified the epic and handled the follow-ups. The results are
in the last note on `dev-3w.1`. Finish in this order:

1. Run `sase bead epic-symbols dev-3w.1`. It listed nothing at review time. If it lists
   an entry now, resolve it first.
2. Record the return on the sponsoring task:

   ```bash
   sase bead return dev-3w -o done \
     -s "All 43 area repos belong to bugyi-life and +<area> launches on all three machines. dev's local clones still use redirects until their own switch." \
     -v "Open github.com/bugyi-life/life signed out to see the README. Launch +gtd on any machine: it starts, and sase project show gtd still says gh_bbugyi200__gtd." \
     -e plan:202612/move_area_repos_to_bugyi_life.md \
     -e research:202612/area_repos_move_to_bugyi_life/area_repos_move_to_bugyi_life__final.md \
     -e file:explicit:5bfbcee49790990a7b4ca1a4
   ```

3. Close the epic with `sase bead close dev-3w.1 --note "<verification>"`. Sum up the
   last note on `dev-3w.1`, then add the tool fix and its test result. Never use
   `--force`.
4. Skip `just symvision`, because the repo has no Justfile.
5. In the epic's plan file, `202612/move_area_repos_to_bugyi_life.md` in the plans
   sidecar, change `status: wip` to `status: done`.
6. Read `dev-3w`. If closing the epic did not close it, run
   `sase bead close dev-3w --note "<what you verified>"`.

None of these steps waits for this work's own commit.

## 4. Ask for the `dev` switch

You already chose this in the epic plan (`dev_switch = one_approval`). Use `/sase_run`
to request one agent with `max_slots` 1 and a `terminal_handoff` continuation. It needs
one approval from you. Fill in this coder's own agent name (`$SASE_AGENT_NAME`), so the
agent starts only after this work has finished and landed:

```text
+fleet
%i(switch-dev-clones)
%w(<this coder's agent name>)
Switch the dev project's local clones to the bugyi-life owner on athena, apollo and the
Mac. This is the last step of plan:202612/move_area_repos_to_bugyi_life.md in the dev
project (decision dev_switch = one_approval). Read that plan's "Rules for every phase"
first. dev's repos and beads are public, so keep paths and raw output out of them.

Open the dev repo with /sase_repo and confirm that git_config_path in
tools/area_move/area_move.py handles bare stores. Copy that file to
~/.local/state/area-move/area_move.py on each machine, and run it with that machine's SASE
Python.

Take one machine at a time:
1. Preview with "switch dev". Go on only if it shows 0 problems and lists both attachment
   stores.
2. From that machine's primary dev checkout, run "switch dev --apply" under
   "sase agent hold run -T 3h --". Connect over SSH even for the local machine, so the hold
   covers dev and not your own project. Use /sase_monitor for the wait.
3. Run "check dev". It must report 0 at the wrong owner and 0 problems. If the switch or
   the check fails, run "rollback dev" under the same kind of hold, stop, and report it.
4. Confirm that the next dev agent on that machine finishes. If none is waiting, request
   one small read-only launch in dev there with /sase_run.

Exit code 75 means dev stayed busy and nothing changed. Leave that machine as it is, go on
to the next, and file a task bead for it with /sase_new_task.

If all three machines are switched, add "dev: gh:bugyi-life/dev" to projects: in chezmoi's
home/dot_config/sase/sase.yml, in sorted order. If any machine is not switched, leave dev
out, because a listed owner that differs from the local remote blocks launches there.
Finish with a note on bead dev-3w that gives the result for each machine.
```

If the request is refused, fix it and submit it again. If you reject it, `dev` keeps
working through GitHub's redirects.

## Done means

- All tests pass, with a bare store in the test home.
- The preview lists both `dev` stores on each machine.
- `dev-3w.1` and `dev-3w` are closed, and the epic's plan file says `status: done`.
- The launch request for the `dev` switch is staged.
