---
title: 'Story 11.6 — Refactor sweep after the free shell'
type: refactor
ticket: '6'
created: '2026-12-11'
status: ready-for-dev
baseline_revision: '8e3cd5a0329a7a76add628e0dc7764b810efb15e'
route: full
route_source: auto
risk: low
review: ''
review_source: ''
lenses_ran: []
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
- [ ] `userland/ShellExec.kt`, `BackgroundProcessTools.kt` -- shared command/cwd parse, timeout via `integerIn`, project/workspace field, target cut, and a pure env+HOME helper; inline the two forwarders; `name = SHELL_EXEC_CARD` -- U1, U2, U4, U5, U6, U15.
- [ ] `userland/ShellExec.kt`, `PackagePlans.kt`, `LanguageOperations.kt`, `app/CardFields.kt` + tests -- rename `PackageRunGuest` → `ShellGuest` (KDoc names `/tmp`), `runGuest` → `shellGuest`, `RUN_CARD_CHAT_WORKSPACE` → `CARD_CHAT_WORKSPACE`; `skills` param → `skillCopies` -- U12, U16, U17.
- [ ] `userland/BackgroundProcesses.kt`, `BackgroundProcessTools.kt`, `UserlandProcesses.kt`, `UserlandRuntime.kt` + `BackgroundProcessesTest` -- remove `afterExit` from `BackgroundGuest` and the unused default -- U19.
- [ ] `userland/…` and `UserlandChecks.kt` -- fix the comments and KDoc of U13, U21; make `installedRoot`/`withInstalledRoot` `internal` and rewrite their KDoc as test queries (U18).
- [ ] `core/Tool.kt`, `TaskRunner.kt`, `ContextAssembler.kt` + tests -- one internal `SHELL_EXEC` constant, a named `schedule_` prefix, rename to `canRunShell` -- C1, C2, C8.
- [ ] `data/Repositories.kt`, `LumynoidData.kt`, `app/LumynoidApp.kt` -- private `isDeletable` predicate called at both current spots, one `processPort()` helper, one KDoc, `revokeShellGrant` → `revokeConversationGrant`; align the chat/conversation wording in TaskRunner comments -- C3, C4, C5, C10.
- [ ] `app/ToolCards.kt`, `AgentService.kt`, `LumynoidApp.kt`, `BackgroundProcessList.kt` -- comments, one `runningCount` helper, `WAKE_LOCK_RENEW_MILLIS`, import order in the four files -- B1, B2, A4, AN4, D1.
- [ ] `_bmad-output/initiative-lumynoid/deferred-work.md` -- append the entries for the rows marked "deferred, new entry".

**Acceptance Criteria:**
- Given the sweep is applied, when the Verification commands run, then every test passes with no assertion changed.
- Given any `shell_exec`, `shell_process_*` or package card, when it is shown, then its key, risk and fields are unchanged from the baseline.
- Given the Disposition table, when the story closes, then each row is done, rejected or skipped with a reason, or deferred with a `deferred-work.md` entry.

## Implementation Notes

## Plan Change Log

## Review Triage Log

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
