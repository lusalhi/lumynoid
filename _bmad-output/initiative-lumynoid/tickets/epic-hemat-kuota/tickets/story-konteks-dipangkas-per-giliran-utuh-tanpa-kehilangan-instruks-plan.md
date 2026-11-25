---
title: '4.4 — Trim model context without losing project instructions'
type: feature
ticket: 4
created: '2026-11-25'
status: built
baseline_revision: '8ea584b3c8d5b1020d488d4d7acfc8e789de55bc'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Long chats and tool output can make a reply too large for the active model or one of its backups. Trimming arbitrary messages would break tool call/result pairs or drop instructions.

**Approach:** Assemble requests from `Pinned` instructions and `Trimmable` conversation turns. Drop the oldest complete turns until the request fits the smallest context limit in the rotation chain.

## Boundaries & Constraints

**Always:** Estimate one token per four characters and reserve 20% of the context window. Count message text, tool calls and results, and the tool definitions including schemas. Use 32,000 tokens for a model without a known positive limit. Budget every reply, including tool follow-ups, repair, approval resume and decline. Keep the original project instruction snapshot and the entire current turn, including complete tool rounds.

**Never:** Read sibling conversations, trim the event log or stored output, clip individual tool results (4.5), change approval or rotation rules, or change `TaskRunner.submit`, `TaskRequest`, or the database schema.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| Older turns exceed the available space | A reply is assembled | The request keeps the newest contiguous suffix of complete turns that fits; the dropped turns leave no orphan tool messages. |
| Pinned instructions and the current turn still exceed the limit after every older turn is dropped | A reply is assembled | No oversized attempt is sent. Chat explains the context limit; no provider attempt is charged. |
| No route model supports tools | The router falls back to text | Budget the converted transcript without tool definitions; retain complete turns by the same boundaries. |

</frozen-after-approval>

## Code Map

Paths are relative to each module's `src/main/kotlin/dev/lusalhi/lumynoid/<module>/` unless noted.

- `core/ContextAssembler.kt` already joins complete tool rounds and excludes unsuccessful or unanswered past turns. Keep that projection and preserve turn boundaries until request assembly.
- `core/TaskRunner.kt`: `runSlice` reads conversation history and workspace instructions once; `Continuation` crosses approval. `readReply` is the common send point; `replyAfterDecline` adds synthetic results for unexecuted calls. Keep the captured context separate from trimmed requests so no reply mutates the snapshot.
- `core/Llm.kt` defines the provider port. `llm/LlmRouter.kt` snapshots `route()` under `configurationLock`; use that same snapshot and saved `ProviderConfigStore.model` metadata for the limit, not a second route lookup. Its `withoutTools` transform expands tool messages into transcript text.
- `app/LumynoidApp.kt` already injects `LlmRouter` and workspace instructions. `app/ChatRows.kt` renders the action log from durable events, not model context.

## Tasks & Acceptance

**Execution:**
- [x] `core/{ContextAssembler,Llm}.kt` — introduce `ContextContributor.Pinned` and `.Trimmable`, retain whole-turn boundaries, and size the request before flattening the retained turns. Give direct port callers the default budget. Keep a structured history seam for 4.5.
- [x] `core/{TaskRunner,TaskEvent}.kt`, `app/Screens.kt`, `app/src/main/res/values/strings.xml` — budget at `readReply`, preserve the task snapshot across continuations, and surface irreducible overflow as a distinct failure. Preserve full durable results and decline/repair semantics.
- [x] `llm/LlmRouter.kt` — use the minimum configured-chain limit for the actual reply route. Re-budget the text-only form after conversion and before sending it. Keep the attempt count unchanged on preflight failure.
- [x] Extend `core/src/test` suites `ContextAssemblerTest` and `TaskRunnerTest`, `llm/src/test` suite `LlmRouterTest`, and action-log coverage in `app/src/test` as needed. Document behavior in `README.md`.

**Acceptance Criteria:**
- Given a project chat with long history and a smaller backup model, when the primary rate-limits, then the provider fixtures see requests within the backup budget, with project instructions and the newest turn intact, paired tool calls/results, and no sibling chat text.
- Given a task with multiple tool rounds and changed project instructions during approval, when it resumes, then each request fits the budget and keeps the original instructions; opening the action log still exposes the full stored output. A tool repair or decline reply also fits or fails before sending.

## Implementation Notes

- The runner keeps untrimmed turn boundaries through approval and repair; the router fits each reply against the same candidate snapshot it uses for failover. No event or tool output is rewritten.
- Final verification passed 118 JVM tests with zero skips, including both adapters' Decline contracts. Android UI was not opened: ADB listed no connected target.

## Plan Change Log

## Review Triage Log

Quick pass: 3 medium findings patched, 2 false findings rejected, none deferred.

| Location | Verdict | Route | Evidence and disposition |
|---|---|---|---|
| `ContextAssembler.kt` quote sizing | false | reject | A quote escaped by the outer HTTP JSON is still one character in the decoded prompt. The wire-length assertion is a conservative check for that fixture, not the token formula. JSON retained inside text-only tool transcripts does count toward the estimate. |
| `LlmPort` raw request overload | false | reject | The only production task caller passes a `ContextRequest` through `readReply`. Its direct-port default fits before delegating. The raw overload is transport input without conversation turn boundaries; the connection test goes directly to its adapter. |
| `LlmRouter.kt` decline formatting | medium | patch | Convert only actual capability fallback to transcript text. Keep OpenAI tool-call and result IDs on Decline, and account for Anthropic's text rendering when sizing tool history without definitions. The OpenAI regression now goes through the production router. |
| `TaskRunner.kt` / retry activity | medium | patch | Audit storage must succeed before a repair is attempted. Keep that ordering and say the request was prepared, not sent, since preflight can still stop it. |
| `TaskRunner.kt` current tool outcomes | medium | patch | Both current and historical turns now retain original `ToolResult` events in the same `Trimmable` contributor. Declined/skipped outcomes remain reply-only. |

## Verification

- `./gradlew --offline :core:test --tests '*ContextAssemblerTest' --tests '*TaskRunnerTest' :llm:test --tests '*LlmRouterTest' :app:testDebugUnitTest --tests '*ActionLogTest'` — prove wire requests fit the estimate, durable output is intact, and preflight overflow sends nothing.
- Review-fix verification used the same command plus `--tests '*OpenAiCompatibleAdapterTest.declineSendsCorrelatedResultsWithoutToolsAndRejectsAnotherToolRequest'` and `--tests '*AnthropicAdapterTest.declineSendsTextTranscriptWithoutToolsAndRejectsAnyFurtherToolUse'` on `:llm:test`.
