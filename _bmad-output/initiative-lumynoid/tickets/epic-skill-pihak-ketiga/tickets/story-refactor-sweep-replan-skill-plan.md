---
title: 'Story 6.16 — Refactor sweep after the skill replan'
type: refactor
ticket: 16
created: '2026-12-10'
status: built
baseline_revision: '23fd790a3dff7138f98b40a0e636d5503c47ee6c'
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

**Problem:** Stories 6.12–6.15, 6.17 and 6.18 left small duplicates across the skill and package code: the same digest, skill-id and JSON-string checks written two or three times, a redirect resolver copied from `WebReader`, repeated atomic-write blocks in the skill store, repeated global pip/npm reads, and a few KDocs that describe old behaviour.

**Approach:** Fold each duplicate into one helper, delete one unused string and one pass-through class, and fix the stale KDocs. Behaviour does not change. Items that could change edge behaviour, or that guard a path no JVM test covers, are skipped and recorded.

## Boundaries & Constraints

**Always:**
- Every user-visible and model-visible text stays byte-identical: error messages, tool output, card values, strings.
- Before each swap, confirm at HEAD that the two pieces really are identical. If they differ, drop that item and log it in Implementation Notes.
- Existing tests pass unchanged. A test changes only to follow a renamed or moved symbol.

**Never:**
- No change to on-disk formats, digests, manifests, card keys, risk classes, approval rules, install sources, or redirect/host rules.
- No change to the package mutex, `withInstalledRoot` scope, step order, or `NonCancellable` commit in `PackagePlans`.
- Do not touch legacy readers or old-history keys: `LEGACY_CLI_KEY`, `SKILL_RUN` filtering, `FINANCIAL`, old `skill_run`/`skill_account_*`/`skill_financial_*` card strings.
- Do not merge the model-facing and screen-facing rejection texts (`SkillSourceTools.rejectionText` vs `SkillDocuments`).

**Decisions (owner, 2026-12-10):**
- The three behaviour-changing Epic 6 items (LlmRouter USER recast from 6.13, generic audit-write loss from 6.14, packages v2 from 6.18) are recorded by their existing `deferred-work.md` entries. No new tickets now.
- The plan stays whole (about 2,200 tokens).
- A Sonnet subagent builds; omp `openai-codex/gpt-6.2-sol` (high) reviews.

</frozen-after-approval>

## Code Map

Item numbers match the Disposition table. Paths: `core/…/core/`, `data/…/data/`, `app/…/app/`, `userland/…/userland/` under `src/main/kotlin/dev/lusalhi/lumynoid/`.

- `core/SkillFolder.kt` -- private `sha256Pattern` (:171), `internal sha256Hex` (:256). Home of the shared digest check and hash (C3, C5).
- `core/SkillCatalog.kt` -- `kebab` (:86, :106); KDoc of `fromArchive` (:46-49), `fromFolder` (:56).
- `core/SkillTools.kt:123,149` -- `skillName` check (C4). `core/SkillInstallTool.kt:89-91` -- `digestPattern`/`isDigest`, used by `TaskRunner.kt:245` (C3).
- `core/SkillArchiveReader.kt:20` -- KDoc "local skill archive" (C9).
- `data/InstalledSkillStore.kt` -- `writePlan` (:201-210) vs `publishRevision` (:322-337) temp+fsync+publish; `:180-184` vs `:316-321` stage-if-absent; `:211-218` vs `:340-344` delete-children-except; `:232` inline string read; `:485` vs `:549` record-id check; `:616-631` own `digestPattern`, `idPattern`, `sha256()`.
- `app/skill/SkillSources.kt` -- `redirectTarget` (:645-656, copy of `web/WebReader.kt:99-109`); four `MarketplacePluginListing(…emptyList()…)` (:269-289, class :135-143); `DROPPED` :622, `SHA` :620, `FILE_MODES` :621, inline encode :173, `"github.com/"` :420, `string()` :668, `bounded()` :670, tree check :222.
- `app/skill/ClaudeMarketplace.kt` -- `DROPPED` :87, `SHA` :90, `GitTree.isPlainFile` :43, `isFolder`, `text()` :293, `quote()` :296.
- `app/skill/SkillSourceTools.kt` -- schemas :145-153 and :235-240; inline string read :159.
- `app/skill/SkillDocuments.kt:40-45` -- `SkillInstallProposal`; sole caller `ChatViewModel.kt:735-746`.
- `app/src/main/res/values/strings.xml:20` -- `chat_skill_package`, unused.
- `userland/PackagePlans.kt` -- `readSmallFile` :588 (5 callers); global reads :1222, :1225, :1281, :1284, :1428, :1435, :1444-1445; npm project writes :1026-1028, :1087-1089, :1458-1459; `readRequestedList` :561-566 (one caller :1218); requested filter :1438, :1461; `stringOf` :1549; KDoc :418.
- `userland/LanguagePackages.kt` -- `readSmall` :833, `text()` :839, prefix consts :576, :605.
- `userland/LanguageOperations.kt` -- binds :29, :56; `installPip` KDoc :63-66.
- `userland/UserlandRuntime.kt:93-95,120` -- `/workspace` bind built twice.

## Tasks & Acceptance

**Execution:**
- [ ] `core/SkillFolder.kt`, `core/SkillCatalog.kt` -- add public `SkillManifest.isDigest(value)`, `SkillManifest.sha256(bytes)` and `SkillFrontMatter.isValidName(id)`; fix the three KDocs -- C3, C4, C5, C9.
- [ ] `core/SkillTools.kt`, `core/SkillInstallTool.kt`, `core/TaskRunner.kt`, `core/SkillArchiveReader.kt` -- use the shared checks -- C3, C4, C9.
- [ ] `data/InstalledSkillStore.kt` -- `writeAtomically`, `ensureRevision`, `deleteChildrenExcept`, `recordId`; use `string("commit")` and the core checks; drop the local copies. `publishRevision`'s failure cleanup stays at its call site -- C1, C2, C3–C6, C8.
- [ ] `app/web/WebReader.kt`, `app/skill/SkillSources.kt` -- one `internal` redirect resolver in `web/` catching both `URISyntaxException` and `IllegalArgumentException`; both call it -- A1.
- [ ] `app/skill/SkillSources.kt`, `app/skill/ClaudeMarketplace.kt`, `app/skill/SkillSourceTools.kt` -- listing defaults, shared `DROPPED`/`SHA`/`isPlainFile`/`isFolder`/`encodeSegment`/`GITHUB_HOST`, one JSON string extension, one control-char cleanup, one schema helper -- A2, A3, A4, A6, A7, A8.
- [ ] `app/skill/SkillDocuments.kt`, `app/ChatViewModel.kt` -- remove `SkillInstallProposal`, pass the artifact -- A5.
- [ ] `app/src/main/res/values/strings.xml` -- delete `chat_skill_package` after grepping every `res/values*` and layout/XML -- A9.
- [ ] `userland/PackagePlans.kt`, `userland/LanguagePackages.kt` -- use `readSmall`; add `globalNpmLockfile`, `globalPipDists`, `writeNpmProject`, `dropRequested`; drop `readRequestedList` and `stringOf`; prefix consts from `WorkspaceDirectories.PREFIX_ROOT`; fix KDoc :418 -- U3–U6, U8, U9, U10b.
- [ ] `userland/LanguageOperations.kt`, `userland/UserlandRuntime.kt` -- `binds(scratch, null)`; fix `installPip` KDoc; private `workspaceBind(context)` with `WORKSPACE_GUEST` -- U8, U9, U10a.

**Acceptance Criteria:**
- Given the sweep is applied, when the Verification suites run, then every test passes with no assertion changed.
- Given any skill install, search, marketplace or package card, when it is shown, then its key, risk and fields are unchanged from the baseline.
- Given the Disposition table, when the story closes, then each row is done, skipped with a reason, or deferred with a record the owner chose.

## Implementation Notes

- Built by a Sonnet subagent. 18 files changed, no new files (193 insertions, 213 deletions).
- **Shared helpers.**
  - core: `SkillManifest.isDigest`, `SkillManifest.sha256` and `SkillFrontMatter.isValidName`.
  - data: `writeAtomically`, `ensureRevision`, `deleteChildrenExcept` and `recordId`.
  - app/web: `internal resolveRedirect`.
  - app/skill: top-level `JsonObject.string`, `String.bounded`, `encodeSegment` and a private `stringSchema`.
  - userland: `globalPipDists`, `globalNpmLockfile`, `writeNpmProject`, `JsonElement.stringOrNull` and a private `dropRequested`.
- **Other swaps.** The two 40-hex `SHA` regexes now use core's `SkillInstallPlan.isCommit`, which has the same pattern.
- **Edge differences, accepted.**
  - `WebReader.resolveRedirect` now also returns null on `IllegalArgumentException`, as Tasks asked.
  - A `?`-only `Location` in `SkillSources` is no longer re-parsed by `URI`; the resulting string is the same.
  - In `publishRevision`, temp-file creation now sits inside the `try`. If creating the temp file fails, the newly staged and unreferenced revision is deleted at once instead of waiting for the start-time sweep. The record-digest guard still applies.
- **Left alone because the pieces differ.**
  - The `pruneNpm` lockfile read has two failure messages.
  - The Debian requested-list filter keeps names in `after`.
  - `findSkill` checks blob type without a mode.
  - The sweep's record-id read has no `isValidName` check.
  - The shrinkwrap delete stays at the two install sites.
- **Grep check.** `git grep -n chat_skill_package` still matches the live `chat_skill_package_invalid` and `chat_skill_package_install_failed` strings. An exact-name search (`chat_skill_package\b`) over the source and resources is empty.

## Plan Change Log

## Review Triage Log

Pass 1 — quick lens (omp `openai-codex/gpt-6.2-sol`, high). Verdicts: 0 high, 0 medium, 5 low, 0 false. Patched 3, rejected 2, deferred 0.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | `SkillSources.resolve` folder check via `GitTree.isFolder` changes which trees pass | low | patch | Real: `byPath` is `associateBy`, so with a duplicate path the last entry wins. The old scan accepted any tree entry. GitHub does not send duplicate paths, but the frozen rule asks for identical behaviour. Reverted that one check to the original scan. |
| 2 | A temp-file creation failure in `publishRevision` can be masked by a `readRecord` error in the catch | low | reject | Real but rare: the record folder would have to lose permissions between staging and writing. The same masking already applied to write and publish failures before this change. The fix adds a guard. Noted under Implementation Notes "Edge differences". |
| 3 | JSON-string consolidation incomplete: `ClaudeMarketplace.pluginRoot`, `pinned` (sha, ref) and `SkillSourceTools` argument parsing still repeat the read | low | patch | Real for `ClaudeMarketplace` (`:114`, `:272-276`), both named in the app scan. They now use `string()`, with the `in value` Unsupported checks unchanged. `SourceTool.value` also checks `args.size == 1` on the same primitive, so it is a different shape and stays. |
| 4 | `PackagePlans` class KDoc says `root` is replaced by a single rename | low | patch | Real: `commit` moves `root` to `root.old`, then moves the stage in. The phrase predates 6.16, but the sweep rewrote this KDoc. Reworded; KDoc only. |
| 5 | Plan's `git grep -n chat_skill_package` check cannot pass | low | reject | Real: the substring matches the two live strings. The fix would edit this build's plan. The exact-name search is empty (Implementation Notes). |

## Design Notes

**Disposition.** C = core/data scan, A = app scan, U = userland scan.

| Items | Route | Reason |
|---|---|---|
| C1–C6, C8, C9; A1–A9; U3–U6, U8, U9, U10a, U10b | do | identical duplicates, dead code or stale KDoc |
| C7 (`takeIf` at store :120), A10 (narrow `IOException`), U10 (`directoryProblem` → `safeChild`) | skip | not provably identical at the edges |
| C10, U7 | skip | visibility or one-line ternaries; too little gain |
| U1 (shared stage/commit helper), U2 (`guardUsrLocal`) | skip | the "changed while the environment was copied" branch and the pip-removal guard have no JVM test, and the 6.18 device checks have never run |
| `deleteWorkspace` id path (UserlandRuntime :355) | skip | the checks call `deleteWorkspaceTree` directly; moving it gains nothing |
| LlmRouter USER recast (6.13), generic audit-write loss (6.14), packages v2 (6.18) | deferred | behaviour changes; their `deferred-work.md` entries are the record (owner decision) |

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: all pass. This covers the skill catalog, install, card and history suites the ticket names (`SkillInstallationTest`, `InstalledSkillStoreTest`, `SkillSourceToolsTest`, `ToolCardsTest`, `PersistenceTest`) and the package suites.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success, so `SkillSourceConfirmationTest` and `UserlandChecks` still compile.
- `git grep -n chat_skill_package` -- expected: no match.

**Observed:**
- After the review patches, the full unit-test command passed (`dependency policy OK: 183 modules checked`).
- `:app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` passed.
- No test or assertion was edited. No device run; the Epic 6 phone check is still owed.
