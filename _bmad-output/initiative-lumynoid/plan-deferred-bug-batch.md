---
title: 'Deferred bug batch: setup download failure, lost tool audit, schedule edit zone, stale skill sentence'
type: bugfix
ticket: ''
created: '2026-12-11'
status: built
baseline_revision: '63773f591e532cc987fcacf6d869a3885247ca3f'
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

**Problem:** Four known bugs from `deferred-work.md`:
1. A failed rootfs download in `shell_runtime_setup` throws, so the task fails as SERVER and the user sees a provider-style error.
2. When an approved model-path tool has run but its `ToolResult` write fails, the task fails SERVER with no record of a change that did happen.
3. Editing a schedule seeds and saves in the device zone, not the schedule's stored zone.
4. The skill-index sentence sent to the model says the `/skills` copy is "fresh for each run" and names only `shell_exec`.

**Approach:**
- Make setup return a path-free failed `ToolOutcome`.
- Give the model path the same audit retry the Skills-screen and fallback paths already use.
- Edit in the stored zone.
- Reword the sentence.

## Boundaries & Constraints

**Always:**
- Setup failure text is data-only. It names no host path and no exception message, and ends with "Nothing was installed." Cancellation still propagates.
- Audit retry rule (same as the existing paths): retry the audit write, never the action. The task stays parked (delete blocked) until the result and a SERVER terminal are stored.
- A new schedule still uses the device zone. An edited schedule keeps its stored zone for every kind (Once, Daily, Weekly).
- Owner decision 2026-12-11: the PRoot signal-exit fix is split out to its own story (deferred-work entry).
- Owner decision 2026-12-11: a Sonnet subagent builds; omp `openai-codex/gpt-6.2-sol` (high) reviews.

**Never:**
- No change to how a successful setup, tool call or save behaves.
- No new FailureReason and no new UI.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Setup: bad download | HTTP non-200, size over, SHA-256 mismatch, network IOException, or extraction failure | `ToolOutcome(succeeded=false)` naming the kind of failure; task continues to the model | none thrown |
| Setup: cancelled | task cancelled during download | cancellation propagates as today | n/a |
| Model tool: result write fails once | approved `shell_exec`, first `ToolResult` append throws | the result is stored on retry, then `TaskFailed(SERVER)`; the conversation stays pending until both are stored; the tool runs once | retry with delay |
| Model tool: write reports error but committed | append throws, history has the id | treated as stored, task continues | appendOrConfirm |
| Edit Once in another zone | Once 09:30 Asia/Jakarta, device America/Los_Angeles | form shows 09:30 on the stored date; save keeps `Asia/Jakarta` | none |
| Edit Daily | Daily 07:00 Europe/Berlin on a Jakarta device | saves Daily 07:00 Europe/Berlin | none |
| New schedule | no task | device zone, as today | none |

</frozen-after-approval>

## Code Map

- `userland/.../UserlandRuntime.kt` -- `setupTool.execute` (~281) calls `glibc.installer.install(context.taskId)`.
- `userland/.../Rootfs.kt` -- throws `IOException` for HTTP status (~60), extraction (~95), oversize (~146) and SHA/size mismatch (~152). Keep these messages; map them to fixed outcome text. Do not echo them.
- `core/.../TaskRunner.kt`:
  - the tool loop (~943–952): the model path uses `append(task, result)`; the `model == null` path uses `tryAppendAudit` + `parkActiveTask` + `retryTerminalAudit(task, failedEvent(task, SERVER), result)`. Reuse that branch for both paths.
  - `tryAppendAudit`/`appendOrConfirm` (~620, ~1114) already confirm by id.
- `app/.../ScheduleScreen.kt`:
  - the edit form sets `systemZone` (~552) and `val zoneId = ZoneId.systemDefault().id` (~574);
  - `initialFormValues(task, zone)` (~727);
  - the private `TaskSchedule.zone` getter (~419).
- `core/.../ContextAssembler.kt` -- `SkillIndex.message`, the `canRunShell` sentence (~199–200).
- Tests:
  - `core/.../SkillToolsTest.kt:143` and `SkillInstallationTest.kt:740` pin the old sentence; update them.
  - `SkillInstallationTest.committedInstallRetriesOnlyTheMissingAuditEvents` (~142) is the pattern for a failing `beforeAppend`.
  - `userland/.../PackagePlansTest.kt` and `UserlandToolsTest.kt` have setup fixtures.
  - `app/.../ScheduleSupportTest.kt`.

## Tasks & Acceptance

**Execution:**
- [x] `UserlandRuntime.kt` (+ `Rootfs.kt` only if a typed failure is needed) -- catch `IOException` from install and return a failed outcome. The text is one of: download failed (network or HTTP), archive failed validation (size or checksum), extraction failed. Each ends "Nothing was installed. Try again later." Rethrow `CancellationException`.
- [x] `TaskRunner.kt` -- for an executed call on the model path, write the result with `tryAppendAudit`. On failure, park, retry the result and a SERVER terminal, and return `SliceResult.Recorded`, exactly as the `model == null` branch does.
- [x] `ScheduleScreen.kt` -- add an `internal fun scheduleFormZone(task: ScheduledTask?, system: ZoneId): ZoneId` that returns the stored zone for an edit and the system zone for a new task. Use it for `initialFormValues`, the pickers and `buildTaskSchedule`.
- [x] `ContextAssembler.kt` -- reword to: "Commands run with shell_exec or shell_process_start see each skill's files at /skills/<name>; each command or process gets its own copy, made when it starts, and changes to it are discarded."
- [x] Tests:
  - userland: each setup failure kind gives a failed outcome with no path and installs nothing; cancellation propagates.
  - core: a model-path `ToolResult` write failing once leads to the result being stored, then `TaskFailed(SERVER)`, the conversation pending meanwhile, and the tool executed once.
  - app: `scheduleFormZone` for new, Once and Daily.
  - Update the two sentence pins.

**Acceptance Criteria:**
- Given a broken network, when the user approves runtime setup, then the chat shows the setup step failed and the agent answers from that result, with no "server error".
- Given a model-path tool whose result write fails transiently, then the log shows that tool's result and the task as failed, and the chat cannot be deleted until both are stored.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: pass.
- `./gradlew :app:assembleDebug` then `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.
- `git grep -n "copy is fresh for each run"` -- expected: no match.

**Manual checks:**
- Owner phone check with the next debug APK:
  - turn on airplane mode before approving runtime setup on a fresh install (or clear data): the agent reports the download failed;
  - edit a schedule after changing the phone's time zone: the time and zone stay.

## Implementation Notes

- `Rootfs.kt` gains a typed `RootfsInstallException(RootfsFailure)` with DOWNLOAD, VALIDATION and EXTRACTION. The setup tool maps the kind to fixed text; unclassified IOExceptions (for example directory creation) get the "could not be unpacked" text.
- The download wrapper treats any non-cancellation `Exception` from the transfer as a download failure, because unresolved-host and timeout errors are not always IOExceptions. The setup catch calls `ensureActive()` first, so a cancelled transfer that surfaces as a plain IOException still ends cancelled.
- `scheduleFormZone` falls back to the device zone for a stored zone id it cannot parse. A new-task form now reads the device zone once when it opens.
- The model path now uses `tryAppendAudit` for the result for every executed call, which is the same branch the audit-only path used.
- `git grep "copy is fresh for each run"` still matches the `deferred-work.md` entry that describes this bug; no code or test matches.

## Plan Change Log

## Review Triage Log

**Pass 1 (quick, omp gpt-6.2-sol high), 2026-12-11:** 7 findings: 0 high, 0 medium, 5 low, 2 false. 1 patch, 6 rejected.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | An unreadable staging directory makes `deleteTree` throw `UncheckedIOException` in `finally`, masking the typed failure | low | reject | Needs tar to leave an unreadable directory from the pinned archive, whose checksum was verified first; the cleanup walker predates this change. Unlikely in use, and the fix adds new catch branches. |
| 2 | Disk full during download is blamed on the network; a close error is reported as unpacking | low | patch | `output.write` is inside the DOWNLOAD catch and `use {}` close is outside it. Fix: wrap the whole `use` block and make the text neutral ("did not complete"). |
| 3 | `appendOrConfirm` treats an unreadable stored payload (`TaskEvent.Unknown` with the id) as stored | false | reject | Pre-existing confirm-by-id rule shared by every audit path. The payload was just written by the same serializer, so an unreadable copy of this event is not a reachable state shown here. |
| 4 | Retry test never fails the terminal write, so a deletion-gate regression could pass | low | reject | The gate after a stored result is shared `retryTerminalAudit` code, already covered by `SkillInstallationTest.committedInstallRetriesOnlyTheMissingAuditEvents`; the new test asserts pending during the retry. |
| 5 | Saving normalises a stored offset id ("+00:00" to "Z") | low | reject | The same zone; no change in fire time. Cosmetic id rewrite of tool-made rows only. |
| 6 | Phone check: recurring schedules get their zone rewritten by the timezone-change receiver before edit | false | reject | Plan-edit fix (rejected by rule). The owner check is reworded in the summary to use a one-time schedule. |
| 7 | Airplane mode also cuts the provider, so the agent cannot answer | false | reject | Plan-edit fix (rejected by rule). Unit tests cover all failure kinds; the owner check is reworded in the summary. |
