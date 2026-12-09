---
title: '9.11 App without bundled Node and packages'
type: refactor
ticket: '11'
created: '2026-12-09'
status: built
baseline_revision: '042a7c603e8d148577eb783e18ed5ad4d5eab45d'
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

**Problem:** The app still ships a pinned Node 22 with its npm, `@lumynoid/json-tools`, and the built-in tools `shell_npm_install` and `shell_run_script`. The agent cannot use that Node for real work, so it installs a second one from Debian (~493 MB). AD-28 says the app bundles no packages.

**Approach:**
- Delete the pinned Node, bundled npm, json-tools, the two tools, and the probe's Node check from build, APK, runtime, UI, checks and docs.
- At start, delete the old `files/userland-node` and `files/coding-installs` folders.
- Epic 8 legacy adoption counts only `workspaces/<id>`.
- Coding work uses packages the user installs (9.9).
- The skill Node runtime (`libskill_node.so`, Epic 6) is untouched.

## Boundaries & Constraints

**Always:**
- **Removed:**
  - `NodeRuntime.kt`, `CodingRuntime.kt` (including `CodingFormatResult`), `assets/coding/**` and `assets/lumynoid-userland-node.properties`;
  - the Node installer in `UserlandRuntime`, `startBuiltInGuest`, the `privateHome`/`GUEST_HOME`/`prepareBindPoints` path, and the `NPM_CONFIG_*` env;
  - `RuntimeOperation.VERSIONS`;
  - the INSTALL/FORMAT operations in `CodingTools`;
  - the build-time Node fixture (`StageNodeFixture`, `stageNodeFixture`, `nodeTestAssets`, and their uses in `app` and `tools/userland-check`).
- **`shell_runtime_probe`:** keeps only `list_workspace`. It runs through the plain glibc guest with the workspace bind, and passes with no Node anywhere.
- **`shell_runtime_setup`:** installs only the Debian base rootfs. Its description, its `pending()` and its card args no longer mention Node.
- **`shell_read_file`, `shell_create_file`, `shell_replace_file`:** unchanged.
- **Startup cleanup:**
  - `removeLegacyNodeAndInstalls(files)` in `Rootfs.kt` deletes `userland-node` and `coding-installs` with `forceDeleteTree`, never following links. A missing folder is a no-op. Failures are collected and rethrown after both folders were tried.
  - It runs at app start and from `MainActivity.onStart`, beside `removeLegacyRootfs`/`removeLegacyPackageRoots`, with the same process guard, logging and retry-next-start.
  - It never touches `workspaces/`, `package-env`, `package-plans` or skill folders.
- **Adoption:** `legacyWorkspaceHasData` reads only `workspaces/<id>`. A legacy chat that had only an npm install becomes a plain chat. Update the 8.x tests and checks that expected a Project.
- **Deleting a project:** no longer touches `coding-installs`, and `deleteWorkspace` drops its `installRoot` branch.
- **App UI history:** old chats still hold `shell_npm_install` and `shell_run_script` rows, so keep everything they need to render: their entries in `toolTitle`, `TOOL_CARD_KEYS`, `toolIcon`, the "no artifact" note, the field labels `input` and `script`, and those strings. Mark each with a short comment as history-only. The tools leave the tool list only.
- **Removed tools at runtime:** a model call or a paused continuation that names a removed tool goes through the existing unknown-tool path (`TaskRunner.prepareCalls` returns null; continuations are in-memory). Nothing new is added, but a test proves that an old row renders and that the active tool list lacks both tools.
- **Reworded strings:**
  - `project_new_help`: "Chats in a project share its files and instructions. Each chat keeps its own history and action log. Linux packages are shared by all projects."
  - `project_delete_body`: drop "and installed packages". Add that Linux packages installed from chat are kept and shared by all projects.
- **`tools/userland/verify-apk.py`:** drops the Node pin checks. It fails if the APK contains `assets/lumynoid-userland-node.properties`, anything under `assets/coding/`, or a `node-v*` asset. The skill-runtime checks stay.
- **Device checks** (`UserlandChecks`, `ProjectLifecycleChecks`, `ProjectFixtureProvider`, `ProjectUpgradeChecks`, `ChecksActivity`, `UserlandInstrumentedTest`): remove the Node, npm and format steps; keep the rest compiling and meaningful.
- **Docs:** update `README.md` and `docs/release.md`, and the comment in `.github/workflows/release.yml`.

**Never:**
- Touch `tools/skill-runtime/**`, `BuildSkillRuntime`, `libskill_node.so`, `userland/.../skill/**`, `app/.../skill/**`, `core` skill code, or the skill npm tree.
- Remove or merge `shell_runtime_setup` with `shell_glibc_setup`. That dedup is a 9.12 sweep candidate.
- Change package plan, install, remove or run behaviour.
- Delete user workspaces or move npm installs into the package environment.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Tool list | Project chat | No `shell_npm_install`/`shell_run_script`; probe schema has only `list_workspace` | No error expected |
| Probe | Base rootfs installed, no Node anywhere | `list_workspace` lists `/workspace` and succeeds | Without the base: setup-required message |
| Upgrade | `files/userland-node/22.23.5`, `files/coding-installs/<id>/…` (with read-only dirs) exist | Both gone after start; `workspaces/<id>` byte-identical | Logged and retried next start |
| Cleanup twice / absent | Folders already gone | No-op, succeeds | No error expected |
| Legacy package-only chat | Only `coding-installs/<id>` has data, `workspaces/<id>` empty | Not adopted as a project | No error expected |
| Old chat | History with a `shell_npm_install` and a `shell_run_script` row | Rows render with their old titles and fields | No crash |
| APK | Built debug APK | `verify-apk.py` passes; no Node pin, json-tools or `node-v*` asset | Fails on any of them |

</frozen-after-approval>

## Code Map

- `userland/.../UserlandRuntime.kt`
  - L31-34: `RuntimeOperation`.
  - L47: param `node`. L52-55: `CodingRuntime`.
  - L79-95: `operate`. Switch it to `startGlibcGuest` with the workspace bind.
  - L97-115: `startBuiltInGuest`.
  - L156-183: `privateHome`, `prepareBindPoints`, `NPM_CONFIG_*`.
  - L200: `node.locate()` in the redaction.
  - L209-266: the setup and probe tools.
  - L281-289: the Node installer.
  - L303: `installRoot`.
  - L311-320: the cleanup wrappers. Add the new one here.
  - L330: the adoption probe. L337-347: `deleteWorkspace`.
- `userland/.../Rootfs.kt`
  - L170-214: the legacy cleanup pattern.
  - L244: `forceDeleteTree`.
  - L79-122: `singleTopFolder`/`extractTimeoutMillis`. Only Node uses them; remove them if they are left unused.
- `userland/.../CodingTools.kt`: L48-50, L93-94, L141-169, L187-197. Remove the `runtime` ctor param.
- `userland/.../CodingWorkspace.kt` L132-150: `legacyRootHasData`. Drop the `ignoredDirectoryPrefix` parameter if it is left unused.
- `app/.../LumynoidApp.kt` L176-219 and `MainActivity.kt` L79-81: adoption plus the cleanup calls.
- `app/.../ToolCards.kt`: L65-66, L256, L275-276, L429-431, L626, L629. These entries stay, with history-only comments.
- `app/src/main/res/values/strings.xml`: reword L81 (`project_new_help`) and L94 (`project_delete_body`). L301, L302, L327, L333 and L336 stay for history.
- Build files:
  - `userland/build.gradle.kts`: L50-52, L75-118, L146. Keep the skill runtime part (L17-47, L142, L152-153).
  - `app/build.gradle.kts`: L109, L111.
  - `tools/userland-check/build.gradle.kts`: L33, L53.
- `tools/userland/verify-apk.py` L149-167.
- Tests to delete or update:
  - `NodeRuntimeTest.kt`: delete it. Move any non-Node assertions worth keeping, if their subject still exists.
  - Update `LegacyWorkspaceProbeTest`, `LegacyRootfsCleanupTest` (L38-40), `LegacyPackageRootsCleanupTest` (L54), `PackageLifecycleTest`, and `ActionLogTest` (L280-283).
  - In `data`: update `ProjectDeletionTest`, `PersistenceTest` and `LegacyWorkspaceAdoptionTest`.
  - Update `app/src/androidTest/.../ProjectDeletionTest.kt`.
  - Add `LegacyNodeCleanupTest`.
- Device checks to update: `userland/src/checks/.../UserlandChecks.kt`, `userland/src/androidTest/.../UserlandInstrumentedTest.kt`, `tools/userland-check/.../ChecksActivity.kt` and its `strings.xml`, and `app/src/projectsCheck/.../{ProjectLifecycleChecks,ProjectFixtureProvider,ProjectUpgradeChecks}.kt`.
- Docs: `README.md` L90 and L133-136; `docs/release.md` L78, L89-94 and L109-119; `.github/workflows/release.yml` L89.

## Tasks & Acceptance

**Execution:**
- [x] `userland` main -- delete the Node and coding runtimes, simplify the setup and probe, add the cleanup, change the adoption probe and deletion -- AD-28
- [x] `app` main -- history-only card comments, the two reworded strings, the startup cleanup -- old chats still render
- [x] Build files and `verify-apk.py` -- no Node fixture; the APK guard -- APK holds no Node
- [x] Unit tests, then device checks -- every matrix row, plus `LegacyNodeCleanupTest` -- regressions
- [x] Docs -- README and release.md -- accuracy

**Acceptance Criteria:**
- Given the repo, when you grep `app/src/main userland/src/main tools/userland`, then nothing matches `NodeRuntime|CodingRuntime|json-tools|userland-node.properties` except the legacy cleanup's folder names and `verify-apk.py`'s forbidden-asset list; `shell_npm_install|shell_run_script` appear only in the app's history-only card entries.
- Given an installed skill, when the app updates, then skill install and run code paths are unchanged (no diff under the skill paths).

## Implementation Notes

- `UserlandRuntime` lost its `node` and `assets` constructor params, so `UserlandToolsTest` builds it on the JVM: the project-chat tool list has no `shell_npm_install`/`shell_run_script`, the probe enum is exactly `list_workspace` (`versions` is DENIED), setup covers only the Debian rootfs, and the listing without the base returns the setup-required message without starting a guest.
- `RootfsInstaller` dropped `singleTopFolder`/`extractTimeoutMillis` (the 60 s default is now inline). The generic install cases from `NodeRuntimeTest` moved to `RootfsInstallerTest`; the Node-specific cases went with it.
- `removeLegacyNodeAndInstalls` lives in `Rootfs.kt` (`LEGACY_NODE_DIRECTORIES`), with a `UserlandRuntime` companion wrapper and `LumynoidApp.removeLegacyNodeAndInstalls()` called from `MainActivity.onStart`, the only call site of the two existing cleanups.
- "Old row renders" is proven at the resolver level (`ToolCardsTest`: stored rows round-trip through `TaskEventJson`, then `chatRows`, `toolTitle`, `toolIcon`, `fieldLabel`, `actionTarget`); app unit tests have no Compose UI harness.
- Device checks: `approvalDenialThenInstallAndBuiltInOperations` became `approvalDenialThenInstallAndWorkspaceListing` (also proves `versions` is denied), `codingNpmAndFormatterUseOnlyBundledAssets` was removed with its launcher label, and project-deletion fixtures now seed `package-plans/<id>` instead of `coding-installs/<id>`.

## Plan Change Log

## Review Triage Log

### Pass 1 (quick lens, omp gpt-6.2-sol): 5 low

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | The legacy Node cleanup runs only from `MainActivity.onStart`, not when an alarm starts the app | low | reject | It uses the same hook as `removeLegacyRootfs` and `removeLegacyPackageRoots`; 9.9's finding #5 was rejected the same way. The leftover folders only take space, nothing reads them, and the next UI open removes them. |
| 2 | `forceDeleteTree` could follow a directory swapped for a link while it deletes | low | reject | The helper existed before this change. Only a program in the same app UID could race it, and C8 states that is not a security boundary. |
| 3 | `verify-apk.py` checked only the last path component, so `assets/node-v…/bin/node` passed | low | patch | Now any component under `assets/` that starts with `node-v` fails. An injected nested path is rejected and the clean APK still passes. |
| 4 | The README credits the v0.3.1→v0.4.1 upgrade with 9.11's package-only adoption | low | patch | Reworded: the new behaviour applies from the release with 9.11 on. |
| 5 | The projectsCheck label "File dan paket lintas chat" claims a package check that was removed | low | patch | The label is now "8.1 · File lintas chat". |

Matrix audit: the "Probe" row (the listing succeeds with no Node) has no JVM test, because it needs a real PRoot guest. The device check `approvalDenialThenInstallAndWorkspaceListing` compiles but has not run. The owner's phone pass covers this row.

## Design Notes

- **Startup order:** adoption and the cleanups run in parallel coroutines in `MainActivity.onStart`. That is safe only because adoption no longer reads `coding-installs`.
- **Plan size:** about 2,000 tokens. It is one goal, mostly deletions spread over many files, and the owner asked to go straight to build.

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :data:testDebugUnitTest` -- expected: pass
- `./gradlew :app:assembleDebug :userland:compileDebugAndroidTestKotlin :app:assembleProjectsCheck :app:compileDebugAndroidTestKotlin :userland-check:assembleDebug` -- expected: pass (set `PATCHELF=/home/ubuntu/.cache/uv/archive-v0/j283NWloU_kC7thczuiF-/bin/patchelf`)
- `python3 tools/userland/verify-apk.py <debug apk>` (run it the way `.github/workflows/ci.yml` does) -- expected: pass
- The grep in the acceptance criteria -- expected: only the cleanup folder name

**Manual checks (owner, on phone, batched for 9.9–9.11):**
- The 9.11 verify line in `epic-paket-linux/tickets/tickets.toml`.
