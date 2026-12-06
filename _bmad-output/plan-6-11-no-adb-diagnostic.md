---
title: 'Story 6.11 diagnostic — Run all checks without ADB'
type: feature
ticket: ''
created: '2026-12-05'
status: done
baseline_revision: '274f06d12267802ebc88eaa987c702a597b8d64f'
route: oneshot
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

**Problem:** The Story 6.11 verification APK marks HTTPS installation incomplete when opened normally on a phone; finishing all three checks requires injecting an archive URL with ADB.

**Approach:** On **Run Test**, request the device's own bundled synthetic archive from the verified public HTTPS byte-echo endpoint. Exercise the actual HTTPS download, exact digest match, installer, account controls, and isolated runtime. Leave production code and personal data untouched.

- Given the diagnostic was installed on a connected-to-internet arm64 Android phone and launched without extras, when the user presses **Run Test**, then the normal run can show **3/3 lulus** and the copied report confirms both local and real HTTPS installation. The user needs no computer, account, or manually hosted archive.

</frozen-after-approval>

## Implementation Notes

Oneshot: the change is limited to `app/src/skillCheck` and the handset instructions in `docs/context-extensions.md`. Reuse the already verified HTTPBingo `/base64/` response and existing `SkillDownloads` boundary; never send arbitrary user files to the service.

The diagnostic generates the fixture once per run, downloads its exact bytes through `SkillDownloads`, checks the digest, and executes both install paths. Removed the diagnostic intent extra and incomplete result; the separate instrumentation fixture export is unchanged.

## Plan Change Log

## Review Triage Log

- Medium, fixed: fetching before creating the diagnostic context suppressed local checks when the echo service was unavailable. The fixture is now fetched only after local installation, approval and offline runs have been exercised.
- Medium, deferred (hardware only): only Redroid was attached, so the launcher-only run has no physical handset result. This does not waive Story 6.11's handset acceptance requirement.

## Verification

- `./gradlew :app:assembleSkillCheck` — assemble the signed diagnostic APK. Use the verified unchanged runtime cache if the pinned upstream package remains unavailable.
- On Redroid arm64, install the diagnostic APK, launch it without an intent extra, press **Run Test**, and observe **3/3 lulus** plus the report line confirming both local and HTTPS installation. Check APK alignment and signature; deliver the APK for physical handset acceptance.

After the review fix, `assembleSkillCheck`, `zipalign -c -P 16 4`, and `apksigner verify` passed using the unchanged verified runtime cache. Redroid/API 34 arm64 opened the APK with a normal launcher intent (no extras) and showed **3/3 lulus** plus “Arsip lokal dan HTTPS yang sama diuji.” The initial APK SHA-256 was `ce7d173b96ebbe109a6803a7b021fe77bf35e12bf475339c46c349c6b2a7ded5`.

The initial APK reported **2/3** on the physical ASUS handset. The [R2 follow-up](plan-6-11-handset-install-replacement.md#verification) supersedes that build for handset acceptance and passed **3/3** without ADB.
