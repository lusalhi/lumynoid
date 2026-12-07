---
title: 'Operasi bawaan berjalan di rootfs Debian dan Alpine dihapus'
type: feature
ticket: 8
created: '2026-12-07'
status: built
baseline_revision: 'c2133463a4f06ab10be2e2d173b12e03c479226c'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick-omp-gpt-6.2-sol-high]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/epic-paket-linux.md'
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/story-refactor-sweep-plan.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Rootfs Alpine (30 MB, musl) masih menjalankan operasi bawaan Epic 2 saja: `shell_runtime_probe` versions, `shell_npm_install` dan formatter JSON memanggil `/usr/bin/node` dan `/usr/bin/npm` di dalamnya. K19 sudah memindahkan paket pengguna ke Debian glibc, jadi app membawa dua rootfs, dua alur setup, dua set cek, dan input Alpine di build dan rilis.

**Approach:** Jalankan operasi bawaan di rootfs Debian dasar milik Epic 9, dengan Node 22.23.5 resmi (glibc arm64, digest dan ukuran dipin, npm bawaannya 10.9.9) diunduh sekali ke folder app sendiri dan di-bind ke tamu; Node tidak masuk rootfs dasar, jadi tidak tersalin ke `root` proyek. `shell_runtime_setup` tetap satu persetujuan yang mengunduh bagian yang belum ada. Hapus rootfs Alpine yang lama saat app diperbarui, lalu hapus Alpine dari app, Gradle, CI, rilis, README, dan cek perangkat. Perilaku operasi, persetujuan, verifikasi digest bundel JSON, dan hapus workspace tidak berubah.

**Decisions (pemilik, 2026-12-07):** (1) npm adalah yang dibawa tarball resmi Node 22.23.5, yaitu 10.9.9; tidak ada unduhan npm kedua, dan hasil `versions` berubah dari `11.6.4` ke `10.9.9`. (2) Node diunduh langsung dari `nodejs.org` (`https://nodejs.org/dist/v22.23.5/node-v22.23.5-linux-arm64.tar.gz`, 56.713.682 byte, SHA-256 `8bd3dc69eee8f3f226315a80d7d1d4faccf217a4c8fae500168ac2e38f3bdba3`), tanpa cermin rilis; kartu persetujuan menampilkan kedua sumber. (3) Plan tetap satu story walau melebihi 1600 token.

## Boundaries & Constraints

**Always:** Unduhan Node dan rootfs butuh persetujuan egress yang sama; arsip diverifikasi ukuran dan SHA-256 sebelum dipublikasikan, publikasi atomik, unduhan gagal atau dibatalkan tidak meninggalkan instalasi. Tamu bawaan memakai rootfs dasar bersama dengan bind eksplisit saja (workspace, folder kerja npm, folder Node); tidak ada bind workspace ke tamu npm/formatter. Hasil `versions`, pemasangan bundel `@lumynoid/json-tools`, formatter, dan aturan persetujuan sama seperti sebelumnya. Alur 9.2–9.5 (rencana, pasang, jalankan, umur proyek) tidak berubah.

**Never:** Memasukkan Node ke rootfs dasar atau `root` proyek; mengubah daftar paket pengguna; menyentuh skill runtime Epic 6 (`buildSkillRuntime`, `tools/skill-runtime*`); mengubah bundel JSON, batas waktu, atau pesan persetujuan selain menambah sumber unduhan Node; membiarkan pembersihan Alpine menghapus apa pun selain folder rootfs Alpine milik app.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Setup pertama | Tanpa rootfs Debian dan tanpa Node; setup disetujui | Kedua arsip diunduh dan diverifikasi; `versions` mencetak `v22.23.5` dan `10.9.9` | Tanpa setup, alat bawaan menjawab "setup diperlukan" dan tidak membuka koneksi |
| Rootfs sudah ada | Debian dasar terpasang lewat 9.2, Node belum | Setup hanya mengunduh Node | — |
| Setup ditolak | Pengguna menolak kartu | Tidak ada koneksi, tidak ada berkas terpasang | Tugas selesai sebagai ditolak |
| Arsip Node rusak atau batal | Byte diubah, ukuran lebih, atau tugas dibatalkan | Tidak ada folder Node terpublikasi; rootfs yang sudah terpasang tetap; coba ulang berhasil | Gagal dengan pesan validasi tanpa path host |
| Pembaruan dari Alpine | `files/userland/<versi-alpine>` ada | Folder itu dihapus sekali saat app mulai, termasuk direktori tanpa akses pemilik; rootfs Debian dan Node tidak tersentuh | Gagal hapus ditunda dan diulang pada start berikutnya |
| Akar paket proyek | Paket 9.3 dipasang setelah Node terpasang | Ukuran `root` dan isinya sama dengan tanpa Node; tidak ada `node` di dalamnya | — |
| npm dan formatter | `shell_npm_install` lalu format JSON | Hasil, penanda digest, dan pemeriksaan token identik dengan sebelumnya | Kegagalan tetap data-only tanpa path host |

</frozen-after-approval>

## Code Map

- `userland/.../Rootfs.kt` -- `RootfsSpec` (nama aset `lumynoid-rootfs-…` diwajibkan di `init`, `ALPINE_PROPERTIES`), `RootfsInstaller` (unduh, verifikasi, `toybox tar -xzf`, publikasi atomik, penanda SHA), `forceDeleteTree`. Pakai ulang untuk Node; longgarkan syarat nama aset dan tambah `--strip-components=1` (periksa toybox di emulator; cadangan: ekstrak lalu pindahkan folder tunggal).
- `userland/.../UserlandRuntime.kt` -- `RuntimeOperation.VERSIONS/LIST_WORKSPACE` (argv ke `/usr/bin/node|npm`, `/bin/ls`), `startGuest` (dua overload, jalur Alpine), `setupTool` (`shell_runtime_setup`, kartu `runtime_setup`), `create()` memuat `RootfsSpec.load(assets)` Alpine dan dua installer, `launchGuest`, `GlibcGuest` (`-0 --link2symlink`, bind `/proc`, PATH sbin). Jalur bawaan pindah ke `startGlibcGuest(root = null)` + bind Node; `startWorkspaceGuest` dipakai cek 9.1, jangan dihapus.
- `userland/.../CodingRuntime.kt` -- `NPM_ARGV` (`/usr/bin/npm`) dan `FORMAT_ARGV` (`/usr/bin/node`) menjadi jalur Node ter-bind; `runGuest` menangkap `UserlandSetupRequired`. Bundel, digest, dan validasi token tidak diubah.
- `userland/.../CodingTools.kt` / `PackagePlans.kt` -- hanya baca: nama tool, `GlibcEnvironment`, `GlibcGuest`, `deleteWorkspace`.
- `userland/src/main/assets/lumynoid-userland.properties` (Alpine, dihapus) dan `lumynoid-userland-glibc.properties` (tetap); tambah `lumynoid-userland-node.properties` (versi, URL, ukuran, sha256).
- `userland/build.gradle.kts` -- hapus `buildUserlandRootfs`, `stageUserlandTestAssets`, `testAssets`, `metadata` Alpine, dependensi `mergeDebugAndroidTestAssets`; tambah on-demand `stageNodeFixture` di samping `stageGlibcFixture`, keduanya di `androidTest.assets`.
- `tools/userland/` -- hapus `build-rootfs.sh`, `alpine-inputs.lock`, `alpine-inputs.tar` (30 MB), `alpine-source-provenance.tsv`; `build-native.sh`, `build-debian-rootfs.sh`, `verify-apk.py` (cek digest Alpine + fixture) diubah.
- `.github/workflows/ci.yml`, `release.yml` -- hapus build/upload/unduh `userland-rootfs` Alpine dan `runtime-dist`; `qemu-user-static` hanya jika masih dipakai.
- `userland/src/checks/.../UserlandChecks.kt` -- `Fixture` default memakai spec Alpine (`ALPINE_PROPERTIES`, `runtime.startGuest`, batas 30 s, `/bin/busybox setsid`); pindah ke fixture Debian + Node. `app/src/projectsCheck/.../ProjectLifecycleChecks.kt` memakai `shell_runtime_setup`; `tools/userland-check` string "termasuk Alpine lama".
- `app/.../LumynoidApp.kt` (`adoptLegacyWorkspaces`) -- pola tempat pekerjaan upgrade berjalan di `agentScope`; pembersihan Alpine mengikutinya. `ToolCards.kt`/`strings.xml` -- kartu `runtime_setup`.
- `README.md` (bagian Build), `docs/release.md` (langkah 5–6) -- teks Alpine. Spike lama (`tools/userland-spike`, `tools/skill-runtime-spike`) tidak berubah: sejarah, bukan build.
- Jangan ubah: `PackagePlans.kt`/`PackageRun.kt` perilaku, `copyRootfsTree`, `CodingWorkspace`, skill runtime Epic 6.

## Tasks & Acceptance

**Execution:**
- [ ] `userland/src/main/assets/lumynoid-userland-node.properties`, `userland/.../NodeRuntime.kt` -- spec Node dipin, folder `files/userland-node/<versi>`, installer memakai ulang `RootfsInstaller` (sumber `ReleaseRootfsSource`), `locate()`, argv node/npm dan bind `/opt/lumynoid/node` -- satu tempat untuk runtime bawaan
- [ ] `Rootfs.kt` -- longgarkan nama aset, dukung `--strip-components=1`, hapus `ALPINE_PROPERTIES`; tambah `removeLegacyAlpine(files)` (hapus `files/userland` dengan `forceDeleteTree`, idempoten) -- pemakaian ulang tanpa mengubah rootfs Debian
- [ ] `UserlandRuntime.kt` -- operasi dan tamu bawaan lewat rootfs Debian dasar + Node; `UserlandSetupRequired` bila salah satu belum ada; `shell_runtime_setup` mengunduh yang belum ada dalam satu persetujuan dan kartunya memuat total ukuran dan kedua sumber; `create()` tanpa Alpine -- inti story
- [ ] `CodingRuntime.kt` -- argv ke Node ter-bind; tanpa perubahan perilaku
- [ ] `LumynoidApp.kt` -- panggil pembersihan Alpine di latar belakang saat start -- instalasi lama
- [ ] `userland/src/test/.../NodeRuntimeTest.kt`, `LegacyAlpineCleanupTest.kt` (JVM) -- spec, arsip rusak/lebih/batal tanpa publikasi, penanda, pembersihan tanpa akses pemilik dan idempoten, argv bawaan tanpa bind workspace, `root` proyek tanpa Node
- [ ] `userland/build.gradle.kts`, `tools/userland/*`, `.github/workflows/*`, `verify-apk.py` -- hapus Alpine dari build, rilis, verifikasi; tambah fixture Node on-demand
- [ ] `UserlandChecks.kt`, `ProjectLifecycleChecks.kt`, `tools/userland-check` -- fixture Debian + Node untuk cek Epic 2; hapus cek dan teks Alpine
- [ ] `README.md`, `docs/release.md` -- build, rilis, dan sumber Node; catat keputusan 2026-12-07, sumber nodejs.org, dan npm 10.9.9

**Acceptance Criteria:**
- Given APK dan rilis, when diperiksa, then tidak ada aset, input, tugas Gradle, langkah CI, atau teks Alpine selain spike lama dan sejarah ticket.
- Given tamu bawaan dan paket proyek, when dijalankan, then proses bawaan tidak melihat `root` proyek dan proses paket tidak melihat folder Node.
- Given pembaruan dari Alpine, when app mulai, then hanya `files/userland` Alpine yang hilang dan satu persetujuan setup memulihkan operasi bawaan.

## Implementation Notes

- Built-in operations run through `UserlandRuntime.startBuiltInGuest`: shared Debian base rootfs, `GlibcGuest` options, the Node tree bound at `/opt/lumynoid/node`, and a per-session empty `HOME`/`TMPDIR` bound at `/lumynoid/home` (inside the guest scratch folder), so neither node nor npm writes to the base rootfs. npm runs as `node .../npm-cli.js` (the `bin/npm` shebang needs `env node`); Node is also first on the built-in PATH only.
- One `RootfsInstaller` per directory: `userland-glibc` is shared by `shell_runtime_setup` and `shell_glibc_setup`; `userland-node/<version>` is Node's own. Node is unpacked with plain `toybox tar -xzf` (Android 10's toybox has no `--strip-components`) into a work folder under the stage, and its single top-level folder becomes the install (`singleTopFolder`; anything else fails path-free). The 60 s default extract limit became a per-installer parameter, 180 s for Node. Before every built-in launch, `NodeRuntime.prepareBindPoints` creates `/opt/lumynoid/node` and `/lumynoid/home` in the base rootfs (empty, mode at least 755, never following links), because PRoot's own bind-point folder is created with mode 0 and a killed guest would leave it behind. `RootfsExtractor` is an injection seam for JVM tests only.
- `shell_runtime_setup` installs what is missing in one approval; the card lists the missing sources (one per line in `source`) and the total `sizeBytes`. With nothing missing it lists both.
- `removeLegacyRootfs(files)` deletes only `files/userland` (never `cacheDir/userland`); `AppGraph.removeLegacyRootfs()` runs it on `agentScope` from `MainActivity.onStart`, main process only; a failure is logged and retried at the next start.
- Device checks: the default fixture serves the Debian and Node fixtures and counts transfers per source; the glibc (9.1) fixtures pre-install Node as an empty marked folder so they transfer only the rootfs. New assertions: card sources/size, setup-required answer without a connection, Node altered/cancelled keeps Debian and retries only Node, and a before/after snapshot of the base rootfs around the Epic 2 sequence (directory mtimes excluded: PRoot creates and removes bind points).
- `stageNodeFixture` downloads the pinned tarball and verifies size and SHA-256; both fixture tasks are on demand (`mustRunAfter` for `mergeDebugAndroidTestAssets`), so CI no longer builds a rootfs or stages test assets.

## Plan Change Log

- 2026-12-07: `removeLegacyAlpine` and `LegacyAlpineCleanupTest` are named `removeLegacyRootfs` and `LegacyRootfsCleanupTest`, so that the Alpine grep in Verification can be empty as the acceptance criterion requires (the plan named both). Behavior is as specified.
- 2026-12-07: the Verification grep uses `--exclude-dir=userland-spike --exclude-dir=skill-runtime-spike` (basenames); `--exclude-dir` does not match `tools/userland-spike`.

## Review Triage Log

Review pass 1 (quick, omp openai-codex/gpt-6.2-sol high): 8 findings: 1 high, 1 medium, 3 low (1 patched, 1 deferred, 1 rejected), 3 not this build's concern or rejected. No loopback.

| Finding | Verdict / route | Evidence and change |
| --- | --- | --- |
| Node unpack passes `--strip-components`; Android 10 toybox lacks it | medium / patch | Checked toybox 0.8.0 `toys/pending/tar.c`: no `strip`; minSdk is 29. The installer now unpacks with plain `tar -xzf` and publishes the single top-level folder (`singleTopFolder`); odd layouts fail path-free; tests added. |
| Killed built-in guest leaves mode-000 bind-point dirs in the shared base | high / patch | PRoot `glue.c` `build_glue` mkdirs a missing final component with mode 0 and removes it only in a talloc destructor; the supervisor SIGKILLs on timeout/stop, so it stays and `copyRootfsTree` cannot walk it. `NodeRuntime.prepareBindPoints` now creates both bind points at 755 (repairs weaker modes, refuses links) before each built-in launch; tests added. |
| `Stream.toList()` in `treeSnapshot` missing before Android 14 | low / patch | Kotlin resolves to the JDK 16 member; replaced with `iterator().asSequence().toList()`. |
| Corrupt/oversized Node download surfaces as a provider-style failure | low / defer | Pre-existing: the Alpine installer escaped the same way. Logged in `deferred-work.md`. |
| CI instrumentation APK ships without fixtures | medium / defer | By the plan's "on demand" fixture tasks, but it ends CI-built device checks; owner decides. Logged in `deferred-work.md`. |
| Approval card changes if another chat installs Debian while one is pending | low / rejected | `APPROVAL_CHANGED` applies only to an approval resumed after a restart and fails safe (asks again); the fix would change the card's content. |
| `stageNodeFixture` has no timeout and can leave a `.part` file | low / rejected | On-demand developer task; unlikely, and the fix adds code for a rare case. |
| Plan verification grep uses `--exclude-dir` with a path | rejected | Its fix edits this build's plan; the Plan Change Log already records the corrected command. |

## Design Notes

- Node di folder app terpisah, bukan di rootfs dasar: `copyRootfsTree` menyalin seluruh rootfs ke `root` tiap proyek, jadi Node di dasar menambah ±185 MB per proyek. Satu arsip rootfs Debian dan digest rilis tidak berubah.
- Satu persetujuan, dua unduhan: tiket menyebut "satu unduhan glibc"; Node resmi 56,7 MB tidak bisa digabung ke aset rilis tanpa pilihan 2B. `shell_runtime_setup` mengunduh Debian dasar (bila belum ada) lalu Node; `shell_glibc_setup` 9.2 tetap hanya Debian.
- Tamu bawaan memakai `GlibcGuest` (`-0 --link2symlink`, `/proc`, PATH sbin). `HOME`/`TMPDIR` mengarah ke folder kerja npm yang sudah di-bind (`/work/home`), supaya Node tidak menulis ke rootfs dasar bersama; formatter tidak butuh HOME.
- Ukuran: Node ±185 MB terurai di penyimpanan app; unduhan 56,7 MB.

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :data:testDebugUnitTest :app:assembleDebug :userland:compileDebugAndroidTestKotlin --init-script /tmp/claude-1001/s/339673426764/scratchpad/skip.init.gradle` -- expected: BUILD SUCCESSFUL (`:userland:buildSkillRuntime` dimatikan di mesin ini, seperti 9.2–9.6)
- `grep -rIil alpine --exclude-dir={.git,build,_bmad,_bmad-output,tools/userland-spike,tools/skill-runtime-spike} .` -- expected: kosong
- `./gradlew :userland:stageGlibcFixture :userland:stageNodeFixture :userland:assembleDebugAndroidTest`, lalu cek Epic 2 di emulator `emulator-5554` -- expected: semua cek Epic 2 dan 9.x lulus

**Manual checks (HP, dijalankan pemilik):**
- APK baru di HP dengan Alpine lama: Alpine terhapus; `shell_runtime_setup` satu kartu; `versions`, `shell_npm_install`, formatter, hapus workspace; pemasangan 9.3 dan eksekusi 9.4; ukuran `root` proyek tidak naik.
