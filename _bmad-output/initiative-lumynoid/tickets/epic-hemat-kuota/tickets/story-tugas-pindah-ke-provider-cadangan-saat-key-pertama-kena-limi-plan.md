---
title: '4.1 — Continue a task on a backup provider'
type: feature
ticket: 1
created: '2026-11-25'
status: built
baseline_revision: '90ff5c8e9b796f341b94fb2017919fa22c043372'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Chat fails when the active provider hits its limit, even when the user has another provider configured.

**Approach:** Let the user order backup providers and pick a saved model for each. Route each LLM request through the active model first, then the configured backups. Show a typed chat activity line when a backup answers.

## Boundaries & Constraints

**Always:** Preserve the active selection and existing data. Only explicitly enabled backups receive requests, each with its own credential. Keep status in an in-memory `RouterState` flow. Count every provider request against the task's existing budget, including retries; skipped providers cost nothing. Keep `TaskRunner.submit` and `TaskRequest` unchanged. Only the runner appends events; never include keys, endpoints, or provider error bodies in switch events.

**Never:** Rotate after a text or tool delta, or on unrelated errors. Do not implement model capability filtering, quota display, context trimming, scheduling, or the release. The migration adds nullable context limits; 4.2 supplies their values.

## I/O & Edge-Case Matrix

| Scenario | Input / state | Expected behavior |
|---|---|---|
| Limit | Primary returns 429 before a delta | Try backups in order; honor `Retry-After` or use 60 seconds. Skip the primary on later calls during cooldown; retry once eligible. |
| Rejected key or exhausted quota | `AuthFailed` or `QuotaExhausted` before a delta | Skip that provider until restart or its configuration changes. A missing secret needs no network attempt. |
| Partial or other failure | Any text/tool delta already seen, or non-rotation error | Propagate the original error; do not replay the request. |
| No route | All configured candidates unavailable | Return a typed exhaustion failure with a chat message. If another eligible attempt would exceed the task budget, return the existing budget failure instead. |

</frozen-after-approval>

## Code Map

Source paths below use each module's existing `src/main/kotlin/dev/lusalhi/lumynoid/<module>` package root unless a different path is stated.

- `:llm/LlmRouter.kt` is the production `LlmPort`; `:llm/Wire.kt` normalizes HTTP failures for both adapters. `:core/Llm.kt` owns stream metadata. Keep the adapters vendor-specific and do not buffer text or tool deltas.
- `:core/TaskRunner.kt`: `readReply` feeds the normal loop and Decline follow-up; count attempts and capture routing here without moving retries into the runner. `:core/TaskEvent.kt` owns stored names and JSON.
- `:core/Ports.kt` and `:llm/ProviderAdmin.kt` own provider records and settings writes. `:data/Repositories.kt` maps Room rows; `:app/LumynoidApp.kt` assembles the router and admin.
- `:app/ProvidersViewModel.kt` and `:app/ProviderScreens.kt` own settings state and controls. `:app/ChatRows.kt` and `:app/Screens.kt` project typed events into chat. User-facing copy lives in `app/src/main/res/values/strings.xml`.

## Tasks & Acceptance

**Execution:**
- [x] `:core/Ports.kt`, `:data/{Entities,Dao,Repositories,LumynoidDatabase,LumynoidData,Migrations}.kt`, `data/schemas/` — add provider backup rank/model and model context limit in an additive migration. Preserve metadata on existing provider/model saves; atomically write the ordered backup selection. Use 7→8 unless Epic 3 has claimed 8 on main.
- [x] `:llm/ProviderAdmin.kt`, `:app/{ProvidersViewModel,ProviderScreens}.kt` — expose backup settings through the admin port; allow enable/disable, reorder, and model selection without modifying the active choice. Invalidate status for the provider whose configuration changed, including key edits; an old in-flight failure must not restore a cleared block.
- [x] `:core/Llm.kt`, `:llm/{LlmRouter,Wire}.kt`, `:app/LumynoidApp.kt` — add typed route/attempt metadata and a bounded, streaming attempt loop. Handle valid `Retry-After` delay or date and expose read-only status; derive the switch reason from the primary failure or skip. Inject elapsed time for cooldown tests.
- [x] `:core/{TaskRunner,TaskEvent}.kt`, `:app/{ChatRows,Screens}.kt`, `app/src/main/res/values/strings.xml` — enforce remaining budget on both reply paths. Persist a switch only for a completed reply from a different provider, with display names and a typed reason; show it before the reply and retain task recovery semantics. Use a new serial-named failure reason for route exhaustion, reusable by 3.5.
- [x] Extend `LlmRouterTest`, `ProviderAdminTest`, `TaskRunnerTest`, `MigrationTest`, and chat projection verification for the matrix, saved settings, and typed activity. Document backup setup in `README.md`.

**Acceptance Criteria:**
- Given a v7 install, when upgraded, then providers, selected model and existing data remain, backups are off until configured, and context limits are unknown.
- Given two providers and a 429 from the primary, when a chat runs, then the backup answers, the activity identifies both providers and the reason, and the next chat skips the primary during cooldown. Given a tool or text delta before failure, no backup request occurs.
- Given a budget of one remaining request or a chain with no available provider, when the task cannot continue, then it shows the corresponding failure and sends no excess calls.

## Implementation Notes

- Room KSP exported schema 8. The targeted Gradle command passed 96 JVM tests, including the mock HTTP → production router → runner scenario and chat projection. No Android handset or AVD was available for visual verification.
- After review fixes, 141 JVM tests passed across the seven targeted suites, including both wire adapters and a loopback test proving that OkHttp does not replay a provider POST on `503 Retry-After: 0`.

## Plan Change Log

## Review Triage Log

Quick pass: 2 high, 5 medium, 0 low, 0 false, 0 maybe-false.

| Location | Verdict | Route | Evidence |
|---|---|---|---|
| `Wire.kt` / `LumynoidApp.kt` | high | patch | Ktor translates the string payload to a replayable OkHttp body. OkHttp 4.10 retries a 503 with `Retry-After: 0` without going through the router. |
| `ProviderAdmin.nameFor` / `LlmRouter` | high | patch | Unnamed custom providers can have an authority including userinfo or port as their saved name. Durable activity must not copy the generated authority. |
| `LlmRouter` dispatch | medium | patch | Flow emission invokes the downstream collector before opening the adapter; a completed disable in that interval does not revoke the captured backup. |
| `ProviderAdmin.setBackups` rank edits | medium | patch | Deleting a preceding backup changes a rank and revokes an unchanged candidate in the current reply's snapshot. |
| `ProviderAdmin.select` | medium | patch | Promoting a blocked backup to a different model only changes `active`; the previous generation still owns the block on that provider. |
| `ProviderAdmin.setBackups` failed write | medium | patch | The status mutation precedes the Room transaction and survives its rollback. |
| `Wire.retryAfterMillis` | medium | patch | Java's RFC 1123 formatter allows a time without seconds; an invalid past date bypasses the default cooldown. |

All seven findings patched and covered by the targeted verification; none deferred.

## Verification

- `./gradlew :core:test --tests '*TaskRunnerTest' :llm:test --tests '*LlmRouterTest' --tests '*ProviderAdminTest' :data:testDebugUnitTest --tests '*MigrationTest' :app:testDebugUnitTest --tests '*ToolCardsTest'` — routing, budget, persistence, and projection pass.
- On a device, use two fixture providers and exercise backup setup and chat. No device or AVD is available at kickoff; if still unavailable, verify mock HTTP → production router → runner events and chat projection, and report the visual limit.
