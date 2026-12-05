---
title: 'Story 6.11 — Replace approved skill revisions on Android'
type: bugfix
ticket: ''
created: '2026-12-05'
status: done
baseline_revision: '50a2e7075ec9e518a331d1b0b3f7d9ae81b24c80'
route: oneshot
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The launcher-only APK reported 2/3 on ASUS `ASUS_AI2401_D`, Android 16/API 36, arm64. Installation and approval failed with `IllegalStateException: Check failed.`; isolation and per-run internet passed. The report does not identify the failed assertion. The catalog requires a hard link when replacing the first local install with the reviewed HTTPS proposal. Android 16 [explicitly denies file hard links for untrusted apps](https://android.googlesource.com/platform/system/sepolicy/+/refs/tags/android-16.0.0_r4/private/app_neverallows.te); this is a confirmed portability defect and a candidate cause of the handset failure.

**Approach:** Replace the hard-link rollback with a same-directory copy of the previous record, synced before publication. Keep the authorized atomic replacement and rollback; do not change the HTTPS, account, or worker gates. Give the APK report a revision label and identify failing assertions without dumping credential data.

- Given Android's hard-link restriction, when installing and replacing the exact consented npm revision, then the approved record and its permissions persist, and a failed publish leaves the old revision active.
- Given the no-ADB APK, when it runs the real checks from the launcher, then success still requires all three checks, and a failed install or permission check names its phase in the copied report.

</frozen-after-approval>

## Implementation Notes

Oneshot: update `data/.../InstalledSkillStore.kt` and the `app/src/skillCheck` report. Existing `InstalledSkillStoreTest` covers initial install, exact revision replacement, persisted provenance/permissions, and preservation after failed publication. Run it with link creation forbidden to reproduce the platform constraint without re-running the user's failed APK.

The store keeps a no-follow rollback copy and syncs regular backup files before publishing. Publication and restore still use atomic same-directory renames. The R2 report distinguishes HTTPS or revision replacement failures, pairing, and unexpected account or worker activity.

## Plan Change Log

## Review Triage Log

- Medium, patched: the report now checks for an unexpected card before waiting for a terminal event.
- Medium, patched: failure before an install result, or missing persisted revision, is reported with the install stage.
- Medium, patched: the diagnostic checks the published replacement's archive, source, and permissions independently of account denial.
- Medium, patched: a post-rename directory-sync failure now exercises restoration of the prior approved archive and permissions under the no-hard-link test.
- Medium, deferred (hardware): R2 needs a physical run on the ASUS handset; the Redroid result cannot close acceptance.

## Verification

- `:data:testDebugUnitTest --tests '*InstalledSkillStoreTest'` with a process-local Linux filter denying `linkat` — all persistence and rollback cases pass under the restriction.
- `:app:assembleSkillCheck`, `zipalign`, and `apksigner verify`; on Redroid arm64 launch without extras, run all checks, and confirm the exact local/HTTPS fixture, revision label and 3/3. Upload the resulting APK for physical re-test.

Final verification: `InstalledSkillStoreTest` passed 14 tests under a process-local `EACCES` policy for hard-link creation, including restoration after a failed directory sync following replacement. `assembleSkillCheck`, `zipalign -c -P 16 4`, and `apksigner verify` passed with the unchanged verified runtime cache. Redroid arm64/API 34 opened R2 from a normal launcher intent and showed **3/3 lulus**, including the local, real HTTPS, and replacement revision checks.

**Physical handset acceptance — PASS (user report).** The no-ADB R2 diagnostic passed **3/3** on ASUS `ASUS_AI2401_D`, Android 16/API 36, `arm64-v8a`, after the earlier build scored 2/3. The distributed R2 APK SHA-256 was `b2c3192d31ce6e3faead4e9cba338b978c0128959c2bfd2f73b331d7c7ff8f6b` (verified at delivery, not hashed on the handset). The report's SHA-256 `5afa78352fdbd3b568c023a7ae7aa6fd5af6c38cced425cffa8b10752924d033` identifies the synthetic npm archive, not the APK.

- **Installation and approval:** simulated Decline neither installed nor ran the skill; the same archive installed from local and HTTPS without `postinstall`. Approved offline commands and paired dummy-account reads were reused; failure output did not expose the token. Other skills, operations, destinations and revisions, plus expired or revoked sessions, were denied.
- **Isolation and teardown:** the selected copy stayed intact, protected synthetic files and direct loopback sockets were denied, and the broker refused sends after finish, failure, cancellation, and timeout with WSS open.
- **Per-run internet:** offline invocations before and after the public grant denied HTTPS/WSS. The approved run reached two public HTTPS hosts and WSS echo; loopback and authenticated operations were denied.

This is the diagnostic APK's physical acceptance for Story 6.11. It does not replace Story 6.8's signed-release acceptance.
