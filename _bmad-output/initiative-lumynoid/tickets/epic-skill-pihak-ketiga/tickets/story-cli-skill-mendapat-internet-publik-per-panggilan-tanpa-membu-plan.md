---
title: 'Story 6.4 — Per-run public egress for isolated CLI skills'
type: feature
ticket: 4
created: '2026-12-01'
status: built
baseline_revision: '62fb6d8ce93654ac80df33e99632550c5891241f'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The app accepts instruction-only skills; the v0.8 ASUS pass established a runtime candidate, not integrated CLI support.

**Approach:** Install user-selected local npm skills through the existing install card. Execute an installed entrypoint through `skill_run` on Android-linked Node in a fresh isolated UID. An app-owned broker gives one approved invocation public HTTPS and secure WebSocket access without a host allowlist.

## Boundaries & Constraints

**Always:** Bind approval to the exact task/call, installed revision, argv, profile, and user-selected input snapshot. Default offline; require confirmation for unknown commands. Fail closed if isolation cannot start; close the broker and worker on exit, cancel, timeout, failure, or app death. Only the package, disposable scratch, and selected read-only copies cross the UID boundary. Keep app secrets and private/project/skill storage out of the worker. Accept self-contained JS npm tarballs with `SKILL.md` and a declared Node entrypoint; install offline with scripts disabled. Package the pinned native runtime and notices reproducibly for arm64.

**Never:** No same-UID PRoot fallback, raw sockets, free shell, registry fetch, native addons, or executable files from writable storage. Never pass general egress into an authenticated operation: that separate app-owned lane is bound to its own operation and destinations. Test it with synthetic data only. No real wallet operations or vendor onboarding in 6.4.

## I/O & Edge-Case Matrix

| Case | Expected result |
|---|---|
| No grant, decline, expiry, or later call | No public DNS/request or live broker connection |
| Approved exact call | Multiple public hosts in one run; local/private/mixed DNS rejected before connect |
| Changed command, package, input, or authenticated scope | Old grant rejected; no launch or network under that grant |
| Finish, Cancel, timeout, or worker failure | In-flight traffic revoked and worker tree terminated; no new request succeeds |

</frozen-after-approval>

## Code Map

- `core/.../{SkillCatalog,TaskRunner,Tool,Ports}.kt` — app-only install admission, event audit, retained prompt/registry, monotonic approval expiry; reuse these gates, not model text.
- `data/.../InstalledSkillStore.kt` — publish the full approved revision atomically. Preserve existing instruction-only records and pins.
- `app/.../{LumynoidApp,ChatViewModel,MainActivity,Screens,ToolCards}.kt` — graph, chat actions, app-rendered approval, and Log. `app/.../web/PublicWebTransport.kt` provides DNS/public-address policy; keep browsing behavior.
- `userland/build.gradle.kts`, `tools/userland/supervisor.c` — build and teardown precedents. The v0.8 diagnostic's Android Node/descriptor handoff, guarded launcher, and offline npm supply the candidate; never use ignored probe outputs as build inputs.

## Tasks & Acceptance

**Execution:**
- [x] `core/.../{SkillCatalog,NpmSkillArchive,CliSkillRuntime,TaskRunner}.kt` — type package/input identities and per-invocation grants; expose `skill_run` for only compatible approved revisions; revalidate the exact revision after consent.
- [x] `data/.../InstalledSkillStore.kt`, `app/.../{ChatViewModel,MainActivity,Screens,ToolCards}.kt`, `res/values/strings.xml` — use the system picker for immutable local tarballs and selected input; show revision, command, input, and egress in the approval card; publish only after offline npm succeeds.
- [x] `userland/.../skill/`, `tools/skill-runtime/`, Gradle packaging, and `tools/userland/verify-apk.py` — ship pinned aligned native artifacts/notices and a nonexported Android-isolated worker; seal raw sockets and subprocess routes; reap on terminal paths.
- [x] `app/.../skill/` and `LumynoidApp.kt` — broker bounded public HTTPS/WSS with checked destinations and no redirects/proxy; separate app-owned authenticated operations.
- [x] `SkillRunTest`, `SkillEgressTest`, `SkillRuntimeUiTest`, and `docs/context-extensions.md` — cover approval, transport, Android isolation and cleanup using synthetic fixtures.

**Acceptance Criteria:**
- Given an installed fixture, when the app approves one displayed run, then the fixture reaches two public HTTPS origins and a WSS endpoint while private/local routes and direct sockets remain blocked.
- Given selected and protected synthetic files, when the approved fixture runs, then it reads only the selected copy and cannot change it, the workspace, or any private/credential control.
- Given a tarball with an install hook, when the app approves installation, then npm installs offline without running that hook; no model call can install or reuse the grant.
- Given each denied or terminal case above, when a fixture asks again or holds an active socket, then the logged decision, socket outcome, and worker teardown reflect the actual boundary.

## Implementation Notes

- Android installation keeps the pinned skill ELFs byte-for-byte so stripping cannot invalidate 16 KiB load offsets. The npm gzip payload uses a `.bin` asset to prevent AAPT from rewriting it.
- The isolated launcher reserves a dedicated reply descriptor rather than Node's nonblocking stdin. The bootstrap reads the selected descriptor before installing the virtual npm filesystem, then closes it. No same-UID fallback or real wallet operations.

## Plan Change Log

## Review Triage Log

- High, fixed — checked DNS answers and connection destinations against device interface addresses; a globally scoped IP on this device is not a public destination.
- High, fixed — recheck the monotonic approval deadline after loading the revision and immediately before dispatching the isolated launch. Added regression cases for expiry at both points.
- Medium, fixed — picker reads cannot restore removed inputs or overwrite a newer selection. Each selection is scoped to its composer and picker request.
- Medium, fixed — WSS tries subsequent validated addresses within one connect budget and closes each failed socket.
- Authenticated runtime scope — a normal model `skill_run` intentionally cannot select an authenticated profile. The separate broker lane binds app-owned named operations to fixed endpoints and headers, covered with synthetic data. No real credential integration in this story.
- High, fixed — device flow now invokes `skill_run` from an app-issued card, verifies the selected copy and real HTTPS/WSS output, and pairs the approval and result in the audit.
- High, fixed — APK verification compares every runtime ELF against the generated native build before release; an ELF with valid headers and changed bytes was rejected.
- High, fixed — Binder launch uses a one-way request and terminal callback. App cancellation no longer waits for synchronous startup; closing the gate and unbinding stop the unique isolated runtime.
- High, fixed in Redroid fixture — protected-file denial now exercises Node's actual kernel-backed read, not the package virtual filesystem. Physical-device diagnostic evidence is recorded below.
- High, fixed in Redroid fixture — normal finish, failure, cancel and timeout exercise an open WSS, revocation and PID cleanup.

## Verification

- Focused JVM verification passed: `TaskRunnerTest` (60), `SkillRunTest` (7), `SkillInstallationTest` (12), `InstalledSkillStoreTest` (11), `SkillEgressTest` (8), and `ToolCardsTest` (5). `:app:assembleDebug` and `:app:assembleDebugAndroidTest` passed.
- `verify-apk.py --skill-jni-dir userland/build/userland/skill-runtime/jni/arm64-v8a`, `zipalign -c -P 16 4`, and `apksigner verify` passed. Debug APK SHA-256: `b33c5655b889a5d7a644087061d6bc17ad745bea923e875f98fbb2368ed71093`. Instrumentation APK SHA-256: `03808ab99f0069635cf2406d8441c37c0e81fe1ba4e51d08d1ee33036a1517eb`.
- Redroid arm64/API 34: `adb shell am instrument -w -r -e class dev.lusalhi.lumynoid.app.SkillRuntimeUiTest dev.lusalhi.lumynoid.debug.test/androidx.test.runner.AndroidJUnitRunner` — 3 passed: app cards and real runtime, offline npm without scripts, kernel-backed isolation, cleanup with a live WSS, and two public HTTPS origins plus WSS for the approved invocation only. Used a disposable tmpfs-backed Redroid because the existing device's internal partition was full.
- Physical handset, 2026-12-03: user-reported **3/3 PASS** on ASUS `ASUS_AI2401_D`, Android 16/API 36, `arm64-v8a`, from the one-tap diagnostic. The distributed diagnostic APK SHA-256 was `15d30ab3acf4b76ce5b4bcf36cd5e48285573c1d88ced84ee7eb4d1d232b3729`; the handset report identifies the synthetic npm archive with digest prefix `c9479b4ce1fa`, not the APK digest.
  - Install and approval: the real runner handled simulated Decline/Approve decisions. Decline did not install or run the skill; offline installation skipped `postinstall`; the approved call returned one matching result for the selected synthetic input, two HTTPS hosts, and WSS.
  - Isolation and teardown: selected bytes stayed intact, protected synthetic files and direct loopback sockets were denied, and the broker refused further sends after finish, failure, cancellation, or timeout with WSS open.
  - Per-invocation egress: initial and fresh offline invocations denied HTTPS/WSS; public approval reached two HTTPS hosts and a WSS echo. Loopback and authenticated operations were denied.
  - Scope: one-tap diagnostic, not the product approval UI on ASUS or a signed release APK. It does not independently observe the worker PID on handset. The three Android instrumentation tests across the product UI and process checks passed on Redroid.
