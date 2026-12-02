---
title: 'Scheduled runs awaiting approval or failing notify the user'
type: feature
ticket: '5'
created: '2026-12-01'
status: built
baseline_revision: '1c4e1ac3d20e0da11e567ebb07103b244e9b3a47'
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

**Problem:** Scheduled runs that pause for tool approval use generic approval notification copy without a fallback link to the result chat, and scheduled runs that are declined, expired after the 12-hour TTL, failed, stopped, or interrupted silently drop their `task_result` notification.

**Approach:** Carry `origin` on `PendingApproval` and `UnfinishedTask` plus `approvalDeclined` on `CompletedTask`, fire `onTaskCompleted` on interrupted recovery as well as all terminal paths, harden `ApprovalNotifications` (`task_approval`) for background scheduled runs with schedule context and conversation deep-link fallback, and extend `ScheduleResultNotifications` (`task_result`) to notify all scheduled outcomes (finished, declined, expired, failed with reason via exhaustive `FailureReason.messageRes()`, stopped, and interrupted) while reusing the exact same approval gate and Decline behavior as interactive chat.

## Boundaries & Constraints

**Always:** Keep `:core` pure Kotlin (AD-1), `:scheduler` depending only on `:core`, and Room at v8 (no schema migration; `task.origin` already exists). Reuse the existing approval gate, 12-hour monotonic TTL (`APPROVAL_LIFETIME_MS`), and Story 2.13 Decline text-only alternative behavior — never auto-approve scheduled runs (AD-7, AD-22). Keep FGS releasing after a scheduled task enters `AWAITING_APPROVAL` (`runner.busy == false`) once `ApprovalNotifications` settles `task_approval` posting. Map all `FailureReason` values exhaustively through `FailureReason.messageRes()` so future Epic 4.1 all-providers-exhausted reasons automatically flow into failure notifications. Keep all UI/notification strings in English in `strings.xml` and private trampoline activities (`exported="false"`).

**Never:** No project-delete schedule cancellation (3.6), permission/battery/autostart onboarding (3.7), Epic 4.1 multi-provider routing or new `LlmError`/`FailureReason` variants, automatic approval for scheduled runs, new manifest permissions, or edits to `1.json`–`8.json`.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| Scheduled run in Project A requests a gated tool (e.g. `shell_replace_file`) while app is closed | Runner enters `AWAITING_APPROVAL` | `runner.busy` drops to `false` and `pendingApprovals` exposes `PendingApproval` with `origin = Origin.Scheduled(scheduleId)` and 12h monotonic TTL; `AgentService` stays foreground only until `ApprovalNotifications` settles `task_approval` (posting with schedule title + tool title when notifications are allowed) and then releases FGS/wake lock per AD-22; tapping opens Project A's result chat focused on the approval card (or opens the result chat even if the approval just expired) |
| Scheduled run awaiting approval | User taps Decline | Same Story 2.13 behavior (one text-only alternative reply, or `APPROVAL_DENIED` if budget/reply fails); `onTaskCompleted` fires with `approvalDeclined = true` (or `failureReason = APPROVAL_DENIED`), and `task_result` posts a declined result notification opening the result chat |
| Scheduled run awaiting approval | 12 hours elapse (`elapsedMillis` advances across wall-clock jumps) without user action | Runner resolves `ApprovalResolution.EXPIRED`, appends `TaskFailed(APPROVAL_EXPIRED)`, clears `pendingApprovals` (cancelling `task_approval`), and fires `onTaskCompleted` with `failureReason = APPROVAL_EXPIRED` so `task_result` posts an expiration notification with reason |
| Scheduled run hits provider failure, tool denial, budget exhaustion, malformed tool call, approval change, or manual stop (`cancel`) | Task ends in `TaskFailed(reason)` or `TaskCancelled` | `onTaskCompleted` fires with `failureReason` or `cancelled = true`; `task_result` posts a failure/stopped notification carrying the plain-language reason (`FailureReason.messageRes()` or `task_cancelled`) and opens the result chat |
| App/process is killed mid-flight or while scheduled run awaits approval | Next startup runs `TaskRunner.recoverInterrupted()` | `RoomEventRepository.unfinishedTasks()` decodes persisted `task.origin`; runner appends `TaskFailed(INTERRUPTED)` and fires `onTaskCompleted` with `origin = Origin.Scheduled(...)`, `failureReason = INTERRUPTED`, posting a `task_result` failure notification |

</frozen-after-approval>

## Code Map

- `core/…/Ports.kt`, `TaskRunner.kt` -- add optional `val origin: Origin = Origin.User` to `PendingApproval` and `UnfinishedTask`, and `val approvalDeclined: Boolean = false` to `CompletedTask`; track `approvalDeclined` on `TaskRunner.Task` when `ApprovalDecision.DENY` resolves, populate `PendingApproval.origin` in `publishApproval()`, and call `notifyCompleted(...)` after appending `TaskFailed(INTERRUPTED)` in `recoverInterrupted()`.
- `data/…/Dao.kt`, `Entities.kt`, `Repositories.kt` -- select `t.origin AS origin` in `Dao.taskLastEvents()` / `TaskLastEventRow` (no schema change) and decode `Origin` via `TaskEventJson` in `RoomEventRepository.unfinishedTasks()` (defaulting safely to `Origin.User` on decode failure).
- `app/…/ApprovalNotifications.kt`, `ChatViewModel.kt` -- check notification/channel permission dynamically on each emission (avoiding stale `notificationsAllowed` in background), guard `createNotificationChannel` with `runCatching`, mark `openedTarget` `@Volatile`, accept optional `scheduleTitle: suspend (String) -> String?` for scheduled-origin titles, carry optional `conversationId` in `ApprovalTarget` / `ApprovalLinkActivity`, and fall back to opening `target.conversationId` in `ChatViewModel.openApprovalNotification()` if the pending approval already expired. Extract pure `approvalNotificationContent(...)` helper for JVM tests.
- `app/…/ScheduleResultNotifications.kt`, `LumynoidApp.kt`, `strings.xml` -- remove the `failureReason == null && !cancelled` filter in `LumynoidApp.onTaskCompleted` so all `Origin.Scheduled` completions notify; extend `ScheduleResultNotifications` with pure helpers (`scheduleResultKind`, `scheduleResultTitleRes`, `scheduleResultBody`) handling `FINISHED`, `DECLINED` (with or without alternative reply), `EXPIRED`, `FAILED` (exhaustive via `FailureReason.messageRes()`), and `CANCELLED` (`R.string.task_cancelled`), plus English strings in `strings.xml`.
- `core/src/test/…/TaskRunnerTest.kt`, `data/src/test/…/PersistenceTest.kt`, `app/src/test/…/ScheduleSupportTest.kt` -- add JVM tests covering every matrix row: scheduled-origin approval pause/FGS-busy release/Decline/Approve/12h TTL expiry/provider failure/cancel/interrupted recovery in `TaskRunnerTest`, Room `unfinishedTasks()` origin round-trip in `PersistenceTest`, and pure notification classification/formatting + `ApprovalTarget` matching/fallback in `ScheduleSupportTest`.

## Tasks & Acceptance

**Execution:**
- [x] `core/…/Ports.kt`, `TaskRunner.kt`, `data/…/Dao.kt`, `Entities.kt`, `Repositories.kt` -- propagate `origin` through `PendingApproval` and `UnfinishedTask`, add `approvalDeclined` to `CompletedTask`, and emit `onTaskCompleted` from `recoverInterrupted()`.
- [x] `app/…/ApprovalNotifications.kt`, `ChatViewModel.kt`, `LumynoidApp.kt` -- harden background permission checks, add scheduled-origin title context and `conversationId` fallback to `ApprovalNotifications`/`ApprovalLinkActivity`, and route all `Origin.Scheduled` completions into `ScheduleResultNotifications`.
- [x] `app/…/ScheduleResultNotifications.kt`, `strings.xml` -- classify and format `FINISHED`, `DECLINED`, `EXPIRED`, `FAILED` (via `FailureReason.messageRes()`), and `CANCELLED` notifications on `task_result` using English strings.
- [x] `core/src/test/…/TaskRunnerTest.kt`, `data/src/test/…/PersistenceTest.kt`, `app/src/test/…/ScheduleSupportTest.kt` -- add JVM unit tests covering every matrix row (scheduled approval pause/Decline/12h TTL expiry/provider failure/cancel/interrupted recovery, Room origin decoding, and notification formatting/routing).

**Acceptance Criteria:**
- Given a Project A scheduled run requesting `shell_replace_file` while the app is closed, when it pauses for approval, `task_approval` opens the approval card in Project A's result chat; declining produces one text-only reply and posts a `task_result` notification without auto-approving.
- Given a scheduled run that expires after 12 hours, fails (any `FailureReason`), is stopped, or is interrupted by process death, `task_approval` (if any) clears and `task_result` posts a notification stating the reason and opening the result conversation.

## Implementation Notes

- Propagated optional `origin: Origin = Origin.User` through `PendingApproval` and `UnfinishedTask`, added `approvalDeclined: Boolean = false` to `CompletedTask`, and decoded persisted `task.origin` in `Dao.taskLastEvents()` / `RoomEventRepository.unfinishedTasks()` (keeping Room at v8).
- Hardened `ApprovalNotifications` with dynamic permission checks, schedule-title context, `conversationId` deep-link fallback when an approval has already expired, and `settledApprovals` tracking paired with `TaskRunner.publishApproval` ordering + `AgentService.updateForeground()` so foreground/wake lock stay held until `task_approval` posting settles (posted, or attempted when notifications are blocked/denied).
- Extended `ScheduleResultNotifications` and `LumynoidApp.onTaskCompleted` to notify all `Origin.Scheduled` terminal outcomes (`FINISHED`, `DECLINED`, `EXPIRED`, `FAILED` via exhaustive `FailureReason.messageRes()`, `CANCELLED`, and `INTERRUPTED`).

## Plan Change Log

- PR review follow-up: Separated the `runner.busy == false` transition from the subsequent FGS/wake-lock release in Boundaries & Constraints and I/O Matrix row 1 so they match the review-triage FGS lifecycle (`AgentService` releases after `ApprovalNotifications.settledApprovals` settles `task_approval`).

## Review Triage Log

- `[high -> patch]` `core/…/TaskRunner.kt:388-401`, `app/…/ApprovalNotifications.kt:120-135,152-169`, `app/…/AgentService.kt:56-58,96-102` — Verified: `publishApproval` dropped `_busy` to `false` before publishing `_pendingApprovals`, and `AgentService` released FGS + wake lock on `runner.busy == false` while `ApprovalNotifications.observe` was still asynchronously querying `scheduleTitle` in Room and before `manager.notify(...)` completed, risking dropped/delayed `task_approval` notifications when screen is off in the background.

## Design Notes

- **Exhaustive failure-reason mapping for Epic 4.1 readiness:** `ScheduleResultNotifications` delegates failure reason text to `FailureReason.messageRes()` in `Screens.kt`, so when Epic 4.1 adds an all-providers-exhausted `FailureReason`, the compiler guarantees it is mapped and automatically displayed in scheduled failure notifications without touching `:scheduler` or notification plumbing.
- **Background permission freshness in `ApprovalNotifications`:** Checking `manager.areNotificationsEnabled()` and channel importance dynamically when collecting `pendingApprovals` prevents a background-launched process (where `MainActivity.onResume()` has not run) from missing `task_approval` notifications.

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :app:testDebugUnitTest :app:compileProjectsCheckKotlin :data:testDebugUnitTest --tests "*MigrationTest*" --tests "*PersistenceTest.duplicateRunKey*" --tests "*PersistenceTest.scheduledTasks*" --tests "*PersistenceTest.deletingAConversationReferencedByAScheduledTask*"` -- all pass.
- `./gradlew :app:releaseClasspathReport` + `python .github/scripts/check_dependency_policy.py --report app/build/reports/dependency-policy/release-runtime-classpath.json --allowlist config/license-allowlist.txt` -- AD-17 passes.
- `./gradlew -q :core:dependencies --configuration runtimeClasspath` and `python .github/scripts/check_schema_claims.py --base origin/main` -- AD-1 passes and schema stays v8.

**Manual checks:**
- In debug build: trigger a Project A scheduled run that requests `shell_replace_file` while app is closed -> tap `task_approval` notification -> verify result chat opens focused on the card; tap Decline -> verify one text reply + `task_result` notification; trigger a second scheduled run with an invalid provider key -> verify failure notification shows the auth-failure reason.
