---
title: 'PRoot reports the main command''s exit status, including death by signal'
type: bugfix
ticket: ''
created: '2026-12-11'
status: built
baseline_revision: 'f757bc08b691cd8b9375648760ed0bcd581097d4'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The pinned PRoot (termux 52d65a4) exits with `last_exit_status`, the status of whichever tracee *exited normally last*. A tracee killed by a signal never updates it. So `shell_exec` can report a crashed command as exit 0 / success (`sh -c 'true & wait; kill -SEGV $$'` gives 0). Likewise, a background child that exits after the main command overrides the main command's code (`(sleep 1; exit 0) & exit 3` gives 0).

**Approach:** Extend `tools/userland/proot-exitkill.patch` so PRoot's exit status comes only from the first tracee (vpid 1, the command the app started):
- normal exit: `WEXITSTATUS`
- killed by a signal: `128 + WTERMSIG`, the same convention `supervisor.c` already uses for PRoot itself

Other tracees no longer change it.

## Boundaries & Constraints

**Always:**
- Keep the existing EXITKILL hunks of the patch unchanged; add the new hunk(s) to the same patch file.
- The PRoot revision and its SHA-256 pins in `build-native.sh` stay the same. Only the patch changes, and the native provenance records it as today.
- A command that exits normally reports the same code as before when no child outlives it.
- Owner decision 2026-12-11: split from the deferred bug batch as its own story.
- Owner decision 2026-12-11: a Sonnet subagent builds; omp `openai-codex/gpt-6.2-sol` (high) reviews. No push and no CI APK without asking; a local build for the redroid run is fine.

**Never:**
- No change to `supervisor.c` or to how the app maps exit codes to success.
- No other PRoot behaviour change; no PRoot version bump.

## I/O & Edge-Case Matrix

| Scenario | Guest command (`/bin/sh -c`) | Expected exit code | Notes |
|----------|------------------------------|--------------------|-------|
| Normal exit | `exit 0` / `exit 9` | 0 / 9 | as before |
| Killed by signal after a child exited 0 | `true & wait; kill -SEGV $$` | 139 | was 0 |
| Killed by TERM | `kill -TERM $$` | 143 | |
| Child outlives a failing main command | `(sleep 1; exit 0) & exit 3` | 3 | was 0 |
| Main succeeds, child fails | `(exit 5) & wait; exit 0` | 0 | the shell's own code |

</frozen-after-approval>

## Code Map

- `tools/userland/proot-exitkill.patch` -- applied with `patch -p1` by `build-native.sh:63` against `src/tracee/event.c`. Today it adds `PTRACE_O_EXITKILL` (three hunks).
- PRoot `src/tracee/event.c` (pinned zip in `userland/build/userland/native/sources/`, or fetched by `build-native.sh`):
  - `static int last_exit_status = -1;` (~267), returned by `event_loop()` (~460), and `cli.c:505` does `exit(event_loop())`;
  - `handle_tracee_event`: `WIFEXITED` sets it (~505); `WIFSIGNALED` (~511) does not;
  - `tracee->vpid` is 1 for the first tracee (`tracee.c:211,230`).
- `tools/userland/supervisor.c:64-65` -- maps PRoot's own status (`128 + WTERMSIG` for a signal); unchanged.
- `userland/build.gradle.kts:19` -- the patch is an input of the native build task, so editing it rebuilds PRoot.
- `userland/src/checks/.../UserlandChecks.kt`:
  - `normalExitFailureAndDeadlineReapDescendantsBeforeNextTask` (~173) checks exit codes through `forkingTool`;
  - `skillWorkingCopy...` (~1138) shows the direct `startWorkspaceGuest(... "/bin/sh", "-c", script ...)` pattern;
  - device checks run through `UserlandInstrumentedTest` (`@Test` + `runCheck`).

## Tasks & Acceptance

**Execution:**
- [ ] `tools/userland/proot-exitkill.patch` -- add hunks to `event.c`: a `static int root_exit_status = -1;`; in `WIFEXITED`/`WIFSIGNALED`, when `tracee->vpid == 1`, set it to `WEXITSTATUS` or `128 + WTERMSIG`; `event_loop()` returns it. Keep upstream's `last_exit_status` VERBOSE log. Check the patch applies cleanly to the pinned zip (`patch --dry-run -p1`).
- [ ] `UserlandChecks.kt` + `UserlandInstrumentedTest.kt` -- add one device check that runs each matrix row through the guest and asserts the code. Register it as an `@Test`.
- [ ] Rebuild native and the debug + androidTest APKs. Run the new check and `normalExitFailureAndDeadlineReapDescendantsBeforeNextTask` on the redroid arm64 container (`adb connect 127.0.0.1:5555`). If redroid cannot run them, say so in Implementation Notes and leave them to the owner's phone.

**Acceptance Criteria:**
- Given a guest command that crashes by a signal, when it ends, then `shell_exec` reports a non-zero exit code and `succeeded = false`.
- Given the existing device checks for exit codes, then they still pass.

## Verification

**Commands:**
- `cd <pinned proot unzip> && patch --dry-run -p1 < tools/userland/proot-exitkill.patch` -- expected: applies cleanly.
- `./gradlew :userland:testDebugUnitTest :app:assembleDebug :userland:assembleDebugAndroidTest` -- expected: pass (native rebuild included).
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.
- On redroid: the new exit-status check and `normalExitFailureAndDeadlineReapDescendantsBeforeNextTask` -- expected: pass.

**Manual checks:**
- Owner phone check with the next debug APK: ask the agent to run `sh -c 'kill -SEGV $$'`; the card shows a failed command, exit 139.

## Implementation Notes

- Patch: added `root_exit_status` (init -1) to `event.c`; set only when `tracee->vpid == 1` on `WIFEXITED` (`WEXITSTATUS`) and `WIFSIGNALED` (`128 + WTERMSIG`); `event_loop()` returns it. Existing EXITKILL hunks unchanged (only their line offsets moved). `patch --dry-run -p1` clean against the pinned zip.
- Check: `UserlandChecks.rootCommandExitStatusIgnoresOtherTracees` + `@Test` of the same name, one run per matrix row.
- redroid: adbd was offline and the package service crashed on install; `docker restart redroid` (data volume persists) fixed it. New check and `normalExitFailureAndDeadlineReapDescendantsBeforeNextTask` pass with the new PRoot; the new check fails with the old patch (`true & wait; kill -SEGV $$` gave 0, not 139).
- Full userland suite on redroid: `alteredArchiveAndCancelledTransferLeaveNoInstallAndCanRetry` and `languagePackagesStayInTheirWorkspaceOrAreSharedUntilRemoved` fail the same way with the old patch, so they are not from this change (not investigated).

## Plan Change Log

## Review Triage Log

**Pass 1 (quick, omp gpt-6.2-sol high), 2026-12-11:** 4 findings: 0 high, 0 medium, 3 low, 1 false. 1 patch, 3 rejected.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | The "(sleep 1; exit 0) & exit 3" row cannot catch the old bug, because `--kill-on-exit` SIGKILLs the child when the shell exits | low | reject | True: with `--kill-on-exit` (`UserlandRuntime.kt:232`) a child cannot exit normally after the main command in production either, so the row only pins the expected code. The SEGV row is the one that fails on the old patch (verified by the builder). |
| 2 | The device check starts `/bin/sh` directly, not through `ShellExecTool` | low | reject | `ShellExecTool` maps `exitCode != 0` to `succeeded = false` (`ShellExec.kt:254–258`), and `ShellExecTest` already covers that mapping; the check proves the native exit code it feeds. |
| 3 | The last EXITKILL hunk's context changed | false | reject | The regenerated hunk applies to the same lines; applying the patch to the pinned zip gives the same SIGSTOP block as before (checked). |
| 4 | The `event_loop()` comment still says "last terminated program" | low | patch | Patch regenerated with the comment describing the first tracee's status; native rebuilt; redroid checks re-run. |
