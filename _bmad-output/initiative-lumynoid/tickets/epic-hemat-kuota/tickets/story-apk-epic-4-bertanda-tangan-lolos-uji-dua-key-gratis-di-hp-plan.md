---
title: '4.7 — Accept the signed Epic 3 + 4 APK on the owner handset'
type: chore
ticket: 7
created: '2026-11-25'
status: blocked
blocked_at: release preparation
blocked_reason: '4.7 must ship on the same signed APK as 3.9. Epic 3 has not started; its 3.8 release prerequisite is still planned. Resume when the Epic 3 changes through 3.8 are on main.'
baseline_revision: ''
route: oneshot
route_source: auto
risk: medium
review: ''
review_source: ''
lenses_ran: []
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Epic 4 passed JVM and debug checks, but provider rotation and context fitting have not been accepted on the owner's Samsung `SM-S731B` using a signed release and two free keys.

**Approach:** Cut one signed GitHub release from merged `main` for both 3.9 and 4.7. Install that APK over the previous signed release without clearing data. Use the same APK digest for both handset acceptances. No debug or standalone Epic 4 APK can satisfy this story.

</frozen-after-approval>

## Implementation Notes

- Readiness checked at `3fc401ba33c3902e4ed2ce05a7f2e06d36bba72f`. Story 4.6 is built; 3.1 and 3.8 are still planned. The latest published release tag observed was `v0.4.1`. No handset was listed by `adb devices -l`.
- Do not bump a version, tag, request signing approval, or accept on a substitute build while blocked. Once Epic 3 through 3.8 is on `main`, reopen this plan as `in-progress`, fetch current tags, and establish the release baseline and version then.

## Plan Change Log

## Review Triage Log

## Verification

### Release

1. Follow [`docs/release.md`](../../../../../docs/release.md): update `app/build.gradle.kts` with the next release version and a `versionCode` greater than all existing tags. Merge through a PR and tag the merged `main` revision once for 3.9 and 4.7. Have the owner approve the existing GitHub `release` environment; do not move signing material outside that environment.
2. Download the published APK and `SHA256SUMS`. Verify the checksum and run `apksigner verify --print-certs` against the pinned fingerprint in `config/release-cert-sha256.txt`. Record the tag, full commit, APK SHA-256, signer fingerprint, handset and Android version; use that same artifact for the scheduling acceptance in 3.9.

### Owner handset

1. **Upgrade and model eligibility:** Given the previous signed app and two working free keys, install the shared APK in place. In a disposable project, make a catalog model known not to support tools active and order the tool-capable provider next. Ask for a read-only file lookup against a prepared file with a unique marker. Expect a provider switch with the reason **model does not support tools** and a reply based on the tool result from the backup.
2. **Quota rotation and visibility:** Given those two keys, select a tool-capable primary model and exhaust or cap the primary key so the provider reports quota exhaustion. Keep the other key usable and resubmit the lookup in project chat. Expect a completed reply, a visible switch with the quota reason, and provider settings showing the failed primary and remaining quota when reported. Enter keys on the handset only; do not include credentials in notes or screenshots.
3. **Long project chat:** Given a model with a known context limit and enough completed history to exceed the effective window, ask a new question that needs a recent marker and a distinctive project instruction. Expect a reply using both, without a context-limit error, and verify an older action-log result still opens in full. A shorter conversation that does not exercise the budget is not evidence of pruning.
4. Record observed results per case here, including failures or unobserved cases, and link the matching 3.9 result. Do not mark `done` before the owner's signed-device acceptance.

### Evidence recorded at kickoff

- `python3 .github/scripts/check_release.py --self-test` passed (19 cases). Tag verification, signing, publication and handset checks have not run.
