---
title: 'Paket mengikuti umur proyek, bukan umur percakapan'
type: feature
ticket: 5
created: '2026-12-06'
status: built
baseline_revision: '0f4fc1e785bfccf7d177a9add743147596a2250a'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/epic-paket-linux.md'
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-paket-glibc-dipasang-tanpa-merusak-lingkungan-proyek-plan.md'
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-lumy-memakai-paket-yang-terpasang-tanpa-akses-shell-bebas-plan.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** 9.3 menyimpan `root` proyek di `package-plans/<workspaceId>` dan 8.6 sudah menghapus folder itu saat proyek dihapus, tetapi tidak ada bukti bahwa umur paket mengikuti proyek: tidak ada uji restart, pindah chat, proyek lain, atau hapus proyek pada penyimpanan paket. Penghapus pohon (`forceDeleteTree`, `deleteWorkspaceTree`) juga membuka direktori sebelum izin pemilik diperbaiki, sehingga satu direktori rootfs tanpa akses pemilik menggagalkan penghapusan proyek (butir deferred 9.3).

**Approach:** Perbaiki penghapus pohon agar memberi akses pemilik sebelum mendaftar isi direktori, satukan keduanya, lalu buktikan umur paket dengan uji yang memakai penyimpanan produksi: restart, chat lain, proyek lain, hapus chat, hapus proyek dengan cleanup gagal lalu dilanjutkan.

**Decisions:** (1) Lokasi penyimpanan tidak berpindah; `package-plans/<workspaceId>` sudah milik proyek dan terpisah dari berkas workspace. (2) Penghapusan proyek tetap tanpa kunci workspace paket: gerbang idle Epic 8 sudah menolak hapus saat ada tugas tertunda, dan jadwal proyek dibatalkan lebih dulu.

## Boundaries & Constraints

**Always:** Penghapus tidak pernah mengikuti symlink dan hanya menyentuh `<root>/<id>`; direktori diberi akses pemilik sebelum didaftar; ID tidak valid atau akar bukan direktori tetap ditolak; hapus berulang aman (idempoten) dan tidak membuat akar yang tidak ada. Hapus proyek A tidak mengubah byte `root`, `apt`, atau rencana proyek B.

**Never:** Memindahkan penyimpanan, mengubah alur pasang/jalankan 9.3/9.4, menambah tombol atau layar baru, mengubah skema database atau alur hapus Epic 8 selain pemanggilan penghapus yang sama.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Restart | Proyek A punya `root`; objek `PackagePlans` baru di penyimpanan sama | `root` A ditemukan dan program jalan di sana; apt tidak dipanggil | - |
| Chat lain, proyek sama | Konteks dengan chat berbeda, `workspaceId` sama | Memakai `root` yang sama | - |
| Proyek lain | B tanpa `root`; A punya | Run B gagal "pasang paket dulu"; tidak jatuh ke `root` A atau rootfs dasar | - |
| Hapus chat | Chat awal A dihapus | `package-plans/A` tidak berubah (data-layer: `deleteWorkspace` tidak dipanggil) | - |
| Hapus proyek A | `root`, `root.old`, `.stage-*`, `apt`, rencana; direktori rootfs mode 000; symlink keluar | Semua milik A hilang; target symlink dan B utuh | - |
| Cleanup gagal | Entri A bukan direktori | `IOException`; setelah diperbaiki, panggilan ulang menyelesaikan; B utuh | Berhenti di kegagalan pertama |

</frozen-after-approval>

## Code Map

- `userland/.../Rootfs.kt:154-185` -- `makeOwnerAccessible` dan `forceDeleteTree` (walker: `preVisitDirectory` terlambat karena JDK sudah membuka direktori); tulis ulang jadi rekursi yang chmod dulu, hanya untuk direktori asli (`NOFOLLOW_LINKS`)
- `userland/.../CodingWorkspace.kt:166-190` -- `deleteWorkspaceTree`: pertahankan pemeriksaan ID/akar/entri, delegasikan penghapusan ke `forceDeleteTree`
- `userland/.../UserlandRuntime.kt:301-307` -- `deleteWorkspace(workspaces, id)` private; jadikan `internal` agar uji JVM memakai tiga akar produksi (`workspaces`, `coding-installs`, `package-plans`)
- `userland/src/test/.../PackageRunTest.kt:31-95` -- fixture `plans()`/`installRoot()` dan guest palsu; contoh untuk uji baru. Jangan ubah fixture-nya
- `userland/src/checks/.../UserlandChecks.kt:561-598` -- cek offline `companionDeleteWorkspaceUsesProductionRootsOffline`: tambah akar `package-plans`
- `data/src/test/.../PersistenceTest.kt:397` -- sudah membuktikan hapus satu chat proyek tidak menghapus workspace; tidak diubah
- Jangan ubah: `PackagePlans` (kunci, `recover`), `RoomProjectPort.delete`, lokasi `package-plans`

## Tasks & Acceptance

**Execution:**
- [x] `userland/.../Rootfs.kt` -- `forceDeleteTree` memberi akses pemilik sebelum mendaftar isi tiap direktori, tidak mengikuti link, menghapus berkas lalu direktori -- direktori mode 000 tak lagi menggagalkan hapus proyek
- [x] `userland/.../CodingWorkspace.kt` -- `deleteWorkspaceTree` memakai `forceDeleteTree` setelah pemeriksaan -- satu penghapus untuk semua jalur
- [x] `userland/.../UserlandRuntime.kt` -- `deleteWorkspace(workspaces, id)` menjadi `internal` -- uji JVM memakai jalur produksi
- [x] `userland/src/test/.../PackageLifecycleTest.kt` (baru) -- matriks di atas: restart, chat lain, proyek lain tanpa jatuh ke A, hapus A lengkap (termasuk mode 000 dan symlink keluar), B utuh dan masih berjalan, cleanup gagal lalu lanjut, idempoten, akar tidak dibuat -- bukti umur paket
- [x] `userland/src/checks/.../UserlandChecks.kt` -- cek offline mencakup `package-plans` -- bukti di perangkat
- [x] `_bmad-output/initiative-lumynoid/deferred-work.md` -- tambahkan `resolution:` pada butir `forceDeleteTree`/`deleteWorkspaceTree` -- butir selesai
- [x] Implementation Notes -- catat cek HP: pasang paket berbeda di dua proyek, restart, chat lain, hapus chat, hapus proyek -- bukti HP milik pemilik

**Acceptance Criteria:**
- Given proyek A dengan paket terpasang, when app dibuka ulang dan chat lain di A menjalankan paket, then `root` yang sama dipakai tanpa unduhan.
- Given proyek B tanpa paket, when menjalankan program A, then gagal tanpa jatuh ke jalur lain.
- Given A dihapus (termasuk rootfs dengan direktori tanpa akses pemilik dan cleanup yang sempat gagal), when dilanjutkan, then penyimpanan A hilang dan `root`, `apt`, rencana B utuh dan dapat dijalankan.
- Given `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug` (dengan skip init script), then BUILD SUCCESSFUL.

## Implementation Notes

- `forceDeleteTree` (Rootfs.kt) is now a recursion: read attributes without following links, give the owner access to a directory before listing it, delete children, then the entry. A missing path is a no-op and the first failure propagates. `deleteWorkspaceTree` keeps its ID, root and entry checks and delegates to it. `UserlandRuntime.deleteWorkspace(workspaces, id)` is `internal`.
- `PackageLifecycleTest` (7 tests) uses the production layout and delete path. It fails on the old walker (mode-000 case and the resumed cleanup) and passes now. The "delete one chat" row is covered by `PersistenceTest` (data layer never calls `deleteWorkspace`), not repeated here.
- The offline device check `companionDeleteWorkspaceUsesProductionRootsOffline` now includes `package-plans` with a mode-000 directory and a peer root. It compiles (`:userland:compileDebugAndroidTestKotlin`) but was not run on a device.
- Verification: `:userland:testDebugUnitTest :data:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug` with the skip init script (`:userland:buildSkillRuntime` disabled, no patchelf 0.18.0 on this machine, as in 9.2-9.4) finished BUILD SUCCESSFUL.
- Phone check owed to the owner (arm64, APK with the published glibc asset, shared with 9.2-9.5): install different packages in projects A and B, restart the app, run each from another chat of its project, delete A's first chat, then delete project A; B's package must still run.

## Plan Change Log

## Review Triage Log

Review pass 1 (quick, omp openai-codex/gpt-6.2-sol high): 4 patched, 0 deferred, 1 rejected.

| Finding | Verdict / route | Evidence and change |
| --- | --- | --- |
| Deletion walk can follow a symlink if a directory is swapped during cleanup (chmod and child delete re-resolve the path); the delete gate only looks at the deleted project's tasks | low / rejected | The old walker had the same property. It needs a writer replacing the tree mid-delete; the idle gate keeps tasks of the project away and Epic 9 drops guest isolation by decision (2026-12-06). The fix would add guards for a state not shown reachable. |
| `forceDeleteTree` lets `DirectoryIteratorException` escape where the old walker gave an `IOException`; `PackagePlans` catches `IOException` only | low / patch | Real: iterating a `DirectoryStream` throws it unchecked. `forceDeleteTree` now catches it around the listing and rethrows its cause. |
| No-fallback test never makes the base rootfs locatable (`.lumynoid-rootfs-sha256` missing), so a fallback regression would still pass | medium / patch | `locate()` needs the marker. The test now writes it and asserts `locate()` finds the base before running project B. |
| Resumed-cleanup tests do not show B still runs | low / patch | `assertBRuns()` runs B's package tool after each resumed delete. |
| Chat-delete test does not cover `package-plans` | low / patch | `PersistenceTest` now seeds and asserts `package-plans/<workspaceId>/root/usr/bin/tool` next to the other two roots. |

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :data:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug --init-script /tmp/claude-1001/s/031355816347/scratchpad/skip.init.gradle` -- expected: BUILD SUCCESSFUL (mesin ini tanpa patchelf 0.18.0, jadi `:userland:buildSkillRuntime` dimatikan; catat di Implementation Notes seperti 9.2-9.4)

**Manual checks:**
- Pemilik di HP arm64 (butuh aset glibc terbit; satu APK untuk 9.2-9.5): pasang paket berbeda di proyek A dan B, restart, jalankan dari chat lain di tiap proyek, hapus chat awal A, hapus A; paket B tetap jalan.
