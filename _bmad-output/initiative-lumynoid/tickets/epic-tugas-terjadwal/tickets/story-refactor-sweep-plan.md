---
title: 'Epic 3 refactor sweep'
type: refactor
ticket: '8'
created: '2026-12-02'
status: built
baseline_revision: 'b166b73f010dd0f804dfd01fb6444663e2ba4211'
route: full
route_source: auto
risk: low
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

**Problem:** Across Stories 3.1–3.7, Epic 3 accumulated dead `ExactAlarmPermissionRequired` result variants/UI branches (obsoleted by Story 3.7 paused storage), small pockets of duplicated helper logic (`ScheduleManager`, `ScheduleScreen`, `ScheduleOnboarding`, `ScheduleDayOfWeek` wire mapping, `ScheduleToolProvider` UI keys, `MainActivity` prefs keys, unused `EXTRA_TASK_ID`), and an outdated Epic 3 deferred-work resolution note in `_bmad-output/initiative-lumynoid/deferred-work.md`.

**Approach:** Perform a strictly bounded, behavior-preserving cleanup sweep across `:core`, `:scheduler`, `:app`, and `_bmad-output/initiative-lumynoid/deferred-work.md` — removing dead code and consolidating duplicated Epic 3 helpers without changing any observable behavior, persistence schema, or manifest permissions.

## Boundaries & Constraints

**Always:** Zero observable behavior changes across JVM unit tests and debug APK build. Keep `:core` pure Kotlin (AD-1), `:scheduler` depending only on `:core`, Room at v8 (zero schema changes), AD-17 dependencies intact, AD-24 manifest permissions untouched, and all `@SerialName` annotations unchanged (`SerialNamePolicyTest` passes). Preserve `Dao.hasScheduledTaskForProject` and `RoomProjectPort`'s `deleteProjectSchedules == null` fail-closed guard. Record deferred-work resolution accurately in `_bmad-output/initiative-lumynoid/deferred-work.md` (pointing remaining physical-device checks to Story 3.9).

**Never:** No new features, no behavior changes, no new permissions or dependencies, no edits to `1.json`–`8.json`, no edits to unrelated Epic 1/2/8 code, and no release/APK work (Story 3.9).

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| Existing Epic 3 unit suites (`:core`, `:llm`, `:scheduler`, `:app`, filtered `:data`) + `:app:assembleDebug` | Refactor sweep changes are applied | All existing tests and debug build compile and pass without weakening or deleting behavioral assertions |
| `ScheduleDayOfWeek.fromWireName` / `wireName` and `ScheduleToolProvider.UI_*` constants | Used by `ScheduleTools` and `ToolCards`/`ChatRows` | Exact same JSON/UiText wire keys and weekday formatting/round-trips as before |
| `exactAlarmSettingsTargets(packageName, sdkInt)` on API 31+ vs API < 31 | `openExactAlarmSettings` launches | API 31+ tries `ACTION_REQUEST_SCHEDULE_EXACT_ALARM` then `ACTION_APPLICATION_DETAILS_SETTINGS`; API < 31 tries `ACTION_APPLICATION_DETAILS_SETTINGS` once (no double fallback attempt) |
| `_bmad-output/initiative-lumynoid/deferred-work.md` Entry 2 | Audited against Stories 3.1–3.7 | Updated to record scheduled-task notifications and first-schedule `POST_NOTIFICATIONS` onboarding as implemented, with the physical-device check tracked in Story 3.9 |

</frozen-after-approval>

## Code Map

- `core/…/Ports.kt` -- remove dead `ScheduleCreateResult.ExactAlarmPermissionRequired` and `ScheduleUpdateResult.ExactAlarmPermissionRequired` variants; add `val wireName: String` and `companion object { fun fromWireName(name: String): ScheduleDayOfWeek? }` on `ScheduleDayOfWeek` (preserving `@SerialName` annotations, matching `ProviderKind`).
- `scheduler/…/ScheduleManager.kt` -- extract private `tryArmOrCancel(scheduleId, triggerAtMillis): Boolean` (deduplicating `update` and `setEnabled`) and private `insertOrRollback(task)` (deduplicating `create`).
- `scheduler/…/ScheduleTools.kt` -- remove the 5 unreachable `ExactAlarmPermissionRequired` `when` branches, replace local `parseDayOfWeek`/`wireName` with `ScheduleDayOfWeek.fromWireName`/`wireName`, and make `UI_*` field key constants `const val` (matching `CARD_*`).
- `app/…/ScheduleScreen.kt` -- remove dead `ExactAlarmPermissionRequired` branches, dead `ScheduleFormError.EXACT_ALARM_REQUIRED`, dead `EditScheduleDialog.canScheduleExactAlarms` parameter/effect/branch, duplicate `LaunchedEffect(canScheduleExactAlarms)` at L159-161, and call `task.isPaused(canScheduleExactAlarms)` directly.
- `app/…/ScheduleOnboarding.kt`, `ScheduleSupportTest.kt` -- remove redundant `isSchedulePaused` wrapper (test `task.isPaused(...)` directly), add `exactAlarmSettingsTargets(packageName, sdkInt)` and route `openExactAlarmSettings` through `launchFirstAvailableSettingsTarget` (adding unit tests for API 31+ and API < 31 targets).
- `app/…/ToolCards.kt`, `ChatRows.kt` -- replace duplicated weekday string mapping with `ScheduleDayOfWeek.fromWireName` and reference `ScheduleToolProvider.UI_*` constants instead of raw string literals.
- `app/…/ScheduleResultNotifications.kt`, `MainActivity.kt` -- remove unused `EXTRA_TASK_ID` extra in `ScheduleResultNotifications.kt`; hoist duplicated `"notification_permission"` / `"requested"` prefs constants in `MainActivity.kt`.
- `_bmad-output/initiative-lumynoid/deferred-work.md` -- update Entry 2's `resolution` to record Stories 3.5 & 3.7 completion and Story 3.9 device-check tracking.

## Tasks & Acceptance

**Execution:**
- [x] `core/…/Ports.kt`, `scheduler/…/ScheduleManager.kt`, `ScheduleTools.kt` -- remove dead `ExactAlarmPermissionRequired` variants/branches, add `ScheduleDayOfWeek.wireName`/`fromWireName`, expose `ScheduleToolProvider.UI_*`, and extract `tryArmOrCancel` + `insertOrRollback` in `ScheduleManager`.
- [x] `app/…/ScheduleScreen.kt`, `ScheduleOnboarding.kt`, `ToolCards.kt`, `ChatRows.kt`, `ScheduleResultNotifications.kt`, `MainActivity.kt` -- remove dead exact-alarm branches/duplicate effect/redundant wrapper/unused extra, unify `openExactAlarmSettings` onto `SettingsTarget`, reuse `ScheduleDayOfWeek.fromWireName` and `ScheduleToolProvider.UI_*`, and hoist `MainActivity` prefs constants.
- [x] `app/src/test/…/ScheduleSupportTest.kt`, `core/src/test/…/SerialNamePolicyTest.kt` (verify untouched/passing) -- update `isSchedulePaused` calls to `task.isPaused(...)` and add unit tests for `exactAlarmSettingsTargets` and `ScheduleDayOfWeek.fromWireName`.
- [x] `_bmad-output/initiative-lumynoid/deferred-work.md` -- update Entry 2 resolution for Epic 3 completion + Story 3.9 device check.

**Acceptance Criteria:**
- Given the refactored Epic 3 code, `:core:test`, `:llm:test`, `:scheduler:testDebugUnitTest`, `:app:testDebugUnitTest`, filtered `:data:testDebugUnitTest` (Epic 3 & migration cases), `:app:compileProjectsCheckKotlin`, `:app:compileDebugAndroidTestKotlin`, `:app:dexBuilderDebug`, and AD-1/AD-17/Room v8 schema checks pass locally with zero behavior regressions; full `:app:assembleDebug` and the unfiltered `:data:testDebugUnitTest` suite remain pending until Linux CI completes; and zero Epic 3 deferred review findings remain unresolved (`deferred-work.md` Entry 2 updated and Stories 3.1–3.7 triage logs verified clear).

## Implementation Notes

- Removed unreachable `ExactAlarmPermissionRequired` variants/branches across `:core`, `:scheduler`, and `:app`, consolidated `ScheduleDayOfWeek` wire mapping and `ScheduleToolProvider.UI_*` keys, extracted `insertOrRollback` and `tryArmOrCancel` in `ScheduleManager`, unified `openExactAlarmSettings` onto `exactAlarmSettingsTargets` + `launchFirstAvailableSettingsTarget`, removed redundant `isSchedulePaused` wrapper, `exactAlarmWarning` local state in `ScheduleScreen` (gating `ExactAlarmPermissionCard` solely on `!canScheduleExactAlarms`, with `ChatViewModel.refreshExactAlarmPermission(forceReconcile = ...)` reconciling any transient arm failure when permission is still granted), and unused `EXTRA_TASK_ID`, hoisted `MainActivity` notification-permission prefs constants, and updated `deferred-work.md` Entry 2.
- Verification (Windows local): `:core:test` (78), `:llm:test` (59), `:scheduler:testDebugUnitTest` (48), `:app:testDebugUnitTest` (76; 4 pre-existing `MarkdownSafetyTest` cases skipped on Windows), filtered `:data:testDebugUnitTest` (20), `:app:compileProjectsCheckKotlin`, `:app:compileDebugAndroidTestKotlin`, `:app:dexBuilderDebug`, AD-1 (`:core` runtime classpath), AD-17 (`182 modules checked`), and `check_schema_claims.py --base origin/main` all passed. Full `:app:assembleDebug` (requires Linux/Darwin for `:userland:buildUserlandNative`) and the unfiltered `:data:testDebugUnitTest` suite remain pending until Linux CI completes.

## Plan Change Log

## Review Triage Log

- Quick lens (`lenses_ran: [quick]`): 0 findings — all 11 modified files matched the plan, preserved observable behavior and architectural invariants (AD-1, AD-17, AD-19, AD-24, Room v8, `Dao.hasScheduledTaskForProject`, `RoomProjectPort` fail-closed guard), and resolved `deferred-work.md` Entry 2 accurately.

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :app:testDebugUnitTest :app:compileProjectsCheckKotlin :app:compileDebugAndroidTestKotlin :app:dexBuilderDebug :data:testDebugUnitTest --tests "*MigrationTest*" --tests "*PersistenceTest.duplicateRunKey*" --tests "*PersistenceTest.scheduledTasks*" --tests "*PersistenceTest.deletingAConversationReferencedByAScheduledTask*" --tests "*PersistenceTest.unfinishedTasks*"` -- local Windows checks pass (full `:app:assembleDebug` and unfiltered `:data:testDebugUnitTest` run in Linux CI).
- `./gradlew :app:releaseClasspathReport` + `python .github/scripts/check_dependency_policy.py --report app/build/reports/dependency-policy/release-runtime-classpath.json --allowlist config/license-allowlist.txt` -- AD-17 passes.
- `./gradlew -q :core:dependencies --configuration runtimeClasspath` and `python .github/scripts/check_schema_claims.py --base origin/main` -- AD-1 passes and schema stays v8.
