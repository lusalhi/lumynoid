---
title: 'Story 5.1 — Search, read, and cite from chat'
type: feature
ticket: '1'
created: '2026-11-26'
status: done
baseline_revision: 'e21ee0cd87695911b1e346eb31d531161c5dbe66'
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

**Problem:** Chat cannot yet answer from current public pages or offer a source the user can open.

**Approach:** Register `web_search` and `web_read`. Approve a no-key DuckDuckGo HTML search in chat, read one result within the task's URL scope, and cite the page through the existing external-link confirmation dialog. Keep the provider and single-hop transport injectable for shared fixtures.

## Boundaries & Constraints

**Always:** Runner owns approval and revalidates risk and card details on resume. Search requires per-call approval showing the exact outbound query and backend. Only exact URLs from the current human submission or that task's typed search results qualify for reads without approval. Treat search results and page text as tool data, not commands. Check each redirect before connecting. Read public HTML on-device without scripts, subresources, cookies, or provider credentials.

**Never:** Cross-task grants, process-death replay, automatic redirect handling, browser automation, fallback backends, or context clipping. Do not replace DuckDuckGo without owner input if the live Android flow fails.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| Search and read in one task | Approve search | Send the shown query to the shown backend; read an exact returned URL without a second card. |
| A task pauses after a successful search | Approve a later unrelated call and resume | A read of the exact result still needs no card; no other task inherits that grant. |
| Search paused with later calls queued | Decline | No search or later execution; at most one tool-free reply. |
| An allowed page redirects to a URL outside the task scope | Read the page | Return the new URL without contacting it; a separate `web_read` requires approval showing that exact URL. |
| A URL is known only from page text, a prior task, or a rewritten spelling | Request it | Require an explicit approval; no implicit grant. |

</frozen-after-approval>

## Code Map

- `core/src/main/kotlin/dev/lusalhi/lumynoid/core/{Tool,TaskRunner}.kt`: runner snapshots providers and preserves the registry, prompt, and round in `Continuation`; `PreparedCall` supplies card details. `TaskRequest.input` and `origin` identify the current submission. Interrupted processes are not replayed. `ToolOutcome.sourceUrls` is existing provenance metadata.
- `userland/src/main/kotlin/dev/lusalhi/lumynoid/userland/{UserlandRuntime,CodingTools}.kt`: existing workspace-only providers; retain their behavior.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/{LumynoidApp,ToolCards,MarkdownBubble}.kt`: `AppGraph` assembles tools; `ApprovalCard` already has visible summary fields; `AssistantMarkdown` sends taps to `LinkDialog`. Keep this renderer and dialog.
- `app/src/androidTest/kotlin/dev/lusalhi/lumynoid/app/PreviewNavigationTest.kt`: existing Android instrumentation/UiAutomation pattern. `app/src/test` holds JVM UI-contract tests. App already uses Ktor/OkHttp and declares `INTERNET`.

## Tasks & Acceptance

**Execution:**
- [x] `core/src/main/kotlin/dev/lusalhi/lumynoid/core/{Tool,TaskRunner}.kt` — pass the current task context and human input into the provider snapshot; retain the same task-local web scope across pauses. Migrate provider callers without changing workspace admission or decline handling.
- [x] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/web/` — implement a shared single-hop public HTTP transport, a DuckDuckGo HTML search provider, and paired web tools. Admit only credential-free HTTP(S) destinations and public addresses at connection resolution; disable implicit redirects. Parse HTML locally using an inert parser; handle network errors as unsuccessful tool results. Bind search grants to parsed result URLs, never page links or tool text. On an out-of-scope redirect, stop and return the URL for a separate call. Include the successful read's source URL and instruct the model to cite it using Markdown.
- [x] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/{LumynoidApp,ToolCards}.kt` and `app/src/main/res/values/strings.xml` — register web tools in all chats; show query and destination in the approval summary and exact read URL on read approvals.
- [x] `app/src/test` and `app/src/androidTest` — use a shared controlled web fixture to prove search approval, decline and scope/resume behavior, and real source-link confirmation. Record the no-key owner procedure in `README.md`.

**Acceptance Criteria:**
- Given fixture search metadata omits the answer, when the user approves and the agent reads a result, then the answer uses a fact present only in the HTML body and links the read URL; tapping it displays the full URL before any external open.
- Given an Android install with no optional search backend or search key, when the owner performs search → read → answer → open, then record app version and outcome. A challenge or failure is evidence to bring to the owner, not a fixture substitute or permission to switch defaults.

## Implementation Notes

- `ToolTask` feeds the existing registry snapshot; only the web provider stores the task's URL set. Scope remains in-process and is not recreated from persisted tool results.
- The separate web transport uses cancellable direct OkHttp calls, blocks implicit redirects and retries, and parses HTML locally with jsoup. The shared fixture exercises the same DuckDuckGo parser, web tools, and runner without live HTTP.

## Plan Change Log

## Review Triage Log

Quick review: 2 high, 2 medium, 1 low.

| Finding | Verdict | Route and evidence |
|---|---|---|
| Query serialization | High | Patch. Ktor `URLParser.parseQuery` appends a parsed multi-map, so interleaved duplicate keys no longer reach the approved address verbatim. |
| Markdown URL scope | High | Patch. The first alternative in `humanUrls` accepts the first `)` as a delimiter and can grant an unintended valid URL. |
| Hidden HTTP retry | Medium | Patch. OkHttp's `HTTP_UNAVAILABLE` branch ignores `retryOnConnectionFailure` when `Retry-After` is zero. |
| Search destination label | Low | Patch. `destination` maps to the shell resource whose value is `Output file`. |
| Live Android acceptance | Medium | Owner verification. `adb devices -l` listed no device; an offline fixture cannot show whether the default backend serves results to an installed app. |

All four code findings were fixed before the final verification. The wire regression observes the raw query and request count; the Markdown regression verifies exact-scope behavior. The Android test now also checks the visible query and destination label.

## Design Notes

Keep grants on the web tools from one registry snapshot, not in global providers, model context, or conversation history. Explicit approval authorizes only the requested operation; it does not add a reusable grant. Inspect redirects with an inert response before making any new request.

Reject non-public IP literals and enforce public-address checks on the DNS results returned to the connection layer, not in a separate preflight. Keep Android's existing cleartext policy. Test the production address policy independently of the browser fixture.

## Verification

- Passed: `./gradlew :core:test --tests '*TaskRunnerTest' :app:testDebugUnitTest --tests '*WebBrowsingTest' :app:assembleDebug :app:assembleDebugAndroidTest :app:checkDependencyPolicy` — 57 runner tests and 7 browsing tests, no failures or skips. Both APKs built; release dependency policy passed.
- Not run: `./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=dev.lusalhi.lumynoid.app.WebSourceConfirmationTest` — no connected Android device; instrumentation APK compiled.
- Original DuckDuckGo handset check failed: the owner reported a TLS failure with default DNS and HTTP 202 with `1.1.1.1`.
- 2026-11-29 — Owner reported that search → read → answer → open passed in Lumynoid on their Android handset with default DNS, using Exa. The [keyless debug candidate](../../../plan-keyless-web-search.md) provided for this check was `v0.4.1` (version code `7`), from `a468517b79883b72170fe91fd64373ce1280b095`, SHA-256 `8c76ea523ffd6478804b9d300228fd85af3ce09307455266aafce6d55b5f6e94`.
- Owner confirmed that **Automatic (no API key)** selected Exa; Exa was not pinned manually. This passes the Story 5.1 default-route check. Story 5.6 still requires the signed APK check.
