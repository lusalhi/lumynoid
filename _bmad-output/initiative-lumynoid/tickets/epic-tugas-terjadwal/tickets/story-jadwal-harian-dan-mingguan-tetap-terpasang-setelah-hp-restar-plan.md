---
title: 'Jadwal harian dan mingguan tetap terpasang setelah HP restart'
type: feature
ticket: '2'
created: '2026-12-01'
status: built
baseline_revision: 'dd1d3a5dd21924020d432c9467cb86908f891b88'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - _bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md
  - _bmad-output/initiative-lumynoid/tickets/epic-tugas-terjadwal/epic-tugas-terjadwal.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Only `Once` schedules exist, alarms are lost on reboot, update, clock/timezone change, or exact-alarm permission change, and missed schedules never catch up.

**Approach:** Add `Daily` and `Weekly` local-time schedules (`hour`, `minute`, `zoneId`, and days for `Weekly`) computed on fire, a single reusable `rearmAll` function (shared with 3.6 and 3.7) wired to `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `TIME_SET`, `TIMEZONE_CHANGED`, and exact-alarm permission changes, plus at-most-one catch-up run for missed schedules.

## Boundaries & Constraints

**Always:** Keep `:core` pure Kotlin (AD-1) and Room at v8 (no schema bump; `TaskSchedule` lives in `schedule_json`). Use snake_case `@SerialName` on `Daily`, `Weekly`, and `ScheduleDayOfWeek` checked by `SerialNamePolicyTest`. Keep `ScheduledTask` writes owned by `:scheduler` (AD-5). Never use inexact alarms when exact-alarm permission is denied (C3, AD-24). Add only `RECEIVE_BOOT_COMPLETED` from AD-24 allowlist. Execute catch-up runs via `AgentService` → `TaskRunner.submit` with durable `runKey` dedupe (AD-2, AD-16).

**Never:** No edit/toggle/delete/project-picker UI (3.3), `schedule_*` tools (3.4), approval/failure scheduled notifications (3.5), project-delete cancellation (3.6), paused-on-denied storage or battery/autostart onboarding (3.7), or edits to `1.json`–`8.json`.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| `Daily(hour, minute, zoneId)` or `Weekly(days, hour, minute, zoneId)` | Next fire across DST gap/overlap, zone shift, month-end, or leap year | Returns exact next local wall-clock instant `> afterMillis`; DST gap resolves forward once; DST overlap fires once/day; invalid hour/minute/empty days/bad zone → `InvalidInput` |
| Active `Daily` or `Weekly` schedule fires | `onAlarmFired(id, fireAtMillis)` | Submits `Origin.Scheduled(id)` with `runKey = "$id:$fireAtMillis"`, then under `NonCancellable` persists next future `nextFireAtMillis` and arms exact alarm; stays enabled |
| Enabled schedules; reboot, update, clock or permission change | `rearmAll(updateSystemZone = false)` | If exact alarm allowed: arms every enabled future schedule respecting `targetGate`; if denied: cancels/arms zero alarms without inexact fallback |
| Enabled `Daily`/`Weekly` schedule; timezone changes | `rearmAll(updateSystemZone = true)` | Updates `zoneId` to new system zone, recomputes `nextFireAtMillis` to matching local wall-clock time, persists `schedule_json` + `nextFireAtMillis`, and re-arms |
| Device off across 2+ scheduled times (`nextFireAtMillis <= now`) | `rearmAll` on boot/resume | Emits at most 1 catch-up run (latest missed slot `<= now`), advances & persists `nextFireAtMillis` to next future slot `> now`, and arms future alarm |

</frozen-after-approval>

## Code Map

- `core/…/Ports.kt`, `core/src/test/…/SerialNamePolicyTest.kt`, `TaskRunnerTest.kt` -- `ScheduleDayOfWeek` (`@SerialName("monday")`..`"sunday"`), `TaskSchedule.Daily`, `TaskSchedule.Weekly`, `ScheduledTaskStore.listEnabled()` & `updateSchedule(...)`, `SchedulerPort.rearmAll(...)`, `RearmResult`, `CatchUpRun`.
- `data/…/Dao.kt`, `Repositories.kt`, `PersistenceTest.kt` -- `listEnabled()` and `updateSchedule(...)` on v8 schema without migration; `Daily`/`Weekly` persistence round-trip test.
- `scheduler/…/ScheduleCalculator.kt` (new), `ScheduleManager.kt`, `scheduler/src/test/…/ScheduleCalculatorTest.kt`, `ScheduleManagerTest.kt` -- pure `ScheduleCalculator` (`nextFireAt`, `latestMissedSlot`); `ScheduleManager.create` & `onAlarmFired` (`NonCancellable` post-submit state update + next alarm arming); single reusable `rearmAll(updateSystemZone, targetGate)`; fix `ScheduleManagerTest` insert-cancellation rollback assertion.
- `app/…/AndroidManifest.xml`, `ScheduleLifecycleReceiver.kt` (new), `LumynoidApp.kt`, `AgentService.kt`, `ScheduleScreen.kt`, `ChatViewModel.kt`, `MainActivity.kt`, `strings.xml`, `CrashReportTest.kt`, `ScheduleSupportTest.kt` -- `RECEIVE_BOOT_COMPLETED`, `android:exported="true"` `ScheduleLifecycleReceiver` for all 5 system broadcasts, `goAsync()` re-arm + catch-up handoff (immediate exact-alarm fallback if FGS start blocked), startup reconciliation, and `Daily`/`Weekly` support in `ScheduleScreen`.

## Tasks & Acceptance

**Execution:**
- [x] `core/…/Ports.kt`, `core/src/test/…/SerialNamePolicyTest.kt`, `TaskRunnerTest.kt` -- add `ScheduleDayOfWeek`, `TaskSchedule.Daily`/`Weekly`, `RearmResult`/`CatchUpRun`, and store/port re-arm APIs with serialization tests.
- [x] `data/…/Dao.kt`, `Repositories.kt`, `data/src/test/…/PersistenceTest.kt` -- implement `listEnabled` and `updateSchedule` on v8 DB with `Daily`/`Weekly` round-trip test.
- [x] `scheduler/…/ScheduleCalculator.kt`, `ScheduleManager.kt`, `scheduler/src/test/…/ScheduleCalculatorTest.kt`, `ScheduleManagerTest.kt` -- implement DST/zone/month-end calculator, recurring fire (`NonCancellable`), and single reusable `rearmAll` with max-1 catch-up and `targetGate`; cover all matrix cases on JVM.
- [x] `app/src/main/AndroidManifest.xml`, `ScheduleLifecycleReceiver.kt`, `LumynoidApp.kt`, `AgentService.kt`, `app/src/test/…/CrashReportTest.kt`, `ScheduleSupportTest.kt` -- wire `RECEIVE_BOOT_COMPLETED`, lifecycle receiver for all 5 broadcasts, catch-up FGS handoff (with exact-alarm fallback), and startup re-arm.
- [x] `app/…/ScheduleScreen.kt`, `ChatViewModel.kt`, `MainActivity.kt`, `strings.xml` -- display `Daily`/`Weekly` schedules with next fire time and support selecting `Once`/`Daily`/`Weekly` on the minimal create form.

**Acceptance Criteria:**
- Given an arm64 API 34+ emulator with exact-alarm & notification permissions and a `Daily` schedule, when the emulator reboots or updates via `adb install -r`, then the alarm stays armed and fires on time.
- Given an active `Daily` schedule, when the emulator timezone changes, then the alarm shifts to the matching local wall-clock time.
- Given the emulator is powered off across two fire times, when it boots, then exactly one catch-up run executes and the next future run is armed.

## Implementation Notes

- Added `ScheduleDayOfWeek`, `TaskSchedule.Daily`/`Weekly`, `ScheduleCalculator` (DST gap/overlap, zone shifts, month-end, leap year), two-phase `ScheduleManager.rearmAll` (reusable by 3.6 & 3.7) with max-1 catch-up, `RECEIVE_BOOT_COMPLETED` + `ScheduleLifecycleReceiver` for all 5 system broadcasts, FGS catch-up dispatch with 1s exact-alarm fallback, startup reconciliation, and `Daily`/`Weekly` UI support on `ScheduleScreen` — keeping Room at v8.
- Patched all 4 `quick` review findings: `rearmMutex` + latest-row reload in `onAlarmFired`, two-phase arm-before-persist `rearmAll` with retryable missed `Once`, `"time-zone"` extra + `TimeZone.setDefault(null)` on `ACTION_TIMEZONE_CHANGED`, and cancelling `:catchup` `PendingIntent` in `AndroidAlarmScheduler.cancel`.
- All JVM tests (`:core`, `:llm`, `:scheduler`, `:app`, `:data` migration/dedupe/schedule/FK tests), `AD-1`, `AD-17` (`182 modules checked`), and `check_schema_claims.py` passed; manual emulator API 34+ checks remain before marking Story 3.2 `done`.

## Plan Change Log

## Review Triage Log

- Pass 1 (`quick`): 3 high, 1 medium, 0 low, 0 false, 0 maybe-false.
  - `scheduler/src/main/kotlin/dev/lusalhi/lumynoid/scheduler/ScheduleManager.kt` (`onAlarmFired` vs `rearmAll`) — **high**, **patch**: `onAlarmFired` did not acquire `rearmMutex` and used a stale pre-submit `scheduled` snapshot in its post-submit `NonCancellable` block, racing with `rearmAll(updateSystemZone = true)` and `Once` disable; acquire `rearmMutex` around the post-submit re-read (`store.get(scheduleId)`) + update + arm so it always uses the latest persisted schedule/enabled state.
  - `scheduler/src/main/kotlin/dev/lusalhi/lumynoid/scheduler/ScheduleManager.kt` (`rearmAll`) — **high**, **patch**: mutating `nextFireAtMillis` before `armOrAbort` silently dropped catch-up runs on mid-loop `SecurityException`, and clearing `Once.nextFireAtMillis` to `null` while keeping `enabled = true` permanently wedged missed `Once` schedules if catch-up dispatch failed or process died; use a two-phase `rearmAll` (arm all future alarms before persisting DB changes so `SecurityException` leaves DB intact) and keep missed `Once.nextFireAtMillis` unchanged until `onAlarmFired` disables it (relying on `UNIQUE(run_key)` for idempotency).
  - `app/src/main/kotlin/dev/lusalhi/lumynoid/app/ScheduleLifecycleReceiver.kt`, `LumynoidApp.kt`, `ScheduleManager.kt` — **high**, **patch**: on `ACTION_TIMEZONE_CHANGED`, ignoring the `"time-zone"` extra and relying on `ZoneId.systemDefault()` on `Dispatchers.IO` can read the stale pre-change process `TimeZone` cache; read `"time-zone"` extra (and clear `TimeZone.setDefault(null)` when absent) and pass the validated zone override into `ScheduleManager.rearmAll`.
  - `scheduler/src/main/kotlin/dev/lusalhi/lumynoid/scheduler/AlarmScheduler.kt`, `app/src/main/kotlin/dev/lusalhi/lumynoid/app/LumynoidApp.kt` — **medium**, **patch**: `AndroidAlarmScheduler.cancel(scheduleId)` only canceled the primary `alarmPendingIntent` and left any pending `:catchup` fallback alarm armed; accept `catchUpPendingIntentFor` in `AndroidAlarmScheduler` so `cancel(scheduleId)` cancels both primary and catch-up `PendingIntent`s.

## Design Notes

- **Reusable `rearmAll`:** `rearmAll(updateSystemZone = false, targetGate: suspend (ScheduledTask) -> Boolean = { true }): RearmResult` is one function used by Story 3.2 (boot/update/time/zone/permission), Story 3.6 (active project gate), and Story 3.7 (re-arm on permission grant).
- **Timezone shift:** On `ACTION_TIMEZONE_CHANGED` (`updateSystemZone = true`), `Daily`/`Weekly` update `zoneId` to `ZoneId.systemDefault().id` so local wall-clock time stays consistent.
- **Catch-up FGS safety:** `ScheduleLifecycleReceiver` runs `rearmAll` in `goAsync()` (no FGS needed). Each `CatchUpRun` starts `AgentService` via `startForegroundService`; if background FGS is blocked on `TIME_SET`/`TIMEZONE_CHANGED`, it schedules a 1s exact alarm carrying the missed `fireAtMillis` to trigger under the `AlarmManager` exemption.

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :app:testDebugUnitTest :app:compileProjectsCheckKotlin :data:testDebugUnitTest --tests "*MigrationTest*" --tests "*PersistenceTest.duplicateRunKey*" --tests "*PersistenceTest.scheduledTasks*" --tests "*PersistenceTest.deletingAConversationReferencedByAScheduledTask*"` -- all pass.
- `./gradlew :app:releaseClasspathReport` + `python .github/scripts/check_dependency_policy.py --report app/build/reports/dependency-policy/release-runtime-classpath.json --allowlist config/license-allowlist.txt` -- AD-17 passes.
- `./gradlew -q :core:dependencies --configuration runtimeClasspath` and `python .github/scripts/check_schema_claims.py --base origin/main` -- AD-1 passes and schema stays v8.

**Manual checks:**
- On emulator API 34+: `Daily` survives reboot & `adb install -r`; timezone change shifts local alarm time; power-off across 2 fire times yields 1 catch-up run.
