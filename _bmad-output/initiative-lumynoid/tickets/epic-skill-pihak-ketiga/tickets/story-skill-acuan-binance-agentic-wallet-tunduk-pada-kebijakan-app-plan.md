---
title: 'Story 6.6 — Keep the reference wallet skill inside app policy'
type: feature
ticket: 6
created: '2026-12-03'
status: draft
baseline_revision: '065d3fcc6c9baa78fe7c97b17104ad2f93eb725e'
route: full
route_source: auto
risk: high
review: ''
review_source: ''
lenses_ran: []
review_loop_iteration: 0
context: []
blocked_at: "2026-12-05"
blocked_reason: "A supported installation and scoped vendor access path with private sessions has not yet been demonstrated on Android."
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** 6.5 proves a trusted fixture, not installation or restricted access for the reference Binance Agentic Wallet skill.

**Approach:** Install the exact approved vendor artifact and instructions once per revision; offline installation is not required. At pairing, present and record approval for the permitted read-only operations and vendor destinations for that session. Allow those operations on the authenticated path without another prompt while the session remains valid. Keep the public worker and 6.5 fixture execution separate.

## Boundaries & Constraints

**Always:** Pin archive and instruction identities. Keep session material private to the authenticated path and scope that path to named operations and vendor destinations. A financial action still needs an exact task-local preview and separate approval. Demonstrate session isolation on target Android; no specific runtime or keyring is required.

**Never:** No dependency or native-code exception in the generic offline importer, no vendor credentials in worker inputs, and no public grant as an authorization for a vendor operation. Do not run financial acceptance against a live wallet. Actual vendor pairing and read-only device acceptance are separate checks for an eligible adult tester.

## I/O & Edge-Case Matrix

| Input or state | Expected behavior |
|---|---|
| Unsupported archive, changed instruction digest, unknown operation, or public grant | No trusted registration or authenticated request |
| Valid paired session and permitted read-only operation | Allowed vendor call without another approval dialog |
| Expired or revoked session | No authenticated call until the user pairs again |
| Another skill or the public worker tries to read a synthetic session marker | It cannot obtain the marker; the authenticated path can still read it |
| Missing, changed, expired, or declined preview/approval | No fixture execute |
| Matching preview and separate approval | Exactly one fixture execute with the approved action |
| Vendor response or failure with session data | Typed safe result; no session data in log, model input, or another skill |

</frozen-after-approval>

## Code Map

- `core/src/main/kotlin/dev/lusalhi/lumynoid/core/NpmSkillArchive.kt` and `data/src/main/kotlin/dev/lusalhi/lumynoid/data/InstalledSkillStore.kt` — keep owner-approved install and immutable archive/document identity checks.
- `core/src/main/kotlin/dev/lusalhi/lumynoid/core/CliSkillRuntime.kt` and `FinancialSkill.kt` — preserve app-owned selection, revision binding, and task-local approval. No fallback from a trusted command to the generic worker.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/LumynoidApp.kt` and `skill/{AndroidCliSkillRuntime,SkillEgress}.kt` — production has no vendor policy; use scoped app-owned transport, not the worker's public broker.
- `data/src/main/kotlin/dev/lusalhi/lumynoid/data/KeystoreSecretStore.kt` — reference for app-private storage, not a prescribed session backend. Do not share provider secret handles with the skill or its worker.
- `core/src/main/kotlin/dev/lusalhi/lumynoid/core/ContextAssembler.kt` — tool results enter model input after being recorded. Project allowlisted typed fields into `ToolOutcome`; never pass through a raw vendor response or exception.

## Tasks & Acceptance

**Execution (blocked until supported vendor inputs exist):**
- [ ] `InstalledSkillStore.kt` — verify the supported vendor artifact and instructions through an app-approved installation path. Keep general offline archive admission in `NpmSkillArchive.kt` unchanged.
- [ ] `LumynoidApp.kt`, `AndroidCliSkillRuntime.kt`, `SkillEgress.kt` — bind the supported vendor path to the installed revision, permit scoped read-only use under a valid paired session, keep session material private, and project only allowed results.
- [ ] `InstalledSkillStoreTest.kt`, `SkillRunTest.kt`, `SkillRuntimeUiTest.kt` — cover exact identity, repeated permitted reads without another prompt, invalid sessions, and zero or one fixture execute. Test that the activity log, next model request, and another skill cannot obtain a synthetic session marker.

**Acceptance Criteria:**
- Given supported artifacts, one install approval installs exactly the approved revision on the target handset. After one pairing, the tester can perform two permitted read-only operations with no additional approval while the session remains valid. Expiry or revocation stops authenticated use until a new pairing.
- Given synthetic session material on the target handset, the authorized path can store and retrieve its own marker, while another skill cannot read it. The marker does not reach the activity log or the next model request.
- Given a financial-action fixture, only a matching preview and separate approval permit one execution of the exact action. A missing, changed, expired, or declined approval produces no execution.

## Implementation Notes

## Plan Change Log

- 2026-12-05 — Removed the offline installation requirement for the reference skill. Installation approval, session isolation, pairing, and read-only device acceptance remain required.
- 2026-12-05 — K16: one install approval and one pairing per valid session, with repeat permitted reads. Session isolation is a handset acceptance result, not a dependency on the 6.10 experiment.

## Review Triage Log

## Design Notes

- The [current vendor npm artifact](https://registry.npmjs.org/@binance%2fagentic-wallet/1.13.0) has dependencies, its [file list](https://unpkg.com/@binance/agentic-wallet@1.13.0/?meta) has no `package/SKILL.md`, and [its native keyring dependency](https://registry.npmjs.org/@napi-rs%2fkeyring/1.2.0) lists no Android target. `NpmSkillArchive.kt` requires that file, a matching instruction/package version, and self-contained offline metadata. The minimum version 1.12.0 also declares a native keyring dependency.
- Unblock with a supported installation path, verified artifact and instructions, and vendor-supported scoped authentication. Demonstrate session isolation with synthetic data on the handset. Spike 6.10 is one candidate, not a prerequisite. The public worker and GET fixture are not vendor acceptance. Do not repack proprietary bytes or expose credentials through an unisolated runtime.

## Verification

- Static feasibility check: verify the chosen installation path can admit the approved revision and bind it to scoped vendor operations without relaxing the generic offline importer or production runtime boundaries.
- After unblocking and implementing: `./gradlew :core:test --tests '*SkillRunTest' :data:testDebugUnitTest --tests '*InstalledSkillStoreTest'`; run the targeted `SkillRuntimeUiTest` checks on a supported arm64 device with synthetic data.
- Record the eligible adult tester's device, artifact digest, install and pairing results, two permitted reads without another dialog, and the synthetic isolation result. Never record pairing codes or session material.
