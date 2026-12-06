---
title: 'Keyless web search with approved failover'
type: feature
ticket: ''
created: '2026-11-28'
status: built
baseline_revision: 'dd1b4c195502f80c663986788ca9f9a5ae2b1f58'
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

**Problem:** DuckDuckGo HTML did not pass the handset check. Users need useful search without another account or API key.

**Approach:** Add the Hermes-style anonymous ring (Exa, Parallel, Firecrawl, Keenable) plus explicit Tavily. Rotate the initial provider by task; offer the next provider only after a technical failure. A saved fixed selection opts out of the ring. Keep DuckDuckGo selectable and retain the configured SearXNG and Brave backups.

## Boundaries & Constraints

**Always:** The app shows the exact query and fixed endpoint before each attempt. Recheck saved selection on resume; use the existing runner to pause, log and honor decline. Treat provider payloads as untrusted. Only valid returned result URLs enter that task's `web_read` scope; fetching pages stays on-device.

**Never:** Send chat context, user identifiers, credentials, or requests to another destination implicitly. No redirect, remote extraction, provider-hosted model tools, or DDGS multi-engine subprocess. Anonymous rate-limited access is not a release availability guarantee.

## I/O & Edge-Case Matrix

| Input / state | Expected outcome |
| --- | --- |
| Fresh preferences; a model requests a search | First ring destination is visible, and nothing is sent before approval. |
| Approved provider fails, including 429 or an invalid response | Failure remains in Log. A distinct card shows the same query and next destination. |
| Valid empty results, or a declined card | Empty results do not initiate fallback. Decline sends no request to the refused destination. |
| User changes saved provider while a card is pending | Stale card cannot authorize egress. |

</frozen-after-approval>

## Code Map

- `app/.../web/WebTools.kt`, `JsonWebSearch.kt`: preserve task URL scope, configured backup checks and exact audit fields. Use the existing web transport restrictions in `PublicWebTransport.kt` for fixed JSON POSTs.
- `app/.../WebSearchSettings.kt`, `LumynoidApp.kt`: persist and assemble primary selection without touching the existing encrypted Brave key slots.
- `core/.../TaskRunner.kt`: extend the bounded backup walk; leave pause, decline and event behavior unchanged.
- Adapter seam: `KeylessSearchTransport.postKeyless(choice: WebSearchChoice, body: JsonObject): WebResponse`; `searchKeylessMcp(choice, query, transport)` and `searchKeylessRest(choice, query, transport)` are internal suspend functions returning `List<SearchResult>`. `WEB_SEARCH_RESULT_LIMIT` is 4. Shared helpers `WebResponse.searchPayload()`, `WebResponse.jsonSearchObject()`, and `invalidResponse()` report only safe categories. `searchPayload()` checks HTTP status 200, completeness, encoding and UTF-8; callers check MIME.

## Tasks & Acceptance

**Execution:**
- [x] `app/.../web/KeylessMcpSearch.kt` — implement Exa and Parallel stateless search tool calls; handle JSON and SSE, then normalize result rows without granting URLs mentioned only in excerpts.
- [x] `app/.../web/KeylessRestSearch.kt` — implement Firecrawl, Keenable, and opt-in Tavily search against their public endpoints. Use Lumynoid's own app title for Keenable.
- [x] `app/.../web/KeylessSearch.kt`, `WebSearchSettings.kt`, `LumynoidApp.kt`, and `core/.../TaskRunner.kt` — wire routing and settings. Keep safe HTTP/network diagnostics in Log, not raw response errors.
- [x] `app/src/test` and `app/src/androidTest` — cover wire contracts, full fallback, settings, and approval; document the revised handset check in `README.md`.

**Acceptance Criteria:**
- Given a fresh app and a supported chat model, after approval an anonymous search returns readable URLs without a search credential; the existing local reader can read a result and offer its citation through the full-URL dialog.
- Given a failing route, the runner only contacts each approved destination, offers the configured backups if reached, and shows the existing exhausted state when no attempt succeeds.

## Implementation Notes

- Exa uses the hosted advanced tool's structured `results` rather than the basic tool's unframed text. Live anonymous probes using the implemented request shapes returned HTTP 200 and typed URL rows for Exa, Parallel, Firecrawl, Keenable, and Tavily. Tavily had returned HTTP 429 on an earlier probe.
- DuckDuckGo remains the existing direct HTML backend; no Python DDGS dependency or unrestricted engine fan-out. The keyless route and page reads require no model-provider protocol change.

## Plan Change Log

## Review Triage Log

Quick review: five verified findings patched; one stale-snapshot finding.

| Finding | Verdict and resolution |
| --- | --- |
| Restoring settings could revive a pending approval | Medium / patch. Route snapshots bind a process-local primary revision; switching away and back no longer restores the earlier approval. |
| Invalid MCP URLs consumed the result limit | Medium / patch. Count only usable result URLs; a nonempty response with no usable URLs remains a failure. |
| Unrelated RPC frames could look like the search result | Medium / patch. Select the reply for the exact request ID; do not interpret other requests or notifications as results. |
| Open SSE connection delayed a complete answer | Medium / patch. Parse up to the first matching complete frame under the existing 2 MiB limit and close the response. |
| Android fixture only exercised a fixed DuckDuckGo route | Medium / patch. Run the Automatic Exa route, approved search, local read and source dialog on Android; route saved preferences through the real router. |
| README lacked the revised handset check | False for delivery. Review snapshot predated the README update; the revised check is in the worktree. |

## Verification

- `./gradlew :app:testDebugUnitTest --tests 'dev.lusalhi.lumynoid.app.*Web*Test' --tests 'dev.lusalhi.lumynoid.app.Keyless*SearchTest' :app:assembleDebug :app:assembleDebugAndroidTest`
- `./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=dev.lusalhi.lumynoid.app.WebSourceConfirmationTest`
- Passed: 57 targeted JVM tests, 4 Android 14 instrumentation scenarios, and the debug build.
- Live host probe: all five new providers returned HTTP 200 with typed result URLs without credentials.
- Live provider probes and controlled app fixtures are distinct from final acceptance on the user's handset with default DNS.
