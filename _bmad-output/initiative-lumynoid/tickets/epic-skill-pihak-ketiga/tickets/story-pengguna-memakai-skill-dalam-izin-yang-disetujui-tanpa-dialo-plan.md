---
title: 'Story 6.11 — Reuse approved skill permissions'
type: feature
ticket: 11
created: '2026-12-05'
status: done
baseline_revision: '8dca492f30920d85947339fadc09b197256167c4'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** CLI installs are local-only, every run prompts, and there is no reusable account session boundary.

**Approach:** Route local archives and direct public HTTPS archives through one install card. Reuse approved offline commands for the installed revision and reuse a separate, paired read-only grant while its session is active.

## Boundaries & Constraints

**Always:** Display source, version/digest and effective permissions; bind consent to the immutable snapshot. Install offline without lifecycle hooks. Auto-run only exact approved arguments, in the isolated worker, offline with no user-file input. Pair only app-registered skill revisions; show exact read operations and HTTPS destinations. Keep credentials in the app-owned lane, expire on monotonic deadline or process death, invalidate on revoke/replacement, and recheck before dispatch. Return only typed safe results, not raw service responses or errors.

**Never:** No install-triggered runtime grant beyond the displayed offline commands. No credentials, uploads, writes, general egress or finance under an offline or paired grant. Keep per-call public egress and 6.5's preview/execute gate. No vendor, funds, name search or release acceptance in this story.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| Installation rejected | Decline, changed snapshot, oversized archive, unsafe URL/redirect | No publication or hooks | No new permission |
| Offline scope mismatch | Unknown argv, new revision, file input or public flag | Old grant cannot launch this call | Existing exact-call gate or denial |
| Session mismatch | Other operation, destination, skill, revision, expired or revoked session | No authenticated dispatch | No fallback to public CLI |
| Wider action | Upload, delete, public internet or financial execute | No authorization from install/pairing | Existing separate policy or denial |

</frozen-after-approval>

## Code Map

- `core/.../{SkillCatalog,NpmSkillArchive,TaskRunner}.kt` parses bounded archives, issues an audited install card and rechecks the snapshot. `data/.../InstalledSkillStore.kt` atomically publishes verified revisions.
- `app/.../{MainActivity,ChatViewModel,Screens,ToolCards}.kt` owns settings and approval UI. `skill/SkillDocuments.kt` snapshots SAF input; `web/PublicWebTransport.kt` has vetted public routing and bounded GET, not an HTTPS-only download policy.
- `core/.../CliSkillRuntime.kt` owns exact-call classification/revalidation. `FinancialSkill.kt` reserves preview/execute. `app/.../skill/{AndroidCliSkillRuntime,SkillEgress}.kt` keeps the isolated worker separate from app-owned fixed operations.

## Tasks & Acceptance

**Execution:**
- [x] `core/.../{NpmSkillArchive,SkillCatalog,TaskRunner}.kt`, `data/.../InstalledSkillStore.kt` — parse bounded exact offline command declarations as proposals; bind effective permissions and source to approval and store. Legacy records gain no implicit permission.
- [x] `app/.../{MainActivity,ChatViewModel,Screens,ToolCards}.kt`, `app/.../skill/` — funnel SAF and credential-free, bounded HTTPS GET without redirects into the same proposal API for 6.9 reuse. Render the one install card; connect with one app-issued pairing card and expose revoke.
- [x] `core/.../{CliSkillRuntime,TaskRunner}.kt`, `app/.../LumynoidApp.kt`, `app/.../skill/` — gate exact offline calls, wire revision-bound read policies and a process-local session store; keep authenticated dispatch out of worker I/O. Reserve the account operation family and reject mismatches before secret access.
- [x] `SkillInstallationTest.kt`, `InstalledSkillStoreTest.kt`, `SkillRunTest.kt`, `SkillEgressTest.kt`, `SkillRuntimeUiTest.kt`, `app/src/skillCheck/` — exercise matrix cases and diagnostic-only dummy pairing through production paths. Verify the authorized read uses the stored marker; worker, logs and model requests never receive it on success or failure. Update `docs/context-extensions.md`.

**Acceptance Criteria:**
- Given the same supported non-wallet fixture in SAF and at a controlled public HTTPS URL, when each install is approved on Android, then one card displays source, revision and permissions and two authorized local runs need neither an account nor another card.
- Given one dummy pairing on Android, when two different tasks request the displayed reads, then both return safe results without another card. The synthetic finance fixture still requires matching preview and separate confirmation.

## Implementation Notes

- One audited install task serves both sources. The card retains the local filename or canonical HTTPS URL; long URLs use a bounded, scrollable field.
- Only the app holds paired session material. The handset diagnostic uses an isolated store, a synthetic account response, and its own clock to verify expiry without waiting 15 minutes. No vendor account is registered in production.

## Plan Change Log

## Review Triage Log

Quick pass: 0 high, 6 medium, 0 low, 1 false, 0 maybe-false.

| Finding | Verdict | Route | Evidence |
|---|---|---|---|
| Unpaired surrogate in approved argv | medium | patch | The char-level visibility check admits surrogate code units. The UTF-8 approval record can then disagree with the decoded archive, and the store excludes the record. |
| Legacy `lumynoid` metadata | medium | patch | Every archive is reparsed before legacy record handling. A field previously ignored can now make a previously supported package disappear. |
| Pairing proposal and card deadlines | medium | patch | The proposal times out at 15 minutes, but `publishApproval` gives the pending card 12 hours and `resolveWaiting` records approval before activation checks the shorter deadline. |
| Long URL requires scrolling to approval controls | false | reject | Neither the frozen intent nor acceptance criteria require a fixed footer. The URL remains inspectable and the real Approve control worked in the Redroid HTTPS test with a 1.9 KiB URL. |
| HTTPS publication not independently asserted | medium | patch | The two installs intentionally use identical bytes. A retained local grant could satisfy the following runs even if the HTTPS install did not publish its source or permissions. |
| Deferred HTTP dispatch check not exercised | medium | patch | The synthetic responder is an application interceptor. It does not exercise the final network-interceptor expiry check; credential transmission must be tested, not just the returned result. |
| Physical handset acceptance | medium | defer (environment only) | Only Redroid was attached. The diagnostic is ready, but an actual arm64 handset run remains part of this story and is not waived by the emulator result. |

All five code and test patches landed: lossless Unicode validation, legacy-safe permission parsing, a single audited pairing-card deadline, persisted HTTPS grant assertions, and a loopback check that an expired queued call sends no request bytes. A shorter source viewport and live accessibility actions stabilized the Android approval fixture.

## Design Notes

Package data can propose exact offline argv, never authenticated destinations or risk classes. App policies bind account operations to fixed routes and a typed result projection; raw credentials and transport bodies never become `ToolOutcome`. Same app-only installer from either source; no re-fetch on Approve.

## Verification

**Commands:**
- `./gradlew :core:test --tests '*Skill*Test' --tests '*TaskRunnerTest' :data:testDebugUnitTest --tests '*InstalledSkillStoreTest' :app:testDebugUnitTest --tests '*Skill*Test' --tests '*ToolCardsTest' --tests '*ActionLogTest'` — scoped regressions pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :app:assembleSkillCheck` — product, instrumentation and handset diagnostic build.

**Manual checks:** Run `SkillInstallationUiTest` and `SkillRuntimeUiTest` on arm64 Android. Run the 6.11 diagnostic with a public HTTPS fixture on a physical handset; record APK digest/device and results separately from emulator results.

**Observed:**
- Final scoped Gradle verification passed: 137 JVM tests across `SkillInstallationTest`, `SkillRunTest`, `TaskRunnerTest`, `InstalledSkillStoreTest`, `SkillEgressTest`, `ToolCardsTest`, and `ActionLogTest`. No failures or skips.
- Normal native regeneration was blocked by HTTP 404 for Termux `nodejs-lts_24.22.3_aarch64.deb`. The debug, test, and diagnostic APKs assembled using the unchanged runtime cache; its manifests and asset digests matched the pinned inputs, and all 12 runtime ELFs matched the existing debug APK. `zipalign` and `apksigner verify` passed for both runnable APKs.
- Redroid `redroid14_arm64`, Android 14/API 34: final `SkillInstallationUiTest` and `SkillRuntimeUiTest` passed **6/6**, including SAF and direct public HTTPS delivery of the same fixture, the persisted HTTPS grant, and two offline uses after each. Paired reads, failed-result redaction, public egress isolation, and the independent financial cards passed on this emulator.
- The diagnostic APK displayed **3/3** on Redroid using the actual public HTTPS fixture (SHA-256 `8616f5ef565579264a8967a73914b85c8d4c18fe2333e6d1a9ce55f65a357d71`). The app report confirms local and HTTPS installation, public worker isolation during pairing, and denial for another skill, changed operation/destination/revision, expiry, and revoke.
- Implementation-time debug APK SHA-256 `431b66fc1e9524308a78de76921f44d0be99bb34115a4964d72daa4c55ec827b`; diagnostic APK SHA-256 `94c32e1c799a867165048354c811a1d8bb906ea86fca2e28c280ef38ce2b50ea`.
- Physical handset acceptance: **3/3 PASS**, user-reported on ASUS `ASUS_AI2401_D`, Android 16/API 36, `arm64-v8a`, using the no-ADB R2 diagnostic. See the [R2 report and APK digest](../../../../plan-6-11-handset-install-replacement.md#verification) for evidence. The synthetic financial approval evidence remains from Android instrumentation; signed-release acceptance is separate in 6.8.
