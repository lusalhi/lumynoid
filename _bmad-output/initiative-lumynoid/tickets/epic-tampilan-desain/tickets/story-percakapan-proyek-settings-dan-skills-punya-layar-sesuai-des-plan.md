---
title: 'Percakapan, proyek, Settings, dan Skills punya layar sesuai desain'
type: feature
ticket: '4'
created: '2026-12-07'
status: built
baseline_revision: '6db489feb5e7a6517b5c84d2109dc4eb332eb713'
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

**Problem:** Conversations, Projects and the Project screen still use stock Material. Settings and skill actions sit in the chat ⋮ menu. Four skill features have no Wonder artboard.

**Approach:**
- Restyle Conversations (with Projects merged in) and the Project screen to the Wonder Projects page.
- Add a Settings screen and a Skills screen (Library); install approval stays a card in chat.
- Delete the four undesigned skill features end to end.

## Boundaries & Constraints

**Always:**
- Decision 2026-12-07 (owner): delete these four features, overriding ticket `verify` ("setiap aksi menu chat lama masih bisa") and epic Done-when for them only:
  - install sample skill
  - install skill by name/link (discovery/search)
  - connect/revoke skill account (pairing)
  - pick a file for the next skill run
- Deletion rule: remove every symbol left without a caller, across app, core, userland, skillCheck/projectsCheck, skillTestCommon and tests. Keep:
  - Card title/field mappings and strings for `skill_account_pair`/`_read`, `skillInput`/`skillInputSha256`, so old event logs render (AD-10/C9).
  - `NpmSkillArchive` rejection of the `account` command family (security).
  - `BUNDLED_SOURCE`, `tool_skill_source_bundled`.
- Decision 2026-12-07 (owner): one story, not split.
- Decision 2026-12-07 (owner, revised): no install bottom sheet. Skills "Install skill" → pick package → open a new chat (titled after the package file) where the existing `skill_install` approval card appears; the user approves or declines there as today. The Install Review artboard is not built.
- Every remaining chat ⋮ action stays reachable:
  - New chat and Action log stay in ⋮.
  - AI provider, Web search and Install local npm skill move to Settings/Skills.
- Delete chat/project keeps today's rules and blocked states. Instructions keep the 2000 code-point limit.
- Only existing data:
  - Times come from `lastActivityAt`; "N chats" is counted from `projectId`.
  - "Needs you" uses the same `approvals` flow as `canDecide`.
  - Settings details show only values the code already computes.
- Existing strings win over sample text. New text is English in `strings.xml`; icon buttons get a `contentDescription`.

**Never:**
- New dependencies.
- New features:
  - project rename
  - Appearance and Crash reports rows
  - file/package counts
  - last-message previews
  - skill uninstall/detail screen
  - "Every transaction needs your OK" line

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error Handling |
|---|---|---|---|
| Waiting chat | pending approval in conversation X | X in Needs you with signal dot, "waiting for your OK" | gone when decided |
| Blocked delete | running or scheduled chat | Delete disabled + existing hint | — |
| Interrupted project delete | `deleting` project | row "Deleting · paused" + Finish deleting (existing resume) | resume disabled while running |
| Install from Skills | valid package picked | new chat opens with the approval card | invalid → `chat_skill_package_invalid` |
| Over limit | instructions > 2000 | Save disabled, existing error | save failure toast as today |

</frozen-after-approval>

## Code Map

- `app/.../ChatViewModel.kt` -- `Screen` enum :53.
  - Delete: `installSampleSkill` 675, discovery (`requestSkillInstall` 696, `SkillDiscovery`, `SkillSourceChoices` 58, `skillDownloads` ctor 96-99), `connectSkillAccount`/`revokeSkillAccount`/`skillAccountIds`, skill input (`pickSkillInput` 801, `selectedSkillInput`, `send` 855-860 input arg).
  - Keep: `pickSkillPackage`, `proposeSkillInstall`, `readSkillSelection`, `submitConversationAction` 864.
  - `pickerChat` 822 needs `screen == CHAT` and must be widened for the Skills entry.
  - `approvals` 148 → expose waiting conversation ids.
- `app/.../LumynoidApp.kt` -- delete `sampleSkill` 84, `skillDownloads` 93, `skillAccounts` 92 (+ its core wiring at 177); delete the asset `assets/skills/sample/SKILL.md`.
- `app/.../skill/` -- delete `SkillDownloads.kt`, `SkillAccountSessions.kt`.
- `core/.../TaskRunner.kt` -- delete `submitSkillSearch` 241, `SkillAction.Search`/`Pair`, `runSkillSearch` 976, `submitSkillPair` 262, the pairing constants, `skillSearch` param 79; `web/WebTools.skillSearch`.
- `core/.../SkillAccount.kt`, `CliSkillRuntime.kt` (`accounts`, `Selection.Account`, `SkillInput`), `AndroidCliSkillRuntime.kt`, `userland/IsolatedSkillWorker.kt` 78/186-192.
- `app/.../Screens.kt` -- `ChatSettingsMenu` ~470-570 keeps New chat and Action log only; remove `SkillSourceDialog`, `SkillSettingInput`, the composer skill-input row 294-302.
- `app/.../MainActivity.kt` -- routes ~151-340; picker launchers 197-253.
- `app/.../ConversationScreens.kt` -- `ConversationListScreen` 43, `ProjectsScreen` 184 (merge into Conversations), `ConversationRow` 347, `InstructionsDialog` 436 (→ full-screen editor).
- Settings targets:
  - `Screen.PROVIDER`
  - `Screen.WEB_SEARCH_SETTINGS`
  - `CallLimitSetting` (ProviderScreens.kt:263, `TaskSettings`)
  - `ScheduleOnboardingDialog` (ScheduleOnboarding.kt:301), `openNotificationSettings`
  - version via PackageManager (CrashHandler.kt:43)
- Skills data: `SkillCatalog.active()` (suspend) → `SkillArtifact` (id, version, sha256, installSource, cli).
- Tests:
  - Delete: SkillInstallationUiTest, SkillDiscoveryUiTest, TaskRunnerTest search tests 1693-1810, pairing tests (SkillRunTest:75, SkillEgressTest 80-130/174-223, SkillRuntimeUiTest:187), input tests.
  - Edit:
    - SkillRuntimeUiTest local-package test, which drops `requestSkillInstall`/`pickSkillInput`
    - WebSourceConfirmationTest :361 and the ⋮ taps
    - SkillApprovalCheck.kt
    - WebSearchFallbackTest:441
    - ChatDesignTest:101

## Tasks & Acceptance

**Execution:**
- [ ] Deletions per the Code Map and the deletion rule, including strings 21-44 (keep `chat_skill_package*`, `chat_skill_archive_unsupported`).
- [ ] `ConversationScreens.kt` -- Conversations per Design Notes; Project screen + ⋮ (Edit instructions, Delete project); full-screen instructions editor; delete sheets.
- [ ] `SettingsScreen.kt`, `SkillsScreen.kt` (new) + `Screen.SETTINGS`/`SKILLS` + routing.
- [ ] `app/src/test/.../ScreensDesignTest.kt` -- pure grouping (Needs you / Today / Earlier), time label, project chat count, delete-blocked rule.

**Acceptance Criteria:**
- Given light/dark, screens match the Projects, Settings and Skills artboards.
- Given any remaining former ⋮ action, it is reachable from Settings or Skills.
- Given the build, no source set references a deleted symbol.

## Implementation Notes

- Deviations: the Task limit row opens the provider screen, where the limit editor lives. The battery row counts 3 steps (notifications, exact alarms, battery). The skill meta line is `id · source · version`.
- Install from Skills: `installSkillPackage` opens a new chat titled after the package file; the approval card decides as before.
- Removed beyond the four features: `UnsupportedSkillArchive` and `chat_skill_archive_unsupported` (no thrower left after review #5).
- Verification 2026-12-07 after review patches: the full CI unit set, `assembleDebug`, `compileDebugAndroidTestKotlin`, `userland:assembleDebugAndroidTest`, `checkDependencyPolicy`, `compileSkillCheckKotlin` and `compileProjectsCheckKotlin` all pass. ScreensDesignTest 7/7.
- Not run: androidTests and the skillCheck/projectsCheck diagnostics on a device; the visual check against the artboards waits for the 10.4–10.5 phone check.

## Plan Change Log

## Review Triage Log

Loop 0 — quick lens (omp openai-codex/gpt-6.2-sol, high): high 1, medium 4, low 6, false 1; 8 patched, 4 rejected, 1 deferred.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | `LocalDate.ofInstant` crashes on API 29-33 | high | patch | minSdk 29 (app/build.gradle.kts:20); no desugaring; used at ConversationGrouping.kt:29,31,49. Replaced with `atZone().toLocalDate()`. |
| 2 | Skill id can collide with fixed LazyColumn keys | low | patch | Keys "intro"/"footer" etc. share the list with `key = it.id`; direct fix: prefix the key. |
| 3 | Settings shows stale Task limit after saving | medium | patch | `closeProvider` returns to SETTINGS without `loadSettingsData()`. |
| 4 | Web Search via Settings loses the chat draft | low | rejected | Leaving chat for Conversations always dropped the draft before this change; the failure-block Web Search pill still goes direct and keeps it. |
| 5 | Invalid package shows `archive_unsupported` | medium | patch | Old package path let the `IllegalArgumentException` fall to `chat_skill_package_invalid`; the new code wraps it. |
| 6 | Project ⋮ Delete enabled while blocked | medium | patch | The menu item ignores `canDeleteProject`; the Delete Project Blocked artboard shows it disabled with a hint. A busy-chat hint missing in the sheet after a late race is low and rejected. |
| 7 | Scheduled + waiting row loses calendar icon | low | rejected | The waiting dot takes precedence, as in the artboard; "Scheduled" is still in the chat. |
| 8 | Instructions save failure has no toast | false | rejected | Before this change the failure was inline text too (6db489f ConversationScreens.kt:477-482). |
| 9 | Skill input not removed end to end | medium | patch + defer | `readInput()` removed from bootstrap.cjs. The fd 3 slot and `hasInput` stay: they are the isolated-process wire layout, verifiable only on a device. Deferred to 10.6. |
| 10 | Strings and docs advertise deleted features | medium | patch | `tool_skill_public_internet`, `tool_field_skill_offline_commands`, docs/context-extensions.md:19-52. |
| 11 | androidTests bypass the new navigation | low | rejected | The SAF picker cannot be driven in instrumentation; the fixture mounts ChatScreen alone. Navigation is covered by the 10.4-10.5 phone check. |

## Design Notes

- **Screen header:** back 22 in a 44 h row, title 28/34 semibold, tracking −0.28, padding h20.
- **Group label:** 12 sp semibold uppercase, tracking 0.72, text3 ("Needs you" in signalText).
- **Rows:** py12, gap 12, bottom border; title 15 medium, subtitle 13 text3, time 12 text3.
  - Waiting: an 8 dp signal dot, subtitle in signalText.
  - Scheduled: calendar_clock 14 text2.
  - Project: a 36 dp fill tile (radius 10) with folder 17.
- **Conversations header actions:** calendar_clock (Schedules), settings gear. "New project" link 13 medium with folder_plus 15.
- **FAB:** 52 dp signal pill with plus 18 and "New chat"; in a project, the existing new-chat string. Shadow 0 8 24 −6.
- **Settings:**
  - Groups: Assistant (AI providers, Web search, Skills "N installed", Task limit with mono value); On this phone (Notifications On/Off, Battery and autostart → onboarding dialog); About (version, no chevron).
  - Rows: icon 18, title 15 medium, detail 13 text3, chevron 16 text3.
- **Skills:**
  - Header: "Install skill" primary pill, intro 15 text2, guidance card (fill, radius 14, file_text).
  - Installed list: label + count, rows with a signal tile, id 15 medium, mono meta `id · source · version`, footer info line.
- **Delete sheets:** trash_2 in error, title 20 semibold, existing body text, Cancel secondary / Delete (error-filled).

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :data:testDebugUnitTest :app:testDebugUnitTest :userland:testDebugUnitTest` -- pass.
- `PATCHELF=/tmp/lumynoid-patchelf-7Z5SAE/usr/bin/patchelf ./gradlew :app:assembleDebug :app:compileDebugAndroidTestKotlin :userland:assembleDebugAndroidTest :app:checkDependencyPolicy` -- pass.
- Compile the skillCheck and projectsCheck build types (find task names in `app/build.gradle.kts`) -- pass.

**Manual checks:** phone check after 10.5 (second debug APK).
