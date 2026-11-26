---
title: 'Story 5.4 — Pengguna bisa mengatur backend pencarian cadangan'
type: feature
ticket: '4'
created: '2026-11-26'
status: built
baseline_revision: '171509f36b30142ffeffdf1078355e82495890b8'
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

**Problem:** `web_search` has one backend. On a DuckDuckGo failure, chat has no authorized route to another backend and no direct way to fix the search configuration.

**Approach:** Keep keyless DuckDuckGo HTML first. Let users enable SearXNG and Brave under **Web Search** settings. On a technical failure, the runner offers the next configured destination in that order without asking the model to retry. One app-owned approval per attempt binds the original query and the exact endpoint. When the route runs out, show an app-owned failure with an **Open Web Search settings** action.

## Boundaries & Constraints

**Always:** Search and result values are untrusted tool data; results grant only their exact public URLs in the current task. Preserve approval denial behavior and paired model calls/results. Record attempted destinations and sanitized outcomes individually in Log. A public HTTPS SearXNG `/search` endpoint uses JSON; Brave always uses its fixed HTTPS API and a key retrieved from `SecretPort` only when executing. Settings never display or repopulate the stored key.

**Never:** Send a query to an unapproved destination, follow search redirects, send provider headers to the page reader, or expose key material in events, model traffic, cards or logs. No live fallback credentials in tests. No change to reader scope or release process.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| Backups absent or enabled | DuckDuckGo succeeds, including a valid empty result | No fallback request or card. |
| DuckDuckGo or a backup has a transport, HTTP or response failure | A configured next destination exists | No request until its own card is approved; card shows the unchanged query and exact endpoint. |
| A fallback card is denied, expired, or its endpoint is no longer configured | The task resumes or closes | No request to that destination or later ones. Denial retains the runner's one tool-free reply rule. |
| Every available attempt fails, or only DuckDuckGo is configured and fails | The last outcome is recorded | Typed search exhaustion with a settings action; no model reply or sources invented to fill the gap. |

</frozen-after-approval>

## Code Map

- `core/src/main/kotlin/dev/lusalhi/lumynoid/core/{Tool,TaskRunner,TaskEvent,ContextAssembler}.kt`: reuse `runSlice`, `ToolRound`, approval revalidation and `replyAfterDecline`. Keep the model-requested call as the model identity; additional attempt calls are audit-only, with the final outcome projected against the original call ID in live and historical context. Do not let model arguments select fallback destinations.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/web/{WebTools,DuckDuckGoSearch,PublicWebTransport}.kt`: search selection, current task URL scope, and bounded one-hop client. Keep authenticated JSON request construction separate from credential-free HTML reads; reuse public DNS and redirect policy.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/{LumynoidApp,MainActivity,ChatViewModel,Screens,ToolCards,ChatRows}.kt`: graph, Compose screen routes, approval details and typed chat/Log rendering. `core/.../Ports.kt` and `data/.../KeystoreSecretStore.kt` already supply encrypted storage.

## Tasks & Acceptance

**Execution:**
- [x] `core/src/main/kotlin/dev/lusalhi/lumynoid/core/` — add a bounded opt-in fallback execution path and typed exhaustion. Retain call order and approval invariants across resume, including later calls in the same batch; represent attempt records without duplicating model tool results.
- [x] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/web/` — parse SearXNG `results` and Brave `web.results`, classify technical failure with fixed/sanitized diagnostics, bind exact destinations, and share only valid result URLs with `web_read`.
- [x] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/` and `app/src/main/res/values/strings.xml` — wire persisted endpoint/enable state, write-only Brave key replacement, settings entry from chat, and direct typed failure action. Refuse stale destinations rather than silently substitute them.
- [x] `app/src/{test,sharedTest,androidTest}/` and `core/src/test/` — run fixture-based approvals, each backend's wire format and search-to-read path, deny/reconfigure/exhaustion, full audit versus model projection, and settings save/reopen. Document setup and the exact fallback consent flow in `README.md`.

**Acceptance Criteria:**
- Given each fallback is configured in the UI, when settings are reopened and the default fails, then the saved route survives and a separately approved fallback result supports an answer containing a fact from the fetched page.
- Given a fixture Brave key, when search and page read run, then only the approved Brave request receives its header; approvals, persisted events, model requests and read traffic contain no key.

## Implementation Notes

The integration owner runs the verification commands once the implementation handoff returns; skip builds, lint, tests and formatters during the implementation handoff. Do not commit; report changed files and any outstanding risks.

Each fallback slot is resolved after the previous failure while approvals retain a fixed destination. Search output caps metadata and grants reads only for URLs included in the result. Brave keys are validated before writes and replaced through an inactive encrypted slot, selected only by a successful settings commit.

## Plan Change Log

## Review Triage Log

| Finding | Verdict | Route and evidence |
|---|---|---|
| Stale snapshot of future backups | Medium | Patch. `ToolRound` captured both destinations at the first failure; a later, not-yet-shown destination was neither added when enabled nor skipped when disabled. Resolve later slots against current configuration while keeping an offered destination fixed. |
| Excess result metadata prevents reading | Medium | Patch. A permitted 2 MiB response could fill the required turn with search JSON before the model could select a URL. Limit the search output while keeping admitted URLs exact. |
| Entity-escaped Brave key echo | High | Patch. Literal matching in title/snippet missed recoverable HTML-escaped forms. Check decoded equivalents before emitting result fields. |
| Unsendable key accepted | Medium | Patch. Settings accepted values the transport later rejects. Apply the same key validation before storage and expose a field error without revealing the value. |
| Failed save replaces active key | Medium | Patch. The original settings adapter overwrote the active secret before its preference write. Stage the replacement independently and activate it only with committed settings. |
| Android persistence scenario bypasses key entry and approvals | Medium | Patch. The fixture supplied its own key, directly resolved approvals, and covered only a successful Brave fallback. Drive UI settings, read the real stored fixture key, and make both fallback routes cover successful search-to-read behavior. |

## Design Notes

Provider contracts: [SearXNG Search API](https://docs.searxng.org/dev/search_api.html), [Brave Web Search GET](https://api-dashboard.search.brave.com/api-reference/web/search/get). For successful empty results use real response shape, not an empty substitute for malformed payloads.

## Verification

- `./gradlew :core:test :app:testDebugUnitTest --tests '*Web*Test' :app:assembleDebugAndroidTest` — runner behavior, offline web fixture, and Android instrumentation build.
- With a device, run the new search settings instrumentation scenario to save/reopen settings and open that screen from typed search exhaustion. Record separately if no device is available.

**Results:** 121 JVM tests passed (84 core, 37 web), zero failures or skips. The matrix is covered by the primary-success/empty, fallback query and read, denial/expiry/reconfiguration, and default-only/all-backend exhaustion tests. All six quick-review findings were patched; none deferred. The Android instrumentation APK built. `WebSourceConfirmationTest` was not executed on device: `adb devices -l` found none.
