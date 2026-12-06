---
title: 'Tugas sekali dari layar jadwal berjalan saat app tertutup'
type: feature
ticket: '1'
created: '2026-12-01'
status: built
baseline_revision: 'd1f95a20ab47f04a9ee433eaa1db612122243254'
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

**Problem:** Users cannot schedule an AI task to run while the app is closed; there is no `:scheduler` module, schedule persistence, exact-alarm execution path, or result notification.

**Approach:** Build the Story 3.1 tracer: add `:scheduler` with `SchedulerPort.create` (optional project target; form uses none), Room `7 -> 8` migration (`scheduled_task` + `task.run_key` dedupe), exact-alarm → `AgentService` (FGS) → `TaskRunner.submit`, result notification opening the result conversation, and a minimal `Once` form gated on exact-alarm permission.

## Boundaries & Constraints

**Always:** Keep `:core` pure Kotlin (AD-1). Execute scheduled runs only via `AgentService` (FGS `specialUse`) → `TaskRunner.submit` with `Origin.Scheduled(scheduleId)` and durable `runKey` dedupe (AD-2, AD-16). Keep `ScheduledTask` writes owned by `:scheduler` via a `:core` store port in `:data` (AD-5, AD-19). Use explicit `MIGRATION_7_8` + exported `8.json`, snake_case `@SerialName`, English `strings.xml`, explicit `FLAG_IMMUTABLE` `PendingIntent`s (AD-10), and only `SCHEDULE_EXACT_ALARM` from AD-24.

**Never:** No `Daily`/`Weekly` or boot/time/package re-arming (3.2), full edit/toggle/delete/project-picker UI or result-chat delete guard (3.3), `schedule_*` tools (3.4), approval/failure notifications (3.5), project-delete cancellation (3.6), paused-on-denied storage or battery/autostart onboarding (3.7), inexact alarms, or edits to `1.json`–`7.json`.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| Exact alarm allowed, non-blank prompt, future time, `projectId = null` | `SchedulerPort.create` | Creates result chat, saves `ScheduledTask`, arms exact alarm (`Created`); blank prompt or non-future time returns `InvalidInput` with no writes |
| Exact alarm denied (API 31+) | User taps Save | Nothing saved (`ExactAlarmPermissionRequired`); form offers exact-alarm Settings button |
| Active `Once` schedule, app closed & screen off | Alarm fires `(scheduleId, fireAtMillis)` | Receiver starts `AgentService` FGS → `TaskRunner.submit` (`Origin.Scheduled`, `runKey = "$scheduleId:$fireAtMillis"`); disables `Once` row; posts `task_result` notification opening result chat |
| Same `runKey` submitted again (same or new process) | Duplicate fire / restart replay | `UNIQUE(run_key)` rejects insert; `submit` returns `null`; zero duplicate events/LLM calls; FGS stops if idle |
| v7 Room DB with rows | `MIGRATION_7_8` runs | v7 rows preserved (`task.run_key = NULL`); `scheduled_task` and `index_task_run_key` validated against `8.json` |

</frozen-after-approval>

## Code Map

- `settings.gradle.kts` -- include `:scheduler`.
- `core/…/TaskEvent.kt`, `Ports.kt`, `TaskRunner.kt`, `SerialNamePolicyTest.kt` -- `Origin.Scheduled`, `TaskSchedule.Once`, `ScheduledTask`, `ScheduledTaskStore`, `SchedulerPort`, `TaskRequest.runKey`, `TaskRunner.submit(request, runKey): String?` (existing `submit(request): String` unchanged), and `onTaskCompleted` hook fired before `busy` clears; register `TaskSchedule` in `SerialNamePolicyTest`.
- `data/…/Entities.kt`, `Dao.kt`, `Repositories.kt`, `Migrations.kt`, `LumynoidDatabase.kt`, `LumynoidData.kt`, `data/schemas/.../8.json` -- v8 DB, nullable `run_key` + unique index on `task`, `ScheduledTaskEntity` (unique FK `conversation_id`, nullable FK `project_id`), `MIGRATION_7_8`, `RoomScheduledTaskStore`, transactional `createTask` separating missing conversation vs duplicate `run_key`.
- `scheduler/` (`dev.lusalhi.lumynoid.scheduler`, depends only on `:core`) -- `AlarmScheduler` + `AndroidAlarmScheduler` (`setExactAndAllowWhileIdle`, `canScheduleExactAlarms`, injected `PendingIntent` factory from `:app`), `ScheduleManager` (`SchedulerPort` + `onAlarmFired`).
- `app/…/AndroidManifest.xml`, `LumynoidApp.kt`, `AgentService.kt`, `ScheduleAlarmReceiver.kt`, `ScheduleResultNotifications.kt` -- `SCHEDULE_EXACT_ALARM`, non-exported receiver & `ResultLinkActivity`, immediate FGS + `activeHandoffs` guard on `ACTION_RUN_SCHEDULED`, `task_result` notification opening `conversationId` on cold/warm start.
- `app/…/ChatViewModel.kt`, `MainActivity.kt`, `ConversationScreens.kt`, `ScheduleScreen.kt`, `strings.xml`, `app/build.gradle.kts` -- `Screen.SCHEDULES`, link from `ConversationListScreen`, minimal `Once` form + list + Settings redirect refreshed in `onResume`, notification open routing.

## Tasks & Acceptance

**Execution:**
- [x] `core/…/TaskEvent.kt`, `Ports.kt`, `TaskRunner.kt`, `core/src/test/…/SerialNamePolicyTest.kt`, `TaskRunnerTest.kt` -- add `Origin.Scheduled`, schedule ports/models, `runKey` dedupe overload, and completion hook.
- [x] `data/…/Entities.kt`, `Dao.kt`, `Repositories.kt`, `Migrations.kt`, `LumynoidDatabase.kt`, `LumynoidData.kt`, `data/schemas/.../8.json` -- add v7→v8 migration, `RoomScheduledTaskStore`, and unique `run_key` task insert.
- [x] `settings.gradle.kts`, `scheduler/build.gradle.kts`, `scheduler/src/main/…/*`, `scheduler/src/test/…/*` -- create `:scheduler` with `ScheduleManager` and `AndroidAlarmScheduler`.
- [x] `app/build.gradle.kts`, `AndroidManifest.xml`, `LumynoidApp.kt`, `AgentService.kt`, `ScheduleAlarmReceiver.kt`, `ScheduleResultNotifications.kt` -- wire `:scheduler`, FGS alarm handoff, and `task_result` notification/deep-link.
- [x] `app/…/ChatViewModel.kt`, `MainActivity.kt`, `ConversationScreens.kt`, `ScheduleScreen.kt`, `strings.xml` -- add Schedules screen (`Once` form, exact-alarm Settings prompt, list) and notification routing.
- [x] `data/src/test/…/MigrationTest.kt`, `PersistenceTest.kt`, `userland/src/checks/…/UserlandChecks.kt`, `app/src/test/…/*` -- update `EventRepository` fakes; add JVM tests for `MIGRATION_7_8`, cross-process `runKey` dedupe, and `ScheduleManager`.

**Acceptance Criteria:**
- Given a debug APK on arm64 API 34+ with notification and exact-alarm permissions granted, when a `Once` task is scheduled 2 min ahead, the app is swiped from Recents (not Force stop), and the screen is off, then at trigger time it runs via `AgentService` → `TaskRunner`, posts `task_result`, and tapping opens the result chat with the answer.
- Given exact-alarm permission denied on API 31+, when saving a schedule, nothing is saved and the Settings button opens exact-alarm access; granting and returning allows saving.

## Implementation Notes

- Implemented `:scheduler` (`ScheduleManager`, `AndroidAlarmScheduler`), Room `MIGRATION_7_8` (`8.json`), cross-process `runKey` dedupe on `task(run_key)`, `Origin.Scheduled` + `schedule_*` tool exclusion, FGS handoff in `AgentService`, `task_result` notification + `ResultLinkActivity`, and minimal `ScheduleScreen` (`Once` form + exact-alarm Settings gate).
- Patched all 6 `quick` review findings: package-derived action strings, `ProjectUpgradeChecks` schema v8 assertions, `AgentService.enterForeground` reliability on prior FGS failure, `NonCancellable` rollback in `ScheduleManager.create`, FK guard in `RoomConversationPort.delete` before blob cleanup, and `:scheduler` CI coverage.
- Verified all JVM test suites (`:core`, `:llm`, `:scheduler`, `:app`, `:data` migration/dedupe/schedule/FK tests), `AD-1`, `AD-17` (`182 modules checked`), and `check_schema_claims.py`. Unprivileged Windows NTFS skips Linux-only symlink/POSIX-dir tests in pre-existing `:data`/`:userland` suites; manual arm64 API 34+ device check remains before marking Story 3.1 `done`.

## Plan Change Log

## Review Triage Log

- Pass 1 (`quick`): 2 high, 4 medium, 0 low, 0 false, 0 maybe-false.
  - `app/src/main/kotlin/dev/lusalhi/lumynoid/app/AgentService.kt`, `ScheduleAlarmReceiver.kt` — **medium**, **patch**: hardcoded `dev.lusalhi.lumynoid.action.*` literals violate the Consistency Convention (`context.packageName` in code); derive both action strings from `context.packageName`.
  - `app/src/projectsCheck/kotlin/dev/lusalhi/lumynoid/app/ProjectUpgradeChecks.kt` — **medium**, **patch**: lines 189 and 286 still assert schema version `7` after `LumynoidDatabase` bumped to `8`; update expectations to `8`.
  - `app/src/main/kotlin/dev/lusalhi/lumynoid/app/AgentService.kt` — **high**, **patch**: `enterForeground` sets `foreground = true` before `ServiceCompat.startForeground(...)` succeeds, so a prior failed FGS attempt causes a later `ACTION_RUN_SCHEDULED` (`startForegroundService`) to return early and trigger `ForegroundServiceDidNotStartInTimeException`; only mark `foreground = true` after `ServiceCompat.startForeground` succeeds and always invoke `ServiceCompat.startForeground` when `startedByCaller == true`.
  - `scheduler/src/main/kotlin/dev/lusalhi/lumynoid/scheduler/ScheduleManager.kt` — **medium**, **patch**: rollback `store.delete` / `conversations.delete` inside `catch` run without `withContext(NonCancellable)`, aborting cleanup on coroutine cancellation; wrap rollback cleanup in `withContext(NonCancellable)`.
  - `data/src/main/kotlin/dev/lusalhi/lumynoid/data/Dao.kt`, `Repositories.kt` — **high**, **patch**: `scheduled_task.conversation_id` FK causes `RoomConversationPort.delete` to wipe on-disk event blobs before `dao.deleteConversation` fails with `SQLiteConstraintException`; check `hasScheduledTaskForConversation(id)` inside `RoomConversationPort.delete` before `deleteOwnedData(id)` and return `false` without touching blobs.
  - `.github/workflows/ci.yml` — **medium**, **patch**: CI neither runs `:scheduler:testDebugUnitTest` nor uploads `scheduler/build/reports/tests`; add both alongside the existing modules.

## Design Notes

- **Cross-process `runKey` dedupe:** Nullable `run_key` with SQLite `UNIQUE` index allows unlimited `NULL` chat tasks while atomically rejecting duplicate non-null keys across restarts.
- **FGS handoff guard:** `AgentService.onStartCommand` enters foreground immediately on `ACTION_RUN_SCHEDULED` with an `activeHandoffs` counter so `runner.busy == false` cannot stop the service mid-lookup, and leaves cleanly if `submit` returns `null`.
- **AD-1 decoupling:** `AndroidAlarmScheduler` receives a `PendingIntent` factory from `AppGraph` so `:scheduler` never imports `:app`.

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :data:testDebugUnitTest :app:testDebugUnitTest :userland:testDebugUnitTest` -- all JVM tests pass.
- `./gradlew :app:checkDependencyPolicy` and `:core:dependencies --configuration runtimeClasspath` -- AD-17 & AD-1 pass.
- `python3 .github/scripts/check_schema_claims.py --base origin/main` -- `8.json` valid, `1.json`–`7.json` untouched.

**Manual checks:**
- On arm64 API 34+ debug APK: `Once` +2 min with app swiped from Recents & screen off → notification opens result chat; exact-alarm denied → save rejected with Settings button.
