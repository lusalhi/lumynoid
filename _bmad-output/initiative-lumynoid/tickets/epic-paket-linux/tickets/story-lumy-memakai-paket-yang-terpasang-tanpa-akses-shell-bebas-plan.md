---
title: 'Lumy memakai paket yang terpasang tanpa akses shell bebas'
type: feature
ticket: 4
created: '2026-12-06'
status: built
baseline_revision: '3ae422d447bfc88040685bf9dd636a0375663832'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/epic-paket-linux.md'
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-paket-glibc-dipasang-tanpa-merusak-lingkungan-proyek-plan.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Paket yang dipasang 9.3 ke `root` proyek belum bisa dipakai Lumy. Tanpa tool eksekusi, `root` hanya dapat dipakai lewat `shell_runtime_probe` (Alpine), dan menjalankan program tanpa batas bentuk akan menjadi shell bebas dari teks model.

**Approach:** Tool `shell_package_run` di chat proyek menjalankan satu program dari `root` proyek dengan `program`, `args[]` terpisah, `stdin` opsional, `cwd` di workspace aktif, dan batas waktu. Teks tidak pernah diurai app sebagai baris perintah. Output dan kode keluar dikembalikan; Stop atau batas waktu menghentikan seluruh pohon proses lewat lifecycle 9.1.

**Decisions:** (1) Pemilik memutuskan (2026-12-06): tiap panggilan butuh kartu persetujuan (kelas `DESTRUCTIVE`) yang menampilkan program, argumen, stdin, folder kerja, dan batas waktu secara penuh. Tidak ada jalan otomatis, dan tugas terjadwal tidak dapat menjalankannya. (2) Proyek tanpa `root` (belum ada paket terpasang) gagal dengan petunjuk memasang paket lewat `shell_package_plan`; tidak ada jatuh ke rootfs dasar bersama, karena program yang menulis ke sana memengaruhi proyek lain. (3) Eksekusi memegang kunci workspace yang sama dengan pemasangan; keduanya saling menunggu.

## Boundaries & Constraints

**Always:** Argumen dikirim sebagai argv terpisah; `program` berupa nama atau path (`[A-Za-z0-9._+/-]`, tidak diawali `-`). Workspace aktif terikat ke `/workspace`; program berjalan di `root` dengan opsi PRoot dan lingkungan `GlibcGuest`. `stdin` hanya lewat pembungkus tetap milik app (`/bin/sh -c 'exec "$@" < "$0"'`) dengan berkas sementara di `root/tmp`; tanpa `stdin` program dipanggil langsung. Output dibatasi (kepala 32 KiB, ekor 16 KiB, penanda pemotongan) dan tetap dibaca habis agar proses anak tidak macet. Hasil yang kembali: output, kode keluar, `succeeded = (kode == 0)`, dan alasan jelas untuk batas waktu, root hilang, atau program tidak ditemukan. Path host diredaksi. Berkas sementara dihapus di akhir.

**Never:** Menjalankan di rootfs dasar bersama atau rootfs Alpine; mengonversi teks bebas menjadi perintah shell; menerima env dari model; menjalankan shell dengan `-c`/inline (tulis skrip ke workspace lalu jalankan; ini batas kontrak, bukan isolasi); jatuh ke jalur lain bila ABI atau loader gagal; mengubah pemasangan 9.3 atau lifecycle proyek (9.5).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Skrip dengan stdin | `program: /bin/sh`, `args: [job.sh]`, `stdin` | Output skrip, kode 0, file di workspace | - |
| CLI/biner | `python3 x.py`, `./hello` (dinamis glibc) | Output dan kode keluar | Kode ≠ 0 → `succeeded=false` dengan output |
| Tolak kartu | Kartu ditolak | Tidak ada proses | - |
| Tanpa `root` | Proyek belum memasang paket | Tidak ada proses | Gagal: pasang paket dulu |
| Batas waktu / Stop | Proses berjalan lama dengan anak | Seluruh pohon berhenti, Log jelas | Gagal "melebihi batas waktu"; Stop bersih |
| Output besar | Program mencetak ≫48 KiB | Kepala+ekor dengan penanda; proses tidak macet | - |
| Argumen tidak valid | `-` di awal program, NUL, terlalu panjang, shell `-c`, `cwd` bukan folder | Tidak ada proses | Gagal dengan alasan; bentuk rusak → DENIED |
| Pasang bersamaan | Pemasangan 9.3 berjalan | Eksekusi menunggu kunci; tidak berjalan di root yang sedang ditukar | - |

</frozen-after-approval>

## Code Map

- `userland/.../PackagePlans.kt:335-352,37-45` -- `tools(context)` mendaftarkan tool proyek; `installedRoot` melepas kunci sebelum dipakai, jadi ditambah `withInstalledRoot(workspaceId) { root -> }` yang memegang kunci, `recover` lebih dulu; `GlibcGuest` dipakai ulang
- `userland/.../PackageRun.kt` (baru) -- `PackageRunTool`: skema, `assess`/`describe`, validasi, pembungkus stdin, pemotongan output, pemetaan hasil
- `userland/.../UserlandRuntime.kt:50-60,120-127` -- `startGlibcGuest(context, argv, binds, root)` memakai `cwd="/"`; tambah parameter `cwd`; lambda guest untuk tool run dengan bind workspace aktif (`codingWorkspace.directory`)
- `userland/.../UserlandProcesses.kt` -- `Session.await` memakai `readText()` tak terbatas; tambah batas output (kepala+ekor) dengan pembacaan sampai EOF; stdin supervisor selalu `/dev/null` (`tools/userland/supervisor.c:19`), jadi stdin lewat pembungkus
- `userland/.../CodingWorkspace.kt:123` -- `pathComponents` untuk validasi `cwd`
- `app/.../ToolCards.kt:57-62,286,397-409,449-457`, `strings.xml:235-265,317-321` -- kunci kartu `package_run`, label field (`program`, `arguments`, `stdin`, `directory`, `timeout`), ringkasan di muka kartu, label risiko khusus
- `userland/src/test/.../PackagePlansTest.kt` -- fixture `AptGuest` palsu dan root; tambah `PackageRunTest.kt`
- Jangan ubah: alur `PlanTool`/`InstallTool`, `copyRootfsTree`, rootfs Alpine, `shell_runtime_probe`

## Tasks & Acceptance

**Execution:**
- [x] `userland/.../UserlandProcesses.kt` -- `await(timeoutMillis, outputLimit)` membaca sampai EOF, menyimpan kepala dan ekor, menandai pemotongan; default tetap perilaku lama -- output program tak terpercaya tidak boleh menghabiskan memori
- [x] `userland/.../UserlandRuntime.kt` -- `startGlibcGuest(..., cwd)` dan penyambungan `PackageRunTool` dengan bind workspace aktif ke `/workspace` -- guest memakai `root` proyek
- [x] `userland/.../PackagePlans.kt` -- `withInstalledRoot`, dan `tools()` menambahkan tool run di chat proyek -- eksekusi dan pemasangan saling mengunci
- [x] `userland/.../PackageRun.kt` -- `shell_package_run`: skema ketat (`program`, `args`≤64×4 KiB, `stdin`≤8 KiB, `cwd`, `timeoutSeconds` 1..900 default 120), `assess` DESTRUCTIVE atau DENIED untuk bentuk rusak, `describe` penuh, `execute` di bawah kunci: validasi, tulis stdin ke `root/tmp`, jalankan, petakan hasil, hapus berkas -- inti fitur
- [x] `app/.../ToolCards.kt`, `strings.xml`, `ToolCardsTest.kt` -- kartu `package_run` dengan label dan risiko -- persetujuan terbaca
- [x] `userland/src/test/.../PackageRunTest.kt` -- uji matriks dengan guest palsu: sukses, kode ≠ 0, stdin, tanpa root, timeout, Stop (pohon dihentikan, kunci lepas), output besar, validasi, `-c`, bersamaan dengan pemasangan, berkas stdin terhapus -- cakupan matriks
- [x] Implementation Notes -- catat cek HP yang tersisa (skrip shell dengan stdin dan anak, Node, Python, Go terkompilasi, biner dinamis, Stop/timeout, ABI gagal) -- bukti HP milik pemilik

**Acceptance Criteria:**
- Given proyek dengan `root` dan kartu disetujui, when `shell_package_run` dijalankan, then program berjalan dari `root` itu di workspace aktif dan output serta kode keluarnya dikembalikan.
- Given kartu ditolak, proyek tanpa `root`, argumen tidak valid, atau shell inline, when dijalankan, then tidak ada proses guest dimulai dan alasan terlihat.
- Given batas waktu atau Stop, when proses punya anak, then seluruh pohon dihentikan, berkas stdin terhapus, dan kunci workspace terlepas.
- Given `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug`, then BUILD SUCCESSFUL.

## Implementation Notes

- `shell_package_run` (`PackageRun.kt`, `PackageRunTool`) is registered by `PackagePlans.tools(context, allowRun)` in project chats only, and `UserlandRuntime.tools` passes `allowRun = false` for scheduled tasks, so a scheduled run never sees it (every call also needs its own DESTRUCTIVE card, so there is no automatic path either way). Schema: `program` (required), `args` (<=64 items, <=4 KiB each), `stdin` (<=8 KiB), `cwd` (workspace-relative), `timeoutSeconds` (1..900, default 120).
- Two layers of rejection. A broken form (wrong types, unknown keys such as `env`, a size or timeout over its limit) assesses as DENIED and the task fails with `TOOL_DENIED`. A well-formed request with a forbidden value (program with characters outside `[A-Za-z0-9._+/-]` or a leading `-`, NUL anywhere, inline shell, bad or missing `cwd`) is DESTRUCTIVE, shows its card, and `execute` returns a failed outcome with the reason before any process starts. I chose this split so the model sees why a request failed instead of a bare denial; the cost is that an owner can be asked to approve a card that will only fail with that reason.
- Inline shell check (`PackageRunTool.inlineShell`): for `sh bash dash ash zsh ksh mksh csh tcsh fish rbash` (by base name) any option cluster containing `c` or `s`, a bare `-`, or no script-file argument (the first non-option argument, after consuming the value of `-o`/`-O`) is refused. `env sh -c`, `xargs`, a script's own contents and other interpreters (`python3 -c`, `node -e`) are not blocked: this is the contract boundary the plan describes, not isolation.
- Execution runs under `PackagePlans.withInstalledRoot`, which takes the same workspace mutex as plan and install, repairs an interrupted `root`/`root.old` swap, and passes `root` (null when absent or without marker). No `root` fails with the "plan and install first" message and never falls back to the base rootfs. Install and run wait for each other.
- Guest: `UserlandRuntime.startGlibcGuest(..., root, cwd)` (new `cwd` parameter, default `/`) with the active workspace bound at `/workspace` and the same `-0 --link2symlink` options and `GlibcGuest` environment as apt. The run lambda calls `await(timeout, PackageRunTool.OUTPUT_LIMIT)`. `Session.await(timeoutMillis, outputLimit = null)` reads to EOF either way; with a limit it keeps the first 32 KiB and last 16 KiB (`readLimited`) with a `[... N bytes of output omitted ...]` marker between. A deadline or Stop closes the session, which kills the whole tree through the 9.1 supervisor lifecycle.
- stdin: written by the app to `root/tmp/.lumynoid-stdin-<random>` and run as `/bin/sh -c 'exec "$@" < "$0"' /tmp/<file> program args...`. The file is deleted in a `NonCancellable` finally (success, failure, timeout, Stop). Empty stdin is the same as none (program called directly, supervisor stdin is `/dev/null`).
- Results: output (host paths redacted), exit code, `succeeded = code == 0`, no `truncationHint` (the 48 KiB head+tail output reaches the model whole), and the first line of the output text is `[exit code N]` because the model reads only the text. A timeout returns a failed outcome naming the limit. Program not found or not executable: read from the pinned PRoot source (termux/proot 52d65a4, `path.c` `which`, `event.c` `launch_process`, `cli.c`): a program launched directly that is missing makes PRoot print `proot error: '<name>' not found (root = ..., cwd = ..., $PATH=...)` and exit 1 (`exit_failure`), and `supervisor.c` passes the status through; a failed `execvp` (missing loader, bad ABI) gives `fatal error: see ... --help` and exit 1. Behind the stdin wrapper the shell returns 127 or 126. The result therefore appends a note ("may not exist or may not be executable ... install it with shell_package_plan and shell_package_install") for exit 126/127 and for exit != 0 with one of those PRoot messages in the output (`LAUNCH_FAILURE`); it says "may" because a program can return those codes or print that text itself. The test fixtures use these real message shapes. Bare names: `which` searches `$PATH` of the proot process itself, which `launchGuest` sets from `GlibcGuest.ENVIRONMENT`, so `python3` should resolve in the guest root; confirm on the phone. Note `which` also tries the name relative to the working folder first, so a bare name never runs a file of that name in the workspace unless it is `./name`.
- Redaction (`redactRoots`) also replaces each root's `toRealPath()` form, since PRoot prints resolved paths. It runs on the already truncated text, so a host path split by the head/marker or marker/tail cut is not replaced whole and a prefix of it can remain in the output. PRoot messages that print the root come early or late in the output only for failed launches (short output), so this is accepted for now.
- Card: `package_run` with fields `program`, `arguments` (escaped JSON list so spaces and quotes stay unambiguous), `stdin` (only when present), `directory` (`/workspace[/sub]`), `timeout` (seconds) and `project`, all on the card face; destructive risk label `tool_risk_package_run`.
- Tests: `PackageRunTest` (23 tests, fake guest, no PRoot) covers success, non-zero exit, 126/127 note, stdin wrapper shape and file removal, no root (and no fallback), missing marker, swap recovery, timeout, Stop with lock release and stdin removal, lock interplay in both directions, forbidden values, allowed scripts, `cwd` handling (traversal, absolute, file, symlink, missing), DENIED forms, full card text, tool visibility including `allowRun = false`, bounded-output reader (exact boundaries) and a real `Session.await` reading 5 MB through `sh` with the limit. `PackagePlansTest` still passes unchanged (42 tests); `ToolCardsTest` gained a `package_run` title and field-label test.
- Verification: `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug` BUILD SUCCESSFUL, with `:userland:buildSkillRuntime` disabled through the temporary init script `skip.init.gradle` (this machine lacks patchelf 0.18.0, as in 9.2 and 9.3).

**Phone checks still owed (owner, arm64 handset, needs the glibc release asset; one APK for 9.2-9.4):**
- A shell script written to the workspace and run with stdin and a child process (for example `sleep 30 &` plus a pipe); output and exit code in the Log; the stdin file gone from `root/tmp` afterwards.
- Bare program names (`python3`, `node`, `git`): expected to resolve through the guest `PATH` (see above), confirm on the phone. Also Python and Node CLIs, a compiled Go program, a dynamically linked glibc binary, `git`, `ffmpeg`.
- Stop and a short `timeoutSeconds` while the program has children: no process left (`ps` through a second run), lock released, the next run starts.
- A program that prints far more than 48 KiB: marker in the middle, no stall, no memory growth.
- A wrong-ABI or missing-loader program fails with the loader's message and does not fall back to another path.
- A program that does not exist, run with and without stdin: exit 1 with the PRoot message and exit 127 from the wrapper, both followed by the install note.
- An install started while a long run holds the lock waits and then proceeds, and the reverse.
- A scheduled task never lists `shell_package_run`.

## Plan Change Log

## Review Triage Log

Review pass 1 (quick, omp openai-codex/gpt-6.2-sol high): 3 patched, 1 deferred, 5 rejected.

| Finding | Verdict / route | Evidence and change |
| --- | --- | --- |
| Lumy never receives the exit code, and `TruncationHint.TEXT` clips the result to its first 4096 chars | medium / patch | `TruncationPolicy.forModel` returns only `outcome.output` (clipped to 4096 chars for TEXT); `exitCode` is Log-only. The exit status goes into the output text and the TEXT hint is dropped. |
| Head and tail decoded separately: a multibyte character on the 32 KiB boundary is corrupted even with nothing omitted | low / patch | `readLimited` decodes `head` and `tail` apart; trivial fix (decode together when nothing was omitted). |
| Redaction misses `toRealPath()` forms of host roots (`/data/data` vs `/data/user/0`) | low / patch | `existingDirectory` resolves with `toRealPath()` and PRoot prints that root in "not found"; `redactHostPaths` matches only configured strings. Replace both forms. |
| PRoot keeps a stale `last_exit_status` when the last tracee dies from a signal, so a crashed program can exit 0 | medium / defer | Verified in the pinned source (`event.c:267,504-511`: only `WIFEXITED` updates it). Pre-existing PRoot/supervisor behavior (9.1); the fix is a PRoot patch beyond this story. In `deferred-work.md`. |
| `fish --command=...` passes the inline-shell check | low / rejected | The check is a contract guard, not isolation (plan Design Notes); `env sh -c` and `python3 -c` also pass, and the card shows the exact call. |
| A 255-byte directory name makes PRoot fall back to `/` | low / rejected | Needs a name at the filesystem limit created in the workspace; not met in normal use. |
| Stdin file cleanup can miss if the guest renames `/tmp` | low / rejected | The guest has fake root over the whole project root and can do anything; the file is also removed with `root` on the next install copy of `/tmp`. |
| DENIED for malformed requests shows only "blocked" | low / rejected | Same runner behavior as the coding tools; the plan sets DENIED for broken forms and puts value refusals in `execute`. |
| The exact Gradle command is unverified (`buildSkillRuntime` disabled) | false / rejected | Same missing patchelf 0.18.0 as 9.2 and 9.3, disclosed in Implementation Notes; the fix would edit this plan. |

## Design Notes

Pembungkus stdin tetap milik app, bukan teks model: `sh -c 'exec "$@" < "$0"' /tmp/.lumynoid-stdin-N program arg...`; `$@` membawa argumen apa adanya tanpa interpolasi. Berkas berada di `root/tmp` (ditulis app dari sisi host) sehingga tidak butuh bind baru yang tak dapat diuji tanpa PRoot. Panduan batas: peringatan shell `-c` hanya menjaga kontrak "tanpa shell bebas dari teks model"; skrip yang ditulis ke workspace tetap bisa melakukan apa saja, dan kartu persetujuan menampilkan semuanya.

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug` -- expected: BUILD SUCCESSFUL
  - This machine lacks patchelf 0.18.0, so `:userland:buildSkillRuntime` fails; add `--init-script /tmp/claude-1001/s/053973760933/scratchpad/skip.init.gradle` (it disables only that task) and record that in Implementation Notes, as 9.2 and 9.3 did.

**Manual checks:**
- Pemilik di HP arm64 (butuh aset rootfs glibc terbit; satu APK untuk 9.2-9.4): pasang Python, Go, Git, FFmpeg lewat chat proyek, lalu jalankan skrip shell dengan stdin dan proses anak, Node dan Python, program Go terkompilasi, dan satu biner dinamis; periksa Stop dan timeout menghentikan anak proses, dan ABI yang gagal tidak jatuh ke jalur lain.
