---
title: '9.9 Packages are installed once and used by every project'
type: feature
ticket: '9'
created: '2026-12-08'
status: built
baseline_revision: '87a99f30e508fd1a4451a962e9fd48e36863f1aa'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Each project has its own copy of the Debian package environment (`package-plans/<workspaceId>/root`). A package installed in project A cannot run in project B, so the same package is downloaded again in every project.

**Approach:** Replace the per-project roots with one shared package environment (AD-28). Plan, install and run work from any project chat. `/workspace` stays the active project's workspace. A single environment lock serializes plan, install and run. Old per-project roots are deleted at app start.

## Boundaries & Constraints

**Always:**
- There is exactly one environment root, `filesDir/package-env/root`, with its `root.old`, `.stage-*` and apt state beside it. It is created from a copy of the base rootfs at the first install. It keeps its marker (the base version it descends from), and a base rootfs update does not change it.
- One `Mutex` guards everything that reads or changes the shared root: plan, install, run, and `installedRoot`.
- A plan stays bound to the environment version, sha256 and dpkg `status` digest (`stateSha256`). A plan made before another project's install no longer matches and is refused as stale, with a clear message.
- The plan file stays per workspace (`package-plans/<workspaceId>/plan.json`). A plan in one project then never voids a pending card in another. Install still checks that the plan belongs to this task's workspace and project.
- Plan and install cards show packages, versions, source and environment. They no longer show the project. The run card keeps its project/directory field, because `/workspace` is still the project's.
- Deleting a project removes its workspace and its `package-plans/<id>` plan folder, never `package-env`.
- Startup cleanup deletes `root`, `root.old`, `.stage-*` and `apt` from every `package-plans/<id>/`. It does not move or copy them, it never touches `workspaces/`, and it is idempotent and safe to retry.
- Plain chats still get no package tools. Scheduled tasks still get no run tool.

**Never:**
- Remove the bundled Node, `shell_npm_install` or `shell_run_script`. That is 9.11.
- Add a package removal tool. That is 9.10.
- Migrate an old per-project root into the shared one.
- Change the approval classes, download verification, the dpkg mismatch check, or the inline-shell refusal.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Cross-project use | Install `jq` from project A, then `shell_package_run jq` from project B | Runs in the shared root with B's workspace at `/workspace` | No error expected |
| Restart | App restarted after the install | Both projects run `jq` without downloading again | No error expected |
| Delete project | Delete project A | `package-env` is untouched; B still runs `jq` | No error expected |
| Stale plan | Project A plans; project B installs something; A approves its plan | Install refused: the plan no longer matches the current packages | Nothing downloaded or changed |
| Failed install | Download fails or the archive is corrupt | The shared root is unchanged and old packages still run | Failure message; no partial root |
| Upgrade | `package-plans/<id>/root` exists from an older version | Removed at start; `workspaces/<id>` is byte-identical | Logged and retried next start on failure |
| No packages | `shell_package_run` before any install | "No packages are installed yet…" | Nothing started |

</frozen-after-approval>

## Code Map

- `userland/.../PackagePlans.kt` -- `PackagePlans(storage, environment, guest, redact, runGuest, files)`. Today `locks` is per workspace; `projectRootOf`/`targetOf`/`recover`/`prepareApt`/`commit` take the workspace `directory`. Re-point them all at one shared env directory with one lock. Keep `loadPlan`/`write(PLAN_FILE)` per workspace. In `PlanTool.describe` and `InstallTool.describe`, drop the `project` arg. Reword the tool descriptions and the install outcome ("in project …" becomes the shared environment). Keep `PackagePlan`'s fields and digest format (it still binds workspace and project). `ENVIRONMENT_DAMAGED` text: "The package environment is damaged…".
- `userland/.../PackageRun.kt` -- `plans.withInstalledRoot(workspaceId)` becomes the shared-root form. Change `NO_ROOT` to drop "This project". The guest still binds the task's workspace.
- `userland/.../UserlandRuntime.kt:58-69,199,303,325-331` -- Wire `PackagePlans` with the shared env path (`filesDir/package-env`, a sibling of `workspaces`) plus the per-workspace plan root. Add the shared path to `redactHostPaths`. Add `removeLegacyPackageRoots(context)` beside `removeLegacyRootfs`. `deleteWorkspace` keeps deleting `package-plans/<id>` (now plan-only) and never `package-env`.
- `userland/.../Rootfs.kt:177` -- `removeLegacyRootfs` and `forceDeleteTree` are the pattern for the new cleanup.
- `app/.../LumynoidApp.kt:192-201`, `app/.../MainActivity.kt:80` -- Call the new cleanup at start, the same way `removeLegacyRootfs` is called.
- `app/.../ToolCards.kt:680` -- Remove `"project"` from `PACKAGE_SUMMARY_FIELDS` only.
- `userland/src/test/.../PackagePlansTest.kt`, `PackageRunTest.kt`, `PackageLifecycleTest.kt` -- These assert per-project isolation (e.g. `installSwapsTheVerifiedStagingCopyIntoRootAndLeavesOtherProjectsAlone`, the card `project` field, `theProjectRootKeepsItsOwnEnvironmentAcrossABaseUpdate`). Rewrite them for the shared environment.
- `userland/src/checks/.../UserlandChecks.kt`, `app/src/projectsCheck/.../ProjectLifecycleChecks.kt` -- Device checks that expect another project not to see packages. Invert them to expect sharing.

## Tasks & Acceptance

**Execution:**
- [x] `PackagePlans.kt` -- shared env directory, single lock, per-workspace plan file, cards without project, reworded texts -- AD-28
- [x] `PackageRun.kt` -- run in the shared root under the same lock; new `NO_ROOT` text -- cross-project use
- [x] `UserlandRuntime.kt`, `Rootfs.kt` -- wiring, redaction, `removeLegacyPackageRoots`, deletion that keeps `package-env` -- upgrade and project delete
- [x] `LumynoidApp.kt`, `MainActivity.kt` -- run the cleanup at start -- upgrade
- [x] `ToolCards.kt` -- drop `project` from the package summary fields -- card shows no project
- [x] Tests and device checks above -- cover every matrix row: cross-project run, stale plan across projects, failed install leaves the root unchanged, project delete keeps env, cleanup removes only roots, base update leaves the env marker -- regressions

**Acceptance Criteria:**
- Given two project contexts, when A installs and B runs, then B's run uses the same root, and no second copy of the base rootfs exists under `package-plans`.
- Given a pending plan in project A, when project B's plan is saved, then A's plan file and card are unchanged.
- Given a `package-plans/<id>` folder with `root`, `apt` and `plan.json`, when the startup cleanup runs twice, then `root` and `apt` are gone, the cleanup succeeds both times, and `workspaces/<id>` is unchanged.

## Implementation Notes

- `PackagePlans(planStorage, environmentDirectory, environment, guest, redact, runGuest, files)`. `package-env` is created only by plan/install (never by `tools`, `assess`, `describe` or a run), must be a real directory, and is always used through its `toRealPath()` so link2symlink targets match the guest root. `installedRoot()`/`withInstalledRoot {}` lost their workspace argument.
- Install `assess`/`describe` depend only on the stored plan (digest, project, workspace; card fields from the plan), so an install from another project does not void a waiting card; `execute` checks environment and dpkg state under the lock and returns `STALE_PLAN`.
- New `PackagePlans.STALE_PLAN` and `APT_DIR`; `NO_ROOT` is "No packages are installed yet. …".
- `removeLegacyPackageRoots(files)` lives in `Rootfs.kt`: missing `package-plans` is a no-op, a non-directory throws, links are deleted or skipped and never followed, and a failure is rethrown after the other folders were tried.
- Outside the code map: the card titles `tool_package_install` ("Install packages for all projects") and `tool_package_run` ("Run a program from the installed packages") were reworded, because the old titles named "this project". `project_new_help` and `project_delete_body` still say packages belong to a project; they also describe the npm installs that 9.11 removes, so they are left for 9.11.
- `ProjectLifecycleChecks` had no Linux-package isolation check to invert (its package checks are npm `coding-installs`, kept until 9.11); `checkProjectDeletion` now also asserts a `package-env` marker survives. `UserlandChecks.companionDeleteWorkspaceUsesProductionRootsOffline` does the same with one marker file, never touching a real environment.
- Verification: unit tests pass; `assembleDebug` and the check sources build (with `PATCHELF` set to a local patchelf 0.18.0). `lintDebug` reports 6 errors, all in lines this story did not touch (NonObservableLocale, LocalContextGetResourceValueCall, debug NetworkSecurityConfig).

## Plan Change Log

## Review Triage Log

### Pass 1 (quick lens, omp gpt-6.2-sol) — 1 medium, 3 low, 1 maybe-false, 1 medium(defer)

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | Stale plan after another project's install ends the task with the generic "changed after approval" error instead of `STALE_PLAN` | medium | patch | `assess` returns `DENIED` and `describe` changes once `currentPlan` sees a new dpkg state, so `TaskRunner.kt:846-849,960` fails the resume with `APPROVAL_CHANGED`. Fix: `assess`/`describe` bind only the stored plan's identity (digest, project, workspace); `execute` keeps the full check under the lock and returns `STALE_PLAN`. |
| 2 | `describe`/`assess` read marker and dpkg status without the lock | low | reject | One task runs at a time (AD-3), so a swap cannot overlap another task's assess; worst case is a spurious denial. The patch for #1 removes these reads from `assess`/`describe`. |
| 3 | B's `apt-get update` refreshes the shared lists; A's install reuses them and may not find A's pinned version | low | defer | Real but rare (needs a Debian point/security update between the two plans); the install fails cleanly with nothing changed and a re-plan fixes it. |
| 4 | `removeLegacyPackageRoots`: `entriesOf(workspace)` outside the error-collecting `try`, so one unreadable folder stops the rest | low | patch | `Rootfs.kt` loop; trivial move into the `try`. |
| 5 | Cleanup runs only when `MainActivity` starts, not on a background start | low | reject | Same pattern the plan asked for (`removeLegacyRootfs`); old roots are unused and only cost space until the UI opens. |
| 6 | No device check runs a real install from project A and a run from project B | medium | defer | JVM tests use a fake guest; the owner's phone check after 9.11 covers it. Add a device check in 9.12. |

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest` -- expected: pass
- `./gradlew :app:assembleDebug :app:lintDebug` -- expected: pass
- `./gradlew :userland:compileDebugAndroidTestKotlin :app:assembleProjectsCheck` -- expected: pass (device check sources compile)

**Manual checks (owner, on phone, batched after 9.11):**
- The 9.9 verify line in the epic: install from project A, run from B, restart, delete A, old per-project roots gone after the update.
