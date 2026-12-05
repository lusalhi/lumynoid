---
title: 'Story 6.6 — Keep the reference wallet skill inside app policy'
type: feature
ticket: 6
created: '2026-12-03'
status: draft
blocked_at: '2026-12-03'
blocked_reason: 'Published baw npm release does not meet the Android offline importer contract; no supported Android keyring or scoped vendor adapter identified.'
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

**Problem:** 6.5 proves a trusted fixture, not installation or restricted access for the reference Binance Agentic Wallet skill.

**Approach:** Admit a supported vendor artifact and approved instructions through the app's installation task. Bind that exact revision to app-owned authenticated operations, separately from the public worker and 6.5 fixture execution.

## Boundaries & Constraints

**Always:** Pin both archive and instruction identities. Keep vendor session material only in the skill's app-private authenticated path. Admit only named operations for the active revision and enforce exact task-local preview plus separate approval for fixture execution.

**Never:** No dependency or native-code exception in the generic offline importer, no vendor credentials in worker inputs, and no public grant as an authorization for a vendor operation. Do not run financial acceptance against a live wallet. Actual vendor pairing and read-only device acceptance are separate checks for an eligible adult tester.

## I/O & Edge-Case Matrix

| Input or state | Expected behavior |
|---|---|
| Unsupported archive, changed instruction digest, unknown operation, or public grant | No trusted registration or authenticated request |
| Missing, changed, expired, or declined preview/approval | No fixture execute |
| Matching preview and separate approval | Exactly one fixture execute with the approved action |
| Vendor response or failure with session data | Typed safe result; no session data in log, model input, or another skill |

</frozen-after-approval>

## Code Map

- `core/src/main/kotlin/dev/lusalhi/lumynoid/core/NpmSkillArchive.kt` and `data/src/main/kotlin/dev/lusalhi/lumynoid/data/InstalledSkillStore.kt` — keep owner-approved install and immutable archive/document identity checks.
- `core/src/main/kotlin/dev/lusalhi/lumynoid/core/CliSkillRuntime.kt` and `FinancialSkill.kt` — preserve app-owned selection, revision binding, and task-local approval. No fallback from a trusted command to the generic worker.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/LumynoidApp.kt` and `skill/{AndroidCliSkillRuntime,SkillEgress}.kt` — production has no vendor policy; use scoped app-owned transport, not the worker's public broker.
- `data/src/main/kotlin/dev/lusalhi/lumynoid/data/KeystoreSecretStore.kt` — use its private-file and Android Keystore pattern for a dedicated vendor session store. Do not share provider secret handles with the skill or its worker.
- `core/src/main/kotlin/dev/lusalhi/lumynoid/core/ContextAssembler.kt` — tool results enter model input after being recorded. Project allowlisted typed fields into `ToolOutcome`; never pass through a raw vendor response or exception.

## Tasks & Acceptance

**Execution (blocked until supported vendor inputs exist):**
- [ ] `NpmSkillArchive.kt`, `InstalledSkillStore.kt` — verify the supported artifact and instructions through the existing approved installation path without relaxing general archive admission.
- [ ] `LumynoidApp.kt`, `AndroidCliSkillRuntime.kt`, `SkillEgress.kt` — bind the vetted vendor adapter to the installed identity, keep the session private, and project only allowed results.
- [ ] `InstalledSkillStoreTest.kt`, `SkillRunTest.kt`, `SkillRuntimeUiTest.kt` — cover exact identity and zero or one fixture execute. Put a synthetic session marker in fixture success and failure responses; assert that the activity log, the next model request, and another skill cannot see it.

**Acceptance Criteria:**
- Given the supported artifact and instructions, when the user approves installation on target Android, then exactly that revision is installed and only the trusted route can perform the permitted vendor read-only check.
- Given synthetic session material and an installed fixture revision, when the corresponding calls are approved, refused, or changed, then the UI and dispatch obey the matrix and session material never reaches other consumers.

## Implementation Notes

## Plan Change Log

## Review Triage Log

## Design Notes

- The [current vendor npm artifact](https://registry.npmjs.org/@binance%2fagentic-wallet/1.13.0) has dependencies, its [file list](https://unpkg.com/@binance/agentic-wallet@1.13.0/?meta) has no `package/SKILL.md`, and [its native keyring dependency](https://registry.npmjs.org/@napi-rs%2fkeyring/1.2.0) lists no Android target. `NpmSkillArchive.kt` requires that file, a matching instruction/package version, and self-contained offline metadata. The minimum version 1.12.0 also declares a native keyring dependency.
- Unblock with a supported Android artifact and instructions with verified provenance, plus a vendor-supported scoped authentication interface. The existing GET fixture and public worker are not evidence of vendor compatibility. Do not repack proprietary bytes, substitute a fixture for vendor acceptance, or route credentials through PRoot.

## Verification

- Static feasibility check: compare the published file list and dependencies with `NpmSkillArchive.kt` admission and the production runtime wiring.
- After unblocking and implementing: `./gradlew :core:test --tests '*SkillRunTest' :data:testDebugUnitTest --tests '*InstalledSkillStoreTest'`; run the targeted `SkillRuntimeUiTest` checks on a supported arm64 device with synthetic data.
- Record the eligible adult tester's device, artifact digest, install result, and read-only result. Never record pairing codes or session material.
