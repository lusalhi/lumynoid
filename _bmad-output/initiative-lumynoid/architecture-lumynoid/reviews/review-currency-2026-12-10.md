# Currency review: AD-29 (free shell + background processes) and its amendments

- **Reviewer role:** currency check (platform claims against current sources)
- **Date:** 2026-12-10
- **Input:** `git diff -- architecture-lumynoid.md` (uncommitted; adds AD-29, amends AD-2, AD-3, AD-7, AD-14, AD-20, AD-22, AD-27, AD-28, conventions)
- **App profile assumed:** compileSdk/targetSdk 37, minSdk 29, arm64-v8a, PRoot userland, `AgentService` FGS `specialUse` in the main process
- **Method:** developer.android.com docs plus AOSP source on `android17-release` (frameworks/base, packages/modules/Connectivity) and Chromium `main`, fetched 2026-12-10

## Verdict

**Mostly current. Two claims the delta relies on need a correction or a qualifier, and two platform constraints the delta does not mention need a line in the spine.** None of them blocks AD-29. The loopback preview design holds on Android 17: local network protection does not cover 127.0.0.1, and Android 17 even permits cleartext to localhost by default. The phantom-process claim ("32 child") is correct, but the spine reads it as a guarantee it does not give. The Android 17 memory limiter and the Play wake-lock vital both now apply to the "background process keeps FGS + wake lock alive with no time limit" rule.

## Claim-by-claim

### 1. FGS `specialUse` has no timeout (AD-2, AD-29 "FGS `specialUse`, tanpa timeout"): **CONFIRMED**

- The FGS timeout page says the Android 15+ limit "currently ... only applies to `dataSync` and `mediaProcessing`": 6 hours in 24, tracked per type, reset when the user brings the app to the foreground. `shortService` has its own limit of about 3 minutes. `specialUse` is not on the list.
- The `specialUse` section of the service-types page has no runtime prerequisite and no time limit. It requires the `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` `<property>` in the manifest, and the use case is reviewed in Play Console.
- Android 16 (all-apps and targetSdk 36 pages) changes nothing for FGS types. Its only FGS-related item is that JobScheduler jobs running alongside an FGS now count against job quota, which doesn't apply here.
- Android 17 (all-apps and targetSdk 37 pages): the only FGS-related change is background audio hardening, where targetSdk 37 audio from the background needs a WIU-capable FGS. It doesn't apply here because Lumynoid plays no audio. I found no new `specialUse` restriction.
- Play policy: `specialUse` is allowed "in limited scenarios" and is subject to review. The Play Console FGS declaration (description, user impact, video) applies. This isn't a platform blocker, but the AD-29 dev-server use case widens what reviewers will see.

**Wording:** the claim is correct. Optional precision: "`specialUse` tidak termasuk tipe ber-timeout Android 15+ (hanya `dataSync`, `mediaProcessing`, `shortService`)".

### 2. Phantom process killer (AD-3 "phantom process killer (32 child)", AD-29 Prevents "proses melampaui batas proses anak Android"): **CONFIRMED, BUT THE SPINE OVER-READS IT (MEDIUM)**

Verified in AOSP `android17-release` (`PhantomProcessList.java`, `ActivityManagerConstants.java`, `ActivityManagerService.checkExcessivePowerUsage`). The code is unchanged in substance from android15-release and android16-release:

- `DEFAULT_MAX_PHANTOM_PROCESSES = 32`. Phantoms are found by reading the `cgroup.procs` of each app process's cgroup, so the count covers every descendant of every app process **on the whole device**, not per app. The feature flag `settings_enable_monitor_phantom_procs` still defaults to `true`; the developer option "Disable child process restrictions" (Android 14+) turns it off.
- **Trim above 32:** phantoms are sorted by their parent app process's current oom_adj. The worst adj goes first, and among equal adj the *oldest* goes first (`a.mKnownSince < b.mKnownSince ? 1 : -1`, killed from the tail). The kill uses `killProcessGroup`. **There is no FGS exemption from the cap.** An FGS parent (perceptible adj) only means our children are trimmed after cached apps' children.
- **Excessive-CPU kill:** this runs only for parent processes whose `setProcState >= PROCESS_STATE_HOME`, i.e. home, last-activity or cached. While `AgentService` keeps the main process in `FOREGROUND_SERVICE` state, our phantoms are **not** checked for CPU. When the check does fire on a phantom, `killPhantomProcessGroupLocked` also kills the parent app process.

**Implications for AD-29:**

- (a) "Paling banyak 5 proses `RUNNING`" bounds *sessions*, not processes. Each PRoot session is at least the `proot` tracer plus a process tree, e.g. `bash → npm → node → esbuild/vite workers`, so 5 dev servers plus one `shell_exec` can approach 32 by themselves. Other apps' phantoms (Termux and the like) count too.
- (b) The trim kills the **oldest** phantom first, which is most likely the long-running dev server. The registry must detect the death and mark it `STOPPED(reason)`. It must not assume the process is alive until `shell_process_stop`.
- (c) The CPU-kill immunity holds only while the FGS is up in the **same process** that forked PRoot. This already holds (AD-2 hosts both in the main process), so make it an explicit invariant.

**Proposed spine wording (AD-29 Siklus / Bukan tugas):**

> Phantom process killer (AOSP 12–17) tetap aktif: batas 32 proses anak untuk seluruh perangkat, bukan per app, dan dipangkas mulai induk dengan oom_adj terburuk lalu yang tertua. FGS tidak membebaskan dari batas ini; FGS hanya membebaskan dari kill CPU berlebih, dan itu pun hanya bila PRoot di-fork dari proses yang sama dengan `AgentService`. Batas 5 proses latar menghitung sesi, bukan proses. Registri wajib mendeteksi kematian proses yang tidak diminta (exit/signal) dan mencatat `STOPPED(KILLED_BY_SYSTEM)`. Story proses latar mengukur jumlah proses per sesi dev server umum di HP.

In AD-3 Prevents, "(32 child)" should read "(32 proses anak seluruh perangkat)".

### 3. WebView loading `http://127.0.0.1:<port>` and local network protection (AD-29 "Pratinjau server lokal", AD-14 permission allowlist): **CONFIRMED, WITH ONE CORRECTION (LOW)**

**Local network protection does not cover loopback:**

- The LNP definition page lists only 169.254/16, 100.64/10, 10/8, 172.16/12, 192.168/16, IPv6 link-local and directly-connected routes on broadcast-capable interfaces (Wi-Fi, Ethernet), plus multicast and broadcast. Loopback is not listed.
- The AOSP implementation agrees. `NetworkStackConstants.IPV4_LOCAL_PREFIXES` (Connectivity staticlibs, android17-release) lists exactly 169.254/16, 100.64/10, 10/8, 172.16/12 and 192.168/16. 127.0.0.0/8 is absent, and `ConnectivityService.isPrefixLocal` filters IPv4 prefixes against that list. `addLocalAddressesToBpfMap` adds prefixes per network interface from each network's LinkProperties, so `lo` is never a managed network. In the BPF program `netd.c`, `is_local_net_access_allowed` returns *allowed* when no map entry matches.
- WebView traffic "inherit[s] permission state from the host app", so the WebView itself gets no extra restriction.
- The new Android 17 loopback check ("Block cross profile loopback traffic", all apps) blocks only **cross-profile** loopback. `uids_have_loopback_permissions` returns true for the same profile, and `should_block_loopback_access` returns early when the sender uid equals the receiver uid. Our `:preview` WebView and the PRoot server run under the same app uid, so they are unaffected.
- `ACCESS_LOCAL_NETWORK` stays correct for LAN hosts only (AD-14). It is **not** needed for the preview. Do not request it for the preview.

**Cleartext:**

- WebView honours per-host Network Security Config cleartext rules for apps targeting O+. Chromium's `URLRequestHttpJob` checks `android::IsCleartextPermitted(host)`, which calls `NetworkSecurityPolicy.isCleartextTrafficPermitted(host)`, and WebView turns this check on via `AwContentBrowserClient::set_check_cleartext_permitted`. A `<domain-config cleartextTrafficPermitted="true"><domain>127.0.0.1</domain></domain-config>` therefore works for WebView. The host is matched as a literal string, so add `localhost` (and `[::1]` if used) as separate `<domain>` entries.
- **Correction:** on **Android 17+**, NSC includes an *implicit* localhost configuration when none is defined. It allows cleartext, enforces no CT and no pinning, and applies to `localhost`, `ip6-localhost`, and any numeric IP where `InetAddress.isLoopback()` is true. Because minSdk is 29, the explicit domain-config is still **required for API 29–36 devices**. On 37+ it is redundant but harmless. Separately, Android 17 announces a future deprecation of `usesCleartextTraffic`, so the spine is right to use NSC and should keep it that way.

**Top-level navigation block (`[ASSUMPTION]`):** `WebViewClient.shouldOverrideUrlLoading` "is not called for POST requests" or for `loadUrl()`-initiated loads, and redirects reach `shouldInterceptRequest` only for the initial URL. A page that form-POSTs to an external origin therefore escapes a block implemented only in `shouldOverrideUrlLoading`. Pair it with a `shouldInterceptRequest` check: if `request.isForMainFrame` and the host is not loopback, return an empty/403 response. The spine allows internet sub-resources, and this check leaves them untouched.

**Proposed spine wording (AD-29 Pratinjau server lokal):**

> …cleartext hanya untuk `127.0.0.1`/`localhost` lewat `domain-config` eksplisit di network security config (wajib untuk API 29–36; Android 17 menambah konfigurasi localhost implisit yang setara). Loopback tidak termasuk local network protection Android 17, sehingga pratinjau tidak memakai `ACCESS_LOCAL_NETWORK`. Navigasi top-level keluar loopback diblok di `shouldOverrideUrlLoading` **dan** di `shouldInterceptRequest` untuk request main-frame (POST tidak melewati `shouldOverrideUrlLoading`).

**Related note (security, platform-derived):** LNP also gates *incoming* LAN connections for targetSdk 37 apps without the permission. A dev server bound to `0.0.0.0` is therefore not reachable from the LAN on Android 17 unless the user granted `ACCESS_LOCAL_NETWORK` for a LAN provider host. On Android 15 and 16 it **is** reachable. Consider an AD-29 line: "proses latar dengan `port` diminta bind ke 127.0.0.1; app tidak menjamin isolasi LAN di bawah Android 17."

### 4. WebView in `android:process=":preview"` loading loopback served by a PRoot process forked from the main process: **CONFIRMED (no platform barrier); two integration notes**

- Loopback sockets are not tied to a process. Every process of the app runs as the same uid in the same profile, so the Android 17 cross-profile loopback check passes (sender uid == receiver uid → return false), and LNP does not apply (see 3). WebView network requests go through the network service inside the `:preview` app process under the app uid; the sandboxed renderer does not open sockets itself.
- `setDataDirectorySuffix`: since Android 9, apps "cannot share a single WebView data directory among multiple processes". If WebView is used in more than one process (AD-18 preview in main, AD-29 preview in `:preview`), each additional process must call `WebView.setDataDirectorySuffix()` (or androidx `ProcessGlobalConfig`) **before** any WebView use in that process. Cookies and storage are not shared between processes, which suits this isolation. If the main process never creates a WebView, calling `WebView.disableWebView()` in the main process enforces that.
- Integration note (not a platform claim): `Application.onCreate` runs again in `:preview`, so the composition root (Room, `AgentService` binding, sweeps "saat app start", AD-29 log sweep, AD-22 interrupted-task closing) must skip non-main processes. Otherwise opening a preview would run the app-start sweeps a second time, possibly while background processes are alive.

## Claims the delta does not make but now needs (new with AD-29)

### 5. Android 17 memory limiter counts PRoot children against the main process (**HIGH, verify on device**)

- Android 17 (all apps) adds per-app memory limits. AOSP `MemoryLimiter.md` (android17-release) says it uses cgroup v2 `memory.high` and `memory.swap.max` per app process. The `FOREGROUND_SERVICE` process state gets the **Not-visible** limit (examples in the doc: 3 GiB on ≥10 GB devices, 4 GiB on ≥14 GB devices; the test default is 2 GiB). When anon+swap exceeds high+swap.max, "30s later the process will be killed". `ApplicationExitInfo` reports `REASON_MEMORY_LIMITER` (QPR2) or `REASON_OTHER` with `MemoryLimiter:AnonSwap`. The limiter is active only when the vendor ships `/vendor/etc/memory-limiter-config.xml`.
- PRoot children live in the main process's cgroup; this is how the phantom list finds them. Their memory therefore very likely counts against the **main app process's** limit. Several `node` dev servers in the background could get the whole app, `AgentService` included, killed. This is inference from the cgroup layout, so mark it `[ASSUMPTION]` and verify it with `am memory-limiter status` on an Android 17 phone.
- **Proposed wording (AD-29 Siklus):** "Proses latar berbagi batas memori Android 17 milik proses utama (cgroup yang sama); kelebihan membuat seluruh app dibunuh. App membaca `ApplicationExitInfo` saat start dan memberi tahu pengguna bila alasan `MemoryLimiter`. `[ASSUMPTION]` dibuktikan di HP." Optionally, consider moving the PRoot supervisor plus a second FGS into its own process (e.g. `:shell`) so that a memory kill does not take the UI and runner down. That is a design choice for the architect, not a currency fix.

### 6. Partial wake lock held for as long as a background process lives (AD-2 amendment): **MEDIUM, owner decision (Play vitals vs. screen-off progress)**

- The AD-2 delta now holds a partial wake lock "selama ada tugas `RUNNING` atau proses latar", and AD-29 sets "Tidak ada batas waktu".
- The Android vitals page, quoted verbatim: it reports excessive use "when **all of the partial wake locks**, added together, run for 2 or more hours in a 24-hour period", and it "tracks wake lock duration only if the wake lock is held when the app is in the background **or is running a foreground service**". It "exempts wake locks created by audio, location, and JobScheduler user-initiated APIs"; `specialUse` FGS is not exempt. If excessive wake locks occur in more than 5 % of sessions over 28 days, "it can affect your app's visibility on Play". Since 2026-03-01 Play applies store-listing warnings and discovery exclusion (Android Developers Blog, March 2026).
- **This is a trade-off, not a wording fix.** AD-29 covers *any* background process: dev servers, but also builds, scripts, bots and long installs. An FGS alone does not keep the CPU awake, so without a partial wake lock those jobs pause when the screen turns off.
  - **Option A, keep the wake lock as in the delta:** background jobs make progress with the screen off. Cost: any session with ≥2 h of background processes counts as excessive in Play vitals.
  - **Option B, no wake lock for background processes:** dev servers lose nothing, since nobody reaches them with the screen off and LAN access is blocked on Android 17 anyway. Long jobs pause until the screen comes back on.
  - **Option C:** wake lock only while a background process is not marked as a server (no `port`), or with a user-visible cap. This adds rules.
- **Proposed spine action:** record the choice explicitly in AD-2 or AD-29. For example, for Option B: "Proses latar menjaga FGS tetap hidup tetapi tidak memegang wake lock; pekerjaan latar berhenti sementara saat layar mati (keputusan pemilik, biaya Play vitals dihindari)." For Option A: "…termasuk biaya metrik excessive partial wake lock Play vitals (keputusan pemilik)."

## Minor

- **FGS notification:** since Android 14 users can dismiss FGS notifications, and the Task Manager "Stop" in the notification shade force-stops the whole app. AD-29 already lists "matinya proses app" as a stop cause and keeps Stop in the chat screen, which is fine. Stop must not exist only in the notification.

## Sources

- FGS timeouts: https://developer.android.com/develop/background-work/services/fgs/timeout
- FGS types (`specialUse`, `shortService`, `dataSync`, `mediaProcessing`): https://developer.android.com/develop/background-work/services/fgs/service-types
- Play FGS requirements: https://support.google.com/googleplay/android-developer/answer/13392821
- Android 17 behavior changes (targetSdk 37): https://developer.android.com/about/versions/17/behavior-changes-17
- Android 17 behavior changes (all apps; memory limits, cross-profile loopback, `usesCleartextTraffic` deprecation plan): https://developer.android.com/about/versions/17/behavior-changes-all
- Android 16 behavior changes: https://developer.android.com/about/versions/16/behavior-changes-16 , https://developer.android.com/about/versions/16/behavior-changes-all
- Local network permission: https://developer.android.com/privacy-and-security/local-network-permission
- Local network definition: https://developer.android.com/privacy-and-security/local-network-definition
- Network security config (cleartext opt-in, Android 17 implicit localhost config): https://developer.android.com/privacy-and-security/security-config
- Android 9 WebView data directory per process: https://developer.android.com/about/versions/pie/android-9.0-changes-28
- WebViewClient (`shouldOverrideUrlLoading` not called for POST or `loadUrl`; `shouldInterceptRequest`): https://developer.android.com/reference/android/webkit/WebViewClient
- Excessive partial wake locks vital: https://developer.android.com/topic/performance/vitals/wakelock ; enforcement: https://android-developers.googleblog.com/2026/03/battery-technical-quality-enforcement.html
- AOSP phantom killer: https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/PhantomProcessList.java ; constants: …/ActivityManagerConstants.java ; CPU check: …/ActivityManagerService.java (`checkExcessivePowerUsage`)
- AOSP memory limiter: https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/MemoryLimiter.md
- AOSP LNP IPv4 prefix list: https://android.googlesource.com/platform/packages/modules/Connectivity/+/refs/heads/android17-release/staticlibs/framework/com/android/net/module/util/NetworkStackConstants.java
- AOSP LNP and loopback BPF: https://android.googlesource.com/platform/packages/modules/Connectivity/+/refs/heads/android17-release/bpf/progs/netd.c ; https://android.googlesource.com/platform/packages/modules/Connectivity/+/refs/heads/android17-release/service/src/com/android/server/ConnectivityService.java
- Chromium per-host cleartext in WebView: https://chromium.googlesource.com/chromium/src/+/refs/heads/main/net/url_request/url_request_http_job.cc ; https://chromium.googlesource.com/chromium/src/+/refs/heads/main/net/android/java/src/org/chromium/net/AndroidNetworkLibrary.java ; https://chromium.googlesource.com/chromium/src/+/refs/heads/main/android_webview/browser/aw_content_browser_client.cc
- Phantom killer background (versions, developer option): https://github.com/agnostic-apollo/Android-Docs/blob/master/en/docs/apps/processes/phantom-cached-and-empty-processes.md
