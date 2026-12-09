---
title: 'Story 6.12 — Remove the isolated skill runtime'
type: refactor
ticket: 12
created: '2026-12-09'
status: built
baseline_revision: 'dae932b7d06dfc5bda0a47bdf3591e9f7567b255'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The app still ships a second runtime for skills: Termux Node as `libskill_*.so`, an `isolatedProcess` worker, an egress broker, the `skill_run` tool, the financial gate, and a `skillCheck` build type. The 2026-12-09 decision drops all of it (AD-14, AD-20, AD-21). Skill scripts will run through PRoot from 6.13.

**Approach:** Delete the isolated CLI path end to end: code, build, CI, APK check, and tests. Keep the npm archive as a plain skill package with no runtime. Old installed CLI skills keep reading as instruction skills, their command grants are dropped, and old chats still render their cards from the stored strings.

## Boundaries & Constraints

**Always:**
- `RiskAssessment.FINANCIAL` stays as a value and in the generic approval gate (AD-7).
- Keep every card key, label, icon, risk label and string for old `skill_run`, `skill_account_*` and `skill_financial_*` cards.
- Keep `FailureReason.SKILL_*`.
- Install stays app-origin via `TaskRunner.submitSkillInstall` with one `skill_install` card.
- The approval still binds the SKILL.md sha256, and for a package also the archive sha256 and package name.
- Old `installed-skills/<id>.json` records with a `"cli"` object still load. The archive bytes stay stored, because 6.13 migrates them to folders.

**Never:**
- No new install source, folder storage, `/skills` mount or `skill_read`. That is 6.13.
- No change to the 4,096-char instruction cap, `ContextAssembler`, or package tools.
- Do not delete `tools/skill-runtime-spike/` or `tools/userland-spike/`. They are evidence for 6.2/6.10; 6.16 decides.
- No Room schema change.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Upgrade with CLI skill | Record with `"cli":{sha256,archive}` and `offlineCommands:[["status"]]` | `active()` returns the skill with its instructions and archive hash. The command grant is ignored. | — |
| Tampered old record | `"cli"` archive whose hash differs from `cli.sha256` | Skill skipped | null, no crash |
| New npm install | Local `.tgz` with `package/SKILL.md` + `package/package.json` (name, version = SKILL version), no `bin`/`main` | Install card shows skill, version, SKILL sha256, source, local archive name, package, archive sha256. No entrypoint or offline-commands field. | Invalid archive → existing `chat_skill_package_invalid` |
| Old chat history | Stored `skill_run` / `skill_account_read` / `skill_financial_execute` cards, FINANCIAL approval events | Open with their labels, no crash | — |
| Leftover staging | `cacheDir/skill-*.snapshot`, `filesDir/skill-runtime/` | Deleted at main-process start | Logged and retried next start |

</frozen-after-approval>

## Code Map

- `core/.../core/CliSkillRuntime.kt` -- delete. Move `String.isSkillDocumentName()` (:232) into `SkillCatalog.kt` first.
- `core/.../core/FinancialSkill.kt` -- delete.
- `core/.../core/NpmSkillArchive.kt`:
  - Rename `CliSkillPackage` → `SkillPackageArchive` (packageName, sha256, archive bytes).
  - `parse` keeps: the gzip/tar reader and limits, `package/SKILL.md`, `package/package.json`, the name regex, and version == SKILL version.
  - Drop `entrypoint`, `offlineCommands`, `requireOfflineMetadata`, `npmBinName` and `dependencyFields`.
- `core/.../core/SkillCatalog.kt`:
  - `cli` → `npmPackage: SkillPackageArchive?`.
  - Drop `approvedOfflineCommands`.
  - `withInstallApproval(source, localDocumentName)` without commands. Source rules are unchanged: bundled for a document, local or https for a package.
- `core/.../core/TaskRunner.kt`:
  - Remove the `cliSkillRuntime` ctor param (:78) and the runtime/financial checks in `submitSkillInstall` (:233-246).
  - Remove the `skillRun` branches and the `SkillApproval*Exception` catches in the tool loop (:843-903). The FINANCIAL `when` arm stays.
  - `registryFor` (:926): filter `SKILL_INSTALL`/`SKILL_RUN` names, nothing injected.
  - `verifyInstall` (:963-971).
  - `installDescription`: drop `skillEntrypoint` and `skillOfflineCommands`, keep `package`/`skillArchiveSha256`.
- `data/.../InstalledSkillStore.kt`:
  - Writer emits `"package":{sha256,archive}`.
  - Reader accepts `"package"` or legacy `"cli"` with the same shape.
  - `installApproval.offlineCommands` is optional and ignored.
  - `MAX_ENCODED_ARCHIVE_CHARS` from `SkillPackageArchive`.
- `app/.../app/skill/{AndroidCliSkillRuntime,SkillEgress,SkillWebSocket}.kt` -- delete.
- `app/.../app/skill/SkillDocuments.kt` -- delete only `skillResponse`.
- `app/.../app/LumynoidApp.kt`:
  - Remove `cliSkills` (:82), `cliSkillRuntime =` (:164) and the `:skill` early return (:335).
  - Add a `"LegacySkillRuntimeCleanup"` step to `removeLegacyUserlandData` (:197). It deletes `cacheDir/skill-*.snapshot` and `filesDir/skill-runtime`.
- `app/.../app/ChatViewModel.kt` -- remove `cliSkillsAvailable` (:121) and its gate (:708); use the renamed parser.
- `app/.../app/MainActivity.kt:360`, `SkillsScreen.kt` -- drop `canInstall` and the `skills_unavailable` state; install is always offered.
- `app/src/main/res/values*/strings.xml`:
  - Reword `skills_guidance_body`: no "setup commands".
  - Remove `skills_unavailable`.
  - Keep all `tool_*skill*` / `tool_risk_*` strings.
- `CardFields.kt`, `ToolCards.kt` -- no change; their key sets serve old history.
- `userland/.../userland/skill/` -- delete the folder (IsolatedSkillWorker, SkillRuntimeService, SkillDescriptors).
- `userland/src/main/AndroidManifest.xml` -- drop the service (leave an empty `<manifest/>` or delete the file).
- `userland/build.gradle.kts`:
  - Delete `BuildSkillRuntime`, `skillTools`, `skillRuntimeOutput`, `buildSkillRuntime`, and the `libskill_*` keepDebugSymbols.
  - Delete the two `addGeneratedSourceDirectory(buildSkillRuntime…)` calls (:104-105).
- `app/build.gradle.kts` -- delete the `skillCheck` buildType (:57-62), `libskill_*` (:77), and the `skillFixture` sourceSets (:92-95).
- `tools/skill-runtime/` -- delete.
- `tools/userland/verify-apk.py` -- delete the skill section and `--skill-jni-dir`. Fail if any `lib/*/libskill_*` or `assets/skill-runtime/` entry exists.
- `.github/workflows/ci.yml` -- drop `--skill-jni-dir` and the patchelf step (:36-39). Nothing in `tools/userland` uses patchelf.
- `.github/workflows/release.yml` -- drop :127-133 and `--skill-jni-dir` (:158). Keep the patchelf at :69 (rootfs job).

## Tasks & Acceptance

**Execution:**
- [ ] Task 0, at the baseline before any deletion, capture real legacy fixtures:
  - With the old `InstalledSkillStore` and the `npmArchive(...)` test helper, write a record that has a JS `bin` and a non-empty `lumynoid.offlineCommands` grant. Commit it byte-for-byte as a `:data` test resource. The legacy and tampered matrix rows read this file, not output from the new writer.
  - Build the old-parser-valid CLI fixture `.tgz` for the phone check into `build/diagnostics/skill-cli-upgrade/` and record its SHA-256 in Implementation Notes.
- [ ] Core: the `CliSkillRuntime.kt`, `FinancialSkill.kt`, `NpmSkillArchive.kt`, `SkillCatalog.kt` and `TaskRunner.kt` changes above. The runner must no longer know any skill runtime.
- [ ] Data: `InstalledSkillStore.kt` writes the new package format and reads both formats.
- [ ] App: delete the three files above. Edit `LumynoidApp`, `ChatViewModel`, `MainActivity`, `SkillsScreen`, `SkillDocuments` and the strings. Remove `src/skillCheck/` and `src/skillTestCommon/`.
- [ ] Userland: delete the skill package and the manifest service, and clean up gradle.
- [ ] Build/CI: `app/build.gradle.kts`, `tools/skill-runtime/`, `verify-apk.py`, both workflows.
- [ ] Tests:
  - Delete `SkillRunTest`, `SkillEgressTest`, `SkillRuntimeUiTest`.
  - Fix `SkillInstallationTest` (cliCalls fixture), `InstalledSkillStoreTest` and `LegacyNodeCleanupTest`.
  - Add tests for every I/O matrix row: the legacy record including a command grant, a tampered legacy record, a package without bin, the install card fields, and old-history labels in `ChatDesignTest`.
  - Add a `runLegacyCleanups` test for the new step.

**Acceptance Criteria:**
- Given a clean checkout, when `./gradlew :app:assembleDebug --dry-run` runs, then no skill-runtime task is listed (nothing downloads Node or Termux skill libraries), and `verify-apk.py` passes on the built APK while rejecting any `libskill_*`.
- Given the tool registry for a user task with skills installed, when the model's tool list is built, then `skill_run` is absent.
- Given `grep -rn "skill_run\|SkillRun\|CliSkill\|isolatedProcess\|libskill"` over main sources, then only card-history mappings and strings match.

## Design Notes

Keeping the archive inside the record costs nothing now. It also gives AD-21's one-time 6.13 migration the original files with no re-download. Dropping the `bin`/dependency rules turns npm into a plain packaging format, as the ticket says ("folder skill tanpa runtime").

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :app:testDebugUnitTest :userland:testDebugUnitTest` -- expected: all pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success, no `buildSkillRuntime` in `--dry-run`.
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass; `unzip -l` shows no `libskill_`.
- `./gradlew tasks --all | grep -i skillCheck` -- expected: no output.

**Manual checks:**
- Owner phone check:
  1. Install v0.5.0.
  2. On the Skills screen, install the fixture `.tgz` from `build/diagnostics/skill-cli-upgrade/`.
  3. In a chat, run one `skill_run` so that chat holds the card.
  4. Install the new debug APK over it.
  5. Check:
     - The skill is still listed and the agent follows its instructions.
     - The old chat opens.
     - No crash.
  - Account and financial cards are covered by unit tests. They are checked on the phone only if v0.5.0 can produce them with the fixture.

## Implementation Notes

- Task 0 fixtures were captured at baseline `dae932b` with the pre-6.12 `InstalledSkillStore` and the `npmArchive(...)` test helper:
  - Store record (JS `bin`, grant `[["status"]]`, local source `alpha-1.0.0.tgz`): `data/src/test/resources/legacy-skill/alpha-cli-grant.json`, byte-for-byte.
  - Phone fixture: `build/diagnostics/skill-cli-upgrade/cli-upgrade-fixture-1.0.0.tgz`, SHA-256 `9c6d95de35bf8e4092bdeb9e16d278d3c1ba1d728ab6d7bb618b7805d975f5e0`. Skill `cli-upgrade-fixture` 1.0.0, `bin` `index.cjs`, offline grant `[["status"]]`. Its SKILL.md tells the agent to answer "the fixture word" with `LUMYNOID-UPGRADE-OK`, and to run `skill_run` with `["status"]` when asked to run the fixture. The old parser accepted it.
- Beyond the Code Map: the unused `:skill` process entry was removed from the app manifest, and `docs/context-extensions.md` (Epic 6 section) and one README line no longer describe the runtime or the Skill Test APK.
- The acceptance grep also matches the `SKILL_RUN` registry filter in `TaskRunner` (kept on purpose) and the `LegacySkillRuntimeCleanup` step and its helpers (the step name the plan asks for).
- Phone check caveat: v0.5.0 is the release build (`dev.lusalhi.lumynoid`, release key). The debug APK is `dev.lusalhi.lumynoid.debug` with the debug key, so it installs beside v0.5.0 and sees none of its data. The upgrade check needs matching variants: a release pre-release over v0.5.0, or a v0.5.0 debug build followed by this debug build.

## Plan Change Log

## Review Triage Log

Pass 1 — quick lens (omp `openai-codex/gpt-6.2-sol`, high). Verdicts: 0 high, 0 medium, 2 low patched, 1 low rejected, 3 false/rejected.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | Legacy cleanup runs only from `MainActivity.onStart`, not on alarm/package-replaced starts | false | reject | The ticket says the runtime data is cleaned "saat app dibuka setelah pembaruan". The new step uses the same hook as the three earlier legacy cleanups. |
| 2 | Local archive name over 160 chars is dropped from the install card | low | reject | Pre-existing: `withInstallApproval` had the same `isSkillDocumentName` filter at baseline. The card still shows the local-source row. A rare case, and the fix adds a branch. |
| 3 | Source grep still matches the `skill_run` registry filter and `LegacySkillRuntimeCleanup` names | false | reject | Both are named by the plan's Code Map. The fix would edit this build's plan. |
| 4 | Old-history test builds rows by hand and never decodes stored events | low | patch | It is real that nothing proved persisted pre-6.12 `financial`/`skill_run` approvals still decode. Added a decode test of the stored JSON. |
| 5 | Failure-and-retry cleanup test returns early when no warning was logged, even if a deletion failure was swallowed | low | patch | Real for the early-return branch. It now asserts the folder is gone before returning. |
| 6 | The phone procedure installs a debug APK over release v0.5.0 (different package and key) | false | reject (plan edit) | The fix would edit this plan. Handled at presentation with a matching-variant upgrade procedure. |
- Two `ApprovalRequested` events were captured at baseline `dae932b` from that version's `SkillRunTool.describe` and `TaskEventJson`: a `skill_run` (risk `egress`) and a `skill_financial_execute` (risk `financial`). They are saved in `data/src/test/resources/legacy-skill/skill-approval-events.jsonl`. `PersistenceTest.storedSkillRuntimeApprovalsFromBefore612StillDecode` inserts them as raw rows and reads them back through `RoomEventRepository`.
