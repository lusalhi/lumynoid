---
title: 'Buktikan pemasangan dan eksekusi Linux glibc pada HP'
type: chore
ticket: 1
created: '2026-12-06'
status: done
baseline_revision: 'abca3637be0ce407dbdaae91ceb339a975ef8686'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/epic-paket-linux.md'
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-agent-shell/tickets/story-proot-menjalankan-operasi-bawaan-dan-berhenti-bersama-tugas-plan.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Runtime PRoot 2.5 hanya membuktikan satu rootfs Alpine (musl) yang dibundel. Belum terbukti di HP bahwa paket nyata dari repositori glibc bisa diunduh, diverifikasi, dipasang, dan dijalankan sebagai executable dinamis dengan glibc dari satu APK, padahal 9.2–9.4 bergantung pada jawaban itu. Risiko khusus: seccomp Android 15 dilaporkan merusak glibc di PRoot (`set_robust_list`).

**Approach:** Tracer diagnostik di launcher **Lumynoid Test**: satu lingkungan glibc (Debian stable arm64) dengan persetujuan, pemasangan satu paket nyata dari repositori, eksekusi lewat PRoot 2.5 dan lifecycle supervisor, dan hasil ditulis ke workspace uji. Rootfs Alpine Epic 2 tidak disentuh. Keputusan dan cara mengulang dicatat di bagian Decision pada plan ini untuk 9.2–9.4. Tidak ada UI produk.

## Boundaries & Constraints

**Always:** Pakai PRoot, supervisor, dan lifecycle proses 2.5 apa adanya. Tidak ada eksekusi file hasil unduhan langsung dari penyimpanan app (W^X); hanya lewat PRoot dan loader di `nativeLibraryDir`. Batal sebelum persetujuan tidak membuka koneksi. Verifikasi artefak (tanda tangan atau digest) sebelum pemasangan. Bukti HP fisik arm64; emulator hanya pemanasan. Catat ukuran unduhan dan terpasang di HP.

**Decisions (2026-12-06):** K19: hanya glibc, tanpa lingkungan musl untuk paket pengguna. glibc = Debian stable arm64 minbase. Paket dipasang lewat manajer asli (`apt-get`/`dpkg`) di dalam PRoot dengan jaringan; unduhan dan tanda tangan diverifikasi manajer itu. Fallback unduhan di sisi app hanya jika apt/dpkg gagal tanpa root, dengan temuan dicatat untuk 9.3. Paket uji `jq`. Spike hidup di launcher **Lumynoid Test** (izin INTERNET ditambahkan di sana saja). Build oleh subagent; review oleh subagent Opus.

**Never:** Isolasi keamanan terhadap data app (keputusan 2026-12-06). Daftar paket bawaan, skill, atau tool per paket. Instal dari URL skrip sembarang. Menyentuh alur produk di `app/`. Menandai lingkungan lulus tanpa executable yang memakai interpreter ELF dan libc target.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Approve | Lingkungan glibc, paket nyata | Paket dan dependensi terpasang; executable dinamis menulis file di workspace uji | Hasil per cek dicatat |
| Batal | Kartu ditolak | Nol unduhan dan nol instalasi | Cek gagal jika ada koneksi |
| Artefak rusak | Digest salah | Tidak ada instalasi parsial | Gagal bersih, bisa diulang |
| Stop/timeout | Proses anak berjalan | Seluruh turunan berhenti | Gagal jika proses tersisa |

</frozen-after-approval>

## Code Map

- `userland/src/main/kotlin/dev/lusalhi/lumynoid/userland/UserlandRuntime.kt` -- `launchGuest` memasang rootfs via `RootfsInstaller.locate()`, env tetap (PATH, HOME, PROOT_LOADER); konstruktor `internal` sehingga instance kedua dengan rootfs glibc bisa dibuat
- `userland/.../Rootfs.kt` -- `RootfsSpec.load` membaca satu `lumynoid-userland.properties`; asset harus `lumynoid-rootfs-$version-arm64.tar.gz`; pasang atomik dengan digest
- `userland/.../UserlandProcesses.kt` -- sesi, deadline, penutupan proses turunan lewat supervisor
- `userland/src/checks/kotlin/.../UserlandChecks.kt` -- pola cek 2.5 (fixture runner, approval, `assertScratchEmpty`)
- `tools/userland-check/` -- launcher **Lumynoid Test** (`ChecksActivity.kt`, `strings.xml`); manifest hanya `REQUEST_DELETE_PACKAGES`, belum ada INTERNET
- `tools/userland/build-rootfs.sh`, `alpine-inputs.lock` -- rootfs Alpine deterministik dari input yang di-pin; referensi untuk rootfs glibc

## Tasks & Acceptance

**Execution:**
- [x] `tools/userland/` -- skrip dan lock rootfs Debian minbase arm64 yang deterministik, mengikuti pola Alpine -- basis lingkungan glibc
- [x] `userland/src/main/assets/` dan `Rootfs.kt` -- spec rootfs kedua (glibc) dimuat terpisah, tanpa mengubah digest Alpine -- glibc dan Alpine hidup berdampingan dalam satu APK
- [x] `userland/src/checks/kotlin/.../UserlandChecks.kt` -- cek glibc: Batal, Approve+pasang paket nyata, jalankan executable dinamis, artefak rusak, Stop/timeout
- [x] `tools/userland-check/` -- izin INTERNET, daftar cek baru, string; hasil per cek ditampilkan untuk dicatat
- [x] Plan ini, bagian `## Decision` -- pilihan lingkungan, cara mengulang, hasil HP per cek, catatan untuk 9.2–9.4 (gagal juga hasil sah)

**Acceptance Criteria:**
- Given HP arm64 SDK 37, when cek dijalankan di launcher untuk glibc, then setiap cek lulus atau gagal dengan alasan tercatat, bersama perangkat, OS, dan digest APK.
- Given executable dinamis terpasang, when dijalankan, then `ld-linux-aarch64.so.1` dimuat dan file muncul di workspace uji.
- Given Batal atau digest salah, when dicek, then tidak ada paket atau instalasi parsial tersisa.

## Implementation Notes

- Rootfs glibc: `tools/userland/build-debian-rootfs.sh` (mmdebstrap, `--variant=minbase`, arm64) dengan `debian-inputs.lock` (snapshot, keyring dan digest-nya, epoch) dan `debian-packages.tsv` (78 paket, versi, SHA-256 `.deb`). Skrip gagal jika daftar paket atau digest arsip berbeda dari lock dan `lumynoid-userland-glibc.properties`. Dua build berturut-turut menghasilkan digest yang sama.
- `Rootfs.kt`: `RootfsSpec.load(assets, properties)` dengan default Alpine; spec glibc dimuat dari `lumynoid-userland-glibc.properties`. Properti, digest, dan alur Alpine tidak berubah.
- `UserlandRuntime.kt`: `startWorkspaceGuest` dan parameter `prootOptions` (default kosong, argv Alpine tetap identik) agar instance kedua bisa memakai `-0`, bind `/proc`, dan PATH sbin. Tidak ada tool produk baru.
- `userland/build.gradle.kts`: `buildGlibcRootfs` dan `stageGlibcFixture`, hanya dipanggil oleh `mergeDebugAssets` launcher. CI dan `:userland:assembleDebugAndroidTest` tidak membutuhkan mmdebstrap atau akses ke snapshot.debian.org.
- `UserlandChecks.kt` dan `GlibcSupport.kt`: lima cek glibc yang mengembalikan temuan untuk laporan. `AptProxy` adalah proxy loopback yang menghitung koneksi, permintaan, dan `.deb` yang diubah, menyajikan `.deb` yang diubah satu bit, atau menahan unduhan. Hanya `deb.debian.org` yang bisa dicapai, dan hop hulunya HTTPS.
- Launcher: izin INTERNET (hanya di manifest launcher), hasil per cek disertai temuan, perangkat, OS, kernel, ukuran halaman, build, dan SHA-256 APK, dan setiap hasil ditulis ke logcat (tag `LumynoidChecks`). Cek glibc tidak ditambahkan ke instrumentation karena butuh INTERNET dan fixture Debian.
- Perintah verifikasi pada plan ini menulis `:userland-check:assembleDebug`, tetapi path proyeknya `:userland-check`.
- Dua cek Alpine lama gagal di build ini, bukan karena perubahan ini: `approvalDenialThenInstallAndBuiltInOperations` dan `codingReplaceRequiresCurrentApproval` mengharapkan `TaskFailed(APPROVAL_DENIED)`, padahal sejak `3aec09f` (teks alternatif setelah Tolak) tugas berakhir `TaskFinished`. Cek glibc memakai `assertDeclined`, yang menerima keduanya dan memeriksa bahwa persetujuan ditolak dan tool tidak berjalan.

## Plan Change Log

## Review Triage Log

Review pass 1 (quick, Opus subagent): 0 high, 4 medium, 3 low patched, 4 rejected.

| Finding | Verdict / route | Evidence and change |
| --- | --- | --- |
| Hasil HP kosong, AC 1 belum terpenuhi | false / rejected | Plan menahan task HP tanpa centang dan Verification menyebut run pemilik; status `in-review` tidak mengklaim AC terpenuhi. Penerimaan HP dinilai di present. |
| Timeout 5 dtk tidak membuktikan unduhan ditahan | medium / patch | Cek batal menunggu `stalled`, cek timeout tidak. Bila apt butuh >5 dtk sebelum meminta `.deb`, hasil lulus tanpa bukti. Perpanjang deadline dan tegaskan `stalled.count == 0`. |
| Penegasan arsip diubah tidak pernah disajikan terlalu lemah | medium / patch | `proxy.requests` menghitung semua GET termasuk indeks `apt-get update`. Hitung respons `.deb` yang diubah terpisah dan tegaskan > 0. |
| `PROOT_NO_SECCOMP` hanya dicoba di cek 1 | medium / patch | Jika seccomp merusak glibc, cek 2–5 gagal karena sebab yang sama dan 9.2–9.4 tidak tahu apakah apt, dpkg, dan jq jalan tanpa seccomp. Bila ulang di cek 1 berhasil, cek berikutnya memakai `PROOT_NO_SECCOMP=1` dan mencatatnya. |
| `keyring_url` memakai pool live | medium / patch | Versi keyring bisa hilang dari pool sehingga build gagal. Berkas yang sama ada di snapshot.debian.org dan digest `9ea7778e…c7fac` cocok (dicek). Ganti URL. |
| Perangkat, OS, dan digest APK tidak bisa disalin | low / patch | `details` memakai `textIsSelectable`, `device` tidak; penguji harus mengetik SHA-256 64 karakter. Tambahkan `textIsSelectable` ke `device`. |
| Logcat memotong hasil panjang | low / patch | `Log.i` memotong sekitar 4 KB; pesan gagal cek 1 memuat dua blok tail. Pecah per potongan. |
| `AptProxy.bytes` dan `apkDigest` tidak pernah dibaca | low / patch | Hapus dua properti mati dan sesuaikan catatan. |
| Loop STALL tidak mendeteksi apt menutup koneksi | low / rejected | `Socket.isClosed` memang tidak berubah saat peer menutup; thread dan koneksi upstream tertahan sampai `Fixture.close()`, yang menutup proxy. Tidak ada dampak di luar satu run uji. |
| `lumynoid-userland-glibc.properties` ikut APK produk | low / rejected | Plan menamai lokasi itu; berkas 4 baris tanpa efek. Memindahkannya butuh source set baru. |
| Catatan Implementation Notes menyebut path yang sama dua kali | low / rejected | Perbaikannya mengedit plan build ini. |
| Dua cek Alpine lama gagal di launcher (11/13) | medium / defer | Dilaporkan implementer: `approvalDenialThenInstallAndBuiltInOperations` dan `codingReplaceRequiresCurrentApproval` masih mengharapkan `APPROVAL_DENIED`, padahal sejak `3aec09f` task ditolak berakhir `TaskFinished`. Ada sebelum perubahan ini. |

## Design Notes

Alasan memakai instance `UserlandRuntime` kedua: constructor sudah menerima `RootfsInstaller` terpisah, jadi spike tidak memperkenalkan abstraksi lingkungan produk. Abstraksi itu keputusan 9.2–9.3 setelah hasil di sini.

## Decision

**Lingkungan.** Debian stable (trixie 13.8) arm64 `minbase`, dirakit dengan mmdebstrap dari `snapshot.debian.org` 20261121T100000Z. Trust anchor adalah `debian-archive-keyring_2025.1_all.deb` yang digest-nya dipin di `debian-inputs.lock`. Arsip: `lumynoid-rootfs-debian-trixie-minbase-20261121-r1-arm64.tar.gz`, 31,598,273 byte, SHA-256 `9abe69af1d07826ba8c6b9c9dcd6e380eaf7926891b37117f10026778faf1407`, terpasang 99.3 MiB. Dokumentasi, manual, dan terjemahan dikecualikan lewat `dpkg.cfg.d` (tanpa itu arsip 47.6 MB). Rootfs Alpine Epic 2 tidak berubah (SHA-256 `333bcbdb...f006`).

**Cara kerja.** Paket dipasang oleh `apt-get install` di dalam PRoot: tanda tangan Release diverifikasi apt (`debian-archive-keyring`), digest `.deb` diverifikasi apt sebelum dpkg berjalan. Sumber: `http://deb.debian.org/debian` (`trixie`, `trixie-updates`) dan `debian-security` (`trixie-security`), bukan snapshot. HTTP dipilih agar rootfs tidak membutuhkan `ca-certificates`; integritas datang dari tanda tangan. Tidak ada fallback unduhan di sisi app karena apt/dpkg berjalan tanpa root di PRoot.

Opsi guest untuk apt/dpkg, selain argv 2.5 yang tetap: `-0` (dpkg dan apt menolak berjalan tanpa root), `--link2symlink` (dpkg membuat hard link saat mengganti file, dan Android dapat menolak `link()`), bind `/proc`, `/dev/urandom`, `/dev/zero`, PATH `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` (dpkg menolak berjalan jika `ldconfig` tidak ada di PATH), `HOME=/root`, `DEBIAN_FRONTEND=noninteractive`. Rootfs membawa `apt.conf.d/99lumynoid` (`APT::Sandbox::User "root"`, tanpa recommends), `resolv.conf` tetap (1.1.1.1, 8.8.8.8, karena Android tidak punya `/etc/resolv.conf`), `hosts`, dan `hostname`.

**Mengulang.**
1. Prasyarat build: `mmdebstrap`, `sudo -n`, `curl`, `dpkg-deb`, dan `qemu-user-static` jika bukan arm64.
2. `./gradlew :userland-check:assembleDebug` membangun rootfs Debian dan APK **Lumynoid Test**. Rootfs yang dihasilkan harus cocok dengan `lumynoid-userland-glibc.properties`.
3. `adb install -r tools/userland-check/build/outputs/apk/debug/userland-check-debug.apk`, buka **Lumynoid Test** di Wi-Fi, ketuk **Jalankan tes**. Lima cek terakhir (berawalan "glibc:") adalah cek spike ini. Laporan di layar bisa dipilih dan disalin; logcat tag `LumynoidChecks` memuat hasil yang sama.
4. Mengubah lock atau paket: `LUMYNOID_ROOTFS_UPDATE=1 tools/userland/build-debian-rootfs.sh <direktori>`, tinjau selisih `debian-packages.tsv`, lalu salin `size` dan `sha256` ke `lumynoid-userland-glibc.properties`.
5. Jika cek pertama gagal, cek itu mengulang sekali dengan `PROOT_NO_SECCOMP=1` dan melaporkan kedua hasilnya, untuk memisahkan masalah seccomp Android dari masalah glibc.

**Hasil emulator (hanya pemanasan).** Redroid arm64 Android 14 (API 34), kernel 7.0.0-1017-oracle, halaman 4 KiB, SELinux dan seccomp mati, jadi risiko `set_robust_list` tidak teruji. APK `7f8598adc5df5e380f25797cbba0799fffd54545af110ba7cc2d8586d49444b5 (tombol utama kini hanya menjalankan 5 cek glibc; lulus 5/5)`. Lima cek glibc lulus; launcher menunjukkan 11/13 karena dua cek Alpine lama gagal (`TaskFinished` tidak bisa di-cast ke `TaskFailed`, sebab sebelum 9.1, ditunda ke `deferred-work.md`):

| Cek | Hasil emulator |
|-----|----------------|
| Rootfs: Batal, persetujuan, executable dinamis | Lulus. Batal membuka 0 sumber dan 0 instalasi. `/bin/sh`, `getconf` (glibc 2.41), `LD_TRACE_LOADED_OBJECTS` memuat `/lib/ld-linux-aarch64.so.1` dan `libc.so.6`. PT_INTERP `/lib/ld-linux-aarch64.so.1`. |
| Batal paket | Lulus. 0 koneksi, 0 proses tamu, status dpkg dan daftar apt tidak berubah. |
| Pasang `jq` | Lulus. `jq 1.7.1-6+deb13u4`, `libjq1`, `libonig5 6.9.9-1+b1`. Unduh `.deb` 411 kB, +1.3 MB terpasang; indeks apt 10.2 MB. `jq` dinamis menulis `jq-out.json` di workspace. |
| Digest salah | Lulus. Satu bit diubah di `.deb`: apt keluar 100 dengan "Hash Sum mismatch", `dpkg --audit` bersih, status dpkg tidak berubah, `jq` tidak terpasang. Ulang tanpa gangguan berhasil. |
| Stop/timeout | Lulus. Timeout dan batal menghentikan pohon proses dengan cucu terpisah. Saat unduhan `.deb` ditahan, batal dan timeout 20 dtk menghentikan apt dan metode `http`-nya tanpa instalasi parsial. |

**Hasil HP arm64 (pemilik, 2026-12-06).** Perangkat: ASUS_AI2401_D, arm64-v8a, Android 16 (API 36), patch 2026-11-01, kernel 6.1.157-android14-11-geadf9a793a09-ab15952308, halaman 4 KiB, build BQ2A.250610.001.36.0210.1420.58 release-keys. APK `7f8598adc5df5e380f25797cbba0799fffd54545af110ba7cc2d8586d49444b5`, sama dengan APK emulator. Seccomp PRoot tetap aktif: cek pertama lulus pada percobaan pertama, jadi `PROOT_NO_SECCOMP=1` tidak dipakai dan tidak ada catatan seccomp-mati di laporan.

| Cek | Hasil | Catatan |
|-----|-------|---------|
| glibc: rootfs, loader ld-linux, executable dinamis | Lulus | Unduh rootfs 30.1 MiB, terpasang 99.3 MiB, 0 dtk. PT_INTERP `/lib/ld-linux-aarch64.so.1`, glibc 2.41, `libc.so.6` dan `ld-linux` termuat. Batal membuka 0 sumber. |
| glibc: Batal tidak membuka koneksi | Lulus | 0 koneksi, 0 proses tamu, dpkg dan daftar apt tidak berubah. |
| glibc: apt memasang `jq`, executable menulis ke workspace | Lulus | `jq 1.7.1-6+deb13u4`, `libjq1`, `libonig5 6.9.9-1+b1`. Unduh indeks 10.2 MB dalam 7 dtk, `.deb` 411 kB, update plus install 9 dtk. `jq-out.json` ada di workspace. Rootfs 99.3 MiB menjadi 241.3 MiB (+140.9 MiB state apt, paket +1.1 MiB). |
| glibc: arsip digest salah ditolak, ulang berhasil | Lulus | apt keluar 100, `dpkg --audit` bersih, `jq` tidak terpasang, tidak ada arsip tersisa; ulang berhasil. |
| glibc: batal dan timeout menghentikan semua turunan | Lulus | Cucu terpisah berhenti; saat unduhan `.deb` ditahan, batal dan timeout 20 dtk menghentikan apt dan metode `http`-nya, tanpa instalasi parsial. |

**Keputusan 9.1: GO untuk Debian stable glibc di PRoot satu UID.** Perangkat sungguhan membuktikan Batal, pemasangan paket asli lewat apt, eksekusi dengan interpreter `ld-linux-aarch64.so.1` dan libc glibc, penulisan ke workspace, penolakan arsip rusak, serta penghentian proses anak. Batas bukti: satu HP (Android 16, kernel 6.1), bukan Android 15. Laporan lama tentang seccomp `set_robust_list` pada Android 15 tidak muncul di Android 16 dan belum diuji di Android 15. Cek dpkg yang terputus di tengah dan penggantian file yang sudah ada (`--link2symlink`) belum diuji.

**Catatan untuk 9.2–9.4.**
- Pemasangan ke `/usr` bersama berarti semua proyek berbagi paket. Pemisahan per proyek (9.5) butuh salinan rootfs per proyek (sekitar 100 MiB terpasang), atau `dpkg --root` per proyek, atau lapisan tulis per proyek. Belum diputuskan.
- Tiap pemasangan membutuhkan `apt-get update`: 10.2 MB unduhan dan sekitar 141 MiB `var/lib/apt/lists` dan `var/cache/apt` (cache `pkgcache.bin`). Paket `jq` sendiri hanya 1.1 MiB. Hapus daftar dan cache setelah pasang, atau terima biayanya.
- `apt-get update` keluar 0 walau semua indeks gagal diunduh (hanya peringatan `W:`); gunakan `--error-on=any`. Tanpa itu kegagalan baru muncul sebagai "Unable to locate package".
- Kartu persetujuan harus muncul sebelum `apt-get update` (egress). Daftar paket dan ukuran ("Need to get") baru diketahui setelah update, jadi kartu persetujuan sebelum update hanya bisa menunjukkan nama paket, sumber, dan lingkungan, kecuali alurnya dibagi dua persetujuan.
- Apt mengunduh langsung dari `deb.debian.org` dan resolver guest memakai `resolv.conf` yang dibakukan, bukan DNS Android. Hasilnya di HP menentukan apakah DNS privat atau VPN perlu ditangani.
- `-0` sendiri cukup untuk memasang `jq` di Redroid; `--link2symlink` dipertahankan karena dpkg memakai hard link saat mengganti file yang sudah ada (misalnya `libc6`), yang tidak diuji.
- Membatalkan saat unduhan menghentikan apt dan metode `http` tanpa meninggalkan instalasi parsial; membatalkan di tengah dpkg tidak diuji.
- HTTPS ke mirror butuh `ca-certificates` dan membuat proxy uji tidak bisa menyajikan arsip yang diubah (CONNECT).
- Build rootfs glibc membutuhkan mmdebstrap, sudo, dan snapshot.debian.org; belum ada di CI. Pin ke snapshot menjaga digest tetap sama, tetapi paket yang dipasang pengguna datang dari arsip hidup.

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :userland-check:assembleDebug` -- expected: BUILD SUCCESSFUL

**Manual checks (if no CLI):**
- Pemilik menjalankan **Lumynoid Test** di HP arm64 SDK 37 dan melaporkan hasil per cek; emulator saja tidak cukup.
