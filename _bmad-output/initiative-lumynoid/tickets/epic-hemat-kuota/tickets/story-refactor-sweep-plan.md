---
title: '4.6 — Epic 4 refactor sweep'
type: refactor
ticket: 6
created: '2026-11-25'
status: built
baseline_revision: 'c55d45882ae4f01380eeca63bb34275cb1b3bc9f'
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

**Problem:** The live turn keeps both the full tool events and the already-projected model messages even though only the projection is read after capture. The durable event log already owns the complete results.

**Approach:** In `core/src/main/kotlin/dev/lusalhi/lumynoid/core/ContextAssembler.kt`, keep event-based grouping for captured history, then retain only the current turn's projected messages. In `core/src/main/kotlin/dev/lusalhi/lumynoid/core/Llm.kt`, append live calls and results only as model messages. No changes to durable events, context budgeting, routing, or UI behavior. Given a current turn with captured and newly appended tool rounds, including across approval, fitting must keep the same message order, tool pairs, excerpts and pinned instructions. Opening the action log must still show the original output.

</frozen-after-approval>

## Implementation Notes

- Reviewed the plans for 4.1–4.5 and the initiative's `deferred-work.md`: no Epic 4 deferred findings remain to close or move. Scope is context cleanup only; no opportunistic behavior fixes.
- The current turn is projected once at capture. Live appends use the same conversion without retaining a second set of event references; history keeps its lazy whole-turn projection.
- The first full suite found a fixture that still registered migrations only through v7, so both legacy workspace upgrade scenarios failed before their assertions. The app and that fixture now use the same migration registration; the production chain and every migration body are unchanged.

## Plan Change Log

## Review Triage Log

Inline quick review: no findings. Checked the capture/append boundary, approval continuation's reuse of the same snapshot, unchanged writes of full tool events before projection, and preservation of the production migration chain.

## Verification

- `./gradlew --offline :core:test :llm:test testDebugUnitTest :app:assembleDebug` — passed. Both legacy workspace upgrade scenarios passed with the complete chain, and the app debug APK assembled.
