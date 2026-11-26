---
title: 'Story 5.3 — Model mendapat kutipan halaman panjang, log tetap lengkap'
type: feature
ticket: '3'
created: '2026-11-26'
status: built
baseline_revision: 'bf81d33d2bd9d6d4182c37a85eaacfcb1eb30149'
route: oneshot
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

**Problem:** A successful `web_read` sends the entire extracted page to the model. Long reads consume unnecessary context or make the required current turn fail to fit.

**Approach:** Return plain text with the final source URL and an explicit untrusted-content boundary; opt into the existing `TEXT` truncation hint. Keep the complete capture and source metadata in storage. Do not change transport limits, permissions, or trimming behavior for other tools.

- Given a long readable page within the reader limit, when the runner requests the next model reply, then it sends a marked excerpt with the source URL, paired with the original `web_read` call ID.
- Given that same completed read, when the conversation is reopened and the action is opened in Log, then Log shows the source URL and the full captured text, including the tail omitted from the model request.
- Given a short read, when it is sent to the model, then its content is not shortened or marked.

</frozen-after-approval>

## Implementation Notes

One-shot: `WebReader.kt` changes only the successful outcome representation and hint. `ContextAssembler` already projects hints without altering event persistence; `ActionLogScreen` already uses the stored output and sources. Verify the full path with the shared offline fixture, its runner request, and Room and Android Log coverage.

The successful output is now plain text, not a partially sliced JSON document. The shared long fixture covers model request projection and the relaunched Log; the Room test covers byte-for-byte output and source restoration from a reopened database.

Quick-review fixes keep provenance outside the `TEXT` excerpt limit using existing `sourceUrls`. The reader places the body before the title so title length cannot exclude the body from the excerpt.

## Plan Change Log

## Review Triage Log

Quick review: 2 medium, 1 low. All patched.

- Medium — an unbounded title could crowd the body out of the excerpt. The reader now emits the body first; the browsing fixture verifies body projection and full Log output with a 5,000-character title.
- Medium — the text cutoff could split a valid source URL. Model projection now retains the exact URL independently of the excerpt, covered with a source URL longer than the prefix limit.
- Low — the short fixture did not distinguish an unmarked partial read from a complete read. It now compares the entire short model result, including the source and title.

## Verification

- `./gradlew :core:test --tests '*ContextAssemblerTest' :app:testDebugUnitTest --tests '*WebBrowsingTest' --tests '*WebReaderTest' :data:testDebugUnitTest --tests '*PersistenceTest.largeUtf8EventUsesAReferenceOnFirstInsertAndReadsFullyAfterReopen' :app:assembleDebugAndroidTest` — source URLs stay intact, fixture requests retain the call pair and marked excerpt, the log projection and reopened database retain full output and source, and Android instrumentation compiles.
- On an attached device, run `WebSourceConfirmationTest` to verify source confirmation and the tail of the stored read in Log after relaunching MainActivity.

**Results:** 37 JVM tests passed (13 context, 10 browsing, 13 reader, 1 Room reopen); no failures or skips. The Android instrumentation APK built. The device scenario was not run: `adb devices -l` found no attached device.
