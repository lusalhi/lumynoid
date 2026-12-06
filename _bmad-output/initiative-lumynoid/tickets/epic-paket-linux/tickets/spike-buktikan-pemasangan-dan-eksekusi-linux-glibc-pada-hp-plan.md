---
title: 'Buktikan pemasangan dan eksekusi Linux glibc pada HP'
type: chore
ticket: 1
created: '2026-12-06'
status: draft
baseline_revision: '1876f7ec2037c8f427706381fd66e91f7e1ce2cf'
route: full
route_source: auto
risk: high
review: ''
review_source: ''
lenses_ran: []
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
- [ ] `tools/userland/` -- skrip dan lock rootfs Debian minbase arm64 yang deterministik, mengikuti pola Alpine -- basis lingkungan glibc
- [ ] `userland/src/main/assets/` dan `Rootfs.kt` -- spec rootfs kedua (glibc) dimuat terpisah, tanpa mengubah digest Alpine -- glibc dan Alpine hidup berdampingan dalam satu APK
- [ ] `userland/src/checks/kotlin/.../UserlandChecks.kt` -- cek glibc: Batal, Approve+pasang paket nyata, jalankan executable dinamis, artefak rusak, Stop/timeout
- [ ] `tools/userland-check/` -- izin INTERNET, daftar cek baru, string; hasil per cek ditampilkan untuk dicatat
- [ ] Plan ini, bagian `## Decision` -- pilihan lingkungan, cara mengulang, hasil HP per cek, catatan untuk 9.2–9.4 (gagal juga hasil sah)

**Acceptance Criteria:**
- Given HP arm64 SDK 37, when cek dijalankan di launcher untuk glibc, then setiap cek lulus atau gagal dengan alasan tercatat, bersama perangkat, OS, dan digest APK.
- Given executable dinamis terpasang, when dijalankan, then `ld-linux-aarch64.so.1` dimuat dan file muncul di workspace uji.
- Given Batal atau digest salah, when dicek, then tidak ada paket atau instalasi parsial tersisa.

## Implementation Notes

## Plan Change Log

## Review Triage Log

## Design Notes

Alasan memakai instance `UserlandRuntime` kedua: constructor sudah menerima `RootfsInstaller` terpisah, jadi spike tidak memperkenalkan abstraksi lingkungan produk. Abstraksi itu keputusan 9.2–9.3 setelah hasil di sini.

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :tools:userland-check:assembleDebug` -- expected: BUILD SUCCESSFUL

**Manual checks (if no CLI):**
- Pemilik menjalankan **Lumynoid Test** di HP arm64 SDK 37 dan melaporkan hasil per cek; emulator saja tidak cukup.
