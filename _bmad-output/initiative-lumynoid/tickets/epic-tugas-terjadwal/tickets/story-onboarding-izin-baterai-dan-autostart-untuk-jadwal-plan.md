---
title: 'Permission, battery, and autostart onboarding for schedules'
type: feature
ticket: '7'
created: '2026-12-02'
status: built
baseline_revision: 'c0b02adfe0bc988659ff8e5dc2f2a869054e50ce'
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

**Problem:** Creating or enabling a schedule without exact-alarm permission currently fails instead of saving the schedule as paused, first-schedule creation from the Schedules screen or chat does not trigger notification/exact-alarm onboarding, and users have no in-app battery-optimization exemption request or OEM autostart reliability guide.

**Approach:** Replace Story 3.1's save rejection on exact-alarm denial with paused storage (`enabled = true, nextFireAtMillis = null`) across `ScheduleManager` (`create`, `update`, `setEnabled`) and `ScheduleTools`, fix `rearmAll()` to automatically arm paused `Once`/`Daily`/`Weekly` rows once permission is granted (and disable already-passed paused `Once` rows without catch-up), add `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` within AD-24's allowlist, display paused schedule states with an exact-alarm Settings action on `ScheduleScreen`, and present a first-schedule onboarding + reusable reliability guide covering notification permission, exact-alarm Settings, battery-optimization exemption, and static OEM autostart instructions (`Xiaomi/Redmi/POCO`, `Samsung`, `Oppo/Realme/OnePlus`, `Vivo`, and generic fallback).

## Boundaries & Constraints

**Always:** Keep `:core` pure Kotlin (AD-1), `:scheduler` depending only on `:core`, and Room at v8 (no schema migration; paused schedules reuse `enabled = true, nextFireAtMillis = null`). Only add `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` to `AndroidManifest.xml` (explicitly permitted by AD-24; update `CrashReportTest` manifest allowlist). Derive all package URIs from `context.packageName` (never hardcode `dev.lusalhi.lumynoid`). Never fall back to inexact alarms when exact-alarm permission is denied (C3). Keep all UI strings in English in `strings.xml`.

**Never:** No Room migration or edits to `1.json`–`8.json`, no permissions outside AD-24's allowlist, no Epic 4 changes, no refactor sweep cleanup (3.8), and no release/APK work (3.9). Never fire catch-up runs for a paused `Once` schedule whose timestamp already passed while paused.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| Exact-alarm permission is denied (or `scheduleExact` throws `SecurityException`) | User creates (`ScheduleScreen` or chat `schedule_create`), edits an enabled schedule, or re-enables a schedule | Schedule is persisted paused (`enabled = true, nextFireAtMillis = null`), zero alarms are armed, `ScheduleCreateResult.Created` / `ScheduleUpdateResult.Updated` reports `pausedForPermission = true`, `ScheduleScreen` displays the row as Paused with a Settings button, and the schedule does not run while paused |
| One or more paused schedules (`Once` future, `Once` already passed, `Daily`, `Weekly`) exist | User grants exact-alarm permission in Settings (triggering `ScheduleLifecycleReceiver` / `MainActivity.onResume` -> `rearmAll()`) | Future `Once`, `Daily`, and `Weekly` rows automatically arm and persist their computed `nextFireAtMillis` without reopening any form; already-passed paused `Once` rows are disabled (`enabled = false, nextFireAtMillis = null`) with zero catch-up runs |
| First schedule is created (from `ScheduleScreen` OR via chat `schedule_create` approval) | `ScheduleManager.create` succeeds | Triggers `POST_NOTIFICATIONS` runtime request on API 33+ (when not yet granted) and opens the schedule reliability onboarding dialog/sheet once (persisted via `SharedPreferences`), offering notification status, exact-alarm Settings, battery exemption request, and OEM autostart guide |
| `Build.MANUFACTURER` / `Build.BRAND` is Xiaomi, Redmi, POCO, Samsung, Oppo, Realme, OnePlus, Vivo, iQOO, or another OEM | User views the reliability / autostart guide | Displays the matching static brand instructions (`Xiaomi/Redmi/POCO`, `Samsung`, `Oppo/Realme/OnePlus`, `Vivo`) or generic fallback, plus a button opening the resolved OEM/app Settings page when available |
| User taps the battery-optimization exemption button | `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` launches (with fallback if unresolvable) | Opens the system battery exemption dialog for `package:${context.packageName}`, and returning refreshes the exemption status on `onResume` |

</frozen-after-approval>

## Code Map

- `core/…/Ports.kt` -- add `val pausedForPermission: Boolean = false` to `ScheduleCreateResult.Created` and `ScheduleUpdateResult.Updated` (default `false` preserves source compatibility).
- `scheduler/…/ScheduleManager.kt`, `ScheduleTools.kt` -- add optional `onScheduleCreated: (ScheduledTask, Boolean) -> Unit = { _, _ -> }` to `ScheduleManager`; persist paused (`enabled = true, nextFireAtMillis = null`) instead of rejecting on exact-alarm denial/`SecurityException` in `create`, `update`, and `setEnabled`; update `rearmAll()` to arm future paused `Once` rows, persist `Once` `nextFireAtMillis` in Phase 2, disable already-passed paused `Once` rows without catch-up, and keep `nextFireAtMillis = null` during zone-shift when permission is denied. Update `ScheduleTools.kt` to drop the `enabled = true` permission pre-check and include `"paused_for_exact_alarm_permission": true` in tool output JSON when paused.
- `app/src/main/AndroidManifest.xml`, `app/src/test/…/CrashReportTest.kt` -- declare `android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` (AD-24) and add it to `CrashReportTest.mainManifestDeclaresOneSafeFileProvider`.
- `app/…/ScheduleOnboarding.kt` (new) -- pure `AutostartBrand` classifier (`autostartBrandFor(manufacturer, brand)` covering Xiaomi/Redmi/POCO, Samsung, Oppo/Realme/OnePlus, Vivo/iQOO, generic), `autostartGuideRes(brand)`, `isSchedulePaused(task, canScheduleExactAlarms)`, battery exemption helpers (`isIgnoringBatteryOptimizations`, `openBatteryOptimizationSettings`), OEM autostart Settings launcher that tries direct intents and falls back to app details, and the Compose `ScheduleOnboardingDialog` / guide UI.
- `app/…/LumynoidApp.kt`, `ChatViewModel.kt`, `MainActivity.kt`, `ScheduleScreen.kt`, `strings.xml` -- emit `scheduleCreated` events from `ScheduleManager`'s `onScheduleCreated` in `AppGraph`, track `ignoringBatteryOptimizations`, `notificationsGranted`, and first-schedule onboarding trigger (persisted in `SharedPreferences`) in `ChatViewModel`, trigger `POST_NOTIFICATIONS` + onboarding dialog in `MainActivity.Root()` (covering both `ScheduleScreen` and chat `schedule_create`), render paused status badges on `ScheduledTaskRow`, add a reusable "Background reliability" action on `ScheduleScreen`, and add English strings in `strings.xml`.
- `scheduler/src/test/…/ScheduleManagerTest.kt`, `ScheduleToolsTest.kt`, `app/src/test/…/ScheduleSupportTest.kt` -- update the 4 Story 3.1/3.3 exact-alarm rejection tests in `ScheduleManagerTest` to paused-storage semantics, add `rearmAll()` tests for paused future/expired `Once` + `Daily`/`Weekly` + zone-shift-while-denied, add paused tool tests in `ScheduleToolsTest`, and add `ScheduleSupportTest` unit tests for OEM brand mapping, paused status classification, and battery/autostart intent resolution.

## Tasks & Acceptance

**Execution:**
- [x] `core/…/Ports.kt`, `scheduler/…/ScheduleManager.kt`, `ScheduleTools.kt` -- add `pausedForPermission` flag, save paused on exact-alarm denial in `create`/`update`/`setEnabled`, fix `rearmAll()` for paused `Once`/zone-shifts, add `onScheduleCreated` hook, and update `ScheduleTools`.
- [x] `app/src/main/AndroidManifest.xml`, `app/src/test/…/CrashReportTest.kt` -- declare `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` (AD-24) and update manifest permission test.
- [x] `app/…/ScheduleOnboarding.kt`, `strings.xml` -- implement manufacturer brand classification, static OEM autostart guides, battery-exemption and OEM/app settings intent launchers, paused-row helper, and Compose onboarding/guide dialog with English strings.
- [x] `app/…/LumynoidApp.kt`, `ChatViewModel.kt`, `MainActivity.kt`, `ScheduleScreen.kt` -- wire first-schedule onboarding trigger (screen + chat) with `POST_NOTIFICATIONS` request, refresh battery/notification/exact-alarm states on resume, render paused rows cleanly on `ScheduleScreen`, and expose the reliability guide button.
- [x] `scheduler/src/test/…/ScheduleManagerTest.kt`, `ScheduleToolsTest.kt`, `app/src/test/…/ScheduleSupportTest.kt` -- update and add JVM unit tests covering every matrix row.

**Acceptance Criteria:**
- Given exact-alarm permission revoked on API 34+, creating a schedule from `ScheduleScreen` or chat saves it as paused (does not fire); granting permission in Settings automatically arms it with its next fire time without reopening the form.
- Given a user creating their first schedule from either `ScheduleScreen` or chat, notification permission is requested when not granted, the onboarding guide shows brand-specific autostart text for `Build.MANUFACTURER` (with generic fallback) and a Settings button, and tapping the battery option opens the system exemption dialog.

## Implementation Notes

- Added `pausedForPermission: Boolean = false` to `ScheduleCreateResult.Created` and `ScheduleUpdateResult.Updated`; `ScheduleManager` now persists paused schedules (`enabled = true, nextFireAtMillis = null`, Room v8 unchanged) when exact-alarm permission is denied or throws `SecurityException`, guards `onAlarmFired` and `AppGraph.runner.isScheduledRunActive` against firing paused rows, and automatically arms future paused `Once`/`Daily`/`Weekly` rows (and disables expired paused `Once` rows without catch-up) in `rearmAll()`.
- Declared `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` in `AndroidManifest.xml` (AD-24, updated `CrashReportTest`), created `ScheduleOnboarding.kt` with `AutostartBrand` classification (`Xiaomi/Redmi/POCO`, `Samsung`, `Oppo/Realme/OnePlus`, `Vivo/iQOO`, generic), direct `resolveFirstAvailableTarget` intent launching using `context.packageName`, and `ScheduleOnboardingDialog` + paused status UI on `ScheduleScreen`.
- Persisted first-schedule onboarding state (`pending`/`shown` in `SharedPreferences("schedule_onboarding")`) in `AppGraph` backed by `pendingFirstScheduleOnboarding: StateFlow<Boolean>` so first-schedule onboarding survives `MainActivity` destruction and process restarts for both `ScheduleScreen` and chat `schedule_create`.

## Plan Change Log

## Review Triage Log

- `[medium -> patch]` `app/…/ScheduleOnboarding.kt:280-300` — Verified: gating OEM/settings intents on `pm.resolveActivity(...) != null` without `<queries>` causes Android 11+ package-visibility filtering to skip launchable OEM activities straight to app-details fallback, and `resolveFirstAvailableTarget` was unused by the launcher.
- `[medium -> patch]` `app/…/LumynoidApp.kt:73-74,92-94` & `app/…/ChatViewModel.kt:195-201` — Verified: `MutableSharedFlow(replay = 0)` drops the first-schedule onboarding event if `MainActivity`/`ChatViewModel` is destroyed before an approved chat `schedule_create` finishes in `AgentService`.
- `[medium -> patch]` `app/…/LumynoidApp.kt:116-121` — Verified: `TaskRunner.isScheduledRunActive` did not check `task.nextFireAtMillis != null`, allowing a schedule paused in the race window before `admissionLock` to be admitted.
- `[low -> patch]` `app/…/ScheduleScreen.kt:809-823` & `app/…/ScheduleOnboarding.kt:434-450` — Verified: unweighted leading `Text` in horizontal `Row`s can squeeze trailing `"Settings"` button and status text at narrow widths or large font scales.
- `[low -> patch]` `scheduler/…/ScheduleTools.kt:121-136,631-636` — Verified: `schedule_list` emitted a stale `next_fire_at_millis` alongside `paused_for_exact_alarm_permission: true` when exact-alarm permission was revoked on previously armed schedules.

## Design Notes

- **Zero-migration paused representation:** Persisting paused schedules as `enabled = true, nextFireAtMillis = null` keeps Room at v8, automatically includes them in `enabledScheduledTasks()` for `rearmAll()` when permission is granted, and distinguishes them from user-disabled schedules (`enabled = false`).
- **Unified screen + chat trigger:** Emitting `onScheduleCreated` from `ScheduleManager.create()` into an `AppGraph` `SharedFlow` observed by `ChatViewModel` ensures first-schedule onboarding triggers identically whether the schedule was created on `ScheduleScreen` or approved via `schedule_create` in chat, without false triggers on cold start.

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :app:testDebugUnitTest :app:compileProjectsCheckKotlin :app:compileDebugAndroidTestKotlin :data:testDebugUnitTest --tests "*MigrationTest*" --tests "*PersistenceTest.duplicateRunKey*" --tests "*PersistenceTest.scheduledTasks*" --tests "*PersistenceTest.deletingAConversationReferencedByAScheduledTask*" --tests "*PersistenceTest.unfinishedTasks*"` -- all pass.
- `./gradlew :app:releaseClasspathReport` + `python .github/scripts/check_dependency_policy.py --report app/build/reports/dependency-policy/release-runtime-classpath.json --allowlist config/license-allowlist.txt` -- AD-17 passes.
- `./gradlew -q :core:dependencies --configuration runtimeClasspath` and `python .github/scripts/check_schema_claims.py --base origin/main` -- AD-1 passes and schema stays v8.

**Manual checks:**
- On API 34+ emulator with exact-alarm permission revoked: create a schedule -> verify it displays as Paused and does not fire; grant permission in Settings -> verify it becomes active with next fire time without reopening the form; verify notification dialog on first schedule, brand-matched autostart guide, and system battery-optimization dialog.
