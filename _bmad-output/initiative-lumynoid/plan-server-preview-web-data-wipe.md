---
title: 'A local server preview never sees an earlier server''s web data, and deleting a chat or project removes it'
type: bugfix
ticket: ''
created: '2026-12-11'
status: built
baseline_revision: '672704e3775369722d0f5e76b2deb16006c43f80'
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

**Problem:** Every server preview (story 11.5) shares one WebView data folder and the origin `http://localhost:<port>`. Opening a different server's preview runs `WebStorage.deleteAllData()` and clears cookies, but a service worker survives that: measured on redroid (WebView 125), a worker registered by an earlier server answered the next server on the same port, even after `clearCache(true)`. The earlier server's data also stays on disk after its chat or project is deleted.

**Approach:** The main process removes the preview's WebView folders on disk while no process uses them: before it opens a preview for a different server than last time, and after a chat or project is deleted. It stops the preview process first and only deletes once it holds WebView's own data lock. If the lock does not free in time, the preview opens with today's in-process clear, so nothing gets worse than now.

## Boundaries & Constraints

**Always:** Only the main process decides, stops the preview process, takes the lock and deletes. It deletes only the preview's two WebView folders. The last previewed process id has one source of truth, written by the main process when it opens a preview. Reopening the same server keeps its data. Deletion and lock waits run off the main thread.

**Never:** Never open `webview_data.lock` inside `:serverpreview` (Java file locks are per process; closing any channel on the file there would drop Chromium's own lock). No WebView profile API (`ProfileStore`): after an abrupt process death the profile list came back empty and recreating the same name found the old worker, so profiles are not reliable here. No change to the other WebView processes (`:preview`, the artifact viewer), their folders or the main process's own WebView folder. No push, no CI APK build.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Different server | Preview of process B opened; last opened was A | Preview process stopped, both folders deleted, B opens with empty web data; an old service worker does not control the page | No error expected |
| Same server again | Preview of A opened; last opened was A | Nothing stopped or deleted; A's data kept | No error expected |
| Lock never frees | Lock still held after the bounded wait | Nothing deleted; the preview opens and runs today's in-process clear | No crash; open continues |
| Chat or project deleted | A delete succeeds | Preview process stopped, both folders deleted, last id forgotten | A failed wipe is ignored; the delete result and its messages are unchanged |
| No preview data yet | Folders missing | Wipe succeeds without error | No error expected |

</frozen-after-approval>

## Code Map

- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/ServerPreview.kt:155-250` -- `ServerPreviewActivity` (runs in `:serverpreview`, manifest `AndroidManifest.xml:38-41`). `onCreate` calls `clearWebDataIfOtherProcess(id)` (241-250): `WebStorage.deleteAllData()` + `CookieManager.removeAllCookies` keyed on its own prefs `server_preview`/`last_process_id`. Replace that decision: the activity runs the clear only when its intent carries a fallback extra set by the main process. `companion.intent(context, processId)` (264-265) builds the launch intent; keep it as the only intent builder.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/MainActivity.kt:277-279` -- the only launch: `onPreviewProcess = { id -> if (viewModel.canPreviewProcess(id)) context.startActivity(ServerPreviewActivity.intent(context, id)) }`. Route it through the new open step (wipe when the id differs, then start).
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/ChatViewModel.kt:657` `deleteProject`, `:753` `deleteConversation` -- call the wipe after a successful delete, off the main thread, ignoring its result.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/LumynoidApp.kt:449-461` -- `webViewDataSuffixFor`: the `:serverpreview` process uses suffix `serverpreview`. Measured on redroid: folders `dataDir/app_webview_serverpreview` and `cacheDir/webview_serverpreview` (lower case); WebView holds `app_webview_serverpreview/webview_data.lock` while that process runs. From the main process, `RandomAccessFile(lock, "rw").channel.tryLock()` returned null while the preview was open and succeeded about 100 ms after `Process.killProcess(pid)`.
- New file `app/src/main/kotlin/dev/lusalhi/lumynoid/app/ServerPreviewData.kt` -- the wipe: find `:serverpreview` among `ActivityManager.runningAppProcesses` (same uid, so `Process.killProcess` works), stop it, retry `tryLock` for about 2 s, then delete both folders recursively while holding the lock, release, return whether it wiped. Make the stop step a parameter so a test can skip it. Also the "last opened id" store in the main process's own SharedPreferences.
- `app/src/androidTest/kotlin/dev/lusalhi/lumynoid/app/` -- instrumented tests run in the main process; `OfflinePreviewWebViewTest.kt` shows the style. `ServerPreviewActivity.intent(...)` + `FLAG_ACTIVITY_NEW_TASK` from the test context starts a real `:serverpreview` process that takes the lock (no server needed: the page shows "not running").

## Tasks & Acceptance

**Execution:**
- [ ] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/ServerPreviewData.kt` -- the wipe and the last-id store, as in the Code Map -- one helper for open and delete.
- [ ] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/MainActivity.kt` -- open a preview through the helper: same id → start; different id → wipe, then start, with the fallback extra when the wipe failed; record the id -- the main process is the only decider.
- [ ] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/ServerPreview.kt` -- drop the activity's own last-id decision; run today's clear only when the fallback extra is set; update the comment above it -- one source of truth.
- [ ] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/ChatViewModel.kt` -- after a successful project or chat delete, wipe and forget the last id -- deleted chats leave no preview data.
- [ ] `app/src/androidTest/kotlin/dev/lusalhi/lumynoid/app/ServerPreviewDataTest.kt` -- with a real preview open: stop step skipped and a short wait → returns false and both folders remain; real stop → returns true, both folders gone, preview process gone. With no folders → returns true.
- [ ] unit test (JVM, `app/src/test/...`) for the open decision if it is a pure function (same id, different id, no last id).

**Acceptance Criteria:**
- Given redroid arm64, when `ServerPreviewDataTest` runs through `am instrument`, then it passes.
- Given the existing app unit tests and `:app:assembleDebug`, when they run, then they pass.
- Given a phone with the new APK, when a page served by one chat's local server registers a service worker and a different server on the same port is then previewed, then the second page is not controlled by the old worker (owner phone check).

## Implementation Notes

Built 2026-12-11. New `ServerPreviewData` (main process): `prepareOpen(id)`, `afterDelete()`, `wipe()`; last id in prefs `server_preview_last`; one global mutex; stop step and lock wait injectable. `MainActivity` opens a preview through `prepareOpen`; `ServerPreviewActivity` runs the old in-process clear only for the fallback extra and not on recreation; `ChatViewModel` wipes after a successful chat or project delete. Folders are deleted cache first, data folder (lock file) last, without following links.

Deviation: the plan said the real preview screen takes the lock without a server. It does not any more: with no server the page shows "not running" and creates no WebView (the old screen only did because its unconditional `WebStorage.getInstance()` started WebView). A debug-only `ServerPreviewLockTestActivity` in `:serverpreview` (`app/src/debug`) holds one WebView for the test.

Found in testing: killing `:serverpreview` while it hosts the visible activity makes Android start the process again for that activity; the test therefore waits for the old pids to die rather than for no process at all. In the app the preview is closed when the wipe runs (another preview is tapped from the chat screen, or a chat is deleted there).

Probes before planning (redroid, WebView 125): a worker registered by server A answered server B on the same port after `WebStorage.deleteAllData()` + cookie clear, and after `clearCache(true)`. `ProfileStore` profiles: a fresh profile name isolates within one process run, but `deleteProfile` refuses a profile used in this process, and after an abrupt restart the profile list was empty and recreating the same name found the old worker.

Verification: `:app:testDebugUnitTest :app:assembleDebug :app:assembleDebugAndroidTest` pass; `ServerPreviewDataTest` OK (4 tests) in 8 runs after the review patches. The end-to-end service-worker check is the owner's phone check.

## Plan Change Log

## Review Triage Log

**Pass 1 (quick lens, omp openai-codex/gpt-6.2-sol high):** 0 high, 1 medium, 7 low, 0 false. Patched 5, rejected 3.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | Two quick taps on two different servers: the second wipe can run while the first preview is still starting, so both can end up on one data folder | low | reject | Real but needs two different preview taps within about two seconds; serialising activity launches would mean waiting for the other process to start (new state and callbacks). |
| 2 | The data folder (with its lock file) is deleted before the cache folder, so a new WebView could lock a fresh lock file while the cache is still being removed; with no data folder the cache goes without any lock | low | patch | Real, direct correction: delete the cache folder first and the data folder (lock file) last. |
| 3 | The new id is recorded before `startActivity`; if the wipe timed out and the composition is cancelled before launch, the next open of that id skips both wipe and fallback | low | reject | Needs a lock timeout and a cancellation in the same window; when the wipe succeeded, skipping is right because the folders are already empty. |
| 4 | The fallback clear runs again when Android recreates the activity (rotation), clearing data the same server wrote since opening | low | patch | Real: the manifest entry has no `configChanges`, so recreation replays the intent. Direct correction: clear only when `savedInstanceState == null`. |
| 5 | The delete-time wipe runs in `viewModelScope` and can be cancelled if the ViewModel is cleared | low | reject | Isolation still holds: the next open of any other id wipes. Only leftover files until then, and only when the app closes within the wipe's ~2 s. |
| 6 | `File.deleteRecursively()` follows directory symlinks, so a link inside a preview folder could make the wipe delete outside the two folders | medium | patch | Real: Kotlin's walk uses `File.isDirectory`, which follows links. Fix: delete with `Files.walkFileTree` without following links, as `EventBlobStore.deleteConversation` does. |
| 7 | `afterDeleteForgetsTheLastServerSoTheNextOpenWipes` cannot tell a wipe from a same-id skip (no folders, both return false) | low | patch | Real: create the data folder before the last `prepareOpen` and assert it is gone. |
| 8 | The process-gone assertion can race ActivityManager's bookkeeping after the lock frees | low | patch | Real flake risk (passed 5 runs so far): poll the process list for a short time instead of checking once. |

## Verification

**Commands:**
- `./gradlew :app:testDebugUnitTest` -- expected: BUILD SUCCESSFUL
- `PATCHELF=<patchelf 0.18> ./gradlew :app:assembleDebug :app:assembleDebugAndroidTest` -- expected: BUILD SUCCESSFUL
- `adb -s 127.0.0.1:5555 install -r -t app/build/outputs/apk/debug/app-debug.apk`, the same for `app/build/outputs/apk/androidTest/debug/app-debug-androidTest.apk`, then `adb -s 127.0.0.1:5555 shell am instrument -w -e class dev.lusalhi.lumynoid.app.ServerPreviewDataTest dev.lusalhi.lumynoid.debug.test/androidx.test.runner.AndroidJUnitRunner` -- expected: OK

**Manual checks (if no CLI):**
- Owner, on the next phone APK: in chat A run a server whose page registers a service worker; open its preview; in chat B run a different server on the same port; its preview shows B's page, not A's. Delete chat A, then check the preview still opens normally.
