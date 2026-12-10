---
type: review
lens: adversary
target: _bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md
delta: AD-29 baru + amandemen AD-2/3/5/6/7/14/18/20/21/22/24/27/28 (working tree, 2026-12-10)
epic: _bmad-output/initiative-lumynoid/tickets/epic-shell-bebas/epic-shell-bebas.md
date: 2026-12-10
verdict: not ready to slice. 3 HIGH holes (two contradict current code), 4 MEDIUM, 6 LOW
---

# Adversary review: AD-29 "Shell bebas dan proses latar"

The method: for each hole, find two stories (or one story against existing code) that each follow every AD word for word but still build things that do not fit together. Every hole below cites code where code settles the question. Line numbers are from the working tree on 2026-12-10.

Planned stories used here: S1 is `shell_exec` with a card per command, replacing `shell_package_run`. S2 is the grant "Allow all commands in this chat". S3 is background processes (start/logs/list/stop), the FGS, and stop on delete. S4 is the local server preview. S5 is the sweep.

## Verdict

The spine is not ready to slice. Three holes are HIGH. Two of them contradict code that already exists, so a builder who follows the spine runs straight into the code. All three can be fixed with spine wording; none needs a new decision from the owner, except H1 if the owner wants to keep the single `:preview` process.

---

## H1 (HIGH): server preview cannot run in `:preview`, which denies INTERNET

**Evidence.** `app/src/main/AndroidManifest.xml:25-27` declares `<process android:process=":preview"><deny-permission android:name="android.permission.INTERNET" /></process>`, and `ArtifactHtmlActivity` runs in `:preview` (line 33). Without INTERNET a process cannot create sockets at all, and that includes loopback `127.0.0.1`. AD-29 says: "WebView di proses `:preview` membuka `http://127.0.0.1:<port>/` … sub-resource internet diizinkan".

**Two implementations, both following the spine:**
- **S4-A** keeps AD-29's process name and removes `<deny-permission>` from `:preview` so the WebView can connect. File preview (AD-18) then loses its operating-system-level network denial, and AD-18 never says that denial was optional. All that stays is `setBlockNetworkLoads` plus the interceptor.
- **S4-B** keeps AD-18's hardening and puts the server preview in a new process. That breaks AD-29's literal "di proses `:preview`".

**Second problem in the same rule.** The rule "Pratinjau ditutup saat prosesnya berhenti" and the rule that only a `RUNNING` process owned by the conversation can be previewed both need the registry. The registry lives in memory in `:userland`, in the main process (AD-29, Registri). `ArtifactHtmlActivity` today receives only intent extras (`CONVERSATION`, `RESULT`, lines 89-90). The spine does not say how a preview in another process learns that a process stopped. So S3 can expose only a `Flow` in the main process, while S4 needs IPC. S4 will then either poll the port, which is wrong once the port is reused, or invent a broadcast or binder that S3 never planned for.

**Fix wording (AD-29, Pratinjau server lokal):**
> Pratinjau server lokal berjalan di proses terpisah `:localpreview` yang memiliki INTERNET; `:preview` tetap `deny-permission INTERNET` untuk pratinjau file (AD-18). Proses utama memeriksa kepemilikan dan status `RUNNING` sebelum membuka activity, lalu mengirim `{conversationId, processId, port}` sebagai extra. Penutupan saat proses berhenti memakai satu mekanisme milik `:app`: broadcast eksplisit ber-package (non-exported) dari proses utama berisi `processId`. Activity juga menutup diri bila proses utama mati.

Add to AD-18's last bullet: "…pratinjau file tidak pernah memuat jaringan **dan tetap berjalan di proses tanpa INTERNET**."

---

## H2 (HIGH): task-keyed primitives kill a background process or pull `/skills` out from under it

**Evidence.**
- `UserlandProcesses.start(taskId, …)` keeps sessions in `active[taskId]`, and `release(taskId)` closes every one of them (`userland/.../UserlandProcesses.kt:135-174`).
- `UserlandRuntime.release(context)` calls `processes.release(context.taskId)` and then `skillCopies.release(context.taskId)` (`UserlandRuntime.kt:75-82`).
- `TaskRunner.execute` calls `toolSessions.release(task.context)` in a `finally` block after every slice, including the slice that parks the task at `AWAITING_APPROVAL` (`TaskRunner.kt:354`).
- `startGlibcGuest` always registers sessions under `context.taskId` (`UserlandRuntime.kt:163`).
- `PackageRunTool` binds `/skills` from `skills.prepare(context.taskId)` (`PackageRun.kt` `run`), and `SkillWorkingCopies` keeps one copy per task at `<root>/<taskId>/` and deletes it on release.

**Two implementations, both following the spine:**
- **S3-A** reuses `startGlibcGuest(context, …)` for `shell_process_start`, because AD-14 says "memakai profil yang sama lewat `Userland.start`". The dev server is then killed at the end of the turn, or as soon as the next card parks the task. That breaks Done-when #3.
- **S3-B** gives processes their own key, but still binds `/skills/<id>` from the task's working copy, because AD-21 says the working copy is built "saat userland dinyalakan" and does not say whose. When the task ends, `SkillWorkingCopies.release(taskId)` deletes the directory, so a watcher or a skill script inside the server gets ENOENT. Making the copy outlive the task breaks AD-21's "dibuang saat userland dimatikan (AD-14)". AD-14 says the process has "sesi PRoot sendiri" but says nothing about the bind sources.

**Fix wording.**
- AD-29, Siklus: "Sesi proses latar dikunci oleh `processId`, tidak pernah masuk peta sesi tugas, dan tidak dilepas oleh `ToolSessionRelease` atau `TaskRunner.cancel`. Tiap proses latar mendapat salinan kerja skill sendiri (AD-21) yang dibangun saat start dan dibuang saat proses berhenti; sapuan saat start app membersihkan sisanya."
- AD-21: replace "dibuang saat userland dimatikan (AD-14)" with "dibuang saat sesi pemiliknya berakhir: sesi userland tugas (AD-14) atau proses latar (AD-29)".

---

## H3 (HIGH): the grant's event shape is undefined, so S1, S2 and the action log disagree

**Evidence.**
- `ApprovalDecision { APPROVE, DENY }` (`core/Ports.kt:420`).
- `ApprovalResolution { APPROVED, DENIED, EXPIRED, CANCELLED }` (`TaskEvent.kt:52`).
- `ToolCallRequested` is one event per batch with `calls: List<RequestedToolCall>` and `deniedCallIds` (`TaskEvent.kt:123-133`), and it is appended before the round runs (`TaskRunner.kt:806-814`).
- The action log shows "Allowed" only when `approvalResolution == APPROVED` (`ActionLogScreen.kt:160`; `ChatRows.kt:119-139`).
- A decoder that meets an unknown enum value throws instead of falling back to `Unknown`. `defaultDeserializer` covers only subtype discriminators (`TaskEvent.kt:235-245`).

**Where the builds clash:**
1. **How the decision is stored.**
   - S2-A adds `ApprovalResolution.APPROVED_FOR_CHAT`. Every `when` and `==` check in `ChatRows`, `ToolCards` and `ActionLogScreen` then falls through, so the call shows no "Allowed" mark.
   - S2-B keeps `APPROVED` and adds a field.
   - Both are "valid".
2. **Where the per-call marker goes.** AD-29 says "tercatat sebagai `ToolCallRequested` dan `ToolResult` dengan penanda izin".
   - S2-A puts `grantedCallIds` on `ToolCallRequested`, like `deniedCallIds`.
   - That event is written before the round runs. If the grant is given at call 1's card in a batch `[shell_exec c1, web_read c2 (EGRESS), shell_exec c3]`, c3 runs under the grant, but its `ToolCallRequested` was already stored without a marker. The log then shows c3 as a DESTRUCTIVE call that ran with no approval and no marker.
   - S2-B puts the marker on `ToolResult`. A mixed batch cannot carry the marker at batch level.
3. **Who decides the extra button.**
   - The S1/S2 UI shows "Allow all" based on key `card.shell.exec` or the tool name.
   - Or the runner decides and stores that in `ToolApproval`.
   - If the UI decides, it can offer a grant that the runner will not honor, or it can offer one on old events.
4. **The class under the grant.** S1 may add text heuristics that raise the class, for example `curl` raised to EGRESS (AD-7 allows raising).
   - S2-A checks only the tool name, so an EGRESS-raised command runs without a card.
   - S2-B also requires `risk == DESTRUCTIVE`, so the card still appears.
   - AD-7 does not order the classes and does not say whether the grant covers EGRESS. Neither AD says the grant never covers `DENIED`.
5. **Whether the act of granting is recorded.**
   - "Tidak pernah dipersist" can be read as "do not record that the grant was given".
   - Under that reading, the action log (R9) cannot explain why commands ran without a card from 10:03 onward.

**Fix wording (AD-29, Izin per percakapan, replacing the second sentence):**
> Runner menandai `ToolApproval.chatGrantOffered = true` hanya untuk `shell_exec`/`shell_process_start` dari tugas non-`SCHEDULED`; kartu menampilkan tombol hanya dari field ini. `ApprovalPort.resolve` menerima `ApprovalDecision.APPROVE_FOR_CHAT`; runner menolaknya bila `chatGrantOffered` false. `ApprovalResolved` tetap `APPROVED` dengan field `chatGrant: Boolean = false` (enum tidak bertambah). Pemberian izin adalah event `ApprovalResolved` itu; yang tidak dipersist hanya *status* izin. Panggilan yang lolos karena izin dicatat per panggilan: `RequestedToolCall.coveredByChatGrant` tidak dipakai; penandanya `ToolResult.viaChatGrant = true`, ditetapkan saat runner memeriksa izin tepat sebelum `execute` (bukan saat batch dicatat). Izin menggantikan hanya `ApprovalRequested` untuk dua tool itu pada kelas apa pun **kecuali `DENIED`**, termasuk kelas yang dinaikkan heuristik teks.

Also add to AD-10: "Proyeksi log aksi menampilkan `viaChatGrant` sebagai 'Allowed (chat permission)'."

---

## M1 (MEDIUM): delete path. Stop has no bound inside the gate, there are two triggering paths, and UI Stop has no port

**Evidence.**
- `RoomConversationPort.delete` runs `deleteOwnedData` inside `runner.deleteWhenIdle`, which holds `admissionLock` under `NonCancellable` (`Repositories.kt:283-294`, `TaskRunner.kt:302-313`).
- `Session.close()` calls `process.waitFor()` with no bound (`UserlandProcesses.kt:114-121`).
- `RoomProjectPort.delete` marks `DELETING` inside the gate and then calls `conversations.deleteOwnedData(chatId)` per chat outside it, bypassing `runner.deleteWhenIdle` (`Repositories.kt:187-217`).
- AD-23 lists the ports the UI may write through, and none of them stops a process.

**Where the builds clash:**
- **Hang inside the gate.** S3 hooks the stop into `deleteOwnedData`, as AD-27 says ("di dalam gerbang serial"). If PRoot hangs in uninterruptible sleep, every `submit` in the app blocks, scheduled alarm handoffs included, until the process exits.
- **Two paths, one hook.**
  - S2 clears the grant in `runner.deleteWhenIdle`, the obvious place, since the runner owns the grant (AD-5).
  - S3 stops processes in `deleteOwnedData`.
  - Deleting a project goes only through `deleteOwnedData`, so grants for that project's chats are never cleared. That is harmless only because UUIDv7 IDs are never reused, and Done-when #2 cannot be tested for project delete.
  - If S3 instead hooks into `deleteWhenIdle`, processes in project chats never stop when the project is deleted, which breaks Done-when #4.
- **Key mismatch.** S3-A stops by `conversationId` per chat. S3-B stops by `WorkspaceScope.Project(workspaceId)` before the chat loop. AD-27 says "dihentikan lebih dulu" but not first relative to what, nor by which key.
- **UI Stop.**
  - S3 in the chat screen calls the `:userland` registry directly from `:app`, which AD-23 does not allow.
  - S3 in the notification uses a `PendingIntent` to `AgentService`, and AD-10 allows notification `PendingIntent`s only to "satu activity".

**Fix wording.**
- AD-29, Siklus: "Menghentikan proses = SIGTERM ke grup, lalu SIGKILL setelah `PROCESS_STOP_GRACE` (5 dtk) `[ASSUMPTION]`; pemanggil tidak menunggu lebih dari batas itu. Di dalam gerbang AD-27 hanya status registri yang dipindah ke `STOPPED(DELETED)` dan sinyal dikirim; reaping berjalan di luar gerbang."
- AD-27: "Penghentian proses latar dan pencabutan izin shell untuk satu percakapan dipanggil dari satu fungsi pembersih per percakapan (`deleteOwnedData`), dipakai oleh hapus chat dan hapus proyek; hapus proyek juga menghentikan semua proses ber-scope `Project(workspaceId)` sebelum menghapus data chat mana pun."
- AD-23: add "`BackgroundProcessPort {observe(): Flow, stop(processId), stopAll()}` dideklarasikan `:core`, diimplementasikan `:userland`".
- AD-10: "Notifikasi proses latar boleh membawa satu aksi Stop semua (PendingIntent eksplisit ke `AgentService`); tidak ada aksi lain."

---

## M2 (MEDIUM): natural exit is not in the lifecycle, which breaks the count, the FGS and log access

**Evidence.** AD-29's Siklus lists the stop triggers: `shell_process_stop`, user Stop, delete, and app death. A process that exits on its own (a `npm run build` that finishes, a dev server that crashes) is not on that list. The Registri bullet gives only `RUNNING | STOPPED(reason)` and says nothing about how long a `STOPPED` entry is kept. `shell_process_logs(offset?)` reads a log that "membuang bagian terlama".

**Where the builds clash:**
- **Exit handling.** S3-A updates status only when something stops the process explicitly. A server that crashed then still counts toward the cap of 5 and keeps the FGS up forever. S3-B removes the entry on exit, so in the next turn the model cannot read the crash log, which breaks Done-when #3 when the server fails.
- **Log offsets.** A builder of the UI log snippet (AD-24) and the builder of the tool can choose different offset meanings: a byte position in the file, which shifts when old data is dropped, or a byte count since the process started.

**Fix wording (AD-29, Registri):**
> Status `RUNNING | EXITED(code) | STOPPED(reason ∈ {TOOL, USER, DELETED})`. Exit alami dicatat supervisor sebagai `EXITED`. Hanya `RUNNING` dihitung terhadap batas 5 dan menahan FGS. Entri non-`RUNNING` beserta log-nya disimpan sampai percakapannya dihapus atau app mati, paling banyak 20 per percakapan (terlama dibuang). `offset` adalah jumlah byte sejak proses mulai; respons membawa `nextOffset` dan `droppedBefore`.

---

## M3 (MEDIUM): background processes write into the environment root that installs swap out

**Evidence.**
- Inside the guest, `/tmp` is `root/tmp` of the environment root (`PackageRun.kt` `run`: `root.resolve("tmp")`).
- The base guest environment sets `HOME=/root` (`PackagePlans.kt:47`), which is also inside the environment root.
- Mutation copies the environment to staging and renames it over `root` (`PackagePlans.kt:419`, `:598`).
- AD-28 and AD-29 let processes keep running through the swap without the lock.

**Where the builds clash:**
- S3 runs a process with `HOME` and `/tmp` in the environment root, which matches the PRoot profile AD-14 requires. Anything it writes there between the staging copy and the swap is lost without warning: pip, npm and Jupyter caches, sockets, sqlite files under `~`.
- Staging copies also pick up the process's growing `/tmp`.
- S1, using free bash, can run `pip install --prefix /usr/local` or `npm i -g` directly. This is still under the lock, but it happens outside the install tool. AD-28 says "satu-satunya mutasi" but has no way to enforce it. A background process can do the same thing without the lock, racing the swap.

**Fix wording.**
- AD-28: "`/tmp` dan `HOME` tamu untuk `shell_exec` dan proses latar adalah bind dari folder host per sesi (bukan bagian akar lingkungan) dan tidak ikut salinan staging. Perubahan akar lingkungan oleh perintah bebas tidak didukung dan bisa hilang saat mutasi berikutnya; kartu `shell_exec` tidak menjanjikan sebaliknya."
- AD-29, Lingkungan: add "file yang ditulis proses latar ke akar lingkungan dapat hilang saat pertukaran".

---

## M4 (MEDIUM): a cap of 5 sessions does not prevent hitting the 32-child limit

AD-29's Prevents says it stops "proses melampaui batas proses anak Android", but the cap counts PRoot sessions. One dev server session is the supervisor, `proot`, `sh`, `npm`, `node` and esbuild or watcher workers, roughly 5 to 8 OS processes. Five sessions plus one `shell_exec` can pass the phantom process limit of 32 (AD-3's Prevents).

- S3-A counts sessions, which is the literal rule.
- S3-B counts OS descendants. It would refuse a second start that the model expects to succeed.

**Fix wording:** "Batas 5 adalah batas sesi; jumlah proses OS diukur di HP pada story proses latar dan batas diturunkan bila 5 server dev + satu `shell_exec` melewati 32 `[ASSUMPTION]`."

---

## Lower-severity holes

- **L1. Loopback address family.** Vite binds to `localhost`, and in Debian glibc that often resolves to `::1` first, so a preview hard-wired to `127.0.0.1` fails. Fix: "pratinjau membuka `http://localhost:<port>/`; network security config mengizinkan cleartext untuk `localhost`, `127.0.0.1`, `::1`."
- **L2. Duplicate or detected ports.** Two chats can both declare `port=3000`, and chat B's preview would then show chat A's server. The deferred item "deteksi port otomatis dari log" makes it unclear whether `port?` holds the declared or the detected port. Fix: "start menolak `port` yang sudah dideklarasikan proses `RUNNING` lain; `port?` di registri hanya nilai deklarasi; deteksi, bila ada, ditampilkan terpisah dan tidak membuka pratinjau tanpa konfirmasi."
- **L3. Cancel semantics.** The Consistency Convention "pembatalan tugas = pembatalan coroutine + matikan userland" can be read as killing processes too. If `cancel` arrives during `shell_process_start` after the spawn but before the `ToolResult`, a process is left in the registry with no result recorded. Fix: "…+ matikan sesi userland tugas; proses latar tidak (AD-29). Pembatalan saat `shell_process_start` sebelum `ToolResult` tercatat menghentikan proses yang baru dimulai."
- **L4. Wake lock against "tanpa batas waktu".** `AgentService` takes the wake lock with `WAKE_LOCK_TIMEOUT_MS = 1h` and does not take it again while it is already in the foreground (`AgentService.kt:113,133-138,193`). So "memegang partial wake lock selama … proses latar" (AD-2) silently stops after an hour. The alternative, a forgotten dev server keeping the CPU awake forever, is a product decision. Fix: state whether background processes alone hold the wake lock. Suggested wording: "proses latar saja menahan FGS tanpa wake lock".
- **L5. FGS notification identity.** AD-29 says the FGS notification shows the process count and Stop all. The conventions define separate `task_running` and `background_process` channels, but there is one `NOTIFICATION_ID`. S3 and the existing task notification can each claim the FGS notification. Fix: "Satu notifikasi FGS; channel `background_process` dipakai saat tidak ada tugas `RUNNING`, selain itu `task_running` dengan baris jumlah proses."
- **L6. Sweep leftover.** `ContextAssembler.capture(…, canRunSkillScripts = PACKAGE_RUN in registry)` (`TaskRunner.kt:759`) silently turns false when S1 stops registering `shell_package_run`, so skill-script guidance disappears from the prompt. S1's acceptance should name it.
- **L7. AD-10 and the preview card.** AD-10 says a `PreviewCard` is rendered only from typed events, but a server preview is opened from the registry list, not from an event. Add: "pratinjau server lokal dibuka dari daftar proses, bukan dari `PreviewCard`."

## Attacks checked and found closed

- **A process start racing a chat delete through the AD-27 gate.** `shell_process_start` runs only inside a task, so the conversation is in `pendingConversations` and `deleteWhenIdle` refuses (`TaskRunner.kt:308-313`).
- **Two starts racing the cap of 5.** Starts come only from tool calls of the single `RUNNING` task, and those calls run in sequence (AD-3; `runToolRound`). User Stop only lowers the count. It becomes a real race only if a future UI "Start" is added, which AD-24 forbids.
- **Deleting a project while a task is `RUNNING`.** Refused at `Repositories.kt:198-202` while any chat of the project is pending. Processes left over from earlier tasks are covered by M1.
- **Mutation racing `shell_exec`.** Both take the environment lock (`PackagePlans.withInstalledRoot`, `:478`). Mutation and `shell_process_start` cannot overlap either, because both are tool calls of the one `RUNNING` task.
- **The grant and scheduled tasks.** `SCHEDULED` snapshots never contain `shell_exec` or `shell_process_*` (AD-6), so a grant on a schedule's result conversation cannot reach a scheduled run.
- **The grant and approval resume after a restart.** AD-22 closes unfinished tasks as `INTERRUPTED` at start, and the grant lives only in memory, so a grant cannot outlive the approval it was given on.
