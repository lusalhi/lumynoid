---
title: '9.12 Shared package environment refactor sweep'
type: refactor
ticket: '12'
created: '2026-12-09'
status: built
baseline_revision: 'e1db8910933b23b4acbb083a88861d557ebb503d'
route: full
route_source: auto
risk: low
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** 9.9–9.11 left four findings:
- Two setup tools install the same Debian base.
- An install can reuse apt lists refreshed by another project's plan.
- Three copy-pasted startup cleanup launchers.
- No device check for "install from project A, run from project B".

**Approach:** Fix those four without widening download sources, weakening approvals, or changing the runtime boundary. Record every other 9.9–9.11 finding as done, deferred with a reason, or won't fix.

## Boundaries & Constraints

**Always:**
- **One setup tool.**
  - Remove `shell_glibc_setup` (`PackagePlans.SetupTool`) from the tool list.
  - `PackagePlans.SETUP_REQUIRED` tells the model to call `shell_runtime_setup`.
  - `shell_runtime_setup` keeps its card key `runtime_setup`, risk EGRESS and behaviour.
  - The app keeps `glibc_setup` in `toolTitle`, `TOOL_CARD_KEYS`, `toolIcon` and `WorkspaceSetupSheet.SETUP_KEYS` as history-only, with the same comment style 9.11 used.
- **Apt lists belong to one plan.**
  - A successful `shell_package_plan` records its plan digest as the owner of `package-env/apt/lists`, for example in an `apt/lists-owner` file.
  - `shell_package_install` reuses the lists only when the owner is the plan being installed. Otherwise it deletes the lists and runs `apt-get update` in the stage first, as it already does when no lists exist.
  - Everything else is unchanged: the pins, download verification, the dpkg check, and the "lists removed after every attempt" rule.
- **One startup cleanup launcher.**
  - `AppGraph` gets one method that runs the three legacy cleanups in order on `agentScope`: rootfs, package roots, Node and installs.
  - It keeps the process guard. Each step is logged under its existing tag, and a failure in one step does not skip the others.
  - `MainActivity.onStart` calls it once, in place of the three calls.
- **New device check** in `userland/src/checks/.../UserlandChecks.kt`, using the production package tools (`PackagePlans` through `UserlandRuntime.tools`, not the spike tools):
  - from project A: plan and install `jq` with approval;
  - from project B: `shell_package_run jq --version` succeeds, B's workspace is mounted at `/workspace`, and nothing is downloaded again;
  - then `shell_package_remove_plan` and `shell_package_remove` for `jq` from B;
  - after that, a run from A fails because the program is missing.

  Register it in `UserlandInstrumentedTest` and `ChecksActivity`, the same way as the existing glibc checks, with an Indonesian label in the check app's strings.
- **Plan notes:** record each finding below in `## Implementation Notes` as done, or won't fix with a reason:
  - the empty `opt/lumynoid/node` and `lumynoid/home` folders left in the base rootfs: won't fix, harmless, and no code reads them;
  - the 9.9 apt-lists deferral: done;
  - the 9.9 device-check deferral: done.

**Never:**
- Remove the `runtime_setup` or `glibc_setup` card rendering.
- Change approval classes, sources, the environment lock, or the plan, install, remove or run semantics beyond the lists ownership.
- Touch skill runtime code.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Tool list | Project chat | `shell_runtime_setup` present, `shell_glibc_setup` absent | No error expected |
| No base | `shell_package_plan` before setup | Message names `shell_runtime_setup` | Nothing contacted |
| Own lists | A plans, A installs | Install skips `apt-get update` | No error expected |
| Foreign lists | A plans, B plans, A installs | A's install runs `apt-get update` before downloading | Same failure handling as today |
| Missing owner file | Lists present, no owner | Treated as foreign: update first | No error expected |
| Cleanup launcher | One cleanup throws | The other two still run; the failure is logged | Retried next start |
| Old chat | History with a `glibc_setup` card | Renders with its old title and icon | No crash |

</frozen-after-approval>

## Code Map

- `userland/.../PackagePlans.kt`:
  - L456-479 `SetupTool`: remove it, then drop it from `tools()` at L350.
  - L1069 `SETUP_REQUIRED`: reword.
  - `PlanTool.plan` (L530-575): write the owner after the plan file is saved, and delete it at the start along with the old plan.
  - `install` L680-684: the `hasLists` check becomes "lists owned by `plan.digest`".
  - `prepareApt`, and the `finally` that deletes `APT_DIR`: the owner file lives under `APT_DIR`, so it goes with the lists.
- `userland/.../UserlandRuntime.kt` L174-190: `shell_runtime_setup`. Its description may say it also prepares Linux packages.
- `app/.../ToolCards.kt` L68-70, L260, L281 and `WorkspaceSetupSheet.kt` L27: history-only comments for `glibc_setup`.
- `app/.../LumynoidApp.kt` L188-236: three launchers become one. `MainActivity.kt` L80-82.
- Tests:
  - `userland/src/test/.../PackagePlansTest.kt`: the fake `AptGuest` records argv, so assert when `update` runs. Any test that expects `shell_glibc_setup` in the tool list needs updating; `UserlandToolsTest.kt` L52 lists it.
  - `ToolCardsTest.kt`: an old `glibc_setup` row.
- Device checks:
  - `userland/src/checks/.../UserlandChecks.kt`: model the new check on `glibcApprovedPackageInstallsAndDynamicExecutableRuns` (L711), but drive the production tools with two project contexts.
  - Register it in `userland/src/androidTest/.../UserlandInstrumentedTest.kt` and `tools/userland-check/.../ChecksActivity.kt`, plus that app's `strings.xml`.
- Deferred entries: `_bmad-output/initiative-lumynoid/deferred-work.md` L53-58 (9.9 #3, #6). Do not edit them; record their resolution in this plan's notes.

## Tasks & Acceptance

**Execution:**
- [x] `PackagePlans.kt`, `UserlandRuntime.kt` -- one setup tool, lists ownership -- the 9.11 and 9.9 #3 findings
- [x] `ToolCards.kt`, `WorkspaceSetupSheet.kt` -- history-only `glibc_setup` -- old chats render
- [x] `LumynoidApp.kt`, `MainActivity.kt` -- one cleanup launcher -- less duplication
- [x] `UserlandChecks.kt` and its runners -- cross-project device check -- the 9.9 #6 finding
- [x] Unit tests -- every matrix row -- regressions

**Acceptance Criteria:**
- Given the repo, when you grep `userland/src/main`, then `shell_glibc_setup` does not appear.
- Given `## Implementation Notes`, then every finding named in the Boundaries is listed with done or won't fix.

## Implementation Notes

Findings named in the Boundaries:
- **Two setup tools (9.11):** done. `PackagePlans.SetupTool` (`shell_glibc_setup`) is gone; `SETUP_REQUIRED` names `shell_runtime_setup`, whose description now says package plans and installs need it. Card key, risk and behaviour unchanged. The app keeps `glibc_setup` in `toolTitle`, `TOOL_CARD_KEYS`, `toolIcon`, `SETUP_KEYS` and its string as history only. `docs/release.md` also named the old tool and now names `shell_runtime_setup`.
- **Apt lists reused across plans (9.9 #3, deferred-work):** done. A successful `shell_package_plan` writes its digest to `package-env/apt/lists-owner` after saving the plan, and deletes that file before it refreshes the lists, so a failed plan leaves the lists unowned. `shell_package_install` deletes the lists and the owner unless the owner is the plan being installed, then runs `apt-get update` in the stage as it already did when no lists existed. The owner lives under `apt/`, so the `finally` that deletes `APT_DIR` removes it with the lists.
- **Three startup cleanup launchers:** done. `AppGraph.removeLegacyUserlandData()` runs rootfs, package roots, Node and installs in order in one `agentScope` coroutine behind the process guard; each step logs under its old tag and a failure does not stop the next. The sequencing is the top-level `runLegacyCleanups` with an injected logger, so `LegacyCleanupsTest` covers the matrix row. `MainActivity.onStart` calls it once.
- **No cross-project device check (9.9 #6, deferred-work):** done. `UserlandChecks.sharedPackageInstalledInOneProjectRunsInAnotherUntilRemoved` drives the production tools through `UserlandRuntime.tools`: A plans and installs `jq` with approval; B runs `jq --version` and `jq -c . marker.json` (B's marker, not A's, so B's workspace is at `/workspace`); B's runs leave the dpkg status unchanged, create no apt state and save no plan, so nothing is downloaded again; B removes `jq` through `shell_package_remove_plan` and an approved `shell_package_remove`; a run from A then fails with the "may not exist" note. Registered in `ChecksActivity` (also in the glibc one-tap set, since it needs internet) and in `UserlandInstrumentedTest`. The fixture's `submit` takes an optional project ID, because package tools need a project chat. It also settles 9.10's note that running a program across projects was left to the 9.12 device check. Not yet run on a device.
- **Empty `opt/lumynoid/node` and `lumynoid/home` folders in the base rootfs:** won't fix. Harmless, and no code reads them.

- Every other 9.9–9.11 review finding and how it ended (from each plan's Review Triage Log):
  - Fixed in its own story: 9.9 #1 (stale plan message) and #4 (cleanup listing); 9.10 #2 (`root.old` freed at once), #4 (stale check after `recover`) and #8 (test name); 9.11 #3 (nested `node-v` assets), #4 (README) and #5 (check label).
  - Fixed here: 9.9 #3 (apt lists owned by one plan) and 9.9 #6 (cross-project device check).
  - Won't fix:
    - 9.9 #2: unlocked reads, which AD-3 makes harmless.
    - 9.9 #5 and 9.11 #1: cleanups run only when `MainActivity` starts. The leftovers only take space until the next UI open.
    - 9.10 #1: a Stop during the swap can lose the result. The window is two renames; install has the same shape.
    - 9.10 #3: the free-space check is an estimate. A copy that fails reports "unchanged".
    - 9.10 #6: survivors are compared only by version, architecture and status, which is enough for a purge.
    - 9.10 #7: the dpkg output tail matches install's.
    - 9.11 #2: `forceDeleteTree` can race a link swap. The helper predates this epic; C8 means there is no boundary.
    - The empty `opt/lumynoid/node` and `lumynoid/home` folders, as noted above.
  - Not real: 9.10 #5 (the `/proc` and `/dev` binds).

## Plan Change Log

## Review Triage Log

### Pass 1 (quick lens, omp gpt-6.2-sol): 4 low, 2 medium

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | The userland instrumentation APK has no INTERNET permission, so the new check cannot reach Debian | medium | patch | `userland/src/androidTest` had no manifest. Added `src/androidTest/AndroidManifest.xml` with INTERNET. |
| 2 | Deleting `apt/lists` and `lists-owner` follows a symlink at `apt` before `prepareApt` validates it | low | reject | Only the app's own code creates `package-env/apt`, and only a same-UID process could swap it; C8 says that is not a boundary. |
| 3 | If writing `lists-owner` fails after `plan.json` is saved, the plan remains even though it was reported as failed | low | patch | The owner file is now written before the plan. A failed write leaves no plan, and an orphan owner only causes a fresh `update`. |
| 4 | The device check reads the relative `marker.json`, so it does not prove the `/workspace` mount | low | patch | It now reads `/workspace/marker.json`. The run tool allows absolute arguments. |
| 5 | "No re-download" is inferred, not observed | low | reject | The check states the inference. A network counter would need a proxy, as the spike checks use, which this production-path check avoids by design. |
| 6 | The notes do not cover every 9.9–9.11 finding the intent asks for | medium | patch | Added the full list of findings and how each ended. This is a deliverable of the intent and the 9.12 verify line, not a plan amendment. |

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :data:testDebugUnitTest` -- expected: pass
- `./gradlew :app:assembleDebug :userland:compileDebugAndroidTestKotlin :app:assembleProjectsCheck :app:compileDebugAndroidTestKotlin :userland-check:assembleDebug` -- expected: pass (set `PATCHELF=/home/ubuntu/.cache/uv/archive-v0/j283NWloU_kC7thczuiF-/bin/patchelf`)
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk --skill-jni-dir userland/build/userland/skill-runtime/jni/arm64-v8a` -- expected: pass

**Manual checks (owner, on phone, batched for 9.9–9.12):**
- The new device check, from the userland check app.
- The 9.12 verify line.
