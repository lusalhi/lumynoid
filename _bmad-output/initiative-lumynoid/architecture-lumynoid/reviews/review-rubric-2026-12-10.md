---
type: architecture-review
lens: rubric (good-spine checklist), update 2026-12-10
target: _bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md
delta: 'git diff (working tree vs 2c643a3): AD-29 new; AD-2, AD-3, AD-5, AD-6, AD-7, AD-14, AD-18, AD-20, AD-21, AD-22, AD-24, AD-27, AD-28, conventions, capability map, deployment diagram, source tree, Deferred amended'
context:
  - _bmad-output/initiative-lumynoid/initiative-lumynoid.md (R4, R8, R16, C2, C5, C6, C8)
  - _bmad-output/initiative-lumynoid/tickets/epic-shell-bebas/epic-shell-bebas.md
  - _bmad-output/initiative-lumynoid/architecture-lumynoid/.memlog.md (2026-12-10 entries)
  - code: app/src/main/AndroidManifest.xml, LumynoidApp.kt, AgentService.kt, OfflinePreviewWebView.kt; userland/UserlandProcesses.kt, UserlandRuntime.kt, PackageRun.kt, PackagePlans.kt, SkillWorkingCopies.kt; tools/userland/supervisor.c; core/Ports.kt, TaskEvent.kt, Tool.kt, TaskRunner.kt
date: '2026-12-10'
verdict: revise-before-slicing-epic-11
---

# Rubric Review: Architecture Spine Update 2026-12-10 (AD-29, free shell and background processes)

## Verdict

**Revise before slicing Epic 11.** The update has the right shape. It adds one new AD that owns the registry, tools, lifecycle, permission and preview. It amends neighbouring ADs instead of leaving them stale. It decides the FGS type and process death against verified sources (specialUse has no timeout; the supervisor's `PR_SET_PDEATHSIG` plus stdin-pipe close really does kill guests when the app dies). The things the spine says about tasks also hold in the code: `TaskRunner.recoverInterrupted` closes every unfinished task, including `AWAITING_APPROVAL` ones, so no old `shell_package_run` approval can resume after the upgrade.

Three findings change what stories will build, and one of them breaks an epic Done-when check outright:

1. **F1 (critical).** AD-29 places the localhost preview in the `:preview` process. The manifest denies `INTERNET` to that process, so not even a `127.0.0.1` socket can open there.
2. **F2 (high).** The `/skills` working copy and PRoot sessions are keyed by `taskId` in the code. AD-29 never says what a background process sees at `/skills`, and AD-21 still ties the copy to "userland dimatikan".
3. **F3 (high).** Free shell writes into the shared environment root. `HOME=/root`, `/tmp`, fake-root `apt-get`, and `bash -l` rewriting `PATH` all collide with AD-28's swap, its no-cache rule and its PATH invariant.

## Scorecard

| Criterion | Result | Notes |
| --- | --- | --- |
| Fixes the real divergence points for Epic 11 stories, none missed | Partial | Tool names, risk classes, the cap of 5, lifecycle causes and the lock policy are pinned. Not pinned: the allow-all encoding and the UI stop port (F4), `/skills` for background processes (F2), shell HOME/tmp/PATH (F3), output and log-offset semantics (F5), stop reasons (F6) |
| Every amended or new Rule is enforceable and prevents its divergence | Partial | The AD-29 preview rule cannot run as written (F1). AD-28's "Pasang dan hapus adalah satu-satunya mutasi" and "cache tidak dipersist" stop being enforceable under free bash with `-0` (F3). AD-2's "wake lock selama proses latar" conflicts with the 60-minute lock timeout in the code and has no decision behind it (F6) |
| Nothing under Deferred lets two stories diverge | Partial | "deteksi port otomatis" conflicts with "hanya … dimulai dengan `port`". "besaran batas log" is deferred although AD-29 already sets 1 MiB (F7) |
| No contradiction with the codebase or another AD; no stale text | Partial | The codebase contradicts F1 and F2. Stale text remains in the AD-3 and AD-14 Prevents lines, the concurrency and logging conventions, and the Binds lists (F7) |
| Covers R16 and the epic's Done-when | Mostly | Every R16 clause maps to a rule. The Done-when check "pratinjau app membuka `localhost:<port>`" fails because of F1. The R8 wording "izin berakhir saat chat ditutup" differs from AD-29 "proses app mati" (F7) |
| Operational envelope (FGS, notifications, process limits, Android kill) decided or deferred | Partial | FGS type and app-death behaviour are decided. Not decided: the wake lock for long-lived processes, whether there are one or two notifications, the Stop-all intent shape, phantom/system kills and the stop reason, and the root-swap race at `shell_process_start` (F6) |

## Findings

### F1 (critical): the localhost preview cannot run in `:preview`

**Evidence.**
- In `app/src/main/AndroidManifest.xml:25-27` the `:preview` process has `<deny-permission android:name="android.permission.INTERNET" />`. This takes the process out of the inet group, so every AF_INET socket fails, loopback included.
- `LumynoidApp.kt:364` gives `:preview` its own WebView data directory suffix.
- AD-29 says: "WebView di proses `:preview` membuka `http://127.0.0.1:<port>/` … sub-resource internet diizinkan".

**Impact.** The preview story either breaks the epic Done-when check ("pratinjau app membuka `localhost:<port>`") or drops the deny-permission. Dropping it would silently remove the OS-level guarantee that AD-18 file previews depend on. Two stories (file preview and server preview) would then pull the same manifest line in opposite directions. The spine also never says how a WebView in another process learns that the process in the main-process registry has stopped ("Pratinjau ditutup saat prosesnya berhenti").

**Fix (AD-29, Pratinjau server lokal bullet).** Replace "WebView di proses `:preview` membuka" with:
> WebView di proses `:serverpreview` tersendiri (memegang `INTERNET`, `WebView.setDataDirectorySuffix("serverpreview")`), bukan `:preview`; activity-nya `exported=false`, menerima hanya `processId`, dan mengikat diri ke `AgentService` untuk memeriksa bahwa proses itu `RUNNING` milik percakapan pemanggil serta menutup diri saat statusnya berubah. Membuka …

**Fix (AD-18, last bullet).** Append:
> Pratinjau file tetap di proses `:preview` yang menolak `INTERNET` (`deny-permission`); izin itu tidak pernah dilepas untuk pratinjau server lokal.

**Also.** Name the server preview entry point so the card story and the process-list story don't each invent one. For example: "dibuka dari daftar proses latar dan dari kartu `shell_process_start` bila `port` ada".

### F2 (high): `/skills` and session lifetime are keyed by task, but background processes outlive tasks

**Evidence.**
- `SkillWorkingCopies` keeps `<cache>/userland/skills/<taskId>/`. `prepare(taskId)` force-deletes and rebuilds it on every run, and `UserlandRuntime.release` deletes it at task end.
- `UserlandProcesses.active` is keyed by `taskId`, and `release(taskId)` closes every session in it.
- AD-20 says the SHELL path, background processes included, has `/skills/<id>`.
- AD-21 still says the working copy "dibuang saat userland dimatikan (AD-14)".
- AD-29 says nothing about `/skills` for background processes.

**Impact.** Built the obvious way (reuse `launchGuest` and `skills.prepare(taskId)`), a background process loses its `/skills` files at the end of the turn, or loses them on the next `shell_exec` in the same task. If sessions share the `taskId` map, the background process itself is reaped at task release. The background-process story and the shell_exec story will choose differently.

**Fix (AD-29, Registri or Siklus bullet).** Add:
> Sesi proses latar dan registrinya dikunci per `processId`, tidak pernah per `taskId`; rilis sesi tugas (AD-14) tidak menyentuhnya. Proses latar mendapat salinan kerja `/skills` sendiri per `processId`, dibangun saat start dari salinan tak berubah, dibuang saat proses berhenti, dan disapu saat app start bersama salinan per tugas.

**Fix (AD-21, working-copy bullet).** Replace "dibuang saat userland dimatikan (AD-14)" with:
> dibuang saat sesi pemiliknya berakhir: akhir tugas untuk `shell_exec` (AD-14), berhentinya proses untuk proses latar (AD-29)

### F3 (high): free shell writes into the shared environment root, and `bash -l` breaks AD-28's PATH rule

**Evidence.**
- `GlibcGuest.PROOT_OPTIONS = ["-0", "--link2symlink"]` and `HOME=/root`. `PackageRun` uses `root/tmp`, which is inside the environment root.
- The environment mutation `commit()` copies the whole root to a stage and then rename-swaps it. Afterwards it deletes `root.old`.
- AD-20 now says "`bash -lc <command>`".
- Debian's `/etc/profile` unconditionally resets `PATH`, and under `-0`, `id -u` is 0. This drops the `/workspace/.lumynoid/{pip,npm}` prefixes that AD-28 says "`Userland.exec` selalu menyetel".

**Impact.**
- **(a)** Per-workspace pip/npm CLIs vanish from `PATH` in every shell command. This regresses R14 workspace installs.
- **(b)** `npm`/`pip` caches under `/root` and dev-server files under `/tmp` are persisted into the shared environment. That violates AD-28's "cache pip/npm tidak dipersist". These files are also copied into every staging copy. A swap made while a background process runs drops whatever that process wrote to `/tmp` or `/root` after the copy (sockets, pid files, uploads). The AD-29 `[ASSUMPTION]` only covers "PRoot tetap berjalan", not the loss of these files.
- **(c)** Under fake root, `apt-get install` or `pip install --break-system-packages` typed into `shell_exec` mutates the live environment. AD-28's "satu-satunya mutasi" no longer holds. Stories will either try a text-based block (AD-7 forbids text heuristics from lowering risk, and blocks are bypassable anyway) or ignore it.

**Fix (AD-20, first bullet).** Replace "(`bash -lc <command>`)" with:
> (`bash --noprofile --norc -c <command>`; env AD-28 disetel app dan tidak ditimpa profil)

**Fix (AD-29, Lingkungan bullet).** Add:
> `HOME` dan `/tmp` untuk `shell_exec` dan proses latar di-bind ke luar akar lingkungan: `HOME` ke `/workspace/.lumynoid/home`, `/tmp` ke folder sesi di cache yang dihapus saat sesi berakhir. Pertukaran lingkungan karena itu tidak menghapus file kerja proses yang hidup. Perintah shell yang mengubah lingkungan di luar tool pasang/hapus (mis. `apt-get`, `pip --break-system-packages`) tidak diblok (C8); digest keadaan AD-28 membuat rencana yang ada basi, dan perubahan itu tidak dijamin bertahan atau atomik.

**Fix (AD-28, pip/npm per-project bullet).** Change "`Userland.exec` selalu menyetel" to:
> `Userland.exec` dan `Userland.start` selalu menyetel … (tanpa shell login yang menimpanya)

### F4 (high): the allow-all permission and the stop path have no pinned shape

**Evidence.**
- `ApprovalDecision { APPROVE, DENY }` (`Ports.kt:420`).
- `ApprovalResolution` has fixed `@SerialName`s (`TaskEvent.kt:52`).
- AD-29 says calls are recorded "dengan penanda izin" but does not say where that marker lives.
- AD-23 lists the UI's named write ports, and none of them covers user Stop or the process list.
- AD-27 says chat deletion makes "`:userland` menghentikan proses latar", but the stop goes through no named port. `:core` cannot call `:userland` (AD-1).
- `ChatWorkspacePort` is documented as "works without the runtime (any ABI, any process)", so the existing delete path has no handle on the registry.

**Impact.** The card story (UI button), the runner story (grant storage) and the audit/log story will each invent an encoding. The deletion story and the process-list story will each reach into `:userland` in their own way.

**Fix (AD-29, Izin per percakapan bullet).** Append:
> Kartu mengirim `ApprovalDecision.APPROVE_FOR_CONVERSATION`; runner mencatat `ApprovalResolved(decision = approved_for_conversation)` (nilai `@SerialName` baru, AD-19) lalu menyimpan izin. Panggilan berikutnya yang lolos lewat izin tidak memancarkan `ApprovalRequested`; `RequestedToolCall` membawa field nullable `grantEventId` yang merujuk event izin itu (null untuk event lama). Layar chat menampilkan izin aktif dan tombol cabut, yang memanggil `ApprovalPort.revokeConversationGrant(conversationId)`.

**Fix (AD-29, Registri bullet).** Append:
> Akses registri dari `:core` dan UI hanya lewat `BackgroundProcessPort { processes: Flow; stop(processId); stopAll(); stopFor(conversationId); stopForScope(scope) }` yang dideklarasikan di `:core` dan diimplementasikan `:userland`.

**Fix (AD-23, first bullet).** Add `BackgroundProcessPort` (stop and stop-all, AD-29) to the list of UI write ports.

**Fix (AD-27).** Replace "`:userland` menghentikan proses latar chat itu (AD-29)" with:
> `BackgroundProcessPort.stopFor(conversationId)` menghentikan proses latar chat itu (AD-29)

Use `stopForScope` in `ProjectPort.delete`.

### F5 (medium): output bounds and log offsets contradict each other or are undefined

**Evidence.**
- AD-29 says `shell_exec` returns "output penuh di `ToolOutcome` (AD-6)".
- The memlog decision says "batas waktu dan output terbatas seperti shell_package_run".
- The code already bounds output with head and tail (`PackageRunTool.OUTPUT_LIMIT` = 32 KiB + 16 KiB). That itself breaks AD-6's "Tool tidak memotong outputnya sendiri".
- `shell_process_logs(processId, offset?)` reads a 1 MiB log that drops its oldest bytes, and "offset" is undefined (absolute or file-relative, response size, end marker).

**Impact.** The `shell_exec` story will either keep the bound (contradicting AD-29) or remove it (`cat big.log` then puts an unbounded string into an event and the context). The logs story and the agent prompt will disagree on offset arithmetic.

**Fix (AD-29, Tool bullet).** Replace "output penuh di `ToolOutcome` (AD-6)" with:
> output dibatasi kepala 32 KiB dan ekor 16 KiB seperti `shell_package_run` (pengecualian AD-6 untuk output proses; penanda byte yang dibuang tetap ada)

Add:
> `shell_process_logs` memakai offset byte absolut sejak proses mulai; respons memuat paling banyak 32 KiB mulai dari `max(offset, byte tertua yang masih ada)` dan mengembalikan `nextOffset` serta jumlah byte yang sudah dibuang sebelum offset itu.

**Fix (AD-6).** Add:
> Pengecualian: tool eksekusi shell (AD-29) membatasi output proses dengan kepala dan ekor.

### F6 (medium): operational envelope gaps

1. **Wake lock.** AD-2 now says the partial wake lock is held "selama ada … proses latar" with no time limit. `AgentService.WAKE_LOCK_TIMEOUT_MS` is 60 minutes and is never re-acquired while the service stays foreground. A dev server would keep the CPU awake for days, or lose the lock after an hour, depending on which story touches it. **Fix (AD-2):**
   > memegang partial wake lock selama ada tugas `RUNNING`; proses latar hanya menahan FGS, tanpa wake lock (CPU boleh tidur saat layar mati)

   Or make the opposite decision explicitly, with a re-acquire rule.
2. **Notification.** A foreground service has exactly one notification. AD-29 says the `AgentService` notification carries the count and Stop all, while the conventions add a separate `background_process` channel "satu notifikasi untuk semua proses latar". Stories could build one notification or two. **Fix (Notifikasi convention):**
   > `background_process` (low) adalah channel notifikasi FGS `AgentService` yang sama (ID tetap) saat hanya proses latar yang menahan FGS; saat ada tugas, notifikasi itu memakai `task_running` dan tetap menampilkan jumlah proses
3. **Stop-all action.** AD-10 defines only deep-link `PendingIntent`s to an activity. **Fix (AD-29, Bukan tugas bullet):**
   > Aksi Stop semua adalah `PendingIntent` eksplisit `FLAG_IMMUTABLE` ke `AgentService` yang tidak diekspor
4. **System kills and self-exit.** The cap of 5 counts sessions. It does not bound the phantom-process limit of 32 descendants across all apps; `npm run dev` alone is supervisor + proot + bash + npm + node + esbuild. The Siklus bullet lists the causes for stopping, but not "the program exited by itself" or "Android killed it". `STOPPED(reason)` has no reason set, so the registry, list tool, notification and UI stories will each invent one. **Fix (AD-29, Registri bullet):**
   > `STOPPED(reason)` dengan `reason ∈ {EXITED(code), STOPPED_BY_AGENT, STOPPED_BY_USER, CHAT_DELETED, PROJECT_DELETED, KILLED_BY_SYSTEM}`; keluarnya supervisor tanpa permintaan app dicatat `EXITED` atau `KILLED_BY_SYSTEM` dan terlihat di list, log, dan UI

   Add a Deferred row: "Perilaku phantom process killer dan pembunuhan proses ber-CPU tinggi saat layar mati dengan FGS `specialUse` — dibuktikan di HP pada story proses latar".
5. **Root-swap race.** `PackagePlans.commit()` moves `root → root.old` and then `stage → root`, so `root` is briefly missing. A `shell_process_start` that does not take the lock can launch into that gap. **Fix (AD-29, Lingkungan bullet):**
   > `shell_process_start` memegang kunci lingkungan hanya untuk me-resolve akar dan memulai proses, lalu melepasnya
6. **No environment yet.** AD-28 creates the environment only at the first package install. `PackageRun` currently fails with `NO_ROOT` before then. A bash tool that fails until the user installs a package (or that runs on, and dirties, the checksummed base rootfs) is a divergence point between the `shell_exec` and background stories. **Fix (AD-29, Lingkungan bullet):**
   > Bila lingkungan belum ada, `shell_exec` dan `shell_process_start` membuatnya dari rootfs dasar di bawah kunci; keduanya tidak pernah berjalan di rootfs dasar

### F7 (low): stale text, Binds and Deferred consistency

- **AD-3 Prevents** still says "dua userland atau node berjalan paralel … phantom process killer". Background processes now run in parallel with tasks by design. Change it to:
  > dua tugas berjalan paralel …; proses latar AD-29 dibatasi terpisah
- **AD-14 title and Prevents** still say "terikat tugas" and "proses Linux hidup di luar tugas". Change them to:
  > proses Linux hidup di luar tugas tanpa terlihat pengguna (kecuali proses latar AD-29)
- **Concurrency convention** says "pembatalan tugas = pembatalan coroutine + matikan userland". Change it to "matikan sesi userland tugas (bukan proses latar)".
- **Logging convention** says "jejak yang dilihat pengguna hanya event log". Add "dan log proses latar AD-29 (baca-saja)".
- **Binds.** Add `R16, epic-shell-bebas` to the Binds of AD-6, AD-7, AD-21, AD-22, AD-27 and AD-28. Story writers filter ADs by epic, and these rules were amended for Epic 11.
- **Capability map.** Add AD-29 to the R10 row; allow-all is a deliberate weakening of per-call confirmation. Add AD-6, AD-21 and AD-24 to the R16 row.
- **R8 vs AD-29.** R8 says the permission ends "saat chat ditutup atau dihapus"; AD-29 and the epic say "proses app mati atau chat dihapus". Add to the AD-29 Izin bullet:
  > ("chat ditutup" di R8 berarti proses app berhenti; menutup layar chat tidak mencabut izin)

  Or ask the PO to update R8.
- **Deferred.**
  - Drop "besaran batas log", which AD-29 already sets to 1 MiB `[ASSUMPTION]`. Alternatively, reword it as "konfirmasi besaran batas log".
  - Reword "deteksi port otomatis dari log" as "deteksi port otomatis yang mengisi `port` di registri; pratinjau tetap hanya untuk proses dengan `port` terisi". Without this, the preview story and the detection story will disagree on which processes are previewable.
- **Epic ticket** (outside the spine, for the PO). The References section still lists "AD-20, AD-22, AD-28 (usang untuk R16 sampai diperbarui)". Point it to AD-29. The Done-when check "APK debug dari CI" also differs from AD-25's rule that phone tests use release pre-releases; this predates the update but should be reconciled.
- **To verify on the phone, no spine change yet.** Check whether Android 17's local-network protection treats `127.0.0.1` as exempt for WebView, since AD-24 already lists `ACCESS_LOCAL_NETWORK` for LAN hosts.

## R16 and epic Done-when coverage

| Clause | Governing rule | Status |
| --- | --- | --- |
| bash with pipe/`&&` after a card showing the full command; decline runs nothing; output and exit code visible | AD-20, AD-29 Tool/Risiko, AD-7 | Covered; output bound to be settled (F5); PATH breakage (F3) |
| Allow-all in one chat; other chats still card; still logged; ends on app stop or chat delete | AD-7, AD-29 Izin, AD-5 | Covered in intent; encoding and revoke unpinned (F4) |
| `npm run dev` in background survives the turn; agent reads logs next turn | AD-3, AD-14, AD-22, AD-29 | Covered; `/skills` and session keying (F2), `/tmp` and HOME (F3), offsets (F5) |
| Preview opens `localhost:<port>` | AD-18, AD-29 Pratinjau | **Blocked by F1** |
| User sees and stops; deleting chat or project stops the process and its children | AD-24, AD-27, AD-29 Siklus; supervisor `killpg` + subreaper | Covered; port naming (F4) |
| Scheduled tasks get no shell; old `shell_package_run` cards still render | AD-6, AD-10, AD-19, AD-29 | Covered and ratified: scheduled tasks already lacked `shell_package_run` (`PackagePlans.tools(interactive=false)`); `recoverInterrupted` closes stale approvals |
| C5: FGS only while a task or background process runs, with a visible notification | AD-2, AD-22, AD-29 | Covered; wake lock and notification shape (F6) |
| C6: PRoot alive only while needed or while a background process runs | AD-14, AD-29 | Covered |

## What the code already backs up (no change needed)

- App death kills guests: the supervisor sets `PR_SET_PDEATHSIG(SIGKILL)` and `PR_SET_CHILD_SUBREAPER`, kills its process group, and exits when the control pipe closes.
- An atomic environment swap with recovery exists (`commit`/`recover`). Only the race window in F6.5 and the `/tmp` and HOME placement in F3 need rules.
- `ToolContext` already carries `conversationId` and `scope`, so the per-conversation ownership checks in AD-29 can be implemented without changing the contract.
- `specialUse` FGS with a `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` is in place. The subtype text ("Finishes … AI answers") should be widened to mention user-started background programs when Epic 11 ships, because Play-style review reads it, but this is not a spine matter.
