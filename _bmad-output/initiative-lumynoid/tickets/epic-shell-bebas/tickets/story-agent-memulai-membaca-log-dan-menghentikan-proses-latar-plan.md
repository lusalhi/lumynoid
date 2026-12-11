---
title: 'Agent starts, reads logs of, and stops background processes'
type: feature
ticket: '2'
created: '2026-12-10'
status: done
baseline_revision: '285745a06ebb506bd7a43f9b7f8985bdfa95e6c2'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md#ad-29--shell-bebas-dan-proses-latar'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** `shell_exec` waits for its command and kills it at the end of the call, so the agent cannot keep a dev server, watcher or other long-running program alive after its turn ends.

**Approach:** Add `BackgroundProcessPort` in `:core` and an in-memory registry in `:userland`. The agent gets four tools: `shell_process_start`, `shell_process_logs`, `shell_process_list` and `shell_process_stop`. Each process runs as its own supervised PRoot session that is not tied to any task. `AgentService` stays foreground with a renewed wake lock while any process is RUNNING, and its single notification carries a process count and a Stop all action (AD-29).

## Boundaries & Constraints

**Always:**
- Start uses the same guest as `shell_exec`: `bash --noprofile --norc -c`, `runEnvironment`, HOME, `/workspace`. It takes the root through `PackagePlans.withShellRoot` and holds the lock only for resolving the root and launching the process.
- Each process gets its own `/tmp` and `/skills` copy, keyed by processId, under roots separate from the per-task ones. They are deleted when the process ends and swept at start (main process only). `UserlandProcesses.release(taskId)`, `AWAITING_APPROVAL` and `TaskRunner.cancel` never touch a background session.
- Status is `RUNNING | EXITED(code) | STOPPED(reason)`. The reason is one of `AGENT`, `USER`, `CHAT_DELETED`, `PROJECT_DELETED` or `KILLED_BY_SYSTEM`. `KILLED_BY_SYSTEM` means a signal death (exit ≥ 128) with no stop request; any other end on its own is `EXITED(code)`.
- The limit is 5 RUNNING processes for the whole app, checked and reserved atomically. `port` (1–65535) is optional, and a port already declared by another RUNNING process is refused.
- Log: stdout and stderr go to one capped file per process in the cache. The file keeps the last 1 MiB, and offsets are absolute byte offsets. `shell_process_logs` returns at most 32 KiB from `offset` (no offset: the last 32 KiB). The result carries `nextOffset` and `droppedBefore`, never starts or ends inside a UTF-8 character, and has host paths redacted.
- Stop: SIGTERM goes to the process group, then SIGKILL after 5 s. The supervisor learns one control byte: a byte means SIGTERM the group and keep watching. EOF still means SIGKILL and reap, which keeps `shell_exec` and app death unchanged. PRoot ignores SIGTERM (`event.c`), so the signal reaches the tracees.
- Cancel during `shell_process_start`: on `CancellationException`, kill the process under `NonCancellable`, drop its entry, then rethrow.
- Tools see only processes of `context.conversationId`. Risk: start is `DESTRUCTIVE` (DENIED if malformed), logs and list are `READ_ONLY`, stop is `LOCAL_WRITE`. All four are interactive only; scheduled tasks never get them (already filtered in `ToolRegistry`).
- `AgentService` (FGS):
  - Foreground while a task is running or a process is RUNNING, with the wake lock re-acquired before its 60-minute timeout.
  - One notification: channel `task_running` plus a process-count line while a task runs, otherwise a new `background_process` channel (low).
  - Stop all is an explicit `FLAG_IMMUTABLE` service intent that calls `stopAll(USER)`.
- `userland == null` (non-arm64) gives an empty port.
- Change the manifest FGS subtype text to mention background processes the user started through the agent.
- Decision (owner, 2026-12-10): the memory-kill notice shows only when background processes were RUNNING. The registry keeps `ActivityManager.setProcessStateSummary` (API 30+) set to the RUNNING count. At start, the newest `REASON_LOW_MEMORY` exit whose count is > 0 and that is newer than the last one handled (prefs) shows a dismissible banner: "Android closed Lumynoid to free memory. N background processes were stopped." Below API 30 there is no notice.

**Never:**
- No process list screen, no chat or project delete cleanup, no per-chat grant, no server preview (stories 11.3–11.5). This story only provides `stopFor` and `stopAll` for them.
- No restart, no time limit, no recovery at app start, no persistence of the registry.
- No parsing of the command text: the card is the control (C8).
- Nothing new in `TaskRunner` beyond what cancel needs (that lives in the tool).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Start ok | `npm run dev`, port 5173, approved | processId, RUNNING, first output collected within 2 s | none |
| Early exit | command exits within 2 s | EXITED(code) and its log in the result | succeeded=false when code≠0 |
| Sixth start | 5 RUNNING anywhere | refused, nothing started; message names the limit | succeeded=false |
| Port taken | port declared by another RUNNING process | refused before launch | succeeded=false |
| Turn ends | task done, released, or awaiting approval | process keeps running, log keeps growing | none |
| Logs | offset 0 after 3 MiB written | `droppedBefore`>0, text from `droppedBefore`, ≤32 KiB | none |
| Other chat | processId of another conversation | "no such process" | succeeded=false |
| Stop | `shell_process_stop` | SIGTERM, SIGKILL at 5 s; STOPPED(AGENT) | stopping a stopped process is a no-op success |
| Stop all | notification action | every RUNNING process becomes STOPPED(USER); FGS drops if idle | none |
| Cancel in start | task cancelled before ToolResult | process killed, no entry left | rethrow |
| System kill | process dies by signal, unrequested | STOPPED(KILLED_BY_SYSTEM) | none |
| No env / no base | as `shell_exec` | same messages, nothing started | succeeded=false |

</frozen-after-approval>

## Code Map

- `tools/userland/supervisor.c` -- control loop: `poll` on stdin. Add a "one byte → `kill(-child, SIGTERM)`, keep watching" path. EOF and errors still go to `reap_tree` (SIGKILL). Built by `build-native.sh` via `:userland:buildUserlandNative`.
- `userland/.../UserlandProcesses.kt` -- `Session`, `start`, `release(taskId)`, and the `active` map keyed by taskId. Add a detached start that is not in `active`. Its handle exposes the output stream, `terminate()` (writes the byte), `kill()` (closes stdin and waits), and exit waiting.
- `userland/.../UserlandRuntime.kt` -- `launchGuest` and `startGlibcGuest` (they take a `ToolContext` only for its taskId), `tools()`, `release()`, `sweepScratch()`, `create()`, and `redactHostPaths` (add the new roots). Expose the port for `:app`.
- `userland/.../ShellExec.kt` -- reuse `runEnvironment`, `ARGV_PREFIX`, `HOME_GUEST`, `directoryProblem` and parse rules, plus `ShellTempFolders` (generalise the key or add a second root), `SETUP_REQUIRED`, `DAMAGED` and `NOT_RUN`. Card constant pattern `SHELL_EXEC_CARD`.
- `userland/.../SkillWorkingCopies.kt` -- `prepare(taskId)`, `release` and `sweep` work by id; use a separate root for process copies.
- `userland/.../PackagePlans.kt:471-509` -- `tools()` registers the shell tool, and `withShellRoot` holds the env lock.
- `core/.../Ports.kt` -- put `BackgroundProcessPort` and its types beside `ApprovalPort`.
- `core/.../Tool.kt:160` -- the Scheduled filter already hides `shell_process_` names. Keep it.
- `app/.../AgentService.kt` -- `combine(...)` → `updateForeground`; `enterForeground` returns early when already foreground, so the wake lock is never renewed; `buildNotification`; `createChannel`.
- `app/.../LumynoidApp.kt:91,147` -- `userland` is nullable. Add the `backgroundProcesses` port to `AppGraph`.
- `app/.../MainActivity.kt:149-170` -- the `CrashBanner` pattern, for the memory-kill notice.
- `app/.../ToolCards.kt`, `CardFields.kt`, `strings.xml` -- card keys, titles, icons, risk line, summary fields. Invisible-character escaping is keyed on the field name `command`, so name the start field `command`. `ChatDesignTest` checks `TOOL_CARD_KEYS`.
- `app/src/main/AndroidManifest.xml:85-87` -- the `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` text.
- Tests: `ShellExecTest` and `UserlandToolsTest` (fake `UserlandProcesses(Path.of("/nonexistent"))`), `ChatDesignTest`, `ToolCardsTest`.

## Tasks & Acceptance

**Execution:**
- [x] `tools/userland/supervisor.c` -- add the TERM byte path; leave EOF behaviour as it is.
- [x] `core/.../Ports.kt` -- add `BackgroundProcessPort` (`processes: StateFlow<List<BackgroundProcess>>`, `stop(processId, reason)`, `stopAll(reason)`, `stopFor(conversationId, reason)`), `BackgroundProcess`, `ProcessStatus` and `StopReason`, plus an empty implementation.
- [x] `userland/.../BackgroundProcesses.kt` (new) -- the registry (Mutex, limit, ports, status mapping, stop cycle, per-process tmp, skills and log cleanup); `ProcessLog` (capped file, absolute offsets, UTF-8-safe reads); the four tools with strict schemas and `describe` (key `shell_process_start` with `command`, `directory`, `port` and `project`/`workspace`; the other tools carry `processId`). The launcher sits behind a small interface so tests use fakes.
- [x] `userland/.../UserlandProcesses.kt`, `UserlandRuntime.kt`, `PackagePlans.kt`, `SkillWorkingCopies.kt`, `ShellExec.kt` -- wire the detached start, the process roots, the sweep and the redaction; register the tools for interactive tasks; expose the port.
- [x] `app/.../LumynoidApp.kt`, `AgentService.kt`, `AndroidManifest.xml`, `strings.xml` -- add the port to the graph; foreground and wake lock while a process is RUNNING, renewed every 50 minutes; `background_process` channel; process-count line (plurals); Stop all action handled in `onStartCommand`; subtype text.
- [x] `app/.../LumynoidApp.kt`, `MainActivity.kt` (+ small pure helper) -- keep the process state summary in step with the RUNNING count; at start, show the memory-kill banner as in Always. The exit-record decision is a pure function with a unit test.
- [x] `app/.../ToolCards.kt`, `CardFields.kt`, `strings.xml` -- titles, icons and risk for the four tools ("Start a background command", "Read process log", "List background processes", "Stop a background process"); summary fields for start.
- [x] Tests -- `BackgroundProcessesTest`: every matrix row except FGS, plus log wrap and UTF-8 offsets, per-conversation visibility, stop idempotence, and that `release(taskId)` leaves the process alone. Add an `AgentService` foreground decision test if the logic is extracted into a pure function. Update `ChatDesignTest` and `ToolCardsTest`.

**Acceptance Criteria:**
- Given an interactive task, when the registry snapshot is taken, then it holds the four `shell_process_*` tools, and a scheduled task's snapshot holds none.
- Given a RUNNING process and no task, when the screen is off, then the FGS notification shows the process count and Stop all, and Stop all ends every process and the foreground state.
- Given the build, when the unit tests, the 3 debug APK builds and verify-apk run, then they pass.

## Implementation Notes

**Built by** a Sonnet subagent. **Reviewed by** a Claude subagent; omp was not used. This was the owner's choice on 2026-12-10. The build stopped twice: once on a usage limit and once when the disk filled up (Waydroid syslog spam). It resumed from saved work both times.

**Shape:**
- New files:
  - `BackgroundProcesses.kt`: the registry and the port.
  - `BackgroundProcessTools.kt`: the four tools.
  - `ProcessLog.kt`: the 1 MiB ring file with absolute offsets.
  - `BackgroundProcessNotices.kt` in `:app`: pure helpers for the foreground plan and the memory-kill decision.
- `UserlandProcesses.startDetached` returns a `DetachedProcess` that is not tracked per task.
- Process roots live under `cache/userland/process-skills`, `process-tmp` and `process-logs`.

**Deviations:**
- The start tool waits until the process exits, or prints and then goes quiet for 300 ms, for at most 2 s.
- A reservation that is stopped while its start is still pending is stopped right after launch (review #1). `stopAll` does not wait for that late process.

**Not run on a device:** the supervisor's TERM byte under PRoot, `npm run dev` after the turn ends, the FGS notification and Stop all, the memory-kill banner, and the AD-29 assumptions. All of these go into the owner's phone check at the end of Epic 11.

## Plan Change Log

## Review Triage Log

**Pass 1 (quick lens: a Claude subagent, owner's choice; no omp).** 11 findings: 0 high, 2 medium, 8 low, 1 false. Patched: 5. Rejected: 6.

1. **medium, patch.** `BackgroundProcesses.stopMatching` only sees entries. A start that holds a reservation (waiting on the env lock or copying /skills) launches after `stopAll` or `stopFor` returns and becomes RUNNING. That breaks AC 2 (Stop all ends every process). Fix: mark matching reservations, then stop the entry right after launch.
2. **low, reject.** `ProcessLogsTool` does not catch an IOException from `log.read`. The log disappears only if the cache is cleared while the app runs. That is unlikely in everyday use, and the fix adds a guard.
3. **low, patch.** `ProcessStartTool.execute` sets `kept = true` before `outcomeOf` reads the log. A read failure would then say "No process was started" while the process runs. Fix: reorder the two steps, so a failed read discards the process.
4. **low, reject.** A partial UTF-8 character at the very end of a log that no longer grows is never returned, and `nextOffset` stays put. This shows up only for binary output or a process killed mid-character. Nothing is lost that the agent needs, and the fix adds a branch.
5. **low, reject.** Redaction runs per chunk, so a host path split across a 32 KiB window boundary is not redacted. Guest processes see guest paths. Host paths appear only in PRoot diagnostics, and one would have to land on a boundary, so this is rare. The fix is not trivial.
6. **low, reject.** `prepareBinds` creates `.lumynoid/home` and copies the skills before `withShellRoot`, even when setup is required. This order keeps the copy outside the env lock, which AD-29 wants. The copies are cleaned up in `finally`, and an empty home folder does no harm.
7. **medium, patch.** `AgentService` runs its wake-lock renewal even when `startForeground` failed, so the lock could be held with no notification for as long as processes run. AD-29 exists to prevent exactly that. Fix: renew only while foreground.
8. **low, reject.** The memory-kill read (one binder call plus a prefs read) runs on the main thread at first composition. It happens once per process and costs little. Moving it off the main thread needs a coroutine and loading state.
9. **false.** An exit code of 128 or more with no stop request becomes `KILLED_BY_SYSTEM`. That is the frozen rule in Boundaries (Always). The supervisor cannot tell `exit 130` from SIGINT.
10. **low, patch.** `BackgroundProcessesTest` has a concurrent-limit test that never reaches the limit: the port check caps it first. Fix the test.
11. **low, patch.** `BackgroundProcessesTest.aRejectedRequestReservesNothing` ends with `assertNotEquals(0, 1)`, which checks nothing.


## Design Notes

Supervisor protocol: `shell_exec` closes stdin, which is EOF, which means SIGKILL. Background stop writes one byte (SIGTERM to the group), waits up to 5 s for exit, then closes stdin (SIGKILL and reap). App death closes the pipe, so every background process dies with the app (AD-29). A drain coroutine must read stdout for the whole life of the process, or the process blocks on a full pipe.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: all pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success (rebuilds the supervisor).
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.

**Manual checks:**
- Owner phone check at the end of Epic 11 (CI debug APK), using the ticket's verify steps:
  - `npm run dev` keeps running after the turn ends.
  - The agent reads its log in the next turn.
  - A sixth process is refused.
  - A global install while the server runs does not kill it.
  - Stop all from the notification stops the whole tree.
  - Record the OS process count and memory with 3 dev servers running. This tests the AD-29 assumptions, and the limit of 5 is lowered if it fails.

**Result (2026-12-11):** the owner ran these checks on the CI debug APK from run 48708412245 and reported that they pass. No per-check details were recorded. The process count and memory with 3 dev servers were not recorded, so the limit of 5 stays as AD-29 set it.
