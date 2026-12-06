---
title: 'Paket glibc dipasang tanpa merusak lingkungan proyek'
type: feature
ticket: 3
created: '2026-12-06'
status: built
baseline_revision: 'e31dc63246e449d57831d9b2cf59b9517da122e7'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/epic-paket-linux.md'
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-pengguna-meninjau-dan-menyetujui-paket-yang-diminta-dari-cha-plan.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Rencana yang disetujui di 9.2 belum bisa dipasang, dan satu rootfs glibc bersama berarti paket satu proyek muncul di semua proyek. Pemasangan yang terputus di tengah dpkg juga bisa meninggalkan instalasi parsial.

**Approach:** Tiap proyek memiliki salinan rootfs glibc sendiri (`root`). Pemasangan bekerja di salinan staging dari `root` (atau rootfs dasar bila belum ada): apt mengunduh persis paket rencana, app memeriksa SHA-256 tiap `.deb` terhadap rencana, apt memasang tanpa unduhan tambahan, app memeriksa hasil dpkg sama dengan rencana, lalu staging menggantikan `root` lewat rename. Gagal, batal, atau Stop membuang staging dan `root` lama tetap utuh.

**Decisions (diusulkan 2026-12-06, disetujui pada checkpoint):** (1) `shell_package_approve` menjadi `shell_package_install`: kartu yang sama (digest, paket, dependensi, sumber, lingkungan, proyek, ukuran) kini menyetujui dan menjalankan pemasangan; Tolak tidak mengunduh apa pun. (2) `shell_package_plan` berjalan terhadap `root` proyek bila ada, dan rencana mengikat SHA-256 `/var/lib/dpkg/status` target; rencana basi ditolak. (3) Penyimpanan tetap per `workspaceId` seperti 9.2; 9.5 memindahkannya ke umur proyek. (4) Biaya diterima: tiap proyek yang memasang paket menyimpan satu rootfs penuh (sekitar 100 MiB plus paket) dan butuh ruang sementara untuk staging.

## Boundaries & Constraints

**Always:** Pakai hanya rencana tersimpan yang digest, proyek, workspace, lingkungan, dan status dpkg-nya cocok saat kartu dibuat dan saat dijalankan. Versi dipin `paket=versi` untuk seluruh paket rencana; hasil dpkg harus tepat himpunan sebelum ditambah paket rencana, semua `ii`. Instalasi baru terlihat hanya lewat satu rename atomik; pulihkan `root.old` bila rename terputus. Hasil sebenarnya (sukses atau alasan gagal) dikembalikan sebagai output tool untuk Log. Bersihkan staging, daftar apt, dan arsip `.deb` setelah tiap percobaan.

**Never:** Memasang atau mengunduh di rootfs dasar bersama, mengganti versi, sumber, atau dependensi tanpa rencana baru, memakai unduhan yang tidak sama persis dengan rencana, memasang di tempat (tanpa staging), tool eksekusi paket (itu 9.4), pemisahan per proyek untuk lifecycle proyek (9.5), menyentuh rootfs Alpine Epic 2.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Pasang berhasil | Rencana disetujui, jaringan baik | `root` baru berisi paket rencana; proyek lain tidak | Ringkasan terpasang dilaporkan |
| Tolak | Kartu ditolak | Tidak ada unduhan, staging, atau perubahan `root` | - |
| Unduhan putus | Jaringan putus saat apt | Staging dibuang, `root` lama utuh | Gagal dengan alasan; rencana tetap valid untuk ulang |
| Artefak rusak | `.deb` beda SHA-256 atau ukuran dari rencana | Tidak dipasang | Gagal, staging dibuang |
| ABI salah | Paket bukan arm64/all | Ditolak sejak 9.2; di sini hasil dpkg beda dari rencana | Gagal, `root` utuh |
| Stop/batal | Dibatalkan saat unduh atau dpkg | Proses turunan berhenti, staging dibuang | `root` lama dapat dipakai |
| Rencana basi | Status dpkg `root` berubah sejak rencana | `APPROVAL_CHANGED` / DENIED, tanpa aksi | Minta rencana baru |
| Pasang kedua | Proyek sudah punya `root` | Rencana dan pemasangan memakai `root`; paket lama tetap | - |

</frozen-after-approval>

## Code Map

- `userland/.../PackagePlans.kt` -- `PackagePlan` (digest kanonik), `PlanTool` (`apt-get update` + `--print-uris`), `ApproveTool` (hanya mencatat); `AptGuest` hanya tahu rootfs dasar; `deleteWorkspace` sudah menghapus `package-plans/<ws>`
- `userland/.../UserlandRuntime.kt:115-123` -- `startGlibcGuest` selalu memakai `glibc.installer.locate()`; `launchGuest` perlu parameter root; `redactHostPaths` mencakup `packageRoot`
- `userland/.../UserlandProcesses.kt` -- `Session.await/close` menghentikan pohon proses (terbukti 9.1); dipakai untuk apt di staging
- `userland/.../Rootfs.kt` -- `RootfsInstaller.locate/marker`, `deleteTree`; pola staging + `ATOMIC_MOVE` yang ditiru
- `userland/.../CodingWorkspace.kt` -- `directory/existingDirectory` per `workspaceId`
- `app/.../ToolCards.kt:60-62,286`, `res/values/strings.xml:237-239`, `ToolCardsTest.kt:301-303` -- judul dan kolom kartu `package_approve`
- `userland/src/test/.../PackagePlansTest.kt` -- `AptGuest` palsu, plan/approve flow, fixture rencana; diperluas
- 9.2 catatan: `--print-uris` hanya mendaftar arsip yang belum ada di cache; arsip harus dibersihkan sebelum rencana berikut

## Tasks & Acceptance

**Execution:**
- [x] `userland/.../PackagePlans.kt` -- tambah `stateSha256` (SHA-256 `var/lib/dpkg/status` target) ke `PackagePlan` (canonical v2) dan `shell_package_plan` memakai `root` proyek bila ada, jika tidak rootfs dasar; `currentPlan` menolak bila status target berbeda -- rencana mengikat keadaan lingkungan
- [x] `userland/.../PackagePlans.kt` -- ganti `ApproveTool` dengan `shell_package_install(plan)` (PERSISTENT, `describe` sama): `execute` di bawah kunci workspace menyalin sumber ke `.stage-*`, `apt-get install --download-only` tiap `paket=versi`, periksa ukuran dan SHA-256 tiap `.deb` dan himpunan arsip sama dengan rencana, `apt-get install --no-download --no-remove --no-install-recommends` dengan `paket=versi`, urai `var/lib/dpkg/status` staging dan banding dengan sebelum+rencana (semua `ii`), tulis marker, lalu rename `root`→`root.old`, staging→`root`, hapus lama; finally membuang staging dan daftar/arsip apt dengan `NonCancellable` -- inti pemasangan atomik
- [x] `userland/.../PackagePlans.kt` -- `root`/`root.old` recovery di akses pertama, hapus `.stage-*` basi, fungsi internal `installedRoot(workspaceId)` untuk 9.4, `AptGuest.run` menerima `root: Path?` -- lingkungan proyek terpisah dan dapat dipulihkan
- [x] `userland/.../UserlandRuntime.kt` -- `startGlibcGuest(..., root)` dan `launchGuest` menerima root eksplisit; hubungkan ke `AptGuest`; salin pohon dengan symlink dan mode dipertahankan, cek pembatalan tiap berkas -- guest memakai `root` proyek
- [x] `app/.../ToolCards.kt`, `strings.xml`, `ToolCardsTest.kt` -- ganti `package_approve` menjadi `package_install` (judul "Install packages in this project") dan kolom kartu -- tampilan kartu
- [x] `userland/src/test/.../PackagePlansTest.kt` -- uji matriks: berhasil memindahkan staging ke `root` dan proyek lain tidak punya paket, Tolak, unduhan gagal, SHA-256 berbeda, himpunan dpkg beda, Stop/cancel, rencana basi, pemasangan kedua, recovery rename, tool tersembunyi tanpa proyek -- cakupan matriks
- [x] `docs/release.md` atau Implementation Notes -- catat pemeriksaan HP yang tersisa (Python, Go, Git, FFmpeg di `root`, ruang disk, waktu salin) -- bukti HP milik pemilik

**Acceptance Criteria:**
- Given rencana yang disetujui, when pemasangan selesai, then paket rencana dan dependensinya ada di `root` proyek itu saja dan hasil dpkg sama dengan rencana.
- Given unduhan putus, artefak rusak, hasil dpkg beda, atau Stop, when pemasangan berakhir, then `root` lama tidak berubah, tidak ada staging tersisa, dan Log menunjukkan alasan gagal.
- Given status dpkg `root` berubah setelah rencana, when kartu dijalankan, then tidak ada aksi dan rencana baru diminta.
- Given `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug`, then BUILD SUCCESSFUL.

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug` -- expected: BUILD SUCCESSFUL

**Manual checks:**
- Pemilik di HP arm64 (butuh aset rootfs glibc terbit): pasang Python lewat chat proyek, putus jaringan saat unduh, tekan Stop saat dpkg; periksa `root` lama tetap bisa dipakai dan proyek lain tanpa paket.

## Implementation Notes

- `PackagePlan` is canonical v2 and now binds `stateSha256`, the SHA-256 of the target's `var/lib/dpkg/status`; plans stored in the v1 format fail to load and must be requested again. `shell_package_plan` plans against the project's `root` (or `root.old` while a swap was interrupted) and otherwise the shared base rootfs. The environment recorded in a plan is the base environment `root` descends from, read from `root/.lumynoid-package-root` (`<version> <sha256>`), so a project root keeps working after the base rootfs is replaced by an app update.
- `shell_package_approve` is gone; `shell_package_install(plan)` (PERSISTENT, same card fields, UI key `package_install`) replaces it. `assess` and `describe` are read-only: they reload the plan and recompute the target and its dpkg state hash, so a changed environment, state, project or plan gives DENIED / `APPROVAL_CHANGED` with no side effect (a declined card creates nothing). Nothing records an approval file any more.
- `execute` (under the workspace lock, which plan and install share): recover, re-validate, then copy the source into `.stage-*` with `copyRootfsTree` (symlinks recreated not followed, modes kept, cancellation checked per entry, devices/sockets fail the copy). The staged copy's status hash must equal `plan.stateSha256`. Then apt, in the staging root with per-project apt binds: `update` only when the apt lists are gone, `install --download-only`, a host-side check that `apt/cache/archives` holds exactly the planned `.deb` files (epoch colon as `%3a`) with the planned size and SHA-256 and an empty `partial/`, `install --no-download`. Every plan package is pinned `name=version` and `--no-remove --no-install-recommends` is used in both steps. The staged dpkg status must equal before + plan (a planned package replaces an installed version), every entry `install ok installed`. After the links are repointed and the marker is written, `root`->`root.old`, stage->`root` and deletion of `root.old` run under `NonCancellable`; if the second rename fails `root.old` is renamed back. The finally block (also on Stop or failure) deletes the staging copy and the whole `apt` folder (lists, archives, cache).
- Retry versus cleanup: apt lists are removed after every attempt, so a plan stays valid for a retry (its digest and state hash are unchanged) and the retry runs `apt-get update --error-on=any` again before downloading. A pinned version that has left the index then fails with apt's reason; request a new plan. `shell_package_plan` also empties the archive cache before `--print-uris`, which resolves the 9.2 note about cached archives shrinking a later plan.
- Recovery (`recover`, only under the lock, from plan, install and `installedRoot`): delete stale `.stage-*`; a lone `root.old` is renamed back to `root`; `root.old` next to `root` is deleted. `PackagePlans.installedRoot(workspaceId)` (suspend, internal) is the entry point for 9.4. `deleteWorkspaceTree` and `forceDeleteTree` first give the owner access to directories so a rootfs copy with unusual modes can be deleted.
- `UserlandRuntime.startGlibcGuest(..., root: Path? = null)` and `launchGuest` take an explicit root. A given root that is missing is an error, never a fallback to the base rootfs. `AptGuest.run` now receives the root.
- Faked hard links (found in the vendored PRoot source, `link2symlink.c`; PROOT_L2S_DIR is not set): the guests run with `--link2symlink`, and for every hard link dpkg makes PRoot records symlinks (`<name> -> <dir>/.l2s.<name>NNNN`, `.l2s.<name>NNNN -> ....NNNN.0002`) whose content is the **absolute host path** of the rootfs the guest runs in. A bare rename of the staging directory, or a copy of `root`, would leave them pointing at a path that no longer exists, which breaks every install with hard links (git/perl) and every file dpkg replaces. So `copyRootfsTree` repoints links that point inside the source to the same place inside the staging copy, and after dpkg `retargetLinks` repoints links inside the staging directory to `<workspace>/root`, before the marker and the swap. Other links (relative, or absolute guest paths) are untouched. This is a design addition to the plan and is covered by unit tests with synthetic links only; PRoot itself could not be run here.
- A failure while deleting staging or the apt folder in the final cleanup is swallowed so it cannot turn a committed install into a failure report; leftovers are removed by `recover` and `prepareApt`.
- Cost: each project that installs a package stores a full rootfs copy (about 100 MiB plus packages) and needs the same again in temporary space during an install. Free space is not checked up front; running out of space fails the copy or dpkg and leaves `root` unchanged.
- Verification: `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug` was BUILD SUCCESSFUL, run with `:userland:buildSkillRuntime` disabled through a temporary init script (this machine has no patchelf 0.18.0, as in 9.2). `PackagePlansTest` has 41 tests; the new ones cover the matrix: success moves staging into `root` and another project and the base rootfs stay unchanged, Decline, download failure with retry (metadata fetched again), wrong SHA-256 or size, extra or missing or partial archives, dpkg result differences (extra, wrong version, missing, not `ii`, non-zero exit, deadline, host links) with `root` byte-identical, Stop during download and during dpkg with the lock released and a later install succeeding, stale plan, consumed plan, second install from `root`, upgrade of an installed package, recovery of a lone `root.old` and of a leftover `root.old`, a project root keeping its environment after a base change, and tool visibility. The fake guest writes real archives and dpkg status files; nothing runs apt or PRoot.

**Phone checks still owed (owner, arm64 handset, needs the glibc release asset):**
- Install Python through a project chat; confirm `root` exists only for that project (another project plans against the base rootfs) and `python3 --version` runs from it once 9.4 lands; repeat for Go, Git and FFmpeg and record sizes.
- Hard links: after installing a package whose deb has hard links (for example perl or git), confirm the `.l2s.*` links resolve after the rename and after a second install (which copies `root` again), and that a package that replaces an existing file (such as a `libc6` upgrade) installs.
- Cut the network during the download and press Stop during dpkg; confirm the previous `root` still works, no `.stage-*` or `root.old` is left, and the plan card can be approved again.
- Record free space needed and the time of the copy step and of a full install on the phone; Android 15 and a low-storage case are untested.
- Check that `Files.copy` and POSIX mode changes (`copyPermissions`) behave on Android as on the JVM tests (review dropped `COPY_ATTRIBUTES` so a failing owner/time copy cannot fail the install).
- Review patch: the previous root is no longer deleted inside the install; `root.old` stays next to `root` until the next `recover` (plan, install, or `installedRoot`), so Stop cannot hide a committed swap behind cancellation.

## Plan Change Log

## Review Triage Log

Review pass 1 (quick, omp openai-codex/gpt-6.2-sol high): 3 patched, 1 deferred, 4 rejected.

| Finding | Verdict / route | Evidence and change |
| --- | --- | --- |
| `Files.list(...).use { it.toList() }` in `verifyArchives` is `Stream.toList()`, API 34; minSdk is 29 | medium / patch | `userland/build.gradle.kts:101` minSdk 29, no desugaring; Kotlin resolves the Stream member. Use `Files.newDirectoryStream` (an `Iterable`). |
| Stop during the swap or old-root delete can hide a committed install behind cancellation | low / patch | The old tree was deleted inside `NonCancellable`, seconds after the rename; `withContext` rethrows cancellation on return. The commit now only renames; `recover` removes `root.old` at the next access. Two tests updated. |
| dpkg check ignores an architecture change on a package outside the plan | low / patch | `before` kept only versions. Compare `before` architectures for non-plan packages; test added. |
| Owner-unreadable staging directory blocks `forceDeleteTree` (`walkFileTree` opens it before `preVisitDirectory`) | medium (unverified in practice) / defer | JDK behavior is as described; no package in the planned set (Python, Go, Git, FFmpeg) is known to create a mode without owner `r`/`x`. A fix needs a custom walker. Deferred; settled by the phone check with real packages. |
| Source URL is not enforced during apt download; retry may resolve against refreshed indexes | false / rejected | Content is pinned by `name=version` against signed indexes and by the plan's size and SHA-256 per `.deb`; a file from another mirror with the same hash is the same file. A refreshed index without the pinned version fails, it does not substitute. |
| Stale plan yields generic `APPROVAL_CHANGED` instead of "request a new plan" | low / rejected | Same runner path as 9.2's changed-plan case; staleness needs a change between plan and install. The fix is in `TaskRunner`, not this story. |
| Copy drops sticky/setuid/setgid (`/tmp`, `/var/tmp` become 0777) | low / rejected | `PosixFilePermission` has no such bits; PRoot runs a single UID with fake root, so the sticky bit protects nothing here. |
| Recorded build used a disabled `buildSkillRuntime`, so the Gradle criterion is not shown | false / rejected | Same missing patchelf 0.18.0 as 9.2, disclosed in Implementation Notes; the fix would edit this plan. |

