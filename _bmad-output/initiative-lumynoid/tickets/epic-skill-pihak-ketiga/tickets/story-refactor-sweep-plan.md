---
title: 'Story 6.7 — Refactor skill action plumbing'
type: refactor
ticket: 7
created: '2026-12-06'
status: built
baseline_revision: '7d4f491dbd3dba8a091c5bcfac6ad3feddc7bed4'
route: oneshot
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: []
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Search, install, and pairing each rebuild the same audit-only task request. Install and pairing also build a revision map and then copy it to add their distinct approval fields. Both local document consumers always request the display name, so the reader's flag has no other mode in use.

**Approach:** Consolidate app-origin skill admission and the common approval fields in `TaskRunner.kt`. Build each approval's revision and scope fields in one pass, retaining the same keys, values and order. Remove the unused name switch from `SkillDocuments.kt` and update both callers in `ChatViewModel.kt`. No change to which actions require consent, what a grant permits, what gets logged or pinned, how stale work is cancelled, or where skill code runs. Signed release acceptance stays in 6.8.

</frozen-after-approval>

## Implementation Notes

One-shot: three Kotlin files; private runner helpers and one internal SAF reader signature. The signature change is limited to the local package and selected-input callers. This touches approval descriptions, so verify the installed revision, exact scope, and result correlation with existing coverage. Reviews for 6.1–6.5, 6.9, and 6.11 have no unresolved cleanup items; the deferred 6.11 device evidence was closed by the R2 report.

The runner uses one app-action request helper and one approval map builder. Install and pairing still append their own scope field after the same revision fields. The SAF reader still queries the display name after the bounded read, including the existing null-name handling in both callers.

## Plan Change Log

## Review Triage Log

Inline quick review: no findings. The three admissions keep `Origin.User`, the empty model input, and a zero model-call limit; action-specific checks still run before admission. Approval key, field order and serialization, commit/expiry handling, and both document size limits are unchanged. No independent review lens was run.

## Verification

**Commands:**
- `./gradlew :core:test --tests '*SkillInstallationTest' --tests '*ContextAssemblerTest' --tests '*SkillRunTest' --tests '*TaskRunnerTest' :data:testDebugUnitTest --tests '*InstalledSkillStoreTest' :app:testDebugUnitTest --tests '*SkillEgressTest' --tests '*ToolCardsTest' --tests '*ActionLogTest' :app:assembleDebug :app:assembleDebugAndroidTest` — scoped install, immutable context, approval, audit, and lifecycle regressions pass; both debug APKs build.
- `./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=dev.lusalhi.lumynoid.app.SkillInstallationUiTest,dev.lusalhi.lumynoid.app.SkillDiscoveryUiTest,dev.lusalhi.lumynoid.app.SkillRuntimeUiTest` — on disposable arm64 Android, exercise source selection, the install and action cards, and actual worker teardown. If the unchanged pinned runtime must be reused, verify its native bytes and assets against the pinned inputs when packaging.

**Observed:**
- Scoped JVM tests: **156 passed**, 0 failed or skipped (108 core, 14 data, 34 app). `:app:assembleDebug` and `:app:assembleDebugAndroidTest` completed.
- Redroid arm64/API 34: `:app:connectedDebugAndroidTest` passed 6 of 7 scenarios. `SkillRuntimeUiTest#localPackageInstallsOnlyAfterAppCardApproval` asserted the displayed revision fields but timed out finding an actionable **Approve** node. The same case passed in a fresh `adb shell am instrument` run against the same debug and test APKs. All seven scenarios passed across the two runs, including isolation and worker teardown; no skips.
- Built offline using the unchanged pinned native runtime. All 12 packaged runtime ELFs, bootstrap, npm tree and notices verified; `zipalign -c -P 16 4` and `apksigner verify` passed. Debug APK SHA-256: `905dabaea4af5217aa47ed9bf5ba53b440e322bff8f2ffeeffdb28a43ea14dc8`.
