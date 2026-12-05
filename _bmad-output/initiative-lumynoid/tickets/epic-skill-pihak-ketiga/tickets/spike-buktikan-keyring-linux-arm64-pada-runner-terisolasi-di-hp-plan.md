---
title: 'Spike 6.10 — Isolated Linux ARM64 keyring on Android'
type: feature
ticket: 10
created: '2026-12-04'
status: in-progress
baseline_revision: '065d3fcc6c9baa78fe7c97b17104ad2f93eb725e'
route: full
route_source: auto
risk: high
review: ''
review_source: ''
lenses_ran: []
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Existing phone evidence covers isolated Android-native execution and regular file descriptors, not Linux Node or the credential backend required by the reference package.

**Approach:** Build one offline diagnostic APK with a fixed PRoot candidate, pinned Alpine/musl ARM64 Node and the published `@napi-rs/keyring` 1.2.0 native addon. On the handset, a writer and reader with distinct isolated UIDs test only unique synthetic entries.

## Boundaries & Constraints

**Always:** Use immutable APK inputs, stock Android, no root, bounded execution, and distinguish UID, PRoot/Node startup, addon load, and backend access in the report. Keep the writer alive while checking the reader. Record binary provenance and stage outcomes without printing markers.

**Never:** No change to app/production guard or runner, no app-UID fallback, network permission, wallet CLI, real credentials, or vendor endpoint. A failure to load or use the reader backend is not evidence of session isolation. Only a stock physical ARM64 phone can supply the ticket's final result.

## I/O & Edge-Case Matrix

| Input or outcome | Expected evidence |
|---|---|
| Shared/unverified UID, launch denied, incompatible ELF, or addon load error | Report the first failed stage; later stages remain unobserved |
| Writer stores and retrieves its marker; reader reports unavailable backend | Backend compatibility or isolation is not proven |
| Both participants' own-entry controls pass; reader receives no writer value while writer rechecks successfully | Record the cross-read result and delete synthetic entries; do not infer why the getter returned no value |
| Reader obtains any writer value, or deadline hits | Unsafe result or incomplete run respectively; no GO, close and stop probe processes |

</frozen-after-approval>

## Code Map

- `tools/userland-spike/package.sh` and `tools/userland/build-native.sh` — reuse standalone debug signing and pinned Android PRoot/loader artifacts; don't rebuild the app.
- `userland/src/main/assets/lumynoid-userland.properties` and `tools/userland/alpine-inputs.lock` — existing pinned Alpine Node 22.23.5 input with `/lib/ld-musl-aarch64.so.1`, not Android Node.
- `userland/src/main/kotlin/dev/lusalhi/lumynoid/userland/skill/IsolatedSkillWorker.kt` — reuse the `bindIsolatedService` instance pattern only. Production `tools/skill-runtime/guard.c` stays intact.

## Tasks & Acceptance

**Execution:**
- [x] `tools/userland-spike/keyring/{package.sh,stage_elf.py}` — verify rootfs and addon integrity before extraction, stage the exact ARM64 ELF closure through read-only APK libraries, build/sign one debug APK, and write artifact hashes. Run musl with the packaged loader and fixed library paths; do not grant a directory from the app.
- [x] `tools/userland-spike/keyring/{AndroidManifest.xml,ProbeActivity.java}` — add the offline, unexported isolated service and a one-button report. Bind two named instances, verify the three UIDs differ, supervise only the fixed probe command with deadlines, and keep writer alive through the reader check; no fallback path.
- [x] `tools/userland-spike/keyring/probe.cjs` — emit distinct stage results for Linux Node, the real native addon, and each dummy-entry operation; check writer again after the public read and delete test entries. Record no secret values.

**Acceptance Criteria:**
- Given the APK on stock ARM64 Android, when the user runs the probe, then it shows the observed UID and first failing or completed stage; a startup or backend failure cannot appear as a successful isolation check.
- Given two working isolated participants, when the reader queries the live synthetic writer entry, then the report distinguishes exposed from not returned, verifies both own-entry controls and writer liveness, and reports cleanup or incomplete cleanup.
- Given a stalled participant, when the deadline expires, then the result is incomplete and the failing run is stopped rather than authorized or retried under a different UID.

## Implementation Notes

- The standalone diagnostic is isolated from production code. DT_NEEDED aliases on staged Linux dependencies accommodate Android native-library filenames; the pinned keyring binary itself was unchanged. Both source and staged hashes are in the APK provenance sidecar.
- The [debug APK](../../../../../build/diagnostics/isolated-linux-keyring/lumynoid-6.10-keyring-spike.apk) has SHA-256 `31d1b67df4fc6becb1a5817b7293778fd965217fbb7e2189d90a1627239045e3`. It declares no permissions and runs only the packaged offline fixture.

## Plan Change Log

## Review Triage Log

## Design Notes

- [Linux addon metadata](https://registry.npmjs.org/@napi-rs%2fkeyring-linux-arm64-musl/1.2.0) pins the published musl binary. Its [native entry source](https://github.com/Brooooooklyn/keyring-node/blob/41d63d3dedbae5f54c99eb26f5fbee47944b92e8/src/entry.rs) collapses read errors into absence. Own-entry controls and a live writer are mandatory; never report a particular OS denial from the getter alone.
- The APK exercises a read-only diagnostic Linux ELF closure, not a writable project rootfs or production credential route. A PRoot/Android policy restriction is a finding, not something to work around by weakening the boundary.

## Verification

- Syntax-check the scripts, run the standalone package build with the existing pinned native/runtime inputs, then verify APK signature, alignment, ABI and no Internet permission. Test rejection of a wrong input digest.
- Exercise the report on a dedicated local Android emulator if available; log only what it proves. Physical-device acceptance: run on the target stock handset and record OS, APK SHA-256, the three UIDs and each stage outcome here; no production traffic or credentials.

**Observed so far:**

- Shell and Python syntax checks, the three host protocol tests, both corrupt-input digest rejections, and standalone APK packaging passed. `apksigner verify`, `zipalign -c -P 16 4`, APK checksum, no-permission manifest, and all 23 ELF ARM64 headers passed.
- Linux host loader smoke ran Node `v22.23.5` (`linux/arm64`) and loaded the packaged addon. It did not call credential operations or test Android isolation.
- Redroid API 34 (`SELinux: Disabled`) rejected installation with `Requested internal only, but not enough space`; usable `/data` was 487587840 bytes against its 524288000-byte low-space threshold. The APK did not launch. This is not a runtime or keyring outcome.

**Android handset result (user-reported):**

- Android 16 / SDK 36. App UID `10387`, writer UID `99845`, reader UID `99846`; all three differ. The reader service bound but did not start its child process.
- Writer reached `NODE_OK` and `ADDON_OK`, then `FAIL WRITER_BACKEND`, exit `1`. Neither cleanup was confirmed. Sanitized stderr mentioned PRoot and a permission error; that does not identify the failing operation or the OS cause.
- NO-GO for this candidate: PRoot ran the pinned Linux ARM64 Node and loaded the native addon in the isolated writer, but successful synthetic storage and cross-runner isolation were not demonstrated. `WRITER_BACKEND` combines entry creation, write, and readback; distinguish those stages before choosing a fix. Timeout cleanup was not exercised. Keep 6.10 in progress and 6.6 blocked.

**Probe v2 (handset result pending):**

- The [v2 debug APK](../../../../../build/diagnostics/isolated-linux-keyring/lumynoid-6.10-keyring-spike-v2.apk) has version code `2`, version `0.2`, and SHA-256 `928020241a76978449292c4428e5209df90fa761fc9e4ff951219e79567a64d7`. The APK signature matches v1; staged ELF identities, the offline manifest, and the runner boundary are unchanged.
- The writer and reader now distinguish `ENTRY` (including backend selection), `WRITE`, and `READBACK`. The Android decoder accepts all six fixed failure signals and rejects arbitrary appended text. The first failure remains visible even if cleanup also fails.
- `node --test` passed all 10 tests, including six backend failure cases across both roles. Shell syntax, both corrupt-input rejections, APK packaging, SHA-256, `apksigner verify`, ZIP alignment, version and permission checks, and the downloaded APK's SHA-256 passed.

**Probe v2 handset result (user-reported):**

- Android 16 / SDK 36. App UID `10387`, writer UID `99851`, reader UID `99852`. The isolated writer reached `NODE_OK` and `ADDON_OK`, then `FAIL WRITER_ENTRY`, exit `1`.
- The native `Entry` constructor failed before the fixture attempted a write or readback. The reader did not start and cleanup was not confirmed. The filtered PRoot permission hint does not identify the native error or which Linux backend was selected.
- NO-GO for this credential backend on the tested candidate; no cross-runner result. This does not negate the observed isolated Linux Node startup and native addon load. 6.10 stays in progress and 6.6 stays blocked.

**File-only candidate v3 (owner requested; handset result pending):**

- Static inspection of the [pinned npm package](https://registry.npmjs.org/@binance%2fagentic-wallet/1.13.0) found a built-in encrypted-file fallback. This APK does not run `baw` or implement its session store. It tests only whether each isolated process can use a real named file under its ordinary temporary root and whether the other process can open the live writer's dummy file. No keyring binary, inherited file descriptors, app directories, or network permission are included.
- The [file-only APK](../../../../../build/diagnostics/isolated-linux-keyring/lumynoid-6.10-file-spike-v3.apk), version code `3` / `0.3`, has SHA-256 `fbcf1d85df11e0df2c7e0bf1e0d2b12459953858185ce528018a774f825983ad`. It uses the same debug signer and shared ELF identities as v2. The packager stages in temporary storage and compresses the diagnostic APK; Android still extracts its native files at install time.
- Verified: syntax, 10 existing keyring protocol tests, both Android event decoders, invalid input rejection, offline packaging without fetching an addon, APK signature/alignment/version/permissions, and download checksum. Host tests ran the packaged file script against real files with simulated runtime identification: absent temporary root, same-UID exposure, absent peer file, live writer recheck, and cleanup after completion or EOF.
- The host checks did not exercise Android directory access, genuine cross-UID denial, or persistence.

**File-only v3 handset result (user-reported):**

- Android 16 / SDK 36. App UID `10388`, writer UID `99869`, reader UID `99870`. The isolated writer reached `NODE_OK` and then `FAIL WRITER_DIR EACCES`, exit `1`.
- The writer was denied permission to create its test directory under the runner's default temporary root. The probe did not write a file or start the reader. The report does not identify which permission rule caused the denial.
- NO-GO for the default temporary directory on this candidate. This does not negate Linux Node startup or rule out other ways of providing a dedicated writable directory. File persistence, the built-in vendor fallback, and cross-runner access remain unverified. 6.10 stays in progress and 6.6 stays blocked.
