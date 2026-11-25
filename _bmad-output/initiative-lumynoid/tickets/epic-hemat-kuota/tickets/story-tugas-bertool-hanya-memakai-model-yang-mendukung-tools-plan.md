---
title: '4.2 — Route tool requests to models that support tools'
type: feature
ticket: 2
created: '2026-11-25'
status: built
baseline_revision: '97ba57364b548544fb7981e8329949a8e7d9c2f6'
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

**Problem:** A chat that offers tools can fail on a text-only model, even when another configured model could handle it or the user only needs a text reply.

**Approach:** Persist OpenRouter capability and context metadata for the user's saved models. Prefer models that can accept tools, learn explicit provider rejections, and show a chat notice when no model in the chain supports tools and the reply is text-only.

## Boundaries & Constraints

**Always:** Start at the active model, respect the saved backup order and provider-request budget, and count each sent request once. Scope learned capability to the provider/model, not the whole provider. Preserve the active choice. Keep `TaskRunner.submit` and `TaskRequest` unchanged. Use the fields already present after 4.1; only the runner writes chat events.

**Never:** Replay after a text/tool delta, infer lack of tools from an unrelated error, run a tool returned by the text-only fallback, or put provider error text or credentials in events. No context trimming, quota UI, scheduling, schema version change, or release.

## I/O & Edge-Case Matrix

| Situation | Expected behavior |
|---|---|
| OpenRouter model list | `supported_parameters` containing `tools` means true; a present list without it means false; an absent field means unknown. Save positive `context_length` as `contextLimit`. Refresh saved profiles and apply the fetched metadata when saving a new selection; do not turn the catalog into saved backup choices. |
| Request with tools | Skip known false; try unknown. Learn false from an explicit rejection such as “no endpoints support tool use.” An early rejection allows the next candidate; after a delta, surface the failure without replay. A later catalog refresh must not undo a learned rejection for the same configuration. |
| No model supports tools | Restart at the active choice, preserving eligibility and remaining budget. Send no tool definitions or structured tool history; retain useful transcript text. A completed text reply has one notice before it. Cooldown, auth failure, or exhausted quota do not by themselves prove tools are unsupported. |
| Request already without tools | Use ordinary routing, ignoring tool capability; no fallback notice. |

</frozen-after-approval>

## Code Map

Paths below are relative to each module’s `src/main/kotlin/dev/lusalhi/lumynoid/<module>/` unless stated otherwise.

- `llm/Wire.kt` provides shared HTTP streaming and catalog decoding; `OpenAiCompatibleAdapter.kt` handles chat-completion errors and `AnthropicAdapter.kt` already renders tool history as transcript text when tools are absent. `core/Llm.kt` already defines `ToolsUnsupported`.
- `llm/ProviderAdmin.kt` and `app/ProvidersViewModel.kt` run the model picker before a new provider is saved. `core/Ports.kt` separates the catalog from saved `ModelProfile` rows. `data/Dao.kt` and `Repositories.kt` persist nullable metadata; model row order is save order.
- `llm/LlmRouter.kt` owns the attempt budget, configuration lock and generation checks. `core/TaskRunner.kt` consumes `Routed` and records successful switches. `core/TaskEvent.kt`, `app/ChatRows.kt` and `app/Screens.kt` own durable and rendered activity.

## Tasks & Acceptance

**Execution:**
- [x] `llm/{Wire,OpenAiCompatibleAdapter,ProviderAdmin}.kt`, `core/Ports.kt`, `app/ProvidersViewModel.kt`, `data/{Dao,Repositories}.kt` — carry OpenRouter catalog metadata through list/save, update existing profiles without changing selection or order, and guard against stale endpoint/key results. Keep non-OpenRouter catalogs compatible.
- [x] `llm/{Wire,OpenAiCompatibleAdapter,AnthropicAdapter,LlmRouter}.kt`, `core/Llm.kt` — normalize explicit provider tool rejections, generation-guard learned capability, and route or degrade using one shared attempt count. Preserve typed switch reasons and no-replay behavior. Avoid unnecessary model lookups on requests without tools.
- [x] `core/{TaskRunner,TaskEvent}.kt`, `app/{ChatRows,Screens}.kt`, `app/src/main/res/values/strings.xml`, `README.md` — render a localized, persisted fallback notice only for the completed reply; reject unexpected fallback tool calls without execution or repair. Document the text-only behavior.
- [x] Extend `OpenAiCompatibleAdapterTest`, `AnthropicAdapterTest` where affected, `ProviderAdminTest`, `LlmRouterTest`, `TaskRunnerTest`, `MigrationTest` and `ToolCardsTest` with catalog, rejection, budget, transcript and chat scenarios.

**Acceptance Criteria:**
- Given a mixed OpenRouter catalog loaded in settings, when chat sends a tool request, then the known text-only model receives no tool request; it still answers normal text requests. Reopening stored provider data retains the advertised context limit.
- Given an unknown model that explicitly rejects tools before replying, when chat continues and later runs another tool request, then the backup answers both times and the rejected model is not retried on the latter request.
- Given an all-text-only chain and budget remaining, when chat asks for tools, then the provider receives a text-only request and the completed reply has a notice that survives reopening chat. If the request budget is exhausted or a response already started, no excess request is sent.

## Implementation Notes

- Story branch is stacked on the local 4.1 commit. No schema changes; Room updates metadata in place. The chat notice is stored atomically with the completed assistant message and projected as its own row.
- Targeted Gradle fixtures passed (159 cases across seven suites, plus the focused bounded HTTP-error test). ADB reported no connected device or emulator; chat projection was verified on the JVM.
- After review fixes, all 163 targeted JVM tests passed across the same seven suites, including the existing Room migration and reopen checks.

## Plan Change Log

## Review Triage Log

Quick pass: 1 high, 5 medium, no rejected or deferred findings.

| Location | Verdict | Route | Evidence and fix |
|---|---|---|---|
| `Dao.kt` model metadata merge | medium | patch | The old merge made any false value permanent, even a catalog observation. Encode learned rejection separately in the existing integer column; refresh can replace catalog-only false. |
| `OpenAiCompatibleAdapter.kt` SSE error | high | patch | A rejection sharing a frame with a text or tool delta hid the delta from the router. Deliver the delta first so the router never replays that attempt. |
| `ProviderAdmin.kt` key rotation | medium | patch | A failed secret-store write left the old key active after its metadata was cleared. Clear only after the secret-store write succeeds. |
| `ProviderAdmin.kt` rename / `LlmRouter.kt` learning | medium | patch | Renaming invalidated an in-flight response for an unchanged connection. Use a connection revision for model learning and keep route generations for provider blocks and backup eligibility. |
| `ProviderAdmin.kt` catalog order | medium | patch | Two overlapping responses could commit the older snapshot last. Apply only the latest saved-provider request. |
| `ToolCapability.kt` explicit error match | medium | patch | A clear rejection naming a model was reported as a server error. Match the named-model form without matching tool schema validation errors. |

## Verification

- `./gradlew :llm:test --tests '*OpenAiCompatibleAdapterTest' --tests '*AnthropicAdapterTest' --tests '*ProviderAdminTest' --tests '*LlmRouterTest' :core:test --tests '*TaskRunnerTest' :data:testDebugUnitTest --tests '*MigrationTest' :app:testDebugUnitTest --tests '*ToolCardsTest'` — exercise mock HTTP requests, persisted metadata and typed chat rows.
- If an Android target is available, exercise a mixed catalog and an all-text-only chain in chat, and reopen the fallback transcript. Otherwise report the visual verification limit.
