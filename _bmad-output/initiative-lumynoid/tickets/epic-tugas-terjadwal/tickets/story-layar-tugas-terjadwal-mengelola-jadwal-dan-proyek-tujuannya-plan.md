---
title: 'Scheduled tasks screen manages schedules and target projects'
type: feature
ticket: '3'
created: '2026-12-01'
status: built
baseline_revision: '5ff58571d3da3a969866afa67ca1fe2a8effe7f3'
route: full
route_source: auto
risk: medium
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

**Problem:** The Schedules screen only creates no-project schedules and lists them; users cannot target a project, edit or toggle schedules, delete schedules, or see why a schedule's result conversation cannot be deleted on its own.

**Approach:** Extend `SchedulerPort` with `update`, `setEnabled`, and `delete` (reused by Story 3.4 chat tools) and expand `ScheduleScreen` so users can create schedules for an active project or no project (with project immutable after creation), view next run times and project targets, edit, enable/disable, and delete schedules, while blocking single-chat deletion of any schedule-referenced result conversation until its schedule is deleted.

## Boundaries & Constraints

**Always:** Keep `:core` pure Kotlin (AD-1) and Room at v8 (no schema bump). Keep `ScheduledTask` writes owned by `:scheduler` through `SchedulerPort` (AD-5, AD-16, AD-23). Keep schedule `projectId` immutable after creation. Ensure a project schedule's result conversation belongs to that project so runs resolve its workspace via AD-27. Apply the result-chat delete refusal only to single-chat `ConversationPort.delete`, never to `deleteOwnedData` (project cleanup in 3.6). Keep all UI strings in English in `strings.xml` using existing Monochrome Compose patterns.

**Never:** No `schedule_*` chat tools (3.4), scheduled approval/failure notifications (3.5), project-delete schedule cancellation (3.6), paused-on-denied storage or battery/autostart onboarding (3.7), inexact alarms, moving a schedule between projects, or edits to `1.json`–`8.json`.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| Active Project A and no-project option | Create schedule with `projectId = projectA.id` vs `null` | Project A schedule creates a Project A member chat (run resolves Project A workspace); no-project schedule creates a plain chat; deleting/missing project returns `ProjectUnavailable` |
| Existing enabled schedule | `SchedulerPort.update(id, newPrompt, newSchedule)` | Updates prompt & schedule (never `projectId`/`conversationId`), recomputes `nextFireAtMillis`, re-arms exact alarm (`Updated`); disabled schedule persists with `nextFireAtMillis = null` without arming; invalid input or denied exact alarm when enabled makes no writes |
| Existing schedule | `SchedulerPort.setEnabled(id, false)` then `setEnabled(id, true)` | Disabling cancels exact alarm and sets `enabled = false, nextFireAtMillis = null`; enabling checks exact-alarm permission, computes next future fire (rejects past `Once` with `InvalidInput`), arms alarm before persisting `enabled = true` |
| Existing schedule referencing result chat C | `ConversationPort.delete(C)` before vs after `SchedulerPort.delete(id)` | Before schedule delete: single-chat delete is disabled in UI and rejected by `ConversationPort.delete(C)` (`false`) without touching blobs/rows; after `SchedulerPort.delete(id)`: alarm cancelled, schedule row deleted, C remains and is now deletable |

</frozen-after-approval>

## Code Map

- `core/…/Ports.kt` -- add `ScheduleUpdateResult` (`Updated`, `NotFound`, `InvalidInput`, `ExactAlarmPermissionRequired`), `ScheduledTaskStore.updateDetails(id, prompt, schedule, enabled, nextFireAtMillis)`, and `SchedulerPort.update`, `setEnabled`, `delete`.
- `data/…/Dao.kt`, `Repositories.kt`, `PersistenceTest.kt` -- add `updateScheduledTaskDetails` on `LumynoidDao` & `RoomScheduledTaskStore`; verify project-targeted schedule's result chat resolves project workspace and single-chat delete stays blocked until schedule is deleted (while `deleteOwnedData` stays unguarded for 3.6).
- `scheduler/…/ScheduleManager.kt`, `ScheduleManagerTest.kt` -- implement `update`, `setEnabled`, and `delete` serialized under `rearmMutex` (arm-before-persist on `SecurityException`, immutable `projectId`/`conversationId`, cancel alarm on disable/delete).
- `app/…/ScheduleScreen.kt`, `ConversationScreens.kt`, `ChatViewModel.kt`, `MainActivity.kt`, `strings.xml`, `ScheduleSupportTest.kt` -- add active-project selector (`No project` + active projects) on create form, project label + next fire time + enable/disable `Switch` + Edit/Delete menu & dialogs on each schedule row (read-only project in Edit), and disable single-chat delete in `ConversationListScreen` for conversations referenced by any schedule with a clear English hint/toast.

## Tasks & Acceptance

**Execution:**
- [x] `core/…/Ports.kt` -- add `ScheduleUpdateResult`, `ScheduledTaskStore.updateDetails`, and `SchedulerPort.update`/`setEnabled`/`delete`.
- [x] `data/…/Dao.kt`, `Repositories.kt`, `data/src/test/…/PersistenceTest.kt` -- implement `updateDetails` on v8 DB and test project schedule membership/workspace resolution plus update/delete lifecycle.
- [x] `scheduler/…/ScheduleManager.kt`, `scheduler/src/test/…/ScheduleManagerTest.kt` -- implement `update`, `setEnabled`, and `delete` under `rearmMutex` with full unit tests covering immutability, alarm arm/cancel, permission denial, past `Once` re-enable, and missing IDs.
- [x] `app/…/ChatViewModel.kt`, `MainActivity.kt`, `ScheduleScreen.kt`, `ConversationScreens.kt`, `strings.xml`, `app/src/test/…/ScheduleSupportTest.kt` -- wire project selection on create, Edit/Toggle/Delete controls and dialogs on `ScheduleScreen`, and referenced result-chat delete guard in `ConversationListScreen`.

**Acceptance Criteria:**
- Given Project A exists, when creating a no-project schedule and a Project A schedule from `ScheduleScreen`, then both appear with their target and next run time, and running the Project A schedule resolves Project A's workspace and can read its files.
- Given a saved schedule, when editing its time, disabling it, and re-enabling it from `ScheduleScreen`, then the alarm updates, cancels, and re-arms accordingly while its target project remains unchanged.
- Given a schedule's result conversation, when attempting to delete that conversation while the schedule exists, deletion is blocked; after deleting the schedule, the conversation remains and can be deleted.

## Implementation Notes

- Added `ScheduleUpdateResult`, `ScheduledTaskStore.updateDetails`, and `SchedulerPort.update`/`setEnabled`/`delete` (reused by Story 3.4 chat tools) on Room v8; wired active-project selection on create, target labels, enable/disable switches, and Edit/Delete dialogs (immutable project) on `ScheduleScreen`, plus UI single-chat delete refusal for schedule-referenced result conversations in `ConversationListScreen` with English `strings.xml`.
- Patched both `quick` review concurrency findings in `ScheduleManager`: gated `Once` disabling in `onAlarmFired` so concurrently rescheduled future `Once` tasks stay enabled and armed, and serialized `create`'s permission re-check, `store.insert`, `alarms.scheduleExact`, and rollback under `rearmMutex`.
- All JVM tests (`:core`, `:llm`, `:scheduler`, `:app`, `:data` migration/dedupe/schedule/FK tests), `AD-1`, `AD-17` (`182 modules checked`), and `check_schema_claims.py` passed; manual device/emulator checks remain before marking Story 3.3 `done`.

## Plan Change Log

## Review Triage Log

- Pass 1 (`quick`): 2 high, 0 medium, 0 low, 0 false, 0 maybe-false.
  - `scheduler/src/main/kotlin/dev/lusalhi/lumynoid/scheduler/ScheduleManager.kt` (`onAlarmFired` vs `update`) — **high**, **patch**: after reloading `latest` under `rearmMutex`, `onAlarmFired` unconditionally disabled any `TaskSchedule.Once` row, wiping out a concurrent `update` that rescheduled a `Once` (or converted a recurring task) to a newer future trigger time; only disable `Once` when it has not been rescheduled to a different future `nextFireAtMillis > maxOf(clock.nowMillis(), fireAtMillis)`.
  - `scheduler/src/main/kotlin/dev/lusalhi/lumynoid/scheduler/ScheduleManager.kt` (`create` vs `update`/`setEnabled`/`delete`) — **high**, **patch**: `create` inserted the row and armed the alarm outside `rearmMutex`, allowing concurrent `update`/`setEnabled`/`delete` to interleave between `store.insert` and `alarms.scheduleExact`; serialize `store.insert` + `alarms.scheduleExact` (and rollback) under `rearmMutex`.

## Design Notes

- **Shared port for Story 3.4:** `SchedulerPort.update(id, prompt, schedule)` and `delete(id)` enforce prompt/schedule validation, immutable `projectId`, and alarm lifecycle inside `ScheduleManager` so Story 3.4's `schedule_update` and `schedule_delete` tools call the exact same port without duplicating logic.
- **Arm-before-persist on enable/update:** Under `rearmMutex`, `update` (when enabled) and `setEnabled(true)` call `alarms.scheduleExact` before updating Room; a `SecurityException` returns `ExactAlarmPermissionRequired` with zero partial DB mutations.

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :app:testDebugUnitTest :app:compileProjectsCheckKotlin :data:testDebugUnitTest --tests "*MigrationTest*" --tests "*PersistenceTest.duplicateRunKey*" --tests "*PersistenceTest.scheduledTasks*" --tests "*PersistenceTest.deletingAConversationReferencedByAScheduledTask*"` -- all pass.
- `./gradlew :app:releaseClasspathReport` + `python .github/scripts/check_dependency_policy.py --report app/build/reports/dependency-policy/release-runtime-classpath.json --allowlist config/license-allowlist.txt` -- AD-17 passes.
- `./gradlew -q :core:dependencies --configuration runtimeClasspath` and `python .github/scripts/check_schema_claims.py --base origin/main` -- AD-1 passes and schema stays v8.

**Manual checks:**
- On device/emulator: create a no-project schedule and a Project A schedule; edit time, disable, re-enable; verify Project A run reads a project file; verify referenced result chat delete is blocked until the schedule is deleted.
