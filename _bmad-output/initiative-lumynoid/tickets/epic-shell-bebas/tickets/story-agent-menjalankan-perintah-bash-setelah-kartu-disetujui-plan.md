---
title: 'Agent runs a bash command after the card is approved (shell_exec tracer)'
type: feature
ticket: '1'
created: '2026-12-10'
status: done
baseline_revision: '21b59aae8618c013d83f1b7e196cb5ddc69f2f84'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md#ad-28--satu-lingkungan-paket-linux-untuk-semua-proyek'
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md#ad-29--shell-bebas-dan-proses-latar'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** `shell_package_run` runs one program per call and refuses inline shells, so the agent cannot use pipes, `&&`, redirects or scripts the way a coding agent does.

**Approach:** Replace `shell_package_run` in the registry with `shell_exec(command, cwd?, timeoutSeconds?)`, which runs `bash --noprofile --norc -c <command>` in the shared package environment behind a DESTRUCTIVE card that shows the full command (AD-29). Old `package_run` cards keep rendering; scheduled tasks never get the shell tools.

## Boundaries & Constraints

**Always:**
- Execution per AD-29: env set by the app (`runEnvironment`, AD-28), `HOME=/workspace/.lumynoid/home`, `/tmp` bound to a per-task session folder in the cache. Both are outside the package environment root.
- Binds: `/workspace` = the task's scope (project or chat scratch), `/skills` = a fresh working copy when skills are installed.
- If the shared environment does not exist yet, create it from the base rootfs first (copy, marker, base package list, atomic commit), as the first install does. Never run on the base rootfs itself. If the base rootfs is missing, return a message that tells the model to call `shell_runtime_setup`; nothing runs.
- Hold the AD-28 environment lock for the whole command, so installs and removals wait for it.
- Output: 32 KiB head + 16 KiB tail (the existing `OUTPUT_LIMIT`), host paths redacted, `[exit code N]` first. Default timeout 120 s, max 900 s; a timeout kills the whole process tree.
- `assess` is `DESTRUCTIVE` for a valid request and `DENIED` for a malformed one.
- Card key `shell_exec`: fields `command` (full text, scrollable), `directory`, `timeout`, plus `project` or `workspace` (`RUN_CARD_CHAT_WORKSPACE`).
- Registry snapshot hides `shell_exec` and every `shell_process_*` name for `Origin.Scheduled` (AD-6), in addition to the userland `interactive` filter.

**Never:**
- No per-chat grant, no background processes, no process list (stories 11.2–11.4).
- No parsing or filtering of the command text. The card is the control (C8).
- Do not delete the `package_run` card key, title, icon, risk line or summary fields: old chats still render them.
- No stdin argument. `shell_exec` has none.
- No change to package plan, install or removal behaviour beyond what sharing the environment-creation step needs.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Happy path | `ls /workspace \| wc -l && echo ok`, approved | `[exit code 0]` then the count and `ok` | none |
| No environment yet | base rootfs installed, no `package-env/root` | environment created from base, then the command runs | creation failure: "nothing was run", the lock is released |
| No base rootfs | base rootfs absent | not run; message asks for `shell_runtime_setup` | succeeded=false |
| Non-zero exit | `false` | `[exit code 1]`, succeeded=false | none |
| Timeout | `sleep 999`, timeoutSeconds=1 | tree killed; time-limit message | succeeded=false |
| Bad cwd | `../x`, absolute, or missing folder | refused before start | succeeded=false |
| Malformed args | unknown key, empty command, oversized, NUL | `assess` DENIED | runner refuses |
| Install during exec | install called while exec runs | install waits until exec returns | none |
| Scheduled task | origin Scheduled | no `shell_exec` or `shell_process_*` in the snapshot | none |
| Old chat | event with key `package_run` | renders as before | none |
| Pending old approval at update | `shell_package_run` card pending when the new APK installs | start-up recovery closes the task `INTERRUPTED` (AD-22); the card shows as no longer decidable; nothing runs | none |

</frozen-after-approval>

## Code Map

- `userland/.../PackageRun.kt` -- holds `PackageRunTool` (to remove), plus the shared parts to keep: `PackageRunGuest` (used by `LanguageOperations`), `runEnvironment`, `OUTPUT_LIMIT`, `SKILLS_GUEST`, `RUN_CARD_CHAT_WORKSPACE`, `directoryProblem`, the exit mapping and the redaction. `inlineShell`, `STDIN_WRAPPER` and the stdin code go away.
- `userland/.../PackagePlans.kt` -- `tools()` around line 457 builds the run tool; `withInstalledRoot` takes the `lock`. The first install's from-base path is at line 930 (`targetOf`, `copyRootfsTree`, `writeMarker`, `writeNameList(ROOT_BASE)`, `commit`, `recover`). Line ~1101 says "Programs run with shell_package_run".
- `userland/.../UserlandRuntime.kt` -- run-guest lambda (line 60), `release()` (skill copies), `sweepSkillCopies`, `startGlibcGuest`/`launchGuest`, `scratchRoot`, `redactHostPaths`.
- `userland/.../SkillWorkingCopies.kt` -- `prepare(taskId)` / `release` / `sweep`; the KDoc names `shell_package_run`.
- `core/.../Tool.kt:160` -- `ToolRegistry.snapshot`, hides `schedule_*` for Scheduled.
- `core/.../TaskRunner.kt:759,1099` -- `canRunSkillScripts = PACKAGE_RUN in registry`.
- `core/.../ContextAssembler.kt:66,199` -- `SkillIndex` skill-script sentence.
- `app/.../ToolCards.kt` -- `TOOL_CARD_KEYS`, `toolTitle`, `toolIcon`, `riskLabelRes`, `fieldLabel`, `PACKAGE_RUN_SUMMARY_FIELDS`.
- `app/.../CardFields.kt` -- `approvalSummaryKeys`, `callFieldScrollHeight`.
- `app/src/main/res/values/strings.xml` -- `tool_package_run`, `tool_risk_package_run`. English only.
- `userland/src/checks/.../UserlandChecks.kt:907-1016,1165` -- device checks that call `shell_package_run`.
- Tests: `PackageRunTest`, `UserlandToolsTest:119-125`, `core/SkillToolsTest:140-143`, `core/SkillInstallationTest:717-740`, `app/ToolCardsTest`, `app/ChatDesignTest`.

## Tasks & Acceptance

**Execution:**
- [x] `userland/.../ShellExec.kt` (replaces `PackageRun.kt`) -- `ShellExecTool` (`name = "shell_exec"`, `WorkspaceNeed.ANY`): strict schema (`command` 1..16 KiB, `cwd` ≤1 KiB, `timeoutSeconds` 1..900), parse/assess/describe/execute as in Boundaries. Argv is `["/bin/bash","--noprofile","--norc","-c",command]`. Create the host `HOME` folder in the workspace before the run. `target` = the command cut to 200 chars. The description asks for scripts and servers to listen on 127.0.0.1 and states that the call needs approval. Keep the shared helpers listed in the Code Map.
- [x] `userland/.../PackagePlans.kt` -- add `withShellRoot(block: suspend (ShellRoot) -> T)` under the same `lock`. It recovers an interrupted swap and creates the environment from base when it is missing: `copyRootfsTree(base, stage)`, `retargetLinks(stage, stage, <dir>/root)`, `writeMarker(spec.version, spec.sha256)`, `writeNameList(ROOT_BASE, <base dpkg names>)`, then `commit` under `NonCancellable`. It yields the root, or a "setup required" state when there is no base rootfs. Never call `withInstalledRoot`/`installedRoot()` inside it: `Mutex` is not reentrant. `tools()` registers `ShellExecTool` in place of `PackageRunTool` (still `interactive` only). Change the 1101 text to `shell_exec`.
- [x] `userland/.../UserlandRuntime.kt` -- wire the exec guest. Add a per-task tmp folder `scratchRoot/tmp/<taskId>`, bound to `/tmp`, deleted in `release()` and swept at start with the skill copies.
- [x] `userland/.../SkillWorkingCopies.kt` -- update the KDoc to say `shell_exec`.
- [x] `core/.../Tool.kt` -- hide `shell_exec` and the `shell_process_` prefix for `Origin.Scheduled`.
- [x] `core/.../TaskRunner.kt`, `ContextAssembler.kt` -- the constant becomes `shell_exec`. The `SkillIndex` sentence becomes "Commands run with shell_exec see each skill's files at /skills/<name>; …".
- [x] `app/.../ToolCards.kt`, `CardFields.kt`, `strings.xml` -- add the `shell_exec` key: title "Run a command", the square-terminal icon, a risk line ("Runs a command that can read and change this workspace's files and the shared packages, and use the network"), a `command` field label, `SHELL_EXEC_SUMMARY_FIELDS`, and a 160.dp scroll height for `command`. Keep every `package_run` entry.
- [x] `userland/src/checks/.../UserlandChecks.kt` -- move the `shell_package_run` calls to `shell_exec` with the equivalent command strings.
- [x] Tests -- `ShellExecTest` (replaces `PackageRunTest`) covers the matrix rows for userland. Includes: argv/env/binds/cwd/HOME//tmp, environment created from base (links retargeted; a package plan made against the base before it still validates after), no base, timeout, exit, malformed, describe fields, and install waiting on a suspended exec. Update `UserlandToolsTest`, `SkillToolsTest`, `SkillInstallationTest`. Add a `ToolRegistry` Scheduled test. In `ToolCardsTest`, cover the `shell_exec` title, risk and summary, and that `package_run` still resolves.

**Acceptance Criteria:**
- Given a project chat or a plain chat, when the model calls `shell_exec`, then the card shows the full command, the folder and the scope. Approve runs it and shows the output and exit code; Decline runs nothing.
- Given a task registry snapshot for an interactive task, then it holds `shell_exec` and no `shell_package_run`.
- Given the build, when the unit tests and the debug APK builds run, then they pass.

## Implementation Notes

**Built by** a Sonnet subagent. **Reviewed by** omp gpt-6.2-sol (high). Owner choice, 2026-12-10.

**Shape:**
- `PackageRun.kt` became `ShellExec.kt`. It holds `ShellExecTool`, `ShellTempFolders` (`cache/userland/tmp/<taskId>` bound at `/tmp`, deleted in `release()` and swept at start; `sweepSkillCopies` is now `sweepScratch`) and the shared helpers.
- `PackagePlans.withShellRoot` returns a `ShellRoot`: `Ready`, `SetupRequired` or `Damaged`.
- `WorkspaceDirectories.home(scope)` makes `HOME` and refuses a linked `.lumynoid`.

**Deviations:**
- `ShellRoot.Damaged` is new. A `root` that has no valid marker is neither used nor replaced, because it may hold the owner's packages.
- `RESULT_LOST` is new (review #2). An IOException after `guest.run` starts says the command may have run.
- `escapeInvisibleCharacters` is new in `:app` (review #4).
- `ShellExecTool.temp` and `PackagePlans.shellTemp` default to null so other tests need not wire them. Production always wires both.

**Not run on a device:** bash under PRoot, the HOME and `/tmp` binds, and how long the first environment copy takes on a phone. These go into the owner's phone check at the end of Epic 11.

## Plan Change Log

## Review Triage Log

**Pass 1 (quick lens: omp openai-codex/gpt-6.2-sol, high).** 7 findings: 0 high, 2 medium, 4 low, 1 false, 0 maybe-false. Patched: 5. Rejected: 2.

1. **low → patch.** `ShellExec.kt`: a syntactically bad `cwd` (`../x`, `/etc`) passed `parse`. It got a DESTRUCTIVE card and was refused only after approval. The fix moves the syntax check into `parse`, so `assess` returns DENIED.
2. **medium → patch.** `ShellExec.kt`: the IOException catch also wrapped `guest.run`. `UserlandProcesses.Session.await` can throw while it reads output or runs `afterExit`, which happens after the process exited. The command had run, but the result said "Nothing was run." The fix keeps that text only for failures before launch; an IOException from inside the run now says the command may have run.
3. **false.** `PackagePlans.kt` plan staleness after shell edits to non-package files. AD-28 defines the digest as dpkg status plus the global pip and npm records (`environmentStateOf`). Changes outside those records do not make a plan stale, by design.
4. **medium → patch.** `CardFields.kt`: the `command` field showed Unicode format characters (Cf, bidi overrides) and control characters raw. The card is the only approval control. The fix shows each one as a visible escape on the card; bash still gets the original text.
5. **low → patch.** `ShellExec.kt`: the package-install hint on exit 126/127 was dropped, against the Code Map's "keep the exit mapping". It is restored.
6. **low → reject.** `ShellExecTest`: the timeout test injects `Deadline`, and the lock test uses `withInstalledRoot`. The install and removal tools' `execute` take the same `lock.withLock` (`PackagePlans.kt:936,1370`). Killing the process tree belongs to `UserlandProcesses` and is tested there. Users never meet this, and the fix would add test machinery.
7. **low → patch.** `docs/context-extensions.md:94` still listed five `shell_package_*` tools for plain chats.

## Design Notes

The environment lock makes a long `shell_exec` (up to 900 s) block installs for that long. AD-28 accepts this. Background processes (11.2) do not hold the lock.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: all pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success.
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.

**Manual checks:**
- Owner phone check at the end of Epic 11 (CI debug APK): the ticket's verify steps.

**Result (2026-12-11):** the owner ran these checks on the CI debug APK from run 48708412245 and reported that they pass. No per-check details were recorded.
