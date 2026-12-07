---
title: 'Refactor sweep'
type: refactor
ticket: '6'
created: '2026-12-07'
status: built
baseline_revision: '24f50eee60e18922cf3ba3c2de4025bc25e5c1bf'
route: oneshot
route_source: auto
risk: low
review: quick
review_source: pinned
lenses_ran: [quick-omp-gpt-6.2-sol-high]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Stories 9.1–9.5 left three cleanup items. (1) Two Alpine device checks (`approvalDenialThenInstallAndBuiltInOperations`, `codingReplaceRequiresCurrentApproval`) still expect `TaskFailed(APPROVAL_DENIED)`, although a declined task ends as `TaskFinished` since `3aec09f`; the launcher reports 11/13. (2) SHA-256 hex digests are written five separate ways in `userland` (`CodingTools.sha256`, `CodingRuntime.matchesDigest`, `PackagePlan.digest`, `sha256Hex` x2 in `PackagePlans.kt`). (3) `PackagePlans` and `UserlandRuntime` each carry an identical private `schema(properties)` builder.

**Approach:** Make the two checks accept either terminal the way the glibc checks already do, keeping each check's other assertions. Keep one internal `sha256Hex(bytes)` and `sha256Hex(file)` plus one internal object-schema builder in `userland`, and point the existing callers at them with identical results. The streaming digest in `Rootfs.download` stays as is. The PRoot exit-status patch from 9.4 is not cleanup (it changes the runtime's behavior and needs a native build and a phone run); it stays in `deferred-work.md` and needs its own ticket. Do not widen download sources, weaken approvals, or change runtime limits.

</frozen-after-approval>

## Implementation Notes

Oneshot: about 60 changed lines across `userland` main and the device checks; no new behavior. Scope came from `deferred-work.md` entries and the review triage logs of 9.1–9.5, per the ticket.

- New `userland/.../Digests.kt` holds `sha256Hex(bytes)`, `sha256Hex(file)` (moved from `PackagePlans.kt`) and `strictObjectSchema` (replaces the two private `schema` copies). `CodingTools.sha256`, `CodingRuntime.matchesDigest`, `PackagePlan.digest` and the device checks' `sha256` call them; `Rootfs.download` keeps its streaming digest.
- Device checks: `approvalDenialThenInstallAndBuiltInOperations` uses the existing `assertDeclined`; `codingReplaceRequiresCurrentApproval` keeps its earlier read-result assertion, so it only checks the terminal through a new top-level `assertDeclinedTerminal` that `assertDeclined` shares.
- Left out on purpose: the PRoot exit-status patch (9.4's deferred entry). It changes runtime behavior and needs a native build and a phone run, so it stays in `deferred-work.md` for its own ticket.
- Verification: the Gradle command below finished BUILD SUCCESSFUL with the skip init script. The instrumentation APK was installed on `emulator-5554` and the two fixed checks plus `companionDeleteWorkspaceUsesProductionRootsOffline` passed (3/3).

## Plan Change Log

## Review Triage Log

Review pass 1 (quick, omp openai-codex/gpt-6.2-sol high): 1 patched, 1 patched by recording, 2 rejected.

| Finding | Verdict / route | Evidence and change |
| --- | --- | --- |
| The file-read check's `sha256` now uses the production helper, so a casing regression would pass | low / patch | Real: the check compares the app's digest against an expectation. The check's own formatter is restored with a comment saying why. |
| Cleanup ledger has no disposition for the two Alpine checks or the PRoot item | low / patch | `deferred-work.md`: `resolution:` on the Alpine entry, `disposition:` on the PRoot entry (own ticket needed). |
| Replacement-denial check does not reassert the tool results after the terminal | low / rejected | The old check asserted only the terminal and file content too; the decline path adds no recorded result today. A guard for a state not shown reachable. |
| Verification does not show a glibc install and execution on a device | low / rejected | The sweep ticket's glibc tests are the JVM suites `PackagePlansTest`, `PackageRunTest` and `PackageLifecycleTest`, which passed in the Gradle run. The digest helper only moved. The phone run for 9.2–9.5 stays owed and is shared with 9.7. |

## Verification

- `./gradlew :userland:testDebugUnitTest :data:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug :userland:compileDebugAndroidTestKotlin --init-script <skip.init.gradle>` -- expected: BUILD SUCCESSFUL (`:userland:buildSkillRuntime` disabled, no patchelf 0.18.0 on this machine, as in 9.2–9.5).
- On the Redroid emulator (`emulator-5554`), run `approvalDenialThenInstallAndBuiltInOperations` and `codingReplaceRequiresCurrentApproval` from the userland checks; both must pass.
