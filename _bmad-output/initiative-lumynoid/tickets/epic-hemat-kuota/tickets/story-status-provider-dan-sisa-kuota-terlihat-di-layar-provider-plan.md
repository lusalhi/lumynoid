---
title: '4.3 — Show provider status and remaining quota'
type: feature
ticket: 3
created: '2026-11-25'
status: built
baseline_revision: '92b7b0b2b431dcf83b682d260f5a2da253e5a479'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: []
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Backup routing handles provider failures, but users cannot see which providers are ready, blocked, or running low.

**Approach:** Show live status on each saved provider card. Refresh OpenRouter key quota when the screen opens and show recognized rate-limit figures from chat responses when providers report them.

## Boundaries & Constraints

**Always:** In-memory `RouterState` is the source of status and quota. Read saved keys only through `SecretPort`. Admit only typed, numeric quota data; ignore provider-supplied labels and raw errors. Show USD credits separately from rate-limit counts. Keep routing policy, attempt budget, chat events, and database schema unchanged.

**Never:** Probe `/key` on an arbitrary OpenAI-compatible endpoint, log a credential, or store quota in Room or chat history. Do not infer exhaustion from a missing value or treat a quota endpoint's own cooldown as a reason to reroute chat.

## I/O & Edge-Case Matrix

| Situation | Expected behavior |
|---|---|
| Saved OpenRouter endpoint returns numeric `data.limit_remaining` and `data.limit` | The card displays both in USD. Omit unknown amounts; show zero when explicitly reported. Ignore the response's `label`, including any masked key. |
| Chat response carries recognized rate-limit headers | Display the reported remaining count and limit with the correct units, independently of USD credit. Missing or malformed headers do not turn into zero. |
| Typed HTTP 429, 402, or 401/403 | Show cooldown until a localized clock time, quota exhausted, or key rejected respectively. Expiration restores Ready without another chat request. A quota-check error is display evidence, not a chat routing block. |
| Unsupported endpoint, temporary check failure, or connection edit | No `/key` request for unsupported endpoints; no blank or invented quota line. A late response for the old URL or credential cannot restore invalidated data. |

</frozen-after-approval>

## Code Map

Paths below are relative to each module's `src/main/kotlin/dev/lusalhi/lumynoid/<module>/`.

- `core/Ports.kt` is the provider settings boundary. `llm/ProviderAdmin.kt` already captures saved connection revisions and releases `LlmRouter.configurationLock` before HTTP.
- `llm/OpenAiCompatibleAdapter.kt` already verifies the actual OpenRouter HTTPS origin and API path for catalog metadata. `llm/Wire.kt` is the common response-header and HTTP status boundary for both wire adapters. Update quota out of band, not via `LlmChunk`.
- `llm/LlmRouter.kt` already publishes `StateFlow<RouterState>`, records typed blocks, and uses monotonic deadlines. Preserve block semantics and keep quota observations separate from routing eligibility.
- `app/MainActivity.kt` enters provider settings; `ProvidersViewModel.kt` loads saved summaries; `ProviderScreens.kt` renders the existing Material cards. `ToolCards.kt` shows the lifecycle-aware monotonic deadline pattern. `LumynoidApp.kt` shares one router across chat and settings.

## Tasks & Acceptance

**Execution:**
- [x] `core/Ports.kt`, `llm/{ProviderAdmin,OpenAiCompatibleAdapter,Wire}.kt` — add saved-provider `fetchQuota`, reuse strict endpoint detection, decode OpenRouter amounts, and normalize quota-check errors without exposing HTTP bodies or request details.
- [x] `llm/{Wire,OpenAiCompatibleAdapter,AnthropicAdapter,LlmRouter}.kt` — capture recognized rate-limit counts and store them alongside credits and display status in `RouterState`. Apply updates only to the current connection and reject out-of-order checks. Keep chat retry decisions unchanged.
- [x] `app/{ProvidersViewModel,ProviderScreens}.kt`, `app/src/main/res/values/strings.xml`, `README.md` — refresh on provider screen entry, display live status and optional quota on existing cards, and update status at the cooldown deadline or on resume. Document what quota means and when it updates.
- [x] Extend the `:llm` admin/router fixtures for quota, typed errors, header decoding, stale replies, and credential redaction; exercise the app's status/quota projection with fixtures.

**Acceptance Criteria:**
- Given saved OpenRouter and custom providers, when settings opens or reopens, then only OpenRouter receives a quota request; its card shows the reported balance and cap, and a provider without quota data shows status only.
- Given providers returning 429, 402, and 401, when settings is visible, then each affected card shows its own reason, the 429 card shows its local expiry, and that card returns to Ready as the deadline passes without a retry.
- Given a rotated key and an older request in flight, when that response arrives, then settings does not show the earlier connection's quota or error and neither the saved key nor any provider-supplied key label appears in status state or logs.

## Implementation Notes

- `ProviderQuota.kt` bounds quota response decoding and disables redirects for the credential-bearing check. Probe errors affect settings only; the router still uses chat-derived blocks for fallback.
- All 108 targeted JVM tests passed. Mock HTTP fixtures cover amounts, cooldowns, per-connection isolation, redirects, and credential redaction from provider state and task events. No Android device or emulator was available to observe Compose rendering.

## Plan Change Log

## Review Triage Log

- Inline quick review: 0 high, 0 medium, 0 low; none deferred. The quota request is restricted to the real OpenRouter endpoint; no metadata or credentials enter chat chunks or task events. Both quota response paths check the saved connection revision. The provider card uses the same monotonic clock as routing.

## Verification

- `./gradlew :llm:test --tests '*ProviderAdminTest' --tests '*LlmRouterTest' --tests '*OpenAiCompatibleAdapterTest' --tests '*AnthropicAdapterTest' :core:test --tests '*ProviderSetupTest' :app:testDebugUnitTest --tests '*Provider*Test'` — cover wire fixtures, routing invariants, the provider settings port, and app projection.
- On a connected Android target, open and reopen provider settings with fixtures and observe the cards through cooldown. If no target is attached, report that rendering was not observed.
