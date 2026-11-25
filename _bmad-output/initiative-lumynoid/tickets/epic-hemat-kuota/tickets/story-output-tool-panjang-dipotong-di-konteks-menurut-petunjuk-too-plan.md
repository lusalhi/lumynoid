---
title: '4.5 — Shorten long tool output in model context'
type: feature
ticket: 5
created: '2026-11-25'
status: built
baseline_revision: '8644887b846c38d35a87d5b6574efe0dcd6aa83e'
route: full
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

**Problem:** A long file result can force out an otherwise useful turn or prevent the current turn from reaching the model. The complete result must still be available to the user.

**Approach:** A tool can opt into a typed `TruncationHint`. In the `Trimmable` projection, apply the matching `TruncationPolicy` before measuring and dropping whole turns. A null hint means no per-result truncation, not exemption from the context budget.

## Boundaries & Constraints

**Always:** Keep the first 4,096 UTF-16 code units of oversized opted-in content, without splitting a surrogate pair, followed by a visible truncation marker. `FILE_CONTENT` clips the JSON `content` string and preserves the rest of the object, including the full-file SHA-256; `TEXT` clips plain text. Keep small results unchanged and preserve call IDs. Project and other pinned instructions remain verbatim.

**Never:** Change durable output, mutate tool outcomes, cut whole-turn boundaries, budget untrimmed output for provider fallback, label the action log as shortened, or change Room schema, routing, approvals, or workspace scope. No Epic 5 or 6 behavior is implemented here.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| A long opted-in result in a current or completed turn | A model request is fitted | Its marked projection is measured before history eviction, also when tools are rendered as transcript text. |
| A null hint, a short result, or unexpected `FILE_CONTENT` JSON | A model request is fitted | Output is not rewritten; if it still does not fit, the existing whole-turn eviction or context-limit failure applies. |
| An old event with no typed hint | History is reopened | Full output remains readable and the result is not clipped. |

</frozen-after-approval>

## Code Map

- `core/.../Tool.kt`: `ToolOutcome` holds the unmodified output. Store the typed hint under a distinct wire key so legacy free-form hints are not decoded as enum values and older readers can still read the output.
- `core/.../ContextAssembler.kt`: current appends and captured history converge on the `ToolResult` projection. Apply the policy here, before `assemble` transcribes/sizes messages; do not add policy branches in the runner or adapters.
- `userland/.../CodingTools.kt`: `read` already returns full JSON with `content` and `sha256`. Attach `FILE_CONTENT` only to successful reads.
- `app/.../ActionLogScreen.kt` and `ToolCards.kt` read durable events. The old hint note is no longer display data.

## Tasks & Acceptance

**Execution:**
- [x] `core/src/main/kotlin/dev/lusalhi/lumynoid/core/{Tool,ContextAssembler,TruncationPolicy}.kt` — define and apply the hint, preserving cached projections and unchanged results.
- [x] `userland/src/main/kotlin/dev/lusalhi/lumynoid/userland/CodingTools.kt`, `app/src/main/kotlin/dev/lusalhi/lumynoid/app/{ActionLogScreen,ToolCards}.kt`, `app/src/main/res/values/strings.xml` — annotate the producer and remove obsolete hint-only UI fields and strings.
- [x] `core/src/test/.../ContextAssemblerTest.kt`, `app/src/test/.../ActionLogTest.kt`, `data/src/test/.../PersistenceTest.kt` — exercise the matrix, a 200 KiB read result in model and action-log paths, and durable round-trip with a typed hint.
- [x] `docs/context-extensions.md` and `README.md` — document the Epic 5 output hook and Epic 6 pinned-instruction hook; link the guide from the context behavior description.

**Acceptance Criteria:**
- Given a 200 KiB `shell_read_file` result and project instructions, when the model request is fitted, then the prompt has valid JSON with the original digest and a marked excerpt, the call/result stay paired, history that now fits is retained, and pinned text is exact.
- Given a stored large result, when it is reopened and viewed in the action log, then its complete output is available and no model-only truncation marker is added.

## Implementation Notes

- The projection caches the shortened model view; durable events continue to carry their original full output and call IDs. New events use the `contextTruncationHint` key, leaving legacy output readable.
- The targeted Gradle command ran 141 JVM tests, with no failures or skips. The 200 KiB action-log fixture, transcript/Unicode, null/short/unexpected results, legacy event decode, and durable persistence cases all ran. `adb devices -l` reported no attached device, so the Compose screen was not opened.

## Plan Change Log

## Review Triage Log

Quick review (inline): no findings. Checked captured and appended tool results, transcript sizing order, legacy wire compatibility, and the separation between model projection and durable action output.

## Verification

- `./gradlew --offline :core:test --tests '*ContextAssemblerTest' --tests '*TaskRunnerTest' :llm:test --tests '*LlmRouterTest' :data:testDebugUnitTest --tests '*PersistenceTest' :app:testDebugUnitTest --tests '*ActionLogTest' --tests '*ToolCardsTest'` — model context, routing, durable output, and UI projections pass.
