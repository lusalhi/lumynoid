---
title: '9.10 Remove packages from chat'
type: feature
ticket: '10'
created: '2026-12-08'
status: built
baseline_revision: 'c14667c0e29bbf12700e4f3c08de1dfcae9a14ef'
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

**Problem:** A package installed in the shared package environment (9.9) cannot be removed. The only way to free space is to clear the app's data.

**Approach:** Use install's plan-then-confirm pattern.
- `shell_package_remove_plan` (READ_ONLY, no card) computes and saves a removal plan, or returns why the request is refused.
- `shell_package_remove(plan=digest)` (DESTRUCTIVE card, built only from the stored plan) purges exactly that set. It works on a staging copy of the shared root under the environment lock and swaps the copy in (AD-28).

## Boundaries & Constraints

**Always:**
- The removal set is computed in Kotlin from the shared root's dpkg `status`. It is the same set that is saved, shown on the card, and purged:
  - the requested packages;
  - installed packages left with an unsatisfied `Depends`/`Pre-Depends`, repeated until nothing changes;
  - orphans: packages in the dependency closure of that set that are not protected, not on the requested list, and not satisfied by any `Depends`/`Pre-Depends` clause of a remaining package. Alternatives and `Provides` are matched by name; version constraints are ignored, so more packages are kept.
- Protected packages: the root's base list, plus `Essential: yes` and `Priority: required`.
  - If the base list file is missing, use the dpkg package names of the located base rootfs instead.
  - If that is missing too, refuse the removal. "Nothing protected" is never assumed.
- The remove-plan tool refuses with a reason, and saves no plan, when:
  - a requested package is not installed;
  - a requested package is protected;
  - removing a requested package would force a protected package out;
  - nothing is installed yet.
- A removal plan binds the workspace, the project, the environment version and sha256, `stateSha256`, the requested names, the also-removed entries (name and version), and the freed bytes. It is stored per workspace in `package-plans/<id>/remove-plan.json`, beside `plan.json`, and the two files are independent.
- In the remove tool:
  - `assess` and `describe` use only the stored plan's identity, so a waiting card is not voided by another project's install.
  - `execute` takes the lock, recovers, and re-checks the environment and `stateSha256`. A mismatch returns `STALE_PLAN`.
  - It checks free space first. If there is not room for the staging copy, it returns "needs about X MB free".
  - It copies the root to a `.stage-*` folder, runs `/usr/bin/dpkg --purge <set>` there with no binds, and requires `after == before − set`, with every remaining entry `install ok installed` and unchanged.
  - It then retargets links, rewrites the marker and the requested list, checks for cancellation, and commits with `NonCancellable` (the commit is shared with install).
  - Failure, deadline or Stop leaves `root` byte-identical.
- dpkg status parsing treats a stanza whose `Status` ends in `not-installed` as absent, even when it has no `Version`. This holds for install's `before` and `after` parses too.
- Install records each plan's `requested` names in a requested list in the root. The first install, made from the base rootfs, also writes the base list.
- Neither removal tool is offered in scheduled tasks or plain chats.
- A removal changes the dpkg status, so pending install and removal plans fail with `STALE_PLAN`.

**Never:**
- Remove anything outside the stored set. Never use `--force-*`, `apt-get autoremove` or apt.
- Add a Settings screen or any other removal UI.
- Touch the bundled Node, npm or json-tools. That is 9.11.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Remove with deps | `jq` pulled in `libjq1` and `libonig5` | The plan lists `jq <ver>`, also removed `libjq1`, `libonig5`, and freed ≈ Σ Installed-Size×1024. The card shows the same. After approval all 3 are gone and `jq` no longer runs from any project | No error expected |
| Shared dep | Both `jq` and `foo` need `libonig5`; remove `jq` | `libonig5` stays | No error expected |
| Reverse dependent | `npm` depends on `nodejs`; remove `nodejs` | `npm` is under also removed | No error expected |
| Deny | Owner taps Batal | Nothing changes | No error expected |
| Not installed / base / none | `zzz`, `coreutils`, or nothing installed | No card; plan refused with the reason | Nothing changed |
| Stale | Project B installs while A's removal card waits; A approves | `STALE_PLAN` | Nothing removed |
| Low space | Free space < root size | "needs about X MB free" | Nothing changed |
| dpkg fails or Stop | Non-zero exit, deadline, or cancel | Failure; `root` unchanged; stage deleted | "The installed packages are unchanged." |

</frozen-after-approval>

## Code Map

- `userland/.../PackagePlans.kt`
  - **Reuse:** `lock`, `existingEnvironmentDirectory`, `recover`, `readMarker`, `readStatus`, `names`, `environmentText`, `loadPlan`/`write`, `workspaces`, `STALE_PLAN`, `STAGE_PREFIX`. From `Rootfs.kt`: `copyRootfsTree`, `retargetLinks`, `forceDeleteTree`.
  - **New tools:** add `RemovePlanTool` and `RemoveTool` (inner classes) to `tools()`. They are offered only when the run flag is on. Rename `allowRun` to `interactive` and update its caller, `UserlandRuntime.kt:73`.
  - **Shared commit:** move `InstallTool.commit` to the outer class.
  - **`install` writes:**
    - `ROOT_REQUESTED`: existing names plus `plan.requested`, keeping only names still installed;
    - `ROOT_BASE`: when `source.rootfs` is the base rootfs, the names in `before`.
  - **Constants:** `ROOT_REQUESTED = ".lumynoid-requested"`, `ROOT_BASE = ".lumynoid-base-packages"`, `REMOVE_PLAN_FILE = "remove-plan.json"`, `REMOVE_TIMEOUT_MILLIS`, `NO_PACKAGES`.
  - **dpkg run:** `guest.run(context, listOf("/usr/bin/dpkg", "--purge") + set, emptyMap(), stage, timeout)`.
  - **Base rootfs:** `environment.installer.locate()`.
- `userland/.../PackageRemoval.kt` (new; pure and testable)
  - A status parser for `Depends`, `Pre-Depends`, `Provides`, `Installed-Size`, `Essential` and `Priority`. Extend `DpkgEntry` with defaulted fields; `parseDpkgStatus` keeps returning null for a duplicate name or a missing field on an installed stanza.
  - `RemovalPlan`, mirroring `PackagePlan`: a canonical string, a digest, and `toJson`/`fromJson` with a digest check.
  - `resolveRemoval(requested, entries, protected, requestedList)`, returning `Resolved` or `Rejected(reason)`.
  - `removalMismatch(before, set, after)`.
- **Card `UiText("package_remove", …)`:** `plan`, `packages` ("name version" lines), `alsoRemoved` (lines or "none"), `freedBytes`, `environment`.
- `app/.../ToolCards.kt`
  - "package_remove" in `toolTitle` and `TOOL_CARD_KEYS`, with the icon `ic_lucide_trash_2`.
  - `riskLabelRes` uses `tool_risk_package_remove` for "package_remove".
  - `fieldLabel` gets `alsoRemoved` and `freedBytes`.
  - New set `PACKAGE_REMOVE_SUMMARY_FIELDS` = packages, alsoRemoved, freedBytes, environment.
  - The remove-plan tool is READ_ONLY. If the app renders READ_ONLY calls as rows, it needs a title as well: "package_remove_plan", with the icon `ic_lucide_scroll_text`.
- `app/.../CardFields.kt`: `approvalSummaryKeys` maps "package_remove" to the new set. `callFieldScrollHeight` gives `alsoRemoved` 112.dp.
- `app/src/main/res/values/strings.xml` (English only):
  - `tool_package_remove_plan` "Check what removing packages would do"
  - `tool_package_remove` "Remove packages from all projects"
  - `tool_risk_package_remove` "Removes these programs from every project"
  - `tool_field_also_removed` "Also removed"
  - `tool_field_freed_bytes` "Space freed (bytes, estimate)"
- **Tests:** `userland/src/test/.../PackagePlansTest.kt`, which has a fake `AptGuest` (or a new `PackageRemoveTest.kt`). Also run the `app` tests that cover `TOOL_CARD_KEYS` and the labels.

## Tasks & Acceptance

**Execution:**
- [x] `PackageRemoval.kt` -- parser extension, RemovalPlan, resolver, mismatch -- the saved set = the card set = the purge set
- [x] `PackagePlans.kt` -- the two tools, shared commit, requested and base lists on install, `interactive` flag, not-installed stanzas -- AD-28 removal
- [x] `UserlandRuntime.kt` -- pass `interactive` -- scheduled tasks get no removal tools
- [x] `ToolCards.kt`, `CardFields.kt`, `strings.xml` -- titles, icon, risk line, fields -- the card shows packages, deps and space
- [x] Tests -- every matrix row, plus:
  - resolver cases: alternatives, Provides, Pre-Depends, a cycle, a protected reverse-dependent, the base-list fallback, and a missing base giving a refusal;
  - a status with a `not-installed` stanza without `Version`;
  - install writes both lists;
  - a removal makes a pending install plan `STALE_PLAN`

  -- regressions

**Acceptance Criteria:**
- Given an approved removal card, when it runs, then the purged set equals the card's packages plus alsoRemoved, and the Log shows the real outcome.
- Given A is removed, when an installed package B does not depend on A, then B still runs from any project.

## Implementation Notes

- `DpkgEntry` and `parseDpkgStatus` moved to `PackageRemoval.kt`; `dpkgMismatch` stays in `PackagePlans.kt`. `DpkgEntry` gained defaulted `depends`, `preDepends` (clauses of alternative names, without versions or `:arch`), `provides`, `installedSize` (KiB), `essential`, `priority`; `installed` means `install ok installed`.
- `RemovalPlan` stores the requested packages with their versions (the card shows `jq <ver>`), so its digest binds a little more than the spec lists. Its canonical prefix is `lumynoid-package-remove-plan-v1`, so an install digest never names a removal.
- Resolver: a reverse dependent is pulled in only when a clause that had an installed satisfier is left with removed ones only; orphans are a greatest fixed point (all closure candidates, then keep any a staying package matches), so a cycle only the removed set reached goes with it.
- Protected base: `.lumynoid-base-packages` when present, non-empty and well formed; otherwise the installed names of `environment.installer.locate()`; otherwise refuse. The requested list skips lines that are not package names.
- `InstallFailure` is now `MutationFailure`; `commit` and `digestArg` moved to the outer class. `Target` gained `fromBase`. New defaulted constructor parameter `usableSpace: (Path) -> Long` (test seam for the low-space row). Tool order: setup, plan, install, remove_plan, remove, run.
- A refused remove-plan request deletes the workspace's previous `remove-plan.json` only if the folder exists, and never touches `plan.json`.
- Tests: pure cases in `PackageRemovalTest.kt`; tool cases in `PackagePlansTest.kt`, whose fake dpkg now keeps whole stanzas and handles `/usr/bin/dpkg --purge`.
- Risks: shared roots made by the local 9.9 build have neither list, so explicitly installed packages can show as orphans on the card until the next install writes the requested list; the base fallback uses the base rootfs installed now, which may differ from the root's origin after a base update; `removalMismatch` refuses any remaining entry not `install ok installed` (for example `triggers-pending`), which is safe but only a device run will show whether it happens.

- Review patches:
  - `commit` deletes `root.old` best-effort right after the swap, so a removal frees its space at once; install does the same now.
  - The remove tool's stale check runs only after `recover`.
  - The test that only checks `usr/bin/foo` is renamed `aDependencyAnotherPackageNeedsStaysWithThatPackage`.

  The builder stopped on a usage limit, so the test updates and the rename were finished in the main session. `/simplify` then moved the package-request and plan-digest input schemas into shared companion constants. Verification is green again: 442 tests, 0 failures, and builds pass.

## Plan Change Log

## Review Triage Log

### Pass 1 (quick lens, omp gpt-6.2-sol): 1 medium, 6 low, 1 false

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | A Stop that lands during the `NonCancellable` swap discards the result, so the Log shows "cancelled" although the packages were removed | low | reject | The window is two renames long. Install has had the same shape since 9.3. Fixing it means restructuring how TaskRunner records results, not a direct correction. |
| 2 | After a removal, the old environment stays in `root.old` until the next `recover`, so no space is freed | medium | patch | `commit` left `root.old` behind for the next lock holder, and nothing ran `recover` at start. Fix: `commit` deletes `root.old` best-effort right after the swap. |
| 3 | The free-space check sums file bytes only (no block overhead, unreadable directories skipped), so the copy can still fail | low | reject | The check is an estimate by design. If the copy fails, it gives an IOException and reports "The installed packages are unchanged.", so nothing breaks. |
| 4 | The stale pre-check runs before `recover`, so a lone `root.old` is not restored on that path | low | patch | The fix is a direct deletion: drop the pre-check, so the check runs only after `recover`. |
| 5 | dpkg does not run "with no binds" in production, because `/proc` and `/dev` are added | false | reject | "No binds" in the plan means no apt or network binds (the lists and cache). `/proc` and `/dev` are the standard guest mounts every glibc call gets. |
| 6 | `removalMismatch` does not compare the survivors' `Depends`, `Provides` and the rest | low | reject | dpkg rewrites a survivor's control fields only when it reinstalls that package. Purging other packages cannot do that, so comparing version, architecture and status is enough. |
| 7 | Success discards dpkg output; failure keeps only a 1,200-character tail (AD-6 "full output") | low | reject | AD-6 has no full-output rule. The tool contract only shapes `ToolOutcome`. Install handles apt output the same way. |
| 8 | The test named "…StillRuns" only checks that the file exists | low | patch | The name overstates what the test checks. Renamed. Running the program across projects is left to the 9.12 device check. |

## Design Notes

- **Why two tools:** a DENIED `assess` fails the whole task, so the model never sees the reason (`TaskRunner.kt:866-869`). A single tool that is READ_ONLY-or-DESTRUCTIVE would leave a destructive path with no approval. The plan tool gives refusals as ordinary results. The confirm tool's card is bound only to the stored plan (9.9 finding #1).
- **Docker check (debian:stable-slim arm64, 2026-12-08):** `dpkg --purge jq libjq1 libonig5` leaves no status stanza. Parsing `not-installed` stanzas as absent is a safety net.
- **No device check:** a cross-project device check is deferred to 9.12, with 9.9's #6.
- **Plan size:** about 1,900 tokens, over the 1,600 target. Kept whole because both tools serve one user goal, and the owner asked to go straight to build.

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest` -- expected: pass
- `./gradlew :app:assembleDebug :userland:compileDebugAndroidTestKotlin :app:assembleProjectsCheck` -- expected: pass (set `PATCHELF=/home/ubuntu/.cache/uv/archive-v0/j283NWloU_kC7thczuiF-/bin/patchelf`)

**Manual checks (owner, on phone, batched after 9.11):**
- The 9.10 verify line in `epic-paket-linux/tickets/tickets.toml`.
