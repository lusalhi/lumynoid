---
title: 'User opens a local server in the app preview'
type: feature
ticket: '5'
created: '2026-12-11'
status: done
baseline_revision: 'bbb530da0a027f28e4d4db5868b438e1541dedb3'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md#ad-29--shell-bebas-dan-proses-latar'
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md#ad-18--preview-adalah-sandbox-offline'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** A dev server the agent starts (11.2) runs, but the user cannot see it: the only preview is the offline file preview, which has no network.

**Approach:** From the process list, a RUNNING process of the open chat that declared a port opens `http://localhost:<port>/` in a WebView. The WebView runs in a new `:serverpreview` process that holds `INTERNET`, while `:preview` keeps denying it. The preview closes when its process stops (AD-29, AD-18).

## Boundaries & Constraints

**Always:**
- Main process checks before launching: the process belongs to the open chat, is RUNNING, and has a port. Pure helper, unit-tested.
- `ServerPreviewActivity`: `exported=false`, `android:process=":serverpreview"`, intent extra is only `processId`.
- It gets the port from the main process through a non-exported `ContentProvider.call` that answers only for a RUNNING process with a port. That provider never builds the userland runtime: if it is not started, the answer is "not running".
- Manifest `<process android:process=":serverpreview" />` has no `deny-permission`. Provider authority `${applicationId}.serverpreview`, built in code from `context.packageName`. `:preview` keeps its `INTERNET` deny.
- `LumynoidApp.onCreate` calls `WebView.setDataDirectorySuffix("serverpreview")` in that process on every supported API (minSdk 29). It is not behind the `SDK_INT >= 30` check that guards `:preview`; that check moves to `>= 28` too, so two WebView processes never share one data dir. Neither `onCreate` nor the activity touches `graph`, so no sweep runs there; start sweeps stay main-process only.
- `res/xml/network_security_config.xml` (main): base cleartext false; `domain-config` cleartext true for `localhost` and `127.0.0.1` only. Set on `<application>`. The debug overlay is removed; the main config covers its `127.0.0.1`.
- WebView settings:
  - JavaScript on, DOM storage on.
  - File and content access off.
  - No `addJavascriptInterface`, no multiple windows, no download or file-chooser handler.
  - Internet sub-resources allowed.
- Navigation rule, a pure tested function using `java.net.URI` (JVM tests have no `android.net.Uri`): a top-level URL is allowed only for `http`/`https` with host `localhost` or `127.0.0.1`, case-insensitive, no user-info.
  - `shouldOverrideUrlLoading` blocks anything else and never hands it to another app.
  - `shouldInterceptRequest` returns an empty 403 for a main-frame request that fails the rule.
- Close on stop: the main process watches the registry. When a process leaves RUNNING or disappears, it sends a broadcast with `setPackage(packageName)` and the `processId`. The activity registers it with `RECEIVER_NOT_EXPORTED`, then asks the provider once more. If the process is not running, it finishes, which covers a stop before registration. It asks again in `onResume` and on Reload, which covers a dead main process (no broadcast comes). The "which ids ended" diff is a pure tested function.
- UI:
  - Process row: a "Preview" `SmallPill` before Stop, only when the check passes.
  - Preview screen: `PreviewTopBar` titled `localhost:<port>` with Close and a Reload action.
  - "This server is not running" via `PreviewUnavailable` when the provider says no.
  - Back goes back in WebView history first.
  - Existing Monochrome + Pink components and `Motion.kt`; English strings only.

**Never:**
- No `INTERNET` for `:preview`, no change to the offline file preview or `PreviewCard` (AD-10).
- No `ACCESS_LOCAL_NETWORK`, no JS bridge, no preview for another chat's process or a process without a port.
- No preview from scheduled tasks, no new port in `:core`.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Open | RUNNING, port 5173, open chat's | `localhost:5173` loads, CDN assets load | none |
| No port | RUNNING, port null | no Preview pill | none |
| Ended | EXITED / STOPPED | no Preview pill; provider answers null | "not running" screen |
| Other chat | process of chat B, check from chat A | refused | none |
| External link | click to `https://example.com` | not opened, stays on page | none |
| Redirect out | localhost 302 to external | main-frame request blocked | empty 403 |
| Stop while open | user/agent stops the process | preview closes | none |
| Stop before open | stopped between check and receiver | re-ask finds not running; closes | none |
| Runtime not started | provider called with no userland | null, runtime not created | "not running" screen |
| Main process died | preview open, app process killed | on resume or Reload the provider call restarts the main process and answers null | preview closes |
| File preview | old HTML artifact preview | still offline in `:preview` | as today |

</frozen-after-approval>

## Code Map

- `app/src/main/AndroidManifest.xml` -- the `<processes>` block (`:preview` deny) and the `ArtifactHtmlActivity` declaration are the pattern. Add the process, the activity, the provider (`exported=false`, main process) and `android:networkSecurityConfig`.
- `app/src/debug/AndroidManifest.xml`, `app/src/debug/res/xml/debug_network_security_config.xml` -- remove the attribute and the file, or the merger conflicts.
- `app/.../LumynoidApp.kt:422-432` -- `onCreate` sets the `:preview` suffix; add `:serverpreview`.
- `app/.../LumynoidApp.kt:~103` -- `userland by lazy`: keep a `Lazy` handle, like `runnerHandle`, so the provider can read processes only if the runtime exists. `syncProcessStateSummary` (:112) is the collector pattern for the close-on-stop broadcast. Main process only.
- `app/.../ArtifactHtmlActivity.kt` -- pattern for the activity: `attachBaseContext` theme override, `LumynoidTheme`, `PreviewTopBar`, `PreviewUnavailable`, `PreviewContentCard`, and WebView `onRelease = destroy`. Not its socket-denied check.
- `app/.../OfflinePreviewWebView.kt` -- the existing WebView factory, for style only. Do not change it.
- `app/.../ArtifactPreviewScreen.kt:144,167,179` -- `PreviewTopBar(path, onClose, action)`, `PreviewContentCard`, `PreviewUnavailable`.
- `app/.../BackgroundProcessList.kt` -- `ProcessRow` (Stop pill at :~197), `canStopProcess` and `processesOf`: add `serverPreviewPort(all, chatId, processId): Int?` and `runningServerPort(all, processId): Int?` beside them.
- `app/.../ChatViewModel.kt:262-264,792` -- `allProcesses`, `chatProcesses` and `stopProcess`. `Screens.kt:201` and `MainActivity.kt:276` pass the sheet callbacks; add `onPreviewProcess`.
- `app/src/main/res/values/strings.xml:551+` -- the preview strings; add server preview strings.
- Cleartext to `localhost`/`127.0.0.1` is now allowed app-wide in release (AD-29 accepts this). `PublicWebTransport` stays https-only with public addresses. A custom provider base URL of `http://localhost:<port>` (`ProviderAdmin.withScheme` keeps a given scheme) now works in release, as it already did in debug.
- `app/src/androidTest/.../PreviewNavigationTest.kt` -- the offline preview test against a `127.0.0.1` server. It must keep passing; the debug config already allowed that host.
- Tests: `app/src/test/.../BackgroundProcessListTest.kt` (helpers) and a new `ServerPreviewTest.kt` (navigation rule, ended-ids diff).

## Tasks & Acceptance

**Execution:**
- [x] `AndroidManifest.xml` (main and debug), `res/xml/network_security_config.xml` -- process, activity, provider, cleartext config; drop the debug overlay.
- [x] `LumynoidApp.kt` -- suffix, `userland` handle, provider lookup helper, close-on-stop broadcaster.
- [x] New `ServerPreview.kt` -- `ServerPreviewActivity`, `ServerPreviewProvider`, the WebView factory, `isLoopbackNavigation(url)`, intent and broadcast constants.
- [x] `BackgroundProcessList.kt`, `Screens.kt`, `MainActivity.kt`, `ChatViewModel.kt`, `strings.xml` -- the check helpers, the Preview pill and the launch.
- [x] Tests: every matrix row that can run on the JVM:
  - ownership and status checks: open chat's, no port, ended, other chat;
  - the navigation rule: localhost, 127.0.0.1, `HTTP://LOCALHOST:5173/`, external, `file:`, `intent:`, `javascript:`, `localhost.evil.com`, `127.0.0.1.evil.com`, `http://localhost@evil.com/`, `http://localhost.:5173/` (refused);
  - the ended-ids diff: a process leaving RUNNING and a process vanishing are both reported, a still-running one is not.

**Acceptance Criteria:**
- Given a dev server the agent started with a port, when the user taps Preview, then the page opens in the app and the offline file preview still has no network.
- Given the build, when the unit tests, the 3 debug APK builds and verify-apk run, then they pass.

## Implementation Notes

- New `ServerPreview.kt` holds the activity, the provider, the WebView factory, `isLoopbackNavigation`, `endedProcessIds` and the broadcast helpers. The provider reaches `AppGraph.runningServerPortOf`, which returns null unless the `userlandHandle` `Lazy` is initialized.
- `LumynoidApp.userland` is now a getter over `userlandHandle`; the close-on-stop collector (`announceEndedProcesses`) starts with the runtime, main process only. The WebView suffix lookup is the pure `webViewDataSuffixFor`, called under `SDK_INT >= P` (28); minSdk is 29, so lint may call that check obsolete.
- The activity registers its receiver before its first ask, so a stop before that ask is a null answer ("not running" screen) and a stop after it is the broadcast. `onResume` and Reload re-ask and finish on null.
- `shouldOverrideUrlLoading` applies the loopback rule to main-frame requests only; sub-frame navigations are left to the WebView.
- `PreviewUnavailable` got an optional `title` (default unchanged) for the server wording. Added `ic_lucide_rotate_cw` for Reload.
- `CrashReportTest.mainManifestDeclaresOneSafeFileProvider` asserted exactly one provider; it now expects the file provider plus the nonexported `ServerPreviewProvider`.
- All previews share one WebView data folder and the origin `http://localhost:<port>`, so the activity clears web storage and cookies before its first WebView when the process id differs from the last one previewed (kept in the `server_preview` SharedPreferences of `:serverpreview`); reopening the same process keeps its data. A commit-time guard in `doUpdateVisitedHistory` stops a page that left loopback through a POST redirect and reloads the server's page.
- Not run: `PreviewNavigationTest` (no device) and the owner phone checks.

## Plan Change Log

## Review Triage Log

Quick lens: omp openai-codex/gpt-6.2-sol (high), loop 0. 6 findings: 2 patched, 4 rejected.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | Launch check reads the rendered `ChatState`, not live sources | low | reject | The check uses the same snapshot the sheet shows the user, so the id and chat match what was tapped. A process that stopped in between is caught by the provider's RUNNING check. The fix needs a second live read path. |
| 2 | Close broadcast missed when the collector never saw a RUNNING snapshot | low | reject | It needs the UI to see RUNNING (same flow) and the tap to land while the conflated collector still lags. `onResume` and Reload re-ask anyway. The fix needs a second source of truth. |
| 3 | Stop before receiver registration shows "not running" instead of finishing | false | reject | A first null answer shows the "not running" screen, as in the Ended and Runtime-not-started rows. No page of a stopped server stays open, which is the harm the Stop-before-open row guards against. |
| 4 | POST navigation with a 307/308 redirect leaves loopback at top level | medium | patch | Android skips `shouldOverrideUrlLoading` for POST, and `shouldInterceptRequest` misses redirects, so AD-29's top-level block can be bypassed. Fix: a commit-time guard that stops loading and returns to `localhost:<port>`. |
| 5 | Previews on a reused port share storage across chats | medium | patch | One data folder and one origin (`localhost:5173`, Vite's default) mean chat B's preview sees chat A's localStorage, cookies and service workers. Fix: clear web data when the previewed process changes. |
| 6 | Top bar title is "Preview", with the address as subtitle | low | reject | `PreviewTopBar` shows the address in the same slot the file preview uses for its path. Cosmetic, consistent with the file preview. |

## Design Notes

The activity gets only `processId` (AD-29). The port comes from the main process at open time. The same call, made after the receiver is registered, closes the race where a process stops between the tap and the receiver: a stop then is caught either by the broadcast or by the re-ask. The main process is the only owner of the registry, and `:serverpreview` stays free of the graph, of Room and of the runtime.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: all pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success.
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.

**Manual checks:**
- Owner phone check at the end of Epic 11 (CI debug APK):
  - A Vite dev server the agent started opens in the preview and loads CDN assets.
  - A link to an outside site does not open that page.
  - Stopping the process closes the preview.
  - The old HTML file preview stays offline.

**Result (2026-12-11):** the owner ran these checks on the CI debug APK from run 48708412245 and reported that they pass. No per-check details were recorded.
