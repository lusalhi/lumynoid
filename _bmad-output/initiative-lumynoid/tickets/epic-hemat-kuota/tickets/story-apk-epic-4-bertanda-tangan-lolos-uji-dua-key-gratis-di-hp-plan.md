---
title: '4.7 — Prepare one Epic 3–6 release and accept quota on the owner handset'
type: chore
ticket: 7
created: '2026-11-25'
status: blocked
blocked_at: "2026-12-06"
blocked_reason: "Tagging awaits the integrated Epic 3–6 candidate on main and passing pre-tag upgrade, browsing, and skill checks. Signed handset acceptance follows the shared tag."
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

**Approach:** Cut one signed GitHub release from merged `main` for Epic 3–6. Install that APK over the previous signed release without clearing data. Record handset acceptance for 3.9, 4.7, 5.6, and 6.8 against the same APK digest. Debug builds and standalone APKs do not satisfy signed acceptance.

</frozen-after-approval>

## Implementation Notes

- Integrate the implementation through 3.8, 4.6, 5.5, and 6.7 in `main` before tagging. Changes to the app, runner, and Room migrations must pass the checks on the integrated candidate.
- Run the candidate checks before the tag, without waiting for signed acceptance in 3.9, 5.6, or 6.8. After publishing, 5.6 waits for the 4.7 result; 6.8 waits for the 4.7 and 5.6 results. Neither cuts another tag.

## Plan Change Log

- 2026-12-06 — The owner approved a single Epic 3–6 release. Keep all four acceptance records; replace the two-epic tag plan and its old Epic 3 implementation blocker.

## Review Triage Log

## Verification

### Release

1. Follow [`docs/release.md`](../../../../../docs/release.md): set the next version in `app/build.gradle.kts` with a `versionCode` greater than all existing tags and merge the integrated candidate to `main` through a PR.
2. Test that revision: rehearse upgrade from a `v0.4.1` test build using the same test signer, confirm existing chat and project data, and smoke-test scheduling and provider rotation. Run the real no-key browsing flow from 5.6 and verify the skill flows from 6.8. Stop on a candidate failure.
3. Tag the tested `main` revision once. Have the owner approve the existing GitHub `release` environment; do not move signing material outside that environment.
4. Download the published APK and `SHA256SUMS`. Verify the checksum and run `apksigner verify --print-certs` against the pinned fingerprint in `config/release-cert-sha256.txt`. Record the tag, full commit, APK SHA-256, signer fingerprint, handset, and Android version. Use that exact artifact in all four acceptance tickets; the signed upgrade from the public `v0.4.1` APK is checked on the handset.

### Owner handset

1. **Upgrade and model eligibility:** Given the previous signed app and two working free keys, install the shared APK in place. In a disposable project, make a catalog model known not to support tools active and order the tool-capable provider next. Ask for a read-only file lookup against a prepared file with a unique marker. Expect a provider switch with the reason **model does not support tools** and a reply based on the tool result from the backup.
2. **Quota rotation and visibility:** Given those two keys, select a tool-capable primary model and exhaust or cap the primary key so the provider reports quota exhaustion. Keep the other key usable and resubmit the lookup in project chat. Expect a completed reply, a visible switch with the quota reason, and provider settings showing the failed primary and remaining quota when reported. Enter keys on the handset only; do not include credentials in notes or screenshots.
3. **Long project chat:** Given a model with a known context limit and enough completed history to exceed the effective window, ask a new question that needs a recent marker and a distinctive project instruction. Expect a reply using both, without a context-limit error, and verify an older action-log result still opens in full. A shorter conversation that does not exercise the budget is not evidence of pruning.
4. Record observed results per case here, including failures or unobserved cases, and link the matching 3.9, 5.6, and 6.8 results as they are recorded. Do not mark 4.7 `done` before the owner's signed-device quota acceptance; the combined release is accepted only when all four tickets pass.

### Evidence recorded at kickoff

- `python3 .github/scripts/check_release.py --self-test` passed (19 cases). Tag verification, signing, publication and handset checks have not run.
