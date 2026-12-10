---
title: 'Story 6.18 — pip and npm packages installed per project/chat or globally'
type: feature
ticket: 18
created: '2026-12-09'
status: built
baseline_revision: '25c7820dc0b463bca6e6c066b89b14af1ea56ea0'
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

**Problem:** The package tools install Debian packages only. Skill scripts that need a pip or npm package cannot get one, except by running `pip install` inside `shell_package_run`. That writes straight into the shared `/usr/local` with no card and no binding.

**Approach:** Extend the existing plan → card → install flow to pip and npm, per AD-28.
- The plan takes an `ecosystem` and a `location`: `workspace` (this project's or chat's workspace) or `global` (the shared environment).
- A pip/npm plan binds the full resolution (name, version, URL, hash). Install uses that resolution and never re-resolves.
- A global install is a mutation of the shared environment: it is staged, guarded and committed atomically like deb. A workspace install is not.
- Global pip/npm packages are removed through the existing remove tools.
- Runs see workspace packages first, then global ones.

## Boundaries & Constraints

**Always:**
- Package identity is `(ecosystem ∈ {deb, pip, npm}, name)`. One ecosystem per plan, up to 8 requested specs.
  - Name patterns per ecosystem: pip names may use mixed case, `_`, `.` and an optional `==version`; npm names may be `@scope/name` with an optional `@version`.
  - `ecosystem` defaults to `deb`. `location` is required for pip/npm and rejected for deb.
- The plan resolves inside PRoot with the environment's own runtime, without installing anything:
  - pip: `--dry-run --report`.
  - npm: `--package-lock-only` in a temporary dir.
  - The runtime (`python3-pip` or `npm`) comes from Debian. If it is missing, the plan fails and tells the agent to plan that deb package first. It is never added automatically.
- Only default registries are accepted: PyPI (`pypi.org`, `files.pythonhosted.org`) and `registry.npmjs.org`. Any other URL in a resolution fails the plan. A test-only override exists for checks, like `AptProxy`.
- Cards:
  - The plan and install cards show ecosystem, packages with versions, registry, location, and the number of resolved packages with total size when known.
  - Location reads "This project's workspace", "This chat's workspace" or "All chats and projects".
  - Every field comes from the stored plan.
- **Install binding.** pip installs `--no-deps --require-hashes` from the plan's exact pins. npm runs `npm ci` from the plan's lockfile (integrity sha512). Caches are not persisted.
- **Workspace layout.** Packages live under the app-made prefixes `/workspace/.lumynoid/pip` (`--target`, no `--break-system-packages`) and `/workspace/.lumynoid/npm` (an app-managed `package.json` and lockfile).
  - A workspace install is not an environment mutation: the environment digest does not change.
  - It still runs under the existing single userland lock, as a run does (no new lock type).
- **Global layout.**
  - pip installs into `/usr/local` with `--break-system-packages`. The `EXTERNALLY-MANAGED` marker is not touched.
  - npm uses one app-managed project dir under `/usr/local` (lockfile + `npm ci`), with its bins linked into `/usr/local/bin`.
- **Global guard.** Global install and removal run in the staging copy. The mutation is refused, and the old environment kept, when any file outside `/usr/local` changed or dpkg status changed. Commit and recovery are the deb ones.
- **State digest.** The plan's state hash becomes one digest over dpkg status, the global pip records and the global npm lockfile. Deb plans bind it too: a global pip/npm install makes a pending deb plan stale, and the reverse also holds.
- **Formats.** Package plan format 3 → 4, removal plan 2 → 3. Old files fail closed through 6.17's existing path.
- **Requested list.** `.lumynoid-requested` gains an ecosystem tag. Untagged lines read as deb.
- **Removal.**
  - The remove tools accept global pip/npm. The card lists everything that goes, including dependencies no remaining requested global package needs.
  - The deb removal card lists the global pip/npm packages that lose `python3` or `nodejs`.
  - Removing pip/npm never touches a Debian package.
- **Run environment.**
  - Every run gets `PATH`, `PYTHONPATH` and `NODE_PATH` with the workspace prefix first, then `/usr/local`.
  - Default pip and npm installs from a run go to the workspace prefix.
  - `PIP_BREAK_SYSTEM_PACKAGES` is never set.
- Scheduled runs keep plan + install only.

**Decisions (owner, 2026-12-09):**
- pip installs wheels only (`--only-binary=:all:`). A package with no arm64 or pure-Python wheel fails at plan time with a clear message.
- npm never runs install scripts (`--ignore-scripts`), at plan and at install. Code runs only under a run card.
- The plan stays whole (about 3,200 tokens). Opus builds, omp `openai-codex/gpt-6.2-sol` (high) reviews.

**Never:**
- No source builds for pip, and no npm lifecycle scripts.
- No removal of workspace pip/npm packages: they go with the project or chat.
- No custom registries, git/URL/path specs, or extras/markers beyond `==`/`@` pins.
- No change to deb resolution, approval classes, or the PRoot isolation stance (C8).
- No Room schema change.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error handling |
|---|---|---|---|
| Workspace pip | Project A: plan `requests`, location workspace, approve | Importable in project A runs, not in project B or a plain chat | Decline → nothing downloaded or written |
| Workspace npm | Chat X: plan `cowsay`, location workspace | Bin and `require` work in chat X only | — |
| Global pip/npm | Plan the same packages as global | Usable from every project and chat, also after a restart, with no new download | — |
| Global remove | Remove global `requests` from chat | Gone everywhere. Debian packages stay. Card lists the removed dependencies | Decline → nothing changes |
| Stale | Global npm install lands while a deb or pip plan is pending | The pending plan is refused as stale | No mutation |
| Guard | A global pip install that writes outside `/usr/local` (fake pip in a test) | Refused. The environment is byte-identical | Error to the agent |
| Failed global | Network drop or Stop mid-install | The old environment stays | Retry with a new plan |
| No runtime | pip plan while `python3-pip` is absent | Plan fails: "plan deb python3-pip first" | No card |
| Bad registry | Resolution URL outside the allowlist | Plan fails | No card |
| Deb removal orphan | Remove `python3` with a global pip package present | The card lists that pip package as losing its interpreter | — |
| Old plan | Format-3 plan file | "plan again" (fail closed) | No crash |

</frozen-after-approval>

## Code Map

Paths are under `userland/src/main/kotlin/dev/lusalhi/lumynoid/userland/` unless a full path is given.

- **`PackagePlans.kt`**
  - Plan data: `PlannedPackage` (:68) and `PackagePlan` (:129). The canonical text and digest (:156-168), JSON (:170), and `FORMAT=3` (:192) gain `ecosystem` and `location`. pip/npm entries carry a URL, a hash (sha256 / sha512 integrity) and a size when known. npm plans also store the lockfile.
  - `PACKAGES_SCHEMA` (:1083) moves to per-ecosystem validation. `MAX_REQUEST`/`MAX_PLAN_PACKAGES` (:1043) stay.
  - Resolution: apt today at :546-561, with the pure parser `resolveAptInstall` (:227). Add pure parsers for the pip report JSON and the npm lockfile, each with the registry allowlist (like `SOURCES`/`sourceOf` :1115, :1127).
  - Install (:669-730): staging, `verifyArchives` (:747), `dpkgMismatch` (:289), and `commit`/`recover` (:954, :469). The global path reuses these and adds the "only `/usr/local` changed" guard. The workspace path skips staging.
  - The state hash (:135) becomes the combined digest. The requested list (`ROOT_REQUESTED` :1062, read :437, written :710, :932) gets tags.
  - Tools: `tools()` (:345). Card args at :504-515 and :616-629. Descriptions at :470, :577, :744, :812.
  - Keep: the single `Mutex` (:338) and `withInstalledRoot` (:366).
- **`PackageRemoval.kt`** -- `RemovalPlan` (:103) and its format (:163). `resolveRemoval` (:214) gains a pip/npm branch (dependency closure from installed metadata) and the deb → interpreter-orphan listing. Protected packages (:267) are unchanged.
- **`PackageRun.kt` (:35, :213-216) and `UserlandRuntime.kt` (:60-69, `launchGuest` :139-179)** -- add an env map to the run lambda for PATH, PYTHONPATH, NODE_PATH and the pip/npm default-prefix variables. `GlibcGuest.ENVIRONMENT` (`PackagePlans.kt`:44-49) stays as the base.
- **`CodingWorkspace.kt`** (:206-215) -- workspace prefix paths resolve through `WorkspaceDirectories`. Never build a path from a string id.
- **App**
  - `app/.../ToolCards.kt` (:72-76, :265, :285-291, :331-335, :637, :714) and `app/.../CardFields.kt` (:69-71, :103): new fields ecosystem, location and registry.
  - `app/src/main/res/values/strings.xml` (:325-329, :351-377).
- **Docs** -- `README.md` (:90, :92, :136) and `docs/context-extensions.md` (:64, :68).
- **Tests**
  - `PackagePlansTest`, `PackageRemovalTest`, `PackageRunTest`, `PackageLifecycleTest`, `UserlandToolsTest`, and `app/src/test/.../ToolCardsTest.kt`.
  - Device: `userland/src/checks/.../UserlandChecks.kt` near :900 (`sharedPackageInstalled…`), wrapped in `UserlandInstrumentedTest.kt`.
- **Verified in a `debian:trixie` container (the pinned suite)**
  - pip 25.1.1: `install --dry-run --report` gives a URL and sha256 per artifact with no `--break-system-packages`.
  - `--target` installs with no flag.
  - npm 9.2.0: `install --package-lock-only` then `npm ci` works, with sha512 integrity.

## Tasks & Acceptance

**Execution:**
- [ ] `PackagePlans.kt` -- ecosystem and location in schema, plan, format 4, resolution parsers, registry allowlist, combined state digest, tagged requested list, the workspace and global install paths, the global guard, and cards.
- [ ] `PackageRemoval.kt` -- global pip/npm removal, the interpreter-orphan listing, format 3.
- [ ] `PackageRun.kt`, `UserlandRuntime.kt` -- the run env map.
- [ ] `CodingWorkspace.kt` -- prefix paths.
- [ ] App cards and strings, plus `ToolCardsTest`.
- [ ] Unit tests for every matrix row: pure parsers, the guard with a fake guest, and staleness across ecosystems.
- [ ] Device checks in `UserlandChecks`: workspace pip/npm isolation, global reuse without download, global remove, decline.
- [ ] Docs.

**Acceptance Criteria:**
- Given a deb-only flow from 6.17, when plan, install, run and remove are used, then behavior is unchanged except for the format numbers.
- Given any pip/npm install card, when it is shown, then every field matches the stored plan, and approving installs exactly the planned versions and hashes.
- Given a run in any scope, when it imports a package present both in the workspace and globally, then the workspace copy wins.

## Implementation Notes

## Plan Change Log

## Review Triage Log

Pass 1 — quick lens (omp `openai-codex/gpt-6.2-sol`, high). Verdicts: 0 high, 5 medium, 8 low, 1 false. Patched 7, rejected 6, 1 left for the owner to decide.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | pip install pins `name==version` and asks the index again instead of using the planned URL | low | patch | `LanguageOperations.installPip` writes `name==version --hash`. The hash stops other bytes, but AD-28 says install from the resolution without re-resolving. Direct fix: `name @ url --hash`. |
| 2 | A second workspace pip install deletes the first package's launcher | medium | patch | Reproduced in `debian:trixie`: `--target --upgrade` with cowsay, then pyfiglet, leaves only pyfiglet in `bin/`. Fix: fresh scratch target, merge `bin/` file by file. |
| 3 | Planning runs Python on the live root, so `.pth` files of global packages run without a run card | low | reject | Real. That code was approved at its own install, and C8 gives no isolation anyway. The fix (`-S` plus hand-built paths) changes how pip finds installed packages, which is too risky for the gain. |
| 4 | A leftover `npm-shrinkwrap.json` beats the approved lockfile in `npm ci` | low | patch | Only a program writing into the app's npm project can plant it. The fix is one delete before `npm ci`. |
| 5 | The outside-`/usr/local` guard compares size and mtime only, not contents or permissions | low | reject | Needs pip/npm to rewrite a file at the same length and timestamp, or to chmod outside `/usr/local`. Neither does that. Hashing the whole rootfs on every global install is too costly. |
| 6 | Global npm removal follows a planted `node_modules` link and reports success | low | reject | Needs a program to replace the app's `node_modules` with a link. Under C8 such a program can already change the environment directly. |
| 7 | Removing a requested npm root that another remaining root needs makes a card that always fails | medium | patch | `resolveNpmRemoval` lists it as requested, but it is reached, so it is missing from `removedPaths`. `pruneNpm` then refuses. Fix: reject at plan time. |
| 8 | pip removal treats marker-conditional requirements as unconditional | low | reject | Real: only `extra ==` markers are dropped, so a `python_version<"3.11"` dependent goes too. The card lists every package that goes, so the owner sees it and can decline. Marker evaluation is a parser of its own. |
| 9 | The Debian removal card lists only root npm packages, but every pip dist | low | patch | The npm branch uses `rootDependencies`. Fix: list every lockfile entry. |
| 10 | A pip/npm plan without the runtime still shows an approval card | medium | patch | `assess` returns EGRESS for any valid request, but the frozen matrix row says "No card". Fix: no-card class when the runtime is missing. |
| 11 | Plan card does not show the resolved versions | false | reject | The plan card is approved before resolution, so it cannot show them. The install card shows packages, dependencies, resolvedCount, registry and size, all read from the stored plan. |
| 12 | Node ES modules ignore `NODE_PATH`, so `import` cannot find workspace or global npm packages | medium | fixed | Real, a Node rule. Owner chose to fix it (2026-12-10). The layout stays: every run gets `NODE_OPTIONS=--import=<data URL>`, a resolve hook that retries a bare name not found the usual way from inside each `NODE_PATH` folder (`module.registerHooks`, else `module.register` on Node 20). Unit test runs real Node; device check imports a workspace and a global package. |
| 13 | A plain `npm install` in a run writes `/workspace/node_modules`, not the prefix | low | reject | It stays inside the workspace. The AD-28 harm (ad-hoc writes to `/usr/local`) does not happen; `NPM_CONFIG_PREFIX` covers `-g`. |
| 14 | The device check misses global npm, bins, and an install-card decline | medium | patch | `UserlandChecks` installs only global pip and declines at the plan card. Extend it. |

## Design Notes

**Why a lockfile project for global npm.** `npm install -g` ignores lockfiles, so it would re-resolve at install. One app-managed project dir under `/usr/local`, installed with `npm ci`, gives the bound resolution and one place to record global npm state. The workspace prefix uses the same shape.

**Lock.** AD-28 says a workspace install "does not hold the environment lock". It still executes the environment's interpreter, though. This plan reads that rule as "not a mutation": it holds the existing single lock the way a run does, and it does not change the digest.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: all pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success.
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.

**Manual checks:**
- Owner phone check at the end of Epic 6: the ticket's verify steps.
