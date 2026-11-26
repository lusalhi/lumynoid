---
title: 'Story 5.5 — Refactor sweep'
type: refactor
ticket: '5'
created: '2026-11-26'
status: built
baseline_revision: '82a1c0b3c9fc2c44f69f6e24d2e9067431d8f0fc'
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

**Problem:** Epic 5's search adapters expose two execution paths even though tool calls always use the approval-aware path. Response-encoding checks and Brave key validation are repeated across layers.

**Approach:** Keep a single approval-aware backend entry point. Share the existing encoding and key checks, while keeping provider-specific status, MIME checks, diagnostics and key access unchanged. No changes to tool schemas, transport, permissions, result formats, scope or UI.

- Given the existing JVM coverage for search, fallback and reads, when the refactored app runs that coverage, then all existing behavior checks pass, including disabled or changed destinations, secret handling, redirect scope and truncated model output.
- Given the same code, when the debug app is built, then Gradle assembles the debug APK.
- Given the review records for 5.1–5.4, when the sweep closes, then each finding is accounted for and real-device release acceptance remains in the existing 5.6 ticket.

</frozen-after-approval>

## Implementation Notes

One-shot: remove the unused unchecked backend method from `DuckDuckGoSearch.kt` and `JsonWebSearch.kt`, preserving the pre-request check and Brave's recheck after secret lookup. Reuse `WebResponse`'s encoding predicate in the search adapters and `WebReader.kt`; reuse `isSendableBraveKey` in `PublicWebTransport.kt`. Migrate the reader-only fixture to the single backend contract.

Prior review disposition:

| Story | Disposition |
|---|---|
| 5.1 | Query serialization, Markdown URL scope, implicit HTTP retry and destination label already fixed. Live default search and source confirmation on Android remain acceptance checks in Story 5.6. |
| 5.2 | Parsing deadline, closed disclosure, preformatted text and reader-only response policy already fixed. |
| 5.3 | Long title, intact source URLs and full short-result assertions already fixed. |
| 5.4 | Future backup settings, result bounds, key redaction and validation, atomic key replacement and Android fixture interaction already fixed. Fixture builds do not replace the real-device release check. |

No open cleanup findings carried over from those reviews.

## Plan Change Log

## Review Triage Log

Quick review: no findings and nothing deferred.

## Verification

- `./gradlew :core:test :llm:test :data:testDebugUnitTest :app:testDebugUnitTest :userland:testDebugUnitTest :app:assembleDebug` — CI JVM suite and debug APK.

Result: `BUILD SUCCESSFUL`. The five-module JVM suite and `:app:assembleDebug` completed successfully.
