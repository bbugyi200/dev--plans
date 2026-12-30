---
tier: tale
size: small
title: Ship every playable screen recording
goal:
  A ⌃⌥⇧V recording uploads whenever its capture is playable, however slowly macOS
  started recording, and a recording that really cannot ship says why.
decisions:
  recover_clips:
    ask: Which of the five wrongly rejected clips should be uploaded after the fix?
    choices:
      today: The two from Dec 30 (12:04 and 12:05); the older three stay only on the Mac
      all: All five, including Nov 21, Dec 8, and Dec 19
      none: Upload nothing old; the fix is then proven only on scratch copies
    default: today
    why: The Dec 30 pair are the most recent failures and exercise the real upload path
    answer: none
proposed_by: bbugyi200.athena.dev-4c--review
proposed_with: codex/gpt-6.3-astra
bead: dev-4c
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 14:12:11
status: wip
---

- **BEAD:**
  [dev-4c](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-4c/README.md)

<!-- sase:links:start -->

## Links

| Relation   | Artifact         | Why                         |
| ---------- | ---------------- | --------------------------- |
| implements | [bead:dev-4c][1] | approved plan for this task |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-4c/README.md

<!-- sase:links:end -->

# Ship every playable screen recording

Sponsoring bead: `dev-4c`. All code changes are in the linked `chezmoi` repo.

## What is actually wrong

The five affected recordings were rejected before any upload started.

⌃⌥⇧V runs `macrec`, which hands the finished capture to `macrec_ship`. Its
`finalize_stage` (`home/bin/executable_macrec_ship`) compares the capture's duration
with the wall-clock time since `macrec start`. If the capture is more than 2.0 s
shorter, it marks the session failed with "raw is truncated" and never encodes or
uploads it.

The wrapper sets `started_at` before launching `screencapture` and `ended_at` after it
exits. Launch, startup and shutdown can together account for more than 2 s. The log lets
us estimate startup from the time between recorder launch and SIGINT minus the media
duration. It does not timestamp the first frame.

Evidence from `~/tmp/screencasts/.macrec/macrec.log` on hypnos (Nov 15 to Dec 30). Of
141 non-probe chord stops, 135 passed, five hit the duration check and one Nov 15
recording had a missing or empty raw file. That last failure should still be caught.

| Fact                                              | Value                                 |
| ------------------------------------------------- | ------------------------------------- |
| Recordings rejected as "truncated"                | 5 (Nov 21, Dec 8, Dec 19, two Dec 30) |
| Their gaps                                        | 2.15, 2.49, 2.76, 3.13, 3.41 s        |
| Largest gap that still passed                     | 2.00 s                                |
| Estimated mean / worst start delay                | 0.9 s / 2.7 s                         |
| Real recordings that failed because of ssh or scp | 0                                     |

- All five kept their `raw.mov`, and all five play to the end without a decode error.
- Replaying copies of those five through the current script reproduced 5 of 5 failures.
  With only the tolerance raised, 5 of 5 encoded and reached `done`. (ssh and scp were
  stubbed, so this proves the check is the only blocker, not the network leg.)
- **Retry cannot fix this rejection.** It reruns the same check on the same file. The
  log shows two of the five being retried and failing identically.
- The failure notification points the wrong way. It says "Saved locally:
  ~/tmp/screencasts/NAME.mp4 · Retry from the menu bar", but no MP4 exists yet at that
  stage.

## Why remove the check instead of raising the limit

A large gap cannot distinguish startup delay from lost footage. It can be especially
large on orphan recovery, when `ended_at` is filled in long after capture stopped. Ship
playable footage even if it is shorter than intended. Keep the gap for diagnosis.

Check for actual video as well as metadata. In a local test, a one-second MOV with its
header intact and its media cut short still reported a video stream and a one-second
duration. The copy remux succeeded with no playable video. One successful upload would
then delete `raw.mov`. Checking for one decoded frame catches this case without a second
full decode. It cannot prove that every intended frame was recorded.

## Changes

### 1. `home/bin/executable_macrec_ship`: stop rejecting playable clips

- In `finalize_stage`, delete the wall-clock comparison and its "raw is truncated"
  failure. Delete `DURATION_TOLERANCE` and the `MACREC_SHIP_TOLERANCE` override.
- Keep the existing failures for a missing or empty raw file, no video stream, and an
  unreadable duration.
- Require `perl_ge "$duration" "0.001"` as in `keys_track_stage`. For recorder sessions,
  including retries and recovery, also use the configured FFmpeg when available to check
  for one decoded video frame before encoding. Map `0:v:0` and use
  `-frames:v 1 -abort_on empty_output -f null -` so audio or an empty output cannot
  pass. On zero duration or no decodable frame, fail with `raw has no recorded frames`
  and keep the raw file. Leave imports out of the new decode probe and preserve the
  encoder fallbacks, including raw MOV when FFmpeg is unavailable.
- Keep backfilling `ended_at` when it is missing. `keys_track_stage` needs it.
- Keep measuring the gap, but only log it. Append `gap=<wall - duration>` to the
  existing `finalize …: ok duration=… wall=…` line. Imports log a negative gap; that is
  fine.
- Update the comment above `finalize_stage` to explain why the gap can include recorder
  start and stop latency and must not gate the upload.

Retry needs no change. Once the check is gone, `macrec retry` re-runs finalize and
encode from the kept `raw.mov`.

### 2. Say why, when a recording really cannot ship

In `macrec_ship`, write `status = "failed"` and the corresponding `error` in **one**
`session_set` call on each failure path. Hammerspoon polls session files and can
acknowledge the failure between the current two writes, before it sees the reason.

Keep the failure text identical in Bash `notify_stage` and `M.notification` in
`home/dot_hammerspoon/screen_recording_model.lua`. When a failed session has no
non-empty `mp4` string and has a non-empty `error` string, use `No clip saved: <error>`.
Check the stored field directly. Live captures initially omit `mp4`, imports set it to
`""`, and the display helpers invent a path from `name` in both cases. For this failure
also suppress the Lua `notify_terminal_session` clipboard effect so it cannot copy that
invented path.

In every other failed case keep "Saved locally: … · Retry from the menu bar". This
includes both hosts being unreachable with a saved file, even a fallback MOV in `mp4`.
Preserve titles, subtitles, the `copy_path` field and success behavior.

### 3. Tests

`tests/bash/macrec_ship_test.sh` (drop both `MACREC_SHIP_TOLERANCE` settings):

- Use `make_session`'s 42 s wall time and `FFPROBE_DURATION=38`. The capture ships to
  both hosts, ends `done`, and logs `gap=4.000`. Confirm it fails on the old script
  first with the duration error.
- A session already stored as `failed` with the old "raw is truncated" error and its raw
  file still present reaches `done` through `--retry` with the same 4 s gap and `error`
  cleared.
- Separately test unreadable duration, zero duration, and positive duration with no
  decodable frame. Each fails, keeps `raw.mov`, and never calls scp. Teach the FFmpeg
  stub to handle the null output probe before it tries to write its last argument. Keep
  the fallback tests green. Exercise the probe on real valid and damaged media when
  FFmpeg is installed.
- Extend `test_truncated_raw_fails_with_raw_kept` and
  `test_both_hosts_down_fails_and_keeps_raw`. Check the exact last argument in
  `osascript.args` against the same two bodies used in the Lua tests below.

In `tests/hammerspoon/screen_recording_model_spec.lua`, exercise both omitted and empty
`mp4` with a session name, and a saved file with a non-empty upload error. Use the Bash
fixture's basename. Assert the exact bodies in both suites.

- `No clip saved: raw has no video stream (truncated capture)`
- `Saved locally: ~/tmp/screencasts/20261115_142233.mp4 · Retry from the menu bar`

In the Lua reducer test, give the failed capture matching clipboard counts and verify it
emits a notification without a `copy_path` effect. Keep existing saved-path tests.

### 4. `README.md`, "Region screen recording"

Next to the paragraph on failed uploads, explain that a slow start no longer blocks a
playable capture, that `gap=` in `macrec.log` records the timing difference, and that a
failure without a clip names its reason. Follow `public_research_links.md` and retain
the adjacent links to the recording studies.

The fleet runbook (`mac/screen-recording-2026-11.md`) never mentions the 2 s limit, so
it needs no edit.

## Verify before committing

Run `git diff --check` and `just check` in the linked chezmoi checkout. Use the
Justfile's order because both the Neovim and Hammerspoon suites enable coverage in the
same directory via `.busted`. Also run `just test-hammerspoon-lua54` if `lua5.4` is
installed.

## Deploy, prove, and close

The host commits only after the coding turn ends. Deployment and verification must run
after that commit lands.

1. Stage the step 2 command with `/sase_monitor` using `-s DEPLOYING -S DEPLOYED` and
   `--next` for steps 3–5. Pass along the approved `recover_clips` choice and SHA-256
   hashes of the two tested source files. Wait for **Staged**, then explicitly submit
   the chezmoi `commit` through `/sase_final` with `bead_action: "keep"`, even if the
   default is to carry the edits uncommitted. End the coding turn there.
2. The monitor runs the required `chezmoi update -a --force` on athena first so an
   offline Mac cannot prevent the local apply. Then, over SSH on hypnos, require
   `~/bin/macrec status --json` to succeed and report an explicit `active: null`
   immediately before `/opt/homebrew/bin/chezmoi update -a --force`. A full apply
   restarts Hammerspoon when this Lua file changes. Stop on any failed check or apply.
3. The follow-up must check the monitor result, including on failure or timeout.
   Identify the landed chezmoi commit, verify its two file hashes against the tested
   hashes and the installed `~/bin/macrec_ship` and
   `~/.hammerspoon/screen_recording_model.lua` on hypnos, and confirm Hammerspoon is
   running. Only proceed after successful deployment and verification.
4. For `today` or `all`, run `~/bin/macrec retry <session id>` over SSH on hypnos only
   for the selected rows still awaiting recovery. Dismissal does not block retry.
   Inspect each `~/tmp/screencasts/.macrec/sessions/<id>/session.json` directly. Retry
   prints only a summary, status lists just the ten newest sessions, and `done` alone
   means at least one host succeeded. Require `done`, `athena: ok` and `apollo: ok` (or
   `skipped` for low disk). Verify a nonempty MP4 on athena using the actual basename
   from `mp4`.

   | Clip              | Session id                             | Choice         |
   | ----------------- | -------------------------------------- | -------------- |
   | `20261230_120421` | `eb29431c-8032-4845-9fc7-5c46b6e9a2b3` | `today`, `all` |
   | `20261230_120543` | `6e39b4a9-94da-4f76-ba66-eca4c2d1096c` | `today`, `all` |
   | `20261219_095749` | `98b9eacc-15ba-46e9-a385-5b819c39686b` | `all`          |
   | `20261208_124227` | `6fb7a5c3-6bf2-4beb-a088-1d94d377e778` | `all`          |
   | `20261121_124406` | `7856cbb7-05c6-4360-bc23-72945051abc3` | `all`          |

   A successful retry removes that session's `raw.mov`, `keys.jsonl` and `keys.vtt`. The
   MP4 stays on the Mac. `svid_fetch` sorts by the timestamp in the name, so recovered
   clips do not displace the newest one for `#svid`.

   > [!decision] recover_clips = none Keep the recordings on hypnos. Copy just
   > `session.json` and `raw.mov` for the two Dec 30 failures into the corresponding
   > session directories under a private scratch `HOME` on the Mac. Run the installed
   > `macrec_ship` by absolute path with that `HOME`,
   > `--session <id> --retry --no-notify` and explicit local `SSH_BIN` and `SCP_BIN`
   > stubs that simulate successful hosts, including the free-space response. Verify
   > both scratch sessions reach `done` with playable outputs, then remove the scratch
   > directory. Never retry a real session in this branch.

5. Only after the chosen verification passes, record
   `sase bead return dev-4c -o done -s "<summary>" -v "<how to check>" -e <chezmoi-sha>`.
   On success run `sase bead close dev-4c --note "<what you verified>"`. If SASE reports
   a changed bead, read it again before continuing. For Bryan's check, suggest recording
   a clip with ⌃⌥⇧V while the Mac is busy and seeing "Recording uploaded".

If hypnos is unreachable or busy, or verification is incomplete, keep the bead open and
report exactly what remains.

## Out of scope

Both were found while measuring and neither blocks an upload. File each with
`/sase_new_task`:

- **The recording frame can appear before capture begins.** `macrec start` reports ready
  once the process has survived for a second. The Nov 21 timings suggest the frame could
  have appeared about 1.6 s before capture began, risking lost opening actions.
- **Keystroke subtitles can run early.** `keys_track_stage` assumes the video ends at
  `ended_at`, which includes the time spent closing the file. That is usually about 0.15
  s, but it was 1.5 s for `20261230_120543`, so that recovered clip's subtitles could be
  early by about that much.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                      | Why                                                                  | Uses |
| -------- | ----------------------------- | -------------------------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.athena.dev-4c | prompt reference @plan:202612/macrec_slow_start_uploads.md           |    1 |
| read-by  | agent:dev-4c--1               | Need exact approved plan steps for deploy and verification of dev-4c |    1 |
| read-by  | agent:dev-4c--code            | Read approved plan to implement macrec slow start uploads fix        |    1 |

<!-- sase:referenced-by:end -->
