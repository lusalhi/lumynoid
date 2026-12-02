---
title: 'Agent creates and manages schedules from chat after approval'
type: feature
ticket: '4'
created: '2026-12-01'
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

**Problem:** Users can only create and manage scheduled tasks from the Schedules screen; the chat agent has no `schedule_*` tools, cannot scope schedule operations to the active chat's project (or plain chat), and has no approval-card rendering for full task text and timing.

**Approach:** Register workspace-free `schedule_create`, `schedule_list`, `schedule_update`, and `schedule_delete` tools in `:scheduler` backed by `SchedulerPort`, propagate verified `projectId` through `ConversationWorkspace.Project` into `ToolContext`, enforce `PERSISTENT` (create/update) and `DESTRUCTIVE` (delete) approval gates with full task text and formatted timing shown visibly on `ApprovalCard`, restrict all operations to the active chat's project (or no-project for plain chats), and keep `schedule_*` hidden from `Origin.Scheduled` runs.

## Boundaries & Constraints

**Always:** Keep `:core` pure Kotlin (AD-1), `:scheduler` depending only on `:core`, and Room at v8 (no schema bump). Keep `Tool.assess` and `Tool.describe` pure/deterministic from `args` alone so resumed approvals never drift into `APPROVAL_CHANGED` (AD-7). Keep `requiresWorkspace = false` on all `schedule_*` tools so plain chats receive them. Never accept or alter `projectId` via tool arguments; always derive scope from the verified `ToolContext.projectId`. Format schedule times only in `:app` via `Formatters` respecting 24-hour system preference (Consistency Conventions), using English `strings.xml`. Preserve Story 2.13 Decline text-only alternative behavior.

**Never:** No scheduled approval/failure notifications (3.5), project-delete schedule cancellation (3.6), chat-triggered permission prompt / paused-on-denied storage (3.7), Epic 4 no-tool fallback (4.2), moving schedules between projects, or edits to `1.json`–`8.json`.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| Project A chat; model calls `schedule_create` | Preflight → `ApprovalCard` → Decline vs Approve | `PERSISTENT` approval card shows full prompt text and formatted time visibly; Decline saves nothing and triggers one text-only alternative reply (2.13); Approve saves schedule under Project A with a Project A result chat whose run resolves Project A's workspace |
| Plain chat (`projectId = null`) vs Project A chat vs Project B schedules | Model calls `schedule_list`, `schedule_update`, or `schedule_delete` | Plain chat sees and manages only `projectId = null` schedules; Project A sees and manages only Project A schedules (Project B and plain schedules invisible and rejected as not found without leaking existence) |
| Model calls `schedule_update` or `schedule_delete` | Approval gate | `schedule_update` requires `PERSISTENT` approval showing full prompt & time and preserves `projectId`; `schedule_delete` requires `DESTRUCTIVE` approval and removes the schedule only after Approve |
| Invalid syntax/range args (blank prompt, unsupported kind, bad hour/minute/days/zone, non-positive timestamp, extra `project_id`, missing `schedule_id`) | `assess(args)` | Returns `RiskAssessment.DENIED`; runner blocks batch without executing |
| Scheduled run (`Origin.Scheduled`) in plain or Project A chat | Runner builds `LlmRequest` | `ToolRegistry.snapshot` excludes all `schedule_*` tools while retaining workspace tools for Project A |

</frozen-after-approval>

## Code Map

- `core/…/Ports.kt`, `Tool.kt`, `TaskRunner.kt` -- add optional `val projectId: String? = null` to `ConversationWorkspace.Project` and `ToolContext`; populate `ToolContext.projectId` from the resolved `ConversationWorkspace.Project` in `TaskRunner.Task` (verified unchanged on approval resume).
- `data/…/Repositories.kt` -- pass `row.projectId` in `RoomConversationPort.workspace(id)` when constructing `ConversationWorkspace.Project(it, row.projectId)`.
- `scheduler/…/ScheduleTools.kt` (new), `scheduler/src/test/…/ScheduleToolsTest.kt` (new) -- `ScheduleToolProvider(scheduler, systemZone)` implementing `ToolProvider` with `schedule_create`, `schedule_list`, `schedule_update`, and `schedule_delete` (`requiresWorkspace = false`). Pure `assess`/`describe` emitting typed `UiText` keys (`card.schedule.create`, `card.schedule.list`, `card.schedule.update`, `card.schedule.delete`) and typed args (`prompt`, `kind`, `triggerAtMillis`, `hour`, `minute`, `days`, `zoneId`, `scheduleId`, optional `enabled`); `execute` enforces `context.projectId` scoping via `SchedulerPort` (`observeAll().first()` check against immutable `projectId`, then `create`/`update`/`setEnabled`/`delete`).
- `app/…/LumynoidApp.kt` -- register `ScheduleToolProvider(scheduleManager)` in `AppGraph.runner`'s `ToolRegistry` alongside `userland` (always registered, independent of `userland` availability).
- `app/…/ToolCards.kt`, `ChatRows.kt`, `Formatters.kt`, `strings.xml`, `app/src/test/…/ToolCardsTest.kt` -- map `card.schedule.*` titles and field labels in `ToolCards.kt`, reuse `Formatters.formatDateTime`/`formatTime` to render full prompt text (untruncated) and formatted schedule time visibly above `ToolDetails` on `ApprovalCard` (and formatted summary in `ActionLogScreen`/`actionTarget`), and add unit tests for card titles, fields, and formatting.

## Tasks & Acceptance

**Execution:**
- [x] `core/…/Ports.kt`, `Tool.kt`, `TaskRunner.kt`, `data/…/Repositories.kt` -- propagate verified `projectId` from `ConversationWorkspace.Project` into `ToolContext` without breaking existing callers.
- [x] `scheduler/…/ScheduleTools.kt` -- implement `ScheduleToolProvider` (`schedule_create`, `schedule_list`, `schedule_update`, `schedule_delete`) with strict schema/arg validation, pure `assess`/`describe`, `PERSISTENT`/`DESTRUCTIVE`/`READ_ONLY` risk classes, and `context.projectId` scoping over `SchedulerPort`.
- [x] `app/…/LumynoidApp.kt`, `ToolCards.kt`, `ChatRows.kt`, `strings.xml` -- wire `ScheduleToolProvider` into `AppGraph.runner` and render `card.schedule.*` titles, full prompt text, and `Formatters`-formatted schedule times visibly on `ApprovalCard` and `ActionLogScreen`.
- [x] `scheduler/src/test/…/ScheduleToolsTest.kt`, `data/src/test/…/PersistenceTest.kt`, `app/src/test/…/ToolCardsTest.kt` -- add JVM tests covering every matrix row: Project A create/Approve/Decline+alternative reply, cross-project/plain scoping isolation for list/update/delete, `DESTRUCTIVE` delete approval, invalid-arg `DENIED`, `Origin.Scheduled` hiding `schedule_*`, Project A scheduled run workspace resolution, and card rendering/formatting.

**Acceptance Criteria:**
- Given a fixture provider in Project A chat requesting `schedule_create`, when the card renders, it displays the full task text and formatted time; declining saves nothing and yields one text-only alternative reply, while approving saves the schedule under Project A and shows it on `ScheduleScreen`.
- Given schedules across plain chat, Project A, and Project B, when the model invokes `schedule_list`, `schedule_update`, and `schedule_delete`, each chat only accesses its own scope, update/delete require approval cards, and a scheduled run's `LlmRequest` never includes `schedule_*` tools.

## Implementation Notes

- Updated existing Room workspace equality assertions in `LegacyWorkspaceAdoptionTest.kt`, `PersistenceTest.kt`, `ProjectDeletionTest.kt`, and `ProjectUpgradeChecks.kt` to match the populated `ConversationWorkspace.Project(workspaceId, projectId)` returned by `RoomConversationPort.workspace(id)`.
- `ScheduleToolProvider` fails closed if a tool context ever carries a non-null `workspaceId` with a null `projectId`, and returns identical `"Schedule not found."` responses for missing and out-of-scope schedules so `schedule_update`/`schedule_delete` never leak schedule existence across scopes.
- `Formatters.formatDateTime` accepts nullable `zoneId` with an internal testable overload so `ToolCards` formats `Once`, `Daily`, and `Weekly` timing respecting the 24-hour preference in both Compose (`ApprovalCard`, `ActivityCard`, `ActionLogScreen`) and JVM tests.

## Plan Change Log

## Review Triage Log

- `[medium -> patch]` `scheduler/…/ScheduleTools.kt:152-197` (`ScheduleUpdateTool.execute`) — Verified: calling `scheduler.update(...)` before `scheduler.setEnabled(id, false)` on an enabled schedule fails with `ExactAlarmPermissionRequired` when exact alarm permission is revoked (`ScheduleManager.kt:144-152`) and transiently arms an alarm before cancelling it when permitted.
- `[medium -> patch]` `app/…/ToolCards.kt:65-146,182-200` (`ScheduleCardSummary`, `formatScheduleTiming`, `ScheduleSummaryBlock`) — Verified: when `zone_id` is explicitly supplied in `schedule_create`/`schedule_update`, `formatScheduleTiming` and `ScheduleSummaryBlock` omit `zoneId` above collapsed `ToolDetails`, making non-local timestamps/times misleading before approving a `PERSISTENT` schedule.
- `[low -> patch]` `app/…/ActionLogScreen.kt:195-208` & `app/…/ToolCards.kt:182-200` (`ActionDetail`, `ScheduleSummaryBlock`) — Verified: `ActionDetail` nests `ScheduleSummaryBlock`'s `SelectionContainer` inside its own `SelectionContainer` and immediately calls `CallFields(row.call.description)` without exclusions, duplicating `Schedule ID`, `Status`, and the full prompt back-to-back.

## Design Notes

- **Pure `assess`/`describe` for approval stability:** `schedule_create` and `schedule_update` validate syntax, ranges, and IANA `zone_id` (if provided) without calling `clock.nowMillis()` or Room inside `assess`/`describe`, preventing `APPROVAL_CHANGED` if time passes or timezone shifts before the user taps Approve; non-future `Once` timestamps are rejected cleanly by `SchedulerPort` in `execute` with `ToolOutcome(..., succeeded = false)`.
- **Visible schedule summary on `ApprovalCard`:** `ToolCards.kt` renders a dedicated schedule summary block above collapsed `ToolDetails` for `card.schedule.create`/`update`/`delete` showing full `prompt` text (no ellipsis truncation), `Formatters`-formatted timing (24-hour aware), and `scheduleId` when present, keeping raw JSON/risk inside `ToolDetails`.

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :app:testDebugUnitTest :app:compileProjectsCheckKotlin :data:testDebugUnitTest --tests "*MigrationTest*" --tests "*PersistenceTest.duplicateRunKey*" --tests "*PersistenceTest.scheduledTasks*" --tests "*PersistenceTest.deletingAConversationReferencedByAScheduledTask*"` -- all pass.
- `./gradlew :app:releaseClasspathReport` + `python .github/scripts/check_dependency_policy.py --report app/build/reports/dependency-policy/release-runtime-classpath.json --allowlist config/license-allowlist.txt` -- AD-17 passes.
- `./gradlew -q :core:dependencies --configuration runtimeClasspath` and `python .github/scripts/check_schema_claims.py --base origin/main` -- AD-1 passes and schema stays v8.

**Manual checks:**
- In debug build: ask chat in Project A to create a schedule → verify `ApprovalCard` shows full prompt & formatted time; test Decline (text alternative, nothing saved) and Approve (appears on `ScheduleScreen` under Project A); verify plain chat only sees plain schedules.
