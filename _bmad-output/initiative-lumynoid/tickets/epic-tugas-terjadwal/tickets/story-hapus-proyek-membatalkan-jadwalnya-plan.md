---
title: 'Deleting a project cancels its schedules'
type: feature
ticket: '6'
created: '2026-12-02'
status: built
baseline_revision: '1c4e1ac3d20e0da11e567ebb07103b244e9b3a47'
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

**Problem:** Project deletion currently blocks whenever a project has scheduled tasks (a temporary Story 3.3 guard), schedule creation/update/re-arm do not consult the target project lifecycle gate, and stale alarm fires do not verify both schedule existence and active target inside task admission.

**Approach:** Replace the temporary Story 3.3 project-delete block with schedule cleanup inside `ProjectPort.delete`'s deletion gate (disable all schedules of the project, cancel their alarms, and delete their schedule rows before cleaning up result conversations, workspace, and project metadata — retryable after failure/interruption), enforce a strict deadlock-free lock order (`admissionLock` outer -> `rearmMutex` inner) across `ScheduleManager` target-lifecycle checks for `create`, `update`, `setEnabled`, `rearmAll`, and `onAlarmFired`, and verify schedule existence + active target atomically inside `TaskRunner` task admission.

## Boundaries & Constraints

**Always:** Keep `:core` pure Kotlin (AD-1), `:data` and `:scheduler` depending only on `:core` (never on each other), and Room at v8 (no schema migration). Preserve strict global lock ordering (`admissionLock` outer -> `rearmMutex` inner; never acquire `admissionLock` or call `conversations.delete`/`submitScheduled` while holding `rearmMutex`) so concurrent deletion, creation, re-arm, and firing can never deadlock. Preserve Story 3.3's single-chat delete guard (`RoomConversationPort.delete` still rejects while a schedule references that conversation) while allowing `ProjectPort.delete` cleanup to remove deleted schedules' result conversations cleanly. Keep `LumynoidData` initialization free of circular references to lazy `scheduleManager`. Use English UI strings in `strings.xml`.

**Never:** No permission/battery/autostart onboarding (3.7), paused-on-denied storage (3.7), Epic 4 changes, new manifest permissions, or edits to `1.json`–`8.json`. Never finish deleting a project (conversations, workspace, or project row) if disabling, cancelling alarms, or deleting its schedules fails.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| Project A has 2 schedules (e.g. `Once` + `Daily`) and Project B has 1 schedule | `ProjectPort.delete(projectA.id)` runs (idle) | Project A's schedules are disabled, their alarms (main + catch-up) are cancelled, their `scheduled_task` rows are deleted, then Project A's result chats, workspace, and project row are removed; Project B's schedule, alarm, and result chat stay intact; single-chat delete of Project B's result chat remains blocked |
| Project A has an active/queued/awaiting-approval scheduled run | `ProjectPort.delete(projectA.id)` runs | Returns `false` (busy); `DELETING` is not set and Project A's schedules/alarms remain untouched |
| `ProjectPort.delete(projectA.id)` marks `DELETING` and fails/interrupts during schedule disable, alarm cancel, or schedule delete (or across DB reopen) | Caller retries `ProjectPort.delete(projectA.id)` | First attempt does not delete conversations, workspace, or project row (leaves `DELETING = 1`); retry finds remaining schedules (even already-disabled ones), completes disable/cancel/delete, cleans up conversations/workspace/project, and returns `true` |
| Project A is `DELETING` | `ScheduleManager.create(..., projectA.id)`, `update`, `setEnabled`, or `rearmAll()` runs | `create` returns `ProjectUnavailable` with zero schedule or alarm created and best-effort rollback of any temporary conversation before project cleanup finishes; `update`/`setEnabled` cancel any stale alarm and return `NotFound`; `rearmAll` cancels Project A's alarms without arming or returning catch-ups (while still arming Project B) |
| Stale alarm fires for a deleted schedule, disabled schedule, or `DELETING` project (including concurrent races detected before admission in `TaskRunner.submit`) | `ScheduleManager.onAlarmFired` / `TaskRunner.submit` runs | Alarm is cancelled, `onAlarmFired` returns `null`, zero task/event is created in `TaskRunner`, and recurring schedules are not re-armed |

</frozen-after-approval>

## Code Map

- `core/…/Ports.kt`, `TaskRunner.kt` -- add `suspend fun listForProject(projectId: String): List<ScheduledTask>` to `ScheduledTaskStore` and `suspend fun cancelAndDeleteForProject(projectId: String)` to `SchedulerPort`; add optional `isScheduledRunActive: suspend (String) -> Boolean = { true }` to `TaskRunner` and verify it inside `admissionLock` alongside `resolveWorkspace(request.conversationId)` in `submitInternal` (returning `null` if inactive).
- `data/…/Dao.kt`, `Repositories.kt`, `LumynoidData.kt` -- add `scheduledTasksForProject(projectId)` query (`project_id = :projectId OR conversation_id IN (SELECT id FROM conversation WHERE project_id = :projectId)`) in `Dao.kt` (no `p.deleting` filter so retry cleanup sees all rows), filter `observeScheduledTasks()` to `s.project_id IS NULL OR p.deleting = 0`, remove temporary `hasScheduledTaskForProject` guard from `RoomProjectPort.delete` (keep `hasScheduledTaskForConversation` for single-chat delete), add optional `deleteProjectSchedules: suspend (String) -> Unit = {}` to `LumynoidData`/`RoomProjectPort` invoked after `markProjectDeleting` and before `conversations.deleteOwnedData`, expose `suspend fun isProjectActive(id: String): Boolean` on `LumynoidData`, and implement `RoomScheduledTaskStore.listForProject`.
- `scheduler/…/ScheduleManager.kt` -- add optional `withTargetLifecycle: suspend (suspend () -> Unit) -> Unit = { it() }` and `isProjectActive: suspend (String) -> Boolean = { true }` parameters. Implement `cancelAndDeleteForProject(projectId)` under `rearmMutex` (Phase 1: disable all via `updateEnabled(false, null)` + `alarms.cancel`; Phase 2: `store.delete` all). Enforce `withTargetLifecycle` (outer) -> `rearmMutex` (inner) + `isProjectActive` in `create` (moving conversation rollback outside both locks), `update`, `setEnabled`, `rearmAll` (combining built-in target check with caller `targetGate`), and `onAlarmFired` (pre-check + cancel on inactive/missing/disabled + guarded post-submit reload).
- `app/…/LumynoidApp.kt`, `ChatViewModel.kt`, `strings.xml` -- wire `deleteProjectSchedules = { scheduleManager.cancelAndDeleteForProject(it) }` into `LumynoidData` (lazy lambda, no circular init), wire `withTargetLifecycle` and `isProjectActive = data::isProjectActive` into `ScheduleManager`, wire `isScheduledRunActive` into `TaskRunner`, and simplify `ChatViewModel.deleteProject` busy toast (remove stale `project_delete_scheduled` branch so busy deletions report `R.string.project_delete_busy`).
- `scheduler/src/test/…/ScheduleManagerTest.kt`, `data/src/test/…/PersistenceTest.kt`, `data/src/test/…/ProjectDeletionTest.kt`, `core/src/test/…/TaskRunnerTest.kt` -- update `PersistenceTest`'s temporary 3.3 assertion and add JVM tests covering every matrix row (2 Project A schedules + 1 Project B schedule deletion, busy scheduled run blocking delete, interrupted/failing cleanup after `DELETING` retrying to completion across reopen, `create`/`update`/`setEnabled`/`rearmAll` rejecting `DELETING` projects, and stale alarm fire creating zero tasks).

## Tasks & Acceptance

**Execution:**
- [x] `core/…/Ports.kt`, `TaskRunner.kt` -- add `ScheduledTaskStore.listForProject`, `SchedulerPort.cancelAndDeleteForProject`, and atomic `isScheduledRunActive` check inside `TaskRunner.submitInternal`.
- [x] `data/…/Dao.kt`, `Repositories.kt`, `LumynoidData.kt` -- implement `listForProject`, filter `observeScheduledTasks` for active projects, expose `isProjectActive`, and replace the temporary Story 3.3 block in `RoomProjectPort.delete` with `deleteProjectSchedules(id)` before conversation cleanup.
- [x] `scheduler/…/ScheduleManager.kt` -- implement `cancelAndDeleteForProject` and target-lifecycle gating (`withTargetLifecycle` outer -> `rearmMutex` inner, rollback outside locks) across `create`, `update`, `setEnabled`, `rearmAll`, and `onAlarmFired`.
- [x] `app/…/LumynoidApp.kt`, `ChatViewModel.kt`, `strings.xml` -- wire schedule cleanup, target lifecycle gate, and scheduled-run admission check in `AppGraph`, and clean up the obsolete `project_delete_scheduled` toast branch in `ChatViewModel`.
- [x] `scheduler/src/test/…/ScheduleManagerTest.kt`, `core/src/test/…/TaskRunnerTest.kt`, `data/src/test/…/PersistenceTest.kt`, `data/src/test/…/ProjectDeletionTest.kt` -- add/update JVM tests covering every matrix row (Windows-safe non-blob tests in `PersistenceTest` + full tests in `ScheduleManagerTest`/`TaskRunnerTest`).

**Acceptance Criteria:**
- Given two schedules on Project A and one on Project B, deleting Project A disables and cancels Project A's alarms, removes Project A's schedules, result chats, workspace, and project row, and leaves Project B's schedule and alarm intact while keeping single-chat delete blocked for Project B's result chat.
- Given a project marked `DELETING` (including after interrupted schedule cleanup), retrying `ProjectPort.delete` finishes cleanly, new/updated/re-armed schedules for that project are rejected, and a stale alarm firing creates no task and arms no follow-up alarm.

## Implementation Notes

- Added `ScheduledTaskStore.listForProject`, `SchedulerPort.cancelAndDeleteForProject`, `LumynoidData.isProjectActive`, and atomic `isScheduledRunActive` checking inside `TaskRunner.submitInternal`'s `admissionLock` (Room remains at v8 with zero schema changes).
- Replaced the temporary Story 3.3 `hasScheduledTaskForProject` block in `RoomProjectPort.delete` with two-phase retryable schedule cleanup (`deleteProjectSchedules(id)` running after `markProjectDeleting` and before `conversations.deleteOwnedData`), keeping Story 3.3's single-chat delete guard intact and filtering `observeScheduledTasks()` to active projects.
- Enforced strict lock ordering (`withTargetLifecycle`/`admissionLock` outer -> `rearmMutex` inner, conversation rollback outside both locks) across `ScheduleManager.create`, `update`, `setEnabled`, `delete`, `rearmAll`, and `onAlarmFired`, and patched `delete` during review so a DB error on a `DELETING` project can never invoke `rollbackAlarm` to re-arm an exact alarm.

## Plan Change Log

## Review Triage Log

- `[medium -> patch]` `scheduler/…/ScheduleManager.kt:268-277,300-307` (`delete`, `rollbackAlarm`) — Verified: `ScheduleManager.delete` does not check `isTargetActive(existing)` before deleting, so if a project is already marked `DELETING` and `store.delete(existing.id)` throws or is cancelled, `rollbackAlarm(existing)` calls `alarms.scheduleExact(...)`, re-arming an exact alarm for a `DELETING` project.

## Design Notes

- **Deadlock-free lock hierarchy (`admissionLock` outer -> `rearmMutex` inner):** `ScheduleManager.create` moves `conversations.delete` rollback outside both locks; `RoomProjectPort.delete` persists `DELETING` inside `withLifecycle` (`admissionLock`), releases `withLifecycle`, and runs `deleteProjectSchedules` (acquiring only `rearmMutex`) inside the per-project `cleaning` gate — eliminating any AB-BA cycle while serializing `DELETING` against `create`/`update`/`setEnabled`/`rearmAll`/`submit`.
- **Two-phase retryable schedule cleanup:** `cancelAndDeleteForProject` queries all schedules for the project (enabled or already disabled), disables and cancels alarms for every row first, then deletes every row. Any failure throws before conversations/workspace/project deletion, leaving `DELETING = 1` for safe retry.

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :app:testDebugUnitTest :app:compileProjectsCheckKotlin :data:testDebugUnitTest --tests "*MigrationTest*" --tests "*PersistenceTest.duplicateRunKey*" --tests "*PersistenceTest.scheduledTasks*" --tests "*PersistenceTest.deletingAConversationReferencedByAScheduledTask*"` -- all pass.
- `./gradlew :app:releaseClasspathReport` + `python .github/scripts/check_dependency_policy.py --report app/build/reports/dependency-policy/release-runtime-classpath.json --allowlist config/license-allowlist.txt` -- AD-17 passes.
- `./gradlew -q :core:dependencies --configuration runtimeClasspath` and `python .github/scripts/check_schema_claims.py --base origin/main` -- AD-1 passes and schema stays v8.

**Manual checks:**
- In debug build: create 2 schedules for Project A and 1 for Project B -> delete Project A -> verify Project A's schedules vanish from `ScheduleScreen`, `adb shell dumpsys alarm` shows no alarms for Project A, and Project B's schedule + alarm remain active.
