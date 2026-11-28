---
title: 'Story 6.3 — Keep approved skill instructions intact within the context budget'
type: feature
ticket: '3'
created: '2026-11-28'
status: built
baseline_revision: '1f2a799da5ed5f8b9f7f35bb0c431e45f33e6462'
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

**Problem:** Story 6.1 pins approved instructions but admits individually unbounded bodies. Multi-skill budget pressure and replacement while a task waits need coverage at the provider boundary.

**Approach:** Reject instruction bodies over 4,096 UTF-16 code units at `SkillArtifact.fromDocument`, the common boundary for installation and persisted records. Accept an in-limit body verbatim. Reuse the task's existing immutable, SHA-256-verified snapshot: project instruction first, then active skill IDs in order; keep that snapshot through repair, tool rounds, routing, and approval. Drop only historical turns when necessary. If mandatory context cannot fit, report the existing context-limit error without a provider request. Do not load credentials or add CLI support.

</frozen-after-approval>

## Implementation Notes

One-shot: the parser is the only production change. `InstalledSkillStore.active` already validates each digest and sorts verified artifacts; `TaskRunner.Continuation` and `ContextRequest.copy` retain the captured pinned messages. Extend the existing runner, store, and router checks instead of changing these contracts.

## Plan Change Log

## Review Triage Log

- **False as a story defect:** If no provider can attempt a request, the existing router reports `RouteExhausted` without dispatch; there is no eligible request to fit. Added an HTTP-boundary check proving an eligible route with excessive mandatory skill context returns `ContextLimitExceeded` before dispatch.
- **Low, patched:** The catalog check covered mismatching digests but not a matching-digest legacy record above the new limit. Added a persisted fixture that proves the oversized record is excluded while a valid skill remains active.
- **Low, patched:** The failover check compared exact text and order but not wire roles. It now also requires the project and both skills to be serialized as system messages.

## Verification

- `./gradlew :core:test --tests '*SkillInstallationTest' :data:testDebugUnitTest --tests '*InstalledSkillStoreTest' :llm:test --tests '*LlmRouterTest.primaryAndBackupReceiveTheSameBoundedContextWithCorrelatedTools'` — check the per-body boundary, approved replacement across repair and resume, budget failure without dispatch, tampered records, and identical ordered pins across provider failover with old history omitted.
- `./gradlew :data:testDebugUnitTest --tests '*InstalledSkillStoreTest' :llm:test --tests '*LlmRouterTest.primaryAndBackupReceiveTheSameBoundedContextWithCorrelatedTools' --tests '*LlmRouterTest.pinnedSkillsThatExceedTheConfiguredWindowDoNotStartAnAttempt'` — check the new legacy-record and configured-window cases plus the failover wire roles.

Both host verification commands passed. No app UI or CLI behavior changed.

## Code Review

### 2026-11-28

Code review complete: 0 decisions, 1 patch, 0 deferred, 2 rejected. Reviewed `1f2a799..243f2c8`. No implementation defect confirmed for 6.3.

- [x] [Review][Patch] Verify ordered multi-skill pins on the Anthropic wire — `AnthropicAdapterTest.sendsTheKeyOnlyInTheHeaderAndOrderedSystemTextBesideTheTurns` asserts the exact project and both skill bodies, including CRLF and leading spaces, in `system` and confirms none is emitted as a regular turn.

Verification: scoped `SkillInstallationTest`, `InstalledSkillStoreTest`, and both router cases passed. The host run covered immutable pins through repair and approval resume, rejection of a mismatched digest and oversized legacy record, exact OpenAI-compatible failover payloads, and zero dispatch when required context overflows.

**Remediation verification:** the Anthropic serialization test and both focused router tests passed in the 81-test host run. No provider behavior changed.

**Rejected**

- Provider credential lookup before fitting (false): normal API authentication is separate from the instruction snapshot. The overflowing prompt is not dispatched and never includes a credential.
- Single combined store-to-HTTP tamper/resume test (low): the store, runner and HTTP fixtures independently verify those handoffs. The missing Anthropic wire assertion is retained above.
