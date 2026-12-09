---
title: 'Story 6.13 — Skills install as whole folders and their scripts run through PRoot'
type: feature
ticket: 13
created: '2026-12-09'
status: built
baseline_revision: '1a212b1563649f880c86a5b8f76bec6c00e17d85'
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

**Problem:** Today a skill is only its SKILL.md text. Npm archives keep only SKILL.md and package.json, and the other files are read and then discarded. The full instructions are pinned into every request under a 4,096-char cap. Nothing gives a skill's scripts to PRoot. Story 6.13 is the tracer for AD-21's folder model.

**Approach:** Read a whole Agent Skills folder from a local zip, .skill or npm archive, check it, and compute one canonical manifest digest. The install card binds that digest. The approved revision is stored as an app-owned immutable copy, and old records are migrated once. Package runs get a per-task writable copy at `/skills/<id>`. Context carries only a skill index, and the new READ_ONLY `skill_read` tool reads files from the immutable copy. Installed skills can be removed.

## Boundaries & Constraints

**Always:**
- Canonical form for every source (AD-21):
  - The root is the folder that holds `SKILL.md`. Npm drops `package/`. Zip and .skill drop a single top folder when `SKILL.md` is not at the root.
  - Paths are relative, use `/`, and are sorted.
  - Each manifest entry is path, size, sha256 of the raw bytes, and the executable bit. Zip takes the bit from the Unix mode in the external attributes; tar takes it from the header mode.
  - `__pycache__/`, `node_modules/`, `*.pyc`, `.DS_Store` and `__MACOSX/` are dropped, not rejected.
  - Digest = sha256 of the serialized manifest.
- Checks run before the card, and every rejection gives a reason the user can read.
  - Limits: archive ≤ 8 MiB; inflated bytes are counted, not declared ones. Expanded folder ≤ 16 MiB, ≤ 1,000 files, each file ≤ 8 MiB, path ≤ 255 chars.
  - Rejected: absolute paths, `..`, duplicate paths, a missing or invalid `SKILL.md`, and **every** symlink or other special entry.
- SKILL.md front matter:
  - `name` is required (kebab-case, ≤ 64).
  - `description` is optional (≤ 1,024 chars). Old skills have none.
  - `metadata.version` is optional and shown when present.
  - Npm needs a valid package.json `name`. There is no longer a version-equality rule.
- The install stays app-origin, through `TaskRunner.submitSkillInstall` and the one `skill_install` card:
  - The card shows skill, source, local file name, package, revision (digest), file count, total size and the file list.
  - A different digest means a new card.
  - Nothing runs at install time.
- The immutable copy is written only by install, migration and remove. It is never bound into PRoot.
- The working copy is rebuilt from the immutable copy as real copies (never hard links), keyed by task id, and bound at `/skills` only for `shell_package_run`.
  - It is deleted on `release(taskId)` and swept when the runtime is created.
- `skill_read` returns paths listed in the manifest, after re-checking their hash. Its content is data (AD-8). It needs no workspace.
- Old records (`document`, `package`, legacy `cli`) are migrated once, without download, and stay installed. A failed migration leaves the old record for a retry.
- Old chat history still renders every old `skill_install` field.

**Decisions (owner, 2026-12-09):**
- HTTPS archive links: the user pastes the link into chat. That is 6.14's model tool, so 6.13 adds no link UI.
- Remove: each Skills row gets a ⋮ menu with "Remove" and a confirm dialog, the same pattern as ⋮ → Delete project.
- The plan stays whole (about 2,900 tokens).

**Never:**
- No HTTPS link install, GitHub folder, skills.sh, model install tool or `skill_install_plan`. Those are 6.14 and 6.15.
- No package tools in plain chats (6.17), and no pip or npm location choice (6.18). The index must not promise `shell_package_run` where it does not exist.
- No change to the package tools' approval rules or risk classes. No Room schema change.
- Do not mount `/skills` for package plan, install or remove.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Zip install | `fixture.zip`: `SKILL.md`, `scripts/hello.py` (+x), `references/guide.md` | Card: source, revision, 3 files. Approve → listed. Decline → list unchanged | — |
| Same skill in 3 formats | Same files as zip, .skill (top folder) and npm tgz (`package/`, including package.json in all three) | Identical digest | — |
| Changed content | Reinstall the zip with one byte changed | New digest, new card. The old revision stays until Approve | — |
| Unsafe archive | Symlink entry, `../x`, over 1,000 files, or inflated size over the limit | Rejected before any card, with a specific reason | No task, no record |
| Read | `skill_read{skill:"fixture"}` then `{skill, path:"references/guide.md"}` | File list, then the whole text (pages through `offset`, no 4,096 clip). Unlisted path or hash mismatch → error | Binary file → "not text" error |
| Script run | Project chat, `shell_package_run python3 /skills/fixture/scripts/hello.py` | Approve → output. Decline → nothing runs | — |
| Script writes `/skills` | The script edits `/skills/fixture/references/guide.md` | The next `skill_read` and the next task see the original | — |
| Upgrade | Pre-6.12 `cli` record, 6.12 `package` record, `document` record | Each becomes an immutable folder plus manifest and stays active | Unreadable → skipped, old record kept |
| Remove | Remove an installed skill | Record and folder gone. The next package run has no `/skills/<id>` | Retry-safe |

</frozen-after-approval>

## Code Map

- `core/.../core/NpmSkillArchive.kt` → becomes the reader for `SkillFolder` (new `SkillFolder.kt`):
  - Keep the tar/gzip reader and add a zip central-directory reader using `java.util.zip.Inflater`, with no new dependency.
  - Both readers emit `SkillFolder(files: List<SkillFile(path, bytes, executable)>, manifest, digest)`.
  - Rejections are a typed `SkillArchiveRejected(reason)`.
- `core/.../core/SkillCatalog.kt`:
  - `SkillArtifact` carries a `SkillFolder` plus the parsed front matter (`id`, `description?`, `version?`), with `fromArchive(bytes, fileName)`.
  - Drop `MAX_INSTRUCTION_CHARS`.
  - The port gains `remove(id)` and `read(id, path)`.
  - New `SkillFolderPort` in `:core` (`installed(): List<snapshot(id, manifest, open(path))>`) for `:userland`.
- `core/.../core/TaskRunner.kt`:
  - `installDescription` (:973) uses new keys `skillRevision`, `skillFileCount`, `skillTotalBytes` and `skillFiles` (capped list), and keeps `skill`, `source`, `skillSourceDocument` and `package`.
  - Prompt capture at :741 passes the index.
- `core/.../core/ContextAssembler.kt:80-83` -- one Pinned SYSTEM index message replaces the full instructions.
- New `core/.../core/SkillTools.kt` -- `skill_read` `ToolProvider`:
  - READ_ONLY, `requiresWorkspace=false`, no truncation hint.
  - Pages hold 24,000 chars plus `nextOffset`.
- `data/.../InstalledSkillStore.kt`:
  - Layout is `filesDir/skills/<id>/<digest>/` (files plus `manifest.json`), with records at `installed-skills/<id>.json` as `{format:2, id, digest, …}`.
  - Install stages, fsyncs, renames the folder, then atomically swaps the record. The old revision folder is deleted after the swap.
  - Migration runs under `publishLock` before the first `active()`.
  - Unreferenced folders are swept.
- `userland/.../UserlandRuntime.kt`:
  - Takes `SkillFolderPort?`.
  - The package-run lambda (:57-61) builds `cacheDir/userland/skills/<taskId>/` and adds the `/skills` bind.
  - `release` (:69) deletes it.
  - `redactHostPaths` (:164) gets the new root.
  - `PackageRun.kt` stays as is apart from the bind.
- `app/.../LumynoidApp.kt` -- wire the port to userland, and register `SkillTools` in `ToolRegistry` (:141).
- `app/.../ChatViewModel.kt:706`, `skill/SkillDocuments.kt` -- `fromArchive`, reason strings, and remove.
- `SkillsScreen.kt`, `MainActivity.kt` -- add a ⋮ menu to each `SkillRow` (:137) with Remove and a confirm dialog. Reuse the project screen's ⋮/delete components.
- `CardFields.kt`, `ToolCards.kt` -- new install fields and the `skill_read` label and icon. Keep the old keys. Update `res/values/strings.xml`.
- `docs/context-extensions.md` -- Epic 6 section.
- Intentionally changed tests (AD-21 supersedes the 6.3 behaviour):
  - `SkillInstallationTest`: `approvedRevisionSurvivesReopenAsPinnedInstructions…`, `oversizedSkillIsRejected…` and `combinedRequiredInstructionsFail…` now assert the index.

## Tasks & Acceptance

**Execution:**
- [ ] Task 0, at the baseline before code changes:
  - With the 1a212b1 store, write a `package` record and a `document` record. Save them byte for byte under `data/src/test/resources/legacy-skill/`, next to `alpha-cli-grant.json`.
  - Build the phone fixtures into `build/diagnostics/skill-folder/` and `/home/ubuntu/lumynoid-evidence/6-13/`, and record their SHA-256s:
    - `fixture.zip`, `fixture.skill` and `fixture.tgz` with the same files (Python script, reference, package.json);
    - `fixture-changed.zip`;
    - `symlink.zip` and `oversize.zip`.
- [ ] Core: folder reader, manifest, digest, artifact, port, card fields, index, `skill_read`.
- [ ] Data: folder store, migration, remove, sweep.
- [ ] Userland: per-task working copy and bind.
  - Extend the `PackageRunGuest` fake to capture binds.
  - Add one device check in `UserlandChecks.kt` that reads `/skills/<id>`.
- [ ] App: wiring, remove UI, reason strings, cards.
- [ ] Tests: every matrix row. Add a 10 KB SKILL.md that reaches the model whole through `skill_read`. Add digest golden values for the three formats.

**Acceptance Criteria:**
- Given installed skills, when a request is built, then the system context lists each skill's name, description and `/skills/<id>` path, and does not contain the SKILL.md body.
- Given a plain chat, when the index is built, then it says to read with `skill_read` and does not mention running scripts.

## Design Notes

A per-task working copy matches AD-14: a pause releases the task, so every approved `shell_package_run` starts from a fresh copy. Hard links would let a script write through to the immutable copy. Rejecting all symlinks is stricter than AD-21's "symlink keluar folder". It satisfies the verify text and keeps the manifest free of links, and is logged as an AD-21 follow-through. So is the `__MACOSX/` exclusion.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest` -- expected: all pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success.
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.

**Manual checks:**
- The owner's phone check, deferred to the end of Epic 6: run the ticket's verify steps with the Task 0 fixtures, plus the 6.12 upgrade check.

## Implementation Notes

**Task 0 (baseline 1a212b1).**
- Legacy records were captured byte for byte from the 1a212b1 store by a throwaway test, which was then deleted:
  - `data/src/test/resources/legacy-skill/beta-package.json`: a 6.12 `package` record, `@tools/beta`, with `scripts/hello.py` at mode 755.
  - `data/src/test/resources/legacy-skill/gamma-document.json`: a `document` record with source `bundled`.
- The phone fixtures were built by `/home/ubuntu/lumynoid-evidence/6-13/make-fixtures.py`. They are in `build/diagnostics/skill-folder/` and `/home/ubuntu/lumynoid-evidence/6-13/` (with `SHA256SUMS`). Copies are in `core/src/test/resources/skill-folder/` for the golden tests.

| File | SHA-256 |
|------|---------|
| fixture.zip | `47b85d4ec711cb425eadb80f5e6b7f99548f607b7a370356a4ff033634a77bfe` |
| fixture.skill (top folder `fixture/`) | `3f1f02e9bf26e8c16ad33a4a3f49fa302bb46ea0c3ce29ddc710248bd7cde139` |
| fixture.tgz (`package/`) | `5ea23f54618cecbb1b1d526a669afcec3b6522a174ab4b17274da99deed2f93d` |
| fixture-changed.zip | `c63a2234f1fee7374af3aaf15cc94c2aedaf4adae6fe5afa3969ea6532076424` |
| symlink.zip (`passwd-link`, mode 0120777) | `ada627eb1394a318083fc1716570dc733a9aa0f582b315b4dc21273662c39735` |
| oversize.zip (3 × 6 MiB) | `aa4540d2c5bf1f6fa95f12f89b6e288a245fdf45e417f3523a1beea593ba2597` |

- Golden digests (the revision on the card):
  - fixture in all three formats: `97e52c88dfa8bee5963a3237cc46bfcc0822f7a63264b9859f67edb77e76f606`;
  - fixture-changed: `a2295f74a52f954e6a84e1f877bdad9a782286744182ee916e5a7188956aaf9d`.

**Canonical manifest (6.14 must reproduce these bytes).**
- The format is compact JSON: `{"format":1,"files":[{"path":"…","size":N,"sha256":"…","executable":false},…]}`.
- Files are sorted by the UTF-8 bytes of their path. Only `"` and `\` are escaped in paths.
- The digest is the SHA-256 of those bytes. The stored `manifest.json` holds the same bytes, and `SkillManifest.parse` accepts only that exact form.

**Deviations and follow-throughs.**
- **AD-21 follow-through.** Every symlink is rejected, even one that stays inside the folder, and `__MACOSX/` is dropped. This is the Design Notes decision.
- **npm rules dropped.** The 6.12 npm rules (`.node` addons, `binding.gyp`, lockfile and per-file 2 MiB rules) no longer apply. npm is only a container, and AD-21's limits apply to every format.
- **Lenient front matter.**
  - An invalid `metadata.version` is ignored, not rejected. The card and the Skills row then show the start of the revision.
  - Only `name`, `description` and `metadata.version` are read. Nested values of other keys (`allowed-tools` lists and so on) are not parsed, so real-world YAML is not rejected for them.
  - An empty SKILL.md body is accepted.
- **Index budget.** The index has no per-skill cap of its own. It is bounded by the install limits (name ≤ 64, description ≤ 1,024). Descriptions are collapsed to one line.
- **Card file list.** `skillFiles` lists the first 200 paths. `skillFileCount` always gives the total. The app formats `skillTotalBytes` as a size plus the exact byte count.
- **Old records without an approval.** A legacy `package` or `cli` record that has no `installApproval` migrates with no source, as before. The bytes read from the stored archive do not count as a new local selection.
- **Runtime sweep.** The working-copy sweep at runtime creation runs only in the main app process (`Application.getProcessName()`). A second process can then never delete a live task's copy.
- **Device check.** `UserlandChecks.skillWorkingCopyIsReadableAtSkillsAndWritesNeverReachTheApprovedFolder` is offline: it installs only the base rootfs.
  - It binds `SkillWorkingCopies.prepare(taskId)` at `/skills` in a real PRoot guest. It reads `SKILL.md`, runs a `+x` script, and writes to the copy. Then it checks that the immutable folder and the next run see the original, and that `release` deletes the copy.
  - It does not go through `shell_package_run`, because that needs an apt install over the network. The production bind path is covered by `PackageRunTest.installedSkillsAreBoundAtSkillsAsAFreshCopyForEachRun`.
  - It is registered in `UserlandInstrumentedTest` and in the userland-check launcher (`check_skill_copy`). It is compiled but has not been run on a device.

**Tests changed on purpose (AD-21 supersedes 6.3/6.12).**
- `SkillInstallationTest`:
  - `approvedRevisionSurvivesReopenAsPinnedInstructions…` became `approvedRevisionSurvivesReopenAsPinnedIndexButNotAsHistory`.
  - `oversizedSkillIsRejected…` became `oversizedSkillIsRejectedInsteadOfTruncatingItsInstructionsNowOnlyItsIndexIsPinned`.
  - `combinedRequiredInstructionsFail…` became `combinedRequiredInstructionsFailBeforeProviderDispatchNowCountsTheIndex`.
  - All three assert the index, not the body.
  - The npm card test became `zipInstallCardShowsSourceRevisionAndFilesAndDeclineLeavesTheListUnchanged`, with the new card keys.
  - The version-equality tests were removed.
  - Repair and resume now keep the original skill index.
- `InstalledSkillStoreTest` was rewritten for the folder layout:
  - same-revision reinstall, a failed publish and a failed record sync, tampered files and manifests;
  - remove (retry-safe), and the sweep;
  - migration of `alpha-cli-grant`, `beta-package` and `gamma-document`, and records that cannot migrate staying put.
  - `oversizedLegacyRecordIsExcluded…` became `anOldDocumentOverTheFormerInstructionCapNowMigrates`.
  - The npm admission tests moved to `core/.../SkillFolderTest.kt`.
- `LlmRouterTest`: `primaryAndBackupReceiveTheSameBoundedContextWithCorrelatedTools` and `pinnedSkillsThatExceedTheConfiguredWindowDoNotStartAnAttempt` now pin the index (two SYSTEM messages, not three).
- The `PackageRunTest`, `PackageLifecycleTest` and `PackagePlansTest` fakes take `binds`.
  - `PackagePlansTest` now wires a skill store whose port fails if read. Its apt fake fails on any `/skills` bind, so plan, install and remove never mount `/skills`.
- New tests:
  - `SkillFolderTest`: golden digests and every rejection;
  - `SkillToolsTest`: `skill_read` and the index variants;
  - `SkillWorkingCopiesTest`: real files with `nlink == 1`, writes not leaking, release and sweep;
  - `SkillInstallationTest.aTenKilobyteSkillMdReachesTheModelWholeThroughSkillRead` and `theIndexMentionsScriptsOnlyWhenTheTaskCanRunShellPackageRun`;
  - `ChatDesignTest.folderInstallCardsShowEveryFieldOnTheFaceAndSkillReadHasALabel`.

**Review fixes (2026-12-09).**
- **Store layout.** The layout is now `filesDir/skills/<id>/<digest>/files/<skill files>` plus `<digest>/manifest.json`. This deviates from the Code Map: a skill that ships its own root `manifest.json` no longer collides with the store's manifest.
- **Name length.** A path segment over 255 UTF-8 bytes is rejected as `PATH_TOO_LONG` at admission, because Android filesystems limit a name to 255 bytes.
- **Empty block scalar.** `description: |` or `>` with no body is now an empty description, not a crash.
- **Cleanup after commit.** Cleanup after a committed record swap is best-effort, and so is folder deletion after `remove` has deleted the record. The start-time sweep removes leftovers. Only a failed record deletion is reported as a remove failure.

**Known risks.**
- A pending install card holds the whole checked folder in memory: up to 16 MiB, for up to the 12 h approval lifetime.
- The phone check is deferred to the end of Epic 6, per the owner. Nothing in this story has run on a device yet.

## Plan Change Log

## Review Triage Log

Pass 1 — quick lens (omp `openai-codex/gpt-6.2-sol`, high). Verdicts: 0 high, 2 medium patched, 3 low patched, 6 low/false rejected, 1 deferred.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | YAML front matter: an empty block scalar crashes; a flow-map `metadata` loses its version; a list `description` is accepted as text | low (empty block); low (others) | patch / reject | `dedent` calls `minOf` on an empty list and the generic error escapes. Patched. Flow maps and list descriptions are rare; at worst the card shows no version or the text as-is. Fixing them would mean a YAML flow parser. |
| 2a | A root `manifest.json` in the skill collides with the store's own `<digest>/manifest.json` | medium | patch | `writeStaged` writes the skill files, then CREATE_NEW `manifest.json` in the same folder, so the install fails after approval. Skill files now live under `<digest>/files/`. |
| 2b | A path segment within 255 chars can exceed the 255-byte filename limit | low | patch | A multibyte name passes `isCanonicalSegment` and fails only at the post-approval write. A direct check was added at admission. |
| 3 | Duplicate directory entries accepted; dropped entries count toward 4,096 entries | false / low | reject | Directories are not stored, so a duplicate has no effect. The entry cap guards against zip bombs, and passing 4,096 cache entries is unlikely. |
| 4 | Zip directory entries skip the local-header and CRC checks | false | reject | Directory data is never read or installed, and `size != 0` is already rejected. Nothing untrusted reaches the folder. |
| 5 | A legacy npm record with over 1,000 files stops being active after upgrade | low | reject | The old archive was capped at 2 MiB with no `node_modules`, so over 1,000 files is unlikely. The record stays on disk and is not deleted. A fix needs a separate legacy limit. |
| 6 | An `IOException` reading one legacy record blocks the catalog | false | reject | This is the designed behavior: `readRecord` throws the same way, and an unreadable catalog fails the task as `SKILL_CATALOG_UNREADABLE` (`recordSymlinksAreNotFollowedAndAnUnreadableCatalogIsAnError`). |
| 7 | An install is reported failed after the new revision committed, when old-revision cleanup throws | medium | patch | `Files.newDirectoryStream` sits outside `runCatching`. Post-commit cleanup is now best-effort, and the start-time sweep removes leftovers. |
| 8 | Remove says "try again" after the record is gone, when folder deletion fails | low | patch | After the record is deleted, folder deletion is best-effort; the sweep removes unreferenced folders. |
| 9 | A 24,000-char `skill_read` page can exceed a very small model's prompt budget | low | reject | Only models with about 4K tokens of context hit it, and the task fails with `CONTEXT_LIMIT_EXCEEDED` rather than silently. A fix adds a parameter. |
| 10 | Text-only fallback keeps the index after removing tools, and recasts tool results as USER messages | low / pre-existing | reject / defer | In text-only mode the model has no tools at all, so the index line is inert (index-only context is AD-21's choice). Recasting results as USER messages predates this change and applies to every tool; deferred. |
| 11 | A local file name over 160 chars is dropped from the card | low | reject | Carried from the 6.12 triage (#2): pre-existing, rare, and the source row still shows. |
| 12 | The script-run matrix row is not tested through the approval boundary | false | reject | `shell_package_run` stays DESTRUCTIVE and goes through the runner's generic gate; Approve and Decline for non-READ_ONLY tools are covered by existing runner tests. This change only adds a bind, covered by `installedSkillsAreBoundAtSkillsAsAFreshCopyForEachRun`. |
