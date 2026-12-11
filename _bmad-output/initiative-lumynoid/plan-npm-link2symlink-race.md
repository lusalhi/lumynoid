---
title: 'Node runs with one libuv worker so npm stops hitting the PRoot link2symlink race'
type: bugfix
ticket: ''
created: '2026-12-11'
status: built
baseline_revision: 'c27c72337fbefa99d1f28f3da69fcb5cb4aef9f7'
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

**Problem:** npm plans and installs fail at random with `npm ERR! code ENOENT syscall rename ... _cacache/tmp/<id> -> content-v2/...` (seen by the owner in real use and twice in a device check). Cause: PRoot's `--link2symlink` keeps a faked hard link's count in the data file's name, so an `unlink` renames that file; npm's cache runs `unlink(src)` and `chmod(dest)` on two libuv threads at once, the `chmod` (already resolved to the old name) gets ENOENT, and npm's fallback `rename(src)` fails. Measured on redroid: 4, 12 and 7 ENOENT per 960 parallel moves; 0, 0, 0 with `UV_THREADPOOL_SIZE=1` (deferred-work.md, c27c723).

**Approach:** Set `UV_THREADPOOL_SIZE=1` in the base environment of every glibc guest run, so the package tools' npm calls, every `shell_exec` command and every background process start Node with one libuv worker. A command can still set its own value.

## Boundaries & Constraints

**Always:** One place sets the variable, the base glibc guest environment, so foreground runs, background processes and the package tools cannot drift apart. A command's own `UV_THREADPOOL_SIZE=<n> node …` wins. A KDoc comment says why the variable is there and points at the link2symlink race.

**Never:** No change to PRoot, the PRoot patch or link2symlink (the native redesign stays a deferred option). No retry loop around npm. No change to model-visible tool texts, tool schemas or package plan hashes. No CI APK build, no push.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Package tool npm call | `shell_package_plan` / install / remove for npm | npm runs with `UV_THREADPOOL_SIZE=1` | npm failures reported as today |
| Shell command | `shell_exec` `node -e "console.log(process.env.UV_THREADPOOL_SIZE)"` | prints `1` | No error expected |
| Background process | the environment `shell_process_start` launches with (base guest map + `guestEnvironment`) | carries `UV_THREADPOOL_SIZE=1` (unit test; no device check starts background processes today) | No error expected |
| User override | `UV_THREADPOOL_SIZE=4 node -e …` in `shell_exec` | prints `4` | No error expected |
| Parallel cache moves | the 960-move link+unlink+chmod loop from the probe, run 3 times through `shell_exec` | 0 failures in every run | A failure count above 0 fails the check |

</frozen-after-approval>

## Code Map

- `userland/src/main/kotlin/dev/lusalhi/lumynoid/userland/PackagePlans.kt:43-50` -- `internal object GlibcGuest`, `ENVIRONMENT` map (PATH, HOME, LANG, DEBIAN_FRONTEND). Add `"UV_THREADPOOL_SIZE" to "1"` here, with the reason in the object's KDoc. Every glibc guest launch merges this map first: `UserlandRuntime.startGlibcGuest` (`UserlandRuntime.kt:175`, foreground runs and `LanguageOperations` npm/pip calls) and the background launcher (`UserlandRuntime.kt:189`). Later maps (`ShellExecTool.runEnvironment`, `LanguageOperations.environment()`) do not set it, so it survives; do not add it there too.
- `userland/src/main/kotlin/dev/lusalhi/lumynoid/userland/LanguageOperations.kt:140-155` -- `environment()` KDoc lists what pip and npm calls run with; mention in one clause that the base guest environment adds one libuv worker. No map change.
- `userland/src/test/kotlin/dev/lusalhi/lumynoid/userland/ShellExecTest.kt` -- JVM tests of `runEnvironment`/`guestEnvironment`; add a test that `GlibcGuest.ENVIRONMENT + ShellExecTool.guestEnvironment(root)` (what both `shell_exec` and `shell_process_start` launch with: `ShellExec.kt:230`, `BackgroundProcessTools.kt:222`, merged at `UserlandRuntime.kt:175`/`189`) and `GlibcGuest.ENVIRONMENT + LanguageOperations.environment()` both carry `UV_THREADPOOL_SIZE=1` (reuse how the test near line 163 builds `root`).
- `userland/src/checks/kotlin/dev/lusalhi/lumynoid/userland/UserlandChecks.kt` -- device checks. Pattern to copy: `languagePackagesStayInTheirWorkspaceOrAreSharedUntilRemoved` (line ~999: `withFixture(glibc = true)`, `fixture.install(runner)`, plan+install `npm` through `shell_package_plan`/`shell_package_install`, `approved(...)` helper, `Call("shell_exec", …)` via `buildJsonObject`). Files go into the guest via `Files.write(fixture.workspace.resolve(name), bytes)` (not `Files.writeString`, missing on the device's API level) and are at `/workspace/<name>`. `shell_exec`'s timeout argument is `timeoutSeconds` (max 900). Each check returns an Indonesian summary built with `appendLine`, like its neighbours.
- `userland/src/androidTest/kotlin/dev/lusalhi/lumynoid/userland/UserlandInstrumentedTest.kt:51-62` -- register each new check with `@Test fun x() = runCheck { it.x() }`.

## Tasks & Acceptance

**Execution:**
- [ ] `userland/src/main/kotlin/dev/lusalhi/lumynoid/userland/PackagePlans.kt` -- add `UV_THREADPOOL_SIZE=1` to `GlibcGuest.ENVIRONMENT` and say why in the KDoc -- one place covers package tools, shell commands and background processes.
- [ ] `userland/src/main/kotlin/dev/lusalhi/lumynoid/userland/LanguageOperations.kt` -- one clause in `environment()`'s KDoc -- the npm calls are the main beneficiary.
- [ ] `userland/src/test/kotlin/dev/lusalhi/lumynoid/userland/ShellExecTest.kt` -- the merged-environment test from the Code Map -- guards against a later map dropping or overriding it.
- [ ] `userland/src/checks/kotlin/dev/lusalhi/lumynoid/userland/UserlandChecks.kt` -- check `nodeRunsWithOneLibuvWorker`: install `npm` (brings Node) through the package tools; `shell_exec` prints the variable (`1`); an override prints `4`; then the 960-move race script (Design Notes) run 3 times through plain `shell_exec`, asserting 0 failures each time, and once with `UV_THREADPOOL_SIZE=4` reported but not asserted.
- [ ] same file -- check `npmInstallTimeWithOneLibuvWorker`: after installing `npm`, in the workspace run `npm install --no-audit --no-fund express@4.21.2` with a fresh `--cache` per run, 2 runs with the default environment and 2 with `UV_THREADPOOL_SIZE=4`, each timed in the guest (`date +%s%N` before and after); assert the default runs succeed; report all four times and exit codes in the summary; never assert on the `=4` runs or on time.
- [ ] `userland/src/androidTest/kotlin/dev/lusalhi/lumynoid/userland/UserlandInstrumentedTest.kt` -- register both checks.

**Acceptance Criteria:**
- Given the existing unit tests, when `./gradlew :userland:testDebugUnitTest` runs, then they and the new test pass.
- Given redroid arm64, when `nodeRunsWithOneLibuvWorker` runs, then it passes; given the same check against the baseline APK, then at least one race run reports failures (shown by the owner-facing summary, not required for completion).
- Given redroid arm64, when `npmInstallTimeWithOneLibuvWorker` runs, then it passes and its summary shows the four times, which go into Implementation Notes.

## Implementation Notes

Built 2026-12-11. `UV_THREADPOOL_SIZE=1` is in `GlibcGuest.ENVIRONMENT` only; KDoc on `GlibcGuest` and a clause in `LanguageOperations.environment()`. Unit test `everyGuestLaunchEnvironmentCarriesOneLibuvWorkerSetOnlyByTheBaseMap` passes with the rest of `:userland:testDebugUnitTest`.

Redroid arm64 (127.0.0.1:5555): `nodeRunsWithOneLibuvWorker` OK. Default prints `uv=1`, override prints `uv=4`, race 3 runs `{"ok":960}` each (0 failures). Comparison with `UV_THREADPOOL_SIZE=4`: `{"ok":911,"ENOENT:chmod":49}`. `languagePackagesStayInTheirWorkspaceOrAreSharedUntilRemoved` still OK.

`npmInstallTimeWithOneLibuvWorker` OK (express@4.21.2, fresh cache each run, in-guest time): default-1 exit 0, 3355 ms; four-1 exit 1, 2322 ms (most likely the race; its npm log was not read); default-2 exit 0, 3114 ms; four-2 exit 0, 3179 ms. One worker costs no measurable install time.

Review patches (pass 1): both checks registered in the handset check app (`ChecksActivity` `CASES`, strings `check_node_one_worker`, `check_npm_install_time`) so a phone run shows their summaries; `uv=1`/`uv=4` matched as exact lines; each default race run must report `ok == 960`. After the patches: unit tests, `:userland:assembleDebugAndroidTest :app:assembleDebug :userland-check:assembleDebug` and both new redroid checks pass.

## Plan Change Log

## Review Triage Log

**Pass 1 (quick lens, omp openai-codex/gpt-6.2-sol high):** 0 high, 1 medium, 2 low, 2 false.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | `UserlandInstrumentedTest` discards the checks' summaries; the handset check app (`tools/userland-check/.../ChecksActivity.kt` `CASES`) does not register the two new checks | medium | patch | Real: `runCheck` drops the returned text, and `CASES` is where a phone run shows findings beside each result; without it the owner cannot see the race counts or npm times from a real phone. Fix: add both checks to `CASES` with label strings. |
| 2 | Against the baseline APK the check stops at `uv=1` before any race run | false | reject | The AC says the baseline run is not required for completion; the `UV_THREADPOOL_SIZE=4` comparison inside the same check already shows the race (49 ENOENT in the build run). |
| 3 | `"uv=1" in output` also matches `uv=10`; `"uv=4"` matches `uv=40` | low | patch | Real, direct correction: compare the trimmed output line exactly. |
| 4 | A race run passes with fewer than 960 moves (`{"ok":1}` or `{}`) as long as no failure key is printed | low | patch | Real, direct correction: assert `ok == 960` for each default run as well as 0 failures. |
| 5 | A timeout in a report-only `=4` run aborts the check | false | reject | The `=4` race takes about a second against a 600 s limit and the `=4` npm install about 3 s against 900 s; a run that hits those limits means the guest is broken and failing the check is right. Making it report-only would add branches for a case not shown to happen. |

## Design Notes

Race script (from the probe that measured it; write it into the workspace and run `node /workspace/race.js <label>`):

```js
const fs = require('fs/promises');
(async () => {
  const base = '/tmp/race-' + process.argv[2]; const counts = {};
  await fs.rm(base, { recursive: true, force: true }); await fs.mkdir(base + '/tmp', { recursive: true });
  for (let i = 0; i < 960; i += 8) await Promise.all(Array.from({ length: 8 }, async (_, j) => {
    const n = i + j, src = base + '/tmp/s' + n, dir = base + '/c/' + (n % 16) + '/' + n;
    await fs.mkdir(dir, { recursive: true }); await fs.writeFile(src, 'x'.repeat(1000 + n));
    try { await fs.link(src, dir + '/f'); await Promise.all([fs.unlink(src), fs.chmod(dir + '/f', 0o444)]); counts.ok = (counts.ok || 0) + 1; }
    catch (e) { const k = e.code + ':' + e.syscall; counts[k] = (counts[k] || 0) + 1; }
  }));
  console.log(process.argv[2], JSON.stringify(counts));
})();
```

Why not fix link2symlink: PRoot resolves a symlink-following syscall to the data file's host name at entry (`canonicalize()`), so any count change that renames the data file races; a fix needs a count stored outside the name (bigger, riskier, deferred).

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest` -- expected: BUILD SUCCESSFUL
- `PATCHELF=<patchelf 0.18> ./gradlew :userland:assembleDebugAndroidTest :app:assembleDebug` -- expected: BUILD SUCCESSFUL
- `adb -s 127.0.0.1:5555 install -r -t userland/build/outputs/apk/androidTest/debug/userland-debug-androidTest.apk` then `adb -s 127.0.0.1:5555 shell am instrument -w -e class dev.lusalhi.lumynoid.userland.UserlandInstrumentedTest#<check> dev.lusalhi.lumynoid.userland.test/androidx.test.runner.AndroidJUnitRunner` for both new checks and for `languagePackagesStayInTheirWorkspaceOrAreSharedUntilRemoved` -- expected: `OK (1 test)` each

**Manual checks (if no CLI):**
- Owner, on the next phone APK: ask the chat to plan and install a few npm packages several times, then `npm install` something in a shell; no `ENOENT rename` error.
