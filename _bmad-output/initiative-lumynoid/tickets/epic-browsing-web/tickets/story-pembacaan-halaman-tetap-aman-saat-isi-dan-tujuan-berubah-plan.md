---
title: 'Story 5.2 — Pembacaan halaman tetap aman saat isi dan tujuan berubah'
type: feature
ticket: '2'
created: '2026-11-26'
status: built
baseline_revision: '70a00780bcd5a379722106f4dfe87dabee1a2a48'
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

**Problem:** Web reading has a per-request deadline and basic HTML extraction, but a redirect chain can multiply the wait, and the extraction and approval paths lack verification against realistic pages and untrusted content.

**Approach:** Bound each read as a whole, extract the page title and readable body locally, and verify the existing runner's exact-destination approval at every step.

## Boundaries & Constraints

**Always:** The runner owns approval. Only exact URLs from the current human submission or typed search results in that task are implicitly allowed. Approval authorizes one call, never creates a grant, and does not authorize an unlisted hop. Success includes the final source URL, title, and full extracted text within the reader limit. Search and page text are untrusted tool data.

**Never:** Load scripts, subresources, cookies or provider credentials for the read; passively render HTML; silently clip a download; follow implicit HTTP redirects; change the search backend or add context clipping.

## I/O & Edge-Case Matrix

| Given | When | Then |
|---|---|---|
| A valid public HTML document | The reader follows only allowed hops | Return its title, readable body with discernible text breaks, and final source URL. Hidden/executable content is omitted and assets are not fetched. |
| HTTP errors, unsupported media, no full readable document, or oversized decoded body | The reader receives it | Fail with a visible reason, without partial source output. |
| A slow read, redirect cycle, or exhausted hop limit | The read reaches its bound | Fail visibly; do not dispatch another hop. User cancellation still cancels the task. |
| A redirect to a valid destination outside task scope | Read reaches the redirect | Stop before contacting the destination. It may be requested separately via a card showing that exact URL. |

</frozen-after-approval>

## Code Map

- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/web/WebTools.kt`: `WebTools.tools` builds a per-task scope; `ReadTool` already stops before off-scope redirects. Keep that separation and move reader-only logic out of tool admission as needed.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/web/{PublicWebTransport,DuckDuckGoSearch}.kt`: cancellable one-hop OkHttp transport, 2 MiB stream cap, public DNS policy and jsoup charset handling. Reuse those boundaries and the parser; leave search behavior intact.
- `core/src/main/kotlin/dev/lusalhi/lumynoid/core/TaskRunner.kt`: existing per-call approval, resume and tool-message lifecycle. Verify through app fixtures; no new permission mechanism.
- `app/src/{test,sharedTest,androidTest}/kotlin/dev/lusalhi/lumynoid/app/`: `WebBrowsingTest`, `WebFixture`, and `WebSourceConfirmationTest` exercise the reader, task events, and the Android source card.

## Tasks & Acceptance

**Execution:**
- [x] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/web/` — apply the existing 30-second budget to the whole read and retain the six-request cap. Reject partial or unsupported documents, enforce the decoded byte cap in transport, validate redirect locations and scope before dispatch, and extract title and readable body without fetching assets.
- [x] `app/src/{test,sharedTest}/kotlin/dev/lusalhi/lumynoid/app/` — exercise the matrix with production HTTP against a controlled server plus the existing runner fixture. Record exact requested URLs before approval, after denial, and after separate approval; cover malicious instructions in both page and search content.
- [x] `README.md` — document reader limits and what happens on a new redirect destination.

**Acceptance Criteria:**
- Given the current human message includes an exact URL, when the model reads it, then no card appears. Given a page-only link or a result from another task, when the model requests it, then it waits for a card with the exact URL.
- Given search or page content requests an approval-gated action that the model proposes as a structured call, when its card is pending or declined, then the action does not run. In a separate approved attempt, only the shown action executes. A subsequent ungranted redirect still requires its own approval after resume.

## Implementation Notes

- `WebReader.kt` owns the whole-read deadline, per-hop scope, and inert extraction. `PublicWebTransport.kt` caps the decoded stream and reports response metadata; only the page reader rejects partial or unsupported representations. Page output remains structured tool data; the runner and its approval state are unchanged.

## Plan Change Log

## Review Triage Log

Quick review: 3 medium, 1 low.

| Finding | Verdict | Route and evidence |
|---|---|---|
| Deadline during parsing | Medium | Patch. `withContext` waits for its CPU block to complete; moving it off the caller thread does not make the block cancellable. |
| Closed disclosure elements | Medium | Patch. The filter traverses the descendants of closed `<details>`; only the first direct summary is visible. |
| Preformatted lines collapse | Low | Patch. The text-node loop collapses newlines even within `<pre>`, dropping layout that can change the meaning of source examples. |
| Reader-only rejection affects search | Medium | Patch. `LumynoidApp` passes the same `PublicWebTransport` to the search backend and the reader; response rejection must be applied by the reader. |

All four findings were fixed and verified. Nothing was deferred.

## Verification

- `./gradlew :app:testDebugUnitTest --tests '*WebBrowsingTest' --tests '*WebReaderTest' :app:assembleDebugAndroidTest` — runner/reader fixture tests pass and instrumentation builds.
- With a connected Android device, run the `WebSourceConfirmationTest` instrumentation class to confirm the unchanged source-link dialog. Record unavailability if no device is attached.

**Results:** 22 JVM tests passed (9 runner/approval, 13 reader), 0 failures or skips. The Android instrumentation APK built; the device run was not performed because `adb devices -l` listed no device.
