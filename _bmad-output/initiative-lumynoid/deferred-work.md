- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-chat-dan-provider/tickets/story-jawaban-tetap-selesai-di-background-dan-bisa-dihentikan-plan.md`
  summary: Block deleting a conversation that has a queued (not yet running) task, or drop that task from the queue when its conversation is deleted.
  evidence: `ChatViewModel.deleteConversation` guards only the runner's `active` task; a task queued behind another conversation's answer still runs after its conversation is deleted, sends an empty request and keeps the foreground service up for nothing. Pre-existing since story 1.7 (noted in its plan), found again in the story 1.8 review.
  resolution: Implemented. Delete is unavailable while any task for the conversation is being submitted, queued, or running. TaskRunner regression test passed.
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-chat-dan-provider/tickets/story-jawaban-tetap-selesai-di-background-dan-bisa-dihentikan-plan.md`
  summary: Without a granted `POST_NOTIFICATIONS`, Android 13+ hides the `task_running` FGS notification from the notification drawer (Task Manager may still list the app; on the owner's phone Lumynoid was not in the active-apps list, which is device-specific and worth checking separately); hand the permission to epic-tugas-terjadwal, which owns it.
  evidence: On the owner's phone with the `v0.1.0` pre-release (2026-11-16), answers finished and were saved with the screen off or the app closed, so the FGS and wake lock work. But the notification was hidden, the permission could not be enabled ("no permissions requested"), and Lumynoid did not appear in the system's active-apps list. The epic's check "the FGS notification disappears after the task" therefore cannot be seen on this phone. The owner chose to accept this and leave notifications to epic-tugas-terjadwal instead of declaring the permission now.
  resolution: Implemented across chat and epic-tugas-terjadwal (Stories 3.1, 3.5, 3.7). Android 13+ declares `POST_NOTIFICATIONS`, requests it once when configured chat opens and again on first-schedule creation onboarding (screen or chat) with a Settings fallback if permanently denied; scheduled-task result, approval-needed, declined, expired, and failed notifications are implemented. The physical-device notification drawer lifecycle check is tracked in Story 3.9 (release APK verification).
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/spike-buktikan-pemasangan-dan-eksekusi-linux-glibc-pada-hp-plan.md`
  summary: Two Alpine launcher checks still expect `TaskFailed(APPROVAL_DENIED)` although a declined task ends as `TaskFinished` since `3aec09f`.
  evidence: The Lumynoid Test launcher reports 11/13 on Redroid; `approvalDenialThenInstallAndBuiltInOperations` and `codingReplaceRequiresCurrentApproval` fail on the old expectation. The cause is TaskRunner behaviour from before spike 9.1, not this change.
  resolution: Fixed in the 'Refactor sweep' plan (9.6). Both checks now accept a declined task ending as `TaskFinished` or `TaskFailed(APPROVAL_DENIED)`; they passed on the Redroid emulator.
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-paket-glibc-dipasang-tanpa-merusak-lingkungan-proyek-plan.md`
  summary: `forceDeleteTree` and `deleteWorkspaceTree` cannot empty a rootfs directory the owner cannot read or traverse.
  evidence: `Files.walkFileTree` opens a directory before `preVisitDirectory`, so `makeOwnerAccessible` runs too late; a package that leaves such a directory in staging would make cleanup and `recover` fail. Unverified: no known package creates one. Settle it with the 9.3 phone check (Python, Go, Git, FFmpeg); the fix is a walker that chmods before listing.
  resolution: Implemented in the 'Paket mengikuti umur proyek' plan. `forceDeleteTree` now gives the owner access to each directory before listing it, never follows links, and `deleteWorkspaceTree` delegates to it. `PackageLifecycleTest` covers mode-000 directories, symlinks out of the tree, and a failed cleanup that resumes; the offline device check covers `package-plans`.

- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-lumy-memakai-paket-yang-terpasang-tanpa-akses-shell-bebas-plan.md`
  summary: PRoot can report exit 0 for a program killed by a signal when an earlier tracee exited normally, so `shell_package_run` may mark a crash as success.
  evidence: In the pinned PRoot (termux 52d65a4) `tracee/event.c` sets `last_exit_status` only in the `WIFEXITED` branch (lines 504-511) and returns it at line 460; a signalled tracee leaves the previous value, and `supervisor.c` forwards it. Medium, unverified on a phone; settle with a run such as `sh script` that spawns a child that exits 0 and then `kill -SEGV $$`. The fix is a patch to `tools/userland/proot-exitkill.patch`.
  disposition: Reviewed in 9.6 and left out of the cleanup sweep because it changes runtime behavior and needs a native build and a phone run; it needs its own ticket.
  resolution: Fixed 2026-12-11 in 0563321 (`plan-proot-root-exit-status.md`): PRoot now returns the first tracee's exit status, 128 + signal when a signal killed it; device check `rootCommandExitStatusIgnoresOtherTracees`.

- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-operasi-bawaan-berjalan-di-rootfs-debian-dan-alpine-dihapus-plan.md`
  summary: A corrupt, oversized or cancelled download in `shell_runtime_setup` (and `shell_glibc_setup`) escapes as an exception, which `TaskRunner` records as `FailureReason.SERVER`, so the user sees a provider-style error instead of the path-free validation message.
  evidence: Pre-existing: the Alpine `rootfs.install` escaped the same way before 9.8 (`Rootfs.kt` download throws IOException "Rootfs archive failed SHA-256 or size validation"; setup tools do not catch it). 9.8 only adds the Node archive to that path. Fix would be a setup-tool catch that returns a data-only failed `ToolOutcome`; needs a decision on the user-facing wording.
  resolution: Fixed in `plan-deferred-bug-batch.md`: setup returns a data-only failed result (download, validation or unpack) ending "Nothing was installed."; cancellation still propagates.
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-operasi-bawaan-berjalan-di-rootfs-debian-dan-alpine-dihapus-plan.md`
  summary: CI no longer bakes a fixture into the instrumentation APK, so the Epic 2 and 9.x device checks run only from an APK built locally with `stageGlibcFixture` and `stageNodeFixture`.
  evidence: 9.8 removed the Alpine fixture (the only one CI staged); the Debian rootfs fixture needs mmdebstrap, sudo and snapshot.debian.org, and Node adds a 57 MB download, so staging them in every CI run conflicts with the owner's wish for fewer and lighter CI builds. Owner decides whether CI should build and bundle both fixtures or keep them on demand (current behavior).

- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-kandidat-apk-bertanda-tangan-lolos-uji-cli-glibc-di-hp-plan.md`
  summary: Triage the remaining cubic review findings on PR #21, starting with `inlineShell` missing value-taking options such as `bash --rcfile <file>`, `readMarker` letting I/O errors escape, UTF-8 cut at the output limit, and the stale phone-check text in README.
  evidence: PR #21 has 35 cubic comments. Checked before the v0.5.0 merge and not release blockers: the mode-000 copy case (`/workspace` is in the rootfs archive), the Node pin (matches nodejs.org SHASUMS256 and size), and installer replacement (a valid install returns early). The others are unverified.
  resolution: Handled by `plan-pr21-review-findings.md`: `readMarker` I/O errors (#25) and the UTF-8 cut (#16) fixed; `inlineShell` bypasses such as `--rcfile` documented, not patched, per the owner's 2026-12-06 decision (#24, #26). The stale handset-check text in README was corrected on 2026-12-11. The remaining text-drift items stay in the entry below.

- source_plan: `_bmad-output/initiative-lumynoid/plan-pr21-review-findings.md`
  summary: Remaining PR #21 review items are text drift (#9-#14, #17, #18, #20, #21, #29-#32, #34, #35), the API 36 versus 37 handset criterion (#15, owner decision) and test tooling (#22, #23).
  evidence: Triaged 2026-12-07. This replaces the "others are unverified" note above: #4, #5, #16, #24-#26 and #33 are handled by the source plan; #1-#3, #6-#8 and #19 need no action; #27 and #28 have their own entries. The text drift items were not checked one by one.
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-tampilan-desain/tickets/story-app-memakai-warna-font-dan-ikon-lumynoid-plan.md`
  summary: Restyle the unchecked Switch to the design's off state (white thumb with shadow, fill-strong track, no outline) where provider and web-search switches are restyled in 10.4/10.5.
  evidence: With the 10.1 theme, stock M3 draws the unchecked thumb and border in `outline` (#cfcfcf on #e9e9e9 light, #3b3b3b on #242424 dark), about 1.3:1; per-screen switch styling is out of 10.1's scope.
  resolution: Fixed in Stories 10.4 and 10.5 (provider and web-search switches use `LumynoidSwitch`).
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-tampilan-desain/tickets/story-app-memakai-warna-font-dan-ikon-lumynoid-plan.md`
  summary: The framework date and time pickers in ScheduleScreen show platform fonts, not Geist; consider Compose pickers when 10.5 restyles the schedule form.
  evidence: `ScheduleScreen.kt:549-585` opens `DatePickerDialog`/`TimePickerDialog`; 10.1 themes their colours only, and their headers and clock faces use fixed sans-serif text appearances.
  resolution: Fixed in `plan-epic-10-design-leftovers.md`: the schedule form uses Material 3 date and time pickers coloured from `LumynoidTheme` (Geist from the app typography).
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-tampilan-desain/tickets/story-app-memakai-warna-font-dan-ikon-lumynoid-plan.md`
  summary: Owner decision on contrast of the design's border-strong token for unfocused input borders (about 1.6:1 light, 1.8:1 dark, under the 3:1 non-text guideline).
  evidence: Default `OutlinedTextField`s in `Screens.kt:209-215` and `ProviderScreens.kt:349-383` draw `outline` = border-strong, the same colour as the Foundations Field Box.
  resolution: Owner kept the design's `borderStrong` token for unfocused field borders on 2026-12-11; no contrast change.
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-tampilan-desain/tickets/story-app-memakai-warna-font-dan-ikon-lumynoid-plan.md`
  summary: In light mode the provider screen's active-model label and Edit button (pink on a default M3 Card, fill-strong) are about 4.1:1; 10.5 should put them on design cards (bg) or use signal-text.
  evidence: `ProviderScreens.kt:133-150` uses `primary` text inside a default `Card` (`surfaceContainerHighest` = #e9e9e9); #d61f69 on #e9e9e9 is about 4.06:1.
  resolution: Fixed in Stories 10.4 and 10.5 (provider screen restyled on design cards).
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-tampilan-desain/tickets/story-percakapan-proyek-settings-dan-skills-punya-layar-sesuai-des-plan.md`
  summary: Remove the now-unused skill input descriptor (fd 3 slot, `hasInput` launch field, empty "Selected input" staging) from IsolatedSkillWorker, SkillRuntimeService and bootstrap.cjs.
  evidence: 10.4 deleted selected-file input; the worker still stages an always-empty descriptor (IsolatedSkillWorker.kt:75, 188). Changing the fd layout needs a device run of the isolated skill process, so it waits for 10.6.
  resolution: Removed in Story 10.6 (e2eda32); the isolated skill worker itself was deleted in Story 6.12.

- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-paket-dipasang-sekali-dan-dipakai-di-semua-proyek-plan.md`
  summary: Shared apt lists let one project's plan refresh the index that another project's pending install reuses, so a pinned version can disappear before install.
  evidence: Review 9.9 #3; PackagePlans install reuses non-empty apt/lists. Fails safely (nothing changed); fix could keep lists per plan or re-plan automatically.
  resolution: Covered by `sharedPackageInstalledInOneProjectRunsInAnotherUntilRemoved` (jq installed from project A, run from project B's `/workspace`), also in the handset check app.
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-paket-dipasang-sekali-dan-dipakai-di-semua-proyek-plan.md`
  summary: Add a device check that installs a real package from project A and runs it from project B with B's workspace at /workspace.
  evidence: Review 9.9 #6; UserlandChecks only asserts package-env survives project deletion. Candidate for 9.12.
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-skill-pihak-ketiga/tickets/story-skill-terpasang-sebagai-folder-utuh-dan-skripnya-berjalan-le-plan.md`
  summary: The text-only fallback in `LlmRouter` recasts earlier tool results (including `skill_read` and web reads) as USER messages, which may conflict with AD-8's rule that tool content stays data.
  evidence: Raised by the 6.13 review at `LlmRouter.kt:125-128,318-325`. This predates 6.13 and applies to every tool. To settle it, check whether the recast text is marked as tool data, and decide whether AD-8 allows a USER role there.
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-skill-pihak-ketiga/tickets/story-paket-pip-dan-npm-dipasang-per-proyek-atau-global-plan.md`
  summary: Packages v2 proposal, parked by the owner until Epic 6 is done (2026-12-10). (1) A shared download cache, checked by hash. (2) Global pip/npm staging that copies only /usr/local. (3) npm scripts and pip source builds allowed per package, flagged on the card (reverses two 6.18 decisions). (4) Workspace package removal; stale-plan digests per ecosystem; the ESM hook only when npm packages exist. (5) Optional: workspace installs run without a card (like Claude Duet, which asks only for outward actions); global installs and scripts keep a card.
  evidence: Owner asked how to cut 6.18's limits. Measured: the ESM hook adds about 175 ms per node start on Node 20. `copyRootfsTree` copies the whole rootfs for every global pip/npm change. Owner said "nanti dulu, beresin dulu epic 6".
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-skill-pihak-ketiga/tickets/story-pengguna-meminta-agent-memasang-skill-dari-chat-plan.md`
  summary: An approved model-path tool (now including `skill_install`) can commit its change, then fail to append its ToolResult. The task then ends SERVER while the change stands. The Skills-screen install path retries its audit write; the generic path does not.
  evidence: 6.14 review finding 7, `TaskRunner.kt` ~:898-909 against `tryAppendAudit` at ~:986-991. The same holds for `shell_package_install` and other PERSISTENT/DESTRUCTIVE tools.
  resolution: Fixed in `plan-deferred-bug-batch.md`: an executed model-path call writes its result with the audit retry (park, retry the result then a SERVER terminal), like the audit-only paths.
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-shell-bebas/tickets/story-refactor-sweep-plan.md`
  summary: The skill sentence in the ContextAssembler skill index ("that copy is fresh for each run", naming only `shell_exec`) is stale: background processes also get a `/skills` copy, built once when the process starts. Reword it.
  evidence: 11.6 sweep item S3. `ContextAssembler.kt` `SkillIndex.message`. The text is model-visible and `SkillToolsTest` and `SkillInstallationTest` pin parts of it, so a fix is new scope, not a refactor.
  resolution: Fixed in `plan-deferred-bug-batch.md`: the sentence names shell_process_start and says each command or process gets its own copy made when it starts.
- source_plan: `_bmad-output/initiative-lumynoid/tickets/epic-shell-bebas/tickets/story-refactor-sweep-plan.md`
  summary: Service workers that a page registered in the local server preview (11.5) may survive `deleteAllData` and the deletion of the chat or project that ran the server.
  evidence: 11.6 sweep, unverified. Settle it in the Epic 11 phone check: register a service worker from a preview page, delete the data, open another server on the same port and see whether the old worker answers.
  resolution: Confirmed on redroid and fixed 2026-12-11 (`plan-server-preview-web-data-wipe.md`): the main process stops `:serverpreview` and deletes its WebView folders under WebView's own data lock before another server's preview opens and after a chat or project is deleted.

- source_plan: `_bmad-output/initiative-lumynoid/plan-epic-10-design-leftovers.md`
  summary: Editing an existing one-time schedule seeds the pickers and saves in the device's current zone, not the schedule's stored `zoneId`, so a schedule made in another zone shows and saves a shifted time.
  evidence: Review of the design leftovers (finding 1). `ScheduleScreen.kt` edit form sets `val zoneId = ZoneId.systemDefault().id` while the list formats the trigger in the stored zone. Pre-existing: the framework pickers used the same zone. A 09:30 Jakarta schedule edited on a Los Angeles device opens at 18:30 the previous day.
  resolution: Fixed in `plan-deferred-bug-batch.md`: an edit keeps the stored zone for every schedule kind (`scheduleFormZone`).

- source_plan: none
  summary: Fix PRoot reporting exit 0 for a signal-killed tracee after an earlier tracee exited normally (patch in `tools/userland/proot-exitkill.patch`), as its own story.
  evidence: Split from the 2026-12-11 deferred bug batch by the owner: it needs a native rebuild and a phone run, unlike the four Kotlin fixes.
  resolution: Done 2026-12-11 in 0563321 (`plan-proot-root-exit-status.md`).

- source_plan: `_bmad-output/initiative-lumynoid/plan-proot-root-exit-status.md`
  summary: The redroid device check `languagePackagesStayInTheirWorkspaceOrAreSharedUntilRemoved` fails: `semver` installed only in workspace B resolves from workspace A (`run-node-a` exits 0 and prints 1.2.3).
  evidence: Seen on redroid 2026-12-11 with and without the PRoot exit-status patch (`UserlandChecks.kt:1080`). Unknown whether it is a stale global install left on redroid's persistent volume by an earlier run or a real isolation bug; settle it by running the check on a cleared app data directory, then on a phone.
  resolution: Test bug, not an isolation leak: Debian's `npm` depends on `node-semver`, which installs semver system-wide, so `require('semver')` resolves in every workspace. The check now asserts where semver resolves from (B's workspace folder in B, never in A); it passes on redroid.

- source_plan: `_bmad-output/initiative-lumynoid/plan-proot-root-exit-status.md`
  summary: `shell_package_plan` for the npm package `he@1.2.0` (workspace) fails inside PRoot with `npm ERR! code ENOENT syscall rename` from `/tmp/npm-cache/_cacache/tmp/<id>` to `content-v2/sha512/...`; `semver@7.6.3` plans fine on the same build.
  evidence: Reproduced twice on redroid arm64 on 2026-12-11 while trying `he` as a replacement test package. Unknown whether it is PRoot path translation, npm's cache under the `/tmp` bind, or this package; if it is general, users can hit it when installing some npm packages. Settle it by planning `he` and a few other small packages in the guest and checking whether the destination folder exists before the rename.
  root cause (2026-12-11): a race in PRoot's link2symlink, not in `he`. The link count is part of the data file's name (`.l2s.X.0002`), so changing it (`link2symlink.c` 948-959 on link, 1010-1024 on unlink) renames the data file and then recreates the intermediate symlink. PRoot's `canonicalize()` resolves a symlink-following syscall to the data file's host name when the syscall starts, so another thread's `chmod` or `stat` that is already on its way to `.0002` gets ENOENT once the count changes. cacache's `move-file.js` links the temp file into `content-v2`, then runs `unlink(src)` and `chmod(dest)` in parallel; when the chmod loses it falls back to `rename(src)`, which is already gone. Measured on redroid with 960 link+unlink+chmod moves, 8 in flight: 4, 12 and 7 ENOENT on chmod in three runs (about 1%); with `UV_THREADPOOL_SIZE=1` 0 in all three, at about 1.3x the time. Making only the intermediate swap atomic does not fix it, because the data file's name still changes; a native fix needs a count that does not live in that name.
  mitigation options: (a) `UV_THREADPOOL_SIZE=1` in `LanguageOperations.environment()` fixes the package tools' npm plan, install and remove; it does not cover a user's own `npm install` through `shell_exec` unless the shell environment sets it too. (b) A link2symlink redesign in the PRoot patch, as its own story with a native rebuild.
  resolution: Option (a) built 2026-12-11 (`plan-npm-link2symlink-race.md`): `UV_THREADPOOL_SIZE=1` in `GlibcGuest.ENVIRONMENT`, so package tools, `shell_exec` and background processes all get it; a command can override it. Redroid: 0 failures in 3x960 moves, 49 with 4 workers; npm install of express takes about the same time. Option (b), the link2symlink redesign, stays open for programs other than Node.
