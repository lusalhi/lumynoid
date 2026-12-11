---
title: 'Story 11.6 — Refactor sweep after the free shell'
type: refactor
ticket: '6'
created: '2026-12-11'
status: built
baseline_revision: '8e3cd5a0329a7a76add628e0dc7764b810efb15e'
route: full
route_source: auto
risk: low
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Stories 11.1–11.5 left duplicates across `shell_exec` and the process tools, names that still say "package run" for the shell guest, two literals of `"shell_exec"` in `:core`, one deletable-chat check written twice, and comments that describe the old tool or per-task-only folders.

**Approach:** Fold each identical duplicate into one helper, rename leftover identifiers, drop one always-empty parameter, and fix stale comments and KDoc. Behaviour does not change. Items that could change behaviour or that no JVM test covers are skipped or deferred, each with a reason in the Disposition table.

## Boundaries & Constraints

**Always:**
- Every model-visible and user-visible text stays byte-identical: tool names, schemas, descriptions, error and output text, card keys and fields, strings.
- Before each swap, confirm at HEAD that the pieces really are identical. If they differ, drop the item and log it in Implementation Notes.
- Existing tests pass unchanged. A test changes only to follow a renamed, moved or removed symbol.

**Never:**
- No change to on-disk folder names (`tmp`, `process-tmp`, `process-skills`, `process-logs`), TaskEvent field names (`viaConversationGrant`, `conversationGrantOffered`, `conversationGrant`) or resource keys (`grant_strip_*`, the process plurals).
- No change to `withShellRoot` lock placement, supervisor signalling, `synchronized(active)`, the start wait, poll and stop-grace timings, the delete phase order or the block/unblock `finally` shape.
- No change to the manifest, `network_security_config.xml`, process separation (`:preview`, `:serverpreview`), WebView factories or the `package_run` history entries.
- No edit to `tools/userland/supervisor.c` (a comment edit forces a native rebuild).

**Decisions (owner, 2026-12-11):**
- `installedRoot`/`withInstalledRoot` stay as `internal` test queries; only their KDoc is rewritten (U18). No test changes.
- A Sonnet subagent builds; omp `openai-codex/gpt-6.2-sol` (high) reviews.
- The plan stays whole (about 2,400 tokens).

</frozen-after-approval>

## Code Map

Paths: `core/…`, `data/…`, `app/…`, `userland/…` = `<module>/src/main/kotlin/dev/lusalhi/lumynoid/<module>/`. Item ids match the Disposition table.

- `userland/ShellExec.kt` -- `PackageRunGuest` :38 (U12); `ShellTempFolders` KDoc :50-54 (U21); `name = "shell_exec"` :110 (U15); command/cwd parse :146-149, `text()` :159, `guestDirectory()` :161 (U1); timeout parse :150-155 (U2); project/workspace field :174-177 (U4); `targetOf` :201 (U6); HOME + env :206-213 (U5, pure part only); `RUN_CARD_CHAT_WORKSPACE` (U16); comment :24 (U13).
- `userland/BackgroundProcessTools.kt` -- parse :141-143, `integerIn` :83, field :158-161, `take(TARGET_LIMIT)` :166, :281, env :224-235, `afterExit = {}` :241.
- `userland/BackgroundProcesses.kt:42` -- `BackgroundGuest.afterExit`, always `{}` (U19). `UserlandProcesses.kt:178` unused default; `UserlandRuntime.kt:188` outer param (keep the inner `scratchCleanup`).
- `userland/PackagePlans.kt` -- `runGuest`/`languageGuest` :446, :454 (U12); comments :438, :462 (U13); `installedRoot`/`withInstalledRoot` :486-502 (U18).
- `userland/LanguageOperations.kt:15`, `UserlandRuntime.kt:55`, `SkillWorkingCopies.kt:15-20` -- U12, U13, U21.
- `userland/src/checks/…/UserlandChecks.kt:999,1136` -- stale comments (U13).
- `core/Tool.kt:178,193-194`, `core/TaskRunner.kt:1141-1143` -- `"shell_exec"` literal twice, `"schedule_"` inline (C1, C2). Keep the two sets apart: the prefix hides five tools, `GRANTABLE_TOOLS` grants two.
- `core/ContextAssembler.kt:67,86,191-198`, `TaskRunner.kt:794` -- `canRunSkillScripts`/`canRunScripts` (C8); named args in `SkillToolsTest`, `SkillInstallationTest`.
- `data/Repositories.kt` -- deletable check :317-321 vs :329-334 (C3); `withContext(IO) { processes() }` :198-199, :307-308 (C4); duplicate KDoc for `processes` (C5); `revokeShellGrant` :253 and `LumynoidData.kt:50`, named arg `app/LumynoidApp.kt:72` (C10).
- `app/ToolCards.kt:284,765-768` -- comments (B1, B2). `AgentService.kt:166`, `LumynoidApp.kt:121`, `BackgroundProcessList.kt:59` -- the same RUNNING count (A4); `WAKE_LOCK_RENEW_MS` (AN4).

## Tasks & Acceptance

**Execution:**
- [x] `userland/ShellExec.kt`, `BackgroundProcessTools.kt` -- shared command/cwd parse, timeout via `integerIn`, project/workspace field, target cut, and a pure env+HOME helper; inline the two forwarders; `name = SHELL_EXEC_CARD` -- U1, U2, U4, U5, U6, U15.
- [x] `userland/ShellExec.kt`, `PackagePlans.kt`, `LanguageOperations.kt`, `app/CardFields.kt` + tests -- rename `PackageRunGuest` → `ShellGuest` (KDoc names `/tmp`), `runGuest` → `shellGuest`, `RUN_CARD_CHAT_WORKSPACE` → `CARD_CHAT_WORKSPACE`; `skills` param → `skillCopies` -- U12, U16, U17.
- [x] `userland/BackgroundProcesses.kt`, `BackgroundProcessTools.kt`, `UserlandProcesses.kt`, `UserlandRuntime.kt` + `BackgroundProcessesTest` -- remove `afterExit` from `BackgroundGuest` and the unused default -- U19.
- [x] `userland/…` and `UserlandChecks.kt` -- fix the comments and KDoc of U13, U21; make `installedRoot`/`withInstalledRoot` `internal` and rewrite their KDoc as test queries (U18).
- [x] `core/Tool.kt`, `TaskRunner.kt`, `ContextAssembler.kt` + tests -- one internal `SHELL_EXEC` constant, a named `schedule_` prefix, rename to `canRunShell` -- C1, C2, C8.
- [x] `data/Repositories.kt`, `LumynoidData.kt`, `app/LumynoidApp.kt` -- private `isDeletable` predicate called at both current spots, one `processPort()` helper, one KDoc, `revokeShellGrant` → `revokeConversationGrant`; align the chat/conversation wording in TaskRunner comments -- C3, C4, C5, C10.
- [x] `app/ToolCards.kt`, `AgentService.kt`, `LumynoidApp.kt`, `BackgroundProcessList.kt` -- comments, one `runningCount` helper, `WAKE_LOCK_RENEW_MILLIS`, import order in the four files -- B1, B2, A4, AN4, D1.
- [x] `_bmad-output/initiative-lumynoid/deferred-work.md` -- append the entries for the rows marked "deferred, new entry".

**Acceptance Criteria:**
- Given the sweep is applied, when the Verification commands run, then every test passes with no assertion changed.
- Given any `shell_exec`, `shell_process_*` or package card, when it is shown, then its key, risk and fields are unchanged from the baseline.
- Given the Disposition table, when the story closes, then each row is done, rejected or skipped with a reason, or deferred with a `deferred-work.md` entry.

## Implementation Notes

- All rows marked "do" were applied; every pair was identical at HEAD, so no item was dropped.
- U2: `integerIn` moved from `BackgroundProcessTools.kt` to `ShellExec.kt` (internal) and now parses `timeoutSeconds`; the accepted values are the same (a non-string number in 1..900).
- U19: `startDetached` keeps its `afterExit` parameter (the test and `UserlandRuntime` pass it); only the default was removed. `BackgroundProcessesTest` changed only the guest lambda arity.
- U5: `ShellExecTool.guestEnvironment(root)` is the pure env+HOME helper; `directories.home(scope)` and the lock placement are unchanged.
- C1: one `internal const val SHELL_EXEC` at the top of `Tool.kt`; the registry has a named `SCHEDULE_PREFIX`.
- C4/C5: private top-level `processPort(processes)` in `Repositories.kt` carries the single KDoc; the two constructor parameters point to it.
- AN4: built by a Sonnet subagent with only `WAKE_LOCK_RENEW_MS` renamed. The orchestrator then also renamed `WAKE_LOCK_TIMEOUT_MS` to `WAKE_LOCK_TIMEOUT_MILLIS`, so the two constants in `AgentService` match. The value is unchanged.
- Two deferred entries appended to `deferred-work.md`.
- Review patches (findings 3, 5, 6) were applied by the orchestrator, not the implementation subagent: KDoc and one constant.
- Verification after the patches passed: the full unit tests, the 3 debug APK builds and verify-apk. The old-name `git grep` returns nothing. No device run.

## Plan Change Log

## Review Triage Log

Quick lens: omp `openai-codex/gpt-6.2-sol` (high), loop 0. 6 findings: 0 high, 0 medium, 4 low, 2 false. Patched 3, rejected 3.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | The two deferred entries are missing from the patch | false | reject | The staged diff left out `_bmad-output`. The reviewer itself found both entries in `deferred-work.md`. |
| 2 | `WAKE_LOCK_TIMEOUT_MS` renamed outside AN4 | low | reject | Identifier only, value unchanged. It finishes AN4's aim of consistent suffixes in one file. Recorded under Implementation Notes. |
| 3 | `ownerPrefixes` still hard-codes `"schedule_"` beside `SCHEDULE_PREFIX` | low | patch | The two can drift. `ownerPrefixes` now uses `SCHEDULE_PREFIX` (a compile-time const, so the order of declaration does not matter). |
| 4 | `CommandAndFolder` adds an allocation per parse | false | reject | One small object per parse, on a path that already builds a `Request` and runs once per card or call. No user or developer harm. |
| 5 | `ShellGuest` KDoc describes the shell binds, but pip and npm use the same interface with other binds | low | patch | KDoc only: the binds are now described as the caller's choice, with `shell_exec` as the example. |
| 6 | `SkillWorkingCopies` KDoc still says `<root>/<taskId>/` and task-only | low | patch | KDoc only: the path is now `<root>/<id>/`, the id is a task's or a process's, and `prepare` and `release` say the same. |

## Design Notes

**Disposition.** U = userland scan, C = core/data scan, A/AN/B/D = app scan, R = earlier review findings.

| Items | Route | Reason |
|---|---|---|
| U1, U2, U4, U6, U12, U13, U15, U16, U17 (identifiers only), U19, U21; C1, C2, C3, C5 (KDoc only), C8, C10 (identifiers/comments); A4, AN4, B1, B2, D1 | do | identical duplicates, leftovers or stale text |
| U18 | do, KDoc + `internal` | owner decision; tests keep using them |
| U5 | do, partly | pure env+HOME helper only; no call moves across the lock |
| C4 | do | same line twice; still runs before the gate |
| U3 | skip | the schema is model-visible and no test pins it |
| U7, U8, U10, U11, C6 | skip | error handling, `synchronized`, cleanup context or commit order differ |
| U9, U20, C7, C11, A5, A9, AN2 | skip | too little gain, or the two values have different contracts |
| U14 | skip | `supervisor.c` comment forces a native rebuild |
| A1, A6, A10 | skip | lifecycle code with no JVM test (6.16 precedent) |
| A2, A3, A7, A8, AN3, AN5 | skip | layout, network rule or state-lag differences |
| C9 | skip | Epic 6 history key, out of scope |
| S1, S2 | skip | deliberate second guards on approval rules |
| S3 ContextAssembler skill sentence ("fresh for each run", names only `shell_exec`) | deferred, new entry | model-visible text; a fix is new scope |
| 11.5 service workers may survive `deleteAllData` | deferred, new entry | unverified; settle in the Epic 11 phone check |
| PRoot exit status of a signalled tracee (now reached through `shell_exec`) | deferred | existing `deferred-work.md` entry |
| R: 11.1 #6; 11.2 #2, #4, #5, #6, #8; 11.3 #2, #5; 11.4 #1, #4; 11.5 #1, #2, #3, #6; 11.4 "aborted delete still revokes" | rejected | reasons stand in each story's Review Triage Log; fixes would change behaviour |

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: all pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success (`UserlandChecks` still compiles).
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.
- `git grep -nE "PackageRunGuest|runGuest|RUN_CARD_CHAT_WORKSPACE|canRunSkillScripts|canRunScripts"` -- expected: no match.
